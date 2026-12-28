# `libzed::charting` — Pure-Zed Publication-Grade 2D & 3D Statistical Charting Engine

`charting` is a pure-Zed, zero-dependency statistical visualization engine inside `libzed`
(`src/charting/`). It requires **zero ambient capabilities (`PortCaps = []`)** and renders
publication-grade, XML-escaped SVG 1.1 charts ("Beautiful by Default, by Construction") from a
renderer-agnostic flat-arena `Scene2D` intermediate representation.

Key design invariants:

1. **Renderer-agnostic `Scene2D` IR (`scene.zed`) & XML-safe SVG 1.1 (`svg.zed`):** All plots
   build immutable `Scene2D` node graphs (`#rect`, `#circle`, `#line`, `#polyline`, `#path`,
   `#text`, `#group`), serialized by `render_svg` with strict XML escaping (`xml_escape`) and
   `tabular-nums` CSS styling.
2. **Fail-closed geometric & typographic beauty gate (`audit.zed`):** `audit_scene` verifies
   typography legibility floors (`>= 12.0px` default), canvas bounds (`0` OOB), and zero
   overlapping padded text bounding boxes in `O(N log N)` sweep-line order; `audit_legend_uniformity`
   and `audit_legend_swatches` enforce uniform legend grid cells and `14px x 14px (rx=3px)` swatches.
3. **Deterministic text metrics & collision-free layout (`metrics.zed`, `layout.zed`, `components.zed`):**
   UTF-8 glyph width estimation (`measure_text_px`), 1D Pool-Adjacent-Violators label de-collision
   (`decollide_1d`), collision-free X-tick planning (`plan_x_ticks`), auto-margins
   (`compute_auto_margins`), and editorial header bands / centered legend strips.
4. **Full statistical, multi-panel & 3D plot coverage:** Relational (`lineplot`, `scatterplot`,
   `relplot`), distributional (`histplot`, `kdeplot`, `ecdfplot`), categorical (`barplot`,
   `boxplot`, `violinplot`, `stripplot`), matrix & regression (`heatmap`, `regplot`), multi-panel
   (`facet_grid_layout`, `pair_grid`), and painter's-algorithm 3D surfaces/wireframes (`Scene3D`
   with `#orthographic` and `#perspective` cameras).

---

## 1. Quick Start — One-Call SVG Plotting & Fail-Closed Beauty Audit

```zed
PortCaps = [];

import src.charting.charting.{
    audit_chart,
    check_legend_swatches,
    lineplot_svg,
    quick_lineplot_svg,
};
import src.charting.plots_rel.{lineplot};
import src.charting.theme.{plot_config_default};

example_lineplot_and_audit() -> bool {
    xs = [1.0, 2.0, 3.0, 4.0, 1.0, 2.0, 3.0, 4.0];
    ys = [10.0, 18.0, 25.0, 31.0, 12.0, 15.0, 21.0, 28.0];
    hues = ["Alpha", "Alpha", "Alpha", "Alpha", "Beta", "Beta", "Beta", "Beta"];

    cfg = plot_config_default(
        title: "Quarterly Throughput",
        x_label: "Quarter",
        y_label: "Ops / sec",
        subtitle: "Editorial palette with auto-margins",
    );

    // Build Scene2D, audit geometry & typography, and emit SVG 1.1
    scene = lineplot(xs, ys, hues, cfg);
    report = audit_chart(scene, 12.0, 2.0);
    svg = lineplot_svg(xs, ys, hues, cfg);
    quick = quick_lineplot_svg([1.0, 2.0, 3.0], [2.0, 4.5, 6.0], "Quick Trend");

    report.ok && check_legend_swatches(scene) && svg.len > 0 && quick.len > 0
}
```

---

## 2. Categorical, Distributional & Matrix Plots

```zed
PortCaps = [];

import src.charting.audit.{audit_scene};
import src.charting.plots_cat.{barplot, boxplot};
import src.charting.plots_dist.{histplot};
import src.charting.plots_matrix.{heatmap, regplot};
import src.charting.svg.{render_svg};
import src.charting.theme.{plot_config_default};

example_statistical_plots() -> bool {
    cats = ["Control", "Variant A", "Variant B"];
    groups = [[10.0, 12.0, 11.5, 10.5], [14.0, 15.5, 13.5, 16.0], [12.5, 13.0, 14.0, 12.0]];

    bar_sc = barplot(cats, groups, plot_config_default(title: "Mean with 95% CI", x_label: "Arm", y_label: "Score", subtitle: ""));
    box_sc = boxplot(cats, groups, plot_config_default(title: "Distribution by Arm", x_label: "Arm", y_label: "Score", subtitle: ""));
    hist_sc = histplot([1.2, 2.0, 2.1, 2.8, 3.3, 3.5, 4.1, 4.9], 4, plot_config_default(title: "Histogram", x_label: "Value", y_label: "Count", subtitle: ""));
    reg_sc = regplot([1.0, 2.0, 3.0, 4.0, 5.0], [2.1, 3.9, 6.2, 8.0, 9.8], plot_config_default(title: "OLS Regression", x_label: "X", y_label: "Y", subtitle: ""));
    heat_sc = heatmap(
        ["R1", "R2"],
        ["C1", "C2"],
        [[0.2, 0.8], [0.9, 0.3]],
        plot_config_default(title: "Viridis Matrix", x_label: "Col", y_label: "Row", subtitle: ""),
    );

    audit_scene(bar_sc, 12.0, 2.0).ok
        && audit_scene(box_sc, 12.0, 2.0).ok
        && audit_scene(hist_sc, 12.0, 2.0).ok
        && audit_scene(reg_sc, 12.0, 2.0).ok
        && audit_scene(heat_sc, 12.0, 2.0).ok
        && render_svg(heat_sc).len > 0
}
```

---

## 3. Multi-Panel `FacetGrid`, `PairGrid` & 3D Surface Projection (`Scene3D`)

```zed
PortCaps = [];

import src.charting.audit.{audit_scene};
import src.charting.facet_scene3d.{
    facet_grid_config_default,
    facet_grid_layout,
    pair_grid_default,
    pair_grid_scene,
    scene3d_surface,
};
import src.charting.plots_dist.{ecdfplot, kdeplot};
import src.charting.scene3d_geom.{camera_ortho, camera_valid};
import src.charting.svg.{render_svg};
import src.charting.theme.{plot_config_default};

example_facet_pair_and_3d() -> bool {
    // 1. Multi-panel FacetGrid
    p1 = kdeplot([1.0, 1.5, 2.0, 2.2, 3.0, 3.5], 24, plot_config_default(title: "KDE", x_label: "X", y_label: "Density", subtitle: ""));
    p2 = ecdfplot([1.0, 1.5, 2.0, 2.2, 3.0, 3.5], plot_config_default(title: "ECDF", x_label: "X", y_label: "F(x)", subtitle: ""));
    fg = facet_grid_layout([p1, p2], facet_grid_config_default(2, "Distribution Facets", "KDE & ECDF"));

    // 2. D x D PairGrid scatter matrix with diagonal histograms
    pg = pair_grid_scene(
        [[1.0, 2.0, 3.0, 4.0], [2.0, 3.5, 5.0, 6.2]],
        ["Latency", "Throughput"],
        ["A", "A", "B", "B"],
        pair_grid_default("Pairwise Matrix", "Okabe-Ito hues"),
    );

    // 3. 3D Viridis surface projected onto Scene2D with orthographic camera
    cam = camera_ortho(35.0, 25.0);
    s3_sc = scene3d_surface(
        [0.0, 1.0, 2.0],
        [0.0, 1.0, 2.0],
        [[0.0, 0.5, 1.0], [0.5, 1.2, 0.8], [1.0, 0.8, 0.2]],
        cam,
        plot_config_default(title: "3D Surface", x_label: "X", y_label: "Y", subtitle: ""),
    );

    camera_valid(cam)
        && audit_scene(fg, 12.0, 2.0).ok
        && audit_scene(pg, 12.0, 2.0).ok
        && audit_scene(s3_sc, 12.0, 2.0).ok
        && render_svg(s3_sc).len > 0
}
```

---

## 4. Public API Reference

### Unified Facade (`src/charting/charting.zed`)

| Function | Purpose |
|---|---|
| `lineplot_svg`, `scatterplot_svg`, `relplot_svg`, `quick_lineplot_svg` | One-call relational SVG 1.1 renderers |
| `histplot_svg`, `kdeplot_svg`, `ecdfplot_svg` | One-call distributional SVG 1.1 renderers |
| `barplot_svg`, `boxplot_svg`, `violinplot_svg`, `stripplot_svg` | One-call categorical SVG 1.1 renderers |
| `heatmap_svg`, `regplot_svg`, `facet_grid_svg` | One-call matrix, OLS regression, and facet-grid SVG 1.1 renderers |
| `chart_facet_grid_svg`, `chart_pair_grid_svg` | Phase 2 `FacetGridConfig` and `PairGridConfig` SVG 1.1 renderers |
| `chart_scene3d_wireframe_svg`, `chart_scene3d_surface_svg` | 3D wireframe and Viridis-shaded surface SVG 1.1 renderers |
| `audit_chart`, `check_legend_uniformity`, `check_legend_swatches` | Fail-closed scene & legend audit wrappers |
| `chart_{measure_text_px,decollide_1d,plan_uniform_legend,editorial_palette,text_bbox,auto_margins,plan_x_ticks,header_band,uniform_legend,value_pill,clean_panel}` | Re-exported metrics, layout, palette, and component primitives |

### Core IR, Theme, Scales & SVG (`scene.zed`, `theme.zed`, `scale.zed`, `svg.zed`)

| Module | Key Types & Functions | Purpose |
|---|---|---|
| `src.charting.scene` | `Point2D`, `ClipBox`, `Transform`, `TextAnchor`, `Style`, `SceneNode`, `Scene2D`, `style_{fill,stroke,fill_stroke}`, `scene_{new,add_node,push_root,push_group,embed_translated}` | Flat-arena 2D vector scene graph IR |
| `src.charting.theme` | `ScaleKind` (`#linear \| #log \| #symlog \| #categorical`), `StatKind`, `GeomKind`, `Theme`, `PlotConfig`, `editorial_palette`, `okabe_ito_palette`, `viridis_hex`, `palette_color`, `rgb_to_hex`, `theme_default`, `theme_dark`, `plot_config_default` | Colorblind-safe palettes and publication themes |
| `src.charting.scale` | `Scale`, `scale_new`, `scale_map`, `scale_map_cat`, `nice_number`, `nice_ticks`, `scale_ticks`, `scale_pad_domain`, `fmt_f64` | Linear/log/symlog/categorical mapping and Heckbert nice ticks |
| `src.charting.svg` | `xml_escape(s: Utf8String) -> Utf8String`, `render_svg(scene: Scene2D) -> Utf8String` | Deterministic XML-escaped SVG 1.1 serializer with `tabular-nums` CSS |

### Metrics, Layout, Components & Audit (`metrics*.zed`, `layout.zed`, `components.zed`, `audit.zed`)

| Module | Key Types & Functions | Purpose |
|---|---|---|
| `src.charting.metrics` | `BBox`, `Margins`, `XTickPlan`, `LegendPlan`, `measure_text_px`, `text_bbox`, `bboxes_overlap`, `decollide_1d`, `plan_x_ticks`, `plan_uniform_legend`, `compute_auto_margins` | Text sizing, 1D PAV de-collision, tick & legend planning |
| `src.charting.metrics_text` | `measure_text_px_core`, `deg_cos_sin_core`, `text_bbox_coords` | UTF-8 glyph width tables and rotated bounding-box math |
| `src.charting.components` | `header_band_bottom_y`, `render_header_band`, `render_uniform_legend`, `render_value_pill`, `render_clean_panel` | Reusable editorial header, legend, pill, and Tufte panel primitives |
| `src.charting.layout` | `PlotBox`, `compute_plot_box`, `compute_auto_plot_box`, `format_tick_labels`, `plot_box_clip`, `build_titles`, `init_continuous_frame`, `init_categorical_frame`, `add_legend` | Complete plot-frame assembly with auto-margins |
| `src.charting.audit` | `SceneAudit { ok, text_count, min_font_px, small_font_count, oob_count, overlap_count, worst_overlap_px }`, `audit_scene`, `audit_legend_uniformity`, `audit_legend_swatches` | Fail-closed `O(N log N)` geometric & typographic quality gate |

### Statistical Kernels, 2D Plots, Grids & 3D (`stats.zed`, `plots_*.zed`, `pair_grid.zed`, `facet_scene3d.zed`, `scene3d*.zed`)

| Module | Key Types & Functions | Purpose |
|---|---|---|
| `src.charting.stats` | `HistResult`, `KdeResult`, `EcdfResult`, `BoxStats`, `OlsResult`, `SummaryStats`, `sort_f64`, `min_max_f64`, `mean_f64`, `std_f64`, `quantile_sorted`, `compute_{histogram,kde,ecdf,boxplot,ols}`, `silverman_bandwidth`, `ols_ci_half`, `group_summary` | Iterative merge sort, R-7 quantiles, Silverman KDE, Tukey fences, OLS + 95% CI |
| `src.charting.plots_rel` | `RelKind` (`#line \| #scatter`), `lineplot`, `scatterplot`, `relplot` | Hue-grouped relational plots with confidence bands & haloed markers |
| `src.charting.plots_dist` | `histplot`, `kdeplot`, `ecdfplot` | Distributional histograms, Gaussian KDE curves, and monotone ECDFs |
| `src.charting.plots_cat` | `barplot`, `boxplot`, `violinplot`, `stripplot` | Categorical bars (with CI), Tukey boxplots, symmetric KDE violins, deterministic jitter |
| `src.charting.plots_matrix` | `regplot`, `heatmap`, `facet_grid` | OLS regression plots, Viridis heatmaps, and basic panel grids |
| `src.charting.pair_grid` | `PairGridConfig`, `pair_grid_config_default`, `pair_grid`, `pair_grid_svg` | `D x D` pairwise scatter matrix with diagonal histograms |
| `src.charting.scene3d_geom` | `Point3D`, `Edge3D`, `Face3D`, `ProjectionKind` (`#orthographic \| #perspective`), `Camera3D`, `ProjectedPoint`, `Scene3D`, `camera_ortho`, `camera_perspective`, `camera_valid`, `project_depth_3d`, `project_point_3d`, `surface_grid_scene3d`, `wireframe_grid_scene3d` | 3D camera models, projection math, and normalized `[-1, 1]^3` grid builders |
| `src.charting.scene3d` | `project_scene3d(s3: Scene3D, cam: Camera3D, cfg: PlotConfig) -> Scene2D` | `O(F log F)` painter's-algorithm depth sorting, axis cage & Viridis face shading |
| `src.charting.facet_scene3d` | `FacetGridConfig`, `facet_grid_config_default`, `facet_grid_layout`, `facet_grid_layout_svg`, `pair_grid_default`, `pair_grid_scene`, `pair_grid_render_svg`, `scene3d_{wireframe,surface}{,_svg}` | High-level Phase 2 multi-panel and 3D charting API |

---

## 5. Submodule & Contents Map (`src/charting/`)

| File | Layer | Contents |
|---|---|---|
| `src/charting/charting.zed` | Public Facade | Unified 32-wrapper SVG plotting, layout, metrics, audit, multi-panel & 3D entrypoint |
| `src/charting/scene.zed` | Scene2D IR | Flat-arena `Scene2D`, `SceneNode`, `Style`, `Transform`, `ClipBox` |
| `src/charting/theme.zed` | Palettes & Themes | `Theme`, `PlotConfig`, `ScaleKind`/`StatKind`/`GeomKind`, editorial/Okabe-Ito/Viridis palettes |
| `src/charting/scale.zed` | Scales & Ticks | Continuous/categorical scales, Heckbert `nice_ticks`, decade log ticks, `fmt_f64` |
| `src/charting/svg.zed` | SVG Backend | XML-escaped SVG 1.1 serializer (`render_svg`, `xml_escape`) |
| `src/charting/metrics.zed` | Layout Metrics | `BBox`, `Margins`, `XTickPlan`, `LegendPlan`, `decollide_1d`, `plan_x_ticks`, `compute_auto_margins` |
| `src/charting/metrics_text.zed` | Glyph Metrics | UTF-8 glyph width tables and rotated text bounding-box coordinates |
| `src/charting/components.zed` | UI Primitives | `render_header_band`, `render_uniform_legend`, `render_value_pill`, `render_clean_panel` |
| `src/charting/layout.zed` | Frame Builder | `PlotBox`, auto-margin frames (`init_continuous_frame`, `init_categorical_frame`), titles & legends |
| `src/charting/audit.zed` | Beauty Gate | `SceneAudit`, `O(N log N)` sweep-line `audit_scene`, `audit_legend_uniformity`, `audit_legend_swatches` |
| `src/charting/stats.zed` | Statistics | Merge sort, R-7 quantiles, histograms, Silverman KDE, ECDF, Tukey boxplots, OLS & CI |
| `src/charting/plots_rel.zed` | 2D Plots | `lineplot`, `scatterplot`, `relplot` |
| `src/charting/plots_dist.zed` | 2D Plots | `histplot`, `kdeplot`, `ecdfplot` |
| `src/charting/plots_cat.zed` | 2D Plots | `barplot`, `boxplot`, `violinplot`, `stripplot` |
| `src/charting/plots_matrix.zed` | 2D Plots | `regplot`, `heatmap`, `facet_grid` |
| `src/charting/pair_grid.zed` | Multi-Panel | `PairGridConfig`, `pair_grid`, `pair_grid_svg` |
| `src/charting/scene3d_geom.zed` | 3D Geometry | `Camera3D`, `#orthographic`/`#perspective` projection, `surface_grid_scene3d`, `wireframe_grid_scene3d` |
| `src/charting/scene3d.zed` | 3D Renderer | `project_scene3d` with `O(F log F)` painter's algorithm and axis cage |
| `src/charting/facet_scene3d.zed` | Phase 2 API | `FacetGridConfig`, `facet_grid_layout`, `pair_grid_*`, `scene3d_*` |
| `src/charting/parity_driver.zed` | Parity Driver | 4-way differential parity entrypoint (`main()`) |
| `src/charting/bench_pmu.zed` | PMU Benchmarks | Core 2D `1x -> 8x` hardware-PMU scaling benchmarks & negative controls (`main()`) |
| `src/charting/bench_facet_scene3d_pmu.zed` | PMU Benchmarks | Phase 2 `FacetGrid`, `PairGrid`, and `Scene3D` PMU scaling benchmarks (`main()`) |
| `src/charting/tests.zed` | Core Suite | Scales, stats, XML security negative controls, relational/distributional SVG (`main()`) |
| `src/charting/tests_audit.zed` | Audit Suite | Beauty audit across all 12 plots, UTF-8 stress cases, and fail-closed negative controls (`main()`) |
| `src/charting/tests_cat_matrix.zed` | Cat/Matrix Suite | Categorical, heatmap, OLS regression, `facet_grid`, and facade checks (`main()`) |
| `src/charting/tests_facet_scene3d.zed` | Phase 2 Suite | `FacetGrid`, `PairGrid`, `Scene3D` ortho/perspective, dark theme, and negative controls (`main()`) |
| `src/charting/tests/charting_core_edge_tests.zed` | Coverage Suite | All 32 facade wrappers, theme/scene/SVG/scale/metrics/components/layout/audit edges |
| `src/charting/tests/charting_core_gap_tests.zed` | Coverage Suite | Targeted edge-branch coverage in `audit`, `components`, `metrics`, `scale`, `svg`, `theme` |
| `src/charting/tests/charting_plots_3d_tests.zed` | Coverage Suite | Edge coverage for `stats`, `plots_*`, `facet_scene3d`, `pair_grid`, `scene3d*` |
| `src/charting/tests/charting_plots_3d_gap_tests.zed` | Coverage Suite | Remaining gap branches and entrypoints across Phase 2 & 3D modules |
| `src/charting/tests/charting_suites_tests.zed` | Suite Runner | Aggregates existing audit, cat/matrix, facet/3D, PMU bench, and parity suites |

---

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check core facade and test suites
zedc check src/charting/charting.zed
zedc check src/charting/tests.zed
zedc check src/charting/tests_audit.zed
zedc check src/charting/tests_cat_matrix.zed
zedc check src/charting/tests_facet_scene3d.zed
zedc check src/charting/parity_driver.zed
zedc check src/charting/tests/charting_core_edge_tests.zed
zedc check src/charting/tests/charting_core_gap_tests.zed
zedc check src/charting/tests/charting_plots_3d_tests.zed
zedc check src/charting/tests/charting_plots_3d_gap_tests.zed
zedc check src/charting/tests/charting_suites_tests.zed

# Run standalone main() verification & parity drivers
zedc run src/charting/tests.zed
zedc run src/charting/tests_audit.zed
zedc run src/charting/tests_cat_matrix.zed
zedc run src/charting/tests_facet_scene3d.zed
zedc run src/charting/parity_driver.zed

# Run unit & branch-coverage test suites
zedc test src/charting/tests/charting_core_edge_tests.zed
zedc test src/charting/tests/charting_core_gap_tests.zed
zedc test src/charting/tests/charting_plots_3d_tests.zed
zedc test src/charting/tests/charting_plots_3d_gap_tests.zed
zedc test src/charting/tests/charting_suites_tests.zed
```
