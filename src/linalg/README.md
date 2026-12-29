# `libzed::linalg` — Canonical Platform-Core Strided Tensors & Dense Linear Algebra

> **Platform vs. Framework Boundary:** `src/linalg/` is the **canonical platform-core** dense
> numerical engine shipped with `ZedPL/libzed` (`core`, `ops`, `contract`, `linalg`, `qr`,
> `eigen`). `src/tensor/` is a thin zero-duplication compatibility facade delegating directly to
> `src.linalg.*`. Framework-tier ML/AD/quantization/DLPack modules (`ad`, `decomp_ad`,
> `float_lowbit`, `quant`, `dlpack_v1`) live in **`ZedPL/libzed-framework/src/tensor/`** and
> import strictly downward.

Every module in `src/linalg/` is **100% pure Zed** with **zero C dependencies** and **zero
ambient capabilities (`PortCaps = []`)**.

## Design Invariants

1. **Zero-Copy Strided Views (`Tensor`):** Flat immutable IEEE-754 `f64` storage paired with
   `(shape, strides, offset)` metadata. View transforms (`tensor_reshape`, `tensor_transpose`,
   `tensor_permute`, `tensor_slice`, `tensor_broadcast`, `tensor_squeeze`, `tensor_unsqueeze`)
   update layout metadata without copying data, with Perceus `RC == 1` in-place buffer reuse.
2. **Closed Typed Error Unions & IEEE-754 Safety:** Explicit closed failure unions
   (`#shapeMismatch`, `#outOfBounds`, `#invalidAxis`, `#singularMatrix`, `#notPositiveDefinite`,
   `#notSymmetric`, `#nonFinite`, `#invalidPattern`, `#notDifferentiable`), IEEE-754 NaN/signed-zero
   and overflow-safe norms (`norm_l1`, `norm_l2`, `norm_inf`, `norm_frobenius`), and max-shifted
   `tensor_logsumexp` / `tensor_softmax`.
3. **Dense Factorizations & Flat BLAS Kernels:** Partial-pivoting LU, SPD Cholesky, Householder
   QR, cyclic Jacobi symmetric eigendecomposition (`eigh_jacobi`), one-sided Jacobi `svd_jacobi`,
   flat row-major BLAS-1/2/3 helpers (`dot_flat`, `axpy_flat`, `gemv_flat`, `matmul_flat`,
   `transpose_2d_flat`), and compile-time `with units(...)` 2D mechanics helpers.

---

## Quick Start

```zed
PortCaps = [];

import src.linalg.contract.{tensor_einsum, tensor_matmul};
import src.linalg.core.{Tensor, tensor_from_data, tensor_transpose_2d};
import src.linalg.linalg.{lu_solve};
import src.linalg.ops.{tensor_add, tensor_softmax_axis};

solve_normal_example() -> Tensor | #shapeMismatch | #singularMatrix {
    match tensor_from_data([2, 2], [4.0, 1.0, 1.0, 3.0]) {
        #shapeMismatch -> #shapeMismatch,
        a -> match tensor_from_data([2], [1.0, 2.0]) {
            #shapeMismatch -> #shapeMismatch,
            b -> lu_solve(a, b),
        },
    }
}
```

---

## Submodule & Contents Map (`src/linalg/`)

| File | Role | Key Exports |
|---|---|---|
| [`core.zed`](core.zed) | Tensor container, views & flat matrix helpers | `TensorError`, `TensorLayout`, `Tensor`, `tensor_from_data`, `tensor_full`, `tensor_zeros`, `tensor_ones`, `tensor_arange`, `tensor_eye`, `shape_numel`, `contiguous_strides`, `broadcast_shape`, `tensor_at`, `tensor_contiguous`, `tensor_reshape`, `tensor_transpose`, `tensor_transpose_2d`, `tensor_permute`, `tensor_slice`, `tensor_broadcast`, `tensor_squeeze`, `tensor_unsqueeze`, `mat_get_flat`, `mat_set_flat`, `eye_buf_flat`, `is_symmetric_flat`, `permute_cols_flat` |
| [`ops.zed`](ops.zed) | Broadcasted elementwise ops & reductions | `BinaryOp`, `ReduceOp`, `tensor_add`, `tensor_sub`, `tensor_mul`, `tensor_div`, `tensor_map`, `tensor_neg`, `tensor_scale`, `tensor_abs`, `tensor_exp`, `tensor_log`, `tensor_sqrt`, `tensor_tanh`, `tensor_sum`, `tensor_mean`, `tensor_max`, `tensor_min`, `tensor_logsumexp`, `tensor_softmax`, and `*_axis` variants |
| [`contract.zed`](contract.zed) | BLAS-1/2/3 & Einstein summation | `dot_flat`, `axpy_flat`, `gemv_flat`, `matmul_flat`, `transpose_2d_flat`, `tensor_dot`, `tensor_gemv`, `tensor_matmul`, `tensor_batched_matmul`, `tensor_outer`, `tensor_einsum`, `tensor_einsum_unary` |
| [`linalg.zed`](linalg.zed) | Norms, triangular solves, LU & Cholesky | `LuResult`, `norm_l1`, `norm_inf`, `norm_l2`, `norm_frobenius`, `solve_lower_triangular`, `solve_upper_triangular`, `lu_factor`, `lu_solve`, `lu_det`, `lu_inv`, `cholesky_factor`, `cholesky_solve`, `cholesky_inv` |
| [`qr.zed`](qr.zed) | Householder QR & QR solve | `QrResult`, `qr_householder`, `qr_solve` |
| [`eigen.zed`](eigen.zed) | Jacobi `eigh`/SVD & unit-checked mechanics | `EigResult`, `SvdResult`, `eigh_jacobi`, `svd_jacobi`, `Vec2Meters`, `Vec2Newtons`, `Mat2Rot`, `vec2_add_meters`, `mat2_rotate_meters`, `vec2_work_joules`, `vec2_speed_mps` |
| [`structured.zed`](structured.zed) | Typed structured matrices & `[[f64]]` prelude overloads | `LinalgError`, `Diagonal`, `UpperTriangular`, `LowerTriangular`, `Symmetric`, `Hermitian`, `Orthogonal`, `Unitary`, `Banded`, `Spd`, plus overloaded `dot`, `outer`, `norm2`, `frobeniusNorm`, `cross3`/`cross7`, `transpose`, `trace`, `matvec`, `matmul`, `batched_matmul`, `det`, `cholesky`, `solve`, `inv` |

Tests exercising all six modules live in [`../tensor/tests/`](../tensor/tests/) (`core_ops_extra_tests.zed`, `linalg_qr_eigen_extra_tests.zed`) and [`../tensor/`](../tensor/) (`linalg_test.zed`, etc.).
