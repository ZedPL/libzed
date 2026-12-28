# `libzed::ml_ext` — Extended GGUF v3 Codec, Quantized Llama GQA & Differentiable ODE/PDE Suite

`libzed::ml_ext` (`src/ml_ext/`) extends `libzed`'s machine learning stack with **zero ambient capabilities (`PortCaps = []`, zero grants in `zed.manifest`)** across three self-contained pure-Zed domains:

1. **Full GGUF v3 Binary Container Codec (`gguf`, `gguf_kv`, `gguf_bits`):** Lossless encode/decode for all 13 GGUF v3 metadata value types (`#u8`..`#f64`, `#string`, `#array`), 6 GGML tensor formats (`#f32`, `#f16`, `#q4_0`, `#q8_0`, `#q4_k`, `#bf16`), custom power-of-two alignment padding, and fail-closed validation (`#badMagic`, `#unsupportedVersion`, `#truncated`, `#alignmentViolation`, `#duplicateTensor`).
2. **Quantized Llama GQA Inference & BPE Tokenizer (`llama`, `llama_tok`):** End-to-end quantized Transformer forward pass delegating directly to `libzed::tensor` (`Q8_0`, `Q4_0`, `Q4_K`, dense `f64`), max-scaled RMSNorm, RoPE, Grouped-Query Attention (`GQA`) with online softmax and sliding-window ring-buffer `KvRingCache`, SwiGLU FFN, byte-level BPE encode/decode, and deterministic keyed-PRNG top-k/top-p sampling.
3. **Composable `vmap`/`scan`, Physical-Units ODE/PDE Integrators & Exact AD (`ode_scan`, `ode_ad_kernels`):** Explicit Euler, Midpoint (RK2), RK4, adaptive Dormand-Prince RK45, CFL-checked 1D heat & upwind advection PDE stencils, compile-time SI-unit-checked ballistic kinematics, and exact discrete reverse-mode adjoint / forward-over-reverse HVP kernels for multi-step RK4 trajectories (zero finite-difference fallbacks in production).

---

## 1. Quick Start & Idiomatic Usage Examples

### Example 1: Lossless GGUF v3 Container Round-Trip (`gguf`, `gguf_kv`)

```zed
PortCaps = [];

import src.ml_ext.gguf.{
    GgufError,
    GgufFile,
    GgufTensorInfo,
    ggml_tensor_nbytes,
    gguf_decode,
    gguf_encode,
};
import src.ml_ext.gguf_kv.{gguf_kv_int, gguf_kv_str};

example_gguf_roundtrip() -> int | GgufError {
    nbytes = ggml_tensor_nbytes(4, #f32);
    payload = loop i {
        initial .out: [int] = [];
        while i < nbytes;
        out' = out.push(0);
    }.out;
    file = GgufFile(
        version: 3,
        alignment: 32,
        kv: [
            gguf_kv_str([103, 101, 110, 46, 97, 114, 99, 104], [108, 108, 97, 109, 97]),
            gguf_kv_int([100, 105, 109], #u32, 64),
        ],
        tensors: [
            GgufTensorInfo(
                name: [119, 48],
                dims: [2, 2],
                ggml_type: #f32,
                offset: 0,
            ),
        ],
        tensor_data: payload,
    );
    match gguf_encode(file) {
        #badMagic -> #badMagic,
        #unsupportedVersion -> #unsupportedVersion,
        #truncated -> #truncated,
        #alignmentViolation -> #alignmentViolation,
        #duplicateTensor -> #duplicateTensor,
        raw -> match gguf_decode(raw) {
            #badMagic -> #badMagic,
            #unsupportedVersion -> #unsupportedVersion,
            #truncated -> #truncated,
            #alignmentViolation -> #alignmentViolation,
            #duplicateTensor -> #duplicateTensor,
            decoded -> decoded.kv.len + decoded.tensors.len,
        },
    }
}
```

### Example 2: Quantized `Q8_0` Projection, Sliding-Window GQA & BPE (`llama`, `llama_tok`)

```zed
PortCaps = [];

import src.ml_ext.llama.{
    apply_rope,
    gqa_attention_step,
    kv_cache_new,
    kv_cache_push,
    quant_matrix_from_dense,
    quant_matvec,
    rms_norm,
};
import src.ml_ext.llama_tok.{BpeMerge, BpeVocab, bpe_decode, bpe_encode, sample_top_k_top_p};

example_llama_gqa_and_bpe() -> int | #shapeMismatch | #nonFinite {
    dense32 = loop i {
        initial .out: [f64] = [];
        while i < 32;
        out' = out.push(0.125);
    }.out;
    x32 = loop i {
        initial .out: [f64] = [];
        while i < 32;
        out' = out.push(1.0);
    }.out;
    match quant_matrix_from_dense(1, 32, dense32, #q8_0) {
        #shapeMismatch -> #shapeMismatch,
        #nonFinite -> #nonFinite,
        qm -> match quant_matvec(qm, x32) {
            #shapeMismatch -> #shapeMismatch,
            #nonFinite -> #nonFinite,
            proj -> {
                normed = rms_norm([1.0, 2.0, 3.0, 4.0], [1.0, 1.0, 1.0, 1.0], 1.0e-5);
                q_rot = apply_rope(normed, 0, 2, 2, 10000.0);
                cache0 = kv_cache_new(4, 1, 2);
                cache1 = kv_cache_push(cache0, [0.5, 0.5], [1.0, -1.0]);
                attn = gqa_attention_step(q_rot, cache1, 2);
                vocab = BpeVocab(
                    tokens: [[97], [98], [97, 98]],
                    merges: [BpeMerge(left: 0, right: 1, merged: 2)],
                );
                ids = bpe_encode(vocab, [97, 98, 97]);
                decoded = bpe_decode(vocab, ids);
                p0 = proj.get(0) else #outOfBounds -> 0.0;
                a0 = attn.get(0) else #outOfBounds -> 0.0;
                pick = sample_top_k_top_p([p0, a0, 0.5], 0.8, 2, 0.9, 42);
                decoded.len + pick.token_id
            },
        },
    }
}
```

### Example 3: Adaptive RK45 ODE, CFL-Checked Heat PDE & Exact RK4 Gradients (`ode_scan`)

```zed
PortCaps = [];

import src.ml_ext.ode_scan.{
    harmonic_grad_linear,
    harmonic_jvp_params,
    ode_integrate_rk45,
    pde_heat_integrate,
    units_rk4_ballistic,
};

example_ode_pde_ad() -> f64 | #cflViolation | #shapeMismatch {
    // Adaptive Dormand-Prince RK45 for harmonic oscillator (x' = v, v' = -x)
    rk = ode_integrate_rk45(1.0, 0.0, 0.5, 0.05, 1.0e-7, 200, (x: f64, v: f64) -> (v, -x));
    // Exact discrete reverse-mode gradient & JVP of damped oscillator terminal energy
    (_, _, dk, dc, _, _) = harmonic_grad_linear(1.0, 0.0, 2.0, 0.25, 0.05, 10);
    (_, jvp_out) = harmonic_jvp_params(1.0, 0.0, 2.0, 0.25, 0.05, 10, 1.0, 0.0);
    // Compile-time SI-unit-checked ballistic trajectory
    (pos_m, _) = units_rk4_ballistic(
        0.0 with units("m"),
        10.0 with units("m/s"),
        -9.81 with units("m/s^2"),
        0.1 with units("s"),
        5,
    );
    // 1D explicit heat stencil with fail-closed CFL check
    match pde_heat_integrate([0.0, 1.0, 1.0, 0.0], 0.1, 1.0, 0.5, 4) {
        #cflViolation -> #cflViolation,
        #shapeMismatch -> #shapeMismatch,
        u_end -> {
            u1 = u_end.get(1) else #outOfBounds -> 0.0;
            rk.x + dk + dc + jvp_out + (pos_m / (1.0 with units("m"))) + u1
        },
    }
}
```

---

## 2. Public API Reference

### 2.1 GGUF v3 Binary Codec (`gguf_bits`, `gguf_kv`, `gguf`)

| Type / Function | Module | Signature / Purpose |
|---|---|---|
| `IntDecode`, `F64Decode`, `BytesDecode` | `gguf_bits` | Cursor decode results (`{ val/bytes, next_pos }`) |
| `push_le_bytes`, `read_le_raw`, `raw_to_signed` | `gguf_bits` | Little-endian integer codecs (`u8`/`i8`..`u64`/`i64`) with `#truncated` bounds checks |
| `push_gguf_str`, `read_gguf_str`, `f32_to_bits`, `bits_to_f32`, `f64_to_bits`, `bits_to_f64` | `gguf_bits` | Length-prefixed byte strings and exact IEEE-754 `f32`/`f64` bit codecs |
| `align_up`, `append_align_pad`, `bytes_eq` | `gguf_bits` | Power-of-two offset alignment, zero padding, and byte-slice equality |
| `GgufValType`, `GgufScalar`, `GgufKv`, `ScalarDecode`, `KvDecode` | `gguf_kv` | All 13 GGUF v3 KV types (`#u8`..`#f64`, `#string`, `#array`) and decode structs |
| `gguf_kv_int`, `gguf_kv_float`, `gguf_kv_str`, `gguf_kv_array` | `gguf_kv` | Typed constructors for scalar and array metadata entries |
| `gguf_val_type_id`, `gguf_val_type_from_id`, `encode_scalar`, `decode_scalar`, `encode_kv`, `decode_kv` | `gguf_kv` | Wire tag mapping (`0..=12`) and lossless KV entry encode/decode |
| `GgmlType`, `GgufError`, `GgufTensorInfo`, `GgufFile`, `TensorDecode` | `gguf` | Tensor formats (`#f32`, `#f16`, `#q4_0`, `#q8_0`, `#q4_k`, `#bf16`) and fail-closed errors |
| `ggml_type_id`, `ggml_type_from_id`, `ggml_tensor_nbytes`, `gguf_encode`, `gguf_decode` | `gguf` | Tensor wire-size calculation and full GGUF v3 container encode/decode |

### 2.2 Quantized Llama GQA & BPE Tokenizer (`llama`, `llama_tok`)

| Type / Function | Module | Signature / Purpose |
|---|---|---|
| `BpeMerge`, `BpeVocab`, `PrngDraw`, `SampleResult` | `llama_tok` | Byte-level BPE merge/vocab tables and deterministic PRNG sampling results |
| `prng_next`, `rope_angle_o1`, `rms_norm_scalar_o1`, `silu_f64`, `online_softmax` | `llama_tok` | Keyed PRNG, `O(1)` zero-alloc RoPE/RMSNorm scalar ops, overflow-safe SiLU, online softmax |
| `sample_greedy`, `sample_top_k_top_p`, `bpe_encode`, `bpe_decode` | `llama_tok` | Greedy and temperature + top-k + top-p nucleus sampling; lossless byte BPE |
| `QuantMode`, `QuantMatrix`, `LlamaConfig`, `KvRingCache`, `LlamaLayer`, `LlamaModel`, `LlamaStepOut` | `llama` | Multi-precision weights (`#f64`, `#q8_0`, `#q4_0`, `#q4_k`), sliding-window ring KV-cache, model types |
| `quant_matrix_from_dense`, `quant_matvec` | `llama` | Dense-to-quantized weight packing and fused GEMV via `libzed.tensor` |
| `rms_norm`, `apply_rope`, `kv_cache_new`, `kv_cache_push`, `gqa_attention_step`, `swiglu_ffn` | `llama` | Max-scaled RMSNorm, RoPE, ring-buffer KV-cache ops, GQA step, SwiGLU FFN |
| `llama_layer_forward`, `llama_forward_step`, `llama_generate` | `llama` | Single-layer forward, full-model token step, and autoregressive token generation |

### 2.3 ODE/PDE Integrators & Exact Discrete AD (`ode_scan`, `ode_ad_kernels`)

| Type / Function | Module | Signature / Purpose |
|---|---|---|
| `Rk45Step`, `Rk45Result`, `ScanResult`, `ScanPairResult` | `ode_scan` | Adaptive RK45 and sequential `scan` result structs |
| `vmap_f64`, `scan_f64`, `scan_pair_f64` | `ode_scan` | Elementwise vector map and 1D/2D sequential carry scans |
| `ode_step_euler`, `ode_step_midpoint`, `ode_step_rk4`, `ode_step_rk45`, `ode_integrate_rk45` | `ode_scan` | Fixed-step Euler/RK2/RK4 and adaptive Dormand-Prince RK45 integrators |
| `pde_heat_step`, `pde_heat_integrate`, `pde_advection_step` | `ode_scan` | Explicit 1D heat (Dirichlet) and upwind advection (periodic) stencils with `#cflViolation` guard |
| `units_euler_kinematics`, `units_rk4_ballistic`, `units_advection_cfl` | `ode_scan` | Compile-time SI-unit-checked kinematics, ballistic RK4, and Courant number |
| `harmonic_rk4_loss`, `harmonic_grad_linear`, `harmonic_grad_revolve`, `harmonic_jvp_params`, `harmonic_vjp`, `harmonic_hvp_revolve` | `ode_scan` | Differentiable damped harmonic oscillator RK4 loss, exact reverse-mode gradient/VJP, JVP, and HVP |
| `lotka_volterra_rk4_loss`, `lotka_grad_revolve` | `ode_scan` | Differentiable Lotka-Volterra predator-prey RK4 loss and multi-step reverse-mode gradient |
| `harmonic_rk4_vjp_exact`, `harmonic_rk4_hvp_exact`, `lotka_rk4_grad_exact` | `ode_ad_kernels` | Exact discrete reverse-mode RK4 adjoint and forward-over-reverse HVP kernels |

---

## 3. Submodule & Contents Map (`src/ml_ext/`)

All `15` `.zed` files in `src/ml_ext/`:

| File | Category | Responsibility |
|---|---|---|
| `src/ml_ext/gguf_bits.zed` | GGUF Low-Level | Little-endian integer, IEEE-754 `f32`/`f64`, length-prefixed string, and alignment codecs |
| `src/ml_ext/gguf_kv.zed` | GGUF Metadata | All 13 GGUF v3 KV value types, constructors, and scalar/array wire codecs |
| `src/ml_ext/gguf.zed` | GGUF Container | Full GGUF v3 container encode/decode, tensor table validation, duplicate/alignment checks |
| `src/ml_ext/llama_tok.zed` | Tokenizer & Sampling | Byte-level BPE encode/decode, keyed PRNG, greedy/top-k/top-p sampling, online softmax |
| `src/ml_ext/llama.zed` | Quantized Llama | `QuantMatrix` (`f64`/`Q8_0`/`Q4_0`/`Q4_K`), RMSNorm, RoPE, ring-buffer GQA, SwiGLU, `llama_generate` |
| `src/ml_ext/ode_scan.zed` | ODE/PDE & AD | `vmap`/`scan`, Euler/RK2/RK4/RK45, 1D heat/advection PDEs, SI-units wrappers, RK4 AD entrypoints |
| `src/ml_ext/ode_ad_kernels.zed` | Exact AD Kernels | Exact discrete reverse-mode RK4 VJP/gradient and forward-over-reverse HVP kernels |
| `src/ml_ext/parity_driver.zed` | Parity Driver | Standalone 4-way differential parity driver (`--interp`, `--opt off`, `--opt release`, AOT ELF) |
| `src/ml_ext/bench_pmu.zed` | PMU Benchmarks | Hardware-PMU `1x -> 8x` scaling benchmarks and fail-closed negative controls |
| `src/ml_ext/ml_ext_test.zed` | Tests | Unit & integration tests for `gguf`, `llama`, `llama_tok`, quantization parity, and regressions |
| `src/ml_ext/ode_ad_test.zed` | Tests | Analytical accuracy, PDE/CFL, SI-units, and AD vs finite-difference oracle tests for `ode_scan` |
| `src/ml_ext/tests/bench_pmu_cov_tests.zed` | Coverage Tests | SSA-mode coverage tests for `bench_pmu.zed` |
| `src/ml_ext/tests/ml_ext_ast_cov_tests.zed` | Coverage Tests | AST-mode coverage tests for `parity_driver`, `ode_scan`, and shared GGUF/Llama edges |
| `src/ml_ext/tests/ml_ext_gguf_cov_tests.zed` | Coverage Tests | SSA-mode edge-case & error-path coverage tests for `gguf_bits`, `gguf_kv`, and `gguf` |
| `src/ml_ext/tests/ml_ext_llama_cov_tests.zed` | Coverage Tests | SSA-mode edge-case & error-path coverage tests for `llama_tok` and `llama` |

---

## 4. Running Tests, Parity Drivers & Benchmarks

From the `libzed` repository root:

```bash
# Type-check all tests, drivers, and benchmarks in src/ml_ext/
zedc check src/ml_ext/ml_ext_test.zed
zedc check src/ml_ext/ode_ad_test.zed
zedc check src/ml_ext/parity_driver.zed
zedc check src/ml_ext/bench_pmu.zed
zedc check src/ml_ext/tests/bench_pmu_cov_tests.zed
zedc check src/ml_ext/tests/ml_ext_ast_cov_tests.zed
zedc check src/ml_ext/tests/ml_ext_gguf_cov_tests.zed
zedc check src/ml_ext/tests/ml_ext_llama_cov_tests.zed

# Run unit and coverage test suites
zedc test --dot-assign src/ml_ext/ml_ext_test.zed
zedc test --dot-assign src/ml_ext/ode_ad_test.zed
zedc test --dot-assign src/ml_ext/tests/bench_pmu_cov_tests.zed
zedc test --dot-assign src/ml_ext/tests/ml_ext_ast_cov_tests.zed
zedc test --dot-assign src/ml_ext/tests/ml_ext_gguf_cov_tests.zed
zedc test --dot-assign src/ml_ext/tests/ml_ext_llama_cov_tests.zed

# Run standalone 4-way parity driver
zedc run src/ml_ext/parity_driver.zed

# Run hardware-PMU 1x -> 8x scaling benchmarks
ZED_BENCH_REQUIRE_PMU=1 zedc bench --dot-assign --require-pmu src/ml_ext/bench_pmu.zed
```
