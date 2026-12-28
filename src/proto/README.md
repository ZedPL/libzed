# `libzed::proto` — Strict RFC 8259 JSON-RPC 2.0 & Zero-Allocation Protobuf Wire Codecs

`libzed::proto` (`src/proto/`) implements pure-Zed wire protocols for **JSON-RPC 2.0**
(strict RFC 8259 iterative JSON validation plus `Content-Length` LSP and NDJSON stdio framing)
and **Protocol Buffers** (Wolaz single-pass reverse encoder, Buffa zero-copy borrowed-view
decoder, fused single-pass varint aggregations, and 1/2-byte varint fast paths).

- **Package path:** `libzed::proto` (`src.proto.*`)
- **Capabilities:** `PortCaps = []` (zero ambient capabilities; zero grants required in `zed.manifest`)
- **Key design invariants:**
  - **Strictly iterative & bounded JSON-RPC:** `json_parse_strict` uses an explicit stack with a caller-supplied `max_depth` cap, rejects unpaired UTF-16 surrogates, leading-zero numbers, control characters, and trailing tokens, and `rpc_decode_frame` / `rpc_decode_frame_b` reject duplicate/smuggled `Content-Length` headers, oversized frames, and truncated payloads.
  - **Single-pass reverse Protobuf encoding (Wolaz):** `src.proto.protobuf_rev` emits nested messages and packed fields back-to-front into a single `[int]` buffer, then reverses once in-place via `O(N/2)` Perceus swaps (`pb_rev_finish`) — eliminating intermediate child buffers and `memmove`.
  - **Zero-copy borrowed wire views (Buffa):** `pb_decode_view`, `pb_scan_field_span`, and `pb_sum_repeated_varint_fused` inspect and aggregate fields directly over the wire buffer without allocating intermediate element arrays.

---

## 1. Quick Start — JSON-RPC 2.0 Framing (`Content-Length` & NDJSON)

Use `rpc_encode_frame` / `rpc_decode_frame` (or the `1 B/byte` `Bytes` variants
`rpc_encode_frame_b` / `rpc_decode_frame_b`) for LSP-style `Content-Length: <n>\r\n\r\n`
envelopes, and `rpc_decode_ndjson_line` for newline-delimited JSON-RPC (e.g. MCP stdio).

```zed
PortCaps = [];

import src.proto.json_rpc.{
    rpc_decode_frame,
    rpc_decode_ndjson_line,
    rpc_encode_frame,
    rpc_err_code_lookup_o1,
    rpc_err_method_not_found,
};

example_json_rpc_frame() -> (int, int) | #err(Utf8String) {
    // ASCII JSON body: {"jsonrpc":"2.0","id":1}
    body = [
        123, 34, 106, 115, 111, 110, 114, 112, 99, 34, 58, 34, 50, 46, 48, 34,
        44, 34, 105, 100, 34, 58, 49, 125,
    ];

    // Wrap with strict "Content-Length: 24\r\n\r\n" header and decode with caps
    framed = rpc_encode_frame(body);
    match rpc_decode_frame(framed, 4096, 32) {
        #malformedHeader -> #err("malformed header"),
        #frameTooLarge -> #err("frame too large"),
        #truncatedFrame -> #err("truncated frame"),
        #invalidJson -> #err("invalid json"),
        #nestingTooDeep -> #err("nesting too deep"),
        frame -> {
            // Also validate as a single NDJSON line and classify a standard error code
            nd_ok = match rpc_decode_ndjson_line(body, 4096, 32) {
                #frameTooLarge -> false,
                #invalidJson -> false,
                #nestingTooDeep -> false,
                s -> s.root_kind == 6,
            };
            cls = rpc_err_code_lookup_o1(rpc_err_method_not_found());
            if nd_ok { (frame.content_length, cls) } else { #err("ndjson failed") }
        },
    }
}
```

---

## 2. Wolaz Reverse Protobuf Encoding & Buffa Fused Decoding

Encode fields in reverse order into a single buffer (`pb_rev_packed_varints`, `pb_rev_varint_field`),
finalize with `pb_rev_finish`, and scan or sum fields directly from wire bytes without
allocating decoded element arrays.

```zed
import src.proto.protobuf.{
    pb_scan_field_span,
    pb_sum_repeated_varint_fused,
    pb_zigzag_decode,
    pb_zigzag_encode,
};
import src.proto.protobuf_rev.{
    pb_rev_finish,
    pb_rev_packed_varints,
    pb_rev_varint_field,
};

example_protobuf_roundtrip() -> (int, int) | #err(Utf8String) {
    // Encode field 2 (packed varints [10, 20, 30]) then field 1 (varint 42) in reverse order
    r0: [int] = [];
    match pb_rev_packed_varints(r0, 2, [10, 20, 30]) {
        #protoInvalidTag -> #err("bad tag"),
        #protoInvalidWireType -> #err("bad wire type"),
        #protoVarintOverflow -> #err("varint overflow"),
        r1 -> match pb_rev_varint_field(r1, 1, 42) {
            #protoInvalidTag -> #err("bad tag"),
            #protoInvalidWireType -> #err("bad wire type"),
            #protoVarintOverflow -> #err("varint overflow"),
            r2 -> {
                wire = pb_rev_finish(r2);
                // Zero-copy span scan + fused single-pass sum of field 2
                span_elems = match pb_scan_field_span(wire, 2, true) {
                    #protoTruncated -> -1,
                    #protoVarintOverflow -> -1,
                    #protoInvalidTag -> -1,
                    #protoInvalidWireType -> -1,
                    sp -> sp.elems,
                };
                match pb_sum_repeated_varint_fused(wire, 2) {
                    #protoTruncated -> #err("truncated"),
                    #protoVarintOverflow -> #err("overflow"),
                    #protoInvalidTag -> #err("bad tag"),
                    #protoInvalidWireType -> #err("bad wire"),
                    total -> {
                        // ZigZag round-trip check for signed sint64 values
                        zz_ok = pb_zigzag_decode(pb_zigzag_encode(-15)) == -15;
                        if zz_ok { (span_elems, total) } else { #err("zigzag mismatch") }
                    },
                }
            },
        },
    }
}
```

---

## 3. Public API Reference

### JSON-RPC 2.0 & Strict RFC 8259 (`src/proto/json_rpc.zed`)

| Symbol | Signature / Fields | Description |
|---|---|---|
| `JsonParseSummary` | `struct { root_kind: int, token_count: int, max_depth_seen: int }` | Structural summary (`root_kind`: `1=null..6=object`) |
| `RpcFrame` | `struct { content_length: int, body_start: int, body_end: int, summary: JsonParseSummary }` | Validated `Content-Length` frame span and JSON summary |
| `json_parse_strict` | `(bs: [int], max_depth: int) -> JsonParseSummary \| #invalidJson \| #nestingTooDeep` | Iterative RFC 8259 validator with explicit nesting cap |
| `rpc_encode_frame` / `rpc_encode_frame_b` | `(body: [int]) -> [int]` / `(body: Bytes) -> Bytes` | Prefixes JSON payload with `Content-Length: <len>\r\n\r\n` |
| `rpc_decode_frame` / `rpc_decode_frame_b` | `(raw, max_frame_bytes: int, max_depth: int) -> RpcFrame \| #malformedHeader \| #frameTooLarge \| #truncatedFrame \| #invalidJson \| #nestingTooDeep` | Parses and validates LSP `Content-Length` JSON-RPC frame |
| `rpc_decode_ndjson_line` | `(line: [int], max_frame_bytes: int, max_depth: int) -> JsonParseSummary \| #frameTooLarge \| #invalidJson \| #nestingTooDeep` | Validates a single NDJSON line (forbids embedded `\r`/`\n`) |
| `rpc_err_parse`, `rpc_err_invalid_request`, `rpc_err_method_not_found`, `rpc_err_invalid_params`, `rpc_err_internal` | `() -> int` | Standard JSON-RPC 2.0 error codes (`-32700`, `-32600`..`-32603`) |
| `rpc_err_code_lookup_o1` | `(code: int) -> int[1..=7]` | `O(1)` zero-allocation error-class classifier (`1..5` standard, `6` server `-32099..=-32000`, `7` custom) |

### Protobuf Wire Primitives & Buffa Scanners (`src/proto/protobuf.zed`)

| Symbol | Signature / Fields | Description |
|---|---|---|
| `PROTO_MAX_FIELD_NUM` | `536870911` (`2^29 - 1`) | Maximum legal Protobuf field number |
| `ProtoVarint` | `struct { value: int, next_off: int }` | Decoded base-128 varint and next byte offset |
| `ProtoTag` | `struct { field_num: int, wire_type: int, next_off: int }` | Decoded wire tag (`field_num`, `wire_type`, `next_off`) |
| `ProtoSliceView` | `struct { off: int, len: int, next_off: int }` | Zero-copy borrowed length-delimited slice `[off, off + len)` |
| `ProtoFieldSpan` | `struct { first_off: int, end_off: int, records: int, elems: int }` | Zero-copy span summary of matching wire fields |
| `pb_zigzag_encode` / `pb_zigzag_decode` | `(v: int) -> int` / `(u: int) -> int` | Signed `sint32`/`sint64` ZigZag conversion |
| `pb_make_tag` | `(field_num: int, wire_type: int) -> int \| #protoInvalidTag \| #protoInvalidWireType` | Encodes `(field_num << 3) \| wire_type` (rejects reserved `19000..=19999`) |
| `pb_varint_len` / `pb_packed_varints_len` | `(val: int) -> int` / `(vals: [int]) -> int` | Exact base-128 varint byte length (`1..=10`) / packed total length |
| `pb_encode_varint_into` | `(out: [int], val: int) -> [int] \| #protoVarintOverflow` | Forward base-128 varint encoder with 1/2-byte fast paths |
| `pb_decode_varint` | `(buf: [int], off: int) -> ProtoVarint \| #protoTruncated \| #protoVarintOverflow` | Base-128 varint decoder (`<= 10` bytes, 10th byte `<= 1`) |
| `pb_decode_tag` | `(buf: [int], off: int) -> ProtoTag \| #protoTruncated \| #protoVarintOverflow \| #protoInvalidTag \| #protoInvalidWireType` | Decodes and validates wire tag |
| `pb_decode_view` | `(buf: [int], off: int) -> ProtoSliceView \| #protoTruncated \| #protoVarintOverflow` | Returns zero-copy slice view of a length-delimited field |
| `pb_count_packed_varints` / `pb_sum_packed_varints_fused` | `(buf: [int], start: int, end_off: int) -> ...` | Counts or sums packed varints directly over `[start, end_off)` |
| `pb_scan_field_span` | `(buf: [int], target_field: int, packed: bool) -> ProtoFieldSpan \| ...` | Scans message wire bytes for `target_field` without copying |
| `pb_sum_repeated_varint_fused` | `(buf: [int], target_field: int) -> int \| ...` | Fused single-pass sum over repeated (packed or unpacked) varint fields |

### Wolaz Single-Pass Reverse Encoder (`src/proto/protobuf_rev.zed`)

| Symbol | Signature | Description |
|---|---|---|
| `pb_rev_varint_fast` | `(rev: [int], val: int) -> [int]` | Infallible reverse varint encoder for pre-validated `0 <= val < 2^64` |
| `pb_rev_tag_varint_fast` / `pb_rev_len_header_fast` | `(rev: [int], tag: int, val_or_len: int) -> [int]` | Infallible hot-loop reverse tag+varint / length-delimited framing |
| `pb_rev_varint` / `pb_rev_varint_field` | `(rev: [int], ...) -> [int] \| ...` | Checked reverse varint / varint field encoders |
| `pb_rev_fixed32` / `pb_rev_fixed64` | `(rev: [int], val) -> [int]` / `(rev: [int], lo32, hi32) -> [int]` | Little-endian fixed32 / fixed64 reverse encoders |
| `pb_rev_bytes` | `(rev: [int], src: [int]) -> [int]` | Appends raw payload bytes in reverse order |
| `pb_rev_len_header` | `(rev: [int], field_num: int, payload_len: int) -> [int] \| ...` | Writes checked length-delimited header in `O(1)` right after child payload |
| `pb_rev_packed_varints` | `(rev: [int], field_num: int, vals: [int]) -> [int] \| ...` | Single-pass reverse encoder for packed repeated varints |
| `pb_rev_finish` | `(rev: [int]) -> [int]` | Reverses `rev` in-place via `O(N/2)` Perceus swaps into canonical wire bytes |

---

## 4. Submodule & Contents Map (`src/proto/`)

All `10` `.zed` files inside `src/proto/`:

| Module | Role | Key Exports |
|---|---|---|
| `src/proto/json_rpc.zed` | JSON-RPC 2.0 & strict JSON facade | `JsonParseSummary`, `RpcFrame`, `json_parse_strict`, `rpc_{encode,decode}_frame{,_b}`, `rpc_decode_ndjson_line`, `rpc_err_*`, `rpc_err_code_lookup_o1` |
| `src/proto/json_rpc/json_parser.zed` | Iterative RFC 8259 scanner & parser | `JsonScanErr`, `jr_get`, `json_parse_strict_core` |
| `src/proto/json_rpc/framing.zed` | LSP `Content-Length` & NDJSON framing | `HdrScanErr`, `rpc_find_header_sep{,_b}`, `rpc_parse_headers`, `rpc_encode_frame_{bytes,b_impl}`, `rpc_is_single_line{,_b}` |
| `src/proto/protobuf.zed` | Protobuf wire codec & Buffa views | `PROTO_MAX_FIELD_NUM`, `ProtoVarint`, `ProtoTag`, `ProtoSliceView`, `ProtoFieldSpan`, `pb_zigzag_*`, `pb_make_tag`, `pb_{encode,decode}_varint*`, `pb_decode_{tag,view}`, `pb_scan_field_span`, `pb_sum_*_fused` |
| `src/proto/protobuf_rev.zed` | Wolaz reverse Protobuf encoder | `pb_rev_{varint,tag_varint,len_header}_fast`, `pb_rev_{varint,varint_field,fixed32,fixed64,bytes,len_header,packed_varints,finish}` |
| `src/proto/parity_driver.zed` | 4-way differential parity driver | `main` (emits bit-identical `1111` across `--opt off`, `--opt release`, and AOT) |
| `src/proto/proto_audit_test.zed` | Security, RFC 8259 & PMU audit suite | `test_proto_rpc_framing_smuggling_guards`, `test_proto_rpc_bytes_framing`, `test_proto_json_rfc8259_edge_cases`, `test_proto_ndjson_guards`, `bench_*` |
| `src/proto/protobuf_wolaz_buffa_test.zed` | Wolaz + Buffa parity & PMU benchmark suite | `test_wolaz_reverse_matches_naive_forward_exact`, `test_zigzag_varint_tag_and_fixed_edges`, `test_buffa_zero_copy_view_span_and_fused_sum`, `test_rar_and_xz_varint_fast_paths_and_errors`, `bench_*`, `main` |
| `src/proto/tests/json_rpc_coverage_tests.zed` | JSON-RPC branch & function coverage tests | `test_json_rpc_facade_branches`, `test_json_rpc_framing_branches`, `test_json_parser_full_branches`, `test_proto_parity_driver` |
| `src/proto/tests/protobuf_coverage_tests.zed` | Protobuf branch & function coverage tests | `test_protobuf_primitives_and_tags`, `test_protobuf_scanners_and_skip`, `test_protobuf_rev_full_branches` |

---

## 5. Running Tests

From the `libzed` repository root:

```bash
# Type-check test suites and parity drivers
zedc check src/proto/tests/json_rpc_coverage_tests.zed
zedc check src/proto/tests/protobuf_coverage_tests.zed
zedc check src/proto/proto_audit_test.zed
zedc check src/proto/protobuf_wolaz_buffa_test.zed
zedc check src/proto/parity_driver.zed

# Run unit & security audit test suites
zedc test src/proto/tests/json_rpc_coverage_tests.zed
zedc test src/proto/tests/protobuf_coverage_tests.zed
zedc test src/proto/proto_audit_test.zed
zedc test src/proto/protobuf_wolaz_buffa_test.zed

# Run executable parity drivers
zedc run src/proto/parity_driver.zed
zedc run src/proto/protobuf_wolaz_buffa_test.zed
```
