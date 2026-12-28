# `libzed::cluster` — Timely Frontiers, Partitioned DBSP, CALM Barriers, Hash-Sync & Fault Recovery

`libzed::cluster` (`src/cluster/`) provides pure-Zed deterministic distributed dataflow and cluster coordination primitives. It has **zero ambient capabilities (`PortCaps = []`)** and requires no capability grants in [`zed.manifest`](../../zed.manifest).

The package unifies five composable protocols:
1. **`frontier`:** Naiad Timely partially-ordered progress timestamps `(epoch, loop_iter)`, antichain frontiers, and fail-closed pointstamp capability tracking.
2. **`partition`:** Deterministic consistent-hash and range-partitioned DBSP Z-set delta reduction guaranteeing bit-identical `1-worker == P-worker` output.
3. **`calm`:** CALM Theorem (Consistency As Logical Monotonicity) operator classification and `O(V + E)` minimal coordination barrier placement with fail-closed unstratified cycle rejection.
4. **`hash_sync`:** 2-phase content-addressed missing-hash ZIR shipping protocol (`0` bytes transferred on warm caches; fail-closed `#digestMismatch` on tamper).
5. **`faults`:** Explicit `#lost` worker fault handling, quorum/degraded-mode health evaluation, durable frontier checkpointing, and deterministic replay recovery.

### Key Design Invariants

- **Antichain & Capability Soundness:** `Frontier` maintains only pairwise-incomparable minimal `ProgressTime` elements; `cap_update` rejects negative capability counts fail-closed (`#negativeCapability`).
- **Worker-Count Invariance (`1 == 4 == 8`):** `cluster_reduce_deltas` produces canonical sorted, zero-weight-pruned `[KeyWeight]` Z-sets that are bit-identical across any valid worker count and partition scheme (`#consistentHash` or `#range`).
- **Minimal Coordination (CALM):** Monotone operators (`#map`, `#filter`, `#union`, `#equijoin`, `#posProject`) require zero coordination barriers; `plan_calm_barriers` inserts barriers only at `#nonMonotone` boundaries (`#negate`, `#antijoin`, `#aggregate`, `#distinct`, `#topk`) and rejects unstratified cycles with `#unstratifiedCycle`.
- **Fail-Closed Content Sync & Quorum:** `phase2_verify_and_install` verifies every payload digest before installing it into `WorkerCache`; `recover_from_lost` rejects quorum loss with `#noQuorum` and replays only post-checkpoint deltas deterministically.

---

## 1. Quick Start — Timely Frontiers & Bit-Identical Partitioned DBSP Reduction

Track partially-ordered timestamps and capabilities, then verify bit-identical Z-set consolidation across 1-worker and 4-worker topologies.

```zed
import src.cluster.frontier.{
    cap_frontier,
    cap_tracker_new,
    cap_update,
    frontier_dominates,
    time_advance_epoch,
    time_advance_iter,
    time_cmp,
    time_new,
};
import src.cluster.partition.{ZDelta, cluster_reduce_deltas};

example_frontier_and_partition() -> bool {
    t00 = time_new(0, 0);
    t01 = time_advance_iter(t00);
    t10 = time_advance_epoch(t00);
    t11 = time_new(1, 1);

    // (0, 1) and (1, 0) are incomparable in the product order
    ord_ok = time_cmp(t00, t01) == #lt && time_cmp(t01, t10) == #incomparable;

    tr0 = cap_tracker_new();
    tr1 = cap_update(tr0, t01, 1) else #negativeCapability -> @sentinel tr0;
    tr2 = cap_update(tr1, t10, 1) else #negativeCapability -> @sentinel tr1;
    tr3 = cap_update(tr2, t01, -1) else #negativeCapability -> @sentinel tr2;
    f = cap_frontier(tr3);
    frontier_ok = f.minimal.len == 1 && frontier_dominates(f, t11) && !frontier_dominates(f, t01);

    // Z-set deltas: key 30 cancels (+4 - 4 = 0) and is pruned
    deltas = [
        ZDelta(key: 10, weight: 3, time: t10),
        ZDelta(key: 10, weight: -1, time: t10),
        ZDelta(key: 30, weight: 4, time: t10),
        ZDelta(key: 30, weight: -4, time: t10),
        ZDelta(key: 7, weight: 9, time: t10),
    ];
    r1 = cluster_reduce_deltas(deltas, 1, #consistentHash) else #invalidWorkers -> @sentinel [];
    r4 = cluster_reduce_deltas(deltas, 4, #consistentHash) else #invalidWorkers -> @sentinel [];
    parity_ok = r1.len == 2 && r4.len == 2 && r1[0].key == 7 && r4[1].weight == 2;

    ord_ok && frontier_ok && parity_ok
}
```

---

## 2. Quick Start — CALM Barriers, 2-Phase Hash-Sync & `#lost` Recovery

Plan minimal coordination barriers on a dataflow DAG, ship only missing content-addressed ZIR units to a worker cache, and recover deterministically from a `#lost` worker under quorum.

```zed
import src.cluster.calm.{BarrierPlan, DagNode, plan_calm_barriers};
import src.cluster.faults.{
    RecoveryReport,
    checkpoint_create,
    recover_from_lost,
    worker_execute_shard,
};
import src.cluster.frontier.{time_new};
import src.cluster.hash_sync.{
    ManifestOffer,
    UnitDigest,
    VerifiedPayload,
    WorkerCache,
    compute_unit_digest,
    phase1_diff_missing,
    phase2_verify_and_install,
    worker_cache_new,
};
import src.cluster.partition.{ZDelta, cluster_reduce_deltas};

example_calm_sync_and_faults() -> bool {
    // 1. CALM barrier planning: barrier placed only at #aggregate (node 2)
    dag = [
        DagNode(id: 0, op: #map, inputs: []),
        DagNode(id: 1, op: #filter, inputs: [0]),
        DagNode(id: 2, op: #aggregate, inputs: [1]),
    ];
    calm_ok = match plan_calm_barriers(dag) {
        (#invalidGraph | #unstratifiedCycle) -> false,
        plan -> !plan.coordination_free && plan.barrier_nodes.len == 1 && plan.barrier_nodes[0] == 2,
    };

    // 2. 2-phase hash-sync: cold fetch -> warm 0-missing diff
    words = [101, 202, 303];
    dig = compute_unit_digest(1, words);
    offer = ManifestOffer(epoch: 1, units: [UnitDigest(unit_id: 1, digest: dig)]);
    c0 = worker_cache_new();
    cold = phase1_diff_missing(c0, offer);
    sync_ok = cold.missing_ids.len == 1
        && match phase2_verify_and_install(c0, [VerifiedPayload(unit_id: 1, expected_digest: dig, words:)]) {
            #digestMismatch -> false,
            c1 -> phase1_diff_missing(c1, offer).missing_ids.len == 0,
        };

    // 3. Explicit #lost fault handling & deterministic checkpoint replay
    t1 = time_new(1, 0);
    t2 = time_new(2, 0);
    ep1 = [ZDelta(key: 1, weight: 5, time: t1)];
    log = [ZDelta(key: 1, weight: 5, time: t1), ZDelta(key: 1, weight: -2, time: t2)];
    base = cluster_reduce_deltas(ep1, 4, #consistentHash) else #invalidWorkers -> @sentinel [];
    ckpt = checkpoint_create(1, base);
    lost_ok = worker_execute_shard(log, true) is #lost;
    rec_ok = match recover_from_lost(ckpt, log, 4, [2], #consistentHash) {
        (#invalidWorkers | #noQuorum) -> false,
        rep -> rep.recovered_epoch == 2
            && rep.replayed_deltas == 1
            && rep.health.mode == #degraded
            && rep.state.len == 1
            && rep.state[0].weight == 3,
    };

    calm_ok && sync_ok && lost_ok && rec_ok
}
```

---

## 3. Public API Reference

### Timely Frontiers & Capabilities (`src/cluster/frontier.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `ProgressTime` / `PartialOrd` | `struct { epoch: int, loop_iter: int }`; `#lt \| #eq \| #gt \| #incomparable` | Product-order timestamp and partial comparison result |
| `Frontier` / `PointstampEntry` / `CapabilityTracker` | Antichain `minimal: [ProgressTime]` and multiset capability table | Minimal progress frontier and live capability tracker |
| `time_new` / `time_advance_epoch` / `time_advance_iter` | Timestamp constructors & steppers | Builds or advances `(epoch, loop_iter)` timestamps |
| `time_cmp` / `time_le` / `time_lt` / `time_cmp_raw` / `time_le_raw` | Partial-order comparison functions | Compares timestamps in the Naiad product order |
| `frontier_empty()` / `frontier_insert(f, t)` / `frontier_dominates(f, t)` / `frontier_less_equal(a, b)` | Antichain operations | Maintains minimal antichains and dominance queries |
| `cap_tracker_new()` / `cap_update(tr, t, delta)` / `cap_frontier(tr)` | Capability accounting (`cap_update` returns `\| #negativeCapability`) | Tracks active pointstamps and derives current frontier |

### Partitioned DBSP Z-Sets (`src/cluster/partition.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `PartitionScheme` | `#consistentHash \| #range(min_key: int, max_key: int)` | Deterministic key routing strategies |
| `ZDelta` / `KeyWeight` / `WorkerShard` | Delta `(key, weight, time)`, consolidated `(key, weight)`, and shard batch | DBSP Z-set data types |
| `hash_key_mix(key)` / `route_key(key, workers, scheme)` | `-> int` / `-> int \| #invalidWorkers` | Deterministic worker routing |
| `partition_deltas(deltas, workers, scheme)` | `-> [WorkerShard] \| #invalidWorkers` | Partitions input deltas across `workers` shards |
| `consolidate_kw(sorted)` / `reduce_shard(deltas)` / `merge_zsets(a, b)` | `-> [KeyWeight]` | Sorts, merges, and prunes zero-weight Z-set entries |
| `cluster_reduce_deltas(deltas, workers, scheme)` | `-> [KeyWeight] \| #invalidWorkers` | End-to-end partitioned reduction (`1-worker == P-worker`) |

### CALM Barrier Placement (`src/cluster/calm.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `OpKind` | `#map \| #filter \| #union \| #equijoin \| #posProject \| #negate \| #antijoin \| #aggregate \| #distinct \| #topk` | Dataflow operator kinds |
| `Monotonicity` | `#monotone \| #nonMonotone` | CALM monotonicity class |
| `DagNode` / `BarrierPlan` / `FlatGraphIndex` | Graph node, planned barriers/strata (`coordination_free`), and CSR index | Dataflow DAG and minimal coordination plan |
| `op_monotonicity(op)` / `op_is_monotone(op)` | `(OpKind) -> Monotonicity` / `-> bool` | Classifies monotone vs. non-monotone operators |
| `plan_calm_barriers(nodes)` | `([DagNode]) -> BarrierPlan \| #invalidGraph \| #unstratifiedCycle` | `O(V + E)` minimal barrier & stratum planner |

### 2-Phase Content-Addressed Hash-Sync (`src/cluster/hash_sync.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `UnitDigest`, `ManifestOffer`, `MissingHashes`, `VerifiedPayload`, `WorkerCache` | Protocol messages and `O(1)` open-addressed worker digest cache | 2-phase missing-hash shipping state |
| `compute_unit_digest(unit_id, words)` | `(int, [int]) -> int` | Deterministic content digest for a ZIR unit |
| `worker_cache_new()` / `cache_contains(cache, digest)` | `-> WorkerCache` / `-> bool` | Initializes cache and checks digest presence in `O(1)` |
| `phase1_diff_missing(cache, offer)` | `(WorkerCache, ManifestOffer) -> MissingHashes` | Emits only digests absent from `cache` (`0 B` when warm) |
| `phase2_verify_and_install(cache, payloads)` | `(WorkerCache, [VerifiedPayload]) -> WorkerCache \| #digestMismatch` | Verifies every payload digest fail-closed before installing |

### `#lost` Fault Handling & Quorum Recovery (`src/cluster/faults.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `ClusterMode` | `#fullQuorum \| #degraded \| #noQuorum` | Cluster quorum health status |
| `Checkpoint`, `ClusterHealth`, `RecoveryReport` | Frontier snapshot, health summary, and replay outcome | Fault-recovery data structures |
| `worker_execute_shard(deltas, is_lost)` | `([ZDelta], bool) -> [KeyWeight] \| #lost` | Executes a shard or surfaces explicit `#lost` fault |
| `evaluate_quorum(total_workers, lost_workers)` | `(int, [int]) -> ClusterHealth \| #invalidWorkers` | Computes `#fullQuorum`, `#degraded`, or `#noQuorum` |
| `checkpoint_create(epoch, state)` | `(int, [KeyWeight]) -> Checkpoint` | Captures durable frontier state |
| `recover_from_lost(ckpt, replay_log, total_workers, lost_workers, scheme)` | `-> RecoveryReport \| #invalidWorkers \| #noQuorum` | Replays post-checkpoint deltas across surviving quorum workers |

---

## 4. Submodule & Contents Map (`src/cluster/`)

| File | Role | Description |
|---|---|---|
| `src/cluster/frontier.zed` | Core module | Naiad Timely partially-ordered timestamps, antichain frontiers, and capability tracker |
| `src/cluster/partition.zed` | Core module | Consistent-hash and range-partitioned DBSP Z-set delta reduction |
| `src/cluster/calm.zed` | Core module | CALM monotonicity classification, minimal barrier placement, and cycle rejection |
| `src/cluster/hash_sync.zed` | Core module | 2-phase content-addressed missing-hash ZIR shipping protocol |
| `src/cluster/faults.zed` | Core module | Explicit `#lost` handling, quorum evaluation, checkpointing, and deterministic replay |
| `src/cluster/bench_pmu.zed` | PMU benchmark | Hardware-PMU `1x -> 8x` scaling benchmarks (`O(1)` frontier + `O(n)` partition/CALM/sync) |
| `src/cluster/parity_driver.zed` | Parity driver | Standalone 4-way differential parity driver (`main() -> int`, returns `4`) |
| `src/cluster/cluster_test.zed` | Unit tests | Exhaustive 5-suite unit & negative-control suite (`main() -> int`, returns `5`) |
| `src/cluster/tests/cluster_cover_tests.zed` | Coverage tests | Edge-branch coverage suite across all production modules and drivers |

---

## 5. Running Tests

From the `libzed` repository root:

```bash
# Type-check test suites and parity driver
zedc check src/cluster/cluster_test.zed
zedc check src/cluster/tests/cluster_cover_tests.zed
zedc check src/cluster/parity_driver.zed

# Run unit tests, coverage tests, and 4-way parity driver
zedc run src/cluster/cluster_test.zed
zedc run src/cluster/tests/cluster_cover_tests.zed
zedc run src/cluster/parity_driver.zed

# Run hardware-PMU scaling benchmarks
ZED_BENCH_REQUIRE_PMU=1 zedc bench --dot-assign --require-pmu src/cluster/bench_pmu.zed
```
