# `libzed::zedqlite` — Pure-Zed SQLite 3 Database Engine

`zedqlite` is a direct, pure-Zed port of SQLite 3 inside `libzed` (`src/zedqlite/`).
It has **zero C dependencies**, **zero ambient capabilities (`PortCaps = []`)**, and reads/writes
the authentic SQLite 3 binary `.sqlite` file format (B-tree pages, varints, serial-type records,
rollback journals, and WAL frames) with **100% SHA-256 bit-identical query output** verified
against system `libsqlite3 3.54.1`.

Beyond the standard SQL / prepared-statement interface, `zedqlite` integrates natively with three
Zed language features:

1. **Enforced-outcome linear transactions (`ZedqliteTxn`)** via `with mustConsume(by: [commit, rollback], else: "rollback")` and `with onAbort(onAbort)` — ensuring every transaction is explicitly committed or rolled back (and automatically rolled back on abnormal abort).
2. **DB-backed `Map` collections (`ZedqliteMapStore`)** via `with store(zedqlite("table"))` — backing Map-style key lookups and updates directly with a real SQLite 3 table and unique B-tree index.
3. **Compile-time SQL injection defense (`taint(#clean)` + `@sanitizer`)** — enforcing Zed's `#clean < #untrusted` taint lattice across every SQL sink, accepting `#untrusted` bound parameters safely without `@sanitizer`, and isolating dynamic identifier/literal lowering in audited `@sanitizer` helpers (`src/zedqlite/zedqlite_sanitize.zed`).

---

## 1. Quick Start — Direct SQL (`zedqlite_exec`)

Every `zedqlite` handle is pure and value-threaded: mutating operations return the updated
`ZedqliteDb` value cleanly under Zed's Perceus memory model with zero memory leaks.

```zed
PortCaps = [];

import src.zedqlite.value.{get_val, val_display};
import src.zedqlite.zedqlite.{
    zedqlite_close,
    zedqlite_exec,
    zedqlite_open_memory,
};

example_sql() -> Utf8String | #err(Utf8String) {
    db0 = zedqlite_open_memory();
    ddl = "CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT NOT NULL, score INTEGER);"
        ++ "INSERT INTO users (id, name, score) VALUES (1, 'Alice', 95), (2, 'Bob', 88);";
    match zedqlite_exec(db0, ddl) {
        #err(e) -> #err(e),
        (db1, _) -> match zedqlite_exec(
            db1,
            "SELECT name, score FROM users WHERE score >= 90 ORDER BY score DESC;",
        ) {
            #err(e) -> #err(e),
            (db2, rows) -> {
                row0 = rows.get(0) else #outOfBounds -> @sentinel [];
                top_user = val_display(get_val(row0, 0));
                _ = zedqlite_close(db2);
                top_user
            },
        },
    }
}
```

### Dynamic Values (`SqlValue`)

SQLite 3's five dynamic storage classes live in `src.zedqlite.value`:

```zed
type SqlValue = #sqlNull
    | #sqlInt(v: int)
    | #sqlReal(v: f64)
    | #sqlText(v: Utf8String)
    | #sqlBlob(v: [int]);
```

---

## 2. Prepared Statements & Parameter Binding

Use `zedqlite_prepare` to compile SQL into a reusable VDBE bytecode program (`ZedqliteStmt`),
bind positional (`?`, `?NNN` — 1-indexed) or named (`:name`, `@name`, `$name`) parameters, step
through rows with `zedqlite_step`, and call `zedqlite_reset` to re-execute with new bindings.

```zed
import src.zedqlite.value.{SqlValue};
import src.zedqlite.zedqlite.{
    ZedqliteDb,
    zedqlite_bind_int,
    zedqlite_bind_named,
    zedqlite_bind_text,
    zedqlite_column_int,
    zedqlite_column_text,
    zedqlite_finalize,
    zedqlite_prepare,
    zedqlite_reset,
    zedqlite_step,
};

query_user_score(db: ZedqliteDb, name: Utf8String) -> (ZedqliteDb, int) | #err(Utf8String) {
    match zedqlite_prepare(db, "SELECT name, score FROM users WHERE name = ?;") {
        #err(e) -> #err(e),
        st0 -> {
            st1 = zedqlite_bind_text(st0, 1, name);
            match zedqlite_step(db, st1) {
                #stepErr(e) -> {
                    _ = zedqlite_finalize(st1);
                    #err(e)
                },
                #stepRow(db2, st2) -> {
                    _ = zedqlite_column_text(st2, 0);
                    score = zedqlite_column_int(st2, 1);
                    _ = zedqlite_finalize(st2);
                    (db2, score)
                },
                #stepDone(db2, st2) -> {
                    _ = zedqlite_finalize(st2);
                    (db2, -1)
                },
            }
        },
    }
}
```

### Core Facade API (`src/zedqlite/zedqlite.zed`)

| Function | Signature / Purpose |
|---|---|
| `zedqlite_open_memory()` | Opens a fresh `:memory:` `ZedqliteDb` |
| `zedqlite_open_bytes(raw: [int])` | Imports an authentic SQLite 3 binary `.sqlite` byte image |
| `zedqlite_export_bytes(db)` | Exports `db` as an authentic SQLite 3 `.sqlite` byte array |
| `zedqlite_exec(db, sql)` | Executes one or more `;`-separated SQL statements -> `(db', last_rows) \| #err(Utf8String)` |
| `zedqlite_prepare(db, sql)` | Compiles a single SQL statement into a reusable `ZedqliteStmt` |
| `zedqlite_bind_{value,int,real,text,blob,null}(stmt, idx, ...)` | Binds 1-based positional parameter `idx` |
| `zedqlite_bind_named(stmt, name, val)` | Binds named parameter (`":name"`, `"@x"`, `"$id"`) |
| `zedqlite_step(db, stmt)` | Advances statement -> `#stepRow(db, stmt) \| #stepDone(db, stmt) \| #stepErr(msg)` |
| `zedqlite_column_{count,name,value,int,real,text,display}(stmt, col)` | Reads 0-based column metadata & typed values |
| `zedqlite_reset(stmt)` / `zedqlite_finalize(stmt)` | Resets a prepared statement for reuse / finalizes it |
| `zedqlite_changes(db)` / `zedqlite_last_insert_rowid(db)` | Inspects rows modified and last inserted rowid |
| `zedqlite_close(db)` | Closes the database handle cleanly |

---

## 3. Authentic `.sqlite` Binary Interoperability

Because `zedqlite` operates directly on standard SQLite 3 pages (`4096 B` default page size,
100-byte database header, standard B-tree interior/leaf cells, and `sqlite_master` catalog),
images exported with `zedqlite_export_bytes(db)` can be written to disk and opened directly by
C `libsqlite3`, the `sqlite3` CLI, or Python's `sqlite3` module (passing `PRAGMA integrity_check = ok`),
and external `.sqlite` files can be loaded directly into `zedqlite_open_bytes(raw)` (or
`zedqlite_store_open_bytes(raw, spec)`).

---

## 4. Enforced-Outcome Linear Transactions (`ZedqliteTxn`)

`src/zedqlite/zedqlite_txn.zed` wraps SQLite's copy-on-write rollback journal in a linear
enforced-outcome handle:

```zed
type ZedqliteTxn = ZedqliteTxnState
    with mustConsume(by: [commit, rollback], else: "rollback")
    with onAbort(onAbort);
```

- **Compile-time linear discipline:** Every handle returned by `zedqlite_begin_txn(db)` **must** be
  consumed by either `commit(tx)` or `rollback(tx)` on every control-flow path.
- **Automatic abort rollback:** On abnormal stop-release unwinding, Zed invokes `onAbort(tx)`
  (which delegates to `rollback(tx)`), guaranteeing ACID atomicity without manual `try`/`finally`
  boilerplate.
- **Error-preserving handle threading:** `zedqlite_txn_exec`, `zedqlite_txn_query`, and savepoint
  operations always return the active `ZedqliteTxn` in both `#txnOk`/`#txnRows` and `#txnErr`/`#txnQueryErr`
  branches so the caller can decide whether to recover via a savepoint or call `rollback(tx)`.
- **No raw transaction smuggling:** Executing raw SQL `BEGIN`, `COMMIT`, or `ROLLBACK` inside a
  `ZedqliteTxn` returns `#txnErr` / `#txnQueryErr`; use `zedqlite_txn_savepoint`, `commit(tx)`,
  and `rollback(tx)` instead.
- **Atomic DML + DDL rollback:** `rollback` and `zedqlite_txn_rollback_to` restore both pager
  frames and the in-memory `Schema` catalog.

```zed
import src.zedqlite.value.{SqlValue};
import src.zedqlite.zedqlite.{ZedqliteDb};
import src.zedqlite.zedqlite_txn.{
    commit,
    rollback,
    zedqlite_begin_txn,
    zedqlite_txn_exec,
    zedqlite_txn_query,
    zedqlite_txn_release,
    zedqlite_txn_rollback_to,
    zedqlite_txn_savepoint,
};

transfer_funds(db: ZedqliteDb, from_id: int, to_id: int, amount: int) -> ZedqliteDb | #err(Utf8String) {
    match zedqlite_begin_txn(db) {
        #err(e) -> #err(e),
        tx0 -> match zedqlite_txn_query(
            tx0,
            "UPDATE accounts SET balance = balance - ? WHERE id = ?;",
            [#sqlInt(amount), #sqlInt(from_id)],
        ) {
            #txnQueryErr(tx_err, msg) -> {
                _ = rollback(tx_err);
                #err(msg)
            },
            #txnRows(tx1, _, _) -> match zedqlite_txn_savepoint(tx1, "credit_step") {
                #txnSpErr(tx_err, msg) -> {
                    _ = rollback(tx_err);
                    #err(msg)
                },
                #txnSpOk(tx2) -> match zedqlite_txn_query(
                    tx2,
                    "UPDATE accounts SET balance = balance + ? WHERE id = ?;",
                    [#sqlInt(amount), #sqlInt(to_id)],
                ) {
                    #txnQueryErr(tx_err, msg) -> {
                        // Roll back savepoint or abort the entire transaction cleanly
                        tx_rb = match zedqlite_txn_rollback_to(tx_err, "credit_step") {
                            #txnSpOk(t) -> t,
                            #txnSpErr(t, _) -> t,
                        };
                        _ = rollback(tx_rb);
                        #err(msg)
                    },
                    #txnRows(tx3, _, _) -> match zedqlite_txn_release(tx3, "credit_step") {
                        #txnSpErr(tx_err, msg) -> {
                            _ = rollback(tx_err);
                            #err(msg)
                        },
                        #txnSpOk(tx4) -> commit(tx4),
                    },
                },
            },
        },
    }
}
```

### Transaction API (`src/zedqlite/zedqlite_txn.zed`)

| Function | Purpose |
|---|---|
| `zedqlite_begin_txn(db)` | Begins a linear `ZedqliteTxn` (`#err` if closed or already in a transaction) |
| `zedqlite_txn_exec(tx, sql)` | Runs SQL statements -> `#txnOk(txn, rows) \| #txnErr(txn, msg)` |
| `zedqlite_txn_query(tx, sql, params)` | Runs one parameterized statement -> `#txnRows(txn, rows, col_names) \| #txnQueryErr(txn, msg)` |
| `zedqlite_txn_savepoint(tx, name)` | Opens a nested named savepoint -> `#txnSpOk(txn) \| #txnSpErr(txn, msg)` |
| `zedqlite_txn_release(tx, name)` | Releases a savepoint and any inner savepoints |
| `zedqlite_txn_rollback_to(tx, name)` | Rolls back pages + schema to `name` while keeping `name` active |
| `commit(tx)` | Commits and consumes `tx`, returning `ZedqliteDb \| #err(Utf8String)` |
| `rollback(tx)` | Rolls back and consumes `tx`, returning pre-transaction `ZedqliteDb` |
| `onAbort(tx)` / `zedqlite_txn_on_abort(tx)` | Step-2 abnormal stop-release auto-rollback cleanup handler |
| `zedqlite_txn_{is_active,savepoint_depth,stmts_executed,changes,last_insert_rowid}(tx)` | Passthrough inspectors returning `(tx, value)` |

---

## 5. DB-Backed `Map` Collections (`ZedqliteMapStore` & `with store(...)`)

`src/zedqlite/zedqlite_store.zed` backs a Map-like key/value collection directly with a real
SQLite 3 table and unique B-tree autoindex:

```sql
CREATE TABLE IF NOT EXISTS <table> (
    id INTEGER PRIMARY KEY,
    k  TEXT NOT NULL UNIQUE,
    v  TEXT NOT NULL
);
```

All queries use validated table identifiers (`[A-Za-z_][A-Za-z0-9_]*`, non-`sqlite_*`) and
parameterized prepared statements (safe against SQL injection for arbitrary quotes, newlines, or
empty keys).

### Declarative `with store(zedqlite(...))` & `ZedqliteMapStore` CRUD

```zed
import src.zedqlite.zedqlite_store.{
    zedqlite,
    zedqlite_store_close,
    zedqlite_store_export_bytes,
    zedqlite_store_from_map,
    zedqlite_store_integrity_ok,
    zedqlite_store_open,
    zedqlite_store_open_bytes,
};

example_map_store() -> Utf8String | #err(Utf8String) {
    // Declarative store facet descriptor
    spec = zedqlite("app_config");
    seed: Map(Utf8String, Utf8String) = Map().set("theme", "dark").set("lang", "en") with store(spec);

    // Materialize into an indexed SQLite-backed Map store
    match zedqlite_store_from_map(seed, spec) {
        #err(e) -> #err(e),
        s0 -> {
            // Map-style indexed lookups and updates backed by SQLite B-trees
            s1 = s0.set("region", "us-west").set("theme", "solarized");
            val = match s1.get("theme") { #notFound -> "", v -> v };
            ok = s1.contains("region") && s1.len == 3 && zedqlite_store_integrity_ok(s1);

            // Round-trip via authentic .sqlite binary bytes
            raw = zedqlite_store_export_bytes(s1);
            _ = zedqlite_store_close(s1);
            match zedqlite_store_open_bytes(raw, spec) {
                #err(e) -> #err(e),
                s2 -> {
                    res = if ok then val else "integrity_failed";
                    _ = zedqlite_store_close(s2);
                    res
                },
            }
        },
    }
}
```

### Transactional Store Operations (Direct & Linear `ZedqliteStoreTxn`)

`ZedqliteMapStore` supports both direct transactional methods (`s.begin`, `s.commit`, `s.rollback`,
`s.savepoint(name)`, `s.release(name)`, `s.rollback_to(name)`) and linear enforced-outcome store
transactions via `ZedqliteStoreTxn`:

```zed
type ZedqliteStoreTxn = ZedqliteStoreTxnState
    with mustConsume(by: [zedqlite_store_commit, zedqlite_store_rollback], else: "rollback")
    with onAbort(zedqlite_store_on_abort);
```

```zed
import src.zedqlite.zedqlite_store.{
    ZedqliteMapStore,
    zedqlite_store_begin_txn,
    zedqlite_store_commit,
    zedqlite_store_rollback,
    zedqlite_store_txn_get,
    zedqlite_store_txn_remove,
    zedqlite_store_txn_set,
};

atomic_store_update(store: ZedqliteMapStore) -> ZedqliteMapStore | #err(Utf8String) {
    match zedqlite_store_begin_txn(store) {
        #err(e) -> #err(e),
        stx0 -> {
            stx1 = zedqlite_store_txn_set(stx0, "k1", "v1");
            stx2 = zedqlite_store_txn_set(stx1, "k2", "v2");
            (stx3, cur) = zedqlite_store_txn_get(stx2, "k1");
            match cur {
                #notFound -> zedqlite_store_rollback(stx3),
                _ -> {
                    stx4 = zedqlite_store_txn_remove(stx3, "stale_key");
                    zedqlite_store_commit(stx4)
                },
            }
        },
    }
}
```

### Store API (`src/zedqlite/zedqlite_store.zed`)

| Function / Method | Purpose |
|---|---|
| `zedqlite(table)` | Builds a `ZedqliteStoreSpec` for `with store(zedqlite("table"))` |
| `zedqlite_store_open(spec)` / `zedqlite_store_open_table(table)` | Opens a fresh in-memory `ZedqliteMapStore` |
| `zedqlite_store_open_db(db, spec)` | Attaches a `ZedqliteMapStore` to an existing `ZedqliteDb` |
| `zedqlite_store_from_map(seed, spec)` | Seeds a `ZedqliteMapStore` atomically from a `Map(Utf8String, Utf8String)` |
| `zedqlite_store_open_bytes(raw, spec)` / `zedqlite_store_export_bytes(s)` | Imports / exports authentic `.sqlite` binary images |
| `s.get(k)`, `s.set(k, v)`, `s.remove(k)`, `s.contains(k)`, `s.len`, `s.keys`, `s.entries`, `s.to_map` | Indexed SQLite-backed Map methods (also available as `zedqlite_store_*` free functions) |
| `s.begin`, `s.commit`, `s.rollback`, `s.savepoint(name)`, `s.release(name)`, `s.rollback_to(name)` | Direct rollback-journal transaction methods on `ZedqliteMapStore` |
| `zedqlite_store_begin_txn(s)`, `zedqlite_store_txn_{set,remove,get,contains,len,keys}`, `zedqlite_store_{commit,rollback,on_abort}` | Linear `mustConsume` + `onAbort` store transaction API (`ZedqliteStoreTxn`) |
| `zedqlite_store_integrity_ok(s)` / `zedqlite_store_close(s)` | Runs `PRAGMA integrity_check;` / closes backing database |

---

## 6. SQL Injection & Taint Safety (`with taint(#clean)` & `@sanitizer`)

`zedqlite` enforces Zed's compile-time taint noninterference model (`#clean < #untrusted`) so
SQL injection via string concatenation is rejected at compile time with `E_TAINT_PARAM_VIOLATION`:

- **SQL sinks require `with taint(#clean)`:** `zedqlite_exec`, `zedqlite_prepare`,
  `zedqlite_txn_exec`, `zedqlite_txn_query`, `zedqlite_txn_savepoint`/`release`/`rollback_to`,
  `zedqlite(table)`, `zedqlite_store_open_table(table)`, and the `table` fields of
  `ZedqliteStoreSpec`, `ZedqliteMapStore`, and `ZedqliteStoreTxnState` all require
  `Utf8String with taint(#clean)`. Concatenating `#untrusted` input into SQL command text fails
  compile-time checking with `E_TAINT_PARAM_VIOLATION`.
- **Bound parameter slots accept `#untrusted` safely without `@sanitizer`:**
  `zedqlite_bind_value`, `zedqlite_bind_text`, `zedqlite_bind_int`, `zedqlite_bind_real`,
  `zedqlite_bind_blob`, `zedqlite_bind_named`, `zedqlite_txn_query`'s `params` list, and
  `ZedqliteMapStore`'s `get`/`set`/`remove`/`contains` (plus `zedqlite_store_*` and
  `zedqlite_store_txn_*` wrappers) accept `#untrusted` values directly and route them exclusively
  into compiled VDBE parameter registers—never into SQL text.
- **Audited `@sanitizer` boundary (`src/zedqlite/zedqlite_sanitize.zed`):** When dynamic
  identifiers, savepoint names, or SQL literals must come from `#untrusted` input, only the
  audited `@sanitizer` functions below may lower `#untrusted` to `#clean`:

| `@sanitizer` Helper | Rules & Behavior |
|---|---|
| `zedqlite_sanitize_ident(raw)` | Validates `[A-Za-z_][A-Za-z0-9_]*` (`1..=64` B), rejects `sqlite_*` prefix, spaces, quotes, `;`, and NUL bytes |
| `zedqlite_quote_ident(raw)` | Rejects empty, `>128` B, or NUL bytes; wraps in `"..."` with embedded `"` escaped as `""` |
| `zedqlite_sanitize_savepoint(raw)` | Validates strict savepoint names (`[A-Za-z_][A-Za-z0-9_]*`, `1..=64` B, non-`sqlite_*`) |
| `zedqlite_sanitize_sql_literal(raw)` | Rejects NUL bytes; wraps in `'...'` with embedded `'` doubled to `''` |

```zed
import src.zedqlite.zedqlite.{
    ZedqliteDb,
    zedqlite_bind_text,
    zedqlite_column_text,
    zedqlite_finalize,
    zedqlite_prepare,
    zedqlite_step,
};
import src.zedqlite.zedqlite_sanitize.{zedqlite_sanitize_ident};
import src.zedqlite.zedqlite_store.{
    zedqlite_store_close,
    zedqlite_store_get,
    zedqlite_store_open_table,
    zedqlite_store_set,
};

lookup_user_bio(
    db: ZedqliteDb,
    user_name: Utf8String with taint(#untrusted),
) -> (ZedqliteDb, Utf8String) | #err(Utf8String) {
    // Clean SQL template + untrusted bound parameter (safe without @sanitizer)
    match zedqlite_prepare(db, "SELECT bio FROM users WHERE name = ?;") {
        #err(e) -> #err(e),
        st0 -> {
            st1 = zedqlite_bind_text(st0, 1, user_name);
            match zedqlite_step(db, st1) {
                #stepErr(e) -> {
                    _ = zedqlite_finalize(st1);
                    #err(e)
                },
                #stepRow(db2, st2) -> {
                    bio = zedqlite_column_text(st2, 0);
                    _ = zedqlite_finalize(st2);
                    (db2, bio)
                },
                #stepDone(db2, st2) -> {
                    _ = zedqlite_finalize(st2);
                    (db2, "")
                },
            }
        },
    }
}

store_tenant_note(
    raw_table: Utf8String with taint(#untrusted),
    raw_key: Utf8String with taint(#untrusted),
    raw_val: Utf8String with taint(#untrusted),
) -> Utf8String | #err(Utf8String) {
    // Dynamic table name MUST cross @sanitizer; keys & values stay untrusted
    match zedqlite_sanitize_ident(raw_table) {
        #err(e) -> #err(e),
        clean_tbl -> match zedqlite_store_open_table(clean_tbl) {
            #err(e) -> #err(e),
            s0 -> {
                s1 = zedqlite_store_set(s0, raw_key, raw_val);
                out = match zedqlite_store_get(s1, raw_key) { #notFound -> "", v -> v };
                _ = zedqlite_store_close(s1);
                out
            },
        },
    }
}
```

---

## 7. Running Tests & Benchmarks

### Type-check & Run RTG Test Suites

From the `libzed` repository root:

```bash
# Type-check all three RTG test suites
zedc check src/zedqlite/tests/zedqlite_rtg_tests.zed
zedc check src/zedqlite/tests/zedqlite_txn_store_rtg_tests.zed
zedc check src/zedqlite/tests/zedqlite_taint_sqli_rtg_tests.zed

# Run core SQLite engine tests (6 suites: DDL/DML, B-trees, joins, aggregates, WAL/journal, .sqlite bytes)
zedc run src/zedqlite/tests/zedqlite_rtg_tests.zed

# Run ZedqliteTxn (mustConsume + onAbort) & ZedqliteMapStore (with store) tests (4 suites)
zedc run src/zedqlite/tests/zedqlite_txn_store_rtg_tests.zed

# Run taint noninterference & @sanitizer SQLi defense tests (4 suites)
zedc run src/zedqlite/tests/zedqlite_taint_sqli_rtg_tests.zed
```

### Benchmark vs. System C `libsqlite3`

The comparative benchmark lives in `ZedPL/zed-benchmarks` under `benchmarks/zedqlite_vs_sqlite/`:

```bash
# From the ZedPL/zed-benchmarks repository root:
python3 benchmarks/zedqlite_vs_sqlite/run_benchmark.py
```

#### Verified Parity & Baseline Results (vs. `sqlite3 3.54.1`)

Across all 8 SQL workloads (`3,449` operations total), `zedqlite` produces **100% SHA-256
bit-identical output** (`2,370 B`, SHA-256 `f1730fe5dda0dfbec717e216c94b01962c115e818cfcbbf806d9235e57a84a7d`)
matching both C `libsqlite3 3.54.1` (`gcc -O3`) and Python `sqlite3 3.54.1`, with `0` Valgrind
errors and `0` leaks across all 10 RTG test suites:

| Workload | Ops | `zedqlite` Pure-RT (ms) | C `libsqlite3` (ms) | Python `sqlite3` (ms) | Output Parity |
|---|---:|---:|---:|---:|---|
| `create_table` (3 tables + 3 indexes) | 5 | 0.752 | 0.383 | 0.401 | Exact match |
| `bulk_insert` (20 reg + 1k acct + 1k ledger) | 2,020 | 281.409 | 2.812 | 8.151 | Exact match |
| `indexed_select` (500 PK + 100 sec + 200 uniq) | 800 | 112.541 | 2.097 | 8.991 | Exact match |
| `update` (300 PK + 50 indexed col) | 350 | 31.928 | 0.275 | 0.844 | Exact match |
| `delete` (150 PK + index maintenance) | 150 | 70.916 | 0.201 | 0.413 | Exact match |
| `join` (3-way INNER + LEFT JOIN, 5x) | 10 | 148.276 | 0.305 | 0.688 | Exact match |
| `group_by` (`COUNT`/`SUM`/`MIN`/`MAX` + `HAVING`, 10x) | 10 | 109.202 | 3.276 | 3.062 | Exact match |
| `txn_rollback` (`ZedqliteTxn` DML + DDL rollback) | 104 | 44.416 | 0.554 | 1.237 | Exact match |
| **Total** | **3,449** | **799.440** | **9.904** | **23.786** | **SHA-256 100% identical** |

---

## 8. Architecture & Module Layout (`src/zedqlite/`)

| Layer | Modules | Responsibilities |
|---|---|---|
| **Public APIs** | `zedqlite.zed`, `zedqlite_txn.zed`, `zedqlite_store.zed`, `zedqlite_sanitize.zed` | SQLite 3 facade, linear `mustConsume`/`onAbort` `ZedqliteTxn`, `with store(zedqlite(...))` `ZedqliteMapStore`, audited `@sanitizer` helpers |
| **SQL Frontend** | `lexer.zed`, `ast.zed`, `parser.zed`, `parser_ddl.zed`, `parser_expr.zed`, `parser_select.zed` | SQLite 3 SQL tokenizer and recursive-descent AST parser (DDL, DML, `SELECT`, joins, CTE/subqueries, expressions) |
| **Planner & Codegen** | `schema.zed`, `planner.zed`, `codegen.zed`, `vdbe.zed` | `sqlite_master` catalog loader, index-aware query planner, VDBE bytecode compiler & `EXPLAIN` |
| **VDBE Execution** | `vdbe_exec.zed`, `vdbe_ddl.zed`, `vdbe_dml.zed`, `vdbe_query.zed`, `vdbe_join.zed`, `vdbe_sort_agg.zed`, `vdbe_cursor.zed`, `vdbe_funcs.zed` | Register-based SQLite virtual machine, joins, sorting, `GROUP BY`/`HAVING`, scalar & aggregate SQL functions |
| **Values & Records** | `value.zed`, `value_fmt.zed`, `varint.zed`, `record.zed` | 5 storage classes, Section 3.1 type affinities, 3-valued logic, SQLite Huffman varints & serial-type record codecs |
| **Storage Engine** | `format.zed`, `pager.zed`, `wal.zed`, `btree.zed`, `btree_page.zed`, `btree_cursor.zed`, `btree_index.zed` | Authentic `.sqlite` header/page format, copy-on-write rollback journal & savepoints, WAL frames, table & index B-trees |
| **Test Suites** | `tests/zedqlite_rtg_tests.zed`, `tests/zedqlite_txn_store_rtg_tests.zed`, `tests/zedqlite_taint_sqli_rtg_tests.zed` | 14 end-to-end pure-RT test suites covering SQL, B-trees, `.sqlite` interop, `ZedqliteTxn`, `ZedqliteMapStore`, and compile-time `taint(#clean)` + `@sanitizer` SQLi defense |
