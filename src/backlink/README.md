# `libzed::backlink` — Value-Typed Graph Backlinks, Cyclic Views, 4-Tier Preimages & Arena FFI

`libzed::backlink` (`src/backlink/`) implements Option-A pure value-typed, graph-scoped backlinks over dense integer slot keyspaces (`K = int[0..]`). It has **zero ambient capabilities (`PortCaps = []`)** and requires no capability grants in [`zed.manifest`](../../zed.manifest).

Under Zed's Perceus reference-counted DAG memory model, `libzed::backlink` represents arbitrary directed and cyclic graphs without creating heap reference cycles: every node and edge lives inside flat value-typed arrays with intrusive dense-slot swap-remove handles, enabling `O(1)` unlinking, transparent cyclic traversal via `NodeView`, 4-tier push-pull preimage queries, symmetric `BiMapView` keyspace bijections, and single-buffer C-FFI `arena_export`.

### Key Design Invariants

- **Exact Backlink Totality:** `u in G[c].backlinks <=> u in dom(G) && (u -> c) in E(G)`. Every outgoing edge stores `(target, backlink_slot, kind)` and every backlink stores `(owner, out_slot, kind)`, so `graph_remove_edge_at` and `graph_remove_node` unlink in `O(1)` via intrusive `swap_remove` + back-patch with zero dangling pointers and zero `#notFound` on backlink dereference.
- **Cycle-Free Heap, Cyclic Semantics:** `NodeView` transparently navigates spanning-DAG `#tree` edges and cycle-closing `#back`/`#forward`/`#cross` edges (including cycle-safe BFS, DFS, shortest path, and Kosaraju SCC) while the underlying Perceus heap remains 100% acyclic.
- **Demand-Driven 4-Tier Preimage Lattice:** `#bijective` (`O(1)`, `0 B`), `#injective` (`O(log n)`, `0 B`), `#finitelyInvertible` (bounded fiber enumeration, `0 B`), and `#backlinked` (`O(1)` per-delta reverse index that allocates `0 B` when `has_consumer == false`).
- **Single-Arena `O(V + E)` C-FFI Export:** `arena_export` packs any cyclic `KeyedGraph` into a single contiguous little-endian byte buffer with relocatable offsets so C callers free the entire graph in `O(1)` with one `free(arena)` call.

---

## 1. Quick Start — `KeyedGraph` Backlinks, Cyclic `NodeView` & Single-Arena Export

Build a cyclic graph with automatic intrusive backlinks, inspect it through `NodeView` (SCC and shortest path), and round-trip it through the flat C-FFI binary arena codec.

```zed
import src.backlink.arena_export.{arena_export, arena_import, arena_validate};
import src.backlink.keyed_graph.{
    KeyedGraph,
    graph_add_edge,
    graph_edge_count,
    graph_get_backlink_node,
    graph_insert_node,
    graph_live_count,
    graph_new,
    graph_verify_invariants,
};
import src.backlink.node_view.{
    NodeView,
    node_view,
    view_scc,
    view_shortest_path,
};

example_keyed_graph_and_arena() -> bool {
    (g1, a) = graph_insert_node(graph_new(), 100);
    (g2, b) = graph_insert_node(g1, 200);
    (g3, c) = graph_insert_node(g2, 300);

    g4 = graph_add_edge(g3, a, b) else (#notFound | #duplicateEdge) -> @sentinel g3;
    g5 = graph_add_edge(g4, b, c) else (#notFound | #duplicateEdge) -> @sentinel g4;
    g6 = graph_add_edge(g5, c, a) else (#notFound | #duplicateEdge) -> @sentinel g5;

    // Backlink totality: b's first backlink is node a (label 100)
    bl_ok = graph_get_backlink_node(g6, b, 0).label == 100 && graph_verify_invariants(g6);

    // Cyclic NodeView traversal and Kosaraju SCC
    sccs = view_scc(g6);
    path_ok = match node_view(g6, a) {
        #notFound -> false,
        va -> match view_shortest_path(va, c) {
            #unreachable -> false,
            p -> p.len == 3,
        },
    };

    // Single-arena C-FFI export & lossless import
    buf = arena_export(g6);
    rt_ok = arena_validate(buf)
        && match arena_import(buf) {
            (#invalidMagic | #unsupportedVersion | #corruptArena) -> false,
            g_rt -> graph_live_count(g_rt) == 3 && graph_edge_count(g_rt) == 3,
        };

    bl_ok && sccs.len == 1 && path_ok && rt_ok
}
```

---

## 2. Quick Start — Symmetric `BiMapView` & 4-Tier Push-Pull Preimages

Maintain a strict `K <-> V` bijection with collision-checked insertion, and query preimages across `#bijective`, `#injective`, and demand-materialized `#backlinked` tiers.

```zed
import src.backlink.bimap_view.{
    bimap_get_key,
    bimap_get_val,
    bimap_new,
    bimap_set,
    bimap_try_set,
    bimap_verify_bijection,
};
import src.backlink.preimage.{
    BijectiveEdge,
    InjectiveEdge,
    backlink_index_new,
    backlink_index_preimage,
    backlink_index_upsert,
    bijective_forward,
    bijective_preimage_point,
    injective_forward,
    injective_preimage_point,
};

example_bimap_and_preimages() -> bool {
    bm0 = bimap_set(bimap_new(), 10, 100);
    collision_ok = bimap_try_set(bm0, 20, 100) is #collision;
    bm1 = bimap_set(bm0, 20, 100); // evicts 10 <-> 100 symmetrically
    bimap_ok = collision_ok
        && (bimap_get_val(bm1, 10) is #notFound)
        && match bimap_get_key(bm1, 100) { #notFound -> false, k -> k == 20 }
        && bimap_verify_bijection(bm1);

    // Tier 1 (#bijective): f(k) = (3*k + 5) mod 17, inv(3) mod 17 = 6
    bij = BijectiveEdge(a: 3, a_inv: 6, b: 5, modulus: 17);
    bij_ok = bijective_preimage_point(bij, bijective_forward(bij, 7)) == 7;

    // Tier 2 (#injective): strictly monotone quadratic on [0, 100]
    inj = InjectiveEdge(lo: 0, hi: 100, a: 1, b: 2, c: 3);
    inj_ok = match injective_preimage_point(inj, injective_forward(inj, 12)) {
        #notFound -> false,
        k -> k == 12,
    };

    // Tier 4 (#backlinked): demand-materialized reverse index
    idx0 = backlink_index_new(true, 16, 8);
    idx1 = backlink_index_upsert(backlink_index_upsert(idx0, 1, 42), 2, 42);
    bl_idx_ok = match backlink_index_preimage(idx1, 42) {
        #unmaterialized -> false,
        ks -> ks.len == 2,
    };

    bimap_ok && bij_ok && inj_ok && bl_idx_ok
}
```

---

## 3. Public API Reference

### Dense-Slot Indexing & `KeyedGraph` (`src/backlink/slot_index.zed`, `src/backlink/keyed_graph.zed`, `src/backlink/dag_check.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `EdgeKind` | `#tree \| #back \| #forward \| #cross` | Spanning-DAG and cycle-closing edge classification |
| `OutEdge` / `BacklinkEntry` | `struct { target, backlink_slot, kind }` / `struct { owner, out_slot, kind }` | Intrusive dense-slot edge and backlink handles |
| `GraphNode` / `KeyedGraph` | Node and graph arena structs with `nodes`, `live`, `free_list`, `live_count`, `edge_count`, `version` | Pure value-typed graph container |
| `graph_new()` / `graph_insert_node(g, label)` | `-> KeyedGraph` / `-> (KeyedGraph, int)` | Creates a graph and allocates/recycles a dense slot key |
| `graph_live_count` / `graph_edge_count` / `graph_capacity` / `graph_is_live` | Graph metadata & liveness inspectors | `O(1)` graph counters and slot liveness checks |
| `graph_get_node(g, k)` | `(KeyedGraph, int) -> GraphNode \| #notFound` | Safe node lookup |
| `graph_get_backlink_node(g, child_key, bl_idx)` / `graph_get_out_target_node(g, owner_key, out_idx)` | `-> GraphNode` | Total dereference via intrusive backlink/outgoing slots |
| `graph_add_edge(g, u, c)` / `graph_add_edge_fast(g, u, c, kind)` | Returns `KeyedGraph \| #notFound \| #duplicateEdge` (or `\| #notFound`) | Inserts directed edge with reciprocal backlink |
| `graph_add_edges_checked(g, edges)` | `-> KeyedGraph \| #notFound \| #duplicateEdge \| #hasCycle` | Batch-validates acyclicity via `dag_check` Kahn sort before insertion |
| `graph_remove_edge_at(g, u, out_idx)` / `graph_remove_edge(g, u, c)` | Returns `KeyedGraph \| #notFound \| #outOfBounds` / `\| #notFound` | `O(1)` intrusive swap-remove unlinking |
| `graph_remove_node(g, u)` / `graph_remove_subgraph_postorder(g, root)` | `-> KeyedGraph \| #notFound` / `-> (KeyedGraph, [int]) \| #notFound` | Unlinks a node or cascades postorder removal of unreferenced subgraph nodes |
| `graph_verify_invariants(g)` | `(KeyedGraph) -> bool` | Full structural & reciprocal-slot invariant auditor |
| `edge_kind_to_code` / `edge_kind_from_code` / `swap_remove_out` / `swap_remove_bl` / `slot_alloc` / `slot_free` | Low-level slot primitives in `slot_index.zed` | Intrusive swap-remove and free-list slot recycling |
| `dag_kahn_order` / `dag_group_edges` / `dag_validate_batch` | `O(V + E)` flat-array helpers in `dag_check.zed` | Topological ordering and batch cycle rejection |

### Cyclic `NodeView` (`src/backlink/node_view.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `NodeView` | `struct { graph: KeyedGraph, key: int }` | Lightweight immutable handle over a live node |
| `node_view(g, key)` | `(KeyedGraph, int) -> NodeView \| #notFound` | Constructs a `NodeView` for a live node |
| `view_key` / `view_label` / `view_spanning_parent` | `(NodeView) -> int` | Reads node key, label, or spanning-tree parent |
| `view_neighbors` / `view_backlinks` / `view_parents` / `view_next` | Returns `[NodeView]` or `NodeView \| #endOfChain` | Uniform navigation across tree and back edges |
| `view_edge_kind` / `view_tree_edges` / `view_back_edges` | Edge classification queries | Inspects `EdgeKind`, spanning-tree targets, or cycle-closing back targets |
| `view_connect(v, target_key)` / `view_disconnect(v, target_key)` | Returns updated `NodeView` or error | Functional edge mutation returning an updated view |
| `view_bfs(start)` / `view_dfs(start)` / `view_shortest_path(start, target)` / `view_scc(g)` | Traversal & graph analytics | Cycle-safe BFS/DFS, unweighted shortest path (`#unreachable`), and Kosaraju SCCs |

### Symmetric `BiMapView`, 4-Tier `preimage` & `arena_export`

| Module | Types & Functions | Purpose |
|---|---|---|
| `bimap_view.zed` | `BiMapView`, `bimap_new`, `bimap_len`, `bimap_get_val`, `bimap_get_key`, `bimap_set`, `bimap_try_set`, `bimap_remove_key`, `bimap_remove_val`, `bimap_verify_bijection` | Strict `K <-> V` bijection with symmetric overwrite or `#collision` rejection |
| `preimage.zed` | `InvertibilityTier`, `preimage_tier_rank`, `BijectiveEdge` (`bijective_forward`, `bijective_preimage_point`, `bijective_preimage`), `InjectiveEdge` (`injective_forward`, `injective_bisect_key`, `injective_preimage_point`, `injective_preimage`), `FiniteFiberEdge` (`finite_fiber_forward`, `finite_fiber_preimage`), `BacklinkedIndex` (`backlink_index_new`, `backlink_index_is_materialized`, `backlink_index_upsert`, `backlink_index_delete`, `backlink_index_preimage`) | 4-tier push-pull point preimage execution (`#bijective > #injective > #finitelyInvertible > #backlinked`) |
| `arena_export.zed` | `ArenaDecodeError` (`#invalidMagic \| #unsupportedVersion \| #corruptArena`), `arena_byte_size`, `arena_export`, `arena_import`, `arena_validate` | Single-buffer `O(V + E)` C-FFI cyclic graph serializer and lossless fail-closed decoder |

---

## 4. Submodule & Contents Map (`src/backlink/`)

| File | Role | Description |
|---|---|---|
| `src/backlink/slot_index.zed` | Core module | `EdgeKind`, `OutEdge`, `BacklinkEntry`, intrusive `swap_remove`, and free-list slot recycling |
| `src/backlink/dag_check.zed` | Core module | Flat-array `O(V + E)` Kahn topological sort and batch cycle validator |
| `src/backlink/keyed_graph.zed` | Core module | Option-A pure value-typed `KeyedGraph`, `O(1)` intrusive unlinking, and postorder cascade removal |
| `src/backlink/node_view.zed` | Core module | Transparent cyclic `NodeView`, BFS/DFS, shortest path, and Kosaraju SCC |
| `src/backlink/bimap_view.zed` | Core module | Open-addressed symmetric `BiMapView` enforcing 1-to-1 `K <-> V` bijections |
| `src/backlink/preimage.zed` | Core module | 4-tier push-pull preimage lattice (`#bijective`, `#injective`, `#finitelyInvertible`, `#backlinked`) |
| `src/backlink/arena_export.zed` | Core module | Single-arena `O(V + E)` C-FFI cyclic graph export, import, and validation |
| `src/backlink/bench_pmu.zed` | PMU benchmark | Hardware-PMU `1x -> 8x` scaling benchmarks (`O(n)`, `O(log n)`, `O(1)`) and negative controls |
| `src/backlink/parity_driver.zed` | Parity driver | Standalone 4-way differential parity driver (`main() -> int`, checksum `11111`) |
| `src/backlink/graph_bimap_test.zed` | Unit tests | Unit, randomized property, and negative-control tests for `KeyedGraph` and `BiMapView` |
| `src/backlink/view_preimage_arena_test.zed` | Unit tests | Unit, property, and OOM/DoS negative-control tests for `NodeView`, `preimage`, and `arena_export` |
| `src/backlink/tests/backlink_cov_tests.zed` | Coverage tests | Comprehensive branch-coverage suite across all `src/backlink/` modules and drivers |

---

## 5. Running Tests

From the `libzed` repository root:

```bash
# Type-check test suites and parity driver
zedc check src/backlink/graph_bimap_test.zed
zedc check src/backlink/view_preimage_arena_test.zed
zedc check src/backlink/tests/backlink_cov_tests.zed
zedc check src/backlink/parity_driver.zed

# Run unit and coverage test suites
zedc test --dot-assign src/backlink/graph_bimap_test.zed
zedc test --dot-assign src/backlink/view_preimage_arena_test.zed
zedc test --dot-assign src/backlink/tests/backlink_cov_tests.zed

# Run 4-way parity driver and hardware-PMU scaling benchmarks
zedc run src/backlink/parity_driver.zed
ZED_BENCH_REQUIRE_PMU=1 zedc bench --dot-assign --require-pmu src/backlink/bench_pmu.zed
```
