# `libzed::fuzz_smt` — Structure-Aware, Concolic & Differential Fuzzing Suite

`fuzz_smt` (`src/fuzz_smt/`) is a pure-Zed binary/concolic/SMT fuzzer and structured Zed-program
differential fuzzing toolkit. **21 of 22 modules carry zero ambient capabilities (`PortCaps = []`)**;
only the standalone CLI entrypoint `src/fuzz_smt/zed_fuzz_cli.zed` receives the least-privilege
`stdio` grant in `zed.manifest` (`src.fuzz_smt.zed_fuzz_cli: stdio`).

`fuzz_smt` is organized into three tightly integrated layers:

1. **Binary Taint, Structure-Aware Mutation & Concolic/SMT Solving** — dynamic byte-taint
   provenance (`taint_infer.zed`), schema-preserving mutation with automatic length/CRC32/Adler-32/XOR
   recomputation (`mutator.zed`), single-guard and generational concolic negation (`concolic.zed`),
   coupled multi-variable `QF_LIA` / `QF_BV` solving backed by `libzed::smt` (`smt_bridge_lia.zed`,
   `smt_bridge.zed`), and AFL-style coverage bitmaps + `ddmin` / schema-aware shrinking
   (`corpus_shrink.zed`).
2. **Unified Coverage-Guided + SMT Corpus Runner (`unified_corpus_runner.zed`)** — end-to-end
   deterministic xorshift scheduler, bucketed edge-coverage bitmap, concolic boundary seed
   synthesizer, and Zeller `ddmin` crash minimizer in a single `PortCaps = []` harness.
3. **Structured Zed-Program Differential Fuzzer** — deterministic SplitMix64 + Xoshiro256++
   grammar/torture generators (`zed_ast_gen.zed`, `zed_fuzz_gen.zed`), bounded line-level `ddmin`
   shrinkers (`zed_prog_shrink.zed`), 5-mode differential & `@cryptosafe` policy oracle
   (`zed_diff_oracle.zed`), and the `zed-fuzz` CLI (`zed_fuzz_cli.zed`).

---

## 1. Quick Start — Coupled `QF_LIA` & `QF_BV` Concolic Path Solving

Use `src.fuzz_smt.smt_bridge` and `src.fuzz_smt.smt_bridge_lia` to solve multi-byte, multi-offset
coupled path constraints directly via `libzed::smt` with independent model certification.

```zed
PortCaps = [];

import src.fuzz_smt.smt_bridge.{solve_path_conjunction_lia};
import src.fuzz_smt.smt_bridge_lia.{RelGuard, RelTerm};

example_coupled_lia_concolic() -> bool {
    // 2-byte input buffer [x, y] constrained by: x + y == 100 && x - y == 24
    buf = [0, 0];
    g1 = RelGuard(
        branch_id: 1,
        terms: [
            RelTerm(offset: 0, width: 1, coeff: 1),
            RelTerm(offset: 1, width: 1, coeff: 1),
        ],
        addend: 0,
        op: #opEq,
        mask_or_shift: 0,
        rhs: 100,
        taken: true,
        generation: 0,
    );
    g2 = RelGuard(
        branch_id: 2,
        terms: [
            RelTerm(offset: 0, width: 1, coeff: 1),
            RelTerm(offset: 1, width: 1, coeff: -1),
        ],
        addend: 0,
        op: #opEq,
        mask_or_shift: 0,
        rhs: 24,
        taken: true,
        generation: 0,
    );

    res = solve_path_conjunction_lia(buf, [g1, g2], 200);
    x = res.mutated_buf[0] else #outOfBounds -> @sentinel -1;
    y = res.mutated_buf[1] else #outOfBounds -> @sentinel -1;
    res.solved && x == 62 && y == 38
}
```

---

## 2. Unified Coverage-Guided + SMT Corpus Runner & `ddmin` Shrinking

`src.fuzz_smt.unified_corpus_runner` drives a target function `[int] -> TargetOutcome` with
energy-weighted corpus scheduling, AFL-style logarithmic edge buckets, SMT boundary seed
synthesis, and automatic crash minimization.

```zed
PortCaps = [];

import src.fuzz_smt.unified_corpus_runner.{
    BranchGuard,
    TargetOutcome,
    run_unified_corpus,
    runner_config_default,
};

sample_target(inp: [int]) -> TargetOutcome {
    v0 = inp[0] else #outOfBounds -> @sentinel 0;
    hit_magic = v0 == 42;
    edges = if hit_magic then [1, 7] else [1];
    guards = [BranchGuard(branch_id: 1, input_idx: 0, op: 0, rhs: 42, taken: hit_magic)];
    TargetOutcome(crashed: hit_magic, crash_code: if hit_magic then 99 else 0, edges:, guards:)
}

example_unified_runner() -> bool {
    cfg = runner_config_default(1337, 64);
    match run_unified_corpus(sample_target, [[1, 2, 3]], cfg) {
        #invalidBudget -> false,
        #invalidSeed -> false,
        #invalidBitmapSize -> false,
        #invalidMinLen -> false,
        #invalidMaxLen -> false,
        #invalidValueRange -> false,
        #emptyCorpus -> false,
        rep -> rep.crash_found && rep.crash_code == 99 && rep.minimized_input.len == 1,
    }
}
```

---

## 3. Structured Zed-Program Generation, Shrinking & Differential Oracle

Generate deterministic `SyntaxMode::DotAssign` Zed programs, audit `@cryptosafe` policy
compliance, evaluate multi-mode execution parity, and shrink failing reproducers with bounded
line-level `ddmin`.

```zed
PortCaps = [];

import src.fuzz_smt.zed_ast_gen.{GenConfig, generate_program, validate_generated_structure};
import src.fuzz_smt.zed_diff_oracle.{ModeOutcome, evaluate_with_source};
import src.fuzz_smt.zed_prog_shrink.{shrink_program, str_contains};

example_structured_diff_fuzz() -> bool {
    prog = generate_program(GenConfig(seed: 7, include_cryptosafe: true, max_stmts: 8));
    struct_ok = validate_generated_structure(prog.source);

    m1 = ModeOutcome(
        mode: #interpZedi,
        exit_code: 0,
        stdout_text: "ok",
        stderr_text: "",
        live_bytes: 0,
        verify_ok: true,
        timed_out: false,
    );
    m2 = ModeOutcome(
        mode: #nativeOpt,
        exit_code: 0,
        stdout_text: "ok",
        stderr_text: "",
        live_bytes: 0,
        verify_ok: true,
        timed_out: false,
    );
    rep = evaluate_with_source(prog.seed, prog.source, [m1, m2]);

    // Shrink a synthetic failing snippet preserving the marker line
    shrunk = shrink_program("a = 1;\nBUG_MARKER\nb = 2;", s -> str_contains(s, "BUG_MARKER"));

    struct_ok && rep.verdict == #oracleOk && shrunk.still_fails && shrunk.final_lines == 1
}
```

---

## 4. Public API Reference

### Taint Inference, Structure-Aware Mutation & Coverage Shrinking

| Module | Key Types & Functions | Purpose |
|---|---|---|
| `taint_infer.zed` | `TaintSpan`, `TaintedVal`, `InferredFieldKind`, `InferredField`, `TraceEventKind`, `TraceEvent`; `taint_read_{u8,u16_le,u32_le}`, `taint_{add,sub,mul,bitand,bitor,bitxor,shr,shl}`, `taint_cmp_eq`, `taint_check_{crc32,adler32,xorsum}`, `taint_record_{slice,index}`, `infer_fields_from_trace` | Tracks exact byte-provenance intervals through parser ops and infers magic, length, offset, count, tag, and checksum fields in `O(\|events\|)` |
| `mutator.zed` | `SchemaFieldKind`, `SchemaField`, `FormatSchema`, `MutOp`; `schema_from_inferred`, `recompute_schema_fields`, `mutate_coherent` | Applies bitflip, boundary-int, insert/delete, splice, and payload-resize mutations while automatically recomputing magic/length/offset and CRC32/Adler-32/XOR fields |
| `corpus_shrink.zed` | `CovMap`, `CorpusEntry`, `FuzzCorpus`; `cov_bucket`, `cov_edge_index`, `cov_map_new`, `cov_record_edges`, `corpus_new`, `corpus_submit`, `corpus_next_seed`, `shrink_ddmin`, `shrink_schema_aware` | Zero-alloc `O(1)` AFL edge-bucket coverage tracking, round-robin frontier corpus, generic `ddmin`, and schema-aware 1-minimal shrinking |

### Concolic Solver & `libzed::smt` Bridge

| Module | Key Types & Functions | Purpose |
|---|---|---|
| `concolic.zed` | `GuardOp`, `PathGuard`, `PathTrace`, `SolveResult`; `trace_new`, `trace_push`, `negate_guard_op`, `read_le_width`, `write_le_bytes`, `solve_single_guard`, `concolic_generational_candidates` | Records affine, bitmask, and shift path guards and negates branches in 1 step or generationally |
| `smt_bridge_lia.zed` | `RelOp`, `RelTerm`, `RelGuard`; `empty_rel_guard`, `bridge_width_max`, `bridge_bits`, `spans_overlap`, `rel_guard_negate_op`, `lia_solve_conjunction`, `collect_transitive_prefix` | Encodes coupled multi-offset `QF_LIA` relational constraints and solves via `lia_solve_int` + `verify_lia_int_model` |
| `smt_bridge.zed` | `solve_path_conjunction_lia`, `solve_path_conjunction_bv`, `solve_path_conjunction_bv_with_config`, `solve_rel_conjunction_bv`, `concolic_smt_generational_candidates` | Solves coupled `QF_LIA` and `QF_BV` guard conjunctions with prefix preservation and certified model write-back |

### Unified Corpus Runner & Structured Zed Differential Fuzzer

| Module | Key Types & Functions | Purpose |
|---|---|---|
| `unified_corpus_runner.zed` | `CorpusError`, `BranchGuard`, `TargetOutcome`, `RunnerConfig`, `CorpusEntry`, `CorpusRunReport`; `runner_config_default`, `validate_config`, `validate_seeds`, `bitmap_{new,bucket,covered_count,merge}`, `schedule_pick_index`, `mutate_input`, `smt_synthesize_seeds`, `ddmin_shrink`, `run_unified_corpus` | Self-contained coverage-guided + SMT concolic fuzzing loop with fail-closed validation and `ddmin` crash minimization |
| `zed_ast_gen.zed` | `Rng`, `GenConfig`, `GeneratedProgram`, `FEAT_MASK`; `splitmix64_step`, `rng_from_seed`, `rng_next`, `rng_range`, `generate_program`, `generate_corpus`, `validate_generated_structure` | Deterministic `SyntaxMode::DotAssign` Zed AST program generator covering unions, loops, records, closures, collections, and `@cryptosafe` |
| `zed_fuzz_gen.zed` | `FuzzRng`, `FuzzGenConfig`, `GeneratedTorture`, `DdminResult`, `FUZZ_FEAT`; `default_fuzz_config`, `generate_torture_program`, `generate_torture_corpus`, `audit_cryptosafe_pure`, `validate_torture_program`, `ddmin_lines`, `ddmin_shrink`, `ddmin_shrink_seed` | 11-feature torture program generator (`cow_len > 512`, BigInt, Hurwitz, unions, closures, `@cryptosafe`) + integrated `ddmin` shrinker |
| `zed_prog_shrink.zed` | `ShrinkResult`; `str_slice`, `str_index_of`, `str_contains`, `split_lines`, `join_lines`, `shrink_program_bounded`, `shrink_program` | Bounded deterministic line-level delta-minimization shrinker (`budget: int[1..=4096]`) |
| `zed_diff_oracle.zed` | `OracleVerdict`, `ExecMode`, `ModeOutcome`, `DifferentialReport`; `verdict_name`, `mode_name`, `mode_env_spec`, `check_cryptosafe_policy`, `evaluate_differential`, `evaluate_with_source`, `format_report` | 5-mode differential execution oracle (`#interpZedi`, `#nativeUnopt`, `#nativeOpt`, `#verifyLiveZero`, `#rtStrict`) + `@cryptosafe` static audit |
| `zed_fuzz_cli.zed` (`grants: stdio`) | `FuzzCliConfig`, `FuzzSummary`, `CliOut`; `parse_nonneg_int`, `parse_cli`, `run_fuzz_cli`, `dispatch_cli`, `emit_cli_out`, `main` | Standalone CLI (`--seed <N> --count <K> [--shrink] [--no-cryptosafe] [--help]`) |

---

## 5. Submodule & Contents Map (`src/fuzz_smt/`)

| File | Capabilities | Responsibilities |
|---|---|---|
| `taint_infer.zed` | `PortCaps = []` | Dynamic byte-taint propagation and relational field-structure inference |
| `mutator.zed` | `PortCaps = []` | Structure-aware grammar mutator with automatic 2-pass length/checksum recomputation |
| `concolic.zed` | `PortCaps = []` | Symbolic `PathGuard` collector and single-step / generational branch-negation solver |
| `corpus_shrink.zed` | `PortCaps = []` | AFL hit-count bucket coverage bitmap, frontier corpus, `ddmin`, and schema-aware shrinker |
| `smt_bridge_lia.zed` | `PortCaps = []` | `QF_LIA` relational guard types (`RelGuard`, `RelTerm`) and Simplex/B&B conjunction solver |
| `smt_bridge.zed` | `PortCaps = []` | Unified `QF_LIA` + `QF_BV` SMT concolic bridge and prefix-preserving generational search |
| `unified_corpus_runner.zed` | `PortCaps = []` | End-to-end coverage-guided + SMT concolic corpus runner and `ddmin` crash minimizer |
| `zed_ast_gen.zed` | `PortCaps = []` | Deterministic 6-feature Zed program generator and structural validator |
| `zed_fuzz_gen.zed` | `PortCaps = []` | 11-feature Zed torture program generator, `@cryptosafe` auditor, and `ddmin` shrinker |
| `zed_prog_shrink.zed` | `PortCaps = []` | Standalone bounded line-level Zed program delta-minimizer |
| `zed_diff_oracle.zed` | `PortCaps = []` | 5-mode differential execution oracle and `@cryptosafe` branchless policy checker |
| `zed_fuzz_cli.zed` | `stdio` (`zed.manifest`) | Least-privilege standalone CLI entrypoint (`main(m: MainArgs)`) |
| `parity_driver.zed` | `PortCaps = []` | 4-way differential parity driver exercising all 5 fuzz+SMT subsystems (`main() -> 13111`) |
| `bench_pmu.zed` | `PortCaps = []` | Hardware-PMU `1x -> 8x` scaling benchmarks for taint, mutation, concolic, and `O(1)` coverage |
| `smt_bench_pmu.zed` | `PortCaps = []` | Hardware-PMU `1x -> 8x` scaling benchmarks + `O(n^2)` negative control for the SMT bridge |
| `fuzz_test.zed` | `PortCaps = []` | End-to-end binary taint, concolic vs. blind fuzzing, coherent mutation, and `ddmin` tests (5 tests) |
| `smt_fuzz_test.zed` | `PortCaps = []` | End-to-end coupled `QF_LIA`/`QF_BV` SMT bridge, prefix preservation, and UNSAT tests (10 tests) |
| `tests/fuzz_core_tests.zed` | `PortCaps = []` | Branch-coverage unit tests for `concolic`, `corpus_shrink`, `mutator`, `taint_infer`, `bench_pmu`, `parity_driver` (5 tests) |
| `tests/fuzz_smt_bridge_tests.zed` | `PortCaps = []` | Branch-coverage unit tests for `smt_bridge_lia`, `smt_bridge`, and `smt_bench_pmu` (3 tests) |
| `tests/unified_corpus_runner_rtg_tests.zed` | `PortCaps = []` | RTG unit, deterministic replay, coverage growth, SMT synthesis, and shrinking tests (`main() -> 0`) |
| `tests/zed_fuzz_gen_tests.zed` | `PortCaps = []` | Unit, torture corpus, `ddmin`, and `@cryptosafe` negative-control tests for `zed_fuzz_gen` (`main() -> 0`) |
| `tests/zed_fuzz_tests.zed` | `PortCaps = []` | Unit, 25-program corpus, shrinker, differential oracle, and CLI dispatch tests (`main() -> 0`) |

---

## 6. Running Tests, Parity Drivers & CLI

From the `libzed` repository root:

```bash
# Type-check test suites, drivers, and CLI
zedc check src/fuzz_smt/fuzz_test.zed
zedc check src/fuzz_smt/smt_fuzz_test.zed
zedc check src/fuzz_smt/tests/fuzz_core_tests.zed
zedc check src/fuzz_smt/tests/fuzz_smt_bridge_tests.zed
zedc check src/fuzz_smt/tests/unified_corpus_runner_rtg_tests.zed
zedc check src/fuzz_smt/tests/zed_fuzz_gen_tests.zed
zedc check src/fuzz_smt/tests/zed_fuzz_tests.zed
zedc check src/fuzz_smt/parity_driver.zed
zedc check src/fuzz_smt/zed_fuzz_cli.zed

# Run unit test suites
zedc test --dot-assign src/fuzz_smt/fuzz_test.zed
zedc test --dot-assign src/fuzz_smt/smt_fuzz_test.zed
zedc test --dot-assign src/fuzz_smt/tests/fuzz_core_tests.zed
zedc test --dot-assign src/fuzz_smt/tests/fuzz_smt_bridge_tests.zed

# Run standalone RTG test executables & 4-way parity driver (parity_driver returns 13111)
zedc run src/fuzz_smt/tests/unified_corpus_runner_rtg_tests.zed
zedc run src/fuzz_smt/tests/zed_fuzz_gen_tests.zed
zedc run src/fuzz_smt/tests/zed_fuzz_tests.zed
zedc run src/fuzz_smt/parity_driver.zed

# Run the structured differential fuzzer CLI
zedc run src/fuzz_smt/zed_fuzz_cli.zed -- --seed 1 --count 5 --shrink
```
