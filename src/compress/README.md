# `libzed::compress` — Pure-Zed Streaming LZ4 & Zstandard Codecs

`libzed::compress` (`src/compress/`) provides pure-Zed, streaming **LZ4** (block & frame format)
and **Zstandard** (RFC 8878 raw, RLE, and compressed literal+sequence blocks & frames) codecs
backed by a shared power-of-2 history ring buffer and **XXH32** checksum engine.

- **Package path:** `libzed::compress` (`src.compress.*`)
- **Capabilities:** `PortCaps = []` (zero ambient capabilities; zero grants required in `zed.manifest`)
- **Key design invariants:**
  - **`RC == 1` in-place history windows:** `RingBuf` uses power-of-2 bitmask indexing so literal and match copies update the sliding window in-place under ZedPL's Perceus memory model.
  - **Fail-closed decompression & anti-bomb caps:** Every decoder (`lz4_decompress_block`, `lz4_decode_frame`, `zstd_decode_block_stream`, `zstd_decode_frame`) takes an explicit `max_out` byte ceiling and returns closed error unions (`Lz4Error`, `ZstdError`) on bad magic, reserved header bits, invalid back-reference offsets, truncated streams, checksum mismatches, or output overflow.
  - **`O(1)` zero-allocation RFC 8878 tables:** Literal-length (`0..=35`) and match-length (`0..=52`) baselines and extra-bit widths are computed in constant time without heap tables.

---

## 1. Quick Start — LZ4 Frame Round-Trip

Use `lz4_encode_frame` and `lz4_decode_frame` for full LZ4 Frame Format framing (magic
`0x184D2204`, header checksum, multi-block streaming with automatic uncompressed fallback,
`EndMark`, and full XXH32 content checksum), or `lz4_compress_block` / `lz4_decompress_block`
for raw blocks.

```zed
PortCaps = [];

import src.compress.lz4_frame.{
    lz4_compress_block,
    lz4_decode_frame,
    lz4_decompress_block,
    lz4_encode_frame,
};

example_lz4_roundtrip() -> int | #err(Utf8String) {
    // Repetitive 64-byte payload
    payload = loop i {
        initial .bs: [int] = [];
        while i < 64;
        bs' = bs.push(65 + i mod 4);
    }.bs;

    // Raw LZ4 block round-trip
    block = lz4_compress_block(payload);
    block_ok = match lz4_decompress_block(block, 1024) {
        #badMagic -> false,
        #badHeader -> false,
        #headerChecksumMismatch -> false,
        #corruptBlock -> false,
        #truncated -> false,
        #checksumMismatch -> false,
        #outputOverflow -> false,
        decoded -> decoded.len == payload.len,
    };

    // Full LZ4 frame round-trip (magic + header checksum + XXH32 content checksum)
    frame = lz4_encode_frame(payload);
    match lz4_decode_frame(frame, 1024) {
        #badMagic -> #err("bad magic"),
        #badHeader -> #err("bad header"),
        #headerChecksumMismatch -> #err("header checksum mismatch"),
        #corruptBlock -> #err("corrupt block"),
        #truncated -> #err("truncated"),
        #checksumMismatch -> #err("checksum mismatch"),
        #outputOverflow -> #err("output overflow"),
        out -> if block_ok { out.len } else { #err("block mismatch") },
    }
}
```

---

## 2. Streaming Zstandard Blocks & Frames

`src/compress/zstd_block.zed` supports RFC 8878 Raw (`block_type = 0`), RLE (`block_type = 1`),
and Compressed (`block_type = 2`, Raw/RLE literals + RLE-mode sequences with repeat offsets
`[1, 4, 8]`) blocks, wrapped into checksummed frames (`0xFD2FB528` + XXH32).

```zed
import src.compress.zstd_block.{
    ZstdSeq,
    zstd_decode_frame,
    zstd_encode_compressed_block,
    zstd_encode_frame,
    zstd_encode_raw_block,
    zstd_encode_rle_block,
};

example_zstd_frame() -> int | #err(Utf8String) {
    // Encode "ABCDABCD" via a single Compressed block: 4 literals + 1 match (offset 4 -> offset_val 7, ml 4)
    lits = [65, 66, 67, 68];
    seqs = [ZstdSeq(lit_len: 4, offset_val: 7, match_len: 4)];
    blk = zstd_encode_compressed_block(lits, false, seqs, true);
    expected = [65, 66, 67, 68, 65, 66, 67, 68];

    // Wrap into a checksummed Zstd frame and decode with an explicit output cap
    frame = zstd_encode_frame(blk, expected);
    match zstd_decode_frame(frame, 1024) {
        #badMagic -> #err("bad magic"),
        #badHeader -> #err("bad header"),
        #corruptBlock -> #err("corrupt block"),
        #badLitHeader -> #err("bad literal header"),
        #badSequence -> #err("bad sequence"),
        #badOffset -> #err("bad offset"),
        #truncated -> #err("truncated"),
        #checksumMismatch -> #err("checksum mismatch"),
        #outputOverflow -> #err("output overflow"),
        out -> out.len,
    }
}
```

### Shared Ring Buffer & XXH32 Checksums (`src/compress/ring_xxh32.zed`)

```zed
import src.compress.ring_xxh32.{
    copy_literals_ring,
    copy_match_ring,
    ring_new,
    xxh32,
};

example_ring_and_xxh32() -> (int, int) | #badOffset {
    r0 = ring_new(64);
    c1 = copy_literals_ring([], r0, [65, 66, 67], 0, 3);
    match copy_match_ring(c1.out, c1.ring, 3, 6) {
        #badOffset -> #badOffset,
        c2 -> (c2.out.len, xxh32(c2.out, 0)),
    }
}
```

---

## 3. Public API Reference

### Ring Buffer, Byte I/O & XXH32 (`src/compress/ring_xxh32.zed`)

| Symbol | Signature / Fields | Description |
|---|---|---|
| `RingBuf` | `struct { buf: [int], mask: int, pos: int, filled: int }` | Fixed-capacity power-of-2 sliding history window |
| `RingCopyOut` | `struct { out: [int], ring: RingBuf }` | Paired output buffer and updated ring state |
| `ring_new` | `(cap_pow2: int) -> RingBuf` | Allocates a power-of-2 ring buffer (`64..=1048576`) |
| `ring_cap_for` | `(limit: int, max_cap: int) -> int` | Computes smallest power-of-2 ring capacity covering `limit` |
| `ring_push` | `(r: RingBuf, b: int) -> RingBuf` | Appends one byte into the ring buffer |
| `ring_get_back` | `(r: RingBuf, dist: int) -> int \| #badOffset` | Reads byte `dist` positions back (fails closed on `dist <= 0` or `dist > filled`) |
| `copy_literals_ring` | `(out: [int], ring: RingBuf, src: [int], pos: int, count: int) -> RingCopyOut` | Copies `count` literal bytes to `out` and `ring` |
| `copy_match_ring` | `(out: [int], ring: RingBuf, dist: int, ml: int) -> RingCopyOut \| #badOffset` | Copies overlapping LZ match of length `ml` at back-distance `dist` |
| `xxh32` | `(data: [int], seed: int) -> int` | Computes exact 32-bit XXH32 checksum over `data` |
| `u32_wrap`, `get_u8` | `(x: int) -> int`, `(bs: [int], i: int) -> int` | Unsigned 32-bit masking and safe OOB-defaulting byte read |
| `read_u16_le`, `read_u32_le` | `(bs: [int], off: int) -> int` | Reads 16-bit / 32-bit little-endian unsigned integers |
| `push_u16_le`, `push_u32_le`, `push_slice` | `(out: [int], ...) -> [int]` | Appends LE integers or `[lo, hi)` byte slices |

### LZ4 Block & Frame Codec (`src/compress/lz4_frame.zed`)

| Symbol | Signature | Description |
|---|---|---|
| `Lz4Error` | `#badMagic \| #badHeader \| #headerChecksumMismatch \| #corruptBlock \| #truncated \| #checksumMismatch \| #outputOverflow` | Closed failure union for LZ4 decoding |
| `lz4_compress_block` | `(src: [int]) -> [int]` | Compresses `src` into an LZ4 raw block |
| `lz4_decompress_block` | `(src: [int], max_out: int) -> [int] \| Lz4Error` | Decompresses an independent LZ4 block up to `max_out` bytes |
| `lz4_decompress_block_stream` | `(src: [int], ring_in: RingBuf, max_out: int) -> RingCopyOut \| Lz4Error` | Streaming LZ4 block decoder threading `RingBuf` history |
| `lz4_encode_frame` | `(src: [int]) -> [int]` | Encodes `src` into a complete LZ4 frame with XXH32 checksum |
| `lz4_decode_frame` | `(frame: [int], max_out: int) -> [int] \| Lz4Error` | Decodes and verifies a multi-block LZ4 frame |

### Zstandard Block, Frame & Tables (`src/compress/zstd_block.zed`, `src/compress/zstd_tables.zed`)

| Symbol | Signature / Fields | Description |
|---|---|---|
| `ZstdError` | `#badMagic \| #badHeader \| #corruptBlock \| #badLitHeader \| #badSequence \| #badOffset \| #truncated \| #checksumMismatch \| #outputOverflow` | Closed failure union for Zstd decoding |
| `ZstdState` | `struct { ring: RingBuf, rep1: int, rep2: int, rep3: int }` | Streaming decoder state (history ring + repeat offsets `[1, 4, 8]`) |
| `ZstdSeq` | `struct { lit_len: int, offset_val: int, match_len: int }` | Zstd sequence descriptor |
| `RevBitReader` | `struct { buf: [int], bit_pos: int }` | RFC 8878 reverse bitstream reader (`zstd_tables.zed`) |
| `zstd_state_new` | `(cap_pow2: int) -> ZstdState` | Creates a fresh streaming `ZstdState` |
| `zstd_encode_raw_block` | `(src: [int], last: bool) -> [int]` | Encodes a Raw Zstd block (`block_type = 0`) |
| `zstd_encode_rle_block` | `(byte_val: int, count: int, last: bool) -> [int]` | Encodes an RLE Zstd block (`block_type = 1`) |
| `zstd_encode_compressed_block` | `(lits: [int], rle_lit: bool, seqs: [ZstdSeq], last: bool) -> [int]` | Encodes a Compressed block (`block_type = 2`) with Raw/RLE literals and RLE-mode sequences |
| `zstd_decode_block_stream` | `(src: [int], pos: int, state_in: ZstdState, max_out: int) -> (bool, [int], ZstdState, int) \| ZstdError` | Decodes one Zstd block and returns `(last, bytes, next_state, next_pos)` |
| `zstd_encode_frame` | `(blocks: [int], orig_data: [int]) -> [int]` | Wraps encoded block bytes in a `0xFD2FB528` frame with XXH32 checksum |
| `zstd_decode_frame` | `(frame: [int], max_out: int) -> [int] \| ZstdError` | Decodes and verifies a multi-block Zstd frame |
| `zstd_ll_bits`, `zstd_ll_base`, `zstd_ml_bits`, `zstd_ml_base` | `(c: int) -> int` | `O(1)` RFC 8878 Literal/Match Length extra-bit and baseline lookups |
| `rev_reader_init`, `rev_read_bits`, `rev_write_bits` | Reverse bitstream init / read / encode | RFC 8878 sentinel-terminated reverse bitstream primitives |

---

## 4. Submodule & Contents Map (`src/compress/`)

All `6` `.zed` files inside `src/compress/`:

| Module | Role | Key Exports |
|---|---|---|
| `src/compress/ring_xxh32.zed` | Shared sliding window & checksum | `RingBuf`, `RingCopyOut`, `ring_new`, `ring_push`, `ring_get_back`, `copy_literals_ring`, `copy_match_ring`, `xxh32`, LE byte I/O |
| `src/compress/lz4_frame.zed` | LZ4 block & frame codec | `Lz4Error`, `LZ4_CFG`, `lz4_compress_block`, `lz4_decompress_block`, `lz4_decompress_block_stream`, `lz4_encode_frame`, `lz4_decode_frame` |
| `src/compress/zstd_tables.zed` | RFC 8878 tables & reverse bitstream | `RevBitReader`, `ZSTD_CFG`, `zstd_ll_{bits,base}_core`, `zstd_ml_{bits,base}_core`, `rev_{reader_init,read_bits,write_bits}_core`, `zstd_push_block_header`, `zstd_find_{ll,ml}_code`, `zstd_floor_log2`, `zstd_resolve_repeat_offset` |
| `src/compress/zstd_block.zed` | Zstandard block & frame codec | `ZstdError`, `ZstdState`, `ZstdSeq`, `zstd_state_new`, `zstd_encode_{raw,rle,compressed}_block`, `zstd_decode_block_stream`, `zstd_encode_frame`, `zstd_decode_frame`, re-exported LL/ML & reverse-bit helpers |
| `src/compress/tests/ring_lz4_cover_tests.zed` | LZ4 & ring/XXH32 unit tests | `test_ring_xxh32_full_coverage`, `test_lz4_block_full_coverage`, `test_lz4_frame_full_coverage` |
| `src/compress/tests/zstd_cover_tests.zed` | Zstd tables, block & frame unit tests | `test_zstd_tables_full_coverage`, `test_zstd_block_full_coverage`, `test_zstd_frame_full_coverage` |

---

## 5. Running Tests

From the `libzed` repository root:

```bash
# Type-check all package unit test suites
zedc check src/compress/tests/ring_lz4_cover_tests.zed
zedc check src/compress/tests/zstd_cover_tests.zed

# Run package unit test suites
zedc test src/compress/tests/ring_lz4_cover_tests.zed
zedc test src/compress/tests/zstd_cover_tests.zed

# Run top-level compress codec integration suite
zedc check tests/compress_codec_test.zed
zedc test tests/compress_codec_test.zed
```
