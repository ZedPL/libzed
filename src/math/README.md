# `libzed::math` — Exact Number Theory, Abstract Domains, Tensor Layouts & Autograd

`libzed::math` (`src/math/`) extends the embedded `zedpl` prelude (`math.zed`, `algebras.zed`)
with exact unbounded number theory, canonical rationals, abstract-interpretation domains
(`IntInterval`, `Congruence`), IEEE-754 `f64` total ordering, hierarchical strided tensor layouts
with GF(2) XOR swizzling, forward/reverse automatic differentiation (`DualF64`, `AdTape`), and
Griewank-Walther Revolve checkpoint scheduling.

Every module in `src/math/` has **zero compiler dependencies** and **zero ambient capabilities
(`PortCaps = []`)** (verified in [`zed.manifest`](../../zed.manifest)).

### Key Design Invariants

1. **Exact Unbounded Arithmetic & Refusal Safety:** `floor_div`, `ceil_div`, `egcd`, `rem_euclid`,
   `mod_inv`, `crt`, `pow_mod`, and canonical `Rat` operate on Zed's arbitrary-precision `int` with
   explicit typed failure unions (`#divByZero`, `#noInverse`, `#incompatibleModuli`,
   `#negativeExponent`) instead of panics or sentinel values.
2. **Canonical Abstract Domains:** `IntInterval` supports `#negInf` / `#finite(v)` / `#posInf`
   bounds with lattice `join`, `meet`, `widen`, and interval arithmetic; `Congruence` maintains
   canonical `(rem, modulus)` invariants (`modulus < 0` for bottom, `0` for constants, `1` for top).
3. **Bijective GF(2) Swizzling & Hierarchical Layouts:** `SwizzleSpec` and `HierLayout` compute
   bank-conflict-free XOR memory swizzles (`swizzle_eval`, `swizzle_eval_o1`) with bijectivity
   verification (`swizzle_verify_bijective`) and affine dimension coalescing (`layout_coalesce`).
4. **Deterministic Autograd & Revolve Checkpointing:** `DualF64` provides forward-mode JVP with
   explicit `#notDifferentiable` kink rejection at `abs(0.0)`; `AdTape` provides an iterative
   reverse-mode VJP tape (`ad_tape_vjp_reverse`) that prevents dead-branch `Inf`/`NaN` poisoning;
   and `revolve_plan_schedule` computes optimal binomial checkpoint schedules.

---

## 1. Quick Start — Exact Number Theory, Rationals & Abstract Domains (`src.math.num`)

```zed
PortCaps = [];

import src.math.num.{
    Rat,
    cong_contains,
    cong_meet,
    cong_mod,
    crt,
    iv_add,
    iv_contains,
    iv_range,
    pow_mod,
    rat_add,
    rat_new,
};

example_number_theory_and_domains() -> (int, int, Rat, bool) | #divByZero | #negativeExponent | #incompatibleModuli {
    match pow_mod(3, 13, 1000) {
        #divByZero -> #divByZero,
        #negativeExponent -> #negativeExponent,
        pm -> match crt(2, 3, 3, 5) {
            #incompatibleModuli -> #incompatibleModuli,
            c_res -> match rat_new(1, 6) {
                #divByZero -> #divByZero,
                r1 -> match rat_new(1, 3) {
                    #divByZero -> #divByZero,
                    r2 -> {
                        sum_rat = rat_add(r1, r2);
                        iv = iv_add(iv_range(1, 4), iv_range(10, 20));
                        cg = cong_meet(cong_mod(2, 3), cong_mod(3, 5));
                        in_both = iv_contains(iv, 15) && cong_contains(cg, c_res.rem);
                        (pm, c_res.rem, sum_rat, in_both)
                    },
                },
            },
        },
    }
}
```

---

## 2. Quick Start — Forward JVP, Reverse VJP Tape & Revolve Scheduling (`src.math.tensor_ad`)

```zed
PortCaps = [];

import src.math.tensor_ad.{
    RevolvePlan,
    SwizzleSpec,
    ad_tape_add,
    ad_tape_input,
    ad_tape_mul,
    ad_tape_new,
    ad_tape_square,
    ad_tape_vjp_reverse,
    dual_add,
    dual_mul,
    dual_var,
    revolve_plan_schedule,
    swizzle_eval,
};

example_ad_and_revolve() -> (f64, [f64], RevolvePlan, int) | #invalidTape | #notDifferentiable | #invalidRevolve | #invalidSwizzle {
    // Forward-mode JVP for f(x) = x * x + x at x = 3.0 (f'(3) = 7.0)
    dx = dual_var(3.0, 1.0);
    df = dual_add(dual_mul(dx, dx), dx);

    // Reverse-mode VJP tape for g(x, y) = x^2 + x * y at (3.0, 4.0)
    t0 = ad_tape_new();
    (t1, ix) = ad_tape_input(t0, 3.0);
    (t2, iy) = ad_tape_input(t1, 4.0);
    (t3, ix2) = ad_tape_square(t2, ix);
    (t4, ixy) = ad_tape_mul(t3, ix, iy);
    (t5, out) = ad_tape_add(t4, ix2, ixy);

    match ad_tape_vjp_reverse(t5, out, 1.0) {
        #invalidTape -> #invalidTape,
        #notDifferentiable -> #notDifferentiable,
        grads -> match revolve_plan_schedule(100, 4) {
            #invalidRevolve -> #invalidRevolve,
            plan -> match swizzle_eval(SwizzleSpec(bits: 3, base: 0, shift: 3), 29) {
                #invalidSwizzle -> #invalidSwizzle,
                addr -> (df.dot, grads, plan, addr),
            },
        },
    }
}
```

---

## 3. Public API Reference

### Number Theory, Rationals & Domains (`src.math.num`)

| Type / Function | Signature / Purpose |
|---|---|
| `EgcdResult` / `CrtResult` | `EgcdResult { g, x, y }`; `CrtResult { rem, modulus }` |
| `floor_div(a, b)` / `ceil_div(a, b)` | Exact floor / ceiling division -> `int \| #divByZero` |
| `egcd(a, b)` / `rem_euclid(a, m)` / `mod_inv(a, m)` | Extended GCD, canonical Euclidean remainder (`\| #divByZero`), modular inverse (`\| #noInverse`) |
| `crt(r1, m1, r2, m2)` / `pow_mod(base, exp, modulus)` | Chinese Remainder Theorem (`\| #incompatibleModuli`) and modular exponentiation (`\| #divByZero \| #negativeExponent`) |
| `Rat` | Canonical rational `{ num: int, den: int }` (`den > 0`, `gcd(\|num\|, den) == 1`) |
| `rat_from_int`, `rat_new`, `rat_neg`, `rat_abs`, `rat_eq`, `rat_cmp`, `rat_add`, `rat_sub`, `rat_mul`, `rat_div` | Exact canonical rational constructors, comparison (`Ordering`), and arithmetic (`rat_new`/`rat_div` return `\| #divByZero`) |
| `Bound` / `IntInterval` | `Bound = #negInf \| #finite(v: int) \| #posInf`; `IntInterval { lo: Bound, hi: Bound }` |
| `iv_empty`, `iv_top`, `iv_singleton`, `iv_range`, `iv_is_empty`, `iv_contains`, `iv_join`, `iv_meet`, `iv_add`, `iv_sub`, `iv_widen` | Unbounded interval lattice and widening operators |
| `Congruence` | Canonical congruence `{ rem: int, modulus: int }` |
| `cong_bottom`, `cong_top`, `cong_const`, `cong_mod`, `cong_is_empty`, `cong_contains`, `cong_meet` | Congruence abstract domain constructors and meet |
| `f64_is_nan`, `f64_is_inf`, `f64_total_cmp`, `f64_approx_eq` | IEEE-754 predicates, total ordering (`Ordering`), and epsilon equality |
| `TensorShape` | `{ dims: [int] }` |
| `shape_new`, `shape_rank`, `shape_numel`, `contiguous_strides`, `broadcast_shapes`, `flat_index` | `O(rank)` shape/stride helpers, NumPy broadcasting (`\| #shapeMismatch`), and flat indexing (`\| #rankMismatch`) |
| `QuantFormat`, `quant_bits`, `quant_packed_bytes`, `int_to_f64`, `dequant_affine` | Quantization descriptors (`#i1`, `#t1_58`, `#i2`, `#i4`, `#i8`, `#fp4`, `#fp6`, `#fp8`, `#mxfp`, `#nvfp4`, `#fixed(int_bits, frac_bits)`), bit-width/byte packing, and affine dequantization |
| `AdMode`, `GradKink`, `revolve_max_steps` | `#jvp \| #vjp \| #hvp`, `#smooth \| #notDifferentiable`, and binomial Revolve step capacity |
| `scaling_within_preferred`, `scaling_within_hard_cap`, `scaling_is_o1`, `scaling_is_ologn` | Exact PMU `1x -> 8x` scaling-ratio predicates |

### Hierarchical Layouts, Swizzling, Autograd & Revolve (`src.math.tensor_ad`)

| Type / Function | Signature / Purpose |
|---|---|
| `SwizzleSpec` / `HierLayout` | `SwizzleSpec { bits, base, shift }`; `HierLayout { shape, strides, has_swizzle, swizzle }` |
| `swizzle_eval(s, addr)` / `swizzle_eval_o1(addr)` / `swizzle_verify_bijective(s, domain_size)` | GF(2) XOR address swizzle (`\| #invalidSwizzle`), `O(1)` fast path, and bijectivity verifier |
| `layout_contiguous(dims)` / `layout_is_affine(l)` / `layout_coalesce(l)` / `layout_offset(l, coords)` | Row-major layout builder (`\| #invalidLayout`), affine check, dimension coalescing, and coordinate-to-offset evaluation |
| `DualF64` | Forward-mode dual number `{ val: f64, dot: f64 }` |
| `dual_const`, `dual_var`, `dual_add`, `dual_sub`, `dual_mul`, `dual_div`, `dual_checked_abs` | Forward-mode JVP arithmetic (`dual_div` returns `\| #divByZero`; `dual_checked_abs` returns `\| #notDifferentiable` at `0.0`/`NaN`) |
| `AdTape` | Flat parallel-array reverse-mode Wengert tape `{ ops, arg_a, arg_b, primal, aux_f }` |
| `ad_tape_new`, `ad_tape_input`, `ad_tape_const`, `ad_tape_add`, `ad_tape_sub`, `ad_tape_mul`, `ad_tape_scale`, `ad_tape_square`, `ad_tape_abs` | Immutable value-threaded tape construction ops returning `(AdTape, node_id)` |
| `ad_tape_vjp_reverse(t, out_id, seed_cotangent)` | Iterative reverse-mode cotangent sweep -> `[f64] \| #invalidTape \| #notDifferentiable` |
| `RevolvePlan` / `revolve_plan_schedule(total_steps, snaps)` | Optimal Griewank-Walther binomial checkpoint schedule (`\| #invalidRevolve`) with `min_reps`, `max_capacity`, `peak_snaps_used`, `reverse_steps_scheduled` |

### Low-Level Submodule Kernels (`src.math.num.*`, `src.math.tensor_ad.vjp`)

| Module | Exported Helpers |
|---|---|
| `src.math.num.number_theory` | `floor_div_impl`, `ceil_div_impl`, `egcd_raw`, `rem_euclid_impl`, `mod_inv_impl`, `crt_raw`, `pow_mod_impl`, `rat_reduce_raw`, `int_to_f64_impl`, `revolve_max_steps_impl` |
| `src.math.num.tensor_ops` | `shape_numel_raw`, `contiguous_strides_raw`, `broadcast_dims_raw`, `flat_index_raw` |
| `src.math.tensor_ad.vjp` | `tad_get_i`, `tad_get_f`, `tad_set_i`, `tad_set_f`, `swizzle_valid_raw`, `swizzle_eval_raw`, `swizzle_verify_raw`, `layout_coalesce_raw`, `ad_tape_vjp_reverse_raw` |
| `src.math.float_canon` | `FloatClass`, `CanonF16`, `CanonBf16`, `CanonF32`, single-step RNE conversions, `next_up`/`next_down`, `totalOrder`, and shared `ieee_*` bit kernels |
| `src.math.f128` | `CanonF128` (`pos_zero`/`neg_zero`/`inf`/`nan`/`max`/`min`, lossless `f64`/`f32`/`i64` conversions, `totalOrder`, and exact software RNE `+`, `-`, `*`, `/`) |

---

## 4. Submodule & Contents Map (`src/math/`)

All `9` `.zed` files inside `src/math/`:

| File | Role | Contents & Responsibilities |
|---|---|---|
| `src/math/prelude.zed` | Standard Math Prelude | Total `clamp`, `sign`, `is_even`/`is_odd`, `in_range`, `abs_diff`, `midpoint`, `lerp`, `gcd`/`lcm`, `pow_int`, `factorial`, `sat_sub`, IEEE-754 `fabs`/`round_even`/`trunc_f64`/`floor_f64`/`ceil_f64`/`copysign`/`min_ieee`/`max_ieee`/`sqrt`/`fma` (`PortCaps = []`) |
| `src/math/algebras.zed` | Division Algebras & Elementary Functions | Cayley-Dickson `Complex`, `Quat`, `Oct` (`int` & `f64`) arithmetic/conjugation/norms/inversion plus `hypot`, `expm1`, `log1p`, `sin`/`cos`/`tan`/`exp`/`log`, `csqrt`/`cexp`/`clog`/`cpow`, and exact integer `isqrt`/`iroot`/`ilog2`/`ilog` (`PortCaps = []`) |
| `src/math/num.zed` | Core Math Facade | Public number theory, canonical `Rat`, `IntInterval`, `Congruence`, IEEE-754 `f64` total order, `TensorShape`, `QuantFormat`, `AdMode`/`GradKink`, and PMU scaling predicates |
| `src/math/num/number_theory.zed` | Submodule Kernel | Primitive/tuple implementations of `floor_div`, `ceil_div`, `egcd`, `crt`, `pow_mod`, `rat_reduce`, `int_to_f64`, and binomial `revolve_max_steps` |
| `src/math/num/tensor_ops.zed` | Submodule Kernel | Zero-overhead `O(rank)` raw `[int]` shape numel, contiguous strides, NumPy broadcasting, and flat index kernels |
| `src/math/tensor_ad.zed` | Layout & AD Facade | `SwizzleSpec`, `HierLayout`, `DualF64` JVP, `AdTape` reverse-mode VJP, and `RevolvePlan` scheduler |
| `src/math/tensor_ad/vjp.zed` | Submodule Kernel | Reverse-mode VJP validation & cotangent sweep, `HierLayout` coalescing, and GF(2) swizzle verification kernels |
| `src/math/float_canon.zed` | Soft-Float Core | Canonical IEEE-754 `CanonF16`, `CanonBf16`, and `CanonF32` with single-step RNE conversions and `totalOrder` (`PortCaps = []`) |
| `src/math/f128.zed` | Quad-Precision Core | Canonical IEEE-754 binary128 `CanonF128` conversions, `totalOrder`, and exact software RNE arithmetic (`PortCaps = []`) |
| `src/math/parity_driver.zed` | Parity Driver | 4-way differential parity driver covering `libzed.math` + `libzed.algo`, returning deterministic checksum `111111` |
| `src/math/math_audit_test.zed` | Audit Tests | Regression & adversarial negative-control tests (swizzle involution, dead-branch `Inf`/`NaN` non-poisoning, `abs(-0.0)`, Revolve bounds, parity smoke) |
| `src/math/tests/math_edge_branches_tests.zed` | Edge Tests | Edge-branch and parity-helper coverage tests |
| `src/math/tests/math_full_coverage_tests.zed` | Full Test Suite | 5 comprehensive test suites covering `num`, `num/number_theory`, `num/tensor_ops`, `tensor_ad`, `tensor_ad/vjp`, and `parity_driver` |
| `src/math/tests/math_float_canon_tests.zed` | Unit Tests | Unit tests for `CanonF16`, `CanonBf16`, `CanonF32`, and `CanonF128` conversions, `totalOrder`, and RNE arithmetic |

---

## 5. Running Tests

From the `libzed` repository root:

```bash
# Type-check all math test suites and the parity driver
zedc check src/math/math_audit_test.zed
zedc check src/math/tests/math_edge_branches_tests.zed
zedc check src/math/tests/math_full_coverage_tests.zed
zedc check src/math/parity_driver.zed

# Run unit and audit tests
zedc test --dot-assign src/math/math_audit_test.zed
zedc test --dot-assign src/math/tests/math_edge_branches_tests.zed
zedc test --dot-assign src/math/tests/math_full_coverage_tests.zed

# Run the 4-way parity driver (returns 111111)
zedc run src/math/parity_driver.zed
```
