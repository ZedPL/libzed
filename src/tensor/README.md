# `libzed::tensor` — N-D Tensors, Dense Linear Algebra, Native Compiler AD, Quantization & DLPack v1.0

`libzed::tensor` (`src/tensor/`) is a pure-Zed numerical computing and tensor library providing
strided N-D tensors, zero-copy views, NumPy-style broadcasting, contractions & Einstein summation,
dense linear algebra (`LU`, `QR`, `Cholesky`, Jacobi `eigh`/`SVD`), 100% built-in compiler
Automatic Differentiation (`jvp`, `vjp`, `grad`, `hvp`), physical-unit-checked mechanics
(`with units(...)`), low-bit floating-point & GGUF/OCP-MX quantization (`f16`, `bf16`, `FP8`,
`FP6`, `FP4`, `i4`, `Q8_0`, `Q4_0`, `Q4_K`), and read-only DLPack v1.0 descriptors.

Every module in `src/tensor/` has **zero C dependencies** and **zero ambient capabilities
(`PortCaps = []`)** (verified in [`zed.manifest`](../../zed.manifest)).

### Key Design Invariants

1. **Zero-Copy Strided Views (`Tensor`):** Flat immutable IEEE-754 `f64` storage paired with
   `(shape, strides, offset)` metadata. View transforms (`tensor_reshape`, `tensor_transpose`,
   `tensor_permute`, `tensor_slice`, `tensor_broadcast`, `tensor_squeeze`, `tensor_unsqueeze`)
   adjust metadata without copying data, with `RC == 1` in-place reuse under Perceus.
2. **Numerically Stable Operators & Explicit Error Unions:** Max-shifted `tensor_logsumexp` /
   `tensor_softmax`, overflow-safe norms (`norm_l1`, `norm_l2`, `norm_inf`, `norm_frobenius`), and
   closed failure unions (`#shapeMismatch`, `#outOfBounds`, `#invalidAxis`, `#singularMatrix`,
   `#notPositiveDefinite`, `#notSymmetric`, `#nonFinite`, `#invalidPattern`, `#notDifferentiable`).
3. **100% Built-In Compiler AD (`ad.zed`, `decomp_ad.zed`):** Wires every derivative directly
   through Zed's native compiler AD (`jvp`, `vjp`, `grad`, `hvp`) with zero manual Wengert tape
   and zero runtime finite-difference fallbacks, including differentiable dense decompositions
   (`LU`, `QR`, `Cholesky`, `SVD`) verified by exact adjoint identities.
4. **Standards-Faithful Low-Bit & DLPack v1.0 Codecs:** Bit-exact `f16`/`bf16`/OCP `FP8 E4M3` &
   `E5M2`/OCP `FP6 E2M3`/OCP `FP4 E2M1`/`i4` codecs, GGUF-compatible `Q8_0` (34-byte), `Q4_0`,
   and `Q4_K` (144-byte) block quantization + fused dot/GEMV kernels, and strict read-only DLPack
   v1.0 alignment/stride validation (`dlpack_v1.zed`).

---

## 1. Quick Start — Tensor Views, Broadcasting, Contractions & Softmax

```zed
PortCaps = [];

import src.tensor.contract.{tensor_einsum, tensor_matmul};
import src.tensor.core.{
    Tensor,
    tensor_from_data,
    tensor_transpose_2d,
};
import src.tensor.ops.{tensor_add, tensor_softmax_axis};

example_tensor_ops() -> (Tensor, Tensor) | #shapeMismatch | #nonFinite | #invalidAxis | #invalidPattern {
    match tensor_from_data([2, 3], [1.0, 2.0, 3.0, 4.0, 5.0, 6.0]) {
        #shapeMismatch -> #shapeMismatch,
        a -> match tensor_from_data([1, 3], [0.5, -0.5, 1.0]) {
            #shapeMismatch -> #shapeMismatch,
            bias -> match tensor_add(a, bias) {
                #shapeMismatch -> #shapeMismatch,
                #nonFinite -> #nonFinite,
                shifted -> match tensor_transpose_2d(shifted) {
                    #shapeMismatch -> #shapeMismatch,
                    at -> match tensor_matmul(shifted, at) {
                        #shapeMismatch -> #shapeMismatch,
                        gram -> match tensor_softmax_axis(gram, 1) {
                            #invalidAxis -> #invalidAxis,
                            #shapeMismatch -> #shapeMismatch,
                            probs -> match tensor_einsum("ij,ij->", gram, probs) {
                                #shapeMismatch -> #shapeMismatch,
                                #invalidPattern -> #invalidPattern,
                                inner -> (probs, inner),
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

## 2. Quick Start — Dense Linear Algebra & Differentiable Decompositions

```zed
PortCaps = [];

import src.tensor.core.{Tensor, tensor_from_data};
import src.tensor.decomp_ad.{
    DecompAdResult,
    ad_decomp_vjp,
    decomp_solve,
};
import src.tensor.eigen.{EigResult, eigh_jacobi};

example_linalg_and_ad() -> (Tensor, EigResult, DecompAdResult) | #shapeMismatch | #singularMatrix | #notPositiveDefinite | #notSymmetric {
    match tensor_from_data([2, 2], [4.0, 1.0, 1.0, 3.0]) {
        #shapeMismatch -> #shapeMismatch,
        spd -> match tensor_from_data([2], [1.0, 2.0]) {
            #shapeMismatch -> #shapeMismatch,
            rhs -> match decomp_solve(spd, rhs, #cholesky) {
                #shapeMismatch -> #shapeMismatch,
                #singularMatrix -> #singularMatrix,
                #notPositiveDefinite -> #notPositiveDefinite,
                sol -> match eigh_jacobi(spd) {
                    #shapeMismatch -> #shapeMismatch,
                    #notSymmetric -> #notSymmetric,
                    eig -> match ad_decomp_vjp(spd, #cholesky, 1.0) {
                        #shapeMismatch -> #shapeMismatch,
                        grad_logdet -> (sol, eig, grad_logdet),
                    },
                },
            },
        },
    }
}
```

---

## 3. Quick Start — Low-Bit Packing & Read-Only DLPack v1.0 Interop

```zed
PortCaps = [];

import src.tensor.dlpack_v1.{
    DLDevice,
    DLManagedTensorVersioned,
    DLPackError,
    decode_dlpack_v1_desc,
    dlpack_from_packed,
    encode_dlpack_v1_desc,
    validate_dlpack_ro,
};
import src.tensor.low_bit_quant.{
    PackedTensor,
    QuantError,
    pack_tensor,
    unpack_tensor,
};

example_lowbit_dlpack() -> ([f64], bool) | QuantError | DLPackError {
    xs = [1.0, -2.5, 0.25, 4.0];
    dev = DLDevice(device_type: #kDLCPU, device_id: 0);
    pt_r = pack_tensor(#bf16, [2, 2], xs);
    if pt_r is PackedTensor {
        mt_r = dlpack_from_packed(pt_r, 4096, dev);
        if mt_r is DLManagedTensorVersioned {
            wire_r = encode_dlpack_v1_desc(mt_r);
            if wire_r is [int] {
                mt2_r = decode_dlpack_v1_desc(wire_r);
                if mt2_r is DLManagedTensorVersioned {
                    valid = validate_dlpack_ro(mt2_r) is #ok;
                    dec_r = unpack_tensor(pt_r);
                    if dec_r is [f64] { (dec_r, valid) } else { dec_r }
                } else { mt2_r }
            } else { wire_r }
        } else { mt_r }
    } else { pt_r }
}
```

---

## 4. Public API Reference

### Core Container & Zero-Copy Views (`src.tensor.core`)

| Type / Function | Signature / Purpose |
|---|---|
| `TensorError` | `#shapeMismatch \| #outOfBounds \| #invalidAxis \| #singularMatrix \| #notPositiveDefinite \| #notSymmetric \| #nonFinite \| #invalidPattern \| #notDifferentiable` |
| `TensorLayout` / `Tensor` | `TensorLayout { shape, strides, offset }`; `Tensor { shape, strides, offset, data: [f64] }` |
| `tensor_from_data`, `tensor_full`, `tensor_zeros`, `tensor_ones`, `tensor_arange`, `tensor_eye` | Constructors (`tensor_from_data`/`full`/`zeros`/`ones` return `Tensor \| #shapeMismatch`) |
| `shape_numel`, `contiguous_strides`, `shapes_equal`, `broadcast_shape`, `tensor_numel`, `tensor_rank`, `tensor_layout`, `tensor_is_contiguous` | Shape, stride, rank, and contiguity inspectors |
| `tensor_at(t, indices)` / `tensor_get_flat(t, flat)` / `tensor_index_offset(t, indices)` / `tensor_flat_offset(t, flat)` / `view_offset_o1(...)` | Indexed element access and `O(1)` strided offset computation |
| `tensor_contiguous`, `tensor_reshape`, `tensor_transpose`, `tensor_transpose_2d`, `tensor_permute`, `tensor_slice`, `tensor_broadcast`, `tensor_squeeze`, `tensor_unsqueeze` | Contiguous copy and zero-copy strided view transforms |
| `is_finite_f64`, `all_finite_f64`, `get_int`, `get_f64`, `set_int`, `set_f64` | Finiteness predicates and bounds-checked slice helpers |

### Elementwise Ops, Reductions & Contractions (`src.tensor.ops`, `src.tensor.contract`)

| Module | Functions | Purpose |
|---|---|---|
| `src.tensor.ops` | `tensor_add`, `tensor_sub`, `tensor_mul`, `tensor_div` | Broadcast binary ops (`BinaryOp = #add \| #sub \| #mul \| #div`) -> `Tensor \| #shapeMismatch \| #nonFinite` |
| `src.tensor.ops` | `tensor_map`, `tensor_neg`, `tensor_scale`, `tensor_abs`, `tensor_exp`, `tensor_log`, `tensor_sqrt`, `tensor_tanh` | Unary elementwise transforms over contiguous and strided views |
| `src.tensor.ops` | `tensor_sum`, `tensor_mean`, `tensor_max`, `tensor_min`, `tensor_logsumexp`, `tensor_softmax` | Global reductions (`ReduceOp = #sum \| #mean \| #max \| #min`) and max-shifted `logsumexp`/`softmax` |
| `src.tensor.ops` | `tensor_sum_axis`, `tensor_mean_axis`, `tensor_max_axis`, `tensor_min_axis`, `tensor_logsumexp_axis`, `tensor_softmax_axis` | Axis-wise reductions and numerically stable softmax along `axis` |
| `src.tensor.contract` | `tensor_dot`, `tensor_gemv`, `tensor_matmul`, `tensor_batched_matmul`, `tensor_outer` | Vector dot, matrix-vector, matrix-matrix, batched 3-D matmul, and outer product |
| `src.tensor.contract` | `tensor_einsum(pattern, a, b)` / `tensor_einsum_unary(pattern, a)` | Binary (`"ij,jk->ik"`, `"i,i->"`, `"ij,j->i"`, `"i,j->ij"`, `"bij,bjk->bik"`, `"ij,ij->"`) and unary (`"ij->ji"`, `"ii->"`, `"ij->i"`, `"ij->j"`) contractions |

### Linear Algebra, Eigendecomposition, SVD & Units (`src.tensor.linalg`, `src.tensor.qr`, `src.tensor.eigen`)

| Module | Types & Functions | Purpose |
|---|---|---|
| `src.tensor.linalg` | `LuResult { l, u, perm, sign }`, `norm_l1`, `norm_inf`, `norm_l2`, `norm_frobenius` | Overflow-safe vector/matrix norms and LU factorization result |
| `src.tensor.linalg` | `solve_lower_triangular`, `solve_upper_triangular`, `lu_factor`, `lu_solve`, `lu_det`, `lu_inv`, `cholesky_factor`, `cholesky_solve`, `cholesky_inv` | Triangular solves, partial-pivoting LU (`\| #singularMatrix`), and SPD Cholesky (`\| #notPositiveDefinite`) |
| `src.tensor.qr` | `QrResult { q, r }`, `qr_householder(a)`, `qr_solve(a, b)` | Householder QR factorization and exact/least-squares QR linear solver |
| `src.tensor.eigen` | `EigResult { values, vectors }`, `SvdResult { u, s, vt }`, `eigh_jacobi(a)`, `svd_jacobi(a)` | Cyclic Jacobi symmetric eigendecomposition (`\| #notSymmetric`) and one-sided Jacobi SVD |
| `src.tensor.eigen` | `Vec2Meters`, `Vec2Newtons`, `Mat2Rot`, `vec2_add_meters`, `mat2_rotate_meters`, `vec2_work_joules`, `vec2_speed_mps` | Compile-time dimensional-unit checked mechanics using Zed `with units("m" \| "N" \| "J" \| "s" \| "m/s")` |

### Built-In Compiler AD & Differentiable Decompositions (`src.tensor.ad`, `src.tensor.decomp_ad`)

| Module | Types & Functions | Purpose |
|---|---|---|
| `src.tensor.ad` | `ad_scalar_energy`, `ad_bivar_energy`, `ad_logsumexp2`, `ad_linear_sq_loss`, `ad_l1_kink`, `ad_minmax_kink`, `ad_state_recurrence` | Smooth, kinked, and iterative-recurrence primal targets |
| `src.tensor.ad` | `ad_{jvp,vjp,grad,hvp}_scalar`, `ad_{jvp,vjp,grad,hvp}_bivar`, `ad_grad_logsumexp2`, `ad_{grad,hvp}_linear_sq`, `ad_{jvp,vjp,grad}_l1_strict`, `ad_grad_l1_zero_kink`, `ad_jvp_minmax_strict`, `ad_{grad,hvp}_recurrence_{linear,revolve,online}` | Native compiler `jvp`/`vjp`/`grad`/`hvp` wrappers with strict `#notDifferentiable` vs `kinks: #zero` and Revolve/online checkpointing |
| `src.tensor.decomp_ad` | `DecompKind = #lu \| #qr \| #cholesky \| #svd`, `SolveKind = #lu \| #qr \| #cholesky`, `DecompAdResult { value, grad }`, `AdjointCheckResult` | Unified decomposition/AD result carriers |
| `src.tensor.decomp_ad` | `decomp_{lu,qr,cholesky,svd,solve}`, `{lu,qr}_logabsdet_inplace`, `cholesky_logdet_inplace`, `svd_nuclear_inplace`, `ad_{lu,qr}_logabsdet_vjp`, `ad_cholesky_logdet_vjp`, `ad_svd_nuclear_vjp`, `ad_decomp_vjp`, `ad_{lu2,qr2,chol2,svd2}_adjoint_check` | `RC == 1` in-place decompositions, native compiler-AD VJP for arbitrary `m x n` matrices, and 2x2 `<vjp(f,x,u), dx> == <u, jvp(f,x,dx)>` adjoint verifiers |

### Low-Bit Floats, GGUF Quantization & DLPack v1.0 (`float_lowbit`, `quant`, `quant_k`, `low_bit_quant`, `low_bit_wire`, `dlpack_v1`)

| Module | Types & Functions | Purpose |
|---|---|---|
| `src.tensor.float_lowbit` | `f16_{encode,decode}`, `bf16_{encode,decode}`, `fp8_e4m3_{encode,decode}`, `fp8_e5m2_{encode,decode}`, `fp4_e2m1_{encode,decode}` | Bit-exact IEEE-754 / OCP low-bit floating-point scalar codecs |
| `src.tensor.quant` | `Q8_0Block`, `Q4_0Block`, `quant_round_clamp`, `q8_0_{quantize,dequantize,dot,gemv}`, `q4_0_{quantize,dequantize,dot,gemv}` | GGUF-compatible 32-element `Q8_0` and nibble-packed `Q4_0` block quantization + fused dot/GEMV |
| `src.tensor.quant_k` | `Q4KBlock`, `q4_k_{quantize,dequantize,dot,gemv}` | GGUF 256-element `Q4_K` super-block quantization + fused dot/GEMV |
| `src.tensor.low_bit_quant` | `LowBitDtype = #f4e2m1 \| #f6e2m3 \| #f8e4m3 \| #bf16 \| #i4 \| #q4K \| #q8_0`, `QuantError`, `PackedTensor`, `fp6_e2m3_{encode,decode}`, `i4_{encode,decode,quantize_f64}`, `packed_byte_len`, `validate_packed_tensor`, `pack_tensor`, `unpack_tensor` | Unified packed low-bit tensor codec across all 7 wire dtypes |
| `src.tensor.low_bit_wire` | `pack_q8_0_bytes`, `unpack_q8_0_bytes`, `pack_q4_k_bytes`, `unpack_q4_k_bytes` | Exact 34-byte `Q8_0` and 144-byte `Q4_K` GGUF wire-block serializers/deserializers |
| `src.tensor.dlpack_v1` | `DLDeviceType`, `DLDataTypeCode`, `DLPackError`, `DLPackVersion`, `DLDevice`, `DLDataType`, `DLTensor`, `DLManagedTensorVersioned`, `dlpack_v1_version`, `is_valid_dl_dtype`, `dl_elem_alignment`, `is_c_contiguous`, `dl_required_span_bytes`, `validate_dlpack_ro`, `validate_dlpack_ro_with_backing`, `dlpack_from_packed`, `encode_dlpack_v1_desc`, `decode_dlpack_v1_desc` | Read-only DLPack v1.0 descriptor codec, alignment/stride validator, and `PackedTensor` bridge |

---

## 5. Submodule & Contents Map (`src/tensor/`)

All `29` `.zed` files inside `src/tensor/`:

| File | Role | Contents & Responsibilities |
|---|---|---|
| `src/tensor/core.zed` | Core Container | `Tensor`, `TensorLayout`, `TensorError`, constructors, indexing, and zero-copy view transforms |
| `src/tensor/ops.zed` | Operators | Broadcast binary ops (`+`, `-`, `*`, `/`), unary math, global & axis reductions, max-shifted `logsumexp`/`softmax` |
| `src/tensor/contract.zed` | Contractions | `tensor_dot`, `tensor_gemv`, `tensor_matmul`, `tensor_batched_matmul`, `tensor_outer`, binary & unary `tensor_einsum` |
| `src/tensor/linalg.zed` | Linear Algebra | `LuResult`, norms (`L1`/`L2`/`Linf`/`Frobenius`), triangular solves, partial-pivoting LU, and SPD Cholesky |
| `src/tensor/qr.zed` | QR Factorization | `QrResult`, Householder QR (`qr_householder`), and QR linear solver (`qr_solve`) |
| `src/tensor/eigen.zed` | Eigen/SVD & Units | Cyclic Jacobi `eigh_jacobi`, one-sided Jacobi `svd_jacobi`, and `with units(...)` 2D mechanics helpers |
| `src/tensor/ad.zed` | Built-In AD | Native compiler `jvp`, `vjp`, `grad`, `hvp`, Revolve/online checkpointing, and `#notDifferentiable` kink policies |
| `src/tensor/decomp_ad.zed` | Differentiable Decomp | Unified `LU`/`QR`/`Cholesky`/`SVD` dispatch, `RC == 1` in-place kernels, compiler-AD VJPs, and adjoint checks |
| `src/tensor/float_lowbit.zed` | Low-Bit Floats | Bit-exact `f16`, `bf16`, OCP `FP8 E4M3`/`E5M2`, and OCP `FP4 E2M1` scalar codecs |
| `src/tensor/quant.zed` | Q8_0 & Q4_0 Quant | 32-element `Q8_0Block` & `Q4_0Block` quantization, dequantization, and fused dot/GEMV |
| `src/tensor/quant_k.zed` | Q4_K Quant | 256-element `Q4KBlock` super-block quantization, dequantization, and fused dot/GEMV |
| `src/tensor/low_bit_quant.zed` | Packed Low-Bit | `PackedTensor`, `LowBitDtype`, `FP6 E2M3`, `i4`, and unified `pack_tensor`/`unpack_tensor` |
| `src/tensor/low_bit_wire.zed` | GGUF Wire Codec | Exact 34-byte `Q8_0` and 144-byte `Q4_K` wire-block packers and unpackers |
| `src/tensor/dlpack_v1.zed` | DLPack v1.0 | Read-only DLPack v1.0 descriptor binary codec, alignment/stride validator, and `PackedTensor` bridge |
| `src/tensor/parity_driver.zed` | Parity Driver | End-to-end 4-way differential parity driver returning checksum `1111111` |
| `src/tensor/bench_pmu.zed` | PMU Benchmarks | Hardware-PMU `1x -> 8x` scaling benchmarks (elemwise, `Q8_0`/`Q4_0` GEMV, `O(1)` view offset) & negative controls |
| `src/tensor/decomp_ad_bench.zed` | Decomp PMU Bench | Core-0 hardware-PMU `1x -> 8x` scaling benchmarks for batched LU/Cholesky/QR/SVD VJP & `O(1)` 2x2 decompositions |
| `src/tensor/core_ops_test.zed` | Unit Tests | Views, zero-copy invariants, broadcasting, reductions, softmax, contractions, `einsum`, `NaN`/`Inf` & negative controls |
| `src/tensor/linalg_test.zed` | Unit Tests | LU, Cholesky, triangular solves, Householder QR, Jacobi `eigh`/`SVD`, norms, physical units, and stability tests |
| `src/tensor/ad_quant_test.zed` | AD Oracle Tests | Differential AD-vs-FD oracles (`< 1e-6`), Revolve/online checkpointing, kink policies, and `logsumexp` edge cases |
| `src/tensor/decomp_ad_test.zed` | Decomp AD Tests | Unified `LU`/`QR`/`Cholesky`/`SVD`, `RC == 1` reuse, `m x n` VJP vs analytic/FD oracles, and adjoint identities |
| `src/tensor/tests.zed` | Quant/DLPack Tests | Exhaustive 64-code `FP6`, `i4`, all 7 `PackedTensor` round-trips, DLPack v1.0 codec/bridge, and negative controls |
| `src/tensor/tests/bench_pmu_tests.zed` | Bench Tests | Smoke and negative-control tests for `src.tensor.bench_pmu` |
| `src/tensor/tests/core_ops_extra_tests.zed` | Edge Tests | Edge-case and error-path branch coverage for `core`, `ops`, and `contract` |
| `src/tensor/tests/decomp_ad_bench_tests.zed` | Bench/AD Tests | Smoke and edge-branch tests for `decomp_ad_bench` and `decomp_ad` |
| `src/tensor/tests/linalg_qr_eigen_extra_tests.zed` | Edge Tests | Edge-case, numerical-stability, and error-path coverage for `linalg`, `qr`, and `eigen` |
| `src/tensor/tests/lowbit_dlpack_extra_tests.zed` | Edge Tests | Additional wire, `low_bit_quant`, and `dlpack_v1` branch coverage tests |
| `src/tensor/tests/quant_float_tests.zed` | Quant/Float Tests | Isolated low-bit float (`f16`, `bf16`, `FP8`, `FP4`) and `Q8_0`/`Q4_0`/`Q4_K` kernel tests |
| `src/tensor/tests/tensor_ast_cov_tests.zed` | AST Parity Tests | AST-mode parity and coverage-sealing suite for `parity_driver` and shared tensor modules |

---

## 6. Running Tests & Benchmarks

From the `libzed` repository root:

```bash
# Type-check core test suites and drivers
zedc check src/tensor/core_ops_test.zed
zedc check src/tensor/linalg_test.zed
zedc check src/tensor/ad_quant_test.zed
zedc check src/tensor/decomp_ad_test.zed
zedc check src/tensor/tests.zed
zedc check src/tensor/parity_driver.zed

# Run top-level test suites
zedc test --dot-assign src/tensor/core_ops_test.zed
zedc test --dot-assign src/tensor/linalg_test.zed
zedc test --dot-assign src/tensor/ad_quant_test.zed
zedc test --dot-assign src/tensor/decomp_ad_test.zed
zedc test --dot-assign src/tensor/tests.zed

# Run extended coverage test suites under src/tensor/tests/
zedc test --dot-assign src/tensor/tests/core_ops_extra_tests.zed
zedc test --dot-assign src/tensor/tests/linalg_qr_eigen_extra_tests.zed
zedc test --dot-assign src/tensor/tests/quant_float_tests.zed
zedc test --dot-assign src/tensor/tests/lowbit_dlpack_extra_tests.zed
zedc test --dot-assign src/tensor/tests/bench_pmu_tests.zed
zedc test --dot-assign src/tensor/tests/decomp_ad_bench_tests.zed
zedc test --dot-assign src/tensor/tests/tensor_ast_cov_tests.zed

# Run 4-way parity driver (returns 1111111)
zedc run src/tensor/parity_driver.zed

# Run hardware-PMU 1x -> 8x scaling benchmarks (Linux perf)
ZED_BENCH_REQUIRE_PMU=1 zedc bench --dot-assign --require-pmu src/tensor/bench_pmu.zed
ZED_BENCH_REQUIRE_PMU=1 zedc bench --dot-assign --require-pmu src/tensor/decomp_ad_bench.zed
```
