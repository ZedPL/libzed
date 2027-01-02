# `libzed::algo` — Compiler & Systems Algorithms (Graphs, Fixpoints, E-Graphs, Incremental DAGs, PEG & Semantic Diff)

`libzed::algo` (`src/algo/`) is the pure-Zed algorithmic backbone of `libzed` with **zero ambient capabilities (`PortCaps = []`)** and zero compiler dependencies. Every algorithm is strictly iterative (explicit stacks/queues over flat arenas and CSR arrays) to guarantee predictable memory usage and stack safety under Zed's Perceus runtime.

The package provides six cohesive algorithmic subsystems:

1. **CSR Directed Graphs (`src.algo.graph`):** Flat CSR `DiGraph`, lexicographically smallest Kahn `topo_sort`, `O(V + E)` iterative Tarjan SCC, Bourdoncle Weak Topological Ordering (`bourdoncle_wto`), Cooper-Harvey-Kennedy immediate dominators & Cytron dominance frontiers, and `O(V + E)` canonical shortest cycle extraction.
2. **Abstract Interpretation & Fixpoints (`src.algo.fixpoint`):** Granger reduced product (`IntInterval x Congruence`), Bellman-Ford DBM and Lahiri-Musuvathi integer UTVPI relational feasibility checkers, and Bourdoncle WTO chaotic interval fixpoint solver with configurable widening.
3. **E-Graphs & Equality Saturation (`src.algo.egraph`):** Flat-arena congruence-closure e-graph backed by `UnionFind` and open-addressed hash-consing, bounded ring equality saturation, Knuth-Dijkstra bottom-up acyclic minimum-cost extraction, and independent `O(|cert|)` proof-forest certificate verification.
4. **Incremental Computation (`src.algo.incremental`):** Glitch-free incremental dependency DAG with `O(1)` epoch deduplication, Adapton early-cutoff wave propagation, and 5-tier `ChangeStratum` (`0..=4`) + 4-axis reactivity budget profiles with `@cryptosafe` secret clamping.
5. **Packrat & Left-Recursive PEG (`src.algo.peg`):** Validated bytecode PEG grammar runtime with flat `(rule, pos)` `O(|G| * N)` Packrat memoization, Squirrel/Warth seed-growing left-recursive expression parsing, well-formedness checking, and bijective pretty-printer round-trip verification.
6. **Alpha-Invariant Diff & Atomic Patching (`src.algo.diff_patch`):** Domain-separated BLAKE3-256 structural graph hashing (`AlphaGraph`), `O(N + M)` sorted snapshot diffing, topological CSR impact-cone analysis, and preimage-hash-verified atomic multi-hunk byte patching.

---

## 1. Quick Start — CSR Directed Graphs, Dominators & WTO

Build a flat CSR `DiGraph` from parallel edge arrays, run deterministic topological sort, Tarjan SCC, Bourdoncle WTO, and dominator / dominance-frontier queries:

```zed
PortCaps = [];

import src.algo.graph.{
    bourdoncle_wto,
    compute_dominators,
    digraph_from_edges,
    dom_frontier,
    dominates,
    shortest_cycle,
    tarjan_scc,
    topo_sort,
};

example_cfg_analysis() -> bool {
    // Loop CFG: 0 -> 1 -> 2 -> 1 (loop), 2 -> 3 (exit)
    g = digraph_from_edges(4, [0, 1, 2, 2], [1, 2, 1, 3]);

    is_cyclic = match topo_sort(g) {
        #acyclic(_) -> false,
        #cyclic(rem) -> rem.len > 0,
    };
    scc = tarjan_scc(g);
    wto = bourdoncle_wto(g, 0);
    dom = compute_dominators(g, 0);
    cyc = shortest_cycle(g);
    df1 = dom_frontier(dom, 1);

    is_cyclic
        && scc.comp_count == 3
        && wto.len > 0
        && dominates(dom, 0, 3)
        && dominates(dom, 1, 2)
        && cyc.len == 2
        && df1.len >= 0
}
```

---

## 2. E-Graph Equality Saturation & WTO Interval Fixpoints

Insert expressions into a flat-arena `EGraph`, saturate algebraic ring identities, extract the lowest-cost acyclic term, and run a Bourdoncle WTO interval fixpoint over a control-flow graph:

```zed
PortCaps = [];

import src.algo.egraph.{
    eg_add_node,
    eg_extract_acyclic,
    eg_new,
    eg_op_add,
    eg_op_const,
    eg_op_var,
    eg_saturate_bounded,
};
import src.algo.fixpoint.{
    scalar_from_range_mod,
    scalar_is_empty,
    wto_solve_edges,
};

example_egraph_and_fixpoint() -> bool {
    // Build (x + 0) in EGraph and saturate with ring identities
    eg0 = eg_new(32);
    (eg1, c_zero) = eg_add_node(eg0, eg_op_const(), -1, -1, 0);
    (eg2, c_x) = eg_add_node(eg1, eg_op_var(), -1, -1, 7);
    (eg3, c_add) = eg_add_node(eg2, eg_op_add(), c_x, c_zero, 0);
    eg4 = eg_saturate_bounded(eg3, 4);

    // Extract minimum-cost acyclic node (costs indexed by opcode 0..4)
    costs = [1, 1, 5, 8, 2];
    eg_ok = match eg_extract_acyclic(eg4, c_add, costs) {
        #invalidClass -> false,
        plan -> plan.best_cost == 1,
    };

    // Granger reduced product: [1, 10] intersect (0 mod 2) -> [2, 10]
    rs = scalar_from_range_mod(1, 10, 0, 2);

    // Solve interval fixpoint on linear CFG 0 -> 1 -> 2
    fp_ok = match wto_solve_edges(3, [0, 1], [1, 2], 0, 0, 0, [0, 1, 2], 2, 16) {
        #invalidCfg -> false,
        res -> res.converged && res.node_lo.len == 3,
    };

    eg_ok && !scalar_is_empty(rs) && fp_ok
}
```

---

## 3. Packrat PEG, Incremental Early-Cutoff DAG & Atomic Patching

Compile and run a Packrat PEG grammar, propagate a single input edit through an `IncDag` with Adapton early cutoff, and apply a BLAKE3-verified atomic patch:

```zed
PortCaps = [];

import src.algo.diff_patch.{
    PatchHunk,
    apply_patch_atomic,
    patch_hash_bytes,
    verify_patch_base_hash,
};
import src.algo.incremental.{
    inc_dag_build,
    inc_eval_wave_cutoff,
    stratum_static,
    stratum_wave_reactive,
};
import src.algo.peg.{
    peg_check_well_formed,
    peg_compile_rules,
    peg_op_lit,
    peg_op_seq,
    peg_parse_packrat,
};

example_peg_inc_patch() -> bool {
    // 1. Packrat PEG matching "ab" (bytes 97, 98)
    ops = [peg_op_lit(), peg_op_lit(), peg_op_seq()];
    arg_a = [97, 98, 0];
    arg_b = [0, 0, 1];
    peg_ok = match peg_compile_rules(ops, arg_a, arg_b) {
        #invalidGrammar -> false,
        gram -> if !peg_check_well_formed(gram) { false } else {
            match peg_parse_packrat(gram, 2, [97, 98]) {
                #invalidRule -> false,
                #cycleDetected -> false,
                res -> res.matched && res.end_pos == 2,
            }
        },
    };

    // 2. Incremental DAG: node 0 (Input=10) -> node 1 (Clamp param=5) -> node 2 (Add)
    inc_ok = match inc_dag_build(
        3,
        [0, 1],
        [1, 2],
        [10, 0, 0],
        [0, 4, 1],
        [0, 5, 0],
        [stratum_wave_reactive(), stratum_wave_reactive(), stratum_static()],
        [false, false, false],
    ) {
        #invalidDag -> false,
        #cyclic -> false,
        dag0 -> match inc_eval_wave_cutoff(dag0, 0, 20) {
            #invalidNode -> false,
            (_, stats) -> stats.cutoffs >= 1,
        },
    };

    // 3. BLAKE3-verified atomic multi-hunk patch
    base = [65, 66, 67, 68];
    digest = patch_hash_bytes(base);
    hunk = PatchHunk(start: 1, end: 3, replacement: [88, 89]);
    patch_ok = verify_patch_base_hash(base, digest) && match apply_patch_atomic(base, digest, [hunk]) {
        #staleHash -> false,
        #overlapConflict -> false,
        #outOfBounds -> false,
        patched -> patched.len == 4,
    };

    peg_ok && inc_ok && patch_ok
}
```

---

## 4. Public API Reference

### CSR Directed Graphs (`src/algo/graph.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `DiGraph` | `struct DiGraph { node_count: int[0..], offsets: [int], targets: [int] }` | Flat CSR directed graph |
| `TopoResult` | `type TopoResult = #acyclic(order: [int]) \| #cyclic(remaining: [int]);` | Kahn topological sort outcome |
| `SccResult` | `struct SccResult { comp_of: [int], comp_offsets: [int], comp_nodes: [int], comp_count: int[0..] }` | Tarjan SCC CSR component mapping |
| `WtoElem` | `type WtoElem = #vertex(id: int) \| #openComp(head: int) \| #closeComp(head: int);` | Bourdoncle Weak Topological Ordering token |
| `DomResult` | `struct DomResult { entry: int, idom: [int], rpo_order: [int], df_offsets: [int], df_nodes: [int] }` | Immediate dominators, RPO order, and dominance frontiers |
| `digraph_empty` / `digraph_from_edges` | `(node_count: int) -> DiGraph` / `(node_count: int, srcs: [int], dsts: [int]) -> DiGraph` | Construct an empty or edge-list CSR `DiGraph` |
| `digraph_node_count` / `digraph_edge_count` | `(g: DiGraph) -> int[0..]` | Query vertex and edge counts |
| `digraph_out_degree` / `digraph_out_neighbors` | `(g: DiGraph, u: int) -> int` / `[int]` | Query outgoing degree or neighbor slice of vertex `u` |
| `digraph_reverse` | `(g: DiGraph) -> DiGraph` | Compute transpose graph `G^T` in `O(V + E)` |
| `topo_sort` | `(g: DiGraph) -> TopoResult` | Lexicographically smallest Kahn topological sort via min-heap |
| `tarjan_scc` / `scc_nodes_of` | `(g: DiGraph) -> SccResult` / `(res: SccResult, cid: int) -> [int]` | Iterative `O(V + E)` Tarjan SCCs and component member lookup |
| `bourdoncle_wto` | `(g: DiGraph, entry: int) -> [WtoElem]` | Iterative Bourdoncle Weak Topological Ordering from `entry` |
| `compute_dominators` / `compute_dominators_lt` / `dominates` / `dom_frontier` | `(g: DiGraph, entry: int) -> DomResult` / `(g, entry) -> [int]` / `(dom, a, b) -> bool` / `(dom, v) -> [int]` | Cooper-Harvey-Kennedy dominators & dominance frontiers, plus near-linear `O((V + E) alpha(V, E))` balanced Lengauer-Tarjan dominators |
| `shortest_cycle` | `(g: DiGraph) -> [int]` | Canonical `O(V + E)` BFS shortest directed cycle (`[]` if acyclic) |

### Abstract Interpretation & Fixpoints (`src/algo/fixpoint.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `ReducedScalar` | `struct ReducedScalar { iv: IntInterval, cg: Congruence }` | Granger reduced-product scalar abstract value |
| `UtvpiGraph` | `struct UtvpiGraph { var_count: int[0..], srcs: [int], dsts: [int], weights: [int] }` | Weighted difference-constraint graph for DBM / `2N`-node UTVPI |
| `FixpointResult` | `struct FixpointResult { converged: bool, iterations: int[0..], node_lo: [int], node_hi: [int], node_unbounded_hi: [int] }` | Per-node interval fixpoint summary (`node_unbounded_hi[u] == 1` marks `+inf`) |
| `scalar_bottom` / `scalar_from_range_mod` | `() -> ReducedScalar` / `(lo, hi, rem, m: int) -> ReducedScalar` | Construct bottom or reduced `[lo, hi] intersect (rem mod m)` |
| `scalar_reduce_granger` / `scalar_is_empty` | `(iv: IntInterval, cg: Congruence) -> ReducedScalar` / `(s) -> bool` | Tighten bounds onto congruent endpoints and sharpen singletons |
| `scalar_meet` / `scalar_join` / `scalar_widen` | `(a: ReducedScalar, b: ReducedScalar) -> ReducedScalar` | Sound lattice intersection, join, and congruence-preserving widening |
| `scalar_contains_o1` | `(lo, hi, rem, modulus, x: int) -> int` | `O(1)` zero-allocation membership check (`2` if contained, `1` otherwise) |
| `utvpi_new` / `utvpi_add_diff` / `utvpi_add_unit_two_var` | `(var_count) -> UtvpiGraph` / `... -> UtvpiGraph \| #invalidVar` | Build DBM (`x_dst - x_src <= w`) or UTVPI (`sx*x + sy*y <= c`, `sx, sy in {-1, +1}`) constraints |
| `utvpi_check_feasible` / `utvpi_check_int_feasible` | `(g: UtvpiGraph, max_rounds: int) -> [int] \| #infeasible \| #fuelExhausted` | Bounded Bellman-Ford rational DBM / Lahiri-Musuvathi integer UTVPI feasibility |
| `wto_solve_fixpoint` / `wto_solve_edges` | `(g: DiGraph, entry, init_lo, init_hi, step_add, widen_after, max_iters) -> FixpointResult \| #invalidCfg` | Bourdoncle WTO chaotic interval fixpoint solver |

### E-Graphs & Equality Saturation (`src/algo/egraph.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `EGraph` | `struct EGraph { uf: UnionFind, node_op, node_c0, node_c1, node_val, node_cls: [int], ht_cap: int, ht_slots, pf_lhs, pf_rhs, pf_rule: [int] }` | Flat-arena hash-consed e-graph with proof-forest union log |
| `ExtractPlan` | `struct ExtractPlan { best_node: int, best_cost: int, best_op: int, best_val: int }` | Lowest-cost acyclic e-node selected for a target e-class |
| `ProofForestCert` | `struct ProofForestCert { step_kinds, step_a, step_b, step_aux: [int], goal_lhs: int, goal_rhs: int }` | Self-contained equality proof certificate |
| `eg_op_{const,var,add,mul,neg}` | `() -> int[0..=4]` | Opcode constants (`0=Const`, `1=Var`, `2=Add`, `3=Mul`, `4=Neg`) |
| `eg_new` / `eg_find_root_o1` | `(max_nodes: int) -> EGraph` / `(uf: UnionFind, cls: int) -> int` | Create flat e-graph (`max(16, max_nodes)`) / `O(1)` canonical root lookup (`root + 1` or `-1`) |
| `eg_add_node` | `(eg: EGraph, op: int, raw_c0: int, raw_c1: int, val: int) -> (EGraph, int)` | Hash-consing insertion with arity/bounds validation (`-1` if invalid/full) |
| `eg_union` / `eg_rebuild` | `(eg, a, b, rule_id) -> (EGraph, bool)` / `(eg) -> EGraph` | Merge e-classes (logging `rule_id`, `99` = congruence) and restore congruence closure |
| `eg_saturate_bounded` | `(eg: EGraph, max_iters: int) -> EGraph` | Bounded equality saturation applying algebraic ring identities |
| `eg_extract_acyclic` | `(eg: EGraph, target_cls: int, op_costs: [int]) -> ExtractPlan \| #invalidClass` | Knuth-Dijkstra bottom-up acyclic minimum-cost extraction |
| `eg_verify_proof_cert` | `(cert: ProofForestCert) -> bool` | Independent `O(\|cert\|)` proof-forest certificate verifier |

### Incremental Dependency DAG (`src/algo/incremental.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `BudgetProfile` | `struct BudgetProfile { profile_id: int[1..=4], memo_budget: int[0..], untrusted_cap: int[0..], hoist_init: bool, hoist_loop: bool }` | 4-axis reactivity profile (`1=#tiny`, `2=#balanced`, `3=#throughput`, `4=#playground`) |
| `IncDag` | `struct IncDag { node_count: int[0..], fwd: DiGraph, rev: DiGraph, topo_order, topo_rank, op_kinds, params, base_strata, vals, seen_epoch: [int], is_secret: [bool], epoch: int[0..] }` | Acyclic incremental DAG (`op_kinds`: `0=Input, 1=Add, 2=Mul, 3=Mod, 4=Clamp`) |
| `WaveStats` | `struct WaveStats { evaluated: int[0..], cutoffs: int[0..], final_epoch: int[0..] }` | Counters emitted by incremental wave propagation |
| `stratum_{static,init_once,loop_invariant,wave_reactive,hot_transient}` | `() -> int[0..=4]` | 5-tier `ChangeStratum` lattice constants (`0..=4`) |
| `stratum_join` / `stratum_clamp_secret` | `(a, b: int) -> int` / `(s: int, is_secret: bool) -> int[0..=4]` | Monotone stratum join (`max`) and `@cryptosafe` secret clamping to `4` |
| `inc_budget_profile` / `inc_o1_stratum_lookup` | `(profile_id: int) -> BudgetProfile \| #invalidProfile` / `(stratum, profile_id, is_secret) -> int` | Profile lookup and `O(1)` zero-allocation stratum admission score |
| `inc_dag_build` | `(node_count, srcs, dsts, init_vals, op_kinds, params, base_strata, is_secret) -> IncDag \| #invalidDag \| #cyclic` | Validate DAG, build forward/reverse CSR, and run initial topological evaluation |
| `inc_plan_strata` / `inc_eval_batch` | `(dag: IncDag) -> [int]` | `O(V + E)` monotone stratum planner / full-DAG topological batch oracle |
| `inc_eval_wave_cutoff` | `(dag: IncDag, edited_node: int, new_val: int) -> (IncDag, WaveStats) \| #invalidNode` | Incremental wave update with `O(1)` epoch dedup and Adapton early cutoff |

### Packrat & Left-Recursive PEG (`src/algo/peg.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `PegGrammar` | `struct PegGrammar { rule_count: int[0..], ops: [int], arg_a: [int], arg_b: [int] }` | Validated bytecode PEG rule table |
| `PegParseResult` | `struct PegParseResult { matched: bool, end_pos: int, memo_hits: int[0..], steps: int[0..] }` | Packrat parse result with match offset, memo hit count, and step count |
| `peg_op_{eps,lit,range,any,seq,choice,star,not,ref}` | `() -> int[0..=8]` | Bytecode PEG opcodes (`0=Eps` through `8=RuleRef`) |
| `peg_compile_rules` | `(ops: [int], arg_a: [int], arg_b: [int]) -> PegGrammar \| #invalidGrammar` | Validate opcodes, byte ranges, and rule references |
| `peg_rule_lookup_o1` / `peg_check_well_formed` | `(g: PegGrammar, rule_id: int) -> int` / `(g: PegGrammar) -> bool` | `O(1)` rule lookup / nullable-`Star` and zero-width left-recursion check |
| `peg_parse_packrat` | `(g: PegGrammar, start_rule: int, input: [int]) -> PegParseResult \| #invalidRule \| #cycleDetected` | Iterative `O(\|G\| * N)` Packrat parse from offset `0` |
| `peg_parse_left_rec` | `(g: PegGrammar, atom_rule: int, op_byte: int, input: [int]) -> (int, int) \| #parseError` | Squirrel/Warth seed-growing left-recursive parser for `E <- E op_byte atom / atom` |
| `peg_print_bijective` / `peg_verify_roundtrip` | `(tokens: [[int]], sep_byte: int) -> [int]` / `(g, start_rule, tokens, sep_byte) -> bool` | Flat byte-buffer printer and bijective print-then-parse roundtrip verifier |

### Alpha-Invariant Diff & Atomic Patching (`src/algo/diff_patch.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `AlphaGraph` | `struct AlphaGraph { node_count: int[0..], op_tags, const_vals, edge_src, edge_dst: [int] }` | Positional binder-independent directed graph |
| `SemanticDiff` | `struct SemanticDiff { added, removed, modified, unchanged: int[0..], changed_ids: [int] }` | Diff counts and sorted changed IDs across two snapshots |
| `ImpactReport` | `struct ImpactReport { affected_order: [int], affected_count: int[0..] }` | Topologically ordered downstream dependency cone |
| `PatchHunk` | `struct PatchHunk { start: int, end: int, replacement: [int] }` | Half-open byte replacement span `[start, end)` |
| `alpha_graph_hash` / `diff_digest_eq_o1` | `(g: AlphaGraph) -> Digest256 \| #invalidGraph` / `(a, b: Digest256) -> int` | Domain-separated BLAKE3-256 `#zir` graph hash and `O(1)` digest probe (`2` if equal, `1` else) |
| `semantic_diff_snapshots` | `(old_ids, old_hashes, new_ids, new_hashes: [int]) -> SemanticDiff \| #unsortedSnapshot` | `O(N + M)` two-pointer merge over strictly ascending `(id, hash)` snapshots |
| `compute_impact_cone` | `(node_count: int, edge_src, edge_dst, changed_nodes: [int]) -> ImpactReport \| #invalidGraph \| #cyclic` | Validates acyclicity and returns reachable downstream nodes in topological order |
| `patch_hash_bytes` / `verify_patch_base_hash` | `(base_bytes: [int]) -> Digest256` / `(base_bytes, expected_hash) -> bool` | BLAKE3-256 content preimage hash and verification |
| `apply_patch_atomic` | `(base_bytes: [int], expected_hash: Digest256, hunks: [PatchHunk]) -> [int] \| #staleHash \| #overlapConflict \| #outOfBounds` | Hash-verified atomic multi-hunk patch application |

---

## 5. Submodule & Contents Map (`src/algo/`)

| File | Role | Capabilities | Summary |
|---|---|---|---|
| `src/algo/graph.zed` | Public facade | `PortCaps = []` | `DiGraph`, `TopoResult`, `SccResult`, `WtoElem`, `DomResult` and graph algorithm entrypoints |
| `src/algo/graph/csr.zed` | Internal kernel | `PortCaps = []` | CSR graph construction, transpose, DFS pre/post order, and induced subgraph extraction |
| `src/algo/graph/topo.zed` | Internal kernel | `PortCaps = []` | Deterministic lexicographically smallest Kahn topological sort with binary min-heap |
| `src/algo/graph/scc.zed` | Internal kernel | `PortCaps = []` | Strictly iterative `O(V + E)` Tarjan SCC and Bourdoncle WTO kernels |
| `src/algo/graph/dom.zed` | Internal kernel | `PortCaps = []` | Iterative Cooper-Harvey-Kennedy immediate dominators and Cytron dominance frontiers |
| `src/algo/graph/dom_lt.zed` | Internal kernel | `PortCaps = []` | Balanced Lengauer-Tarjan Appendix B link-eval forest and `O((V + E) alpha(V, E))` immediate dominators |
| `src/algo/graph/cycle.zed` | Internal kernel | `PortCaps = []` | Canonical `O(V + E)` BFS shortest directed cycle extraction |
| `src/algo/fixpoint.zed` | Public facade | `PortCaps = []` | `ReducedScalar` Granger product, `UtvpiGraph`, and `wto_solve_fixpoint` / `wto_solve_edges` |
| `src/algo/fixpoint/kernels.zed` | Internal kernel | `PortCaps = []` | Bellman-Ford DBM/UTVPI feasibility, Lahiri-Musuvathi integer tightening, and WTO interval sweep |
| `src/algo/egraph.zed` | Public facade | `PortCaps = []` | `EGraph`, `ExtractPlan`, `ProofForestCert`, saturation, extraction, and proof verification |
| `src/algo/egraph/kernels.zed` | Internal kernel | `PortCaps = []` | Open-addressed hash-consing, congruence-closure rebuild, bottom-up extraction, and proof verifier |
| `src/algo/incremental.zed` | Public facade | `PortCaps = []` | 5-tier `ChangeStratum`, `BudgetProfile`, `IncDag`, `WaveStats`, and incremental wave API |
| `src/algo/incremental/wave.zed` | Internal kernel | `PortCaps = []` | Topological-rank min-heap, DAG validator, node evaluator, and Adapton early-cutoff wave kernel |
| `src/algo/peg.zed` | Public facade | `PortCaps = []` | `PegGrammar`, `PegParseResult`, Packrat parse, Squirrel left-recursion, and bijective printer |
| `src/algo/peg/vm.zed` | Internal kernel | `PortCaps = []` | PEG bytecode validator, well-formedness checker, and iterative memoized Packrat VM |
| `src/algo/diff_patch.zed` | Public facade | `PortCaps = []` | `AlphaGraph`, `SemanticDiff`, `ImpactReport`, `PatchHunk`, hashing, diffing, and atomic patching |
| `src/algo/diff_patch/kernels.zed` | Internal kernel | `PortCaps = []` | Ascending snapshot merge, CSR impact-cone BFS, and slice-copying kernels |
| `src/algo/algo_audit_test.zed` | Regression/audit tests | `PortCaps = []` | Adversarial negative controls for PEG star memoization, e-graph arity, Granger singleton, UTVPI, WTO |
| `tests/algo_bench_pmu.zed` | PMU scaling benchmarks | `PortCaps = []` | `1x -> 8x` scaling benchmark kernels (`bench_peg_run`, `bench_alloc_peg_star_memo`, `bench_o1_scalar_contains`) |
| `src/algo/tests/graph_tests.zed` | Unit tests | `PortCaps = []` | Unit tests for `src.algo.graph`, `csr`, `topo`, and `cycle` |
| `src/algo/tests/graph_dom_scc_tests.zed` | Unit tests | `PortCaps = []` | Unit tests for `src.algo.graph.dom` and `src.algo.graph.scc` |
| `src/algo/tests/graph_dom_lt_tests.zed` | Unit tests | `PortCaps = []` | Differential parity & `LtForest` unit tests for `src.algo.graph.dom_lt` |
| `src/algo/tests/fixpoint_tests.zed` | Unit tests | `PortCaps = []` | Unit tests for `src.algo.fixpoint` and `src.algo.fixpoint.kernels` |
| `src/algo/tests/egraph_tests.zed` | Unit tests | `PortCaps = []` | Unit tests for `src.algo.egraph` and `src.algo.egraph.kernels` |
| `src/algo/tests/incremental_tests.zed` | Unit tests | `PortCaps = []` | Unit tests for `src.algo.incremental` and `src.algo.incremental.wave` |
| `src/algo/tests/peg_tests.zed` | Unit tests | `PortCaps = []` | Unit tests for `src.algo.peg` and `src.algo.peg.vm` |
| `src/algo/tests/diff_patch_tests.zed` | Unit tests | `PortCaps = []` | Unit tests for `src.algo.diff_patch` and `src.algo.diff_patch.kernels` |
| `tests/algo_bench_pmu_tests.zed` | Smoke tests | `PortCaps = []` | Smoke and coverage tests for `tests.algo_bench_pmu` |

---

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check unit, audit, and benchmark suites
zedc check src/algo/tests/graph_tests.zed
zedc check src/algo/tests/graph_dom_scc_tests.zed
zedc check src/algo/tests/graph_dom_lt_tests.zed
zedc check src/algo/tests/fixpoint_tests.zed
zedc check src/algo/tests/egraph_tests.zed
zedc check src/algo/tests/incremental_tests.zed
zedc check src/algo/tests/peg_tests.zed
zedc check src/algo/tests/diff_patch_tests.zed
zedc check tests/algo_bench_pmu_tests.zed
zedc check src/algo/algo_audit_test.zed

# Execute unit & audit test suites
zedc test src/algo/tests/graph_tests.zed
zedc test src/algo/tests/graph_dom_scc_tests.zed
zedc test src/algo/tests/graph_dom_lt_tests.zed
zedc test src/algo/tests/fixpoint_tests.zed
zedc test src/algo/tests/egraph_tests.zed
zedc test src/algo/tests/incremental_tests.zed
zedc test src/algo/tests/peg_tests.zed
zedc test src/algo/tests/diff_patch_tests.zed
zedc test tests/algo_bench_pmu_tests.zed
zedc test src/algo/algo_audit_test.zed
```
