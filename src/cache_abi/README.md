# `libzed::cache_abi` — Content-Addressed Build Cache, `.zedi` Cutoff & C-ABI Handle Table

`libzed::cache_abi` (`src/cache_abi/`) implements the pure-Zed build-cache, incremental compilation cutoff, and thin C-ABI handle-table primitives for `zedpl`. It has **zero ambient capabilities (`PortCaps = []`)** and requires no capability grants in [`zed.manifest`](../../zed.manifest).

The package provides three self-contained subsystems:
1. **`lru_cache`:** A global content-addressed LRU-capped build cache keyed by deterministic 256-bit digests (`Digest256`) with strict `max_entries` and `max_bytes` eviction, `O(1)` intrusive doubly-linked LRU + chained hash lookup, and fail-closed `#digestMismatch` tamper detection.
2. **`zedi_cutoff`:** A `.zedi` module interface-hash cutoff engine separating `interface_hash` (public signatures) from `impl_hash` (public + private bodies), achieving `O(1)` cutoff on private-body edits and exact transitive reverse-dependency invalidation on public-signature edits.
3. **`handle_table`:** An audited generation-tagged 64-bit thin C-ABI handle table packing `(slot_index: u32, generation: u32)` with `0` reserved as `#nullHandle`, wrap-safe non-zero generation counters, `O(1)` free-list reuse, and leak auditing.

### Key Design Invariants

- **Strict `O(1)` Eviction & Tamper Verification:** `lru_put` and `lru_get` verify payload digests fail-closed (`#digestMismatch`), reject payloads exceeding `max_bytes` (`#oversizedPayload`), and evict least-recently-used entries in `O(1)` via intrusive doubly-linked slot indices with zero `O(n)` scans.
- **Interface vs. Implementation Separation:** `zedi_apply_edit` triggers `cutoff_hit == true` (dirtying only the edited unit) whenever `interface_hash` is unchanged, and computes the exact transitive reverse-dependency cone whenever a public signature changes.
- **ABA, Use-After-Free & Double-Free Prevention:** `HandleTable` increments each freed slot's 32-bit generation counter (wrapping `0xFFFFFFFF -> 1`, never `0`), rejecting stale handles (`#staleGeneration`), out-of-range slots (`#outOfRange`), zero handles (`#nullHandle`), and duplicate frees (`#doubleFree`).

---

## 1. Quick Start — Content-Addressed `LruCache` with Byte Caps & Tamper Detection

Insert content-addressed payloads under entry and byte limits, promote hot entries on lookup, observe LRU eviction, and verify fail-closed `#digestMismatch` rejection.

```zed
import src.cache_abi.lru_cache.{
    digest256_bytes,
    lru_contains,
    lru_corrupt_payload,
    lru_get,
    lru_new,
    lru_put,
};

example_lru_cache() -> bool {
    p1 = [1, 2, 3, 4];
    p2 = [5, 6, 7, 8];
    p3 = [9, 10, 11, 12];
    k1 = digest256_bytes(p1);
    k2 = digest256_bytes(p2);
    k3 = digest256_bytes(p3);

    // Cap at 4 entries and 10 bytes total (each payload is 4 bytes)
    c0 = lru_new(4, 10);
    c1 = lru_put(c0, k1, p1) else (#digestMismatch | #oversizedPayload) -> @sentinel c0;
    c2 = lru_put(c1, k2, p2) else (#digestMismatch | #oversizedPayload) -> @sentinel c1;

    // Touch k1 so k2 becomes the LRU entry; inserting k3 evicts k2 (4+4+4 > 10)
    (c3, got1) = lru_get(c2, k1);
    hit_ok = match got1 { (#miss | #digestMismatch) -> false, bs -> bs.len == 4 };
    c4 = lru_put(c3, k3, p3) else (#digestMismatch | #oversizedPayload) -> @sentinel c3;
    evict_ok = lru_contains(c4, k1) && !lru_contains(c4, k2) && lru_contains(c4, k3);

    // Tampered storage is rejected fail-closed on read
    c_bad = lru_corrupt_payload(c4, k1, [99, 99, 99, 99]);
    (_, tamper_res) = lru_get(c_bad, k1);
    tamper_ok = tamper_res is #digestMismatch;

    hit_ok && evict_ok && tamper_ok
}
```

---

## 2. Quick Start — `.zedi` Module Interface-Hash Cutoff (`zedi_cutoff`)

Build a module dependency DAG and compare a private-body edit (`O(1)` cutoff: only unit `0` rebuilt) against a public-signature edit (transitive downstream cone invalidated).

```zed
import src.cache_abi.zedi_cutoff.{
    RebuildPlan,
    UnitSpec,
    unit_graph_build,
    zedi_apply_edit,
};

example_zedi_cutoff() -> bool {
    // Dependency DAG: 0 <- 1 <- 2, while 3 is independent
    g0 = unit_graph_build([
        UnitSpec(id: 0, pub_sig_bytes: [1, 2], priv_body_bytes: [10, 11], imports: []),
        UnitSpec(id: 1, pub_sig_bytes: [3, 4], priv_body_bytes: [20, 21], imports: [0]),
        UnitSpec(id: 2, pub_sig_bytes: [5, 6], priv_body_bytes: [30, 31], imports: [1]),
        UnitSpec(id: 3, pub_sig_bytes: [7, 8], priv_body_bytes: [40, 41], imports: []),
    ]);

    // Private body edit on unit 0: interface unchanged => cutoff_hit == true, only [0] dirty
    priv_ok = match zedi_apply_edit(g0, 0, [1, 2], [99, 100]) {
        #unknownUnit -> false,
        plan -> plan.cutoff_hit && !plan.interface_changed && plan.dirty_units.len == 1,
    };

    // Public signature edit on unit 0: invalidates transitive dependents [0, 1, 2] (not 3)
    pub_ok = match zedi_apply_edit(g0, 0, [1, 99], [10, 11]) {
        #unknownUnit -> false,
        plan -> !plan.cutoff_hit && plan.interface_changed && plan.dirty_units.len == 3,
    };

    priv_ok && pub_ok
}
```

---

## 3. Quick Start — ABA-Safe Generation-Tagged C-ABI Handles (`handle_table`)

Allocate opaque 64-bit handles, update payloads, free slots, and confirm that stale handles, double frees, and null handles fail closed while leak auditing verifies zero live handles at shutdown.

```zed
import src.cache_abi.handle_table.{
    HandleTable,
    handle_alloc,
    handle_free,
    handle_get,
    handle_set,
    handle_table_new,
    handle_table_no_leaks,
};

example_handle_table() -> bool {
    t0 = handle_table_new(4);
    (t1, h1) = handle_alloc(t0, 111) else #tableFull -> @sentinel (t0, 0);
    t2 = handle_set(t1, h1, 222) else (#nullHandle | #outOfRange | #staleGeneration) -> @sentinel t1;

    val_ok = match handle_get(t2, h1) {
        (#nullHandle | #outOfRange | #staleGeneration) -> false,
        v -> v == 222,
    };

    t3 = handle_free(t2, h1)
        else (#nullHandle | #outOfRange | #staleGeneration | #doubleFree) -> @sentinel t2;
    double_free_caught = handle_free(t3, h1) is #doubleFree;

    // Reallocating the recycled slot increments generation, defeating ABA reuse of h1
    (t4, h2) = handle_alloc(t3, 333) else #tableFull -> @sentinel (t3, 0);
    aba_caught = handle_get(t4, h1) is #staleGeneration;
    t5 = handle_free(t4, h2)
        else (#nullHandle | #outOfRange | #staleGeneration | #doubleFree) -> @sentinel t4;

    val_ok && double_free_caught && aba_caught && handle_table_no_leaks(t5)
}
```

---

## 4. Public API Reference

### Content-Addressed LRU Build Cache (`src/cache_abi/lru_cache.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `Digest256` | `struct { w0: int, w1: int, w2: int, w3: int }` | Deterministic 256-bit content digest |
| `LruSlot`, `LruStats`, `LruCache` | Intrusive doubly-linked LRU + chained hash slots, telemetry counters (`hits`, `misses`, `evictions`, `tamper_rejects`), and cache state | Value-threaded `O(1)` content-addressed build cache |
| `digest256_bytes(data)` / `digest256_eq(a, b)` | `([int]) -> Digest256` / `(Digest256, Digest256) -> bool` | Computes and compares full-width 256-bit digests |
| `lru_new(max_entries, max_bytes)` | `(int[1..], int[1..]) -> LruCache` | Initializes an empty bounded LRU cache |
| `lru_put(c, key, payload)` | `-> LruCache \| #digestMismatch \| #oversizedPayload` | Verifies digest, enforces byte/entry caps via `O(1)` eviction, and inserts or heals entry |
| `lru_get(c, key)` | `-> (LruCache, [int] \| #miss \| #digestMismatch)` | Promotes entry to MRU, re-verifies digest fail-closed, and updates telemetry |
| `lru_contains(c, key)` | `(LruCache, Digest256) -> bool` | `O(1)` membership test without mutating LRU order |
| `lru_mru_key(c)` / `lru_lru_key(c)` | `(LruCache) -> Digest256 \| #empty` | Inspects most-recently-used or least-recently-used digest |
| `lru_corrupt_payload(c, key, forged)` | `(LruCache, Digest256, [int]) -> LruCache` | Test/fault-injection helper simulating storage corruption for tamper negative controls |

### `.zedi` Interface-Hash Cutoff Engine (`src/cache_abi/zedi_cutoff.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `UnitSpec` | `struct { id: int[0..], pub_sig_bytes: [int], priv_body_bytes: [int], imports: [int] }` | Compilation unit signature, private body, and import list |
| `ZediDigest` | `struct { unit_id: int[0..], interface_hash: Digest256, impl_hash: Digest256 }` | Length-framed public interface and full implementation digests |
| `UnitGraph` | `struct { units: [UnitSpec], rev_adj: [[int]], digests: [ZediDigest] }` | Indexed dependency graph with reverse adjacency lists |
| `RebuildPlan` | `struct { graph: UnitGraph, dirty_units: [int], interface_changed: bool, cutoff_hit: bool }` | Incremental rebuild set and cutoff verdict |
| `zedi_compute_digest(u)` | `(UnitSpec) -> ZediDigest` | Computes separated `interface_hash` and `impl_hash` |
| `unit_graph_build(units)` | `([UnitSpec]) -> UnitGraph` | Builds reverse adjacency lists and initial unit digests |
| `zedi_apply_edit(g, unit_id, new_pub_sig, new_priv_body)` | `-> RebuildPlan \| #unknownUnit` | Applies an edit with `O(1)` private-body cutoff or exact transitive invalidation |

### Generation-Tagged C-ABI Handle Table (`src/cache_abi/handle_table.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `HandleSlot` / `HandleTable` | Slot metadata (`live`, `generation`, `payload`, `free_next`) and bounded table state (`capacity`, `slots`, `free_head`, `live_count`, `total_allocs`, `total_frees`) | Audited thin C-ABI handle table |
| `handle_next_generation(gen)` | `(int[1..]) -> int[1..]` | Wrap-safe 32-bit generation increment skipping `0` |
| `handle_pack(slot, generation)` / `handle_slot(h)` / `handle_gen(h)` | Bit-packing helpers | Packs/unpacks `(slot_index: u32, generation: u32)` in a 64-bit handle |
| `handle_validate_o1(raw_handle, expected_gen, capacity, slot_live)` | `-> int[0..] \| #nullHandle \| #outOfRange \| #staleGeneration` | Zero-allocation `O(1)` scalar handle validation kernel |
| `handle_table_new(capacity)` | `(int[1..]) -> HandleTable` | Initializes a bounded handle table with `O(1)` free list |
| `handle_alloc(t, payload)` | `-> (HandleTable, int) \| #tableFull` | Allocates a generation-tagged handle in `O(1)` |
| `handle_get(t, h)` / `handle_set(t, h, new_payload)` | Returns payload or updated `HandleTable`, or `#nullHandle \| #outOfRange \| #staleGeneration` | Generation-checked payload read and update |
| `handle_free(t, h)` | `-> HandleTable \| #nullHandle \| #outOfRange \| #staleGeneration \| #doubleFree` | Frees slot, increments generation, and pushes to free list |
| `handle_table_live_count(t)` / `handle_table_no_leaks(t)` / `handle_table_seed_gen(t, slot, gen)` | Inspection & wraparound test helpers | Live handle count, zero-leak assertion, and generation seeding |

---

## 5. Submodule & Contents Map (`src/cache_abi/`)

| File | Role | Description |
|---|---|---|
| `src/cache_abi/lru_cache.zed` | Core module | `Digest256` content-addressed `O(1)` LRU build cache with byte/entry caps and tamper detection |
| `src/cache_abi/zedi_cutoff.zed` | Core module | `.zedi` interface-hash vs. implementation-hash cutoff and transitive invalidation engine |
| `src/cache_abi/handle_table.zed` | Core module | Generation-tagged 64-bit thin C-ABI handle table with ABA/double-free guards and leak audit |
| `src/cache_abi/bench_pmu.zed` | PMU benchmark | Hardware-PMU `1x -> 8x` scaling benchmarks (`O(n)` churn/DAG + `O(1)` handle validate) |
| `src/cache_abi/parity_driver.zed` | Parity driver | Standalone 4-way differential parity driver (`main() -> int`, checksum `1111`) |
| `src/cache_abi/cache_abi_test.zed` | Unit tests | Unit, property, and negative-control test suite across all 3 subsystems |
| `src/cache_abi/tests/cache_abi_cov_tests.zed` | Coverage tests | Comprehensive branch-coverage tests across all production modules and drivers |

---

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check test suites and parity driver
zedc check src/cache_abi/cache_abi_test.zed
zedc check src/cache_abi/tests/cache_abi_cov_tests.zed
zedc check src/cache_abi/parity_driver.zed

# Run unit and coverage test suites
zedc test --dot-assign src/cache_abi/cache_abi_test.zed
zedc test --dot-assign src/cache_abi/tests/cache_abi_cov_tests.zed

# Run 4-way parity driver and hardware-PMU scaling benchmarks
zedc run src/cache_abi/parity_driver.zed
ZED_BENCH_REQUIRE_PMU=1 zedc bench --dot-assign --require-pmu src/cache_abi/bench_pmu.zed
```
