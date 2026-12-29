# `libzed::codec` — Binary, Text, Checksum, Compression, Archive & Constant-Stack Wire Codecs

`libzed::codec` (`src/codec/`) is the comprehensive pure-Zed serialization, checksum,
compression, archive, and constant-stack wire-codec suite inside `libzed`.

- **Package path:** `libzed::codec` (`src.codec.*`)
- **Capabilities:** `PortCaps = []` (zero ambient capabilities; zero grants required in `zed.manifest`)
- **Key design invariants:**
  - **Fail-closed resource & security guards:** Every compression and archive unpacker enforces explicit uncompressed byte ceilings (`max_out` / `max_uncompressed_bytes`), compression-ratio caps (`max_compression_ratio`, anti-zip-bomb), and member counts (`max_entry_count`), while `archive_validate_path` rejects empty paths, `..` traversal, leading `/`, backslashes, NUL bytes, and ASCII control characters.
  - **Zero-realloc reverse & constant-stack encoding:** `RevBytesWriter` (`src.codec.base`) and `ProvenBuf` / `LazyView` / `ComplementSpans` (`src.codec.const_stack.*`) support single-pass reverse encoding with `maxWireBytes` bounds proofs and zero-copy unknown-field preservation.
  - **`1 B/byte` `Bytes` & `[int]` dual support:** Core CRC, Hex/Base64, reverse writers, and compression sniffers operate over both `[int]` byte arrays and compact `1 B/byte` `Bytes`.

---

## 1. Quick Start — Binary Streams, Hex/Base64, JSON & CSV (`src.codec.base`)

`src/codec/base.zed` provides lossless `BinWriter`/`BinReader` (fixed-width endian integers,
ULEB128/SLEB128, length-prefixed buffers, and magic+version frames with base-offset `BadEncoding`
diagnostics), `RevBytesWriter`, strict RFC 4648 Hex & Base64, streaming `JsonWriter`, and RFC 4180 CSV.

```zed
PortCaps = [];

import src.codec.base.{
    base64_decode_u8,
    base64_encode_u8,
    bin_read_frame,
    bin_read_uleb128,
    bin_reader_new,
    bin_write_frame,
    bin_write_uleb128,
    bin_writer_finish,
    bin_writer_new,
    hex_encode_u8,
    json_begin_obj,
    json_end_obj,
    json_field_int,
    json_field_str,
    json_finish,
    json_new,
};

example_base_codecs() -> (Utf8String, int) | #err(Utf8String) {
    // 1. Magic + version binary frame containing a ULEB128 integer
    magic = [90, 69, 68, 49]; // "ZED1"
    inner = bin_writer_finish(bin_write_uleb128(bin_writer_new(), 300));
    framed = bin_writer_finish(bin_write_frame(bin_writer_new(), magic, 1, inner));

    val = match bin_read_frame(bin_reader_new(framed, 0), magic, 1) {
        #badEncoding(_, _, _) -> -1,
        (_, payload) -> match bin_read_uleb128(bin_reader_new(payload, 0)) {
            #badEncoding(_, _, _) -> -1,
            (_, v) -> v,
        },
    };

    // 2. Hex & Base64 encoding/decoding + streaming JsonWriter
    hex_str = hex_encode_u8(inner);
    b64_str = base64_encode_u8(inner);
    b64_ok = match base64_decode_u8([100, 71, 86, 122, 100, 65, 61, 61]) { // "dGVzdA==" -> "test"
        #badEncoding(_, _, _) -> false,
        decoded -> decoded.len == 4,
    };
    doc = json_finish(
        json_end_obj(
            json_field_int(
                json_field_str(json_begin_obj(json_new()), "hex", hex_str),
                "b64_len",
                b64_str.len,
            ),
        ),
    );
    if val == 300 && b64_ok { (doc, val) } else { #err("frame decode failed") }
}
```

---

## 2. Compression & Unified Container Archives (`compress`, `archive`)

`src/codec/compress.zed` provides a unified facade over pure-Zed `gzip`, `bzip2`, `xz`, and raw
`deflate` (including two-stage `CodecPipeline` composition and magic auto-detection).
`src/codec/archive.zed` provides transparent container packing/unpacking across `.tar`,
`.tar.gz`, `.tar.bz2`, `.tar.xz`, `.zip`, and `.rar` (RAR4/RAR5).

```zed
import src.codec.archive.{
    ARCH_TAR_GZ,
    ARCH_ZIP,
    archive_find_entry,
    archive_pack,
    archive_unpack_auto,
    detect_archive,
};
import src.codec.archive_base.{ArchiveEntry, archive_limits_default};
import src.codec.compress.{
    COMP_GZIP,
    COMP_XZ,
    comp_decode_auto,
    comp_encode,
    comp_pipeline_decode,
    comp_pipeline_encode,
    comp_then,
};

example_compress_and_archive() -> (int, int) | #err(Utf8String) {
    // 1. Two-stage compression pipeline (outer gzip over inner xz)
    sample = [104, 101, 108, 108, 111, 32, 122, 101, 100, 112, 108]; // "hello zedpl"
    pipe = comp_then(COMP_GZIP(), COMP_XZ());
    comp_ok = match comp_pipeline_encode(pipe, sample) {
        #unsupportedCompression -> false,
        wire -> match comp_pipeline_decode(pipe, wire, 65536, 100) {
            #unsupportedCompression -> false,
            #badGzip -> false,
            #badBzip2 -> false,
            #badXz -> false,
            #badDeflate -> false,
            #corruptChecksum -> false,
            #limitExceeded -> false,
            out -> out.len == sample.len,
        },
    };

    // 2. Pack a .tar.gz archive, auto-detect, unpack with ArchiveLimits, and look up an entry
    path = [100, 111, 99, 115, 47, 104, 105, 46, 116, 120, 116]; // "docs/hi.txt"
    entries = [ArchiveEntry(path:, data: sample, is_dir: false)];
    match archive_pack(ARCH_TAR_GZ(), entries) {
        #unsafeArchivePath -> #err("unsafe path"),
        #unsupportedArchive -> #err("unsupported archive"),
        #unsupportedCompression -> #err("unsupported compression"),
        #limitExceeded -> #err("limit exceeded"),
        blob -> {
            kind = detect_archive(blob);
            match archive_unpack_auto(blob, archive_limits_default()) {
                #unsupportedArchive -> #err("unsupported archive"),
                #unsupportedCompression -> #err("unsupported compression"),
                #unsupportedMethod -> #err("unsupported method"),
                #unsupportedRarMethod -> #err("unsupported rar method"),
                #encryptedArchive -> #err("encrypted archive"),
                #badGzip -> #err("bad gzip"),
                #badBzip2 -> #err("bad bzip2"),
                #badXz -> #err("bad xz"),
                #badDeflate -> #err("bad deflate"),
                #badTar -> #err("bad tar"),
                #badZip -> #err("bad zip"),
                #badRar -> #err("bad rar"),
                #corruptChecksum -> #err("corrupt checksum"),
                #unsafeArchivePath -> #err("unsafe path"),
                #limitExceeded -> #err("limit exceeded"),
                unpacked -> match archive_find_entry(unpacked, path) {
                    #notFound -> #err("entry not found"),
                    found -> if comp_ok { (kind, found.len) } else { #err("comp mismatch") },
                },
            }
        },
    }
}
```

---

## 3. Constant-Stack Wire Codec & Zero-Copy Lazy Views (`src.codec.const_stack`)

`src/codec/const_stack/` discharges `#bufferFull` statically via exact `schema_max_wire_bytes`
refinement bounds, encodes in a single reverse pass (`ProvenBuf`), scans wire fields lazily
into `FieldSpan` slices (`LazyView`), and preserves unknown fields at zero payload-copy cost
via `ComplementSpans`.

```zed
import src.codec.const_stack.facade.{
    const_stack_buf_for_schema,
    const_stack_scan_all,
};
import src.codec.const_stack.lazy_view.{
    view_decode_varint,
    view_get_last_span,
};
import src.codec.const_stack.max_wire_bytes.{
    proven_buf_finish_bytes,
    proven_write_varint_field,
};
import src.codec.const_stack.types.{FieldBound};

example_const_stack() -> int | #err(Utf8String) {
    bounds: [FieldBound] = [#varintBound(1, 0, 1000), #varintBound(2, 0, 1000)];
    match const_stack_buf_for_schema(bounds) {
        #bufferFull -> #err("buffer full"),
        pb0 -> {
            // Single-pass reverse emission (field 2 then field 1)
            pb1 = proven_write_varint_field(pb0, 2, 77);
            pb2 = proven_write_varint_field(pb1, 1, 123);
            wire = proven_buf_finish_bytes(pb2);

            // Scan with field 1 known; field 2 is preserved in v.unknown (ComplementSpans)
            match const_stack_scan_all(wire, [1]) {
                #bufferFull -> #err("buffer full"),
                #truncated -> #err("truncated"),
                #invalidTag -> #err("invalid tag"),
                #invalidWireType -> #err("invalid wire type"),
                #varintOverflow -> #err("varint overflow"),
                #groupMismatch -> #err("group mismatch"),
                #nestingTooDeep -> #err("nesting too deep"),
                #invalidSpan -> #err("invalid span"),
                v -> match view_get_last_span(v, 1) {
                    #notFound -> #err("field 1 not found"),
                    sp -> match view_decode_varint(v, sp) {
                        #bufferFull -> #err("buffer full"),
                        #truncated -> #err("truncated"),
                        #invalidTag -> #err("invalid tag"),
                        #invalidWireType -> #err("invalid wire type"),
                        #varintOverflow -> #err("varint overflow"),
                        #groupMismatch -> #err("group mismatch"),
                        #nestingTooDeep -> #err("nesting too deep"),
                        #invalidSpan -> #err("invalid span"),
                        val -> val,
                    },
                },
            }
        },
    }
}
```

---

## 4. Public API Reference

### Binary, Text & Reverse Stream Codecs (`src/codec/base.zed`)

| Symbol | Signature / Purpose |
|---|---|
| `BinWriter` / `BinReader` | Value-threaded forward binary writer and offset-tracking reader |
| `bin_writer_new()`, `bin_writer_len(w)`, `bin_writer_finish(w)` | Creates, measures, and finalizes a `BinWriter` -> `[int]` |
| `bin_write_{u8,u16,u32,u64,uleb128,sleb128,raw_u8,len_prefixed,frame}` | Appends endian integers, varints, length-prefixed slices, or magic+version frames |
| `bin_reader_new(data, base_offset)`, `bin_reader_remaining(r)`, `bin_reader_base_pos(r)` | Initializes reader with base offset for exact `BadEncoding` diagnostics |
| `bin_read_{u8,u16,u32,u64,uleb128,sleb128,exact,len_prefixed,frame}` | Reads typed values -> `(BinReader, T) \| BadEncoding` |
| `RevBytesWriter`, `rev_writer_new()`, `rev_writer_len(w)`, `rev_write_{u8,u16,u32,u64,uleb128,raw_u8,bytes,len_prefixed,len_prefixed_bytes}`, `rev_writer_finish{,_bytes}` | Single-pass zero-realloc reverse byte encoder emitting `[int]` or `Bytes` |
| `hex_{encode,decode}_{u8,b}`, `base64_{encode,decode}_{u8,b}` | Strict RFC 4648 Hex and Base64 codecs over `[int]` and `Bytes` |
| `JsonWriter`, `json_{new,finish,begin_obj,end_obj,begin_arr,end_arr,field_key,val_str,val_int,val_bool,val_null,field_str,field_int,field_bool,field_null}`, `json_escape_{u8,str}` | Streaming RFC 8259 JSON builder and string/byte escaper |
| `csv_encode_{field,row}_u8` | RFC 4180 CSV field and row encoder |

### Checksums & Byte Utilities (`src/codec/crc.zed`)

| Symbol | Signature / Purpose |
|---|---|
| `Crc64` | `struct { hi: int, lo: int }` (exact 64-bit CRC split across two 32-bit halves) |
| `crc32_ieee{,_slice,_update,_table}`, `crc32_ieee_bytes{,_slice,_update}` | Standard IEEE 802.3 CRC-32 (`0xEDB88320`, used by GZIP/ZIP/XZ/RAR5) |
| `crc32_msb{,_slice,_table,_bytes}` | MSB-first CRC-32 (`0x04C11DB7`, used by BZIP2) |
| `crc64_ecma{,_slice}`, `crc64_push_le`, `crc64_eq` | ECMA-182 CRC-64 (used by `.xz` streams) |
| `adler32`, `adler32_bytes` | RFC 1950 Adler-32 checksum |
| `codec_u8_to_bytes`, `codec_bytes_to_u8`, `codec_bytes_join`, `codec_{u16,u32}_{le,be}`, `codec_push_{u16,u32}_{le,be}` | `Bytes` <-> `[int]` conversions and LE/BE integer helpers |

### Compression Codecs (`compress`, `deflate`, `gzip`, `bzip2`, `lzma2`, `xz`)

| Module | Key Functions & Types |
|---|---|
| `src/codec/compress.zed` | `CompKind` (`#none \| #gzip \| #bzip2 \| #xz \| #deflate`), `COMP_KIND_BIMAP`, `COMP_{NONE,GZIP,BZIP2,XZ,DEFLATE}()`, `CodecPipeline`, `detect_compression{,_bytes}`, `comp_encode`, `comp_decode_{limited,auto}`, `comp_then`, `comp_pipeline_{encode,decode}` |
| `src/codec/deflate.zed` | `DeflateOut { bytes, next_pos }`, `def_compress(data)`, `def_inflate(data, start_pos, max_out)` |
| `src/codec/deflate_huff.zed` | `DefBitR`, `DefBitW`, `DefHuff`, `def_br_{bits,align}`, `def_bw_put`, `def_build_huff`, `def_decode_sym`, `def_fixed_{lit,dist}_huff`, `def_read_dynamic_huffs` |
| `src/codec/gzip.zed` | `gz_encode(data)`, `gz_decode(data)`, `gz_decode_limited(data, max_out, max_ratio)` |
| `src/codec/bzip2.zed` & `bzip2_dec.zed` | `BzBitW`, `BzBitR`, `BzHuff`, `bz2_encode(data)`, `bz2_decode(data)`, `bz2_decode_limited(data, max_out, max_ratio)` |
| `src/codec/lzma2.zed` | `LzmaRc`, `Lzma2Out`, `LzmaState`, `Lzma2Loop`, `lzma2_decode(data, start_pos, max_out)` |
| `src/codec/xz.zed` | `xz_encode(data)`, `xz_decode(data)`, `xz_decode_limited(data, max_out, max_ratio)` |

### Container Archives (`archive_base`, `archive`, `tar`, `zip`, `rar`, `rar_lzss`)

| Module | Key Functions & Types |
|---|---|
| `src/codec/archive_base.zed` | `ArchiveLimits { max_uncompressed_bytes, max_compression_ratio, max_entry_count }`, `ArchiveEntry { path, data, is_dir }`, `archive_limits_default()`, `archive_validate_path`, `archive_ratio_ok`, `archive_effective_max_out`, `archive_hash_path`, `archive_trim_nul` |
| `src/codec/archive.zed` | `ARCH_{UNKNOWN,TAR,ZIP,RAR4,RAR5,TAR_GZ,TAR_BZ2,TAR_XZ}()`, `detect_archive`, `archive_pack`, `archive_unpack_auto`, `arch_tar_wrapped_{pack,unpack}`, `archive_find_entry` |
| `src/codec/tar.zed` | `TarScan`, `tar_pack`, `tar_pack_single`, `tar_unpack`, `tar_unpack_default` (POSIX ustar, PAX `x`/`g`, GNU `L`, V7) |
| `src/codec/zip.zed` | `ZipEntryMeta`, `ZipIndex`, `zip_open` (`O(1)` hash index), `zip_lookup_index`, `zip_extract_at`, `zip_unpack`, `zip_unpack_default`, `zip_pack`, `zip_pack_single` (Stored + DEFLATE, ZIP64) |
| `src/codec/rar.zed` & `rar_lzss.zed` | `rar_unpack`, `rar_unpack_default` (RAR4 Stored + RAR5 Stored/Method 1..5), `rar5_pack_{stored,lzss,single_lzss}`, `RarBitR`, `RarHuff`, `rar5_{unpack,encode}_huff_lzss*`, `rar5_frame_lzss_block` |

### Constant-Stack Wire Codecs (`src/codec/const_stack/`)

| Module | Key Functions & Types |
|---|---|
| `const_stack/types.zed` | `WireType`, `WIRE_TYPE_ID`, `ConstStackError`, `WireRange`, `FieldSpan`, `ComplementSpans`, `FieldBound`, `wire_type_{to,from}_id`, `wire_range_*`, `complement_spans_*` |
| `const_stack/max_wire_bytes.zed` | `ProvenBuf`, `uleb128_max_bytes_for_u64`, `varint_max_bytes_interval`, `zigzag_{encode,decode}_i64`, `zigzag_max_bytes_interval`, `tag_wire_bytes`, `{field,schema}_max_wire_bytes`, `proven_buf_{new,written,remaining,finish,finish_bytes}`, `proven_write_*`, `checked_write_u8` |
| `const_stack/lazy_view.zed` | `LazyView`, `lazy_view_scan`, `view_get_last_span`, `view_decode_{varint,zigzag,fixed32,fixed64}`, `view_slice_payload_bytes`, `compute_complement_spans`, `verify_complement_partition`, `proven_write_complement_spans`, `roundtrip_patch_varint_field` |
| `const_stack/facade.zed` | `const_stack_scan_all(data, known_fields)`, `const_stack_buf_for_schema(bounds)` |

---

## 5. Submodule & Contents Map (`src/codec/`)

All `63` `.zed` files inside `src/codec/`:

| Layer | Modules | Responsibilities |
|---|---|---|
| **Declarative Codec Layers** (3) | `layer.zed`, `bin_layers.zed`, `text_layers.zed` | `CodecLayer`/`CodecError`/`InvertibilityTier` algebra (`then`/`encode`/`decode`/`via`), `Endian`/`BinWidth`/`bin_*` binary/archive layers, and `utf8Text`/`lines`/`csv`/`tsv`/`escaped` text layers (`PortCaps = []`) |
| **Base & Text** (4) | `base.zed`, `base/bin_ops.zed`, `base/rev_writer.zed`, `base/text_enc.zed` | `BinWriter`/`BinReader`, `RevBytesWriter`, `JsonWriter`, Hex/Base64/CSV kernels |
| **Checksums** (1) | `crc.zed` | IEEE CRC-32, MSB CRC-32, ECMA CRC-64, Adler-32, `Bytes`/LE/BE utilities |
| **DEFLATE & GZIP** (8) | `deflate.zed`, `deflate/compress.zed`, `deflate/inflate.zed`, `deflate_huff.zed`, `deflate_huff/bits.zed`, `deflate_huff/dynamic.zed`, `deflate_huff/tables.zed`, `gzip.zed` | RFC 1951 DEFLATE encoder/inflater, LSB bitstreams & Huffman tables, RFC 1952 multi-member GZIP |
| **BZIP2** (8) | `bzip2.zed`, `bzip2/encode.zed`, `bzip2/transform.zed`, `bzip2_dec.zed`, `bzip2_dec/bits.zed`, `bzip2_dec/block.zed`, `bzip2_dec/bwt.zed`, `bzip2_dec/tables.zed` | Canonical `BZh9` encoder (RLE1/BWT/MTF/Huffman) and full multi-block decoder |
| **LZMA2 & XZ** (7) | `lzma2.zed`, `lzma2/chunk.zed`, `lzma2/rc.zed`, `lzma2/stream.zed`, `xz.zed`, `xz/block.zed`, `xz/vli_check.zed` | LZMA1 11-bit adaptive range decoder, LZMA2 chunk codec, `.xz` v1.0.4 stream framing & VLI/checks |
| **Compression Facade** (1) | `compress.zed` | Unified `CompKind` facade, magic sniffing, two-stage `CodecPipeline` |
| **Archives: Base & Unified** (2) | `archive_base.zed`, `archive.zed` | `ArchiveLimits`, `ArchiveEntry`, path-traversal validator, unified `archive_pack`/`archive_unpack_auto` |
| **Archives: TAR** (2) | `tar.zed`, `tar/header.zed` | POSIX ustar / PAX (`x`/`g`) / GNU longname (`L`) / V7 reader and canonical ustar packer |
| **Archives: ZIP** (3) | `zip.zed`, `zip/headers.zed`, `zip/pack.zed` | PKZIP + ZIP64 reader, `O(1)` `ZipIndex` lookup, Stored/DEFLATE packer |
| **Archives: RAR** (6) | `rar.zed`, `rar/vint.zed`, `rar/rar4.zed`, `rar/rar5_dec.zed`, `rar_lzss.zed`, `rar_lzss/encode.zed` | RAR4 Stored + RAR5 Stored/Method 1..5 LZSS+Huffman extractor and canonical RAR5 packer |
| **Constant-Stack Wire** (7) | `const_stack/facade.zed`, `const_stack/types.zed`, `const_stack/max_wire_bytes.zed`, `const_stack/lazy_view.zed`, `const_stack/const_stack_test.zed`, `const_stack/parity_driver.zed`, `const_stack/bench_pmu.zed` | `maxWireBytes` proofs, `ProvenBuf`, zero-copy `LazyView`, `ComplementSpans`, tests, parity & PMU bench |
| **Audit & Parity** (2) | `codec_audit_test.zed`, `codec_audit_parity.zed` | Security/soundness regression tests and 4-way differential parity driver |
| **Unit Test Suites** (12) | `tests/base_codec_tests.zed`, `tests/bzip2_all_tests.zed`, `tests/const_stack_extra_tests.zed`, `tests/core_codec_tests.zed`, `tests/deflate_gzip_tests.zed`, `tests/lzma2_tests.zed`, `tests/lzma2_extra_tests.zed`, `tests/rar_all_tests.zed`, `tests/tar_all_tests.zed`, `tests/xz_tests.zed`, `tests/zip_all_tests.zed`, `tests/zip_extra_tests.zed` | Per-subsystem `>= 95%` branch & function coverage unit tests |

---

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check and run core, base, compression, and archive unit test suites
zedc check src/codec/tests/base_codec_tests.zed && zedc test src/codec/tests/base_codec_tests.zed
zedc check src/codec/tests/core_codec_tests.zed && zedc test src/codec/tests/core_codec_tests.zed
zedc check src/codec/tests/deflate_gzip_tests.zed && zedc test src/codec/tests/deflate_gzip_tests.zed
zedc check src/codec/tests/bzip2_all_tests.zed && zedc test src/codec/tests/bzip2_all_tests.zed
zedc check src/codec/tests/lzma2_tests.zed && zedc test src/codec/tests/lzma2_tests.zed
zedc check src/codec/tests/lzma2_extra_tests.zed && zedc test src/codec/tests/lzma2_extra_tests.zed
zedc check src/codec/tests/xz_tests.zed && zedc test src/codec/tests/xz_tests.zed
zedc check src/codec/tests/tar_all_tests.zed && zedc test src/codec/tests/tar_all_tests.zed
zedc check src/codec/tests/zip_all_tests.zed && zedc test src/codec/tests/zip_all_tests.zed
zedc check src/codec/tests/zip_extra_tests.zed && zedc test src/codec/tests/zip_extra_tests.zed
zedc check src/codec/tests/rar_all_tests.zed && zedc test src/codec/tests/rar_all_tests.zed

# Type-check and run constant-stack, security audit, and parity suites
zedc check src/codec/const_stack/const_stack_test.zed && zedc test src/codec/const_stack/const_stack_test.zed
zedc check src/codec/tests/const_stack_extra_tests.zed && zedc test src/codec/tests/const_stack_extra_tests.zed
zedc check src/codec/codec_audit_test.zed && zedc test src/codec/codec_audit_test.zed
zedc check src/codec/const_stack/bench_pmu.zed && zedc test src/codec/const_stack/bench_pmu.zed

# Run executable 4-way differential parity drivers
zedc check src/codec/codec_audit_parity.zed && zedc run src/codec/codec_audit_parity.zed
zedc check src/codec/const_stack/parity_driver.zed && zedc run src/codec/const_stack/parity_driver.zed
```
