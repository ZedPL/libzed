# `libzed::audio` — Pure-Zed Lossless WAV/RIFF & FLAC Audio Codecs

`audio` is a pure-Zed, zero-dependency lossless audio codec package inside `libzed` (`src/audio/`).
It requires **zero ambient capabilities (`PortCaps = []`)** and provides declarative encoders and
fail-closed decoders for:

1. **Uncompressed WAV/RIFF PCM (`src.audio.wav_riff`):** 8-bit (unsigned bias 128), 16-bit, 24-bit,
   and 32-bit little-endian signed PCM across `1..=8` interleaved channels (`1..=384000` Hz),
   ancillary chunk skipping (`JUNK`, `LIST`, `fact`) with RIFF even-byte word alignment, and
   zero-leak fail-closed validation.
2. **RFC 9639 Lossless FLAC Framing (`src.audio.flac_frame`):** Full FLAC frame encoding and
   decoding with CRC-8 (`0x07`) header and CRC-16 (`0x8005`) footer verification, stereo
   decorrelation (independent, left-side, right-side, mid-side), `CONSTANT` / `VERBATIM` /
   `FIXED` (`0..=4`) and quantized integer Levinson-Durbin `LPC` (`1..=12`) subframes, and
   Rice / Rice2 residual coding.

---

## 1. Quick Start — WAV/RIFF PCM Round-Trip (`wav_encode` / `wav_decode`)

```zed
PortCaps = [];

import src.audio.wav_riff.{
    WavAudio,
    WavFormat,
    wav_decode,
    wav_encode,
    wav_format_new,
    wav_samples_equal,
};

example_wav_roundtrip() -> bool {
    match wav_format_new(2, 44100, 16) {
        #invalidFormat -> false,
        fmt -> {
            // 3 stereo frames (6 interleaved 16-bit signed PCM samples)
            pcm = [0, 1000, -1000, 32767, -32768, 512];
            match wav_encode(fmt, pcm) {
                #invalidFormat -> false,
                #sampleCountMismatch -> false,
                #sampleOutOfRange -> false,
                raw_bytes -> match wav_decode(raw_bytes) {
                    WavAudio(format:, samples:, frame_count:, skipped_chunks:) -> format.channels == 2
                        && format.sample_rate == 44100
                        && format.bits_per_sample == 16
                        && frame_count == 3
                        && skipped_chunks == 0
                        && wav_samples_equal(samples, pcm),
                    _ -> false,
                },
            }
        },
    }
}
```

---

## 2. RFC 9639 Lossless FLAC Frame Encoding & Verification

`FlacConfig` controls stereo decorrelation (`channel_mode`: `0` mono, `1` independent stereo,
`8` left-side, `9` right-side, `10` mid-side), predictor selection (`predictor_mode`: `0` auto,
`1` verbatim, `2` fixed `0..=4`, `3` quantized LPC `1..=12`), Rice partition order (`0..=4`), and
frame number (`0..=2047`).

```zed
PortCaps = [];

import src.audio.flac_frame.{
    FlacConfig,
    FlacFrame,
    flac_decode_frame,
    flac_encode_frame,
};
import src.audio.wav_riff.{wav_samples_equal};

example_flac_mid_side_roundtrip() -> bool {
    cfg = FlacConfig(
        sample_rate: 44100,
        bits_per_sample: 16,
        channels: 2,
        channel_mode: 10,   // mid-side stereo decorrelation
        predictor_mode: 0,  // auto-select best predictor
        lpc_order: 4,
        rice_order: 1,
        frame_number: 0,
    );
    // 8 stereo frames (16 interleaved signed 16-bit PCM samples)
    pcm = [
        100, 96, 200, 194, 300, 290, 400, 388,
        500, 486, 600, 584, 700, 682, 800, 780,
    ];
    match flac_encode_frame(cfg, pcm) {
        #invalidConfig -> false,
        #sampleCountMismatch -> false,
        #sampleOutOfRange -> false,
        wire -> match flac_decode_frame(wire) {
            FlacFrame(sample_rate:, bits_per_sample:, channels:, block_size:, samples:) ->
                sample_rate == 44100
                    && bits_per_sample == 16
                    && channels == 2
                    && block_size == 8
                    && wav_samples_equal(samples, pcm),
            _ -> false,
        },
    }
}
```

---

## 3. Public API Reference

### WAV/RIFF PCM Codec (`src/audio/wav_riff.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `WavFormat` | `struct WavFormat { channels: int, sample_rate: int, bits_per_sample: int }` | Validated PCM stream descriptor (`1..=8` ch, `1..=384000` Hz, `8/16/24/32`-bit) |
| `WavHeader` | `struct WavHeader { format: WavFormat, data_offset: int, data_bytes: int, frame_count: int, skipped_chunks: int }` | Parsed RIFF/WAVE header metadata without materializing samples |
| `WavAudio` | `struct WavAudio { format: WavFormat, samples: [int], frame_count: int, skipped_chunks: int }` | Decoded format metadata and interleaved signed PCM samples |
| `SampleBounds` | `struct SampleBounds { min_val: int, max_val: int }` | Signed inclusive sample bounds for a given bit depth |
| `wav_sample_bounds` | `(bits_per_sample: int) -> SampleBounds \| #invalidFormat` | Returns exact min/max signed range for `8`, `16`, `24`, or `32`-bit PCM |
| `wav_format_new` | `(channels: int, sample_rate: int, bits_per_sample: int) -> WavFormat \| #invalidFormat` | Validates and constructs a `WavFormat` |
| `wav_encode` | `(fmt: WavFormat, samples: [int]) -> [int] \| #invalidFormat \| #sampleCountMismatch \| #sampleOutOfRange` | Encodes interleaved signed PCM into a canonical RIFF/WAVE byte buffer |
| `wav_encode_with_junk` | `(fmt: WavFormat, samples: [int], junk_len: int) -> [int] \| #invalidFormat \| #sampleCountMismatch \| #sampleOutOfRange` | Encodes RIFF/WAVE with an ancillary `JUNK` chunk for alignment/interop testing |
| `wav_parse_header` | `(bytes: [int]) -> WavHeader \| #truncated \| #badMagic \| #invalidFormat \| #missingFmt \| #missingData \| #badChunk \| #sampleCountMismatch` | Walks RIFF chunks, skips ancillary chunks, and validates `fmt ` + `data` |
| `wav_decode` | `(bytes: [int]) -> WavAudio \| #truncated \| #badMagic \| #invalidFormat \| #missingFmt \| #missingData \| #badChunk \| #sampleCountMismatch` | Full fail-closed RIFF/WAVE PCM decoder |
| `wav_samples_equal` | `(a: [int], b: [int]) -> bool` | Exact sample-by-sample equality check |
| `wav_pcm_digest` | `(samples: [int]) -> int` | Deterministic integer digest over a PCM sample buffer |

### RFC 9639 FLAC Frame Codec (`src/audio/flac_frame.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `FlacConfig` | `struct FlacConfig { sample_rate, bits_per_sample, channels, channel_mode, predictor_mode, lpc_order, rice_order, frame_number: int }` | Frame encoder configuration (bit depths `8`/`16`/`24`, stereo decorrelation, predictor & Rice orders) |
| `FlacFrame` | `struct FlacFrame { sample_rate, bits_per_sample, channels, channel_mode, block_size, frame_number: int, subframe_types: [int], samples: [int], header_crc8: int, footer_crc16: int }` | Verified decoded FLAC frame with header/footer CRCs and interleaved PCM |
| `flac_encode_frame` | `(cfg: FlacConfig, samples: [int]) -> [int] \| #invalidConfig \| #sampleCountMismatch \| #sampleOutOfRange` | Encodes PCM into one RFC 9639 FLAC frame with CRC-8 header and CRC-16 footer |
| `flac_decode_frame` | `(bytes: [int]) -> FlacFrame \| #truncated \| #badSync \| #badHeaderCrc8 \| #badFooterCrc16 \| #invalidHeader \| #invalidSubframe \| #corruptResidual` | Decodes and CRC-verifies one FLAC frame (fail-closed on any wire corruption) |
| `flac_crc8` | `(bytes: [int], start: int, end_idx: int) -> int` | RFC 9639 header CRC-8 (`poly 0x07`) over `bytes[start..end_idx]` |
| `flac_crc16` | `(bytes: [int], start: int, end_idx: int) -> int` | RFC 9639 footer CRC-16 (`poly 0x8005`) over `bytes[start..end_idx]` |
| `flac_crc16_step` | `(crc: int, byte_val: int) -> int` | Zero-allocation single-byte CRC-16 update step |

### Internal FLAC Subframe & Bitstream Primitives (`src/audio/flac_codec_core.zed`, `src/audio/flac_frame_sub.zed`)

| Module | Key Exports | Purpose |
|---|---|---|
| `src.audio.flac_codec_core` | `FlacBrErr`, `BitWriter`, `BitReader`, `FLAC_C`, `flac_bw_write`, `flac_bw_n_signed`, `flac_br_read`, `flac_br_unary`, `flac_fit_lpc`, `flac_lpc_pred`, `flac_write_rice`, `flac_read_rice`, `flac_crc_msb` | Shared MSB-first bitstream reader/writer, Levinson-Durbin quantized LPC fitting, Rice/Rice2 residual coding, and CRC primitives |
| `src.audio.flac_frame_sub` | `flac_encode_subframe`, `flac_decode_subframe`, `flac_split_stereo`, `flac_interleave_stereo` | `CONSTANT`/`VERBATIM`/`FIXED`/`LPC` subframe codecs and stereo channel decorrelation/re-interleaving |

---

## 4. Submodule & Contents Map (`src/audio/`)

| File | Role | Contents |
|---|---|---|
| `src/audio/wav_riff.zed` | WAV/RIFF Codec | `WavFormat`, `WavHeader`, `WavAudio`, `SampleBounds`, 8/16/24/32-bit PCM encode/decode, `JUNK` chunk skipping & digests |
| `src/audio/flac_frame.zed` | FLAC Frame Codec | `FlacConfig`, `FlacFrame`, `flac_encode_frame`, `flac_decode_frame`, `flac_crc8`, `flac_crc16`, `flac_crc16_step` |
| `src/audio/flac_frame_sub.zed` | FLAC Subframes & Stereo | Subframe encoding/decoding (`CONSTANT`, `VERBATIM`, `FIXED`, `LPC`) and stereo split/interleave helpers |
| `src/audio/flac_codec_core.zed` | FLAC Wire & Math Core | `FLAC_C` constants, `BitWriter`/`BitReader`, `FlacBrErr`, CRC core, Levinson-Durbin LPC, and Rice/Rice2 codecs |
| `src/audio/tests/wav_riff_tests.zed` | WAV Unit Tests | 8/16/24/32-bit PCM round-trips, `JUNK` chunk alignment, and fail-closed encode/parse/decode error tests |
| `src/audio/tests/flac_tests.zed` | FLAC Unit Tests | Bitstream/LPC/Rice primitives, subframe/stereo helpers, full FLAC frame round-trips, and corrupted-frame negative controls |

---

## 5. Running Tests

From the `libzed` repository root:

```bash
# Type-check all audio modules and test suites
zedc check src/audio/wav_riff.zed
zedc check src/audio/flac_codec_core.zed
zedc check src/audio/flac_frame_sub.zed
zedc check src/audio/flac_frame.zed
zedc check src/audio/tests/wav_riff_tests.zed
zedc check src/audio/tests/flac_tests.zed

# Run WAV/RIFF and FLAC test suites
zedc test src/audio/tests/wav_riff_tests.zed
zedc test src/audio/tests/flac_tests.zed
```
