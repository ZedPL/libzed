# `libzed::smt` — Pure-Zed Certifying CDCL SAT & SMT Solver Library

`smt` (`src/smt/`) is a clean-room, pure-Zed certifying CDCL SAT and CDCL(T) SMT solver library
with **zero C dependencies** and **zero ambient capabilities (`PortCaps = []`)** across all 32
modules. Every solver path operates over flat unboxed `[int]` arenas with Perceus `RC=1` in-place
updates, deterministic `@fuel` step budgets, and **fail-closed independent verification**:

- **SAT models** are checked directly against the original CNF formula (`verify_sat_model`) or
  word-level AST (`bv_eval_model`, `abv_verify_root`, `verify_lia_int_model`, `fp_verify_model`).
- **UNSAT proofs** are independently checked in linear `O(|C|)` time via **LRAT / RUP**
  (`verify_lrat_proof`), **SMT-LIB Alethe** (`verify_alethe_proof`), or exact rational **Farkas**
  certificates (`verify_farkas_cert`).

Supported logics and proof formats:

1. **CDCL SAT + Vivification (`cdcl/*`, `cdcl_core.zed`)** — 2-watched literals, VSIDS binary
   max-heap, 1-UIP conflict learning & clause minimization, subsumption, Luby restarts, level-0
   vivification, pluggable kernel dispatch, and `LRAT` emission.
2. **Dual Proof Certificates (`lrat_alethe.zed`)** — linear-time ASCII `LRAT` and SMT-LIB `Alethe`
   S-expression emission plus cross-checked self-verification (`certify_unsat_dual`).
3. **`QF_BV` & `QF_ABV` (`theories/bv_*.zed`, `theories/abv.zed`, `theory_bv_lia_dom.zed`)** —
   28-op `1..=64`-bit bitvector AST, known-bits (`tnum`) + unsigned interval abstract domain for
   early-UNSAT pruning, Tseitin bit-blasting, and lazy McCarthy `ROW-1`/`ROW-2`/congruence +
   Skolem extensionality axioms.
4. **`QF_IDL`, `QF_LRA`, `QF_LIA` & Coupled `QF_BV`+`QF_LIA` (`theories/lia_*.zed`, `theory_bv_lia.zed`)** —
   Bellman-Ford difference-logic fast path, exact `Rat` Dutertre-de Moura Simplex with Bland's
   anti-cycling rule, exact Farkas certificate extraction, iterative Branch-and-Bound cuts, and
   cross-theory BV/LIA bridge splitting.
5. **`QF_FP` (`theory_abv_fp.zed`)** — sound IEEE-754 interval arithmetic across all 5 rounding
   modes (`#rne`, `#rna`, `#rtp`, `#rtn`, `#rtz`), `NaN`/`+/-Inf` tracking, and fuel-bounded ICP.

---

## 1. Quick Start — Certified CDCL SAT & Dual `LRAT`/`Alethe` Proofs

Use `src.smt.core.smt_solve_sat_certified` or `src.smt.lrat_alethe.certify_unsat_dual` with
0-based encoded literals (`lit_pos(v) = 2*v`, `lit_neg(v) = 2*v + 1`, or `lit_from_dimacs`).

```zed
PortCaps = [];

import src.smt.cdcl.types.{lit_neg, lit_pos, sat_config_default};
import src.smt.core.{smt_solve_sat_certified};
import src.smt.lrat_alethe.{certify_unsat_dual};

example_sat_and_dual_proof() -> bool {
    cfg = sat_config_default();

    // Satisfiable 2-variable CNF: (x0 | x1) & (~x0 | x1)
    sat_clauses = [[lit_pos(0), lit_pos(1)], [lit_neg(0), lit_pos(1)]];
    sat_ok = match smt_solve_sat_certified(2, sat_clauses, cfg) {
        #satVerified(model) -> model[1] else #outOfBounds -> @sentinel false,
        _ -> false,
    };

    // Unsatisfiable 2-variable CNF: (x0) & (~x0 | x1) & (~x1) -> dual LRAT + Alethe proof
    unsat_clauses = [[lit_pos(0)], [lit_neg(0), lit_pos(1)], [lit_neg(1)]];
    unsat_ok = match certify_unsat_dual(2, unsat_clauses, cfg, 1000) {
        #dualUnsatVerified(_, _, lrat_txt, alethe_txt) ->
            lrat_txt.byte_len > 0 && alethe_txt.byte_len > 0,
        _ -> false,
    };

    sat_ok && unsat_ok
}
```

---

## 2. Certified `QF_BV` Bitvector & `QF_ABV` Array Read-Over-Write Solving

Build bitvector formulas in a `BvArena` and wrap them in an `AbvProblem` for McCarthy array
read-over-write (`select`/`store`) reasoning.

```zed
PortCaps = [];

import src.smt.cdcl.types.{sat_config_default};
import src.smt.core.{smt_solve_abv_certified, smt_solve_bv_certified};
import src.smt.theories.abv.{abv_base_array, abv_problem_new, abv_select, abv_store};
import src.smt.theories.bv_terms.{bv_arena_new, bv_bin, bv_const, bv_var};

example_bv_and_abv() -> bool {
    cfg = sat_config_default();

    // QF_BV: 8-bit x + 1 == 0 => x == 255
    a0 = bv_arena_new();
    (a1, x_id, x_var) = bv_var(a0, 8);
    (a2, c1) = bv_const(a1, 8, 1);
    (a3, c0) = bv_const(a2, 8, 0);
    (a4, sum_id) = bv_bin(a3, #bvAdd, 8, x_id, c1, 0);
    (a5, eq_id) = bv_bin(a4, #bvEq, 1, sum_id, c0, 0);
    bv_ok = match smt_solve_bv_certified(a5, eq_id, cfg) {
        #satVerified(model) -> (model[x_var] else #outOfBounds -> @sentinel -1) == 255,
        _ -> false,
    };

    // QF_ABV: ROW-1 contradiction: select(store(a, i, 77), i) != 77 is UNSAT
    p0 = abv_problem_new(bv_arena_new());
    (p1, arr0) = abv_base_array(p0);
    (b1, idx_id, _) = bv_var(p1.bv, 8);
    (b2, val_id) = bv_const(b1, 8, 77);
    (p2, arr1) = abv_store(p1 with { bv = b2 }, arr0, idx_id, val_id);
    (p3, sel_id) = abv_select(p2, arr1, idx_id, 8);
    (b3, eq_sel) = bv_bin(p3.bv, #bvEq, 1, sel_id, val_id, 0);
    (b4, neq_sel) = bv_bin(b3, #bvBoolNot, 1, eq_sel, -1, 0);
    p4 = p3 with { bv = b4, root_pred = neq_sel };
    abv_ok = match smt_solve_abv_certified(p4, 8, cfg) {
        #unsatVerified(_, lemmas) -> lemmas >= 1,
        _ -> false,
    };

    bv_ok && abv_ok
}
```

---

## 3. Certified `QF_LIA` Simplex / Branch-and-Bound & `QF_FP` Interval Solving

Solve integer linear constraints with exact rational Simplex + Farkas proofs + Branch-and-Bound
cuts (`src.smt.theories.lia_simplex`, `src.smt.theories.lia_farkas`), and floating-point constraints with fuel-bounded ICP
(`src.smt.theory_abv_fp`).

```zed
PortCaps = [];

import src.smt.theories.lia_farkas.{lin_ineq_ints, verify_lia_int_model};
import src.smt.theories.lia_simplex.{lia_solve_int};
import src.smt.theory_abv_fp.{
    FpProblem,
    fp_iv_range,
    fp_solve_icp,
    fp_verify_model,
};

example_lia_and_fp() -> bool {
    // QF_LIA: 2*x <= 3 and -2*x <= -1 => unique integer solution x == 1
    ineqs = [lin_ineq_ints([2], 3), lin_ineq_ints([-2], -1)];
    lia_ok = match lia_solve_int(1, ineqs, 200) {
        #sat(model) -> verify_lia_int_model(ineqs, model) && (model[0] else #outOfBounds -> @sentinel -1) == 1,
        _ -> false,
    };

    // QF_FP: x in [1.0, 2.0], y in [2.0, 3.0], z in [3.5, 4.5], x +_rne y == z
    fp_prob = FpProblem(
        domains: [fp_iv_range(1.0, 2.0), fp_iv_range(2.0, 3.0), fp_iv_range(3.5, 4.5)],
        constraints: [#fpAddEq(rm: #rne, a: 0, b: 1, dst: 2), #fpIsFinite(v: 2)],
    );
    fp_ok = match fp_solve_icp(fp_prob, 128) {
        #sat(witness, _, _) -> fp_verify_model(fp_prob, witness),
        _ -> false,
    };

    lia_ok && fp_ok
}
```

---

## 4. Public API Reference

### Unified Certified Facade (`src/smt/core.zed`) & Proof Certificates (`src/smt/lrat_alethe.zed`)

| Function | Signature / Purpose |
|---|---|
| `smt_solve_sat_certified(num_vars, clauses, cfg)` | Solves CNF via CDCL and certifies `#satVerified(model)` or `#unsatVerified(cert)` (fail-closed) |
| `smt_solve_bv_certified(arena, root_id, cfg)` | Solves `QF_BV` and certifies word-level model or LRAT UNSAT proof |
| `smt_solve_idl_certified(num_vars, diffs)` | Solves `QF_IDL` difference constraints via Bellman-Ford and certifies model or Farkas proof |
| `smt_solve_lra_certified(num_vars, ineqs, fuel)` | Solves `QF_LRA` via exact `Rat` Simplex and certifies model or Farkas proof |
| `smt_solve_abv_certified(prob, max_rounds, cfg)` | Solves `QF_ABV` via lazy McCarthy lemmas and certifies model or LRAT proof |
| `certify_{sat,bv,idl,lra,abv}_result(...)` | Standalone fail-closed certification wrappers for raw solver results |
| `lrat_emit_text(cert)` / `alethe_emit_sexp(ap)` | Linear `O(\|C\|)` ASCII LRAT and SMT-LIB Alethe S-expression emitters |
| `lrat_to_alethe(cert, fuel)` / `verify_alethe_proof(ap, fuel)` | Translates `LratProof` to `AletheProof` and cross-checks both in `O(\|C\|)` time |
| `certify_unsat_dual(num_vars, clauses, cfg, fuel)` | Solves CNF and emits + independently verifies both `LRAT` and `Alethe` certificates |

### CDCL SAT Core (`src/smt/cdcl/*`, `src/smt/cdcl_core.zed`)

| Module | Key Types & Functions | Purpose |
|---|---|---|
| `cdcl/types.zed` | `SatConfig`, `SatBackend`, `SatResult`, `LratStep`, `LratProof`, `LratVerdict`, `ClauseArena`, `WatchArena`, `VsidsHeap`, `CdclState`; `lit_{pos,neg,var,is_neg,not,from_dimacs,to_dimacs,eval}`, `sat_config_default`, `cdcl_state_new` | Core literal encoding (`2*v` / `2*v+1`), flat arenas, and solver state constructors |
| `cdcl/solver.zed` | `cdcl_solve(num_vars, clauses)`, `cdcl_solve_with_config(num_vars, clauses, cfg)`, `cdcl_solve_pluggable(num_vars, clauses, cfg, external_fn)` | Main CDCL loop with Luby restarts, phase saving, LRAT emission, and pluggable kernel hook |
| `cdcl/lrat.zed` | `verify_sat_model(clauses, model)`, `verify_lrat_proof(cert)` | Independent `O(\|F\|)` model checker and `O(\|C\|)` LRAT/RUP UNSAT verifier |
| `cdcl/vivify.zed` | `VivifyClauseResult`, `VivifyRoundResult`; `vivify_clause`, `vivify_round` | Level-0 inprocessing clause strengthening with exact LRAT RUP proof steps |
| `cdcl_core.zed` | `CdclCoreConfig`, `CdclCoreCertResult`, `VivifyCnfSummary`; `cdcl_core_config_default`, `cdcl_core_config`, `cdcl_core_solve`, `cdcl_core_solve_with_config`, `cdcl_core_solve_certified`, `cdcl_core_vivify_cnf`, `cdcl_core_verify_{lrat,model}`, `cdcl_core_dimacs_lit` | High-level CDCL SAT core with integrated vivification and certified solving |

### Theory Solvers (`src/smt/theories/*`, `src/smt/theory_*.zed`)

| Module | Key Types & Functions | Purpose |
|---|---|---|
| `theories/bv_terms.zed` | `BvOp` (28 ops), `BvNode`, `BvArena`, `BvDomain`; `bv_arena_new`, `bv_var`, `bv_const`, `bv_bin`, `bv_un`, `bv_eval_model`, `bv_simplify_arena`, `bv_{pow2,mask,wrap,to_signed,get_bit}` | `1..=64`-bit bitvector AST, exact word-level semantics, constant folding, and model evaluator |
| `theories/bv_gates.zed` & `bv_blast.zed` | `BlastCtx`, `BvResult`; `blast_{ctx_new,and,or,xor,ite,add_carry,sub_carry,eq,ult,ule,slt,sle}`, `bv_bitblast`, `bv_solve` | Tseitin CNF circuits, full bit-blaster (mul, udiv/urem, shifts, extract/concat, zext/sext), and verified `QF_BV` solver |
| `theories/abv.zed` | `ArrKind`, `ArrNode`, `ArrSelect`, `AbvProblem`, `AbvResult`; `abv_problem_new`, `abv_base_array`, `abv_store`, `abv_select`, `abv_solve`, `abv_verify_root` | Lazy McCarthy `ROW-1`/`ROW-2`/congruence `QF_ABV` solver and independent root verifier |
| `theories/lia_farkas.zed` & `lia_simplex.zed` | `LinIneq`, `DiffConstraint`, `FarkasCert`, `FarkasVerdict`, `IdlResult`, `SimplexRatResult`, `LiaIntResult`; `lin_ineq_ints`, `verify_lia_{rat,int}_model`, `verify_farkas_cert`, `idl_solve_bellman_ford`, `simplex_solve_rat`, `lia_solve_int` | Bellman-Ford `QF_IDL`, exact `Rat` Simplex + Farkas extraction, and iterative Branch-and-Bound `QF_LIA` |
| `theory_bv_lia_dom.zed` | `BvDomainVerdict`, `BvAnalysis`, `BvDomainSolveResult`; `bv_dom_{empty,const,top,normalize,meet,disjoint,transfer}`, `bv_abstract_analyze`, `bv_encode_var_domains`, `bv_solve_with_domain` | Sound known-bits (`tnum`) + interval abstract domain with `O(\|arena\|)` early-UNSAT detection |
| `theory_bv_lia.zed` | `LiaRel`, `LiaConstraint`, `LiaVarBound`, `LiaProblem`, `LiaTheoryResult`, `BvLiaLink`, `TheoryBvLiaProblem`, `TheoryBvLiaResult`; `lia_compile_ineqs`, `lia_verify_farkas_problem`, `lia_solve_rational_certified`, `lia_solve_certified`, `theory_bv_lia_verify_model`, `theory_bv_lia_solve` | Unified certified `QF_LIA` solver and coupled `QF_BV` + `QF_LIA` bridge-splitting solver |
| `theory_abv_fp.zed` | `AbvAxiomKind`, `AbvAxiomLemma`, `AbvCertifiedResult`, `FpRoundingMode`, `FpInterval`, `FpConstraint`, `FpProblem`, `FpSolveResult`; `abv_assert_{row_same,row_diff,extensionality_neq}`, `abv_solve_certified_fuel`, `fp_iv_{empty,const,range,nan,contains,intersect,add,neg,sub,mul,abs}`, `fp_verify_model`, `fp_solve_icp` | Explicit `QF_ABV` ROW/extensionality axioms and IEEE-754 5-rounding-mode `QF_FP` interval ICP solver |

---

## 5. Submodule & Contents Map (`src/smt/`)

| Layer | Files (`PortCaps = []`) | Responsibilities |
|---|---|---|
| **Facades & Proofs** | `core.zed`, `cdcl_core.zed`, `lrat_alethe.zed` | Certified SAT/BV/IDL/LRA/ABV facade, vivifying CDCL core, dual `LRAT` + `Alethe` emission & self-verification |
| **CDCL Internals (`cdcl/`)** | `cdcl/types.zed`, `cdcl/heap.zed`, `cdcl/propagate.zed`, `cdcl/analyze.zed`, `cdcl/vivify.zed`, `cdcl/lrat.zed`, `cdcl/solver.zed` | Flat arenas, VSIDS max-heap + Luby, 2-watched BCP, 1-UIP + backjumping + subsumption, vivification, `O(\|C\|)` LRAT checker, main CDCL loop |
| **Theory Engines (`theories/`)** | `theories/bv_terms.zed`, `theories/bv_gates.zed`, `theories/bv_blast.zed`, `theories/abv.zed`, `theories/lia_farkas.zed`, `theories/lia_simplex.zed` | `QF_BV` AST/Tseitin/bit-blasting, lazy `QF_ABV`, `QF_IDL` Bellman-Ford + Farkas, exact `Rat` Simplex + Branch-and-Bound |
| **Unified Theories** | `theory_bv_lia_dom.zed`, `theory_bv_lia.zed`, `theory_abv_fp.zed` | Known-bits/interval BV domain, coupled `QF_BV` + `QF_LIA` solver, explicit `QF_ABV` + `QF_FP` 5-mode ICP |
| **Drivers & Benchmarks** | `smt_driver.zed`, `smt_lia_driver.zed`, `smt_bench.zed`, `smt_cdcl_core_bench.zed` | 4-way differential parity drivers (`main() -> 111`) and Hardware-PMU `1x -> 8x` scaling benchmarks |
| **Top-Level Test Suites** | `smt_sat_test.zed`, `smt_theories_test.zed`, `tests.zed` | End-to-end CDCL/LRAT, CDCL(T) theories, and `QF_ABV`/`QF_FP`/dual-proof tests (`main() -> bool`) |
| **Submodule Tests (`tests/`)** | `tests/cdcl_core_tests.zed`, `tests/bv_theories_tests.zed`, `tests/lia_bv_lia_tests.zed`, `tests/abv_fp_tests.zed`, `tests/lrat_alethe_core_tests.zed`, `tests/bench_driver_tests.zed` | Exhaustive branch-coverage unit tests across all CDCL, theory, proof, and benchmark/driver modules |

---

## 6. Running Tests & Parity Drivers

From the `libzed` repository root:

```bash
# Type-check core test suites and parity drivers
zedc check src/smt/smt_sat_test.zed
zedc check src/smt/smt_theories_test.zed
zedc check src/smt/tests.zed
zedc check src/smt/tests/cdcl_core_tests.zed
zedc check src/smt/tests/bv_theories_tests.zed
zedc check src/smt/tests/lia_bv_lia_tests.zed
zedc check src/smt/tests/abv_fp_tests.zed
zedc check src/smt/tests/lrat_alethe_core_tests.zed
zedc check src/smt/tests/bench_driver_tests.zed
zedc check src/smt/smt_driver.zed
zedc check src/smt/smt_lia_driver.zed

# Run unit test suites
zedc test --dot-assign src/smt/smt_sat_test.zed
zedc test --dot-assign src/smt/smt_theories_test.zed
zedc test --dot-assign src/smt/tests.zed
zedc test --dot-assign src/smt/tests/cdcl_core_tests.zed
zedc test --dot-assign src/smt/tests/bv_theories_tests.zed
zedc test --dot-assign src/smt/tests/lia_bv_lia_tests.zed
zedc test --dot-assign src/smt/tests/abv_fp_tests.zed
zedc test --dot-assign src/smt/tests/lrat_alethe_core_tests.zed
zedc test --dot-assign src/smt/tests/bench_driver_tests.zed

# Run 4-way differential parity drivers (each returns 111 on full pass)
zedc run src/smt/smt_driver.zed
zedc run src/smt/smt_lia_driver.zed
```
