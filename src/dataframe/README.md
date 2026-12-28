# `libzed::dataframe` — Typed Columnar DataFrame, Relational Ops, Window Analytics & Lazy Arrow/Parquet Engine

`libzed::dataframe` (`src/dataframe/`) is a pure-Zed, schema-typed columnar `DataFrame` library
with **zero external dependencies** and **zero ambient capabilities (`PortCaps = []`)** (verified
in [`zed.manifest`](../../zed.manifest)).

It covers typed columnar storage with explicit `#missing` validity bitmasks, projection/filtering,
stable multi-key sorting, `O(n)` intrusive hash GroupBy (10 aggregations), `O(n + m)` hash joins
(`inner`, `left`, `outer`, `semi`, `anti`) + `asof` temporal joins, `pivot`/`melt`/`concat`,
`O(n)` windowed time-series analytics, lossless RFC 4180 CSV/TSV & JSON-records codecs, binary
Arrow IPC (`ARW1`) and Parquet-page (`PAR1`) wire codecs, and a declarative lazy query optimizer
with filter pushdown, projection pruning, and fused zero-allocation zone-map scans.

### Key Design Invariants

1. **Typed Columns & Explicit `#missing` Validity Bitmasks:** Every `Column` carries one of 5
   `ColKind` tags (`#colInt`, `#colFloat`, `#colBool`, `#colStr`, `#colCat` dictionary-encoded
   categoricals) paired with a 60-bit word-packed validity bitmask (`src.core.ds.bitset`). Missing
   cells are strictly typed `#missing` unions—never conflated with `NaN` or `0`.
2. **Flat `O(n)` Relational & Window Kernels:** `df_select` runs in `O(selected_cols)` with zero
   row copies. `df_groupby_agg` and `df_join` use flat intrusive linked lists (`RobinHoodMap` fast
   path in `join_int.zed` for single-integer keys) with zero nested bucket arrays. `col_rolling`
   uses sliding sums/sum-of-squares and a flat monotonic deque for `O(n)` rolling min/max.
3. **Stable Multi-Key Sort:** `df_sort` performs iterative bottom-up merge sort with `RC == 1`
   in-place buffer reuse, supporting per-key `#asc`/`#desc` and `#nullsFirst`/`#nullsLast`.
4. **Zero-Copy Columnar Wire Formats & Lazy Optimizer (`lazy_parquet.zed`):** `ARW1` (Arrow IPC)
   and `PAR1` (Parquet pages with `[min_i64, max_i64]` zone maps) include CRC-32 IEEE integrity
   verification, `O(1)` column projection pruning, and `0 B` zero-allocation fused scans directly
   over `Bytes`. `lazy_optimize` pushes filters past projections, prunes unused columns, and fuses
   `Scan + Filter + GroupBy` into a single pass.

---

## 1. Quick Start — CSV Parse, Filter, Hash Join, GroupBy & Multi-Key Sort

```zed
PortCaps = [];

import src.dataframe.codec_csv.{df_from_csv, df_to_csv};
import src.dataframe.groupby.{AggSpec, df_groupby_agg};
import src.dataframe.join.{df_join};
import src.dataframe.sort.{SortKey, df_sort};
import src.dataframe.types.{DataFrame};

example_relational_pipeline() -> Utf8String | #malformedCsv | #duplicateColumn | #lengthMismatch | #columnNotFound | #typeMismatch {
    orders_csv = "id,dept_id,amount\n1,10,120.0\n2,20,85.0\n3,10,230.0\n";
    depts_csv = "dept_id,dept\n10,eng\n20,ops\n";

    orders_r = df_from_csv(orders_csv);
    if orders_r is DataFrame {
        depts_r = df_from_csv(depts_csv);
        if depts_r is DataFrame {
            joined_r = df_join(orders_r, depts_r, ["dept_id"], #joinInner, "_right");
            if joined_r is DataFrame {
                grouped_r = df_groupby_agg(
                    joined_r,
                    ["dept"],
                    [
                        AggSpec(col: "amount", op: #aggSum, alias: "total_amount"),
                        AggSpec(col: "id", op: #aggCount, alias: "order_count"),
                    ],
                );
                if grouped_r is DataFrame {
                    sorted_r = df_sort(
                        grouped_r,
                        [SortKey(col: "total_amount", dir: #desc, nulls: #nullsLast)],
                    );
                    if sorted_r is DataFrame { df_to_csv(sorted_r) } else { sorted_r }
                } else { grouped_r }
            } else { joined_r }
        } else { depts_r }
    } else { orders_r }
}
```

---

## 2. Quick Start — Windowed Time-Series Analytics & Missing-Value Handling

```zed
PortCaps = [];

import src.dataframe.ops.{df_fill_missing_float};
import src.dataframe.types.{
    Column,
    DataFrame,
    col_float,
    col_int_dense,
    df_new,
};
import src.dataframe.window.{df_pct_change, df_rolling, df_shift};

example_timeseries() -> DataFrame | #err {
    day = col_int_dense("day", [1, 2, 3, 4, 5]);
    price_r = col_float("price", [100.0, 105.0, 0.0, 110.0, 121.0], [true, true, false, true, true]);
    if price_r is Column {
        df0_r = df_new([day, price_r]);
        if df0_r is DataFrame {
            df1_r = df_fill_missing_float(df0_r, "price", 105.0);
            if df1_r is DataFrame {
                df2_r = df_rolling(df1_r, "price", 3, 1, #rollMean, "ma3");
                if df2_r is DataFrame {
                    df3_r = df_shift(df2_r, "price", 1, "prev_price");
                    if df3_r is DataFrame {
                        df4_r = df_pct_change(df3_r, "price", 1, "ret_1d");
                        if df4_r is DataFrame { df4_r } else { #err }
                    } else { #err }
                } else { #err }
            } else { #err }
        } else { #err }
    } else { #err }
}
```

---

## 3. Quick Start — Parquet-Page (`PAR1`) Wire Codec & Lazy Query Optimizer

```zed
PortCaps = [];

import src.dataframe.lazy_parquet.{
    LazyAgg,
    lazy_collect,
    lazy_from_parquet,
    lazy_groupby,
    lazy_optimize,
    lazy_where,
};
import src.dataframe.types.{
    DataFrame,
    col_int_dense,
    df_new,
    df_nrows,
};
import src.dataframe.wire_common.{FusedScanResult};
import src.dataframe.wire_parquet.{df_to_parquet_pages, parquet_fused_scan_int};

example_lazy_parquet() -> (int, int) | #err {
    df0_r = df_new([
        col_int_dense("group_id", [1, 1, 2, 2, 2]),
        col_int_dense("metric", [10, 40, 20, 50, 80]),
    ]);
    if df0_r is DataFrame {
        // Encode into CRC-32 verified Parquet-style data pages with [min, max] zone maps
        par_bytes = df_to_parquet_pages(df0_r, 2);

        // Declarative lazy plan: filter pushdown + projection pruning + fused GroupBy
        plan = lazy_optimize(
            lazy_groupby(
                lazy_where(lazy_from_parquet(par_bytes), "metric", #ge, 20),
                ["group_id"],
                [LazyAgg(col: "metric", op: #lAggSum, alias: "sum_metric")],
            ),
        );
        out_r = lazy_collect(plan);
        if out_r is DataFrame {
            // Zero-allocation zone-map fused scan directly over PAR1 Bytes (col 1 >= 50)
            scan_r = parquet_fused_scan_int(par_bytes, 1, #ge, 50, 1);
            if scan_r is FusedScanResult { (df_nrows(out_r), scan_r.sum_val) } else { #err }
        } else { #err }
    } else { #err }
}
```

---

## 4. Public API Reference

### Core Schema, Columns & Accessors (`src.dataframe.types`)

| Type / Function | Purpose |
|---|---|
| `DfError` | `#columnNotFound \| #lengthMismatch \| #typeMismatch \| #duplicateColumn \| #emptyFrame \| #invalidWindow \| #malformedCsv \| #malformedJson \| #outOfBounds` |
| `ColKind` / `CellVal` | `ColKind = #colInt \| #colFloat \| #colBool \| #colStr \| #colCat`; `CellVal = int \| f64 \| bool \| Utf8String \| #missing` |
| `Column` / `DataFrame` | Typed columnar carrier (`name`, `kind`, `n_rows`, `valid` bitmask, typed buffers, `dict`) and indexed table (`n_rows`, `cols`, `col_index`) |
| `col_int`, `col_int_dense`, `col_float`, `col_float_dense`, `col_bool`, `col_bool_dense`, `col_str`, `col_str_dense`, `col_cat_from_strs`, `col_cat_dense` | Nullable (`valid_flags`) and dense column constructors |
| `col_get_int`, `col_get_float`, `col_get_bool`, `col_get_str`, `col_get_cat_code`, `col_get_num`, `col_key_str` | Typed cell accessors returning `T \| #missing \| #typeMismatch \| #outOfBounds` |
| `col_is_valid`, `col_null_count`, `col_take`, `col_slice`, `df_pack_valid_mask`, `df_all_valid_mask`, `col_valid_slot_o1` | Validity bitmask and column gather/slice helpers |
| `df_empty`, `df_new`, `df_nrows`, `df_ncols`, `df_col_names`, `df_has_col`, `df_col`, `df_schema`, `df_row_composite_key`, `df_row_composite_key_nullable` | `DataFrame` construction, schema inspection, and composite key builders |

### Relational Ops, Sort, GroupBy, Joins, Reshape & Windows

| Module | Key Types & Functions | Purpose |
|---|---|---|
| `src.dataframe.ops` | `df_select`, `df_drop`, `df_rename`, `df_with_col`, `df_take_rows`, `df_filter`, `df_filter_fn`, `df_head`, `df_tail`, `df_slice`, `df_unique`, `df_distinct`, `df_fill_missing_{int,float,bool,str}`, `df_drop_missing`, `df_mark_valid` | `O(selected_cols)` projection, `O(n)` filtering, slicing, deduplication, and `#missing` imputation/dropping |
| `src.dataframe.sort` | `SortDir = #asc \| #desc`, `NullOrder = #nullsFirst \| #nullsLast`, `SortKey`, `df_sort_indices`, `df_sort`, `df_sort_f64` | Stable `O(n log n)` multi-key merge sort |
| `src.dataframe.groupby` | `AggKind` (`#aggCount`, `#aggSum`, `#aggMean`, `#aggMin`, `#aggMax`, `#aggStd`, `#aggVar`, `#aggMedian`, `#aggFirst`, `#aggLast`), `AggSpec`, `GroupIndex`, `df_build_group_index`, `df_groupby_agg` | `O(n)` flat intrusive hash GroupBy and 10 aggregations with exact `#missing` handling |
| `src.dataframe.join` | `JoinKind` (`#joinInner`, `#joinLeft`, `#joinOuter`, `#joinSemi`, `#joinAnti`), `AsofDir` (`#asofBackward`, `#asofForward`, `#asofNearest`), `df_join`, `df_join_asof` | `O(n + m)` hash equi-joins and `O(log m)` binary-search temporal `asof` joins |
| `src.dataframe.join_int` | `IntHashIndex`, `JoinPairs`, `build_int_hash_index`, `probe_int_join_pairs`, `append_unmatched_right` | Zero-string-allocation `RobinHoodMap` fast path for single-`#colInt` joins |
| `src.dataframe.reshape` | `df_concat_rows`, `df_concat_cols`, `df_melt`, `df_pivot` | Vertical/horizontal concatenation, wide-to-long `melt`, and long-to-wide `pivot` with arbitrary `AggKind` |
| `src.dataframe.window` | `RollOp` (`#rollMean`, `#rollSum`, `#rollMin`, `#rollMax`, `#rollStd`), `col_{rolling,expanding,shift,diff,pct_change}`, `df_{rolling,expanding,shift,diff,pct_change}` | `O(n)` sliding/monotonic-deque rolling, expanding, shift, diff, and percentage-change operators |

### Text Codecs, Binary Wire Formats & Lazy Engine

| Module | Key Types & Functions | Purpose |
|---|---|---|
| `src.dataframe.format` | `df_f64_to_str`, `df_trim_ascii`, `df_parse_int`, `df_parse_f64`, `df_parse_bool`, `df_is_missing_token` | Lossless ASCII decimal/`f64`/bool parsing & formatting (`""`, `"NA"`, `"null"` missing detection) |
| `src.dataframe.codec_csv` | `df_from_delimited`, `df_from_csv`, `df_from_tsv`, `df_to_delimited`, `df_to_csv`, `df_to_tsv`, `df_join_strings_balanced` | RFC 4180 CSV/TSV parser & serializer with automatic `#colInt -> #colFloat -> #colBool -> #colStr` inference |
| `src.dataframe.codec_json` | `JsonValKind`, `df_from_json_records`, `df_to_json_records` | Lossless JSON-records (`[{...}, ...]`) parser & serializer with omitted-key/`null` `#missing` handling |
| `src.dataframe.wire_common` | `WireError`, `PredOp` (`#eq`, `#ne`, `#lt`, `#le`, `#gt`, `#ge`), `FusedScanResult`, `wire_eval_pred`, `wire_zone_may_match`, LE/string/validity framing helpers | Shared binary framing, CRC/magic checks, and zone-map predicate helpers |
| `src.dataframe.wire_arrow` | `df_to_arrow_ipc`, `df_from_arrow_ipc`, `df_from_arrow_ipc_projected`, `arrow_fused_scan_int` | Arrow IPC (`ARW1`) encode, projected decode, and `0 B` fused scan |
| `src.dataframe.wire_parquet` | `PageIntStats`, `df_to_parquet_pages`, `df_from_parquet_pages`, `df_from_parquet_pages_projected`, `parquet_fused_scan_int` | Parquet-page (`PAR1`) encode with `[min, max]` zone maps, projected decode, and page-skipping fused scan |
| `src.dataframe.lazy_parquet` | `LazySourceKind`, `Pred`, `LazyAggOp`, `LazyAgg`, `PlanStepKind`, `PlanStep`, `LazyPlan`, `lazy_from_{df,arrow,parquet}`, `lazy_where`, `lazy_project`, `lazy_groupby`, `lazy_optimize`, `lazy_collect`, `lazy_fused_scan_int` | Declarative lazy query planner, optimizer (filter pushdown + projection pruning + fused GroupBy), and executor |

---

## 5. Submodule & Contents Map (`src/dataframe/`)

All `26` `.zed` files inside `src/dataframe/`:

| File | Role | Contents & Responsibilities |
|---|---|---|
| `src/dataframe/types.zed` | Core Types | `DataFrame`, `Column`, `ColKind`, `CellVal`, `DfError`, validity bitmasks, constructors, and typed accessors |
| `src/dataframe/ops.zed` | Core Ops | `select`, `drop`, `rename`, `with_col`, `take_rows`, `filter`, `head`/`tail`/`slice`, `unique`/`distinct`, `fill_missing`/`drop_missing` |
| `src/dataframe/sort.zed` | Sorting | Stable `O(n log n)` bottom-up merge sort (`df_sort`, `df_sort_indices`, `df_sort_f64`) |
| `src/dataframe/groupby.zed` | GroupBy | `O(n)` flat intrusive hash GroupBy and 10 aggregations (`df_groupby_agg`, `df_build_group_index`) |
| `src/dataframe/join.zed` | Joins | `O(n + m)` hash joins (`inner`, `left`, `outer`, `semi`, `anti`) and `O(log m)` `df_join_asof` |
| `src/dataframe/join_int.zed` | Int Join Fast Path | `RobinHoodMap` + intrusive chain single-integer hash join helper (`build_int_hash_index`, `probe_int_join_pairs`) |
| `src/dataframe/reshape.zed` | Reshaping | `df_concat_rows`, `df_concat_cols`, wide-to-long `df_melt`, and long-to-wide `df_pivot` |
| `src/dataframe/window.zed` | Time-Series | `O(n)` `rolling`, `expanding`, `shift`, `diff`, and `pct_change` on columns and DataFrames |
| `src/dataframe/format.zed` | Format/Parse | Lossless ASCII `int`/`f64`/`bool` parsing & formatting and missing-token predicates |
| `src/dataframe/codec_csv.zed` | CSV/TSV Codec | RFC 4180 CSV & TSV parser/serializer with schema type inference and `#malformedCsv` rejection |
| `src/dataframe/codec_json.zed` | JSON Codec | JSON-records (`[{...}, ...]`) parser/serializer with `#malformedJson` rejection |
| `src/dataframe/wire_common.zed` | Wire Framing | Shared `WireError`, `PredOp`, `FusedScanResult`, zone-map checks, and LE/string/validity `Bytes` helpers |
| `src/dataframe/wire_arrow.zed` | Arrow IPC | `ARW1` columnar binary codec, projected decode, CRC-32 verification, and `0 B` fused scan |
| `src/dataframe/wire_parquet.zed` | Parquet Pages | `PAR1` paged columnar codec with `[min, max]` zone maps, projected decode, and page-skipping fused scan |
| `src/dataframe/lazy_parquet.zed` | Lazy Engine | Declarative `LazyPlan` builder, `lazy_optimize` (pushdown/pruning/fusion), `lazy_collect`, and `lazy_fused_scan_int` |
| `src/dataframe/driver.zed` | Parity Driver | Standalone 4-way differential parity pipeline driver (`main() -> int`) |
| `src/dataframe/bench_pmu.zed` | PMU Benchmarks | Hardware-PMU `1x -> 8x` scaling suite (filter, groupby, hash join, CSV/JSON, rolling max, `O(1)` slot) |
| `src/dataframe/lazy_parquet_bench_pmu.zed` | Wire/Lazy PMU | Hardware-PMU `1x -> 8x` scaling suite for Arrow IPC, Parquet pages, lazy fused GroupBy, and zone-map scans |
| `src/dataframe/tests.zed` | Core Test Suite | 8 end-to-end suites covering schema, ops, sort, groupby, joins, reshape, window, and CSV/TSV/JSON codecs |
| `src/dataframe/lazy_parquet_test.zed` | Wire/Lazy Tests | Round-trip, corruption, optimizer-vs-eager parity, and zone-map page-skipping tests |
| `src/dataframe/tests/core_ops_tests.zed` | Unit Tests | Comprehensive tests for `format`, `types`, `ops`, and `sort` |
| `src/dataframe/tests/analytics_tests.zed` | Unit Tests | Comprehensive tests for `join_int`, `join`, `groupby`, `reshape`, and `window` |
| `src/dataframe/tests/codecs_tests.zed` | Unit Tests | Comprehensive tests for `codec_csv` and `codec_json` |
| `src/dataframe/tests/wire_tests.zed` | Unit Tests | Coverage tests for `wire_common`, `wire_arrow`, and `wire_parquet` |
| `src/dataframe/tests/lazy_tests.zed` | Unit Tests | Edge-case coverage tests for `lazy_parquet` and `lazy_parquet_bench_pmu` |
| `src/dataframe/tests/bench_driver_tests.zed` | Smoke Tests | Smoke and coverage tests for `driver`, `bench_pmu`, `lazy_parquet_bench_pmu`, and `sort` helpers |

---

## 6. Running Tests & Benchmarks

From the `libzed` repository root:

```bash
# Type-check primary test suites and drivers
zedc check src/dataframe/tests.zed
zedc check src/dataframe/lazy_parquet_test.zed
zedc check src/dataframe/driver.zed

# Run top-level test suites
zedc test --dot-assign src/dataframe/tests.zed
zedc test --dot-assign src/dataframe/lazy_parquet_test.zed

# Run extended coverage suites under src/dataframe/tests/
zedc run src/dataframe/tests/core_ops_tests.zed
zedc run src/dataframe/tests/analytics_tests.zed
zedc run src/dataframe/tests/codecs_tests.zed
zedc run src/dataframe/tests/wire_tests.zed
zedc run src/dataframe/tests/lazy_tests.zed
zedc run src/dataframe/tests/bench_driver_tests.zed

# Run the standalone 4-way parity driver
zedc run src/dataframe/driver.zed

# Run hardware-PMU 1x -> 8x scaling benchmarks (Linux perf)
ZED_BENCH_REQUIRE_PMU=1 zedc bench --dot-assign --require-pmu src/dataframe/bench_pmu.zed
ZED_BENCH_REQUIRE_PMU=1 zedc bench --dot-assign --require-pmu src/dataframe/lazy_parquet_bench_pmu.zed
```
