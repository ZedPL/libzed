# `libzed::db` — Persistent MVCC B+-Tree & Checksummed WAL / Compacting LSM-Tree

`libzed::db` (`src/db/`) provides pure-Zed, value-threaded transactional storage engines with
**zero ambient capabilities (`PortCaps = []`)**. Both engines exploit Zed's persistent structural
sharing for `O(1)` immutable snapshots and Perceus `RC == 1` in-place mutation when unshared.

Key storage engines and design invariants:
- **Persistent MVCC B+-Tree (`src/db/mvcc_bptree.zed`):**
  - Order-32 B+-Tree (`#maxKeys -> 32`, `#splitMid -> 16`) with `O(log n)` point lookups
    (`mvcc_get`), `O(log n + k)` sorted range scans (`mvcc_range`), and `O(1)` zero-copy
    `MvccSnapshot` isolation.
  - Monotonic transaction IDs (`tx_id`) with atomic multi-op commits (`mvcc_commit_batch`) and
    no-op protection on absent deletes (deleting a missing key does not advance `tx_id`).
- **Checksummed WAL & Compacting LSM-Tree (`src/db/lsm_wal.zed`):**
  - Combines dual MVCC B+-Tree memtables (`mem_vals` + `mem_tombs`), immutable fence-pointed
    `SstRun` levels, and a 6-integer-per-record chained-CRC write-ahead log (`#magic = 0x5A454457`).
  - Fail-closed deterministic crash recovery (`wal_decode_and_verify`, `lsm_recover_wal`) rejects
    mid-stream or trailing corruption with explicit `WalError` atoms (`#badMagic`, `#badSeq`,
    `#badOp`, `#corruptWal`, `#truncatedWal`).
  - Automatic memtable flushing (`flush_threshold`) and `O(n)` multi-run SSTable compaction
    (`compact_trigger`, `lsm_compact`) dropping shadowed keys and obsolete tombstones.

---

## 1. Quick Start — Persistent MVCC B+-Tree & `O(1)` Snapshot Isolation

```zed
PortCaps = [];

import src.db.mvcc_bptree.{
    mvcc_commit_batch,
    mvcc_get,
    mvcc_len,
    mvcc_new,
    mvcc_put,
    mvcc_range,
    mvcc_snap_get,
    mvcc_snap_tx_id,
    mvcc_snapshot,
    mvcc_tx_id,
};

example_mvcc_bptree() -> (int, int, int, bool) {
    db0 = mvcc_new();
    db1 = mvcc_put(mvcc_put(db0, 10, 100), 20, 200);

    // O(1) zero-copy immutable snapshot at tx_id == 2
    snap = mvcc_snapshot(db1);

    // Atomic batch commit advances tx_id by 1 for all operations together
    db2 = mvcc_commit_batch(db1, [#put(10, 999), #put(30, 300), #del(20)]);

    snap_v10 = match mvcc_snap_get(snap, 10) {
        #missing -> -1,
        #found(v) -> v,
    };
    live_v10 = match mvcc_get(db2, 10) {
        #missing -> -1,
        #found(v) -> v,
    };
    r = mvcc_range(db2, 10, 30);
    isolated = mvcc_snap_tx_id(snap) == 2 && mvcc_tx_id(db2) == 3 && mvcc_len(db2) == 2;
    (snap_v10, live_v10, r.len, isolated)
}
```

---

## 2. Checksummed WAL, Compacting LSM-Tree & Crash Recovery

```zed
PortCaps = [];

import src.db.lsm_wal.{
    lsm_compact,
    lsm_delete,
    lsm_flush,
    lsm_get,
    lsm_new,
    lsm_put,
    lsm_range,
    lsm_recover_wal,
    lsm_snap_get,
    lsm_snapshot,
    lsm_sst_count,
    lsm_wal_bytes,
};

example_lsm_wal_recovery() -> (int, int, int, bool) {
    e0 = lsm_new(4, 3);
    e1 = lsm_put(lsm_put(lsm_put(e0, 1, 10), 2, 20), 3, 30);
    snap = lsm_snapshot(e1);

    // Overwrite key 2, delete key 1, flush to SSTable, then compact
    e2 = lsm_compact(lsm_flush(lsm_delete(lsm_put(e1, 2, 25), 1)));

    // Deterministic crash recovery from the chained-CRC WAL stream
    wal = lsm_wal_bytes(e2);
    recovered_v2 = match lsm_recover_wal(wal, 4, 3) {
        #err(_) -> -1,
        #ok(rebuilt) -> match lsm_get(rebuilt, 2) {
            #missing -> -1,
            #found(v) -> v,
        },
    };
    snap_v1 = match lsm_snap_get(snap, 1) {
        #missing -> -1,
        #found(v) -> v,
    };
    scan = lsm_range(e2, 1, 3);
    (snap_v1, recovered_v2, lsm_sst_count(e2), scan.len == 2)
}
```

---

## 3. Public API Reference

### Persistent MVCC B+-Tree (`src/db/mvcc_bptree.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `BpNode` | `#leaf(keys: [int], vals: [int]) \| #branch(keys: [int], children: [BpNode])` |
| `BpLookup` / `KvPair` | `#found(val: int) \| #missing`; `struct KvPair { key: int, val: int }` |
| `MvccWriteOp` | `#put(key: int, val: int) \| #del(key: int)` |
| `MvccDb` / `MvccSnapshot` | Value-typed MVCC database handle and `O(1)` immutable snapshot sharing `root` |
| `mvcc_new()`, `mvcc_len(db)`, `mvcc_tx_id(db)`, `mvcc_height(db)` | Construction and structural metadata inspection |
| `mvcc_snapshot(db)`, `mvcc_snap_len(snap)`, `mvcc_snap_tx_id(snap)` | Capture and inspect an `O(1)` zero-copy snapshot |
| `mvcc_get(db, key)` / `mvcc_snap_get(snap, key)` | `-> BpLookup` — `O(log n)` point lookup |
| `mvcc_range(db, lo, hi)` / `mvcc_snap_range(snap, lo, hi)` / `mvcc_all(db)` | `-> [KvPair]` — sorted inclusive range scan `[lo, hi]` or full scan |
| `mvcc_put(db, key, val)` / `mvcc_delete(db, key)` / `mvcc_commit_batch(db, ops)` | Persistent mutations advancing `tx_id` by `1` per commit |

### Checksummed WAL & Compacting LSM-Tree (`src/db/lsm_wal.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `WalOp` / `WalRecord` | `#put \| #del`; `struct { seq, op, key, val, crc }` |
| `WalError` / `WalDecodeRes` | `#corruptWal \| #truncatedWal \| #badSeq \| #badMagic \| #badOp`; `#ok(records: [WalRecord]) \| #err(reason: WalError)` |
| `SstRun` / `LsmLookup` / `LsmRecoverRes` | Immutable fence-pointed SSTable run; `#found(val: int) \| #missing`; `#ok(engine: LsmEngine) \| #err(reason: WalError)` |
| `LsmEngine` / `LsmSnapshot` | Persistent LSM engine (dual MVCC memtables, SSTables, chained-CRC WAL) and `O(1)` immutable snapshot |
| `wal_compute_crc(prev_crc, seq, op_code, key, val)` | Chained per-record WAL checksum |
| `wal_decode_and_verify(wal)` | `-> WalDecodeRes` — fail-closed WAL verification & decoding |
| `lsm_new(flush_threshold, compact_trigger)` | Creates an `LsmEngine` with configurable flush & compaction thresholds |
| `lsm_sst_count(eng)`, `lsm_mem_len(eng)`, `lsm_wal_bytes(eng)` | Inspect SSTable run count, active memtable entries, and raw WAL stream |
| `lsm_snapshot(eng)`, `lsm_snap_get(snap, key)` | `O(1)` snapshot capture and point lookup |
| `lsm_put(eng, key, val)`, `lsm_delete(eng, key)`, `lsm_flush(eng)`, `lsm_compact(eng)` | WAL-logged writes, tombstone deletes, memtable flush, and SSTable compaction |
| `lsm_get(eng, key)` / `lsm_range(eng, lo, hi)` | Point lookup and sorted range scan honoring tombstones across memtable + SSTables |
| `lsm_recover_wal(wal, flush_threshold, compact_trigger)` | `-> LsmRecoverRes` — deterministic crash-replay from a verified WAL stream |

---

## 4. Submodule & Contents Map (`src/db/`)

| File | Role & Contents |
|---|---|
| `src/db/mvcc_bptree.zed` | Order-32 persistent MVCC B+-Tree (`MvccDb`, `MvccSnapshot`, point/range scans, atomic batch commits) |
| `src/db/lsm_wal.zed` | Chained-CRC WAL (`0x5A454457`), dual-memtable LSM engine (`LsmEngine`, `LsmSnapshot`), SSTable flush/compaction, crash recovery |
| `src/db/tests/db_mvcc_lsm_tests.zed` | Unit & edge-case coverage suite for `mvcc_bptree.zed` and `lsm_wal.zed` |
| `src/db/tests/db_negative_controls_tests.zed` | Fail-closed negative controls for mid-stream WAL tampering (`#badMagic`, `#badSeq`, `#badOp`, `#corruptWal`, `#truncatedWal`) and deep MVCC snapshot isolation |

---

## 5. Running Tests

From the `libzed` repository root:

```bash
# Type-check both storage engine test suites
zedc check src/db/tests/db_mvcc_lsm_tests.zed
zedc check src/db/tests/db_negative_controls_tests.zed

# Run both storage engine test suites
zedc test src/db/tests/db_mvcc_lsm_tests.zed
zedc test src/db/tests/db_negative_controls_tests.zed
```
