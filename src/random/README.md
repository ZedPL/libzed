# `libzed::random` — Immutable PRNG, ChaCha20 CSPRNG & NIST SP 800-90B Entropy Monitor

`libzed::random` (`src/random/`) is a pure-Zed random-number generation and cryptographic entropy
health-monitoring package with **zero external dependencies** and **zero ambient capabilities
(`PortCaps = []`)** (verified in [`zed.manifest`](../../zed.manifest)).

Every generator and monitor is **immutable and value-threaded**: state transitions return
`(value, next_rng)` or updated state handles cleanly under Zed's Perceus `RC == 1` in-place reuse
model, with zero mutable places and zero heap allocations per PRNG draw.

### Key Design Invariants

1. **Static PRNG vs. CSPRNG Separation (`#nonCryptoRng`):** Every deterministic `Random` carries
   `mode: #seededPrng`, while every `CryptoRandom` carries `mode: #cryptoCsprng`. Passing a
   `#seededPrng` handle to any cryptographic API (`crypto_next_bytes`, `crypto_next_u64`,
   `reseed`, `crypto_health`, `crypto_bytes_remaining`) fails closed with `#nonCryptoRng`.
2. **Unbiased Deterministic Draws (`SplitMix64` + `Xoshiro256++`):** `random_from_seed` expands a
   single integer seed via SplitMix64 (with an all-zero state guard) into a 256-bit Xoshiro256++
   state. `next_int_range` uses Lemire's unbiased multiplication/rejection sampling (including
   arbitrary-precision ranges `> 2^64`), `next_f64` produces exact 53-bit uniform floats in
   `[0.0, 1.0)`, and `shuffle` performs an unbiased Fisher-Yates shuffle.
3. **Continuous NIST SP 800-90B Entropy Health Monitoring:** `EntropyMonitor` continuously enforces
   the Repetition Count Test (RCT, §4.4.1), Adaptive Proportion Test (APT, §4.4.2), minimum
   entropy-bit floor (`256` bits by default), and reseed byte budget (`64 KiB` default), failing
   closed with `#entropyHealthFailed` or `#insufficientEntropy`.
4. **Backtracking-Resistant ChaCha20 DRBG:** `CryptoRandom` mixes health-checked entropy into a
   256-bit key and 96-bit nonce via RFC 8439 ChaCha20 (`chacha20_block`) and performs
   fast-key-erasure ratcheting after every non-empty output call.

---

## 1. Quick Start — Deterministic PRNG (`Random`)

Use the unified facade `src.random.random` for deterministic simulation, unbiased integer ranges,
floating-point draws, shuffling, and independent sub-stream splitting:

```zed
PortCaps = [];

import src.random.random.{
    next_f64,
    next_int_range,
    next_u64,
    random_from_seed,
    shuffle,
    split,
};

example_prng() -> (int, f64, [int]) | #invalidRange {
    rng0 = random_from_seed(42);
    match next_int_range(rng0, 1, 7) {
        #invalidRange -> #invalidRange,
        (die_roll, rng1) -> {
            (unit_f, rng2) = next_f64(rng1);
            (left_rng, right_rng) = split(rng2);
            (_, _) = next_u64(left_rng);
            (deck, _) = shuffle(right_rng, [1, 2, 3, 4, 5]);
            (die_roll, unit_f, deck)
        },
    }
}
```

---

## 2. Quick Start — ChaCha20 CSPRNG & Continuous Entropy Health (`CryptoRandom`)

Feed OS or hardware entropy bytes into `random_crypto_from_entropy` (or `random_crypto_with_config`),
draw cryptographically strong bytes/u64s with automatic fast-key-erasure ratcheting, inspect health
and remaining reseed budget, and reseed before budget exhaustion:

```zed
PortCaps = [];

import src.random.random.{
    CryptoRngError,
    EntropyError,
    EntropyHealth,
    crypto_bytes_remaining,
    crypto_health,
    crypto_next_bytes,
    crypto_next_u64,
    random_crypto_from_entropy,
    reseed,
};

example_csprng(seed32: [int], fresh32: [int]) -> (int, [int], EntropyHealth, int) | EntropyError | CryptoRngError {
    match random_crypto_from_entropy(seed32) {
        #entropyHealthFailed -> #entropyHealthFailed,
        #insufficientEntropy -> #insufficientEntropy,
        cs0 -> match crypto_next_u64(cs0) {
            #nonCryptoRng -> #nonCryptoRng,
            #entropyHealthFailed -> #entropyHealthFailed,
            #insufficientEntropy -> #insufficientEntropy,
            (token_u64, cs1) -> match crypto_next_bytes(cs1, 16) {
                #nonCryptoRng -> #nonCryptoRng,
                #entropyHealthFailed -> #entropyHealthFailed,
                #insufficientEntropy -> #insufficientEntropy,
                (nonce16, cs2) -> match reseed(cs2, fresh32) {
                    #nonCryptoRng -> #nonCryptoRng,
                    #entropyHealthFailed -> #entropyHealthFailed,
                    #insufficientEntropy -> #insufficientEntropy,
                    cs3 -> match crypto_health(cs3) {
                        #nonCryptoRng -> #nonCryptoRng,
                        health -> match crypto_bytes_remaining(cs3) {
                            #nonCryptoRng -> #nonCryptoRng,
                            rem -> (token_u64, nonce16, health, rem),
                        },
                    },
                },
            },
        },
    }
}
```

### Fail-Closed `#nonCryptoRng` Guard

Passing a `#seededPrng` (`Random`) into `crypto_next_bytes` or `reseed` is rejected immediately:

```zed
PortCaps = [];

import src.random.random.{crypto_next_bytes, random_from_seed};

example_reject_non_crypto() -> bool {
    prng = random_from_seed(12345);
    match crypto_next_bytes(prng, 32) {
        #nonCryptoRng -> true,
        _ -> false,
    }
}
```

---

## 3. Public API Reference

### Core Types & Error Unions

| Type | Module | Definition / Purpose |
|---|---|---|
| `Random` | `src.random.prng` / `random` | Immutable 256-bit Xoshiro256++ PRNG (`mode: #seededPrng`, `s0..s3: int`) |
| `CryptoRandom` | `src.random.csprng` / `random` | ChaCha20 DRBG (`mode: #cryptoCsprng`, `key`, `nonce`, `counter`, `monitor: EntropyMonitor`) |
| `AnyRandom` | `src.random.csprng` / `random` | Union `Random \| CryptoRandom` accepted by cryptographic APIs for runtime `#nonCryptoRng` enforcement |
| `EntropyHealth` | `src.random.entropy_monitor` / `random` | `#healthy \| #degraded \| #failed` (`#degraded` at `< min_entropy_bits` or `>= 75%` budget consumed) |
| `EntropyError` | `src.random.entropy_monitor` / `random` | `#entropyHealthFailed \| #insufficientEntropy` |
| `CryptoRngError` | `src.random.csprng` / `random` | `#nonCryptoRng \| #entropyHealthFailed \| #insufficientEntropy` |
| `EntropyConfig` | `src.random.entropy_monitor` / `random` | RCT/APT cutoffs (`rct_cutoff`, `apt_window`, `apt_cutoff`), `min_entropy_bits`, `entropy_bits_per_byte`, `reseed_limit` |
| `EntropyMonitor` | `src.random.entropy_monitor` / `random` | Continuous NIST SP 800-90B RCT/APT & reseed-budget state (`0` internal heap arrays) |

### Deterministic PRNG (`src.random.prng`, re-exported by `src.random.random`)

| Function | Signature / Purpose |
|---|---|
| `random_from_seed(seed: int) -> Random` | Seeds Xoshiro256++ from a single integer via SplitMix64 (guards against all-zero state) |
| `random_from_seed4(s0: int, s1: int, s2: int, s3: int) -> Random` | Constructs `Random` directly from four 64-bit state words (guards against all-zero state) |
| `next_u64(rng: Random) -> (int, Random)` | Advances Xoshiro256++ and returns an unsigned 64-bit integer |
| `next_int_range(rng: Random, lo: int, hi: int) -> (int, Random) \| #invalidRange` | Unbiased uniform integer in `[lo, hi)` (supports arbitrary ranges `> 2^64`; `#invalidRange` when `hi <= lo`) |
| `next_f64(rng: Random) -> (f64, Random)` | Uniform 53-bit IEEE-754 `f64` in `[0.0, 1.0)` |
| `next_bool(rng: Random) -> (bool, Random)` | Uniform boolean draw from the top bit of `next_u64` |
| `next_bytes(rng: Random, n: int[0..]) -> ([int], Random)` | Generates `n` unsigned bytes (`0..=255`) |
| `shuffle(rng: Random, xs: [int]) -> ([int], Random)` | Unbiased Fisher-Yates shuffle of `xs` |
| `split(rng: Random) -> (Random, Random)` | Splits `rng` into two independent deterministic child streams |

### Continuous NIST SP 800-90B Entropy Monitor (`src.random.entropy_monitor`, re-exported by `src.random.random`)

| Function | Signature / Purpose |
|---|---|
| `entropy_config_default() -> EntropyConfig` | Default config: RCT cutoff `6`, APT window `64` / cutoff `13`, `256`-bit min entropy, `65,536 B` reseed limit |
| `entropy_config_nist512() -> EntropyConfig` | Canonical NIST SP 800-90B 512-sample byte window: RCT cutoff `6`, APT window `512` / cutoff `41` |
| `entropy_config_custom(...) -> EntropyConfig` | Custom RCT/APT cutoffs, `min_entropy_bits`, `entropy_bits_per_byte` (`1..=8`), and `reseed_limit` |
| `monitor_new(cfg: EntropyConfig) -> EntropyMonitor` | Creates a fresh `EntropyMonitor` with configuration `cfg` |
| `monitor_default() -> EntropyMonitor` | Creates an `EntropyMonitor` with `entropy_config_default()` |
| `monitor_mark_failed(m: EntropyMonitor) -> EntropyMonitor` | Latches monitor health to `#failed` |
| `monitor_ingest_byte(m: EntropyMonitor, raw_byte: int) -> EntropyMonitor \| #entropyHealthFailed` | Runs continuous RCT & APT on one byte sample |
| `monitor_ingest_bytes(m: EntropyMonitor, samples: [int]) -> EntropyMonitor \| #entropyHealthFailed` | Runs continuous RCT & APT across a byte slice |
| `monitor_reseed(m: EntropyMonitor, fresh_bytes: [int]) -> EntropyMonitor \| EntropyError` | Health-checks `fresh_bytes`, requires `>= min_entropy_bits`, and resets `bytes_generated` |
| `monitor_consume_bytes(m: EntropyMonitor, n: int[0..]) -> EntropyMonitor \| EntropyError` | Accounts for `n` generated bytes; fails closed if failed, under-seeded, or over `reseed_limit` |
| `monitor_health(m: EntropyMonitor) -> EntropyHealth` | Returns `#healthy`, `#degraded`, or `#failed` |
| `monitor_remaining_budget(m: EntropyMonitor) -> int[0..]` | Remaining bytes before mandatory reseed |
| `monitor_is_ready(m: EntropyMonitor) -> bool` | `true` iff non-failed, `entropy_bits >= min_entropy_bits`, and `bytes_generated < reseed_limit` |

### ChaCha20 DRBG CSPRNG & OS Entropy Plan (`src.random.csprng`, `src.random.random`)

| Function | Signature / Purpose |
|---|---|
| `drbg_chacha20_block(key: [int], counter: int, nonce: [int]) -> [int]` | Raw RFC 8439 ChaCha20 64-byte keystream block |
| `random_crypto_with_config(seed_bytes: [int], cfg: EntropyConfig) -> CryptoRandom \| EntropyError` | Health-checks `seed_bytes` under `cfg` and initializes ChaCha20 DRBG |
| `random_crypto_from_entropy(seed_bytes: [int]) -> CryptoRandom \| EntropyError` | Initializes ChaCha20 DRBG with `entropy_config_default()` (requires `>= 32` healthy bytes) |
| `reseed(rng: AnyRandom, fresh_bytes: [int]) -> CryptoRandom \| CryptoRngError` | Mixes health-checked `fresh_bytes` into `CryptoRandom` and resets budget (`#nonCryptoRng` on `Random`) |
| `crypto_next_bytes(rng: AnyRandom, n: int[0..]) -> ([int], CryptoRandom) \| CryptoRngError` | Generates `n` CSPRNG bytes with fast-key-erasure ratcheting |
| `crypto_next_u64(rng: AnyRandom) -> (int, CryptoRandom) \| CryptoRngError` | Generates a cryptographically strong 64-bit unsigned integer |
| `crypto_health(rng: AnyRandom) -> EntropyHealth \| #nonCryptoRng` | Inspects underlying `EntropyHealth` |
| `crypto_bytes_remaining(rng: AnyRandom) -> int[0..] \| #nonCryptoRng` | Remaining output bytes before mandatory reseed |
| `crypto_rng_mode(rng: AnyRandom) -> #seededPrng \| #cryptoCsprng` | Reports generator mode tag |
| `os_entropy_plan(spec: TargetSpec, bytes: int[0..]) -> EntropyPlan` | Re-export from `src.sys.arch` planning OS entropy acquisition for target `spec` (`src.random.random` only) |

---

## 4. Submodule & Contents Map (`src/random/`)

All `5` `.zed` files inside `src/random/`:

| File | Role | Contents & Responsibilities |
|---|---|---|
| `src/random/random.zed` | Public Facade | Unified re-export facade for `prng`, `entropy_monitor`, `csprng`, and `os_entropy_plan` |
| `src/random/prng.zed` | Core PRNG | Immutable `Random` (`#seededPrng`), SplitMix64 seeding, Xoshiro256++, Lemire unbiased ranges, 53-bit `f64`, Fisher-Yates `shuffle`, `split` |
| `src/random/entropy_monitor.zed` | Entropy Health | NIST SP 800-90B continuous RCT (§4.4.1) & APT (§4.4.2) tests, `EntropyConfig` presets, entropy-bit floor, and reseed-budget enforcement |
| `src/random/csprng.zed` | CSPRNG | ChaCha20 DRBG (`CryptoRandom`, `#cryptoCsprng`), fast-key-erasure ratcheting, reseed mixing, and `#nonCryptoRng` enforcement |
| `src/random/tests/random_tests.zed` | Test Suite | 5 unit tests covering SplitMix64/Xoshiro256++ vectors, unbiased range/f64/shuffle, RCT/APT & budgets, RFC 8439 ChaCha20, `#nonCryptoRng` guards, and reseed recovery |

---

## 5. Running Tests

From the `libzed` repository root:

```bash
# Type-check the test suite
zedc check src/random/tests/random_tests.zed

# Run all 5 unit tests (PRNG, NIST SP 800-90B monitor, ChaCha20 CSPRNG)
zedc test --dot-assign src/random/tests/random_tests.zed
```
