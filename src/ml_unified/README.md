# `libzed::ml_unified` — Unified Classical ML, XGBoost & Forward-Only Deep Learning Suite

`libzed::ml_unified` (`src/ml_unified/`) is the unified, pure-Zed machine learning suite inside `libzed` with **zero ambient capabilities (`PortCaps = []`, zero grants in `zed.manifest`)**. Every algorithm is strictly iterative (`<= O(n log n)` where applicable), uses Perceus `RC == 1` in-place buffer reuse, and differentiates smooth objectives and neural layers directly through Zed's built-in compiler AD (`grad`, `vjp`, `hvp`) with **zero manual Wengert tapes**:

1. **Classical ML & Pipelines (`sklearn/{linear,unsuper,gmm_knn,tree,forest,prep}`):** OLS, Ridge, Lasso, ElasticNet, compiler-AD `LogisticRegression`, PCA, `seededRandom` k-Means++, DBSCAN, diagonal-EM Gaussian Mixture Models (`GMM`), k-NN classifier/regressor, CART Decision Trees (`#gini`, `#entropy`, `#mse`), Random Forest classifier/regressor, scalers, `OneHotEncoder`, stratified k-fold CV, and composable `LinearPipeline`/`LogisticPipeline`.
2. **Gradient-Boosted Decision Trees (`xgboost/{ad_obj,hist,booster,multiclass}`):** Exact (`#exact`) and quantile-binned histogram (`#hist`) Newton GBDTs with compiler-native `grad`/`hvp` objectives (`#mse`, `#binaryLogistic`, `#huber`, `#poisson`, `#multiSoftmax`), native `#missing` optimal routing (`OptF64 = f64 | #missing`), L1/L2/`gamma` regularization, monotonic constraints, and multiclass softmax boosting.
3. **Pure Forward-Only Deep Learning (`nn/{layers,optim}`):** `LinearLayer`, `LayerNormLayer`, `RmsNormLayer`, two-layer SiLU `MlpNet`, Scaled Dot-Product Attention (`sdpa_forward`), `SGD` with momentum, decoupled `AdamW`, and `CosineLR` trained directly via built-in compiler `vjp`/`grad`.
4. **Shared Numerics, Metrics & Facade (`common`, `metrics`, `facade`):** Deterministic Lehmer PRNG, `O(n log n)` merge sort/argsort, partial-pivoting linear solver, classification/regression metrics (`ConfusionMatrix`, `accuracy`, `precision`, `recall`, `f1_score`, tie-aware `O(n log n)` `roc_auc`, `mse`, `rmse`, `r2_score`, `log_loss`), and high-level facade helpers.

---

## 1. Quick Start & Idiomatic Usage Examples

### Example 1: Composable Scaling + AD Logistic Pipeline & Metrics (`sklearn.prep`, `metrics`)

```zed
PortCaps = [];

import src.ml_unified.metrics.{accuracy, roc_auc};
import src.ml_unified.sklearn.prep.{
    pipeline_fit_logistic,
    pipeline_predict_logistic,
    pipeline_predict_proba,
};

example_logistic_pipeline() -> (f64, f64) | #emptyInput | #badShape | #badParam | #singleClass {
    x = [
        [-2.0, -1.5],
        [-1.0, -0.8],
        [1.2, 0.9],
        [2.5, 1.8],
    ];
    y = [0, 0, 1, 1];
    match pipeline_fit_logistic(#standard, x, y, 0.05, 0.25, 40) {
        #emptyInput -> #emptyInput,
        #badShape -> #badShape,
        #badParam -> #badParam,
        pipe -> {
            preds = pipeline_predict_logistic(pipe, x, 0.5);
            probs = pipeline_predict_proba(pipe, x);
            match accuracy(y, preds) {
                #emptyInput -> #emptyInput,
                #badShape -> #badShape,
                acc -> match roc_auc(y, probs) {
                    #emptyInput -> #emptyInput,
                    #badShape -> #badShape,
                    #singleClass -> #singleClass,
                    auc -> (acc, auc),
                },
            }
        },
    }
}
```

### Example 2: `#hist` XGBoost with `#missing` Routing & Monotonic Constraints (`xgboost`)

```zed
PortCaps = [];

import src.ml_unified.xgboost.booster.{xgb_default_config, xgb_fit, xgb_predict};
import src.ml_unified.xgboost.hist.{OptF64};

example_xgb_monotone() -> [f64] | #emptyInput | #badShape | #badParam {
    x: [[OptF64]] = [
        [0.0, 1.0],
        [1.0, #missing],
        [2.0, 0.5],
        [3.0, 1.5],
    ];
    y = [1.0, 2.5, 4.0, 5.5];
    cfg = xgb_default_config(#mse, #hist) with {
        n_estimators = 10,
        max_depth = 2,
        mono_constraints = [#increasing, #none],
    };
    match xgb_fit(cfg, x, y) {
        #emptyInput -> #emptyInput,
        #badShape -> #badShape,
        #badParam -> #badParam,
        booster -> xgb_predict(booster, x),
    }
}
```

### Example 3: Forward-Only `MlpNet` Training via Compiler `vjp` + `AdamW` + `CosineLR` (`facade`, `nn`)

```zed
PortCaps = [];

import src.ml_unified.facade.{ml_eval_mlp_binary_acc, ml_quick_ols_r2, ml_train_mlp_cosine};

example_unified_facade() -> (f64, f64) | #emptyInput | #badShape | #singular {
    xs = [[0.0, 0.0], [0.0, 1.0], [1.0, 0.0], [1.0, 1.0]];
    ys = [[0.0], [1.0], [1.0], [1.0]];
    y_bin = [0, 1, 1, 1];
    (_, _, net) = ml_train_mlp_cosine(2, 4, 1, xs, ys, 0.08, 0.005, 30, 7);
    match ml_eval_mlp_binary_acc(net, xs, y_bin) {
        #emptyInput -> #emptyInput,
        #badShape -> #badShape,
        acc -> match ml_quick_ols_r2([[1.0], [2.0], [3.0], [4.0]], [3.0, 5.0, 7.0, 9.0]) {
            #emptyInput -> #emptyInput,
            #badShape -> #badShape,
            #singular -> #singular,
            r2 -> (acc, r2),
        },
    }
}
```

---

## 2. Public API Reference

### 2.1 Classical ML (`sklearn.*`)

| Type / Function | Module | Signature / Purpose |
|---|---|---|
| `LinearModel`, `LogisticModel` | `sklearn.linear` | Fitted linear and logistic regression parameter structs |
| `ols_fit`, `ridge_fit`, `elastic_net_fit`, `lasso_fit`, `linear_predict` | `sklearn.linear` | Normal-equation OLS/Ridge and coordinate-descent ElasticNet/Lasso |
| `logistic_loss_obj`, `logistic_grad_step`, `logistic_fit`, `logistic_predict_proba`, `logistic_predict` | `sklearn.linear` | Compiler-AD `grad(...)` L2-regularized binary Logistic Regression |
| `PcaModel`, `KMeansModel`, `pca_fit`, `pca_transform`, `kmeans_fit`, `kmeans_predict`, `dbscan_fit_predict` | `sklearn.unsuper` | Deflated power-iteration PCA, `seededRandom` k-Means++, iterative BFS DBSCAN |
| `GmmModel`, `KnnClassifier`, `KnnRegressor`, `gmm_fit`, `gmm_predict_proba`, `gmm_predict`, `knn_fit_{classifier,regressor}`, `knn_predict_{class,reg}` | `sklearn.gmm_knn` | Diagonal-EM Gaussian Mixture Model and exact `O(n log n)` k-NN |
| `SplitCriterion`, `CartNode`, `DecisionTree`, `cart_fit_{classifier,regressor}`, `cart_traverse_leaf`, `cart_predict_{class,reg}` | `sklearn.tree` | Iterative flat-arena CART trees (`#gini`, `#entropy`, `#mse`) |
| `RandomForest`, `rf_fit_{classifier,regressor}`, `rf_predict_{class,reg}` | `sklearn.forest` | Deterministic bagged Random Forest classifier and regressor |
| `ScalerKind`, `StandardScaler`, `MinMaxScaler`, `OneHotEncoder`, `FoldSplit`, `LinearPipeline`, `LogisticPipeline` | `sklearn.prep` | Preprocessing, encoding, CV split, and end-to-end pipeline structs |
| `standard_scaler_{fit,transform,fit_transform}`, `minmax_scaler_{fit,transform}`, `onehot_{fit,transform}`, `stratified_kfold_split`, `pipeline_fit_{linear,logistic}`, `pipeline_predict_{linear,proba,logistic}` | `sklearn.prep` | Column scalers, one-hot encoding, stratified k-fold CV, and pipelines |

### 2.2 XGBoost (`xgboost.*`)

| Type / Function | Module | Signature / Purpose |
|---|---|---|
| `XgbObjective`, `loss_{mse,binary_logistic,huber,poisson}`, `xgb_ad_grad_hess_{scalar,batch}`, `softmax_row`, `xgb_softmax_grad_hess` | `xgboost.ad_obj` | Compiler-AD `grad`/`hvp` scalar and batch `(g_i, h_i)` objectives (`#mse`, `#binaryLogistic`, `#huber`, `#poisson`, `#multiSoftmax`) |
| `OptF64`, `MonoConstraint`, `SplitMethod`, `FeatureHist`, `XgbSplit` | `xgboost.hist` | `f64 \| #missing`, `#none \| #increasing \| #decreasing`, `#exact \| #hist`, histogram structs |
| `xgb_leaf_weight`, `xgb_leaf_score`, `build_quantile_bins`, `find_bin`, `build_feature_hist`, `xgb_find_best_split`, `dense_to_opt` | `xgboost.hist` | Newton L1/L2 leaf weights/scores, quantile binning, `O(n)` histograms, and split finder |
| `XgbConfig`, `XgbNode`, `XgbTree`, `XgbBooster`, `xgb_default_config`, `xgb_fit`, `xgb_predict_raw`, `xgb_predict` | `xgboost.booster` | Single-output `#exact`/`#hist` GBDT training and raw/response prediction |
| `XgbMultiBooster`, `xgb_fit_multiclass`, `xgb_predict_multiclass_proba`, `xgb_predict_multiclass` | `xgboost.multiclass` | Multiclass softmax GBDT booster, probability distributions, and argmax class prediction |

### 2.3 Deep Learning (`nn.*`), Shared Utilities (`common`), Metrics (`metrics`) & Facade (`facade`)

| Type / Function | Module | Signature / Purpose |
|---|---|---|
| `LinearLayer`, `LayerNormLayer`, `RmsNormLayer`, `MlpNet` | `nn.layers` | Pure forward-only neural layer structs |
| `silu`, `linear_{init,forward,forward_batch}`, `layernorm_{init,forward}`, `rmsnorm_{init,forward}`, `mlp_{init,forward}`, `linear_mse_loss`, `mlp_mse_loss`, `sdpa_forward` | `nn.layers` | Xavier init, forward layers, AD-ready MSE losses, and 2D causal/bidirectional SDPA |
| `SgdState`, `AdamWState`, `MlpAdamWState`, `MlpSgdState`, `sgd_{init,step}`, `adamw_{init,step}`, `cosine_lr` | `nn.optim` | Functional SGD+momentum, bias-corrected decoupled AdamW, and cosine annealing |
| `mlp_train_step_{adamw,sgd}`, `linear_train_step_grad`, `mlp_train_cosine`, `mlp_eval_binary_acc` | `nn.optim` | Compiler-AD (`vjp`/`grad`) training steps and cosine training loop |
| `Rng`, `seeded_rng`, `rng_next_{u31,f64,range}`, `rng_shuffle_indices`, `argsort_f64`, `sort_f64`, `solve_linear`, `validate_matrix`, `sigmoid` | `common` | Deterministic PRNG, `O(n log n)` sorting, Gaussian elimination solver, and safe array helpers |
| `ConfusionMatrix`, `confusion_matrix`, `accuracy`, `precision`, `recall`, `f1_score`, `roc_auc`, `mse`, `rmse`, `r2_score`, `log_loss` | `metrics` | Classification & regression evaluation metrics |
| `ml_quick_ols_r2`, `ml_quick_xgb_mse`, `ml_train_mlp_cosine`, `ml_eval_mlp_binary_acc`, `ml_facade_check` | `facade` | End-to-end convenience helpers across `sklearn`, `xgboost`, and `nn` |

---

## 3. Submodule & Contents Map (`src/ml_unified/`)

All `23` `.zed` files in `src/ml_unified/`:

| File | Category | Responsibility |
|---|---|---|
| `src/ml_unified/common.zed` | Shared Core | Numeric helpers, `RC == 1` array ops, Lehmer `Rng`, `O(n log n)` sort/argsort, `solve_linear` |
| `src/ml_unified/metrics.zed` | Metrics | `ConfusionMatrix`, `accuracy`, `precision`, `recall`, `f1_score`, `roc_auc`, `mse`, `rmse`, `r2_score`, `log_loss` |
| `src/ml_unified/facade.zed` | Unified Facade | High-level integration helpers spanning `sklearn`, `xgboost`, `nn`, and `metrics` |
| `src/ml_unified/sklearn/linear.zed` | Linear / GLM | OLS, Ridge, Lasso, ElasticNet, and compiler-AD `LogisticRegression` |
| `src/ml_unified/sklearn/unsuper.zed` | Unsupervised | Deflated power-iteration PCA, `seededRandom` k-Means++, iterative BFS DBSCAN |
| `src/ml_unified/sklearn/gmm_knn.zed` | Generative & Instance | Diagonal-EM Gaussian Mixture Model (`GMM`) and exact k-NN classifier/regressor |
| `src/ml_unified/sklearn/tree.zed` | Decision Trees | Iterative flat-arena CART classifier (`#gini`/`#entropy`) and regressor (`#mse`) |
| `src/ml_unified/sklearn/forest.zed` | Ensembles | Bagged `seededRandom` Random Forest classifier and regressor |
| `src/ml_unified/sklearn/prep.zed` | Prep & Pipelines | `StandardScaler`, `MinMaxScaler`, `OneHotEncoder`, stratified k-fold CV, `LinearPipeline`/`LogisticPipeline` |
| `src/ml_unified/xgboost/ad_obj.zed` | XGBoost AD | Built-in `grad`/`hvp` objectives (`#mse`, `#binaryLogistic`, `#huber`, `#poisson`, `#multiSoftmax`) |
| `src/ml_unified/xgboost/hist.zed` | XGBoost Split Engine | `OptF64` (`#missing`), quantile binning, `O(n)` histograms, L1/L2/`gamma` gain, monotonic constraints |
| `src/ml_unified/xgboost/booster.zed` | XGBoost Booster | Single-output `#exact`/`#hist` `XgbBooster` training and raw/response prediction |
| `src/ml_unified/xgboost/multiclass.zed` | XGBoost Multiclass | Multiclass softmax `XgbMultiBooster` training, probability & argmax prediction |
| `src/ml_unified/nn/layers.zed` | Deep Learning Layers | Forward-only `LinearLayer`, `LayerNormLayer`, `RmsNormLayer`, `MlpNet`, `sdpa_forward` |
| `src/ml_unified/nn/optim.zed` | Deep Learning Optim | `SGD`, `AdamW`, `CosineLR`, and compiler-AD `vjp`/`grad` training loops |
| `src/ml_unified/parity_driver.zed` | Parity Driver | 4-way differential parity driver for `sklearn` + `xgboost` (`live_objects() == 0`) |
| `src/ml_unified/parity_nn_driver.zed` | Parity Driver | 4-way differential parity driver for AD `LogisticRegression` + `nn` (`live_objects() == 0`) |
| `src/ml_unified/bench_pmu.zed` | PMU Benchmarks | Hardware-PMU `1x -> 8x` scaling benchmarks (`O(1)`, `O(log n)`, `O(n)`) & negative controls |
| `src/ml_unified/test_sklearn.zed` | Tests | End-to-end test suite for `sklearn/*` and `metrics.zed` |
| `src/ml_unified/test_xgb_nn.zed` | Tests | End-to-end test suite for `xgboost/*`, `nn/*`, and `facade.zed` |
| `src/ml_unified/tests/drivers_mod_cov_tests.zed` | Coverage Tests | Coverage-sealing tests for `bench_pmu`, `facade`, parity drivers, `common`, and `metrics` |
| `src/ml_unified/tests/sklearn_cov_tests.zed` | Coverage Tests | Coverage-sealing edge-case tests for all 6 `sklearn/*` modules |
| `src/ml_unified/tests/xgb_nn_cov_tests.zed` | Coverage Tests | Coverage-sealing edge-case tests for `nn/*` and `xgboost/*` |

---

## 4. Running Tests, Parity Drivers & Benchmarks

From the `libzed` repository root:

```bash
# Type-check all tests, parity drivers, and benchmarks in src/ml_unified/
zedc check src/ml_unified/test_sklearn.zed
zedc check src/ml_unified/test_xgb_nn.zed
zedc check src/ml_unified/parity_driver.zed
zedc check src/ml_unified/parity_nn_driver.zed
zedc check src/ml_unified/bench_pmu.zed
zedc check src/ml_unified/tests/drivers_mod_cov_tests.zed
zedc check src/ml_unified/tests/sklearn_cov_tests.zed
zedc check src/ml_unified/tests/xgb_nn_cov_tests.zed

# Run unit and coverage test suites
zedc test --dot-assign src/ml_unified/test_sklearn.zed
zedc test --dot-assign src/ml_unified/test_xgb_nn.zed
zedc test --dot-assign src/ml_unified/tests/drivers_mod_cov_tests.zed
zedc test --dot-assign src/ml_unified/tests/sklearn_cov_tests.zed
zedc test --dot-assign src/ml_unified/tests/xgb_nn_cov_tests.zed

# Run standalone 4-way differential parity drivers
zedc run src/ml_unified/parity_driver.zed
zedc run src/ml_unified/parity_nn_driver.zed

# Run hardware-PMU 1x -> 8x scaling benchmarks
ZED_BENCH_REQUIRE_PMU=1 zedc bench --dot-assign --require-pmu src/ml_unified/bench_pmu.zed
```
