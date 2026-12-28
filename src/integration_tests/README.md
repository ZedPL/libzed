# `libzed::integration_tests` — Cross-Package End-to-End Integration, Parity & PMU Verification

`libzed::integration_tests` (`src/integration_tests/`) hosts the pure-Zed cross-package end-to-end integration test suites, 4-way differential parity drivers, and hardware-PMU `1x -> 8x` scaling benchmarks spanning `libzed`'s domain clusters. Every module in this package has **zero ambient capabilities (`PortCaps = []`)** and requires no capability grants in [`zed.manifest`](../../zed.manifest).

Rather than testing isolated modules, `libzed::integration_tests` composes real multi-package pipelines end-to-end across:
- **Data Science & Charting v2:** `math/num` + `dataframe` + `tensor` + `ml_unified` + `charting` (`editorial_palette`, `render_header_band`, `render_uniform_legend`, `decollide_1d`, `lineplot`, `audit_scene`, `render_svg`).
- **Systems, Codec, Proto & HTTP/Net-Server:** `codec/{archive_base,zip,base}` + `proto/json_rpc` + `sys/event_loop/{backpressure,channel,supervision}` + `net_server/{conn,router_static}` + `http_arena_server/endpoints`.
- **Algo, Collections, Robotics & Embedded MCU:** `collections/robin_hood` + `algo/{egraph,fixpoint,peg}` + `copper` (`CopperList`, `SO(3)`/`SE(3)`, Joseph-form EKF, binary `flight_log`) + `arduino/hal` + `embedded_synth/fixed_cordic` + `mcu_emit/{avr8,thumb,rv32,firmware_image}`.
- **Verification, Backlinks, Cluster & Cache/ABI:** `backlink` + `cluster` + `cache_abi` + `fuzz_smt` + `ml_ext/gguf` + `compiler_ext/ctor_ban`.

### Key Design Invariants

- **4-Way Differential Parity:** `parity_driver.zed` and `e2e_parity_driver.zed` produce single deterministic integer checksums that must match bit-for-bit across `--interp`, `--opt off`, `--opt release`, and stripped AOT ELF (`zedc build --strip --no-dwarf`, strictly `< 1 MB`).
- **Fail-Closed Negative Controls:** Charting v2 tests inject overlapping labels and sub-`12.0 px` fonts to verify `audit_scene` rejects them; HTTP/archive tests inject traversal (`..`) and CL+TE smuggling inputs; PMU suites verify `bench_eval_scaling` fails closed on scaling violations.
- **Zero-Allocation Shared Spec Helper:** `suite_spec.zed` provides `suite_checksum_o1(seed: int[0..]) -> int`, a branchless `O(1)` positive 31-bit mixed checksum reused across suites for zero-allocation smoke verification.

---

## 1. Quick Start — Using the Shared Spec Helper & Charting v2 E2E Scene Builder

Reuse `suite_checksum_o1` from `src.integration_tests.suite_spec` or invoke the composed Charting v2 scene builder and audited SVG renderer from `src.integration_tests.e2e_charting_v2_test`.

```zed
import src.charting.audit.{audit_scene};
import src.integration_tests.e2e_charting_v2_test.{
    build_audited_e2e_svg,
    build_e2e_charting_v2_scene,
};
import src.integration_tests.suite_spec.{suite_checksum_o1};

example_integration_smoke() -> bool {
    chk = suite_checksum_o1(42);
    scene = build_e2e_charting_v2_scene();
    aud = audit_scene(scene, 11.5, 1.5);
    svg = build_audited_e2e_svg();

    chk >= 1 && aud.ok && svg.byte_len > 0
}
```

---

## 2. Quick Start — Calling the E2E 4-Way Parity Checksum & PMU Kernels

Invoke `e2e_parity_checksum` directly or run individual cross-package PMU kernels from `src.integration_tests.e2e_pmu_bench` to verify deterministic cross-package execution.

```zed
import src.integration_tests.e2e_parity_driver.{e2e_parity_checksum};
import src.integration_tests.e2e_pmu_bench.{
    bench_alloc_charting_v2_audit,
    bench_alloc_codec_http_zip,
    bench_alloc_robin_hood_mcu,
    bench_o1_e2e_scalar,
};

example_parity_and_pmu_kernels() -> bool {
    checksum = e2e_parity_checksum();
    c_score = bench_alloc_charting_v2_audit(2);
    h_score = bench_alloc_codec_http_zip(2);
    m_score = bench_alloc_robin_hood_mcu(2);
    s_score = bench_o1_e2e_scalar(4);

    checksum > 0 && c_score > 0 && h_score > 0 && m_score > 0 && s_score > 0
}
```

---

## 3. Public API Reference

### Shared Spec, E2E Drivers & Benchmark Entry Points

| Module | Exported Functions | Purpose |
|---|---|---|
| `suite_spec.zed` | `suite_checksum_o1(seed: int[0..]) -> int` | Deterministic branchless `O(1)` positive 31-bit checksum (`>= 1`) |
| `e2e_charting_v2_test.zed` | `build_e2e_charting_v2_scene() -> Scene2D`, `build_audited_e2e_svg() -> Utf8String`, `test_e2e_data_charting_v2_audit_scene() -> bool`, `test_e2e_audit_scene_fail_closed_controls() -> bool`, `main() -> bool` | Builds and audits the `math` -> `tensor` -> `ml_unified` -> `charting` v2 SVG pipeline |
| `parity_driver.zed` | `main() -> int` (plus pipeline helpers `parity_csv_rows`, `parity_tensor_zero_flag`, `parity_ml_pass_flag`, `parity_copper_replay_len`, `parity_uf2_decoded_len`, `parity_cluster_len`, `parity_calm_free_flag`, `parity_cutoff_flag`, `parity_handle_cycle_flag`, `parity_gguf_decode_flag`, `parity_gguf_roundtrip_flag`) | 4-way differential parity driver across Data Science, Robotics/MCU, and Systems/Verification |
| `e2e_parity_driver.zed` | `e2e_parity_checksum() -> int`, `main() -> int` | Compact `< 1 MB` stripped-AOT 4-way parity driver across Data/ML, Systems/Codec/HTTP, and Algo/Collections/MCU |
| `bench_pmu.zed` | `bench_alloc_ds_df_ml_svg(n: int) -> int`, `bench_alloc_backlink_cluster(n: int) -> int`, `bench_alloc_copper_flight_log(n: int) -> int`, `bench_o1_cross_pkg_scalar(n: int) -> int`, `test_pmu_scaling_negative_controls() -> bool` | Baseline cross-package hardware-PMU `1x -> 8x` scaling benchmarks and fail-closed controls |
| `e2e_pmu_bench.zed` | `bench_alloc_charting_v2_audit(n: int) -> int`, `bench_alloc_codec_http_zip(n: int) -> int`, `bench_alloc_robin_hood_mcu(n: int) -> int`, `bench_o1_e2e_scalar(n: int) -> int`, `test_e2e_pmu_negative_controls() -> bool` | Hardened E2E cross-package hardware-PMU `1x -> 8x` scaling benchmarks and fail-closed controls |
| `ds_pipeline_test.zed` | `test_ds_csv_df_tensor_ml_svg_pipeline() -> bool`, `test_ds_bench_pmu_scalar_smoke() -> bool` | `dataframe` -> `tensor` -> `ml_unified` -> `charting` SVG integration suite |
| `robotics_mcu_test.zed` | `test_robotics_copper_ekf_log_cordic_pipeline() -> bool`, `test_robotics_cortex_m_thumb_uf2_budget_pipeline() -> bool`, `test_robo_bench_pmu_scalar_smoke() -> bool` | `copper` + `embedded_synth` + `mcu_emit` Thumb/UF2 integration suite |
| `systems_verify_test.zed` | `test_backlink_to_cluster_calm_pipeline() -> bool`, `test_cache_abi_zedi_lru_handles_pipeline() -> bool`, `test_fuzz_mutator_against_gguf_and_ctor_ban() -> bool`, `test_sysv_bench_pmu_scalar_smoke() -> bool` | `backlink` + `cluster` + `cache_abi` + `fuzz_smt` + `ml_ext/gguf` + `compiler_ext/ctor_ban` suite |
| `e2e_sys_codec_http_test.zed` | `test_e2e_codec_archive_and_json_rpc() -> bool`, `test_e2e_event_loop_backpressure_and_supervision() -> bool`, `test_e2e_http_net_server_and_zip_framing() -> bool`, `test_sys_e2e_pmu_scalar_smoke() -> bool` | `codec` + `proto/json_rpc` + `sys/event_loop` + `net_server` + `http_arena_server` security/framing suite |
| `e2e_algo_collections_mcu_test.zed` | `test_e2e_collections_and_algo_pipeline() -> bool`, `test_e2e_copper_ekf_arduino_and_cordic() -> bool`, `test_e2e_mcu_isa_bounds_and_firmware_images() -> bool`, `test_acm_e2e_pmu_scalar_smoke() -> bool` | `collections/robin_hood` + `algo` + `copper/control_ekf` + `arduino/hal` + `embedded_synth` + `mcu_emit` suite |

---

## 4. Submodule & Contents Map (`src/integration_tests/`)

| File | Role | Description |
|---|---|---|
| `src/integration_tests/suite_spec.zed` | Shared helper | Branchless `O(1)` `suite_checksum_o1` smoke-check helper |
| `src/integration_tests/ds_pipeline_test.zed` | Integration suite | Data Science E2E (`dataframe` -> `tensor` -> `ml_unified` -> `charting`) |
| `src/integration_tests/robotics_mcu_test.zed` | Integration suite | Robotics & MCU E2E (`copper` + `embedded_synth` + `mcu_emit` Thumb/UF2) |
| `src/integration_tests/systems_verify_test.zed` | Integration suite | Systems & Verification E2E (`backlink` + `cluster` + `cache_abi` + `fuzz_smt` + `gguf` + `ctor_ban`) |
| `src/integration_tests/e2e_charting_v2_test.zed` | Integration suite | Charting v2 E2E (`editorial_palette`, `decollide_1d`, `lineplot`, fail-closed `audit_scene`, `render_svg`) |
| `src/integration_tests/e2e_sys_codec_http_test.zed` | Integration suite | Systems/Codec/HTTP E2E (`codec/zip`, `proto/json_rpc`, `sys/event_loop`, `net_server`, `http_arena_server`) |
| `src/integration_tests/e2e_algo_collections_mcu_test.zed` | Integration suite | Algo/Collections/MCU E2E (`robin_hood`, `egraph`/`fixpoint`/`peg`, `control_ekf`, `arduino/hal`, `avr8`/`thumb`/`rv32`) |
| `src/integration_tests/parity_driver.zed` | Parity driver | 4-way differential parity driver covering the 3 baseline integration pipelines |
| `src/integration_tests/e2e_parity_driver.zed` | Parity driver | Compact `< 1 MB` stripped-AOT 4-way parity driver across hardened domain clusters |
| `src/integration_tests/bench_pmu.zed` | PMU benchmark | Hardware-PMU `1x -> 8x` scaling benchmarks for baseline cross-package pipelines |
| `src/integration_tests/e2e_pmu_bench.zed` | PMU benchmark | Hardware-PMU `1x -> 8x` scaling benchmarks for hardened E2E pipelines |
| `src/integration_tests/tests/bench_pmu_tests.zed` | Coverage tests | Unit tests covering `src/integration_tests/bench_pmu.zed` |
| `src/integration_tests/tests/e2e_parity_driver_tests.zed` | Coverage tests | Unit tests covering `src/integration_tests/e2e_parity_driver.zed` |
| `src/integration_tests/tests/e2e_pmu_bench_tests.zed` | Coverage tests | Unit tests covering `src/integration_tests/e2e_pmu_bench.zed` |
| `src/integration_tests/tests/parity_driver_tests.zed` | Coverage tests | Unit tests covering `src/integration_tests/parity_driver.zed` |

---

## 5. Running Tests

From the `libzed` repository root:

```bash
# Type-check cross-package E2E suites and parity drivers
zedc check src/integration_tests/ds_pipeline_test.zed
zedc check src/integration_tests/robotics_mcu_test.zed
zedc check src/integration_tests/systems_verify_test.zed
zedc check src/integration_tests/e2e_charting_v2_test.zed
zedc check src/integration_tests/e2e_sys_codec_http_test.zed
zedc check src/integration_tests/e2e_algo_collections_mcu_test.zed
zedc check src/integration_tests/parity_driver.zed
zedc check src/integration_tests/e2e_parity_driver.zed

# Run E2E integration and driver coverage test suites
zedc test --dot-assign src/integration_tests/ds_pipeline_test.zed
zedc test --dot-assign src/integration_tests/robotics_mcu_test.zed
zedc test --dot-assign src/integration_tests/systems_verify_test.zed
zedc test --dot-assign src/integration_tests/e2e_charting_v2_test.zed
zedc test --dot-assign src/integration_tests/e2e_sys_codec_http_test.zed
zedc test --dot-assign src/integration_tests/e2e_algo_collections_mcu_test.zed
zedc test --dot-assign src/integration_tests/tests/bench_pmu_tests.zed
zedc test --dot-assign src/integration_tests/tests/e2e_parity_driver_tests.zed
zedc test --dot-assign src/integration_tests/tests/e2e_pmu_bench_tests.zed
zedc test --dot-assign src/integration_tests/tests/parity_driver_tests.zed

# Run 4-way differential parity drivers and hardware-PMU scaling benchmarks
zedc run src/integration_tests/parity_driver.zed
zedc run src/integration_tests/e2e_parity_driver.zed
ZED_BENCH_REQUIRE_PMU=1 zedc bench --dot-assign --require-pmu src/integration_tests/bench_pmu.zed
ZED_BENCH_REQUIRE_PMU=1 zedc bench --dot-assign --require-pmu src/integration_tests/e2e_pmu_bench.zed
```
