# `libzed::meta` — Metaprogramming IR Views, FFI Scope Graphs & Rung-8 Proof Checking

`libzed::meta` (`src/meta/`) is the pure-Zed metaprogramming and sandboxed static-analyzer toolkit for `zedpl`. It has **zero ambient capabilities (`PortCaps = []`)** and requires no capability grants in [`zed.manifest`](../../zed.manifest).

`libzed::meta` enables third-party and compiler-adjacent analyzers to operate strictly outside the compiler's trusted computing base (TCB) over read-only snapshots of AST and ZIR graphs, enforcing deterministic fuel bounds, non-overlapping repair edits, cross-language FFI scope resolution, and fail-closed `O(|C|)` Rung-8 proof certificate verification.

### Key Design Invariants

- **Zero-TCB Sandbox:** Custom analyzers run via `run_analyzer_with_fuel` under an explicit `fuel_budget: int[0..]` and may emit only structured `AnalyzerDiagnostic` records, non-overlapping `RepairEdit` spans, and compact `Rung8Cert` witnesses.
- **Fail-Closed `O(|C|)` Certificate Verification:** Every emitted `Rung8Cert` (`#farkasLinear`, `#lratUnsat`, `#relSimMop`, `#intervalBound`) is checked deterministically in linear time by `verify_rung8_cert` before any report is accepted.
- **EVCS 2023 Cross-Language Scope Graphs:** Lexical (`#lex`), import (`#imp`), and read-only `@foreign` C/Wasm/GPU (`#ffiC`, `#ffiWasm`, `#ffiGpu`) scopes follow strict label-priority shadowing (`#lex > #imp > #ffi*`), cycle-safe shortest-path resolution, ambiguity detection (`#ambiguousRef`), and capture-safe rename validation (`sg_validate_rename`).
- **Content-Addressed Analyzer Caching:** `analyzer_cache_key` computes a domain-separated BLAKE3-256 hex digest over `(analyzer_hash, unit_interface_hash)`, paired with an `O(1)` zero-allocation integer tag mixer (`analyzer_cache_key_o1`).

---

## 1. Quick Start — Cross-Language FFI Scope Resolution & Capture-Safe Rename

Model Zed lexical and import scopes alongside read-only `@foreign` C/Wasm/GPU header scopes, resolve symbols with deterministic shadowing, and verify that a rename will not capture or mutate foreign symbols.

```zed
import src.meta.ffi_scope.{
    ScopeDecl,
    ScopeGraph,
    ScopePath,
    abi_sig_foreign,
    abi_sig_zed,
    sg_add_decl,
    sg_add_edge,
    sg_add_scope,
    sg_new,
    sg_resolve,
    sg_validate_rename,
};

example_ffi_scope() -> bool {
    g0 = sg_new();
    (g1, root_raw) = sg_add_scope(g0, "module_root", false);
    (g2, c_hdr_raw) = sg_add_scope(g1, "libc_hdr", true);
    root = max(0, root_raw);
    c_hdr = max(0, c_hdr_raw);
    g3 = sg_add_edge(g2, root, #ffiC, c_hdr) else #invalidScope -> @sentinel g2;

    c_abi = abi_sig_foreign(#ccC, [#abiI64], #abiI64, "sha256:strlen", "string.h");
    foreign_decl = ScopeDecl(
        name: "strlen",
        decl_id: 10,
        scope_id: c_hdr,
        is_foreign: true,
        abi: c_abi,
    );
    local_decl = ScopeDecl(
        name: "helper",
        decl_id: 20,
        scope_id: root,
        is_foreign: false,
        abi: abi_sig_zed(),
    );

    g4 = sg_add_decl(g3, c_hdr, foreign_decl) else #invalidScope -> @sentinel g3;
    g5 = sg_add_decl(g4, root, local_decl) else #invalidScope -> @sentinel g4;

    resolved_ok = match sg_resolve(g5, root, "strlen") {
        (#notFound | #ambiguousRef | #invalidScope) -> false,
        path -> path.decl.decl_id == 10 && path.decl.is_foreign,
    };
    rename_local_ok = sg_validate_rename(g5, root, "helper", "helper_v2") == #renameOk;
    rename_foreign_blocked = sg_validate_rename(g5, c_hdr, "strlen", "my_strlen") == #foreignImmutable;

    resolved_ok && rename_local_ok && rename_foreign_blocked
}
```

---

## 2. Quick Start — Sandboxed Static Analyzers & Rung-8 Certificates

Construct a read-only `ZirGraphView` with compiler-proven `EdgeFactView` facts (taint and intervals), then run the reference `@cryptosafe` taint auditor (`analyze_cryptosafe_taint`) and affine bounds certifier (`analyze_affine_bounds`) under deterministic fuel budgets.

```zed
import src.meta.analyzer_api.{AnalyzerReport};
import src.meta.ir_view.{
    ZirGraphView,
    ZirNodeView,
    ZirRegionView,
    ir_interval_fact,
    ir_secret_fact,
    span_new,
};
import src.meta.sample_analyzers.{analyze_affine_bounds, analyze_cryptosafe_taint};

example_sandboxed_analyzers() -> bool {
    entry = ZirRegionView(id: 0, kind: #regEntry, parent_region: -1);
    secret_branch = ZirNodeView(
        id: 1,
        region_id: 0,
        kind: #zirBranch,
        inputs: [0],
        const_int: 0,
        label: "secret_if",
        span: span_new(1, 10, 28),
        is_branch_cond: true,
        is_mem_index: false,
    );
    affine_mul = ZirNodeView(
        id: 2,
        region_id: 0,
        kind: #zirMul,
        inputs: [1],
        const_int: 4,
        label: "scaled_idx",
        span: span_new(1, 30, 44),
        is_branch_cond: false,
        is_mem_index: false,
    );
    graph = ZirGraphView(
        schema_version: 1,
        fn_name: "audit_demo",
        regions: [entry],
        nodes: [secret_branch, affine_mul],
        facts: [ir_secret_fact(0), ir_interval_fact(1, 0, 15)],
    );

    taint_ok = match analyze_cryptosafe_taint(graph, 16) {
        (#fuelExhausted | #overlappingEdits | #invalidSpan | #invalidCert) -> false,
        rep -> rep.diagnostics.len == 1,
    };
    affine_ok = match analyze_affine_bounds(graph, 16) {
        (#fuelExhausted | #overlappingEdits | #invalidSpan | #invalidCert) -> false,
        rep -> rep.diagnostics.len == 1 && rep.certs.len == 2,
    };
    taint_ok && affine_ok
}
```

---

## 3. Quick Start — Direct `O(|C|)` Rung-8 Proof Verification

Build and independently verify `#farkasLinear`, `#intervalBound`, `#lratUnsat`, and `#relSimMop` certificates with `verify_rung8_cert`.

```zed
import src.meta.cert_check.{
    FarkasRow,
    IntervalCert,
    LratClause,
    LratStep,
    RelSimStep,
    cert_farkas,
    cert_interval,
    cert_lrat,
    cert_relsim,
    verify_rung8_cert,
};

example_verify_rung8_certs() -> bool {
    // Farkas infeasibility: 1*x <= 10 and -1*x <= -11 => 0*x <= -1
    fk = cert_farkas([
        FarkasRow(mult: 1, var_coeff: 1, rhs: 10),
        FarkasRow(mult: 1, var_coeff: -1, rhs: -11),
    ]);
    // Sound affine interval: x in [0, 8], y = 2*x + 1 => y in [1, 17]
    iv = cert_interval(IntervalCert(
        value_id: 3,
        input_lo: 0,
        input_hi: 8,
        scale: 2,
        offset: 1,
        proven_lo: 1,
        proven_hi: 17,
    ));
    // LRAT UNSAT refutation: (1) and (-1) derive empty clause via hints [1, 2]
    lrat = cert_lrat(
        [LratClause(clause_id: 1, lits: [1]), LratClause(clause_id: 2, lits: [-1])],
        [LratStep(new_id: 3, derived_lits: [], hint_ids: [1, 2])],
        1,
    );
    // RelSim lowering step chain
    rs = cert_relsim([
        RelSimStep(src_op_hash: 100, dst_op_hash: 200, rule_id: 1, preserved_mask: 7),
    ]);

    verify_rung8_cert(fk) == #certValid
        && verify_rung8_cert(iv) == #certValid
        && verify_rung8_cert(lrat) == #certValid
        && verify_rung8_cert(rs) == #certValid
}
```

---

## 4. Public API Reference

### IR & `EdgeFact` Views (`src/meta/ir_view.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `SourceSpan` | `struct { unit_id: int[0..], start_byte: int[0..], end_byte: int[0..] }` | Half-open byte span within a compilation unit |
| `AstDeclKind` | `#declFn \| #declStruct \| #declType \| #declConst \| #declForeign` | Top-level AST declaration kind |
| `GrammarRuleView` | `struct { field_name: Utf8String, constraint_expr: Utf8String, is_total: bool }` | Read-only snapshot of a `struct ... grammar` field rule |
| `AstDeclView` / `AstModuleView` | Immutable AST declaration & module snapshot structs | Read-only parsed/resolved AST views with `schema_version` and `interface_hash` |
| `ZirNodeKind` / `ZirRegionKind` | `#zirConst \| #zirAdd \| ... \| #zirTheta \| #zirGamma \| #zirReturn`; `#regEntry \| #regThetaBody \| #regGammaArm` | Typed ZIR operation and region tags |
| `OwnershipKind` / `TaintKind` | `#ownUnique \| #ownShared \| #ownBorrowed`; `#taintPublic \| #taintSecret` | Perceus ownership and `@cryptosafe` taint domains |
| `ThetaWavefrontSpec` | `struct { loop_id, tile_width, dependency_dist, is_vectorizable }` | Loop-carried wavefront vectorization metadata |
| `EdgeFactView` | Intervals, congruences, known-bits, shape, physical unit, ownership, `port_caps`, taint, wavefront | Compiler-proven static facts attached to a ZIR value |
| `ZirGraphView` | `struct { schema_version, fn_name, regions, nodes, facts }` | Versioned read-only ZIR function graph snapshot |
| `span_new` / `span_is_valid` / `span_overlaps` / `span_ranges_overlap` | Span constructors & overlap predicates | Half-open span construction and collision checking |
| `ir_default_wavefront` / `ir_default_fact` / `ir_secret_fact` / `ir_interval_fact` | Fact snapshot constructors | Builds default, `#taintSecret`, or bounded-interval `EdgeFactView` records |
| `ir_decl_has_attr(decl, attr_name)` | `(AstDeclView, Utf8String) -> bool` | Checks whether an AST declaration carries a named attribute |
| `ir_node_at(graph, idx)` / `ir_fact_for_value(graph, value_id)` | Returns `ZirNodeView \| #notFound` / `EdgeFactView \| #notFound` | Safe indexed lookup of ZIR nodes and value facts |

### Cross-Language FFI Scope Graphs (`src/meta/ffi_scope.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `ScopeEdgeLabel` | `#lex \| #imp \| #ffiC \| #ffiWasm \| #ffiGpu` | Scope edge kinds ordered by `#lex > #imp > #ffi*` priority |
| `AbiCallConv` / `AbiScalar` / `AbiSig` | `#ccZed \| #ccC \| #ccWasm \| #ccGpuKernel \| #ccGpuDevice`; scalar ABI types & signature struct | External `@foreign` calling convention and pinned header metadata |
| `ScopeDecl`, `ScopeEdge`, `ScopeNode`, `ScopeGraph`, `ScopePath` | Scope graph arena structs & resolved path witness | Immutable EVCS 2023 scope graph representation |
| `ResolveError` | `#notFound \| #ambiguousRef \| #invalidScope` | Fail-closed symbol resolution errors |
| `RenameCheckResult` | `#renameOk \| #captureShadow \| #foreignImmutable \| #nameCollision \| #invalidScope` | Capture-safe rename validation outcomes |
| `abi_sig_zed()` / `abi_sig_foreign(...)` | Constructors for `AbiSig` | Builds native Zed or pinned foreign ABI signatures |
| `sg_new()` / `sg_add_scope(g, name, is_foreign_root)` | `-> ScopeGraph` / `-> (ScopeGraph, int[0..])` | Creates a scope graph and allocates scope nodes |
| `sg_add_edge(g, src, label, dst)` / `sg_add_decl(g, scope_id, decl)` | Returns `ScopeGraph \| #invalidScope` | Adds typed scope edges and declarations |
| `sg_label_rank(label)` / `sg_is_ffi_edge(label)` | `-> int[0..]` / `-> bool` | Label shadowing precedence rank and FFI edge predicate |
| `sg_resolve(g, start_scope, name)` | `-> ScopePath \| #notFound \| #ambiguousRef \| #invalidScope` | Cycle-safe shortest-path resolution with label-priority shadowing |
| `sg_resolve_batch(g, start_scope, names)` | `-> [int]` | Batch resolves names to `decl_id`s (`-1` on error) |
| `sg_validate_rename(g, scope_id, old_name, new_name)` | `-> RenameCheckResult` | Rejects foreign renames, local collisions, and capture shadowing |

### Rung-8 Proof Certificate Checker (`src/meta/cert_check.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `CertKind` | `#farkasLinear \| #lratUnsat \| #relSimMop \| #intervalBound` | Supported Rung-8 certificate formats |
| `CertVerifyResult` | `#certValid \| #certInvalidFarkas \| #certInvalidLrat \| #certInvalidRelSim \| #certInvalidInterval \| #certEmpty` | Fail-closed verification verdict |
| `FarkasRow`, `LratClause`, `LratStep`, `RelSimStep`, `IntervalCert`, `Rung8Cert` | Proof witness structs | Compact self-contained certificate payloads |
| `cert_default_interval()` / `cert_farkas(rows)` / `cert_lrat(base, steps, max_var)` / `cert_relsim(steps)` / `cert_interval(iv)` | `-> IntervalCert` / `-> Rung8Cert` | Typed certificate constructors |
| `verify_rung8_cert(cert)` | `(Rung8Cert) -> CertVerifyResult` | Deterministic `O(\|C\|)` independent proof verifier |

### Sandboxed Analyzer API & Reference Analyzers (`src/meta/analyzer_api.zed`, `src/meta/sample_analyzers.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `DiagSeverity` | `#error \| #warning \| #note \| #remark` | Diagnostic severity level |
| `RepairEdit`, `AnalyzerDiagnostic`, `AnalyzerReport` | Structured output structs | Machine-applicable edit menus, diagnostics, certs, and `fuel_used` |
| `EditValidationResult` / `AnalyzerRunError` | `#editsOk \| #overlappingEdits \| #invalidSpan`; `#fuelExhausted \| #overlappingEdits \| #invalidSpan \| #invalidCert` | Fail-closed report and runner error tags |
| `validate_repair_edits(edits)` | `([RepairEdit]) -> EditValidationResult` | Sorts and checks that all repair spans are valid and non-overlapping |
| `validate_analyzer_report(report)` | `(AnalyzerReport) -> #reportOk \| #overlappingEdits \| #invalidSpan \| #invalidCert` | Verifies every diagnostic span, repair edit set, and `Rung8Cert` |
| `run_analyzer_with_fuel(graph, fuel_budget, runner)` | `-> AnalyzerReport \| #fuelExhausted \| #overlappingEdits \| #invalidSpan \| #invalidCert` | Executes an untrusted analyzer callback under `fuel_budget` and validates its output fail-closed |
| `analyzer_cache_key(analyzer_hash, unit_interface_hash)` | `(Utf8String, Utf8String) -> Utf8String` | Domain-separated BLAKE3-256 hex cache key |
| `analyzer_cache_key_o1(analyzer_tag, unit_tag)` | `(int, int) -> int` | Zero-allocation `O(1)` integer cache-key mixer |
| `analyze_cryptosafe_taint(graph, fuel_budget)` | `-> AnalyzerReport \| AnalyzerRunError` | Reference analyzer flagging `#taintSecret` flows into branch/memory-index sinks with `RepairEdit` fixes |
| `analyze_affine_bounds(graph, fuel_budget)` | `-> AnalyzerReport \| AnalyzerRunError` | Reference analyzer emitting verified `#intervalBound` + `#farkasLinear` Rung-8 certs |

---

## 5. Submodule & Contents Map (`src/meta/`)

| File | Role | Description |
|---|---|---|
| `src/meta/ir_view.zed` | Core module | Read-only AST (`AstModuleView`), ZIR (`ZirGraphView`), `SourceSpan`, and `EdgeFactView` snapshots |
| `src/meta/ffi_scope.zed` | Core module | Cross-language EVCS 2023 FFI scope graphs, symbol resolution, and capture-safe rename validation |
| `src/meta/cert_check.zed` | Core module | Deterministic `O(\|C\|)` Rung-8 proof checker (`#farkasLinear`, `#lratUnsat`, `#relSimMop`, `#intervalBound`) |
| `src/meta/analyzer_api.zed` | Core module | Sandboxed analyzer report types, `RepairEdit` validation, fuel runner, and BLAKE3 cache keys |
| `src/meta/sample_analyzers.zed` | Reference analyzers | Reference `@cryptosafe` taint auditor and Rung-8 affine bounds certifier |
| `src/meta/bench_pmu.zed` | PMU benchmark | Hardware-PMU `1x -> 8x` scaling benchmarks (`O(n)` scope/cert/analyzer + `O(1)` cache-key/span) |
| `src/meta/parity_driver.zed` | Parity driver | Standalone 4-way differential parity driver (`main() -> int`) across all `libzed::meta` subsystems |
| `src/meta/meta_test.zed` | Unit tests | End-to-end unit and negative-control test suite for `libzed::meta` |
| `src/meta/tests/analyzer_api_tests.zed` | Coverage tests | Exhaustive branch/function coverage tests for `src.meta.analyzer_api` |
| `src/meta/tests/cert_check_tests.zed` | Coverage tests | Exhaustive branch/function coverage tests for `src.meta.cert_check` |
| `src/meta/tests/ffi_scope_tests.zed` | Coverage tests | Exhaustive branch/function coverage tests for `src.meta.ffi_scope` |
| `src/meta/tests/ir_view_sample_tests.zed` | Coverage tests | Exhaustive branch/function coverage tests for `src.meta.ir_view` and `src.meta.sample_analyzers` |
| `src/meta/tests/meta_drivers_tests.zed` | Coverage tests | Smoke and coverage tests for `src.meta.bench_pmu` and `src.meta.parity_driver` |

---

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check test suites and parity driver
zedc check src/meta/meta_test.zed
zedc check src/meta/parity_driver.zed
zedc check src/meta/tests/analyzer_api_tests.zed
zedc check src/meta/tests/cert_check_tests.zed
zedc check src/meta/tests/ffi_scope_tests.zed
zedc check src/meta/tests/ir_view_sample_tests.zed
zedc check src/meta/tests/meta_drivers_tests.zed

# Run unit & coverage test suites
zedc test --dot-assign src/meta/meta_test.zed
zedc test --dot-assign src/meta/tests/analyzer_api_tests.zed
zedc test --dot-assign src/meta/tests/cert_check_tests.zed
zedc test --dot-assign src/meta/tests/ffi_scope_tests.zed
zedc test --dot-assign src/meta/tests/ir_view_sample_tests.zed
zedc test --dot-assign src/meta/tests/meta_drivers_tests.zed

# Run 4-way parity driver and hardware-PMU scaling benchmarks
zedc run src/meta/parity_driver.zed
ZED_BENCH_REQUIRE_PMU=1 zedc bench --dot-assign --require-pmu src/meta/bench_pmu.zed
```
