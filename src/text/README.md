# `libzed::text` — UTF-8 Validation, Source Spans, Diagnostics & Capability-Safe Logging

`libzed::text` (`src/text/`) provides compiler-grade text processing, immutable diagnostics with
verified non-overlapping repair plans, and structured capability-safe logging.

Capability boundaries (verified against `zed.manifest`):
- **Pure modules (`PortCaps = []`):** `src/text/text.zed` (and `src/text/text/{ascii,utf8_slices}.zed`)
  and `src/text/diag.zed` (and `src/text/diag/{fix_plan,render}.zed`) carry **zero ambient
  capabilities**.
- **Capability-granted logging (`src.text.log: stdio, clock, log`):** `src/text/log.zed` separates
  pure replayable `LogSink` logging (logical nanosecond clock, zero globals) from explicit
  capability-checked OS clock (`clockNow`/`now`/`wallTime`), structured log (`logWrite`), and
  explicit `MainArgs` stdio pushers.

Key design invariants:
- **Strict RFC 3629 UTF-8:** Rejects overlong encodings, UTF-16 surrogates (`U+D800..U+DFFF`), and
  code points above `U+10FFFF` across both `[int]` slices and zero-unpack `1 B/byte` `Bytes`.
- **Zero-allocation `O(log L)` line lookup:** `LineIndex` resolves byte offsets to 0-based
  `LineIdx` and 1-based UTF-8 scalar `LineCol` coordinates without heap allocation.
- **Non-overlapping `O(K + E)` repair plans:** `build_fix_plan` admits unambiguous single-option
  repairs up to `max_safety` using a two-pass `(file, start)` 8-bit LSD radix sweep that rejects
  cross-repair, self-overlapping, and duplicate zero-width insertion conflicts.
- **Control/bidi sanitization:** `sanitize_u8` escapes control and bidirectional override scalars
  to prevent terminal/Trojan-Source spoofing in rendered diagnostics.

---

## 1. Quick Start — RFC 3629 UTF-8, Spans & `SourceMap`

```zed
PortCaps = [];

import src.core.brand.{byte_off};
import src.text.text.{
    LineCol,
    dec_u8_to_int,
    int_to_dec,
    normalize_newlines_u8,
    source_map_add,
    source_map_line_col,
    source_map_new,
    span_len,
    span_new,
    utf8_validate_u8,
};

example_text_sourcemap() -> (bool, int, int, Utf8String) {
    // "fn a()\r\n42" -> normalize CRLF to LF
    raw = [102, 110, 32, 97, 40, 41, 13, 10, 52, 50];
    clean = normalize_newlines_u8(raw);
    valid = match utf8_validate_u8(clean) {
        #ok -> true,
        #badUtf8(_) -> false,
    };

    (sm1, fid) = source_map_add(source_map_new(), "main.zed", clean);
    sp = span_new(fid, 7, 9);
    lc = match source_map_line_col(sm1, fid, byte_off(7)) {
        #outOfBounds -> LineCol(line: 0, col: 0),
        pos -> pos,
    };
    parsed = match dec_u8_to_int([52, 50]) {
        #invalidInt -> 0,
        n -> n,
    };
    (valid, lc.line, span_len(sp), int_to_dec(parsed))
}
```

---

## 2. Structured Diagnostics, Closed Repair Menus & Non-Overlapping `FixPlan`

Build immutable `DiagDoc` records inside a `DiagBag`, render them to plain text, ANSI-styled
terminal output, or `libzed.diag.v1` JSON, and compute conflict-free `FixPlan` edits via
`build_fix_plan`.

```zed
PortCaps = [];

import src.text.diag.{
    DiagDoc,
    DiagLabel,
    RepairOption,
    TextEdit,
    build_fix_plan,
    diag_bag_has_fatal,
    diag_bag_new,
    diag_bag_push,
    render_bag_json,
    render_diag_plain,
};
import src.text.text.{source_map_add, source_map_new, span_new};

example_diagnostics() -> (Utf8String, int, bool) {
    (sm, fid) = source_map_add(source_map_new(), "app.zed", [108, 101, 116, 32, 120, 32, 61, 32, 49]);
    sp = span_new(fid, 0, 3);
    edit = TextEdit(span: sp, replacement: "");
    repair = RepairOption(title: "remove unused keyword", safety: #machineSafe, edits: [edit]);
    doc = DiagDoc(
        code: "W001",
        severity: #warning,
        title: "redundant prefix",
        primary_span: sp,
        labels: [DiagLabel(span: sp, message: "unexpected token", primary: true)],
        notes: ["assign directly with `x = 1`"],
        repairs: [repair],
    );
    bag = diag_bag_push(diag_bag_new(), doc);
    plan = build_fix_plan(bag, #machineSafe);
    _ = render_bag_json(bag, sm);
    (render_diag_plain(doc, sm), plan.entries.len, diag_bag_has_fatal(bag, true))
}
```

---

## 3. Deterministic Structured Logging (`LogSink`)

Pure code threads an immutable `LogSink` with an explicit logical nanosecond clock and bounded
ring-buffer capacity. Live services with the `src.text.log: stdio, clock, log` grant can also
stamp records from the OS clock (`os_log_stamp_record`) and write via `os_log_write_*` or
`os_log_stdout_*` / `os_log_stderr_*`.

```zed
PortCaps = [];

import src.text.log.{
    LogField,
    LogRecord,
    format_log_json,
    format_log_plain,
    log_emit,
    log_sink_len,
    log_sink_new,
};

example_structured_log() -> (Utf8String, Utf8String, int) {
    sink0 = log_sink_new(#info, 1000, 50, 16);
    // Suppressed in O(1) because #debug < #info
    sink1 = log_emit(sink0, #debug, "net", "ignored", []);
    sink2 = log_emit(
        sink1,
        #info,
        "http",
        "request served",
        [LogField(key: "status", val: "200"), LogField(key: "path", val: "/health")],
    );
    rec0 = sink2.records.get(0) else #outOfBounds -> @sentinel LogRecord(
        seq: 0,
        timestamp_ns: 0,
        level: #off,
        target: "",
        message: "",
        fields: [],
    );
    (format_log_plain(rec0), format_log_json(rec0), log_sink_len(sink2))
}
```

---

## 4. Public API Reference

### UTF-8, ASCII, Slices, Spans & Source Maps (`src/text/text.zed`)

| Category | Key Types & Functions |
|---|---|
| **ASCII predicates & folding** | `is_ascii_{digit,lower,upper,alpha,alnum,ident_start,ident_continue,space,hex}(b)`, `ascii_to_lower(b)`, `ascii_to_upper(b)`, `ascii_hex_val(b) -> int[0..=15] \| #invalidHex`, `ascii_byte_str(b)`, `ascii_u8_to_str(bs)`, `bytes_to_ascii_str(bs)` |
| **Decimal / Hex & String rope** | `int_to_dec(n)`, `int_to_hex_padded(n, min_width)`, `dec_u8_to_int(bs) -> int \| #invalidInt`, `dec_bytes_to_int(bs) -> int \| #invalidInt`, `repeat_str(s, count)`, `join_str(parts, sep)` |
| **Byte slices** | `u8_eq(a, b)`, `u8_starts_with(h, p)`, `u8_ends_with(h, s)`, `u8_index_of(bs, needle) -> int \| #notFound`, `u8_trim_ascii(bs)`, `u8_split_byte(bs, delim)`, `normalize_newlines_u8(bs)` |
| **RFC 3629 UTF-8** | `utf8_is_cont(b)`, `utf8_lead_len(b) -> int[0..=4]`, `utf8_validate_u8(bs) -> #ok \| #badUtf8(at: int)`, `utf8_validate_b(bs)`, `utf8_floor_boundary(bs, idx)`, `utf8_ceil_boundary(bs, idx)`, `utf8_scalar_count_range(bs, lo, hi)`, `utf8_scalar_count_range_b(bs, lo, hi)` |
| **Byte ranges of text** (import from `src.text.text.utf8_slices`) | `str_slice_bytes(s, lo, hi)` (the built-in `.slice` counts characters), `str_ceil_at(s, idx)` |
| **Spans & LineIndex** | `Span { file, start, end }`: `span_new`, `span_len`, `span_is_empty`, `span_merge`, `span_contains_off`, `span_overlaps`, `span_cmp`; `LineCol { line, col }`, `LineIndex`: `line_index_build`, `line_index_line_count`, `line_index_line_at`, `line_index_col_at` |
| **SourceMap** | `SourceFile { id, name, content, lines }`, `SourceMap`: `source_map_new()`, `source_map_len(sm)`, `source_map_add(sm, name, content) -> (SourceMap, FileIdx)`, `source_map_get(sm, fid) -> SourceFile \| #outOfBounds`, `source_map_line_col(sm, fid, off) -> LineCol \| #outOfBounds` |
| **`O(1)` Block LineIndex (`line_index.zed`)** | `FastLineIndex`: `fast_line_index_new`, `fast_line_index_from_bytes`, `fast_line_index_try_new`, `fast_line_count`, `fast_line_start`, `fast_line_col` (`O(1)` UTF-8 scalar col), `fast_line_col_byte`, `fast_line_col_utf16` (LSP UTF-16 col), `fast_line_byte_range` |
| **Unicode 18.0.0 Case Folding (`unicode_case*.zed`)** | `unicode_lower_runs()` (195 runs), `utf8_decode_scalars(text)`, `lowercase_with(runs, cp)`, `unicode_to_lower(cp)`, `fold_scalars(text)` (including `U+0130 -> i + U+0307`) |

### Diagnostics & Repair Plans (`src/text/diag.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `Severity` / `RepairSafety` | `#error \| #warning \| #note \| #remark` and `#machineSafe \| #behaviorChanging \| #apiChanging` with `*_label`, `*_rank`, `*_from_rank`, and bijective `SEVERITY_RANK_BIMAP` / `REPAIR_SAFETY_RANK_BIMAP` |
| `TextEdit` / `RepairOption` / `DiagLabel` / `DiagDoc` | Immutable diagnostic data model attaching spans, labels, notes, and closed repair menus |
| `DiagBag` | `diag_bag_new()`, `diag_bag_len(b)`, `diag_bag_push(b, doc)`, `diag_bag_error_count(b)`, `diag_bag_warning_count(b)`, `diag_bag_has_errors(b)`, `diag_bag_has_fatal(b, deny_warnings)` |
| `sanitize_u8(bs)` | Replaces invalid surrogates with `\u{fffd}` and escapes control/bidi scalars |
| `FixPlan` / `FixPlanEntry` / `build_fix_plan(bag, max_safety)` | Admits unambiguous non-overlapping repairs with `safety <= max_safety` in `O(K + E)` |
| `render_diag_{plain,ansi,json}(doc, sm)` / `render_bag_{plain,json}(bag, sm)` | Deterministic plain, ANSI, and versioned `libzed.diag.v1` JSON renderers |

### Structured Logging (`src/text/log.zed`, `grants: stdio, clock, log`)

| Type / Function | Signature / Purpose |
|---|---|
| `LogLevel` | `#trace \| #debug \| #info \| #warn \| #error \| #off`; `log_level_rank`, `log_level_from_rank`, `log_level_name`, `log_enabled(min, msg)`, `LOG_LEVEL_RANK_BIMAP` |
| `LogField` / `LogRecord` / `LogSink` | `log_sink_new(min_level, start_ns, step_ns, max_records)`, `log_sink_len(s)`, `log_emit(sink, level, target, message, fields)` |
| `format_log_plain(rec)` / `format_log_json(rec)` | Single-line plain formatter and RFC 8259 JSON formatter |
| OS Clock (`clock` grant) | `OsClockError`, `OsClockSample { wall_ns, monotonic_ns }`, `os_clock_now()`, `os_clock_monotonic_ns()`, `os_clock_wall_ns()`, `os_clock_read_both()`, `os_log_stamp_record(...)` |
| OS Log & Stdio (`log`, `stdio` grants) | `OsLogError`, `os_log_write_{line,plain,json,batch}`, `os_log_stdout_{line,plain,json}(m, ...)`, `os_log_stderr_{line,plain,json}(m, ...)` |

---

## 5. Submodule & Contents Map (`src/text/`)

| File | Role & Contents |
|---|---|
| `src/text/text.zed` | Public facade for ASCII/integer/hex helpers (`int_to_dec`, `hex_nibble{,_upper}`, `dec_digit`, `ascii_str`, `byte_to_hex`, `bytes_to_hex`, `@sanitizer sanitize`), byte slices, RFC 3629 UTF-8, `Span`, `LineIndex`, and `SourceMap` (`PortCaps = []`) |
| `src/text/text/ascii.zed` | ASCII classifiers, case folding, hex/base-10 formatters & parsers, HTML taint sanitizer, `Bytes` fast paths, and rope joining (`PortCaps = []`) |
| `src/text/text/utf8_slices.zed` | Byte-slice ops, RFC 3629 UTF-8 validators (`[int]` & `Bytes`), scalar boundary clamps, and `O(log L)` line-start binary search (`PortCaps = []`) |
| `src/text/line_index.zed` | 128-byte block-indexed `FastLineIndex` with worst-case `O(1)` UTF-8/byte `line_col`, LSP UTF-16 `line_col_utf16`, and `line_byte_range` (`PortCaps = []`) |
| `src/text/unicode_case_table.zed` | Unicode 18.0.0 simple-lowercase 195-run lookup table (`unicode_lower_runs`, `PortCaps = []`) |
| `src/text/unicode_case.zed` | UTF-8 scalar decoding and Unicode lowercase / underscore identifier folding (`PortCaps = []`) |
| `src/text/diag.zed` | Public facade for `DiagDoc`, `DiagBag`, `RepairOption`, `FixPlan`, `sanitize_u8`, and plain/ANSI/JSON renderers (`PortCaps = []`) |
| `src/text/diag/fix_plan.zed` | Pure `O(K + E)` two-pass `(file, start)` 8-bit LSD radix sort and non-overlapping interval conflict sweep (`PortCaps = []`) |
| `src/text/diag/render.zed` | Control/bidi sanitizer, `<file>:<line>:<col>` formatter, ANSI header styling, and JSON field writers (`PortCaps = []`) |
| `src/text/log.zed` | Deterministic `LogSink`, plain/JSON formatters, and capability-checked OS clock/log/stdio ports (`PortCaps = [stdio, clock, log]`) |
| `src/text/text_audit_test.zed` | Full RFC 3629 UTF-8, `diag`, `FixPlan`, `log` (deterministic + OS), bimap, and PMU test suite (`main(m: MainArgs) -> int`) |
| `src/text/tests/text_pushdown_tests.zed` | Unit tests for `unicode_case`, `unicode_case_table`, and `O(1)` `FastLineIndex` (`PortCaps = []`) |

---

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check the src/text audit & verification suite
zedc check src/text/text_audit_test.zed

# Run the full src/text verification suite (with stdio, clock, log capabilities)
zedc run src/text/text_audit_test.zed
```
