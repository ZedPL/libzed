# `libzed::compiler_ext` — Compiler Extension Passes, Binary Ctor Auditing & Specialization Budgets

`libzed::compiler_ext` (`src/compiler_ext/`) provides pure-Zed compiler optimization, binary-level FFI auditing, and workspace lint primitives. It has **zero ambient capabilities (`PortCaps = []`)** and requires no capability grants in [`zed.manifest`](../../zed.manifest).

The package consists of three self-contained subsystems:
1. **`labeled_uf`:** A PLDI-2025 weighted labeled union-find (`x - y == c`) fast path for `O(alpha(n))` difference-constraint propagation and symbolic bounds-check elimination.
2. **`ctor_ban`:** A pure-Zed ELF64 and Mach-O 64 binary auditor that detects forbidden load-time static constructors and destructors across FFI objects.
3. **`spec_budget`:** A deterministic polyvariant specialization budget controller (`<= 1.35x` IR growth cap in exact basis points) plus pure-Zed JSON depth-cap and split-assertion workspace linters.

### Key Design Invariants

- **Overflow-Safe Difference Potentials:** `LabeledUf` maintains `val(u) - val(parent[u]) == pot[u]` with path compression and union-by-rank, failing closed on `#contradiction`, `#outOfRange`, and `#offsetOverflow`.
- **Fail-Closed Binary Ctor Ban:** `audit_elf64`, `audit_macho64`, `audit_binary_ctors`, and `audit_binary_strict` reject `.init_array`, `.preinit_array`, `.ctors`, `.fini_array`, `.dtors`, `DT_INIT`, `DT_INIT_ARRAY`, `DT_PREINIT_ARRAY`, `DT_FINI`, `DT_FINI_ARRAY`, `__mod_init_func`, and `__mod_term_func` unless explicitly waived via `AuditPolicy`, and reject malformed or truncated inputs with `#badHeader` / `#truncated`.
- **Bounded Specialization Growth:** `spec_budget_request` enforces per-function clone limits, recursion depth caps, and exact basis-point module IR growth caps (`max_growth_bps`, default `13500` = `1.35x`) with `O(1)` digest deduplication and graceful `#monomorphicFallback`.

---

## 1. Quick Start — Difference Constraints & Bounds-Check Elimination (`labeled_uf`)

Assert linear offset relations `x - y == c`, detect contradictions fail-closed, query exact differences, and verify whether a symbolic range check `lo <= x - y <= hi` is already implied.

```zed
import src.compiler_ext.labeled_uf.{
    uf_check_bounds_implied,
    uf_diff,
    uf_diff_compressed_o1,
    uf_new,
    uf_relate,
};

example_labeled_uf() -> bool {
    u0 = uf_new(6);
    // Assert x0 - x1 == 5 and x1 - x2 == 3 => x0 - x2 == 8
    u1 = uf_relate(u0, 0, 1, 5) else (#outOfRange | #contradiction | #offsetOverflow) -> @sentinel u0;
    u2 = uf_relate(u1, 1, 2, 3) else (#outOfRange | #contradiction | #offsetOverflow) -> @sentinel u1;

    // Conflicting constraint x0 - x2 == 9 is rejected fail-closed
    contradiction_caught = match uf_relate(u2, 0, 2, 9) {
        #contradiction -> true,
        _ -> false,
    };

    (u3, diff_02) = uf_diff(u2, 0, 2);
    diff_ok = match diff_02 {
        (#unrelated | #outOfRange) -> false,
        v -> v == 8,
    };

    (u4, in_bounds) = uf_check_bounds_implied(u3, 0, 2, 0, 16);
    (_, out_of_bounds) = uf_check_bounds_implied(u4, 0, 2, 10, 16);
    fast_o1_ok = match uf_diff_compressed_o1(0, 12, 0, 4) {
        #unrelated -> false,
        v -> v == 8,
    };

    contradiction_caught && diff_ok && in_bounds && !out_of_bounds && fast_o1_ok
}
```

---

## 2. Quick Start — Binary FFI Static Constructor Auditing (`ctor_ban`)

Audit raw ELF64 or Mach-O 64 byte images against an `AuditPolicy` to block hidden load-time initializers across FFI boundaries, or selectively waive specific section kinds when isolated.

```zed
import src.compiler_ext.ctor_ban.{
    AuditPolicy,
    BinaryAuditOk,
    audit_binary_ctors,
    audit_binary_strict,
};

example_ctor_ban(elf_bytes: [int]) -> bool {
    strict_policy = AuditPolicy(isolate: false, waived_kinds: []);
    waived_policy = AuditPolicy(isolate: false, waived_kinds: [#initArray]);

    strict_clean = match audit_binary_strict(elf_bytes, strict_policy) {
        (#forbiddenCtor | #badHeader | #truncated) -> false,
        ok -> ok.sections_scanned >= 0 && ok.waived_hits == 0,
    };

    report_ok = match audit_binary_ctors(elf_bytes, waived_policy) {
        (#badHeader | #truncated) -> false,
        rep -> rep.status == #ok,
    };

    strict_clean || report_ok
}
```

---

## 3. Quick Start — Polyvariant Specialization Budget & Workspace Linters (`spec_budget`)

Gate specialization clones by function ID, signature digest, recursion depth, and IR node growth, and lint JSON nesting depth or compound test assertions.

```zed
import src.compiler_ext.spec_budget.{
    SpecBudgetConfig,
    SpecRequest,
    check_json_depth,
    check_split_assertions,
    spec_budget_new,
    spec_budget_request,
};

example_spec_budget_and_linters() -> bool {
    cfg = SpecBudgetConfig(max_clones_per_fn: 2, max_growth_bps: 13500, max_depth: 3);
    st0 = spec_budget_new(cfg, 8, 100, 16);

    req1 = SpecRequest(fn_id: 0, sig_digest: 1001, depth: 1, ir_nodes: 15);
    (st1, d1) = spec_budget_request(st0, req1);
    // Identical signature digest deduplicates in O(1)
    (st2, d2) = spec_budget_request(st1, req1);
    // Excessive recursion depth falls back gracefully
    deep_req = SpecRequest(fn_id: 0, sig_digest: 1002, depth: 5, ir_nodes: 10);
    (_, d3) = spec_budget_request(st2, deep_req);

    // JSON depth check on "[[]]" (ASCII 91, 91, 93, 93)
    depth_ok = match check_json_depth([91, 91, 93, 93], 4) {
        (#maxDepthExceeded | #unbalancedJson) -> false,
        d -> d == 2,
    };
    split_count = check_split_assertions([97, 38, 38, 98]); // "a&&b"

    d1 == #admitted
        && d2 == #deduplicated
        && d3 == #monomorphicFallback
        && depth_ok
        && split_count >= 0
}
```

---

## 4. Public API Reference

### Labeled Union-Find (`src/compiler_ext/labeled_uf.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `LabeledUf` | `struct { size: int[0..], parent: [int], rank: [int], pot: [int] }` | Weighted path-compressed union-find state |
| `uf_new(size)` | `(int[1..]) -> LabeledUf` | Initializes `size` disjoint variables |
| `uf_find(uf, x)` | `(LabeledUf, int[0..]) -> (LabeledUf, int[0..], int)` | Path-compressing root & offset potential lookup |
| `uf_relate(uf, x, y, c)` | `(LabeledUf, int[0..], int[0..], int) -> LabeledUf \| #outOfRange \| #contradiction \| #offsetOverflow` | Asserts `x - y == c` with fail-closed consistency and overflow checks |
| `uf_diff(uf, x, y)` | `(LabeledUf, int[0..], int[0..]) -> (LabeledUf, int \| #unrelated \| #outOfRange)` | Queries exact `x - y` if `x` and `y` share a component |
| `uf_check_bounds_implied(uf, x, y, lo, hi)` | `(LabeledUf, int[0..], int[0..], int, int) -> (LabeledUf, bool)` | Checks whether `lo <= x - y <= hi` is statically implied |
| `uf_diff_compressed_o1(rx, px, ry, py)` | `(int, int, int, int) -> int \| #unrelated` | Zero-allocation `O(1)` difference query on pre-compressed roots/potentials |

### Binary Ctor/Dtor Auditor (`src/compiler_ext/ctor_ban.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `CtorSectionKind` | `#initArray \| #preinitArray \| #ctors \| #finiArray \| #dtors \| #dtInitArray \| #dtPreinitArray \| #dtInit \| #modInitFunc \| #modTermFunc` | Audited ELF64 and Mach-O 64 constructor/destructor section & dynamic-tag kinds |
| `BinaryFormat` | `#elf64 \| #macho64` | Detected binary container format |
| `AuditPolicy` | `struct { isolate: bool = false, waived_kinds: [CtorSectionKind] = [] }` | Strict or selectively waived audit policy |
| `BinaryAuditOk` | `struct { format: BinaryFormat, sections_scanned: int[0..], waived_hits: int[0..] }` | Clean strict-audit summary |
| `BinaryAuditReport` | `struct { status: #ok \| #forbiddenCtor, format, sections_scanned, waived_hits, violation_kind, violation_section, violation_index }` | Detailed audit outcome with first violating section metadata |
| `audit_elf64(bs, policy)` | `([int], AuditPolicy) -> BinaryAuditReport \| #badHeader \| #truncated` | Audits an ELF64 binary's section headers and `SHT_DYNAMIC` table |
| `audit_macho64(bs, policy)` | `([int], AuditPolicy) -> BinaryAuditReport \| #badHeader \| #truncated` | Audits a Mach-O 64 binary's `LC_SEGMENT_64` sections |
| `audit_binary_ctors(bs, policy)` | `([int], AuditPolicy) -> BinaryAuditReport \| #badHeader \| #truncated` | Auto-detects ELF64 vs. Mach-O 64 magic and runs the matching auditor |
| `audit_binary_strict(bs, policy)` | `([int], AuditPolicy) -> BinaryAuditOk \| #forbiddenCtor \| #badHeader \| #truncated` | Fail-closed wrapper returning `#forbiddenCtor` on any unwaived violation |

### Specialization Budget & Linters (`src/compiler_ext/spec_budget.zed`)

| Type / Function | Signature / Definition | Purpose |
|---|---|---|
| `SpecDecision` | `#admitted \| #deduplicated \| #monomorphicFallback` | Specialization admission verdict |
| `SpecBudgetConfig` | `struct { max_clones_per_fn: int[1..] = 4, max_growth_bps: int[10000..] = 13500, max_depth: int[1..] = 4 }` | Per-function, module IR growth (`1.35x`), and depth caps |
| `SpecRequest` | `struct { fn_id: int[0..], sig_digest: int, depth: int[0..], ir_nodes: int[1..] }` | Candidate specialization clone descriptor |
| `SpecBudgetState` | Budget counters, per-function clone table, and open-chained digest index | Value-threaded budget tracker state |
| `spec_budget_new(cfg, max_fns, base_ir_nodes, expected_entries)` | `-> SpecBudgetState` | Initializes a bounded specialization budget tracker |
| `spec_budget_request(st, req)` | `(SpecBudgetState, SpecRequest) -> (SpecBudgetState, SpecDecision)` | Admits, deduplicates (`O(1)`), or falls back to monomorphic code |
| `check_json_depth(bs, max_depth)` | `([int], int[1..]) -> int[0..] \| #maxDepthExceeded \| #unbalancedJson` | Pure-Zed JSON nesting depth-cap scanner |
| `check_split_assertions(bs)` | `([int]) -> int[0..]` | Counts compound `&&` test assertions for workspace lint enforcement |

---

## 5. Submodule & Contents Map (`src/compiler_ext/`)

| File | Role | Description |
|---|---|---|
| `src/compiler_ext/labeled_uf.zed` | Core module | PLDI-2025 weighted labeled union-find (`x - y == c`) and symbolic bounds implication |
| `src/compiler_ext/ctor_ban.zed` | Core module | Pure-Zed ELF64 and Mach-O 64 static constructor/destructor binary auditor |
| `src/compiler_ext/spec_budget.zed` | Core module | Polyvariant specialization budget controller, JSON depth scanner, and split-assertion linter |
| `src/compiler_ext/bench_pmu.zed` | PMU benchmark | Hardware-PMU `1x -> 8x` scaling benchmarks and fail-closed negative controls |
| `src/compiler_ext/parity_driver.zed` | Parity driver | Standalone 4-way differential parity driver (`main() -> int`, checksum `1111`) |
| `src/compiler_ext/compiler_ext_test.zed` | Unit tests | Unit, property, and negative-control test suite across all 3 subsystems |
| `src/compiler_ext/tests/compiler_ext_cover_tests.zed` | Coverage tests | Strict branch, overflow, binary error-path, and driver coverage suite |

---

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check test suites and parity driver
zedc check src/compiler_ext/compiler_ext_test.zed
zedc check src/compiler_ext/tests/compiler_ext_cover_tests.zed
zedc check src/compiler_ext/parity_driver.zed

# Run unit and coverage tests
zedc test --dot-assign src/compiler_ext/compiler_ext_test.zed
zedc test --dot-assign src/compiler_ext/tests/compiler_ext_cover_tests.zed

# Run 4-way parity driver and hardware-PMU scaling benchmarks
zedc run src/compiler_ext/parity_driver.zed
ZED_BENCH_REQUIRE_PMU=1 zedc bench --dot-assign --require-pmu src/compiler_ext/bench_pmu.zed
```
