# `libzed::tensor` — Core Strided N-D Tensors & Dense Linear Algebra

> **Platform vs Framework Split:** This `ZedPL/libzed/src/tensor/` package owns the **10**
> canonical platform-core dense tensor & linear algebra `.zed` files (`core`, `ops`, `contract`,
> `linalg`, `qr`, `eigen`, and their 4 unit test suites) shipped with `libzed`. The **19**
> framework-tier ML/AD/quantization/DLPack modules (`ad`, `decomp_ad`, `float_lowbit`, `quant`,
> `quant_k`, `low_bit_quant`, `low_bit_wire`, `dlpack_v1`, benches, parity driver, and ML/quant
> test suites) live in **`ZedPL/libzed-framework/src/tensor/`** and import these core modules
> strictly downward (`libzed.tensor.{core,ops,contract,linalg,qr,eigen}`).

`libzed::tensor` (`src/tensor/`) is a pure-Zed platform numerical core providing strided N-D
tensors, zero-copy views, NumPy-style broadcasting, contractions & Einstein summation, dense
linear algebra (`LU`, `QR`, `Cholesky`, Jacobi `eigh`/`SVD`), and compile-time dimensional-unit
checked mechanics (`with units(...)`).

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
3. **Dense Factorizations & Physical Units:** Partial-pivoting LU, SPD Cholesky, Householder QR,
   cyclic Jacobi symmetric eigendecomposition (`eigh_jacobi`), one-sided Jacobi `svd_jacobi`, and
   compile-time `with units(...)` 2D mechanics helpers.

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

## 2. Public API Reference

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

---

## 3. Submodule & Contents Map (`src/tensor/`)

All `10` core `.zed` files inside `src/tensor/`:

| File | Role | Contents & Responsibilities |
|---|---|---|
| `src/tensor/core.zed` | Core Container | `Tensor`, `TensorLayout`, `TensorError`, constructors, indexing, and zero-copy view transforms |
| `src/tensor/ops.zed` | Operators | Broadcast binary ops (`+`, `-`, `*`, `/`), unary math, global & axis reductions, max-shifted `logsumexp`/`softmax` |
| `src/tensor/contract.zed` | Contractions | `tensor_dot`, `tensor_gemv`, `tensor_matmul`, `tensor_batched_matmul`, `tensor_outer`, binary & unary `tensor_einsum` |
| `src/tensor/linalg.zed` | Linear Algebra | `LuResult`, norms (`L1`/`L2`/`Linf`/`Frobenius`), triangular solves, partial-pivoting LU, and SPD Cholesky |
| `src/tensor/qr.zed` | QR Factorization | `QrResult`, Householder QR (`qr_householder`), and QR linear solver (`qr_solve`) |
| `src/tensor/eigen.zed` | Eigen/SVD & Units | Cyclic Jacobi `eigh_jacobi`, one-sided Jacobi `svd_jacobi`, and `with units(...)` 2D mechanics helpers |
| `src/tensor/core_ops_test.zed` | Unit Tests | Views, zero-copy invariants, broadcasting, reductions, softmax, contractions, `einsum`, `NaN`/`Inf` & negative controls |
| `src/tensor/linalg_test.zed` | Unit Tests | LU, Cholesky, triangular solves, Householder QR, Jacobi `eigh`/`SVD`, norms, physical units, and stability tests |
| `src/tensor/tests/core_ops_extra_tests.zed` | Edge Tests | Edge-case and error-path branch coverage for `core`, `ops`, and `contract` |
| `src/tensor/tests/linalg_qr_eigen_extra_tests.zed` | Edge Tests | Edge-case, numerical-stability, and error-path coverage for `linalg`, `qr`, and `eigen` |

---

## 4. Running Tests

From the `libzed` repository root:

```bash
# Type-check core test suites
zedc check src/tensor/core_ops_test.zed
zedc check src/tensor/linalg_test.zed
zedc check src/tensor/tests/core_ops_extra_tests.zed
zedc check src/tensor/tests/linalg_qr_eigen_extra_tests.zed

# Run core linear algebra test suites
zedc test --dot-assign src/tensor/core_ops_test.zed
zedc test --dot-assign src/tensor/linalg_test.zed
zedc test --dot-assign src/tensor/tests/core_ops_extra_tests.zed
zedc test --dot-assign src/tensor/tests/linalg_qr_eigen_extra_tests.zed
```
