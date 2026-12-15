# SQLite 500 errors 

### The problem

If two requests on SQLite both open a `transaction()`, read the same row, and then update it, the second request fails with `"database is locked"` instead of waiting its turn.

That read-then-write pattern happens constantly in Laravel apps — inside `transaction()` callbacks that load a model to check state or permissions before saving, in database queue workers reserving the next job and updating batch counts, and in helpers like `first_or_create` / `update_or_create` or balance and invoice-number updates.

Take two people trying to book the last remaining seat at an event at the same time:

```rust
connection.transaction(async |_| {
    let event = Event::query().find(id).await?;

    if event.seats_left == 0 {
        return Ok(Redirect::back().with("status", "That seat was just taken."));
    }

    update!(event { seats_left: event.seats_left - 1 }).await?;
    Booking::create(event.id, user.id).await?;

    Ok(Redirect::to("/bookings"))
})
.await?;
```

Right now, `transaction()` sends a plain `BEGIN`. In SQLite, `BEGIN` is deferred — it does not take the write lock until the `UPDATE` runs. If request 1 commits while request 2 is between its `SELECT` and its `UPDATE`, SQLite rejects request 2 on the spot with `SQLITE_BUSY_SNAPSHOT` (extended error code 517). It never waits for `busy_timeout`. Instead of seeing *"That seat was just taken."* (or having their booking go through), the user hits a 500 error.

### The fix and why it's safe

The approach I've taken on this PR is the same approach Rails 8 used to make SQLite prod-ready and battle tested, that I also use myself in prod for a biz with paying customers using Rails backend. The tests I've included in this PR and notes below also prove before/after also 

Start read-write SQLite transactions with `BEGIN IMMEDIATE` ([`transaction.rs:686-690`](https://github.com/timburgan/rust-framework/blob/161952c/crates/database/src/db/transaction.rs#L686-L690)). That takes the write lock when the transaction opens, so request 2 waits through `busy_timeout` until request 1 commits, then reads the updated row and runs cleanly.

- **Read-only SQLite connections (`mode=ro`) stay on `BEGIN`**, tracked via [`SqliteConn::is_read_only`](https://github.com/timburgan/rust-framework/blob/161952c/crates/database/src/db/driver/sqlite.rs#L169-L171) and [`DriverConn::is_read_only_sqlite`](https://github.com/timburgan/rust-framework/blob/161952c/crates/database/src/db/driver/mod.rs#L318-L325), so running `transaction()` on a read-only database doesn't fail with `SQLITE_READONLY`.
- **PostgreSQL and MySQL stay on `BEGIN`** (`BEGIN IMMEDIATE` is SQLite-only).
- **No API changes**: nested transactions still use `SAVEPOINT`, standalone queries outside `transaction()` are untouched, and callers don't pass a mode.
- **WAL concurrency is preserved**: in WAL mode (already the default for file-backed SQLite), readers never block writers and writers never block readers. Only concurrent writers queue at transaction start instead of failing mid-transaction. The one trade-off is that a read-only `transaction()` on a read-write connection holds the write lock until it commits, so other writers wait (readers still don't).

Not in scope: a URL option for transaction mode, a separate read-only transaction API, a custom busy handler, or a separate writer pool.

### How the test proves the fix

[`sqlite_transactions_serialize_concurrent_read_then_write`](https://github.com/timburgan/rust-framework/blob/161952c/tests/database.rs#L1655-L1731) is self-proving — it reproduces the exact race on a file-backed WAL database, fails on `0.x`, and passes with this change, with no external script needed:

- **How it works:** Two connections open concurrent `transaction()` blocks against the same row (`counters.value = 0`). Connection 1 reads `value`, notifies connection 2, sleeps 150 ms, then writes `current + 1`. As soon as connection 2 is notified, it opens its own `transaction()`, reads `value`, and writes `current + 1`.
- **Why it proves it:** With deferred `BEGIN` (`0.x`), connection 2 enters its transaction while connection 1 is sleeping, also reads `0`, and triggers an immediate `SQLITE_BUSY_SNAPSHOT` (517) failure without waiting for `busy_timeout`. With `BEGIN IMMEDIATE`, connection 2 waits at `BEGIN IMMEDIATE` until connection 1 commits, reads `1` (`second_saw == 1`), writes `2`, and both commit cleanly with `counters.value == 2`.

---

### Technical references & changed files

**External references**
- Rails using `BEGIN IMMEDIATE` for SQLite write transactions: [rails/rails#50371](https://github.com/rails/rails/pull/50371)
- SQLite docs on deferred transactions & extended code 517: [DEFERRED, IMMEDIATE, and EXCLUSIVE](https://www.sqlite.org/lang_transaction.html#deferred) · [`SQLITE_BUSY_SNAPSHOT`](https://www.sqlite.org/rescode.html#busy_snapshot)

**Production code (3 files, +27 / -1)**
- [`crates/database/src/db/driver/sqlite.rs`](https://github.com/timburgan/rust-framework/blob/161952c/crates/database/src/db/driver/sqlite.rs#L169-L171) — stores `options.read_only` on `SqliteConn` and exposes `is_read_only()`.
- [`crates/database/src/db/driver/mod.rs`](https://github.com/timburgan/rust-framework/blob/161952c/crates/database/src/db/driver/mod.rs#L318-L325) — exposes `DriverConn::is_read_only_sqlite()`.
- [`crates/database/src/db/transaction.rs`](https://github.com/timburgan/rust-framework/blob/161952c/crates/database/src/db/transaction.rs#L681-L691) — sends `BEGIN IMMEDIATE` for read-write SQLite root transactions; keeps `BEGIN` for read-only SQLite, PostgreSQL, and MySQL.

**New & updated tests**
- [`tests/database.rs` — `sqlite_transactions_serialize_concurrent_read_then_write`](https://github.com/timburgan/rust-framework/blob/161952c/tests/database.rs#L1655-L1731): self-proving concurrent read-then-write regression test.
- [`tests/database.rs` — `read_only_sqlite_transaction_uses_deferred_begin`](https://github.com/timburgan/rust-framework/blob/161952c/tests/database.rs#L1734-L1768): verifies `mode=ro` connections succeed and emit `BEGIN`, not `BEGIN IMMEDIATE`.
- [`tests/database.rs` — `retries_roll_back_busy_attempts_and_only_dispatch_successful_attempt_callbacks`](https://github.com/timburgan/rust-framework/blob/161952c/tests/database.rs#L1771-L1909): verifies a busy attempt rolls back and discards its `after_commit` hooks, and verifies `transaction_with_attempts` retries busy `BEGIN IMMEDIATE` across attempts (deterministic count via `before_starting_transaction`).
- Existing SQLite tests updated because `db::transaction()` now emits `BEGIN IMMEDIATE` and SQLite allows only one open read-write transaction per file:
  - [`tests/database.rs:2027`](https://github.com/timburgan/rust-framework/blob/161952c/tests/database.rs#L2027) & [`tests/database_joining.rs:181`](https://github.com/timburgan/rust-framework/blob/161952c/tests/database_joining.rs#L181) — listened SQL expects `BEGIN IMMEDIATE`.
  - [`tests/opentelemetry.rs:541`](https://github.com/timburgan/rust-framework/blob/161952c/tests/opentelemetry.rs#L541) & [`tests/tracing_policy.rs:520`](https://github.com/timburgan/rust-framework/blob/161952c/tests/tracing_policy.rs#L520) — SQLite `BEGIN` span `db.query.text` expects `BEGIN IMMEDIATE`.
  - [`tests/database_joining.rs:545`](https://github.com/timburgan/rust-framework/blob/161952c/tests/database_joining.rs#L545) (`a_sqlite_transaction_holds_the_write_lock_from_begin_immediate`) — replaces the old stale-snapshot test since `db::transaction()` no longer hits 517; [`explain_busy`](https://github.com/timburgan/rust-framework/blob/161952c/crates/database/src/db/query.rs#L1063-L1081) keeps its 517 message intact for raw `BEGIN` transactions.
  - [`tests/database_options.rs:14`](https://github.com/timburgan/rust-framework/blob/161952c/tests/database_options.rs#L14-L50) — opens the second physical connection and post-drop replacement via pooled queries while a single write transaction is held.
  - [`tests/database_queries.rs:514`](https://github.com/timburgan/rust-framework/blob/161952c/tests/database_queries.rs#L514-L574) — holds the shared-cache read lock on a `mode=ro` connection so `BEGIN IMMEDIATE` enters the callback and the `UPDATE` triggers `SQLITE_LOCKED` (code 6) as intended.
