# `libzed::sim` — Deterministic VOPR Simulation & Fault-Injection Framework

`sim` is a pure-Zed, zero-dependency deterministic simulation testing (DST / VOPR-style) toolkit
inside `libzed` (`src/sim/`). It requires **zero ambient capabilities (`PortCaps = []`)** and
enables bit-identical multi-seed replay of distributed systems, storage engines, and network
protocols under controlled fault injection.

Key design invariants:

1. **Seed-driven determinism (`SimRng` + `SimEngine`):** Keyed SplitMix64 streams (`sim_rng_new`,
   `sim_rng_derive`), closed 10-variant `FaultKind` bitmasks (`FaultMask`), an `O(log N)` binary
   min-heap scheduler (`SimQueue`), and canonical 64-bit trace digests (`sim_trace_digest`) ensure
   identical seeds produce bit-identical fault schedules across runs and optimization tiers.
2. **Monotonic clock under wall-clock skew (`SimClock`):** `sim_clock_mono` is strictly
   non-decreasing even when `#clockSkew` injects negative `wall_offset_ms` jumps into
   `sim_clock_wall`.
3. **Torn-write WAL storage double (`VfsDouble`):** Explicitly separates volatile `pending` page
   cache from `durable` storage, models `fsync()`, sector-aligned torn writes on power loss,
   `#transactional` vs `#idempotent` WAL replay, and zero-leak open file-descriptor accounting
   (`vfs_double_open_resources == 0`).
4. **Bounded adversarial network fabric (`NetDouble`) & 1-minimal trace shrinking (`ddmin_shrink`):**
   Simulates bidirectional partitions, drop/delay/reorder/duplicate/corrupt faults with bounded
   queues, and deterministically shrinks failing `[FaultEvent]` traces to verified 1-minimal
   reproducers via Zeller's delta-debugging algorithm.

---

## 1. Quick Start — Deterministic Schedule Generation & Monotonic Clock

```zed
PortCaps = [];

import src.sim.engine.{
    sim_clock_mono,
    sim_clock_wall,
    sim_engine_gen_schedule,
    sim_engine_new,
    sim_engine_schedule,
    sim_engine_step,
    sim_trace_digest,
};
import src.sim.faults.{sim_config_default};

example_deterministic_replay() -> bool {
    cfg = sim_config_default(42);
    trace_a = sim_engine_gen_schedule(cfg, 32);
    trace_b = sim_engine_gen_schedule(cfg, 32);
    same_digest = sim_trace_digest(trace_a) == sim_trace_digest(trace_b);

    // Monotonic time never moves backward even under negative wall-clock skew
    e0 = sim_engine_new(cfg);
    e1 = sim_engine_schedule(e0, 50, 0, #clockSkew, 0, -200);
    match sim_engine_step(e1) {
        #empty -> false,
        #stepLimit -> false,
        (_, e2) -> same_digest
            && sim_clock_mono(e2.clock) == 50
            && sim_clock_wall(e2.clock) == -150,
    }
}
```

---

## 2. Torn-Write WAL Crash Recovery (`VfsDouble`) & Network Fabric (`NetDouble`)

```zed
PortCaps = [];

import src.sim.faults.{fault_mask_from, sim_config_default, sim_rng_new};
import src.sim.net_double.{
    net_double_deliver_due,
    net_double_heal,
    net_double_new,
    net_double_partition,
    net_double_send,
};
import src.sim.vfs_double.{
    WalRecord,
    vfs_double_close,
    vfs_double_crash_power_loss,
    vfs_double_fsync,
    vfs_double_new,
    vfs_double_open,
    vfs_double_open_resources,
    vfs_double_read_durable,
    vfs_double_recover_wal,
    vfs_double_wal_append,
    vfs_page_checksum,
};

example_vfs_and_net_doubles() -> bool {
    // 1. VFS double: fsynced WAL survives simulated power loss & torn-write crash
    v0 = vfs_double_new(65536, 512);
    (fd, v1) = vfs_double_open(v0, 1);
    payload = [10, 20, 30, 40];
    rec = WalRecord(
        tx_id: 1,
        idempotency_key: 101,
        page_id: 1,
        payload:,
        checksum: vfs_page_checksum(payload),
    );
    vfs_ok = match vfs_double_wal_append(v1, rec, true) {
        #diskFull -> false,
        v2 -> {
            v3 = vfs_double_fsync(v2);
            if fd < 1 { false } else { match vfs_double_close(v3, fd) {
                #badFd -> false,
                v4 -> {
                    (v5, _) = vfs_double_crash_power_loss(v4, sim_rng_new(7), true);
                    (v6, replayed) = vfs_double_recover_wal(v5, #idempotent);
                    match vfs_double_read_durable(v6, 1) {
                        #notFound -> false,
                        bytes -> replayed == 1
                            && bytes == payload
                            && vfs_double_open_resources(v6) == 0,
                    }
                },
            } }
        },
    };

    // 2. Network double: partition blocks traffic; healing allows chronological delivery
    cfg = sim_config_default(99) with {
        fault_mask = fault_mask_from([#delay]),
        fault_rate_ppm = 0,
    };
    n0 = net_double_partition(net_double_new(64), 0, 1);
    n1 = net_double_heal(n0, 0, 1);
    net_ok = match net_double_send(n1, 10, 0, 1, [1, 2, 3], cfg, sim_rng_new(99)) {
        #queueFull -> false,
        (n2, _) -> {
            (delivered, _) = net_double_deliver_due(n2, 100);
            delivered.len == 1
        },
    };

    vfs_ok && net_ok
}
```

---

## 3. Delta-Debugging 1-Minimal Trace Shrinking (`ddmin_shrink`)

```zed
PortCaps = [];

import src.sim.engine.{sim_engine_gen_schedule};
import src.sim.faults.{FaultEvent, sim_config_default};
import src.sim.shrink.{ddmin_shrink};

has_crash_event(trace: [FaultEvent]) -> bool = loop i {
    initial .found = false;
    while i < trace.len && !found;
    found' = trace[i].kind == #crash;
}.found;

example_ddmin_shrink() -> bool {
    trace = sim_engine_gen_schedule(sim_config_default(12345), 32);
    res = ddmin_shrink(trace, has_crash_event);
    !res.reproduces || (res.is_one_minimal && res.shrunk_len == 1)
}
```

---

## 4. Public API Reference

### Faults, PRNG & Configuration (`src/sim/faults.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `FaultKind` | `#drop \| #delay \| #reorder \| #corrupt \| #partition \| #crash \| #tornWrite \| #diskFull \| #clockSkew \| #eintr` | Closed 10-variant fault atom union (`FAULT_BIT`, `FAULT_KIND_CODE`) |
| `FaultMask` | `struct FaultMask { bits: int[0..=1023] = 0 }` | Bitmask of enabled `FaultKind` variants |
| `SimRng` | `struct SimRng { state: int = 0 }` | Immutable SplitMix64 pseudorandom generator state |
| `SimConfig` | `struct SimConfig { seed, fault_mask, fault_rate_ppm, max_steps, max_delay_ms, sector_size, max_disk_bytes, max_net_queue, clock_skew_max_ms }` | Complete simulation configuration |
| `FaultEvent` | `struct FaultEvent { seq, at_ms, node_id: int[0..], kind: FaultKind, target_id, arg: int }` | Immutable chronological trace entry |
| `fault_mask_{empty,all,with,without,from,has}` | Bitmask constructors & membership test | Construct and inspect `FaultMask` sets |
| `fault_kind_from_index` / `fault_kind_code` | `(idx: int[0..=9]) -> FaultKind` / `(kind: FaultKind) -> int[0..=9]` | Total bijective mapping between `FaultKind` and `0..=9` |
| `sim_rng_{new,derive,next_u64,range,chance_ppm}` | SplitMix64 constructors & unbiased samplers | Deterministic value-threaded PRNG operations |
| `sim_config_default` / `sim_config_chaotic` | `(seed: int) -> SimConfig` | Default (`15%` fault rate) and high-intensity chaos (`35%`) configs |

### Simulation Engine & Clock (`src/sim/engine.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `SimClock` | `struct SimClock { mono_ms: int[0..] = 0, wall_offset_ms: int = 0 }` | Monotonic + skewable wall clock |
| `SimScheduledEvent` / `SimQueue` | `struct SimQueue { heap: [SimScheduledEvent], next_seq: int[0..] }` | `O(log N)` binary min-heap event queue |
| `SimEngine` | `struct SimEngine { cfg, clock, rng, queue, trace, steps }` | Value-threaded VOPR simulation engine state |
| `sim_clock_{new,mono,wall,advance,inject_skew}` | Clock constructors, readers & updaters | Advance monotonic time or inject wall-clock skew |
| `sim_queue_{new,len,is_empty,push,pop}` | Min-heap queue operations (`pop -> (SimScheduledEvent, SimQueue) \| #empty`) | Chronological tie-broken event scheduling |
| `sim_engine_new` / `sim_engine_schedule` | `(cfg: SimConfig) -> SimEngine` / `(eng, delay_ms, node_id, kind, target_id, arg) -> SimEngine` | Create engine and schedule future events |
| `sim_engine_step` | `(eng: SimEngine) -> (FaultEvent, SimEngine) \| #empty \| #stepLimit` | Dispatches next event, advances clock, appends to `trace` |
| `sim_engine_gen_schedule` | `(cfg: SimConfig, event_count: int[0..]) -> [FaultEvent]` | Generates a deterministic schedule of `event_count` fault events |
| `sim_trace_digest` / `sim_run_multi_seed` | `(trace: [FaultEvent]) -> int` / `(base_seed, seed_count, events_per_seed, cfg_template) -> [int]` | Canonical 64-bit trace digest and multi-seed batch runner |

### Storage VFS Double (`src/sim/vfs_double.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `DurabilityMode` | `type DurabilityMode = #transactional \| #idempotent` | WAL replay semantics on recovery |
| `WalRecord` | `struct WalRecord { tx_id, idempotency_key, page_id: int[0..], payload: [int], checksum: int }` | Checksummed write-ahead log record |
| `VfsDouble` | `struct VfsDouble { durable, pending, pending_ids, wal_durable, wal_pending, applied_keys, open_fds, ... }` | Simulated page cache, WAL, disk quota, and FD tracker |
| `vfs_page_checksum` / `vfs_double_verify_checksum` | `(data: [int]) -> int` / `(data: [int], expected_checksum: int) -> bool` | Deterministic page checksum & verification |
| `vfs_double_{new,open,close,open_resources}` | Lifecycle & FD tracking (`close -> VfsDouble \| #badFd`) | Create VFS double and verify zero open FD leaks |
| `vfs_double_write_buffered` | `(v, page_id, data, inject_disk_full, inject_eintr) -> VfsDouble \| #diskFull \| #eintr` | Buffers write in volatile `pending` cache |
| `vfs_double_fsync` | `(v: VfsDouble) -> VfsDouble` | Flushes `pending` pages and `wal_pending` to durable storage |
| `vfs_double_wal_append` | `(v: VfsDouble, rec: WalRecord, sync_immediately: bool) -> VfsDouble \| #diskFull` | Appends a `WalRecord` (optionally syncing WAL immediately) |
| `vfs_double_crash_power_loss` | `(v: VfsDouble, rng: SimRng, inject_torn_write: bool) -> (VfsDouble, SimRng)` | Drops un-fsynced state and optionally injects a sector-aligned torn write |
| `vfs_double_recover_wal` | `(v: VfsDouble, mode: DurabilityMode) -> (VfsDouble, int[0..])` | Replays durable WAL records and returns `(recovered_vfs, replayed_count)` |
| `vfs_double_read_durable` | `(v: VfsDouble, page_id: int[0..]) -> [int] \| #notFound` | Reads durable page bytes |

### Network Double & Trace Shrinker (`src/sim/net_double.zed`, `src/sim/shrink.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `NetPacket` / `NetDouble` | In-flight packet & bounded fabric state with partition map and fault counters | Models deterministic adversarial networking |
| `net_double_{new,partition,heal,is_partitioned,pending_len}` | Fabric setup & bidirectional partition controls | Manage network partitions and inspect queue depth |
| `net_double_send` | `(net, now_ms, src, dst, payload, cfg, rng) -> (NetDouble, SimRng) \| #queueFull` | Enqueues packet with configured drop/delay/reorder/duplicate/corrupt faults |
| `net_double_deliver_due` | `(net: NetDouble, up_to_ms: int[0..]) -> ([NetPacket], NetDouble)` | Delivers all packets due `<= up_to_ms` in chronological order |
| `net_double_trace_digest` | `(pkts: [NetPacket]) -> int` | Canonical 64-bit digest over delivered packets |
| `ShrinkResult` | `struct ShrinkResult { minimal, original_len, shrunk_len, eval_count, reproduces, is_one_minimal }` | Delta-debugging minimization report |
| `ddmin_shrink` | `(trace: [FaultEvent], fails: [FaultEvent] -> bool) -> ShrinkResult` | Shrinks a failing trace to a 1-minimal reproducer (default budget) |
| `ddmin_shrink_with_budget` | `(trace: [FaultEvent], fails: [FaultEvent] -> bool, max_evals: int[2..]) -> ShrinkResult` | Budget-bounded delta-debugging shrinker |
| `ddmin_verify_one_minimal` | `(trace: [FaultEvent], fails: [FaultEvent] -> bool) -> (bool, int[0..])` | Independently verifies `fails(trace) && forall i, !fails(trace without i)` |

---

## 5. Submodule & Contents Map (`src/sim/`)

| File | Role | Contents |
|---|---|---|
| `src/sim/faults.zed` | Faults & PRNG | `FaultKind`, `FaultMask`, `SimRng` (SplitMix64), `SimConfig`, `FaultEvent`, `sim_config_default`, `sim_config_chaotic` |
| `src/sim/engine.zed` | VOPR Scheduler | `SimClock`, `SimScheduledEvent`, `SimQueue` (min-heap), `SimEngine`, multi-seed schedule generator, `sim_trace_digest` |
| `src/sim/vfs_double.zed` | Storage Double | `DurabilityMode`, `WalRecord`, `VfsDouble`, buffered writes, `fsync`, torn-write crashes, WAL recovery, FD tracking |
| `src/sim/net_double.zed` | Network Double | `NetPacket`, `NetDouble`, bidirectional partitions, probabilistic fault injection, chronological delivery & digests |
| `src/sim/shrink.zed` | Trace Shrinker | `ShrinkResult`, Zeller's `ddmin_shrink`, `ddmin_shrink_with_budget`, `ddmin_verify_one_minimal` |
| `src/sim/parity_driver.zed` | Differential Parity | 5-check parity driver (`main() -> 11111`) verifying determinism, clock monotonicity, WAL, network, and ddmin |
| `src/sim/sim_test.zed` | Tests & PMU Benches | Core unit tests, `main()` parity entrypoint, and `bench_sim_{scheduler,vfs_wal,net_fabric}` PMU scaling kernels |
| `src/sim/tests/sim_coverage_tests.zed` | Branch Coverage | Exhaustive branch and edge-case coverage across all `src/sim/` modules including `parity_driver` |

---

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check all simulation modules and test suites
zedc check src/sim/faults.zed
zedc check src/sim/engine.zed
zedc check src/sim/vfs_double.zed
zedc check src/sim/net_double.zed
zedc check src/sim/shrink.zed
zedc check src/sim/sim_test.zed
zedc check src/sim/parity_driver.zed
zedc check src/sim/tests/sim_coverage_tests.zed

# Run unit tests, coverage tests, and parity drivers
zedc test src/sim/sim_test.zed
zedc test src/sim/tests/sim_coverage_tests.zed
zedc run src/sim/parity_driver.zed
zedc run src/sim/sim_test.zed
```
