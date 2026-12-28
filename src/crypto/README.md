# `libzed::crypto` — Constant-Time `@cryptosafe` AEAD, BLAKE3/HKDF, X25519/Ed25519 & TLS 1.3

`libzed::crypto` (`src/crypto/`) implements pure-Zed, constant-time (`@cryptosafe`) cryptographic
primitives and the RFC 8446 TLS 1.3 key schedule and record state machine. Every module carries
**zero ambient capabilities (`PortCaps = []`)** and **zero mutable globals**.

Key security & design invariants:
- **Constant-time `@cryptosafe` execution:** Secret-bearing paths eliminate secret-dependent
  branches, secret-dependent loop bounds, and secret-dependent table indexing, using branchless
  bitwise selection (`ct_select`, `fe_sel`) and constant-time equality (`ct_bytes_eq`, `ct_zero32`).
- **RFC 8439 `ChaCha20-Poly1305` AEAD (`aead_chacha_poly.zed`):** 5-limb radix-`2^26` Poly1305 with
  branchless final reduction mod `2^130 - 5`, failing closed with `#authFailed` on any tag mismatch.
- **BLAKE3 XOF, Keyed MAC, RFC 5869 `HKDF-BLAKE3` & FIPS 180-4 `SHA-512` (`hkdf_blake3.zed`):**
  Full BLAKE3 Merkle-tree chunking, arbitrary-length XOF, keyed/derive-key modes, and 32-bit-limb
  `SHA-512`.
- **RFC 7748 `X25519` & RFC 8032 `Ed25519` (`x25519_fe.zed`, `x25519_ed25519.zed`):** Ref10
  10-limb `GF(2^255 - 19)` arithmetic (alternating 26/25-bit signed limbs), low-order point
  rejection (`#lowOrderPoint`), and strict canonical `S < L` signature verification (`#badSignature`).
- **RFC 8446 TLS 1.3 Key Schedule & Record FSM (`tls13_key_schedule.zed`, `tls13_record_fsm.zed`):**
  SHA-256, HMAC-SHA256, HKDF-Expand-Label, Early/Handshake/Master epoch transitions, §4.1.3
  downgrade sentinel rejection (`#downgradeDetected`), `16384 B` plaintext record cap, and strict
  Appendix A.1 client handshake state transitions.

---

## 1. Quick Start — RFC 8439 `ChaCha20-Poly1305` AEAD & `HKDF-BLAKE3`

Derive a 32-byte encryption key with `hkdf_blake3`, seal plaintext + associated data with
`aead_chacha20_poly1305_seal`, and verify/decrypt with `aead_chacha20_poly1305_open`.

```zed
PortCaps = [];

import src.crypto.aead_chacha_poly.{
    aead_chacha20_poly1305_open,
    aead_chacha20_poly1305_seal,
    ct_bytes_eq,
};
import src.crypto.hkdf_blake3.{hkdf_blake3};

example_aead_hkdf() -> bool {
    ikm = [1, 2, 3, 4, 5, 6, 7, 8];
    salt = [9, 10, 11, 12];
    info = [108, 105, 98, 122, 101, 100];
    key = match hkdf_blake3(salt, ikm, info, 32) {
        #invalidOutLen -> [],
        k -> k,
    };
    nonce = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1];
    aad = [118, 49];
    pt = [104, 101, 108, 108, 111];

    match aead_chacha20_poly1305_seal(key, nonce, aad, pt) {
        #invalidKeyLen -> false,
        #invalidNonceLen -> false,
        sealed -> match aead_chacha20_poly1305_open(key, nonce, aad, sealed.ciphertext, sealed.tag) {
            #invalidKeyLen -> false,
            #invalidNonceLen -> false,
            #invalidTagLen -> false,
            #authFailed -> false,
            recovered -> ct_bytes_eq(recovered, pt),
        },
    }
}
```

---

## 2. X25519 Key Agreement & Ed25519 Signatures

```zed
PortCaps = [];

import src.crypto.aead_chacha_poly.{ct_bytes_eq};
import src.crypto.tls13_key_schedule.{tls_zero_bytes};
import src.crypto.x25519_ed25519.{
    ed25519_public_key,
    ed25519_sign,
    ed25519_verify,
    x25519_public_key,
    x25519_scalarmult,
};

example_x25519_ed25519() -> (bool, bool) {
    alice_sk = tls_zero_bytes(32).set(0, 7) else #outOfBounds -> @sentinel [];
    bob_sk = tls_zero_bytes(32).set(0, 11) else #outOfBounds -> @sentinel [];

    dh_ok = match x25519_public_key(bob_sk) {
        #invalidKeyLen -> false,
        bob_pk -> match x25519_public_key(alice_sk) {
            #invalidKeyLen -> false,
            alice_pk -> match x25519_scalarmult(alice_sk, bob_pk) {
                #invalidKeyLen -> false,
                #lowOrderPoint -> false,
                s_ab -> match x25519_scalarmult(bob_sk, alice_pk) {
                    #invalidKeyLen -> false,
                    #lowOrderPoint -> false,
                    s_ba -> ct_bytes_eq(s_ab, s_ba),
                },
            },
        },
    };

    msg = [122, 101, 100, 112, 108];
    sig_ok = match ed25519_public_key(alice_sk) {
        #invalidKeyLen -> false,
        ed_pk -> match ed25519_sign(alice_sk, msg) {
            #invalidKeyLen -> false,
            sig -> match ed25519_verify(ed_pk, msg, sig) {
                #invalidKeyLen -> false,
                #invalidSigLen -> false,
                #invalidPoint -> false,
                #badSignature -> false,
                valid -> valid,
            },
        },
    };
    (dh_ok, sig_ok)
}
```

---

## 3. TLS 1.3 Key Schedule & Encrypted Record Framing

```zed
PortCaps = [];

import src.crypto.aead_chacha_poly.{ct_bytes_eq};
import src.crypto.tls13_key_schedule.{
    tls_derive_traffic_keys,
    tls_ks_advance_handshake,
    tls_ks_init,
    tls_zero_bytes,
};
import src.crypto.tls13_record_fsm.{
    TLS_REC_CFG,
    tls_record_open,
    tls_record_seal,
    tls_record_state_new,
    transcript_hash,
    transcript_new,
    transcript_update,
};

example_tls13_record() -> bool {
    tr = transcript_update(transcript_new(), [1, 2, 3, 4]);
    shared = tls_zero_bytes(32);
    match tls_ks_advance_handshake(tls_ks_init(), shared, transcript_hash(tr)) {
        #invalidKeyScheduleState -> false,
        #invalidLength -> false,
        ks1 -> match tls_derive_traffic_keys(ks1.client_hs_traffic, 32) {
            #invalidLength -> false,
            keys -> {
                tx0 = tls_record_state_new(keys);
                rx0 = tls_record_state_new(keys);
                payload = [112, 105, 110, 103];
                ct_app = TLS_REC_CFG[#ctAppData];
                match tls_record_seal(tx0, ct_app, payload, 4) {
                    #recordOverflow -> false,
                    #invalidContentType -> false,
                    #seqOverflow -> false,
                    (_, wire) -> match tls_record_open(rx0, wire) {
                        #badRecordMac -> false,
                        #recordOverflow -> false,
                        #unexpectedRecord -> false,
                        #seqOverflow -> false,
                        (_, got_ct, got_pt) -> got_ct == ct_app && ct_bytes_eq(got_pt, payload),
                    },
                }
            },
        },
    }
}
```

---

## 4. Public API Reference

### ChaCha20-Poly1305 AEAD (`src/crypto/aead_chacha_poly.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `AeadSealed` | `struct { ciphertext: [int], tag: [int] }` (16-byte Poly1305 tag) |
| `ct_select(mask, a, b)` / `ct_bytes_eq(a, b)` | Branchless constant-time select and byte-array comparison |
| `chacha20_block(key, counter, nonce)` / `chacha20_xor(key, counter, nonce, data)` | RFC 8439 ChaCha20 64-byte block and stream XOR |
| `poly1305_mac(otk, msg)` | RFC 8439 16-byte Poly1305 MAC over 32-byte one-time key |
| `aead_chacha20_poly1305_seal(key, nonce, aad, plaintext)` | `-> AeadSealed \| #invalidKeyLen \| #invalidNonceLen` |
| `aead_chacha20_poly1305_open(key, nonce, aad, ciphertext, tag)` | `-> [int] \| #invalidKeyLen \| #invalidNonceLen \| #invalidTagLen \| #authFailed` |
| `hex_to_bytes(s)` | Decodes hexadecimal `Utf8String` into byte list `[int]` |

### BLAKE3, HKDF-BLAKE3 & SHA-512 (`src/crypto/hkdf_blake3.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `Blake3Out` / `U64W` | BLAKE3 root/parent output state; 2 x 32-bit limb 64-bit word for SHA-512 |
| `blake3_hash(data, out_len)` | `-> [int] \| #invalidOutLen` — arbitrary-length BLAKE3 XOF hash |
| `blake3_keyed_hash(key, data, out_len)` | `-> [int] \| #invalidKeyLen \| #invalidOutLen` — 32-byte keyed MAC |
| `blake3_derive_key(context, key_material, out_len)` | `-> [int] \| #invalidOutLen` — BLAKE3 domain-separated key derivation |
| `hkdf_blake3_extract(salt, ikm)` / `hkdf_blake3_expand(prk, info, out_len)` / `hkdf_blake3(salt, ikm, info, out_len)` | RFC 5869 Extract / Expand / one-shot HKDF instantiated with BLAKE3 |
| `sha512(msg)` | `-> [int]` — FIPS 180-4 64-byte SHA-512 digest |

### X25519, Ed25519 & `GF(2^255 - 19)` (`x25519_ed25519.zed`, `x25519_fe.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `x25519_public_key(scalar)` / `x25519_scalarmult(scalar, u_bytes)` | RFC 7748 public keygen & DH scalar multiplication (`#invalidKeyLen \| #lowOrderPoint`) |
| `ed25519_public_key(seed)` / `ed25519_sign(seed, msg)` | RFC 8032 keygen & 64-byte deterministic signing (`#invalidKeyLen`) |
| `ed25519_verify(pub_key, msg, sig)` | `-> bool \| #invalidKeyLen \| #invalidSigLen \| #invalidPoint \| #badSignature` |
| `EdPt` / `Fe` & `fe_{gb,add,sub,sel,carry,mul,mul_a24,inv,pow2523,unpack,pack}`, `ct_zero32` | Extended Edwards point and Ref10 10-limb `GF(2^255 - 19)` constant-time field arithmetic |

### TLS 1.3 Key Schedule & Record FSM (`tls13_key_schedule.zed`, `tls13_record_fsm.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `sha256_bytes`, `hmac_sha256`, `hkdf_extract`, `hkdf_expand`, `hkdf_expand_label`, `derive_secret` | RFC 8446 / RFC 5869 SHA-256 and HKDF primitives |
| `TlsKsStage`, `TlsTrafficKeys`, `TlsKeySchedule`, `tls_ks_init`, `tls_ks_advance_handshake`, `tls_ks_advance_master`, `tls_derive_traffic_keys`, `tls_finished_verify_data` | RFC 8446 §7.1 Early -> Handshake -> Master key schedule & Finished MAC |
| `TlsTranscript`, `transcript_new`, `transcript_update`, `transcript_hash` | Running SHA-256 handshake transcript state |
| `tls_check_downgrade_sentinel(server_random)` | RFC 8446 §4.1.3 downgrade detection (`#ok \| #downgradeDetected \| #invalidRandom`) |
| `TlsRecordState`, `tls_record_state_new`, `tls_record_nonce`, `tls_record_seal`, `strip_inner_padding`, `tls_record_open` | Encrypted TLS 1.3 record framing/unframing (`16384 B` plaintext cap, `64`-bit sequence guard) |
| `TlsHsState`, `TlsHsMsgType`, `TlsHandshakeFsm`, `tls_fsm_new`, `tls_fsm_on_client_hello`, `tls_fsm_on_server_hello`, `tls_fsm_on_handshake_msg`, `tls_fsm_on_server_finished` | Strict RFC 8446 Appendix A.1 client handshake state machine |

---

## 5. Submodule & Contents Map (`src/crypto/`)

| File | Role & Contents |
|---|---|
| `src/crypto/aead_chacha_poly.zed` | Constant-time RFC 8439 ChaCha20, 5-limb Poly1305, AEAD seal/open, `ct_select`, `ct_bytes_eq`, `hex_to_bytes` |
| `src/crypto/hkdf_blake3.zed` | Constant-time BLAKE3 XOF/keyed/derive-key, RFC 5869 HKDF-BLAKE3, and FIPS 180-4 SHA-512 |
| `src/crypto/x25519_fe.zed` | Ref10 10-limb `GF(2^255 - 19)` constant-time field arithmetic (`Fe`, `fe_*`, `ct_zero32`) |
| `src/crypto/x25519_ed25519.zed` | Constant-time RFC 7748 X25519 Montgomery ladder and RFC 8032 Ed25519 keygen, sign, and verify |
| `src/crypto/tls13_key_schedule.zed` | SHA-256, HMAC-SHA256, HKDF, and RFC 8446 §7.1 TLS 1.3 Early/Handshake/Master key schedule |
| `src/crypto/tls13_record_fsm.zed` | TLS 1.3 transcript hash, §4.1.3 downgrade sentinel guard, encrypted record seal/open, and Appendix A.1 FSM |
| `src/crypto/tests/crypto_aead_tests.zed` | Unit & edge-case tests for `aead_chacha_poly.zed` |
| `src/crypto/tests/crypto_hkdf_blake3_tests.zed` | Unit & edge-case tests for BLAKE3, HKDF-BLAKE3, and SHA-512 |
| `src/crypto/tests/crypto_x25519_ed25519_tests.zed` | Unit & negative-control tests for X25519 and Ed25519 (low-order, `S >= L`, tampered sigs) |
| `src/crypto/tests/crypto_tls13_tests.zed` | Unit & negative-control tests for TLS 1.3 key schedule, downgrade sentinels, records, and FSM |

---

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check all crypto test suites
zedc check src/crypto/tests/crypto_aead_tests.zed
zedc check src/crypto/tests/crypto_hkdf_blake3_tests.zed
zedc check src/crypto/tests/crypto_x25519_ed25519_tests.zed
zedc check src/crypto/tests/crypto_tls13_tests.zed

# Run all crypto test suites
zedc test src/crypto/tests/crypto_aead_tests.zed
zedc test src/crypto/tests/crypto_hkdf_blake3_tests.zed
zedc test src/crypto/tests/crypto_x25519_ed25519_tests.zed
zedc test src/crypto/tests/crypto_tls13_tests.zed
```
