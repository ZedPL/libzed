# `libzed::bench_charts` — Automated Benchmark Ingestion, Statistics, SVG Charts & GFM Reports

`bench_charts` is a pure-Zed, zero-dependency benchmark analytics and visualization package inside
`libzed` (`src/bench_charts/`). It requires **zero ambient capabilities (`PortCaps = []`)** and
dogfoods `libzed.dataframe`, `libzed.charting` v2, and `libzed.sys.pmu` to turn raw CSV or JSON
benchmark runs into fail-closed statistical summaries, publication-grade SVG 1.1 charts, and
pipe-escaped GitHub-Flavored Markdown (GFM) reports.

Key design invariants:

1. **Fail-closed benchmark ingestion (`load_bench_csv`, `load_bench_json`, `parse_bench_json_records`):**
   Rejects malformed rows (`#malformedRow`), missing required metrics (`#missingMetric`), and
   `NaN`/`+/-Inf`/non-positive timings (`#nonPositiveTiming`) before any statistics or charts are
   produced.
2. **Exact scaling & summary math (`loader.zed`):** Computes relative-to-C ratios, `O(1)`
   zero-allocation parallel speedup and efficiency (`scalar_speedup_o1`, `scalar_efficiency_o1`),
   geometric means, median/IQR/p95 summaries, and `1..16`-core scaling curves.
3. **Publication-grade v2 SVG charts with fail-closed beauty audits (`charts.zed`):** Builds 4
   benchmark plot families (`speedup_bars`, `multicore_scaling`, `size_vs_speed`, `language_heatmap`)
   plus uniform legend panels atop `libzed.charting` v2 and enforces `>= 11.5px` typography,
   canvas bounds, and `>= 1.5px` text padding via `audit_bench_scene`.
4. **XSS-safe, column-balanced GFM tables (`report_md.zed`):** Escapes backslashes, pipes, and
   HTML special characters (`escape_gfm_cell`), sanitizes image URLs, bolds suite winners, appends
   geometric-mean summary rows, and verifies column-count integrity (`verify_gfm_table_balance`).

---

## 1. Quick Start — Load CSV Benchmarks & Compute Summary Statistics

```zed
PortCaps = [];

import src.bench_charts.loader.{
    BenchRecord,
    compute_summary_stats,
    load_bench_csv,
    relative_to_c_ratio,
};

example_load_and_summarize() -> bool {
    csv = "benchmark,language,wall_ms,retired_instructions,peak_rss_kb,stripped_elf_bytes,core_count\n"
        ++ "fft,C,12.5,4000000,2048,65536,1\n"
        ++ "fft,Zed,11.0,3600000,2048,98304,1\n";
    match load_bench_csv(csv) {
        #malformedRow -> false,
        #missingMetric -> false,
        #nonPositiveTiming -> false,
        recs -> if recs.len < 2 { false } else {
            r0 = recs[0];
            r1 = recs[1];
            ratio_ok = match relative_to_c_ratio(r0.wall_ms, r1.wall_ms) {
                #nonPositiveTiming -> false,
                ratio -> ratio > 1.0,
            };
            stats_ok = match compute_summary_stats([r0.wall_ms, r1.wall_ms]) {
                #nonPositiveTiming -> false,
                st -> st.count == 2 && st.geomean > 0.0 && st.median > 0.0,
            };
            recs.len == 2 && ratio_ok && stats_ok
        },
    }
}
```

---

## 2. Build, Audit & Render v2 SVG Benchmark Charts

```zed
PortCaps = [];

import src.bench_charts.charts.{
    audit_bench_legend_swatches,
    audit_bench_scene,
    build_multicore_scaling_scene,
    build_speedup_bars_scene,
    is_valid_svg_document,
    render_scene_svg,
};

example_build_and_audit_charts() -> bool {
    bars_scene = build_speedup_bars_scene(
        ["C", "Zed", "Rust"],
        [[1.0, 1.0], [1.14, 1.12], [1.05, 1.08]],
        "Suite Speedup vs C Baseline",
        "Higher is faster",
    );
    bars_audit = audit_bench_scene(bars_scene);
    bars_svg = render_scene_svg(bars_scene);

    scale_scene = build_multicore_scaling_scene(
        [1.0, 2.0, 4.0, 8.0, 1.0, 2.0, 4.0, 8.0],
        [1.0, 1.9, 3.6, 6.8, 1.0, 1.8, 3.3, 6.1],
        ["Zed", "Zed", "Zed", "Zed", "C", "C", "C", "C"],
        "Multi-Core Scaling",
        "Speedup across 1-8 cores",
    );
    scale_audit = audit_bench_scene(scale_scene);

    bars_audit.ok
        && scale_audit.ok
        && audit_bench_legend_swatches(scale_scene)
        && is_valid_svg_document(bars_svg)
}
```

---

## 3. Generate Pipe-Escaped GFM Benchmark Reports

```zed
PortCaps = [];

import src.bench_charts.report_md.{
    BenchTableRow,
    render_benchmark_report_md,
    render_gfm_benchmark_table,
    verify_gfm_table_balance,
};

example_gfm_report() -> bool {
    rows = [
        BenchTableRow(
            benchmark: "fft_1024",
            language: "C",
            wall_ms: 12.5,
            rel_to_c: 1.0,
            elf_kib: 64.0,
            peak_rss_kb: 2048,
        ),
        BenchTableRow(
            benchmark: "fft_1024",
            language: "Zed",
            wall_ms: 11.0,
            rel_to_c: 1.14,
            elf_kib: 96.0,
            peak_rss_kb: 2048,
        ),
    ];
    table = render_gfm_benchmark_table(rows);
    report = render_benchmark_report_md(
        "DSP Benchmark Report",
        rows,
        ["charts/speedup.svg"],
        ["Speedup vs C"],
    );
    verify_gfm_table_balance(table, 6) && report.len > table.len
}
```

---

## 4. Public API Reference

### Loader & Statistics (`src/bench_charts/loader.zed`, `src/bench_charts/json_records.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `LoadError` / `JsonLoadError` | `#malformedRow \| #missingMetric \| #nonPositiveTiming` | Fail-closed ingestion error union |
| `BenchRecord` / `JsonBenchRow` | `{ benchmark, language: Utf8String, wall_ms: f64, retired_instructions, peak_rss_kb, stripped_elf_bytes, core_count: int }` | Normalized benchmark measurement row |
| `SummaryStats` | `struct SummaryStats { count: int, geomean: f64, median: f64, iqr: f64, p95: f64 }` | Distribution summary across positive timings |
| `ScalingPoint` | `struct ScalingPoint { cores: int, wall_ms: f64, speedup: f64, efficiency: f64 }` | One point along a multi-core scaling curve |
| `is_pos_finite` | `(v: f64) -> bool` | Checks `v > 0.0` and finite (rejects `NaN` and `+/-Inf`) |
| `load_bench_dataframe` | `(df: DataFrame) -> [BenchRecord] \| LoadError` | Extracts and validates benchmark records from a `DataFrame` |
| `load_bench_csv` | `(csv_text: Utf8String) -> [BenchRecord] \| LoadError` | Parses CSV benchmark data via `libzed.dataframe.codec_csv` |
| `load_bench_json` | `(json_text: Utf8String) -> [BenchRecord] \| LoadError` | Parses JSON array of benchmark records with fail-closed validation |
| `parse_bench_json_records` | `(json_text: Utf8String) -> [JsonBenchRow] \| JsonLoadError` | Direct zero-DataFrame linear-pass JSON records parser |
| `relative_to_c_ratio` | `(c_wall_ms: f64, target_wall_ms: f64) -> f64 \| #nonPositiveTiming` | Computes `c_wall_ms / target_wall_ms` speedup ratio |
| `scalar_speedup_o1` / `scalar_efficiency_o1` | `(t1_ms, tp_ms) -> f64` / `(t1_ms, tp_ms, cores: int[1..]) -> f64` | Zero-allocation `O(1)` parallel speedup and efficiency |
| `scalar_speedup_efficiency_o1` | `(t1_ms: f64, tp_ms: f64, cores: int[1..]) -> (f64, f64) \| #nonPositiveTiming` | Validated `O(1)` `(speedup, efficiency)` pair |
| `geometric_mean` | `(values: [f64]) -> f64 \| #nonPositiveTiming` | Log-space geometric mean over positive finite values |
| `compute_summary_stats` | `(values: [f64]) -> SummaryStats \| #nonPositiveTiming` | Computes count, geomean, median, IQR, and p95 |
| `compute_scaling_curve` | `(records: [BenchRecord], benchmark: Utf8String, language: Utf8String) -> [ScalingPoint] \| LoadError` | Builds sorted multi-core scaling points relative to 1-core baseline |

### SVG Chart Builders & Audit Gates (`src/bench_charts/charts.zed`)

| Function | Signature | Purpose |
|---|---|---|
| `bench_plot_config` | `(title, x_label, y_label, subtitle = "", min_width = 760.0, min_height = 460.0) -> PlotConfig` | Builds v2 editorial `PlotConfig` with auto-margins and headline width safety |
| `build_speedup_bars_scene` | `(languages: [Utf8String], speedup_groups: [[f64]], title: Utf8String, subtitle = ...) -> Scene2D` | Grouped speedup barplot with aligned `1.0x C` reference line |
| `build_multicore_scaling_scene` | `(cores: [f64], speedups: [f64], series_labels: [Utf8String], title: Utf8String, subtitle = ...) -> Scene2D` | Multi-core scaling curves with uniform header legend and ideal linear guide |
| `build_size_vs_speed_scene` | `(elf_kib: [f64], wall_ms: [f64], languages: [Utf8String], title: Utf8String, subtitle = ...) -> Scene2D` | Stripped ELF size (KiB) vs wall time (ms) Pareto scatterplot |
| `build_language_heatmap_scene` | `(benchmarks: [Utf8String], languages: [Utf8String], norm_matrix: [[f64]], title: Utf8String, subtitle = ...) -> Scene2D` | Normalized Viridis benchmark-by-language performance heatmap |
| `build_bench_legend_panel_scene` | `(title: Utf8String, subtitle: Utf8String, labels: [Utf8String]) -> Scene2D` | Standalone uniform-swatch legend panel scene |
| `render_scene_svg` | `(scene: Scene2D) -> Utf8String` | Renders any `Scene2D` to XML-safe SVG 1.1 with `tabular-nums` CSS |
| `render_{speedup_bars,multicore_scaling,size_vs_speed,language_heatmap}_svg` | Single-call convenience wrappers returning SVG 1.1 `Utf8String` | One-step chart generation for each of the 4 benchmark chart families |
| `audit_bench_scene` | `(scene: Scene2D) -> SceneAudit` | Fail-closed beauty audit (`min_font >= 11.5px`, `0` OOB, `>= 1.5px` text padding) |
| `audit_bench_legend_swatches` / `audit_bench_legend` | `(scene: Scene2D) -> bool` / `(labels: [Utf8String], max_width = ...) -> bool` | Verifies `14px x 14px (rx=3px)` swatch geometry and uniform legend cell widths |
| `decollide_bench_labels` | `(targets, heights: [f64], min_gap, lo, hi: f64) -> [f64]` | 1D PAV de-collision for benchmark annotations |
| `is_valid_svg_document` | `(svg: Utf8String) -> bool` | Structural SVG 1.1 validity & well-formedness check |

### GFM Markdown Report Generator (`src/bench_charts/report_md.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `BenchTableRow` | `struct BenchTableRow { benchmark, language: Utf8String, wall_ms, rel_to_c, elf_kib: f64, peak_rss_kb: int }` | One row of a benchmark comparison table |
| `escape_gfm_cell` | `(text: Utf8String) -> Utf8String` | Escapes backslashes, pipes, and HTML tags for safe GFM cells |
| `count_unescaped_pipes` | `(line: Utf8String) -> int` | Counts unescaped `\|` delimiters in a Markdown table row |
| `render_gfm_benchmark_table` | `(rows: [BenchTableRow]) -> Utf8String` | Renders a 6-column GFM table with bolded winners and geometric-mean summary row |
| `render_benchmark_report_md` | `(title: Utf8String, rows: [BenchTableRow], chart_paths: [Utf8String], chart_alts: [Utf8String]) -> Utf8String` | Renders a complete Markdown report embedding sanitized chart links and GFM table |
| `verify_gfm_table_balance` | `(md_table: Utf8String, expected_cols: int[1..]) -> bool` | Verifies every row in `md_table` has exactly `expected_cols` unescaped columns |

---

## 5. Submodule & Contents Map (`src/bench_charts/`)

| File | Role | Contents |
|---|---|---|
| `src/bench_charts/loader.zed` | Ingestion & Stats | `LoadError`, `BenchRecord`, `SummaryStats`, `ScalingPoint`, CSV/JSON/DataFrame loaders, geomean & scaling math |
| `src/bench_charts/json_records.zed` | Direct JSON Parser | `JsonBenchRow`, `JsonLoadError`, `parse_bench_json_records` linear-pass fail-closed JSON parser |
| `src/bench_charts/charts.zed` | SVG Chart Builders | 4 benchmark chart families, `render_*_svg` wrappers, `audit_bench_scene`, legend audits & `is_valid_svg_document` |
| `src/bench_charts/report_md.zed` | GFM Report Engine | `BenchTableRow`, `escape_gfm_cell`, `render_gfm_benchmark_table`, `render_benchmark_report_md`, `verify_gfm_table_balance` |
| `src/bench_charts/bench_pmu.zed` | PMU Scaling Benches | `bench_alloc_{ingest_geomean,svg_charts,gfm_table}`, `bench_o1_speedup_efficiency`, and PMU negative controls |
| `src/bench_charts/parity_driver.zed` | Differential Parity | 4-way parity driver (`main() -> 1111`) across loader, v2 SVG charts, GFM report, and fail-closed negatives |
| `src/bench_charts/bench_charts_test.zed` | Unit & Stress Tests | CSV/JSON loaders, exact stats, all 4 SVG charts, stress beauty audits, fail-closed negative controls, and GFM escaping |
| `src/bench_charts/tests/bench_charts_cov_tests.zed` | Branch Coverage | Exhaustive branch coverage across `charts`, `json_records`, `loader`, `report_md`, `bench_pmu`, and `parity_driver` |

---

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check all bench_charts modules and test suites
zedc check src/bench_charts/loader.zed
zedc check src/bench_charts/json_records.zed
zedc check src/bench_charts/charts.zed
zedc check src/bench_charts/report_md.zed
zedc check src/bench_charts/bench_charts_test.zed
zedc check src/bench_charts/bench_pmu.zed
zedc check src/bench_charts/parity_driver.zed
zedc check src/bench_charts/tests/bench_charts_cov_tests.zed

# Run unit, coverage, PMU negative-control, and parity suites
zedc test src/bench_charts/bench_charts_test.zed
zedc test src/bench_charts/tests/bench_charts_cov_tests.zed
zedc test src/bench_charts/bench_pmu.zed
zedc run src/bench_charts/parity_driver.zed
```
