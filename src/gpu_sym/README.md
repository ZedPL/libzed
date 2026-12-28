# `libzed::gpu_sym` — GPU Shared-Memory Swizzle, Warp Coalescing & Symbolic Equivalence

`libzed::gpu_sym` (`src/gpu_sym/`) is a pure-Zed GPU kernel verification and symbolic lowering
toolkit with **zero ambient capabilities (`PortCaps = []`)** and **zero C dependencies**.

It provides four static verification and synthesis engines for GPU / SIMD code generation:

1. **GF(2) Shared-Memory Bank-Conflict-Free Swizzle Synthesis (`swizzle`)**:
   Models 32-bank GPU shared memory (4-byte banks) and 2D tile layouts `(row, col) -> bank_id`,
   verifying arbitrary tile accesses (`verify_tile_access`) and warp access modes (`#rowMajor`,
   `#colMajor`, `#mmaTransposed`) or synthesizing conflict-free XOR swizzle parameters
   (`synthesize_swizzle`).
2. **Coalesced Warp Memory Alignment & Low-Bit Tensor Tile Proofs (`coalesce`)**:
   Computes exact 32 B / 128 B cache-line sector counts for 32-lane warp accesses across
   `#f4e2m1` (FP4), `#f8e4m3` (FP8), `#bf16`, `#f16`, `#f32`, and `#f64` tiles (`verify_coalesced`)
   and arbitrary per-lane byte address arrays (`verify_warp_addrs`).
3. **Warp Barrier-Divergence, Intra-Tile Race & `@cryptosafe` Checker (`warp_verify`)**:
   Runs an `O(N)` iterative static control-flow analyzer over structured GPU kernel IR (`KernelNode`)
   to detect thread-divergent barrier deadlocks (`#barrierDivergence`), unsynchronized shared-memory
   read/write races (`#sharedRace`), and secret-dependent branches or addresses under `@cryptosafe`
   mode (`#secretBranchLeak`, `#secretAddrLeak`).
4. **Loop-Free Bitvector Symbolic Equivalence & Cost-Model Lowering (`sym_equiv`)**:
   Verifies peephole rewrites (`#lea`, `#cmov`, `#bitselect`, `#popcnt`, Lemire `#fastDiv`,
   `#nanCanon`) over loop-free bitvector DAGs (`BvDag`), returning an `EquivProof` or a concrete
   `#counterexample([int])`, and selects the lowest-cost lowering (`select_lowering`) for
   `#x86Avx2`, `#armNeon`, `#nvidiaSm90`, or `#amdCdna3`.

## 1. Quick Start — Swizzle Synthesis & Low-Bit Tensor Coalescing Proof

```zed
import src.gpu_sym.coalesce.{
    TileAccess,
    verify_coalesced,
    warp_footprint_bytes,
};
import src.gpu_sym.swizzle.{
    identity_swizzle,
    synthesize_swizzle,
    verify_warp_swizzle,
};

example_swizzle_and_coalesce() -> bool {
    // Synthesize a conflict-free GF(2) swizzle for a 32-word stride column-major warp access
    swiz_ok = match synthesize_swizzle(32, #colMajor) {
        #noConflictFreeSwizzle -> false,
        spec -> match verify_warp_swizzle(spec, #colMajor) {
            (#bankConflict(_) | #invalidSpec) -> false,
            distinct_banks -> distinct_banks == 32,
        },
    };

    // Prove optimal 128 B cache-sector coalescing for a contiguous FP4 (f4e2m1) warp tile
    f4_acc = TileAccess(dtype: #f4e2m1, base_byte: 0, stride_elems: 1, sector_bytes: 32);
    coal_ok = match verify_coalesced(f4_acc) {
        (#uncoalesced(_) | #invalidAccess) -> false,
        pf -> pf.aligned
            && pf.sectors == pf.optimal_sectors
            && warp_footprint_bytes(#f4e2m1) == 16,
    };

    swiz_ok && coal_ok
}
```

## 2. Warp Barrier-Divergence, Race & `@cryptosafe` Verification

```zed
import src.gpu_sym.warp_verify.{
    barrier_node,
    if_node,
    seq_node,
    shared_load_node,
    shared_store_node,
    verify_kernel,
};

example_warp_verify() -> bool {
    // Store to shared slot 0 -> uniform barrier -> load from shared slot 0
    nodes = [
        seq_node(1, -1),
        shared_store_node(0, #laneAddr, 2),
        barrier_node(3),
        shared_load_node(0, #laneAddr, -1),
    ];
    match verify_kernel(nodes, 0, true) {
        (#barrierDivergence(_) | #sharedRace(_) | #secretBranchLeak(_) | #secretAddrLeak(_) | #invalidIr) -> false,
        summary -> summary.barriers == 1 && summary.shared_ops == 2 && summary.cryptosafe_ok,
    }
}
```

## 3. Bitvector Symbolic Equivalence & Target Cost-Model Lowering

```zed
import src.gpu_sym.sym_equiv.{
    BvDag,
    bv_bin,
    bv_const,
    bv_input,
    bv_lea,
    select_lowering,
};

example_sym_equiv_lea() -> bool {
    // Prove `(x0 + (x1 << 2))` == `lea(x0, x1, 2)` on 8-bit bitvectors and pick lower-cost x86Avx2 lowering
    lhs = BvDag(
        width: 8,
        num_inputs: 2,
        nodes: [
            bv_input(0),
            bv_input(1),
            bv_const(2),
            bv_bin(#shl, 1, 2),
            bv_bin(#add, 0, 3),
        ],
        root: 4,
    );
    rhs = BvDag(
        width: 8,
        num_inputs: 2,
        nodes: [
            bv_input(0),
            bv_input(1),
            bv_lea(0, 1, 2),
        ],
        root: 2,
    );
    match select_lowering(lhs, rhs, #x86Avx2) {
        (#counterexample(_) | #invalidDag) -> false,
        dec -> dec.saved_cost > 0 && dec.cases_checked > 0,
    }
}
```

## 4. Public API Reference

### Shared-Memory Swizzle (`src/gpu_sym/swizzle.zed`)

| Symbol / Function | Signature / Purpose |
|---|---|
| `AccessMode` | `#rowMajor \| #colMajor \| #mmaTransposed` |
| `SwizzleSpec` | `{ bits: int, base: int, shift: int, stride_words: int }` |
| `identity_swizzle(stride_words)` | Constructs an unswizzled `SwizzleSpec` (`bits = 0, base = 0, shift = 0`) |
| `swizzle_bank_raw(row, col, stride_words, bits, shift)` / `swizzle_bank(spec, row, col)` | Computes 0..31 shared-memory bank ID for `(row, col)` |
| `verify_tile_access(spec, rows, cols)` | Checks arbitrary `(rows, cols)` accesses -> `int \| #bankConflict(int) \| #invalidSpec` |
| `verify_warp_swizzle(spec, mode)` | Verifies a 32-lane warp access mode -> `int \| #bankConflict(int) \| #invalidSpec` |
| `synthesize_swizzle(stride_words, target_mode)` | Synthesizes a conflict-free `SwizzleSpec \| #noConflictFreeSwizzle` |

### Warp Memory Coalescing (`src/gpu_sym/coalesce.zed`)

| Symbol / Function | Signature / Purpose |
|---|---|
| `Dtype` | `#f4e2m1 \| #f8e4m3 \| #bf16 \| #f16 \| #f32 \| #f64` |
| `TileAccess` | `{ dtype: Dtype, base_byte: int, stride_elems: int, sector_bytes: int }` |
| `CoalesceProof` | `{ dtype: Dtype, warp_bytes: int, sectors: int, optimal_sectors: int, aligned: bool }` |
| `dtype_bits(dtype)` / `warp_footprint_bytes(dtype)` | Bit width per element and contiguous 32-lane warp byte footprint |
| `count_tile_sectors(acc)` | Counts touched cache sectors for `TileAccess` |
| `verify_coalesced(acc)` | Proves optimal coalescing -> `CoalesceProof \| #uncoalesced(int) \| #invalidAccess` |
| `verify_warp_addrs(byte_addrs, elem_bytes, sector_bytes)` | Verifies coalescing over explicit per-lane byte addresses |

### Warp Control-Flow & `@cryptosafe` Verifier (`src/gpu_sym/warp_verify.zed`)

| Symbol / Function | Signature / Purpose |
|---|---|
| `OpKind` | `#seq \| #ifBranch \| #loop \| #barrier \| #sharedLoad \| #sharedStore` |
| `CondKind` / `AddrKind` | `#uniform \| #threadDivergent \| #secretCond`; `#uniformAddr \| #laneAddr \| #secretAddr` |
| `KernelNode` | Structured IR node (`kind`, `cond`, `addr_kind`, `slot`, `first_child`, `next_sibling`) |
| `VerifySummary` | `{ nodes_checked: int, barriers: int, shared_ops: int, cryptosafe_ok: bool }` |
| `VerifyError` | `#barrierDivergence(int) \| #sharedRace(int) \| #secretBranchLeak(int) \| #secretAddrLeak(int) \| #invalidIr` |
| `seq_node` / `if_node` / `loop_node` / `barrier_node` / `shared_load_node` / `shared_store_node` | Constructors for structured `KernelNode` arrays |
| `verify_kernel(nodes, root, cryptosafe)` | Runs `O(N)` iterative barrier, race, and constant-time trace verification |

### Bitvector Symbolic Equivalence (`src/gpu_sym/sym_equiv.zed`)

| Symbol / Function | Signature / Purpose |
|---|---|
| `BvOp` | `#input \| #constVal \| #add \| #sub \| #mul \| #udiv \| #shl \| #shr \| #bitAnd \| #bitOr \| #bitXor \| #lea \| #cmov \| #bitselect \| #popcnt \| #fastDiv \| #nanCanon` |
| `TargetArch` / `PickChoice` | `#x86Avx2 \| #armNeon \| #nvidiaSm90 \| #amdCdna3`; `#keepLhs \| #pickRhs` |
| `BvNode` / `BvDag` / `EquivProof` / `LoweringDecision` | Bitvector expression DAG, equivalence proof, and architecture-aware cost selection |
| `bv_{input,const,bin,lea,cmov,bitselect,unary,fast_div}` | Constructors for `BvNode` entries |
| `eval_dag(dag, inputs)` / `dag_cost(dag, arch)` | Evaluates a `BvDag` on concrete inputs and computes target instruction cost |
| `check_equiv(lhs, rhs)` | Proves semantic equivalence -> `EquivProof \| #counterexample([int]) \| #invalidDag` |
| `select_lowering(lhs, rhs, arch)` | Verifies equivalence and picks lower-cost DAG -> `LoweringDecision \| #counterexample([int]) \| #invalidDag` |

## 5. Submodule & Contents Map (`src/gpu_sym/`)

| File | LOC | Role & Contents |
|---|---:|---|
| `src/gpu_sym/swizzle.zed` | 178 | 32-bank GF(2) shared-memory swizzle synthesizer and tile/warp verifier |
| `src/gpu_sym/coalesce.zed` | 134 | Low-bit tensor (`f4e2m1`..`f64`) warp sector-counting and coalescing proofs |
| `src/gpu_sym/warp_verify.zed` | 492 | `O(N)` warp barrier-divergence, shared-memory race, and `@cryptosafe` checker |
| `src/gpu_sym/sym_equiv.zed` | 323 | Loop-free bitvector symbolic equivalence prover and target cost-model selector |
| `src/gpu_sym/parity_driver.zed` | 150 | 4-way differential parity driver (`main()`) |
| `src/gpu_sym/bench_pmu.zed` | 166 | Hardware-PMU `1x -> 8x` scaling benchmarks and fail-closed negative controls (`main()`) |
| `src/gpu_sym/gpu_sym_test.zed` | 392 | Exhaustive unit tests and fail-closed negative controls across all 4 engines |
| `src/gpu_sym/tests/gpu_sym_tests.zed` | 441 | Comprehensive branch coverage tests for `coalesce`, `swizzle`, `sym_equiv`, `warp_verify`, and `parity_driver` |
| `src/gpu_sym/tests/gpu_sym_bench_tests.zed` | 25 | Unit tests for `bench_pmu` helpers and scaling controls |

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check test suites and drivers
zedc check src/gpu_sym/gpu_sym_test.zed
zedc check src/gpu_sym/parity_driver.zed
zedc check src/gpu_sym/bench_pmu.zed
zedc check src/gpu_sym/tests/gpu_sym_tests.zed
zedc check src/gpu_sym/tests/gpu_sym_bench_tests.zed

# Run executable parity and PMU drivers
zedc run src/gpu_sym/parity_driver.zed
zedc run src/gpu_sym/bench_pmu.zed
```
