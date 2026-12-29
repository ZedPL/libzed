# `libzed::collections` — Open-Addressed Hash Maps, Generational Arenas & Backlinked Graphs

`libzed::collections` (`src/collections/`) provides high-performance, pure value-typed containers
engineered for Zed's Perceus uniqueness (`RC == 1` in-place mutation) and copy-on-write snapshot
sharing (`RC > 1`). Every module has **zero ambient capabilities (`PortCaps = []`)** and zero
heap reference cycles.

Key containers and design invariants:
- **Robin Hood open-addressing hash maps (`robin_hood.zed`, `robin_hood_rc1.zed`, `robin_hood_unique.zed`):**
  Dense parallel-array layout (`keys`, `vals`, `psl`) with `EMPTY_PSL = -1`, **zero tombstones**
  via backward-shift deletion, early-exit lookups (`dist > psl[idx]`), power-of-2 doubling at
  `0.75` load factor, and executable invariant verifiers (`*_verify_invariants`).
- **Collection-scoped backlinked graph (`keyed_graph_backlinks.zed`):**
  `KeyedGraph` enforces `u in G[c].backlinks <=> u in dom(G) && (u -> c) in E(G)` using dual
  intrusive `(OutSlot, BacklinkSlot)` handles for `O(1)` `swap_remove` unlinking, immutable COW
  snapshots, and zero-`#notFound` `NodeView` cursors.
- **Generational arena, DSU & cyclic Tarjan SCC (`unique_arena.zed`):**
  `UniqueArena` indexes slots via generational `ArenaId { idx, gen }` to prevent ABA bugs and
  double-free (`#staleId` / `#outOfBounds`), paired with iterative `DisjointSet` (`O(alpha(n))`)
  and `CyclicGraph` + iterative `tarjan_scc`.

---

## 1. Quick Start — Robin Hood Open-Addressed Hash Maps

Choose `RobinHoodMap` (`src.collections.robin_hood`) as the standard integer map, `RhRc1Map`
(`src.collections.robin_hood_rc1`) for lightweight shift-counted transient maps, or
`RobinHoodUnique` (`src.collections.robin_hood_unique`) for extended helpers (`rhu_upsert_add`,
`rhu_clear`, `rhu_fold_sum`, `rhu_load_permille`).

```zed
PortCaps = [];

import src.collections.robin_hood.{
    rh_contains,
    rh_get,
    rh_insert,
    rh_len,
    rh_new,
    rh_remove,
    rh_verify_invariants,
};
import src.collections.robin_hood_unique.{
    rhu_fold_sum,
    rhu_new,
    rhu_upsert_add,
    rhu_verify_invariants,
};

example_robin_hood() -> (int, bool) {
    m0 = rh_new();
    m1 = rh_insert(rh_insert(rh_insert(m0, 10, 100), 20, 200), 30, 300);
    (m2, removed) = match rh_remove(m1, 20) {
        #notFound -> (m1, 0),
        (next_m, old_v) -> (next_m, old_v),
    };
    v10 = match rh_get(m2, 10) {
        #notFound -> 0,
        v -> v,
    };

    // Extended RobinHoodUnique upsert + zero-alloc fold sum
    u0 = rhu_upsert_add(rhu_upsert_add(rhu_new(), 7, 5, 10), 7, 5, 10);
    ok = rh_len(m2) == 2 && !rh_contains(m2, 20) && rh_verify_invariants(m2) && rhu_verify_invariants(u0);
    (v10 + removed + rhu_fold_sum(u0), ok)
}
```

---

## 2. Collection-Scoped Backlinks (`KeyedGraph`) & Zero-`#notFound` `NodeView`

`KeyedGraph` supports heterogeneous `GraphKey` (`int | Utf8String`) keys and `GraphVal`
(`int | Utf8String | bool`) payloads. Once `kg_node_view(g, k)` validates liveness, all neighbor
and backlink dereferences (`nv_neighbor`, `nv_backlink`, `nv_neighbors`, `nv_backlinks`, `nv_bfs`)
are statically total without `#notFound` branches.

```zed
PortCaps = [];

import src.collections.keyed_graph_backlinks.{
    kg_add_edge,
    kg_insert_node,
    kg_new,
    kg_node_view,
    kg_remove_node,
    kg_verify_invariants,
    nv_backlink_count,
    nv_bfs,
    nv_out_count,
};

example_keyed_graph() -> (int, bool) {
    g0 = kg_new();
    g1 = match kg_insert_node(g0, "root", 1) {
        #duplicateKey -> g0,
        g -> g,
    };
    g2 = match kg_insert_node(g1, "child", 2) {
        #duplicateKey -> g1,
        g -> g,
    };
    g3 = match kg_add_edge(g2, "root", "child") {
        #notFound -> g2,
        #duplicateEdge -> g2,
        g -> g,
    };

    // Capture an immutable COW snapshot before mutating g3
    snap = g3;
    g4 = match kg_remove_node(g3, "root") {
        #notFound -> g3,
        g -> g,
    };

    visited = match kg_node_view(snap, "root") {
        #notFound -> 0,
        v -> if nv_out_count(v) == 1 then nv_bfs(v).len else 0,
    };
    bl_after = match kg_node_view(g4, "child") {
        #notFound -> -1,
        v -> nv_backlink_count(v),
    };
    (visited + bl_after, kg_verify_invariants(snap) && kg_verify_invariants(g4))
}
```

---

## 3. Generational `UniqueArena`, `DisjointSet` & Cyclic `tarjan_scc`

`UniqueArena` prevents ABA bugs by bumping slot generations on `arena_free`. `CyclicGraph` layers
directed edges over `UniqueArena` with zero reference cycles and computes strongly connected
components via iterative `tarjan_scc`.

```zed
PortCaps = [];

import src.collections.unique_arena.{
    ArenaId,
    arena_alloc,
    arena_free,
    arena_get,
    arena_new,
    cg_add_edge,
    cg_add_node,
    cg_new,
    dsu_component_count,
    dsu_new,
    dsu_union,
    tarjan_scc,
};

example_unique_arena() -> (bool, int, int) {
    // 1. ABA protection on freed generational ArenaId
    bad_id = ArenaId(idx: -1, gen: 0);
    (a1, id0) = match arena_alloc(arena_new(), 100) {
        #corruptFreelist -> (arena_new(), bad_id),
        pair -> pair,
    };
    a2 = match arena_free(a1, id0) {
        #staleId -> a1,
        #outOfBounds -> a1,
        next_a -> next_a,
    };
    stale_rejected = match arena_get(a2, id0) {
        #staleId -> true,
        #outOfBounds -> false,
        _ -> false,
    };

    // 2. DisjointSet union-by-rank
    (dsu1, _) = match dsu_union(dsu_new(5), 0, 1) {
        #outOfBounds -> (dsu_new(5), false),
        pair -> pair,
    };

    // 3. CyclicGraph + iterative Tarjan SCC
    g0 = cg_new();
    (g1, n0) = match cg_add_node(g0, 10) { #corruptFreelist -> (g0, bad_id), p -> p };
    (g2, n1) = match cg_add_node(g1, 20) { #corruptFreelist -> (g1, bad_id), p -> p };
    g3 = match cg_add_edge(g2, n0, n1) { #staleId -> g2, #outOfBounds -> g2, g -> g };
    g4 = match cg_add_edge(g3, n1, n0) { #staleId -> g3, #outOfBounds -> g3, g -> g };
    scc = tarjan_scc(g4);
    (stale_rejected, dsu_component_count(dsu1), scc.comp_count)
}
```

---

## 4. Public API Reference

### Robin Hood Hash Maps (`robin_hood.zed`, `robin_hood_rc1.zed`, `robin_hood_unique.zed`)

| Module & Struct | Key Functions |
|---|---|
| `src.collections.robin_hood` (`RobinHoodMap`) | `rh_hash(k)`, `rh_new()`, `rh_with_capacity(min_cap)`, `rh_len(m)`, `rh_capacity(m)`, `rh_get(m, k) -> int \| #notFound`, `rh_contains(m, k)`, `rh_insert(m, k, v)`, `rh_remove(m, k) -> (RobinHoodMap, int) \| #notFound`, `rh_keys(m)`, `rh_entries(m)`, `rh_max_psl(m)`, `rh_verify_invariants(m)` |
| `src.collections.robin_hood_rc1` (`RhRc1Map`) | `rh1_hash(k)`, `rh1_new()`, `rh1_with_capacity(min_cap)`, `rh1_len(m)`, `rh1_capacity(m)`, `rh1_is_empty(m)`, `rh1_shift_count(m)`, `rh1_get(m, k) -> int \| #notFound`, `rh1_contains(m, k)`, `rh1_insert(m, k, v)`, `rh1_remove(m, k) -> RhRc1Map`, `rh1_tombstone_count(m)`, `rh1_max_psl(m)`, `rh1_verify_invariants(m)` |
| `src.collections.robin_hood_unique` (`RobinHoodUnique`) | `rhu_hash(k)`, `rhu_new()`, `rhu_with_capacity(min_cap)`, `rhu_len(m)`, `rhu_capacity(m)`, `rhu_is_empty(m)`, `rhu_total_shifts(m)`, `rhu_load_permille(m)`, `rhu_max_psl(m)`, `rhu_get(m, k)`, `rhu_contains(m, k)`, `rhu_get_or(m, k, default_val)`, `rhu_insert(m, k, v)`, `rhu_upsert_add(m, k, delta, init_val)`, `rhu_remove(m, k) -> (RobinHoodUnique, int) \| #notFound`, `rhu_delete(m, k)`, `rhu_clear(m)`, `rhu_keys(m)`, `rhu_values(m)`, `rhu_fold_sum(m)`, `rhu_verify_invariants(m)` |
| `src.collections.fast_map` (`FastHashMap` / `FxHashMap`, `FastHashSet` / `FxHashSet`) | `fast_map_{new,len,is_empty,insert,get,contains,remove}` (`Utf8String -> int`) and `fast_set_{new,len,is_empty,insert,contains,remove}` (`int`), FxHash-backed open-addressing with 70% tombstone compaction |

### Collection-Scoped Backlinks (`src/collections/keyed_graph_backlinks.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `GraphKey` / `GraphVal` | `int \| Utf8String` / `int \| Utf8String \| bool` |
| `OutSlot` / `BacklinkSlot` / `GraphEntry` / `KeyedGraph` / `NodeView` | Intrusive forward/reverse edge handles, dense node entry, value-typed graph, and live snapshot cursor |
| `kg_new()` / `kg_with_capacity(cap)` | Construct an empty `KeyedGraph` |
| `kg_len(g)` / `kg_edge_count(g)` / `kg_version(g)` | Inspect live node count, directed edge count, and monotonic version |
| `kg_contains(g, k)` / `kg_get(g, k)` | Membership check / payload lookup (`GraphVal \| #notFound`) |
| `kg_insert_node(g, k, val)` / `kg_set_value(g, k, val)` | Insert node (`#duplicateKey` on collision) / update value (`#notFound` if missing) |
| `kg_add_edge(g, u, c)` / `kg_add_edge_unchecked(g, u, c)` | Add directed edge `u -> c` and backlink (`#notFound \| #duplicateEdge`) |
| `kg_remove_edge(g, u, c)` / `kg_remove_edge_at(g, u, out_idx)` / `kg_remove_node(g, k)` | `O(1)` intrusive `swap_remove` + back-patch unlinking |
| `kg_node_view(g, k)` | Open a guaranteed-live `NodeView \| #notFound` |
| `nv_key`, `nv_value`, `nv_out_count`, `nv_backlink_count`, `nv_neighbor`, `nv_backlink`, `nv_neighbors`, `nv_backlinks`, `nv_next`, `nv_bfs` | Total zero-`#notFound` cursor readers and cycle-safe `O(V + E)` BFS |
| `kg_handles_consistent(...)` / `kg_verify_invariants(g)` | `O(1)` handle check / full structural & bijection audit |

### Generational Arena, DSU & Cyclic Tarjan SCC (`src/collections/unique_arena.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `ArenaId` / `ArenaSlot` / `UniqueArena` | `ArenaId { idx, gen }` generational handles backed by freelist-recycling `UniqueArena` |
| `arena_new()`, `arena_len(a)`, `arena_live_count(a)`, `arena_is_live(a, id)` | Arena construction and liveness inspection |
| `arena_alloc(a, val)` / `arena_get(a, id)` / `arena_set(a, id, val)` / `arena_free(a, id)` | Generational CRUD failing closed with `#corruptFreelist`, `#staleId`, or `#outOfBounds` |
| `DisjointSet` | `dsu_new(n)`, `dsu_len(dsu)`, `dsu_component_count(dsu)`, `dsu_find(dsu, x)`, `dsu_union(dsu, a, b)`, `dsu_connected(dsu, a, b)` (all bounds-checked with `#outOfBounds`) |
| `CyclicGraph` / `SccSummary` | `cg_new()`, `cg_node_count(g)`, `cg_get_value(g, id)`, `cg_add_node(g, val)`, `cg_add_edge(g, from, to)`, `cg_remove_node(g, id)`, `tarjan_scc(g) -> SccSummary`, `scc_nodes(res, cid)`, `scc_component_of(res, g, id)` |

---

## 5. Submodule & Contents Map (`src/collections/`)

| File | Role & Contents |
|---|---|
| `src/collections/robin_hood.zed` | Standard `RobinHoodMap` with tombstone-free backward-shift deletion and invariant verifier |
| `src/collections/robin_hood_rc1.zed` | Perceus `RC == 1` transient `RhRc1Map` with cumulative backward-shift telemetry |
| `src/collections/robin_hood_unique.zed` | Extended `RobinHoodUnique` with `rhu_upsert_add`, `rhu_clear`, `rhu_fold_sum`, and `rhu_load_permille` |
| `src/collections/fast_map.zed` | Deterministic `FxHash`-backed `FastHashMap` (`Utf8String -> int`) and `FastHashSet` (`int`) (`PortCaps = []`) |
| `src/collections/keyed_graph_backlinks.zed` | `KeyedGraph` with dual intrusive `(OutSlot, BacklinkSlot)` backlinks and total `NodeView` cursors |
| `src/collections/unique_arena.zed` | Generational `UniqueArena`, iterative `DisjointSet`, `CyclicGraph`, and iterative `tarjan_scc` |
| `src/collections/search.zed` | Collection search, uniqueness, extrema, top-k/bottom-k, and `foldr`/`reduce` helpers (`PortCaps = []`) |
| `src/collections/bimap_dyn.zed` | Co-indexed dynamic bijection `BiMap` (`int <-> int`) with `O(1)` `.invert()` and Perceus `RC == 1` reuse (`PortCaps = []`) |
| `src/collections/btree.zed` | Order-4 flat-arena ordered `BTree` map (`int -> int`) with `O(log n)` lookup/insert/delete (`PortCaps = []`) |
| `src/collections/btree_scan.zed` | Iterative `O(log n + k)` `btree_range_keys`, `btree_to_keys`, and structural `btree_check_invariants` (`PortCaps = []`) |
| `src/collections/deque.zed` | Power-of-2 ring-buffer `Deque` with `O(1)` push/pop/index/rotate and Perceus `RC == 1` reuse (`PortCaps = []`) |
| `src/collections/interval_set.zed` | Canonical sorted disjoint `IntIntervalSet` with `O(log k)` membership and `O(n + m)` sweep-line set algebra (`PortCaps = []`) |
| `src/collections/tests/containers_prelude_tests.zed` | Unit, property, Perceus CoW, and negative-control suite for `bimap_dyn`, `btree`, `btree_scan`, `deque`, and `interval_set` |
| `src/collections/tests/containers_d19_rtg_tests.zed` | Regression suite for `bimap_dyn` and `btree`/`btree_scan` structural and reachability invariants |
| `src/collections/bench_pmu.zed` | Hardware-PMU `1x -> 8x` scaling benchmarks for `robin_hood` and `signal_deadline` |
| `src/collections/keyed_graph_backlinks_bench.zed` | Hardware-PMU `1x -> 8x` scaling benchmarks for `KeyedGraph` `RC == 1` churn and COW snapshots |
| `src/collections/parity_driver.zed` | 4-way differential parity driver (`main() -> int`, returns `11111` on pass) |
| `src/collections/robin_hood_test.zed` | Unit, 5,000-op randomized oracle, resize, and hash-collision tests for `robin_hood.zed` |
| `src/collections/keyed_graph_backlinks_test.zed` | Backlink totality, COW snapshot, 1,500-op randomized churn, and negative-control tests |
| `src/collections/tests/collections_cover_tests.zed` | Comprehensive coverage suite (`main() -> int`) across all Robin Hood variants, `KeyedGraph`, benches, and parity |
| `src/collections/tests/unique_arena_tests.zed` | ABA protection, `#corruptFreelist`, 1,000-element DSU, and cyclic Tarjan SCC test suite (`main() -> int`) |
| `src/collections/tests/fast_map_tests.zed` | Unit & growth/tombstone-compaction tests for `FastHashMap` and `FastHashSet` (`PortCaps = []`) |

---

## 6. Running Tests & Benchmarks

From the `libzed` repository root:

```bash
# Type-check all test suites and drivers
zedc check src/collections/robin_hood_test.zed
zedc check src/collections/keyed_graph_backlinks_test.zed
zedc check src/collections/tests/collections_cover_tests.zed
zedc check src/collections/tests/unique_arena_tests.zed
zedc check src/collections/parity_driver.zed

# Run test suites
zedc test src/collections/robin_hood_test.zed
zedc test src/collections/keyed_graph_backlinks_test.zed
zedc run src/collections/tests/collections_cover_tests.zed
zedc run src/collections/tests/unique_arena_tests.zed

# Run the deterministic 4-way parity driver
zedc run src/collections/parity_driver.zed

# Run Hardware-PMU 1x -> 8x scaling benchmarks (Linux with perf counters)
ZED_BENCH_REQUIRE_PMU=1 zedc bench --require-pmu src/collections/bench_pmu.zed
ZED_BENCH_REQUIRE_PMU=1 zedc bench --require-pmu src/collections/keyed_graph_backlinks_bench.zed
```
