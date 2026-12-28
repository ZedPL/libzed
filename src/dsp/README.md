# `libzed::dsp` — Pure-Zed Digital Signal Processing Kernels

`dsp` is a pure-Zed, zero-dependency digital signal processing package inside `libzed` (`src/dsp/`).
It requires **zero ambient capabilities (`PortCaps = []`)** and implements strict-IEEE `f64`
transforms, spectral analysis, windowing, FIR filtering, and IIR biquad filtering with iterative
in-place (`RC == 1`) buffer reuse under Zed's Perceus memory model.

Key design invariants:

1. **Exact power-of-two FFT & Parseval conservation:** Both `fft_radix2` / `ifft_radix2` and
   `fft_split_radix` / `ifft_split_radix` run iteratively in `O(n log n)` with fail-closed
   `#emptyInput | #lengthMismatch | #notPowerOfTwo` guards and `parseval_error` energy checks.
2. **Closed-form windowing & STFT:** Hann (`#hann`) and 4-term Blackman-Harris (`#blackmanHarris`)
   windows compose directly with `fft_split_radix` in `stft`, with fail-closed `#invalidHop` and
   `#outOfBounds` peak-bin inspection.
3. **Direct Form II Transposed IIR Biquads & Windowed-Sinc FIR:** Audio EQ Cookbook lowpass,
   highpass, bandpass, and notch biquad designers (`biquad_*`) pair with pure value-threaded
   `biquad_step` streaming, `biquad_process` batching, `biquad_freq_response_mag` analysis, and
   zero-allocation streaming energy (`biquad_stream_energy_zero_alloc`).

---

## 1. Quick Start — Split-Radix FFT, IFFT & Parseval Verification

```zed
PortCaps = [];

import src.dsp.fft_split_radix.{
    ComplexBuf,
    complex_buf_from_real,
    complex_max_abs_diff,
    fft_split_radix,
    ifft_split_radix,
    magnitude_spectrum,
    parseval_error,
};

example_fft_roundtrip() -> bool {
    signal = [1.0, 0.0, -1.0, 0.0, 1.0, 0.0, -1.0, 0.0];
    match complex_buf_from_real(signal) {
        #emptyInput -> false,
        #notPowerOfTwo -> false,
        time_buf -> match fft_split_radix(time_buf) {
            #emptyInput -> false,
            #lengthMismatch -> false,
            #notPowerOfTwo -> false,
            freq_buf -> {
                mags = magnitude_spectrum(freq_buf);
                p_err = match parseval_error(time_buf, freq_buf) {
                    #emptyInput -> 1.0,
                    #lengthMismatch -> 1.0,
                    e -> e,
                };
                match ifft_split_radix(freq_buf) {
                    #emptyInput -> false,
                    #lengthMismatch -> false,
                    #notPowerOfTwo -> false,
                    recon -> {
                        diff = match complex_max_abs_diff(time_buf, recon) {
                            #lengthMismatch -> 1.0,
                            d -> d,
                        };
                        mags.len == 8 && p_err < 1.0e-12 && diff < 1.0e-12
                    },
                }
            },
        },
    }
}
```

---

## 2. Short-Time Fourier Transform (STFT), Windowed-Sinc FIR & Biquad IIR

```zed
PortCaps = [];

import src.dsp.fir_biquad_stft.{
    BiquadCoeffs,
    BiquadState,
    biquad_freq_response_mag,
    biquad_lowpass,
    biquad_process,
    biquad_state_zero,
    biquad_step,
    fir_filter,
    fir_lowpass_windowed_sinc,
    stft,
    stft_peak_bin,
};

example_stft_and_filters() -> bool {
    // 16-sample alternating signal (Nyquist tone) analyzed with 8-sample Hann STFT frames
    sig = [
        1.0, -1.0, 1.0, -1.0, 1.0, -1.0, 1.0, -1.0,
        1.0, -1.0, 1.0, -1.0, 1.0, -1.0, 1.0, -1.0,
    ];
    stft_ok = match stft(sig, 8, 4, #hann) {
        #emptyInput -> false,
        #notPowerOfTwo -> false,
        #invalidHop -> false,
        res -> match stft_peak_bin(res, 0) {
            #outOfBounds -> false,
            bin -> res.num_frames == 3 && bin == 4,
        },
    };

    // Design a 15-tap windowed-sinc lowpass FIR filter and convolve
    fir_ok = match fir_lowpass_windowed_sinc(15, 0.2) {
        #invalidParam -> false,
        taps -> match fir_filter(sig, taps) {
            #emptyInput -> false,
            filtered -> filtered.len == sig.len,
        },
    };

    // Design a 2nd-order Butterworth-like biquad lowpass (fs = 8000 Hz, fc = 1000 Hz, Q = 0.7071)
    iir_ok = match biquad_lowpass(8000.0, 1000.0, 0.7071) {
        #invalidParam -> false,
        coeffs -> {
            batch = biquad_process(coeffs, sig);
            (y0, st1) = biquad_step(coeffs, biquad_state_zero(), 1.0);
            (y1, _) = biquad_step(coeffs, st1, -1.0);
            dc_gain = match biquad_freq_response_mag(coeffs, 0.0, 8000.0) {
                #invalidParam -> 0.0,
                g -> g,
            };
            batch.len == sig.len && y0 > 0.0 && y1 < 1.0 && dc_gain > 0.99
        },
    };

    stft_ok && fir_ok && iir_ok
}
```

---

## 3. Public API Reference

### FFT & Spectral Core (`src/dsp/fft_split_radix.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `ComplexBuf` | `struct ComplexBuf { re: [f64], im: [f64] }` | Split real/imaginary complex sample buffer |
| `is_power_of_two` | `(n: int) -> bool` | Checks whether `n > 0` is a power of two |
| `log2_pow2` | `(n: int) -> int \| #notPowerOfTwo` | Exact base-2 logarithm for power-of-two lengths |
| `complex_buf_new` | `(re: [f64], im: [f64]) -> ComplexBuf \| #emptyInput \| #lengthMismatch \| #notPowerOfTwo` | Validates and constructs a `ComplexBuf` |
| `complex_buf_from_real` | `(xs: [f64]) -> ComplexBuf \| #emptyInput \| #notPowerOfTwo` | Promotes a real signal into a zero-imaginary `ComplexBuf` |
| `fft_radix2` | `(buf: ComplexBuf) -> ComplexBuf \| #emptyInput \| #lengthMismatch \| #notPowerOfTwo` | Iterative Cooley-Tukey Radix-2 forward FFT |
| `ifft_radix2` | `(buf: ComplexBuf) -> ComplexBuf \| #emptyInput \| #lengthMismatch \| #notPowerOfTwo` | Iterative Radix-2 inverse FFT (`1/N` normalized) |
| `fft_split_radix` | `(buf: ComplexBuf) -> ComplexBuf \| #emptyInput \| #lengthMismatch \| #notPowerOfTwo` | Iterative Split-Radix forward FFT |
| `ifft_split_radix` | `(buf: ComplexBuf) -> ComplexBuf \| #emptyInput \| #lengthMismatch \| #notPowerOfTwo` | Iterative Split-Radix inverse FFT (`1/N` normalized) |
| `signal_energy` | `(buf: ComplexBuf) -> f64` | Computes $\sum_k (\text{re}_k^2 + \text{im}_k^2)$ |
| `parseval_error` | `(time_buf: ComplexBuf, freq_buf: ComplexBuf) -> f64 \| #emptyInput \| #lengthMismatch` | Absolute Parseval energy discrepancy $\|E_{\text{time}} - E_{\text{freq}}/N\|$ |
| `magnitude_spectrum` | `(buf: ComplexBuf) -> [f64]` | Per-bin spectral magnitudes $\sqrt{\text{re}_k^2 + \text{im}_k^2}$ |
| `complex_max_abs_diff` | `(a: ComplexBuf, b: ComplexBuf) -> f64 \| #lengthMismatch` | Maximum elementwise complex magnitude difference |

### Windows, STFT, FIR & Biquad IIR (`src/dsp/fir_biquad_stft.zed`)

| Type / Function | Signature | Purpose |
|---|---|---|
| `WindowKind` | `type WindowKind = #hann \| #blackmanHarris` | Supported analysis window functions |
| `StftResult` | `struct StftResult { frame_size: int, hop_size: int, num_frames: int, frames: [ComplexBuf] }` | Windowed STFT frame collection and geometry |
| `BiquadCoeffs` | `struct BiquadCoeffs { b0: f64, b1: f64, b2: f64, a1: f64, a2: f64 }` | Normalized Direct Form II Transposed biquad coefficients |
| `BiquadState` | `struct BiquadState { z1: f64, z2: f64 }` | Pure value-threaded 2-delay biquad filter state |
| `biquad_state_zero` | `() -> BiquadState` | Initializes a zeroed `BiquadState(z1: 0.0, z2: 0.0)` |
| `hann_window` | `(n: int) -> [f64] \| #emptyInput` | Periodic/symmetric Hann window of length `n` |
| `blackman_harris_window` | `(n: int) -> [f64] \| #emptyInput` | 4-term Blackman-Harris window of length `n` |
| `apply_window` | `(signal: [f64], win: [f64]) -> [f64] \| #lengthMismatch` | Elementwise window multiplication |
| `stft` | `(signal: [f64], frame_size: int, hop_size: int, kind: WindowKind) -> StftResult \| #emptyInput \| #notPowerOfTwo \| #invalidHop` | Framed windowed STFT using `fft_split_radix` |
| `stft_peak_bin` | `(res: StftResult, frame_idx: int) -> int \| #outOfBounds` | Dominant spectral bin index in frame `frame_idx` |
| `fir_filter` | `(signal: [f64], taps: [f64]) -> [f64] \| #emptyInput` | Direct causal FIR convolution |
| `fir_lowpass_windowed_sinc` | `(num_taps: int, cutoff_norm: f64) -> [f64] \| #invalidParam` | Windowed-sinc lowpass FIR tap designer (`0.0 < cutoff_norm < 0.5`) |
| `biquad_lowpass` | `(sample_rate: f64, cutoff_hz: f64, q: f64) -> BiquadCoeffs \| #invalidParam` | 2nd-order lowpass biquad filter coefficients |
| `biquad_highpass` | `(sample_rate: f64, cutoff_hz: f64, q: f64) -> BiquadCoeffs \| #invalidParam` | 2nd-order highpass biquad filter coefficients |
| `biquad_bandpass` | `(sample_rate: f64, center_hz: f64, q: f64) -> BiquadCoeffs \| #invalidParam` | Constant-skirt/peak bandpass biquad filter coefficients |
| `biquad_notch` | `(sample_rate: f64, center_hz: f64, q: f64) -> BiquadCoeffs \| #invalidParam` | 2nd-order notch (band-stop) biquad filter coefficients |
| `biquad_step` | `(c: BiquadCoeffs, st: BiquadState, x: f64) -> (f64, BiquadState)` | Advances one sample through Direct Form II Transposed state |
| `biquad_process` | `(c: BiquadCoeffs, signal: [f64]) -> [f64]` | Processes an entire sample buffer from zero initial state |
| `biquad_freq_response_mag` | `(c: BiquadCoeffs, freq_hz: f64, sample_rate: f64) -> f64 \| #invalidParam` | Exact magnitude response $\|H(e^{j\omega})\|$ at `freq_hz` |
| `biquad_stream_energy_zero_alloc` | `(b0: f64, b1: f64, b2: f64, a1: f64, a2: f64, cnt: int, phase: int) -> f64` | Zero-allocation streaming energy kernel for `O(1)` heap checks |

---

## 4. Submodule & Contents Map (`src/dsp/`)

| File | Role | Contents |
|---|---|---|
| `src/dsp/fft_split_radix.zed` | Core FFT Engine | `ComplexBuf`, power-of-two guards, iterative Radix-2 & Split-Radix FFT/IFFT, Parseval energy & magnitude spectrum |
| `src/dsp/fir_biquad_stft.zed` | Spectral & Filter Kernels | Hann & Blackman-Harris windows, `stft`, `stft_peak_bin`, windowed-sinc FIR, and Direct Form II Transposed biquad filters |
| `src/dsp/dsp_test.zed` | Unit & Parity Tests | Numerical parity between Radix-2 and Split-Radix FFTs, Parseval energy conservation, STFT, FIR lowpass, and biquad streaming |
| `src/dsp/tests/dsp_edge_tests.zed` | Edge-Case Coverage | Fail-closed error-branch coverage (`#emptyInput`, `#notPowerOfTwo`, `#lengthMismatch`, `#invalidHop`, `#outOfBounds`, `#invalidParam`) |

---

## 5. Running Tests

From the `libzed` repository root:

```bash
# Type-check all DSP modules and test suites
zedc check src/dsp/fft_split_radix.zed
zedc check src/dsp/fir_biquad_stft.zed
zedc check src/dsp/dsp_test.zed
zedc check src/dsp/tests/dsp_edge_tests.zed

# Run unit, numerical parity, and edge-case test suites
zedc test src/dsp/dsp_test.zed
zedc test src/dsp/tests/dsp_edge_tests.zed
```
