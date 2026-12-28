# `libzed::ml` — Pure-Zed Machine Learning, LLM Inference, Autograd & Classical ML

`libzed::ml` (`src/ml/`) is the core pure-Zed machine learning suite inside `libzed`.
It has **zero C/Python dependencies** and **zero ambient capabilities (`PortCaps = []`, zero grants in `zed.manifest`)**, combining six cohesive subsystems built for Zed's Perceus `RC == 1` in-place buffer reuse and compile-time automatic differentiation (`grad`, `vjp`, `jvp`, `hvp`):

1. **Dense Tensors & Neural Networks (`torch_tensor`, `torch_nn`, `nn_layers/{layers,optim}`):** Contiguous N-D `Tensor` operations, broadcasting, activations, losses, forward-only AD-ready layers (`Linear`, `Conv2D`, `LayerNorm`, `RMSNorm`, `RoPE`, `SDPA`, `TransformerBlock`), analytic VJP `Mlp2`, `SGD`, `AdamW`, and `CosineLR`.
2. **Quantized LLM Inference & GGUF v3 (`llama`, `llama/quant`, `llama/gguf_wire`, `llama_gguf`):** Block-quantized `Q4_0`/`Q8_0` pack/dequant/fused GEMV, RMSNorm, RoPE, SwiGLU, causal multi-head attention, greedy/top-k sampling, and a lossless fail-closed GGUF v3 binary header & tensor-index codec.
3. **Paged KV-Cache & GQA Transformer Block (`paged_kv_cache`, `transformer_block`):** Fixed-page `RC == 1` in-place `PagedKvCache` and forward-only pre-RMSNorm Grouped-Query Attention (`GQA`) Transformer blocks supporting both prefill and incremental decode.
4. **Functional ML & Physical-Units ODEs (`jax`):** Zero-overhead `vmap`/`vmap_batch`/`vmap2`, `scan`, 2-level pytree combinators (`tree_map`/`tree_map2`/`tree_reduce`), central finite-difference gradients, native `grad(...)` differentiation, and SI-unit-checked Euler/RK4 ballistic ODE integrators.
5. **Histogram-Binned GBDT (`xgboost_hist`, `xgboost_hist/{ad_obj,kernel}`):** Quantile-binned `O(n)` histogram split finding, histogram subtraction, compiler-AD `grad`/`hvp` objectives (`#mse`, `#binaryLogistic`, `#huber`, `#poisson`, plus arbitrary user `GradHessOracle`), native `#missing` routing, monotonic constraints, and bit-identical `1-core == N-core` tile-tree reduction.
6. **Classical ML on Flat Arrays (`sklearn_core`, `sklearn/{flat,linear,trees,forest,unsupervised,metrics_cv}`):** Flat unboxed `FlatMatrix` OLS, Ridge, Lasso, L2-regularized Logistic Regression, PCA, `seededRandom` k-Means++, DBSCAN, flat-array CART Decision Trees & Random Forest, stratified k-fold CV, and evaluation metrics.

---

## 1. Quick Start — Tensors, Neural Layers & Optimizers

### Example 1: Dense `Tensor` + `Mlp2` Training Step (`torch_tensor`, `torch_nn`)

```zed
PortCaps = [];

import src.ml.torch_nn.{
    LinearLayer,
    Mlp2,
    mlp2_adamw_init,
    mlp2_adamw_step,
    mlp2_mse_value_and_grad,
};
import src.ml.torch_tensor.{TorchError, tensor_from_data};

example_mlp2_train_step() -> f64 | TorchError {
    match tensor_from_data([2, 2], [0.5, -0.3, 0.2, 0.4]) {
        #badShape -> #badShape,
        #emptyInput -> #emptyInput,
        #nonFinite -> #nonFinite,
        #badParam -> #badParam,
        w1 -> match tensor_from_data([1, 2], [0.6, -0.4]) {
            #badShape -> #badShape,
            #emptyInput -> #emptyInput,
            #nonFinite -> #nonFinite,
            #badParam -> #badParam,
            w2 -> match tensor_from_data([2, 2], [1.0, 0.0, 0.0, 1.0]) {
                #badShape -> #badShape,
                #emptyInput -> #emptyInput,
                #nonFinite -> #nonFinite,
                #badParam -> #badParam,
                x -> match tensor_from_data([2, 1], [1.0, -1.0]) {
                    #badShape -> #badShape,
                    #emptyInput -> #emptyInput,
                    #nonFinite -> #nonFinite,
                    #badParam -> #badParam,
                    y -> {
                        net0 = Mlp2(
                            fc1: LinearLayer(weight: w1, bias: [0.0, 0.0]),
                            fc2: LinearLayer(weight: w2, bias: [0.0]),
                        );
                        opt0 = mlp2_adamw_init(net0);
                        match mlp2_mse_value_and_grad(net0, x, y) {
                            #badShape -> #badShape,
                            #emptyInput -> #emptyInput,
                            #nonFinite -> #nonFinite,
                            #badParam -> #badParam,
                            (loss0, grads) -> match mlp2_adamw_step(net0, grads, opt0, 0.05, 0.01) {
                                #badShape -> #badShape,
                                #emptyInput -> #emptyInput,
                                #nonFinite -> #nonFinite,
                                #badParam -> #badParam,
                                (net1, _) -> match mlp2_mse_value_and_grad(net1, x, y) {
                                    #badShape -> #badShape,
                                    #emptyInput -> #emptyInput,
                                    #nonFinite -> #nonFinite,
                                    #badParam -> #badParam,
                                    (loss1, _) -> loss0 - loss1,
                                },
                            },
                        }
                    },
                },
            },
        },
    }
}
```

### Example 2: Histogram XGBoost with Compiler-AD & `#missing` Values (`xgboost_hist`)

```zed
PortCaps = [];

import src.ml.xgboost_hist.{xgb_hist_default_config, xgb_hist_fit, xgb_hist_predict};
import src.ml.xgboost_hist.kernel.{OptF64};

example_xgb_hist_fit() -> [f64] | #emptyInput | #badShape | #badParam {
    x: [[OptF64]] = [
        [0.0, 1.0],
        [1.0, #missing],
        [2.0, 0.5],
        [3.0, 1.5],
    ];
    y = [1.0, 2.0, 3.0, 4.0];
    cfg = xgb_hist_default_config(#mse, 2) with { n_estimators = 8, max_depth = 2 };
    match xgb_hist_fit(cfg, x, y) {
        #emptyInput -> #emptyInput,
        #badShape -> #badShape,
        #badParam -> #badParam,
        booster -> xgb_hist_predict(booster, x),
    }
}
```

### Example 3: Classical ML on Flat Arrays & Functional `vmap`/`scan` (`sklearn`, `jax`)

```zed
PortCaps = [];

import src.ml.jax.{scan, vmap};
import src.ml.sklearn.flat.{SklearnError, flat_matrix};
import src.ml.sklearn.linear.{linear_predict, ridge_fit};
import src.ml.sklearn.metrics_cv.{r2_score};

example_ridge_and_jax() -> f64 | SklearnError {
    xs = vmap((v: f64) -> v * 2.0 + 1.0, [0.0, 1.0, 2.0, 3.0]);
    (_, cumsum) = scan((acc: f64, v: f64) -> (acc + v, acc + v), 0.0, xs);
    match flat_matrix(4, 1, [0.0, 1.0, 2.0, 3.0]) {
        #emptyInput -> #emptyInput,
        #badShape -> #badShape,
        #badParam -> #badParam,
        #singular -> #singular,
        #nonFinite -> #nonFinite,
        x -> match ridge_fit(x, cumsum, 0.01) {
            #emptyInput -> #emptyInput,
            #badShape -> #badShape,
            #badParam -> #badParam,
            #singular -> #singular,
            #nonFinite -> #nonFinite,
            model -> r2_score(cumsum, linear_predict(model, x)),
        },
    }
}
```

---

## 2. Public API Reference

### 2.1 Dense Tensors & Neural Networks (`torch_tensor`, `torch_nn`, `nn_layers`)

| Type / Function | Module | Signature / Purpose |
|---|---|---|
| `TorchError`, `Tensor` | `torch_tensor` | `#badShape \| #emptyInput \| #nonFinite \| #badParam`; `struct Tensor { shape, strides, data }` |
| `tensor_from_data`, `tensor_reshape`, `tensor_transpose_2d`, `tensor_slice_axis0` | `torch_tensor` | Checked contiguous construction, zero-copy reshape, 2D transpose, axis-0 slice |
| `tensor_add`, `tensor_mul`, `tensor_matmul` | `torch_tensor` | Broadcasted elementwise arithmetic and checked 2D matrix multiplication |
| `tensor_relu`, `tensor_silu`, `tensor_gelu`, `tensor_softmax_last`, `tensor_log_softmax_last`, `tensor_layer_norm_last` | `torch_tensor` | Numerically stable activations, softmax/log-softmax, and last-axis LayerNorm |
| `tensor_mse_loss`, `tensor_cross_entropy_loss` | `torch_tensor` | Scalar MSE and 2D class-indexed cross-entropy losses |
| `LinearLayer`, `LayerNormLayer`, `Mlp2`, `Mlp2Grads`, `AdamWState`, `Mlp2AdamW` | `torch_nn` | Neural layer and optimizer state structs |
| `linear_forward`, `layernorm_forward`, `mlp2_forward`, `scaled_dot_product_attention` | `torch_nn` | Forward passes for dense layers, LayerNorm, 2-layer ReLU MLP, and 2D SDPA |
| `mlp2_mse_value_and_grad`, `sgd_step_vec`, `mlp2_sgd_step`, `adamw_state_zeros`, `adamw_step_vec`, `mlp2_adamw_init`, `mlp2_adamw_step` | `torch_nn` | Analytic reverse-mode VJP for `Mlp2` and decoupled SGD / AdamW updates |
| `LayerError`, `Linear`, `Conv2D`, `LayerNorm`, `RMSNorm`, `RoPE`, `SDPAConfig`, `TransformerBlock` | `nn_layers.layers` | Pure forward-only AD-direct layer structs (`#shapeMismatch \| #invalidAxis`) |
| `linear_{new,apply,forward}`, `conv2d_{out_dim,new,apply,forward}`, `layernorm_{new,apply,forward}`, `rmsnorm_{new,apply,forward}` | `nn_layers.layers` | Validated constructors, raw AD-direct kernels, and shape-checked forward passes |
| `rope_{new,apply,forward}`, `sdpa_config_new`, `sdpa_{apply,forward}`, `transformer_block_{apply,forward}` | `nn_layers.layers` | RoPE, Scaled Dot-Product Attention, and pre-RMSNorm SwiGLU Transformer block |
| `OptimError`, `CosineLR`, `SgdConfig`, `SgdState`, `SgdStepResult`, `AdamWConfig`, `AdamWState`, `AdamWStepResult` | `nn_layers.optim` | Functional optimizer & schedule structs (`#shapeMismatch \| #invalidParam`) |
| `cosine_lr_{new,at}`, `sgd_{config_new,init,step}`, `adamw_{config_new,default_config,init,step}`, `grad_global_norm`, `clip_grad_norm`, `mse_loss`, `cross_entropy_loss` | `nn_layers.optim` | Warmup + cosine annealing, momentum/Nesterov SGD, decoupled AdamW, L2 grad clipping, AD-ready losses |

### 2.2 Quantized LLM Inference, GGUF v3 & Paged KV-Cache (`llama`, `llama_gguf`, `paged_kv_cache`, `transformer_block`)

| Type / Function | Module | Signature / Purpose |
|---|---|---|
| `Q4Block`, `Q8Block` | `llama.quant` | 32-element block-quantized `Q4_0` and `Q8_0` structs (`scale: f64, qs: [int]`) |
| `q4_quantize_row`, `q4_dequantize_row`, `q8_quantize_row`, `q8_dequantize_row`, `q4_gemv`, `q8_gemv` | `llama.quant` | `Q4_0`/`Q8_0` pack, dequant, and fused dequant-in-register GEMV kernels |
| `GgufValue`, `GgufError`, `GgufKv`, `GgufTensorInfo` | `llama.gguf_wire` | Wire-level GGUF v3 metadata values, error union, KV, and tensor descriptors |
| `GgufHeader`, `GgufLlamaConfig` | `llama_gguf` | Parsed GGUF v3 header and validated Llama architecture hyperparameters |
| `gguf_align_up`, `gguf_encode_header`, `gguf_parse_header`, `gguf_find_kv`, `gguf_find_tensor`, `gguf_tensor_byte_size`, `gguf_validate_file_bounds`, `gguf_parse_llama_config` | `llama_gguf` | Fail-closed GGUF v3 encode/parse, lookup, bounds checking, and config extraction |
| `LlamaError`, `KvCache`, `TinyLlamaLayer` | `llama` | `#badShape \| #emptyInput \| #nonFinite \| #badParam`; KV cache and single-layer weights |
| `kv_cache_dims_ok`, `kv_cache_init_checked`, `kv_cache_append`, `rmsnorm`, `rope_apply`, `swiglu`, `softmax_stable`, `mha_causal_step`, `sample_greedy`, `sample_topk_temp`, `llama_layer_step` | `llama` | Deterministic LLM primitives, causal MHA, greedy/top-k sampling, and 1-layer step |
| `KvCacheError`, `KvPage`, `PagedKvCache` | `paged_kv_cache` | `#shapeMismatch \| #invalidAxis \| #cacheFull`; fixed-page `RC == 1` KV cache |
| `kv_token_width`, `paged_kv_capacity`, `kv_page_new`, `paged_kv_new`, `paged_kv_append_token`, `paged_kv_append_seq`, `paged_kv_get_{k,v}`, `paged_kv_materialize_{k,v}`, `paged_kv_reset` | `paged_kv_cache` | Zero-copy `O(1)` page lookups, in-place single-token/prefill appends, and reset |
| `TransformerError`, `TransformerConfig`, `TransformerWeights`, `TransformerStepResult` | `transformer_block` | GQA Transformer config, flat weight buffers, and paged step output |
| `transformer_config_new`, `transformer_weights_valid`, `gqa_attention`, `gqa_paged_attention`, `transformer_block_forward_raw`, `transformer_block_forward`, `transformer_block_forward_paged` | `transformer_block` | Pre-RMSNorm GQA + RoPE + SwiGLU forward pass (contiguous and paged KV-cache) |

### 2.3 Functional ML (`jax`), Histogram GBDT (`xgboost_hist`) & Classical ML (`sklearn`)

| Type / Function | Module | Signature / Purpose |
|---|---|---|
| `vmap`, `vmap_batch`, `vmap2`, `scan`, `tree_map`, `tree_map2`, `tree_reduce` | `jax` | Batch vectorization, sequential carry scan, and 2-level pytree combinators |
| `value_and_grad_fd`, `grad_fd`, `scalar_poly_energy`, `scalar_poly_energy_grad` | `jax` | Central finite-difference gradients and native compile-time `grad(...)` example |
| `BallisticState`, `ode_euler_ballistic`, `ode_rk4_ballistic` | `jax` | Compile-time SI-unit-checked (`m`, `m/s`, `m/s^2`, `s`) Euler & RK4 integrators |
| `HistObjective`, `GradHessOracle`, `ad_oracle_{mse,logistic,huber,poisson}`, `ad_grad_hess_batch` | `xgboost_hist.ad_obj` | Built-in compiler-AD `grad`/`hvp` objectives and arbitrary user oracle adapter |
| `OptF64`, `MonoConstraint`, `SplitParams`, `FeatureHist`, `HistSplit`, `QuantizedMatrix` | `xgboost_hist.kernel` | Native `f64 \| #missing` cells, monotonicity, quantile binning, and tile histograms |
| `quantize_matrix`, `build_hist_range`, `hist_add`, `hist_subtract`, `reduce_hist_tree`, `build_feature_hist_deterministic`, `find_best_hist_split` | `xgboost_hist.kernel` | `O(n)` histogram accumulation, sibling subtraction, and bit-exact `1-core == N-core` reduction |
| `HistConfig`, `HistNode`, `HistTree`, `HistBooster`, `xgb_hist_default_config`, `xgb_hist_fit`, `xgb_hist_fit_with_oracle`, `xgb_hist_predict_raw`, `xgb_hist_predict` | `xgboost_hist` | Histogram GBDT training (built-in or custom AD oracle) and raw/response prediction |
| `SklearnError`, `FlatMatrix`, `SeededRng`, `flat_matrix`, `mat_get`, `mat_set`, `solve_linear_flat`, `argsort_desc_f64` | `sklearn.flat` | Flat row-major matrix, deterministic PRNG, linear solver, and `O(n log n)` argsort |
| `LinearModel`, `LogisticModel`, `ols_fit`, `ridge_fit`, `lasso_fit`, `linear_predict`, `logistic_fit`, `logistic_predict_proba`, `logistic_predict` | `sklearn.linear` | OLS, Ridge, coordinate-descent Lasso, and L2-regularized Logistic Regression |
| `DecisionTree`, `dt_classifier_fit`, `dt_regressor_fit`, `dt_predict_{row,class,reg}`, `RandomForest`, `rf_classifier_fit`, `rf_predict_class` | `sklearn.{trees,forest}` | Flat parallel-array CART classifier/regressor and `seededRandom` Random Forest |
| `PcaModel`, `KMeansModel`, `DbscanResult`, `pca_fit`, `pca_transform`, `kmeans_pp_fit`, `kmeans_predict`, `dbscan_fit` | `sklearn.unsupervised` | Deflated power-iteration PCA, k-Means++, and density-based DBSCAN |
| `ConfusionMatrix`, `StratifiedFolds`, `confusion_matrix_{binary,multiclass}`, `precision_score`, `recall_score`, `f1_score`, `accuracy_score`, `roc_auc_score`, `mse_score`, `r2_score`, `stratified_kfold_split`, `fold_train_test_indices` | `sklearn.metrics_cv` | Classification/regression metrics (`O(n log n)` ROC-AUC) and stratified k-fold CV |
| `stratified_cv_logistic`, `stratified_cv_random_forest`, `pca_fit_transform` | `sklearn_core` | High-level classical ML facade helpers |

---

## 3. Submodule & Contents Map (`src/ml/`)

All `29` `.zed` files in `src/ml/`:

| File | Category | Responsibility |
|---|---|---|
| `src/ml/torch_tensor.zed` | Tensor Core | Dense N-D `Tensor`, broadcasting, matmul, activations, LayerNorm, MSE & cross-entropy losses |
| `src/ml/torch_nn.zed` | Neural Nets | `LinearLayer`, `LayerNormLayer`, `Mlp2`, 2D SDPA, analytic VJP, SGD & AdamW |
| `src/ml/nn_layers/layers.zed` | AD-Direct Layers | Pure forward-only `Linear`, `Conv2D`, `LayerNorm`, `RMSNorm`, `RoPE`, `SDPA`, `TransformerBlock` |
| `src/ml/nn_layers/optim.zed` | Optimizers & Losses | `CosineLR`, momentum/Nesterov `SGD`, `AdamW`, L2 grad clipping, `mse_loss`, `cross_entropy_loss` |
| `src/ml/nn_layers/tests.zed` | Tests | Forward & compiler-AD (`vjp`) parity tests for `nn_layers` |
| `src/ml/llama.zed` | LLM Inference | RMSNorm, RoPE, SwiGLU, stable softmax, causal MHA, greedy/top-k sampling, `llama_layer_step` |
| `src/ml/llama/quant.zed` | Quantization | `Q4_0`/`Q8_0` block quantization, dequantization, and fused GEMV kernels |
| `src/ml/llama/gguf_wire.zed` | GGUF Wire Codec | Internal GGUF v3 types, constants, and low-level string/KV/tensor codecs |
| `src/ml/llama_gguf.zed` | GGUF v3 Codec | Lossless GGUF v3 header encode/decode, lookups, bounds verification, and Llama config parser |
| `src/ml/paged_kv_cache.zed` | KV-Cache | `RC == 1` in-place fixed-page `PagedKvCache` for autoregressive decoding |
| `src/ml/transformer_block.zed` | Transformer | Pre-RMSNorm GQA + RoPE + SwiGLU Transformer block with contiguous & paged KV-cache modes |
| `src/ml/jax.zed` | Functional ML | `vmap`, `vmap_batch`, `vmap2`, `scan`, pytree ops, finite-diff/native `grad`, SI-units ODEs |
| `src/ml/xgboost_hist.zed` | Histogram GBDT | `HistBooster`, `xgb_hist_fit`, `xgb_hist_fit_with_oracle`, `xgb_hist_predict` |
| `src/ml/xgboost_hist/ad_obj.zed` | GBDT AD Objectives | Compiler-AD `grad`/`hvp` oracles for `#mse`, `#binaryLogistic`, `#huber`, `#poisson` |
| `src/ml/xgboost_hist/kernel.zed` | GBDT Kernel | Quantile binning, `O(n)` histograms, sibling subtraction, bit-exact `1-core == N-core` reduction |
| `src/ml/xgboost_hist_bench_pmu.zed` | PMU Benchmarks | Hardware-PMU `1x -> 8x` scaling benchmarks & negative controls for `xgboost_hist` |
| `src/ml/xgboost_hist_test.zed` | Tests | End-to-end AD parity, `#missing`, monotonicity, and `1-core == N-core` tests for `xgboost_hist` |
| `src/ml/sklearn_core.zed` | Classical ML Facade | Unified facade for flat-array `sklearn/*` estimators and stratified CV helpers |
| `src/ml/sklearn/flat.zed` | Flat Matrix Core | `FlatMatrix`, `SeededRng`, `RC == 1` array ops, linear solver, `O(n log n)` argsort |
| `src/ml/sklearn/linear.zed` | Linear Models | Flat-array OLS, Ridge, coordinate-descent Lasso, and L2-regularized Logistic Regression |
| `src/ml/sklearn/trees.zed` | Decision Trees | Flat parallel-array CART classifier (Gini) and regressor (MSE) |
| `src/ml/sklearn/forest.zed` | Ensembles | Deterministic `seededRandom` Random Forest classifier over flat `DecisionTree` |
| `src/ml/sklearn/unsupervised.zed` | Unsupervised ML | Deflated power-iteration PCA, `seededRandom` k-Means++, and DBSCAN |
| `src/ml/sklearn/metrics_cv.zed` | Metrics & CV | Confusion matrices, precision/recall/F1, `O(n log n)` ROC-AUC, MSE, R², stratified k-fold |
| `src/ml/audit_test.zed` | Tests | Comprehensive regression & branch-coverage tests for `llama`, `llama.quant`, and `llama_gguf` |
| `src/ml/tests/jax_tests.zed` | Tests | Unit & coverage tests for `jax.zed` combinators, gradients, and ballistic ODEs |
| `src/ml/tests/sklearn_tests.zed` | Tests | Unit & coverage tests for all `sklearn/*` modules and `sklearn_core.zed` |
| `src/ml/tests/torch_tests.zed` | Tests | Unit & coverage tests for `torch_tensor.zed` and `torch_nn.zed` |
| `src/ml/tests/transformer_tests.zed` | Tests | Unit & coverage tests for `paged_kv_cache.zed` and `transformer_block.zed` |

---

## 4. Running Tests & Benchmarks

From the `libzed` repository root:

```bash
# Type-check all test and benchmark suites in src/ml/
zedc check src/ml/audit_test.zed
zedc check src/ml/nn_layers/tests.zed
zedc check src/ml/xgboost_hist_test.zed
zedc check src/ml/xgboost_hist_bench_pmu.zed
zedc check src/ml/tests/jax_tests.zed
zedc check src/ml/tests/sklearn_tests.zed
zedc check src/ml/tests/torch_tests.zed
zedc check src/ml/tests/transformer_tests.zed

# Run test suites
zedc test --dot-assign src/ml/audit_test.zed
zedc test --dot-assign src/ml/nn_layers/tests.zed
zedc test --dot-assign src/ml/xgboost_hist_test.zed
zedc test --dot-assign src/ml/tests/jax_tests.zed
zedc test --dot-assign src/ml/tests/sklearn_tests.zed
zedc test --dot-assign src/ml/tests/torch_tests.zed
zedc test --dot-assign src/ml/tests/transformer_tests.zed

# Run hardware-PMU 1x -> 8x scaling benchmarks for xgboost_hist
ZED_BENCH_REQUIRE_PMU=1 zedc bench --dot-assign --require-pmu src/ml/xgboost_hist_bench_pmu.zed
```
