# `libzed::graph` — Pure-Zed Graph Algorithms, Network Analysis & Cyclic Arena C-FFI

`libzed::graph` (`src/graph/`) is a pure-Zed graph algorithms and network-analysis library with **zero ambient capabilities (`PortCaps = []`)** and zero external dependencies. Every algorithm runs strictly iteratively over flat Compressed Sparse Row (`CsrGraph`) arrays and deterministic tie-breaking priority queues (`MinHeap`), ensuring stack safety, deterministic outputs across platforms, and Perceus `RC = 1` in-place array reuse.

The package spans six functional areas:

1. **Core Representations (`csr`, `adj`, `heap`, `types`, `graph`):** Immutable flat CSR directed/undirected weighted graphs (`CsrGraph`), incremental edge-list builder (`AdjGraph`), deterministic `(key, val)` binary `MinHeap`, shared `GraphError` unions, and facade helpers (`csr_build_unweighted`, `pagerank_default`).
2. **Traversals & Shortest Paths (`traversal`, `shortest_path`, `apsp`):** Iterative BFS/DFS, Dijkstra, Bellman-Ford with negative-cycle witness extraction, A* search, Floyd-Warshall, and Johnson's all-pairs shortest paths.
3. **Spanning Trees, Ordering & Connectivity (`mst`, `scc_topo`, `connectivity`):** Kruskal and Prim MST, Tarjan SCC + condensation DAG, Bourdoncle Weak Topological Ordering (WTO), deterministic Kahn topological sort, connected components, bridges, articulation points, and biconnected components.
4. **Network Flows & Bipartite Matching (`flow_match`, `centrality_flow`):** Dinic max-flow / min-cut (`MaxFlowResult`) and Hopcroft-Karp maximum bipartite matching (`MatchingResult`).
5. **Centrality & Community Detection (`centrality`, `community`, `centrality_flow`):** Deterministic PageRank (with dangling-node mass conservation), Brandes betweenness centrality, closeness centrality, linear-time k-core decomposition, label propagation, Newman-Girvan modularity, and Louvain community detection.
6. **Cyclic Arena C-FFI (`cyclic_arena_ffi`):** Single-arena `O(V + E)` relocatable C-ABI binary export (`ZCG1`), lossless validator/importer, C header generator, and `O(1)` lifecycle teardown for cyclic `KeyedGraph` structures.

---

## 1. Quick Start — Graph Construction, BFS & Shortest Paths

Build a weighted directed graph with `AdjGraph`, convert it to a flat `CsrGraph`, run iterative BFS and Dijkstra, and reconstruct the shortest path:

```zed
PortCaps = [];

import src.graph.adj.{adj_add_edge, adj_new, adj_to_csr};
import src.graph.shortest_path.{dijkstra, reconstruct_path};
import src.graph.traversal.{bfs};

example_shortest_path() -> [int] | #invalidNode | #negativeCycle | #disconnected | #emptyGraph {
    g0 = match adj_new(4, true) {
        #invalidNode -> #invalidNode,
        v -> v,
    };
    match g0 {
        #invalidNode -> #invalidNode,
        a0 -> match adj_add_edge(a0, 0, 1, 2) {
            #invalidNode -> #invalidNode,
            a1 -> match adj_add_edge(a1, 1, 3, 3) {
                #invalidNode -> #invalidNode,
                a2 -> match adj_add_edge(a2, 0, 2, 1) {
                    #invalidNode -> #invalidNode,
                    a3 -> match adj_add_edge(a3, 2, 3, 10) {
                        #invalidNode -> #invalidNode,
                        a4 -> match adj_to_csr(a4) {
                            #invalidNode -> #invalidNode,
                            csr -> {
                                _ = bfs(csr, 0);
                                match dijkstra(csr, 0) {
                                    #invalidNode -> #invalidNode,
                                    #negativeCycle -> #negativeCycle,
                                    #emptyGraph -> #emptyGraph,
                                    sp -> reconstruct_path(sp.parent, sp.reachable, 0, 3),
                                }
                            },
                        },
                    },
                },
            },
        },
    }
}
```

---

## 2. Spanning Trees, SCC Condensation & Bridges

Compute a Minimum Spanning Tree with `kruskal_mst` / `prim_mst`, decompose a directed graph into SCCs and its condensation DAG, and detect cut edges / articulation points:

```zed
PortCaps = [];

import src.graph.connectivity.{bridges_and_articulation_points, connected_components};
import src.graph.csr.{csr_build};
import src.graph.mst.{kruskal_mst, prim_mst};
import src.graph.scc_topo.{kahn_topo_sort, scc_condensation, tarjan_scc};

example_structure_analysis() -> bool {
    // Undirected weighted graph with a bridge (1 -- 2)
    undir_ok = match csr_build(4, [0, 1, 2], [1, 2, 3], [4, 2, 5], false) {
        #invalidNode -> false,
        ug -> {
            mst_k = match kruskal_mst(ug) {
                #disconnected -> -1,
                #emptyGraph -> -1,
                m -> m.total_weight,
            };
            mst_p = match prim_mst(ug, 0) {
                #invalidNode -> -1,
                #disconnected -> -1,
                #emptyGraph -> -1,
                m -> m.total_weight,
            };
            cc_ok = match connected_components(ug) {
                #emptyGraph -> false,
                cc -> cc.comp_count == 1,
            };
            cuts_ok = match bridges_and_articulation_points(ug) {
                #emptyGraph -> false,
                cuts -> cuts.bridges.len == 3 && cuts.articulation_points.len == 2,
            };
            mst_k == 11 && mst_p == 11 && cc_ok && cuts_ok
        },
    };

    // Directed graph with cycle 0 <-> 1 feeding node 2
    dir_ok = match csr_build(3, [0, 1, 1], [1, 0, 2], [1, 1, 1], true) {
        #invalidNode -> false,
        dg -> match tarjan_scc(dg) {
            #emptyGraph -> false,
            scc -> {
                dag = scc_condensation(dg, scc);
                topo_ok = match kahn_topo_sort(dag) {
                    #hasCycle -> false,
                    #emptyGraph -> false,
                    order -> order.len == scc.comp_count,
                };
                scc.comp_count == 2 && topo_ok
            },
        },
    };

    undir_ok && dir_ok
}
```

---

## 3. Max-Flow, Bipartite Matching, PageRank & Louvain Communities

Run Dinic max-flow / min-cut, Hopcroft-Karp bipartite matching, CSR PageRank, and Louvain community detection via `src.graph.centrality_flow`:

```zed
PortCaps = [];

import src.graph.centrality_flow.{
    csr_dinic_max_flow,
    csr_hopcroft_karp,
    csr_pagerank_default,
    louvain_default,
};
import src.graph.csr.{csr_build};

example_network_analytics() -> bool {
    // Directed capacity network: 0 -> 1 (10), 0 -> 2 (5), 1 -> 3 (7), 2 -> 3 (8)
    flow_ok = match csr_build(4, [0, 0, 1, 2], [1, 2, 3, 3], [10, 5, 7, 8], true) {
        #invalidNode -> false,
        fg -> match csr_dinic_max_flow(fg, 0, 3) {
            #invalidNode -> false,
            #emptyGraph -> false,
            res -> res.max_flow == 12 && res.min_cut_capacity == 12,
        },
    };

    // Maximum bipartite matching on 3x3 bipartite graph
    match_ok = match csr_hopcroft_karp(3, 3, [0, 0, 1, 2], [0, 1, 1, 2]) {
        #invalidNode -> false,
        #emptyGraph -> false,
        m -> m.size == 3,
    };

    // Undirected two-triangle graph joined by one bridge edge
    comm_ok = match csr_build(
        6,
        [0, 1, 2, 3, 4, 5, 2],
        [1, 2, 0, 4, 5, 3, 3],
        [1, 1, 1, 1, 1, 1, 1],
        false,
    ) {
        #invalidNode -> false,
        cg -> {
            pr_ok = match csr_pagerank_default(cg) {
                #emptyGraph -> false,
                ranks -> ranks.len == 6,
            };
            lv_ok = match louvain_default(cg) {
                #emptyGraph -> false,
                lv -> lv.community_count >= 1 && lv.labels.len == 6,
            };
            pr_ok && lv_ok
        },
    };

    flow_ok && match_ok && comm_ok
}
```

---

## 4. Public API Reference

### Core Representations & Helpers (`types`, `heap`, `csr`, `adj`, `graph`)

| Module | Type / Function | Signature | Purpose |
|---|---|---|---|
| `types` | `GraphError` | `type GraphError = #invalidNode \| #negativeCycle \| #hasCycle \| #disconnected \| #emptyGraph;` | Shared graph error union |
| `types` | Constants | `INVALID_IDX`, `INF_DIST`, `INF_FLOW`, `UNIT_WEIGHT`, `DEFAULT_PAGERANK_DAMPING` (`0.85`), `DEFAULT_PAGERANK_MAX_ITER`, `DEFAULT_PAGERANK_TOL` (`1e-9`), `VISIT_COLOR` | Shared sentinel & default constants |
| `types` | Array helpers | `set_int`, `set_bool`, `set_f64`, `fill_f64`, `abs_f64`, `reverse_ints`, `get_int`, `get_bool`, `get_f64`, `pop_int`, `pop_bool`, `all_true` | Bounds-checked Perceus array utilities |
| `heap` | `MinHeap` | `struct MinHeap { keys: [int], vals: [int] }` | Deterministic binary min-heap (breaks equal-key ties by smallest `val`) |
| `heap` | Operations | `heap_new()`, `heap_len(h)`, `heap_is_empty(h)`, `heap_push(h, key, val)`, `heap_pop(h) -> (MinHeap, int, int) \| #empty` | `O(log n)` push/pop priority queue operations |
| `csr` | `CsrGraph` | `struct CsrGraph { node_count: int[0..], directed: bool, offsets: [int], targets: [int], weights: [int] }` | Immutable flat CSR weighted graph |
| `csr` | Builders & Queries | `csr_empty(n, dir)`, `csr_build(n, srcs, dsts, weights, dir)`, `csr_validate(g)`, `csr_node_count(g)`, `csr_edge_count(g)`, `csr_is_directed(g)`, `csr_degree(g, u)`, `csr_neighbor_range(g, u)`, `csr_neighbors(g, u)`, `csr_neighbor_weights(g, u)`, `csr_reverse(g)` | Validated CSR construction, inspection, and transpose |
| `adj` | `AdjGraph` | `struct AdjGraph { node_count: int[0..], directed: bool, srcs: [int], dsts: [int], weights: [int] }` | Incremental edge-list graph builder |
| `adj` | Operations | `adj_new(n, dir)`, `adj_add_edge(g, u, v, w)`, `adj_add_unweighted(g, u, v)`, `adj_node_count(g)`, `adj_edge_count(g)`, `adj_is_directed(g)`, `adj_neighbors(g, u)`, `adj_to_csr(g)`, `csr_to_adj(g)` | Validated incremental building and lossless CSR conversion |
| `graph` | Facade helpers | `csr_build_unweighted(n, srcs, dsts, dir)`, `pagerank_default(g)`, `graph_library_version() -> int[1..]` | Top-level convenience wrappers |

### Traversals, Shortest Paths & APSP (`traversal`, `shortest_path`, `apsp`)

| Module | Type / Function | Signature | Purpose |
|---|---|---|---|
| `traversal` | `BfsResult` / `DfsResult` | `struct BfsResult { order, dist, parent: [int] }` / `struct DfsResult { preorder, postorder, parent: [int] }` | Iterative traversal outputs |
| `traversal` | `bfs` / `dfs` / `bfs_shortest_path` | `(g: CsrGraph, start: int) -> BfsResult \| ...` / `DfsResult \| ...` / `(g, src, dst) -> [int] \| ...` | Iterative BFS, DFS, and unweighted shortest path |
| `shortest_path` | `PathResult` | `struct PathResult { dist: [int], parent: [int], reachable: [bool] }` | Single-source shortest-path distances & parent tree |
| `shortest_path` | `reconstruct_path` | `(parent: [int], reachable: [bool], src: int, dst: int) -> [int] \| #invalidNode \| #disconnected` | Reconstructs `src -> ... -> dst` path from parent array |
| `shortest_path` | `dijkstra` / `bellman_ford` | `(g: CsrGraph, src: int) -> PathResult \| #invalidNode \| #negativeCycle \| #emptyGraph` | Non-negative Dijkstra (binary heap) / negative-weight Bellman-Ford |
| `shortest_path` | `bellman_ford_negative_cycle` | `(g: CsrGraph, src: int) -> [int] \| #invalidNode \| #emptyGraph` | Extracts a reachable negative-weight cycle witness (`[]` if none) |
| `shortest_path` | `astar` | `(g: CsrGraph, src: int, dst: int, heuristic: [int]) -> (int, [int]) \| #invalidNode \| #negativeCycle \| #disconnected \| #emptyGraph` | Informed A* search returning `(distance, path)` |
| `apsp` | `ApspResult` | `struct ApspResult { node_count: int[0..], dist: [int], reachable: [bool] }` | Dense `N x N` flattened all-pairs distance matrix |
| `apsp` | `floyd_warshall` / `johnson_apsp` / `apsp_dist` | `(g: CsrGraph) -> ApspResult \| #negativeCycle \| #emptyGraph` / `(res, u, v) -> int \| #invalidNode \| #disconnected` | Dense `O(V^3)` Floyd-Warshall, sparse Johnson APSP, and `(u, v)` lookup |

### Spanning Trees, SCC/WTO & Connectivity (`mst`, `scc_topo`, `connectivity`)

| Module | Type / Function | Signature | Purpose |
|---|---|---|---|
| `mst` | `MstEdge` / `MstResult` | `struct MstEdge { u: int, v: int, weight: int }` / `struct MstResult { edges: [MstEdge], total_weight: int }` | Minimum spanning tree edge list and total weight |
| `mst` | `kruskal_mst` / `prim_mst` | `(g: CsrGraph) -> MstResult \| #disconnected \| #emptyGraph` / `(g, start) -> MstResult \| #invalidNode \| #disconnected \| #emptyGraph` | Kruskal (iterative merge sort + Union-Find) and Prim (min-heap) MST |
| `scc_topo` | `SccResult` / `WtoElem` | `struct SccResult { comp_of, comp_offsets, comp_nodes: [int], comp_count: int[0..] }` / `type WtoElem = #vertex(id: int) \| #openComp(head: int) \| #closeComp(head: int);` | SCC component CSR and Bourdoncle WTO elements |
| `scc_topo` | `tarjan_scc` / `scc_nodes` / `scc_condensation` | `(g) -> SccResult \| #emptyGraph` / `(res, cid) -> [int] \| #invalidNode` / `(g, scc) -> CsrGraph` | Iterative Tarjan SCC, component query, and condensation DAG |
| `scc_topo` | `bourdoncle_wto` / `kahn_topo_sort` | `(g, entry) -> [WtoElem] \| #invalidNode \| #emptyGraph` / `(g) -> [int] \| #hasCycle \| #emptyGraph` | Bourdoncle WTO and lexicographically smallest Kahn topological sort |
| `connectivity` | Result structs | `ComponentsResult`, `BridgeEdge`, `CutResult`, `BiconnectedResult` | Component IDs, bridge/articulation cuts, and biconnected edge components |
| `connectivity` | `connected_components` / `bridges_and_articulation_points` / `biconnected_components` | `(g: CsrGraph) -> ... \| #emptyGraph` | Undirected connectivity, Tarjan bridges/cut-vertices, and biconnected components |

### Flows, Matching, Centrality & Communities (`flow_match`, `centrality`, `community`, `centrality_flow`)

| Module | Type / Function | Signature | Purpose |
|---|---|---|---|
| `flow_match` | `MaxFlowResult` / `MatchingResult` | `struct MaxFlowResult { max_flow: int, min_cut_source_side: [bool], min_cut_capacity: int }` / `struct MatchingResult { size: int[0..], match_left, match_right: [int] }` | Max-flow/min-cut and bipartite matching results |
| `flow_match` | `dinic_max_flow` / `hopcroft_karp` | `(g, src, sink) -> MaxFlowResult \| #invalidNode \| #emptyGraph` / `(n_left, n_right, left_edges, right_edges) -> MatchingResult \| #invalidNode \| #emptyGraph` | Dinic's `O(V^2 E)` max-flow and Hopcroft-Karp `O(E sqrt(V))` matching |
| `centrality` | `pagerank` / `betweenness_centrality` / `closeness_centrality` / `k_core` | `(g, damping, max_iter, tol) -> [f64] \| #emptyGraph` / `(g, normalized) -> [f64] \| #emptyGraph` / `(g) -> [f64] \| #emptyGraph` / `(g) -> [int] \| #emptyGraph` | Dangling-mass PageRank, Brandes betweenness, closeness, and linear k-core |
| `community` | `CommunityResult` / `modularity_score` / `label_propagation` | `struct CommunityResult { labels: [int], community_count: int[0..], modularity: f64 }` | Exact Newman-Girvan modularity and deterministic label propagation |
| `centrality_flow` | `LouvainResult` / `louvain_communities` / `louvain_default` | `struct LouvainResult { labels: [int], community_count: int[0..], modularity: f64, passes: int[0..] }` | Multi-pass Louvain modularity optimization (`louvain_default` uses 32 passes, resolution `1.0`) |
| `centrality_flow` | CSR parity wrappers | `csr_pagerank`, `csr_pagerank_default`, `csr_betweenness_centrality`, `csr_closeness_centrality`, `csr_dinic_max_flow`, `csr_hopcroft_karp` | Unified FrankenNetworkX-parity CSR entrypoints |

### Cyclic Arena C-FFI (`cyclic_arena_ffi`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `CyclicArenaState` / `CyclicArenaFreeStatus` | `#live \| #freed` / `#freed \| #doubleFree` | Arena lifecycle state and double-free detection |
| `CyclicArenaError` | `#invalidMagic \| #unsupportedVersion \| #corruptArena \| #oomGuard \| #invalidUtf8 \| #invariantViolation` | Fail-closed arena decoder/validator errors |
| `CyclicArenaHandle` | `struct CyclicArenaHandle { arena_id, slot_cap, live_count, edge_count, byte_len: int, state: CyclicArenaState, bytes: [int] }` | Owned contiguous `ZCG1` byte arena handle |
| `cyclic_arena_byte_size` / `cyclic_arena_export` | `(live_count, edge_count, str_bytes: int) -> int` / `(g: KeyedGraph) -> [int]` | Compute exact byte footprint / serialize cyclic `KeyedGraph` to `ZCG1` bytes |
| `cyclic_arena_alloc` / `cyclic_arena_free` / `cyclic_arena_is_live` / `cyclic_arena_bytes` | Lifecycle & accessor functions (`cyclic_arena_bytes` returns `[int] \| #useAfterFree`) | Allocate, inspect, and `O(1)`-free arena handles |
| `cyclic_arena_header_counts` / `cyclic_arena_import` / `cyclic_arena_validate` / `cyclic_arena_c_header` | `(buf: [int]) -> (int, int, int) \| CyclicArenaError` / `KeyedGraph \| CyclicArenaError` / `bool` / `(t: Utf8String) -> Utf8String` | Header inspection, lossless decode, validation, and C ABI header generation |

---

## 5. Submodule & Contents Map (`src/graph/`)

| File | Role | Capabilities | Summary |
|---|---|---|---|
| `src/graph/graph.zed` | Public facade | `PortCaps = []` | Cohesive entry point over core graph modules (`csr_build_unweighted`, `pagerank_default`, `graph_library_version`) |
| `src/graph/types.zed` | Core types & helpers | `PortCaps = []` | `GraphError`, sentinel/default constants, and bounds-checked Perceus array helpers |
| `src/graph/heap.zed` | Priority queue | `PortCaps = []` | Deterministic `(key, val)` binary `MinHeap` |
| `src/graph/csr.zed` | Core representation | `PortCaps = []` | Flat CSR directed/undirected weighted graph (`CsrGraph`) and transpose |
| `src/graph/adj.zed` | Edge-list builder | `PortCaps = []` | Incremental validated `AdjGraph` builder and CSR converter |
| `src/graph/traversal.zed` | Traversals | `PortCaps = []` | Strictly iterative `bfs`, `dfs`, and `bfs_shortest_path` |
| `src/graph/shortest_path.zed` | Shortest paths | `PortCaps = []` | `dijkstra`, `bellman_ford`, `bellman_ford_negative_cycle`, `astar`, `reconstruct_path` |
| `src/graph/apsp.zed` | All-pairs paths | `PortCaps = []` | `floyd_warshall`, `johnson_apsp`, and `apsp_dist` |
| `src/graph/mst.zed` | Spanning trees | `PortCaps = []` | `kruskal_mst` and `prim_mst` |
| `src/graph/scc_topo.zed` | SCC, WTO & topo | `PortCaps = []` | `tarjan_scc`, `scc_nodes`, `scc_condensation`, `bourdoncle_wto`, `kahn_topo_sort` |
| `src/graph/connectivity.zed` | Connectivity | `PortCaps = []` | `connected_components`, `bridges_and_articulation_points`, `biconnected_components` |
| `src/graph/flow_match.zed` | Flows & matching | `PortCaps = []` | `dinic_max_flow` (with min-cut) and `hopcroft_karp` bipartite matching |
| `src/graph/centrality.zed` | Centrality & cores | `PortCaps = []` | `pagerank`, `betweenness_centrality`, `closeness_centrality`, `k_core` |
| `src/graph/community.zed` | Community detection | `PortCaps = []` | `modularity_score` and `label_propagation` |
| `src/graph/centrality_flow.zed` | Analytics parity suite | `PortCaps = []` | Louvain communities (`louvain_communities`, `louvain_default`) and unified `csr_*` centrality/flow/matching APIs |
| `src/graph/cyclic_arena_ffi.zed` | C-FFI cyclic arena | `PortCaps = []` | Single-arena `ZCG1` export/import/validate, `CyclicArenaHandle` lifecycle, and C header emitter |
| `src/graph/bench_pmu.zed` | PMU benchmarks | `PortCaps = []` | `1x -> 8x` scaling benchmarks for CSR degree, BFS, Tarjan SCC, Kahn topo, Kruskal MST |
| `src/graph/bench_centrality_flow_pmu.zed` | PMU benchmarks | `PortCaps = []` | `1x -> 8x` scaling benchmarks for PageRank, Louvain, Dinic, Hopcroft-Karp, Brandes |
| `src/graph/tests_paths.zed` | Executable test suite | `PortCaps = []` | `main()` suite covering CSR/Adj validation, BFS/DFS, shortest paths, negative cycles, APSP |
| `src/graph/tests_struct.zed` | Executable test suite | `PortCaps = []` | `main()` suite covering Kruskal/Prim MST, Tarjan SCC, WTO, Kahn topo |
| `src/graph/tests_network.zed` | Executable test suite | `PortCaps = []` | `main()` suite covering connectivity, cuts, BCC, centrality, k-core, flows, matching, communities |
| `src/graph/tests_centrality_flow.zed` | Executable test suite | `PortCaps = []` | `main()` FrankenNetworkX parity suite for PageRank, Brandes, closeness, Dinic, Hopcroft-Karp, Louvain |
| `src/graph/tests/core_structures_tests.zed` | Unit tests | `PortCaps = []` | Branch-coverage tests for `types`, `heap`, `csr`, `adj` |
| `src/graph/tests/paths_traversal_tests.zed` | Unit tests | `PortCaps = []` | Branch-coverage tests for `traversal`, `shortest_path`, `apsp` |
| `src/graph/tests/structure_tests.zed` | Unit tests | `PortCaps = []` | Branch-coverage tests for `mst`, `scc_topo`, `connectivity` |
| `src/graph/tests/network_flow_tests.zed` | Unit tests | `PortCaps = []` | Branch-coverage tests for `centrality`, `centrality_flow`, `community`, `flow_match` |
| `src/graph/tests/cyclic_arena_ffi_tests.zed` | Unit tests | `PortCaps = []` | Roundtrip, lifecycle, header-error, and body-error tests for `cyclic_arena_ffi` |
| `src/graph/tests/existing_suites_tests.zed` | Wrapper test suite | `PortCaps = []` | Invokes `tests_struct`, `tests_paths`, `tests_network`, `tests_centrality_flow`, facade, and PMU kernels |
| `src/graph/tests/bench_pmu_tests.zed` | Entry coverage test | `PortCaps = []` | Invokes `src.graph.bench_pmu.run_bench_pmu` |
| `src/graph/tests/bench_cf_pmu_tests.zed` | Entry coverage test | `PortCaps = []` | Invokes `src.graph.bench_centrality_flow_pmu.run_bench_cf_pmu` |
| `src/graph/tests/tests_paths_entry_tests.zed` | Entry coverage test | `PortCaps = []` | Invokes `src.graph.tests_paths.run_tests_paths` |
| `src/graph/tests/tests_struct_entry_tests.zed` | Entry coverage test | `PortCaps = []` | Invokes `src.graph.tests_struct.run_tests_struct` |
| `src/graph/tests/tests_network_entry_tests.zed` | Entry coverage test | `PortCaps = []` | Invokes `src.graph.tests_network.run_tests_network` |
| `src/graph/tests/tests_cf_entry_tests.zed` | Entry coverage test | `PortCaps = []` | Invokes `src.graph.tests_centrality_flow.run_tests_centrality_flow` |

---

## 6. Running Tests & Benchmarks

From the `libzed` repository root:

```bash
# Type-check unit and executable suites
zedc check src/graph/tests/core_structures_tests.zed
zedc check src/graph/tests/paths_traversal_tests.zed
zedc check src/graph/tests/structure_tests.zed
zedc check src/graph/tests/network_flow_tests.zed
zedc check src/graph/tests/cyclic_arena_ffi_tests.zed
zedc check src/graph/tests/existing_suites_tests.zed

# Run unit test suites
zedc test src/graph/tests/core_structures_tests.zed
zedc test src/graph/tests/paths_traversal_tests.zed
zedc test src/graph/tests/structure_tests.zed
zedc test src/graph/tests/network_flow_tests.zed
zedc test src/graph/tests/cyclic_arena_ffi_tests.zed
zedc test src/graph/tests/existing_suites_tests.zed

# Run standalone executable parity & PMU benchmark suites
zedc run src/graph/tests_paths.zed
zedc run src/graph/tests_struct.zed
zedc run src/graph/tests_network.zed
zedc run src/graph/tests_centrality_flow.zed
zedc run src/graph/bench_pmu.zed
zedc run src/graph/bench_centrality_flow_pmu.zed
```
