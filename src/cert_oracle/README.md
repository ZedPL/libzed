# `libzed::cert_oracle` — Deterministic Proof & Certificate Replayers

`cert_oracle` (`src/cert_oracle/`) is a standalone, pure-Zed certificate-checking oracle with
**zero ambient capabilities (`PortCaps = []`)**, **zero compiler dependencies**, and **zero search**.
Every replayer runs in deterministic `O(|C|)` linear time over a serialized proof witness and fails
closed on any malformed field, overflow, or tampered step.

`cert_oracle` covers three verification domains:

1. **Arithmetic & Domain Replayer (`domain_replayer.zed`)** — interval subset/addition, modular
   congruence entailment, Euclidean division/shift safety, and Presburger/Farkas cutting-plane
   witnesses with checked signed arithmetic.
2. **Runtime Safety Replayer (`runtime_replayer.zed`)** — lexicographic termination measures,
   Perceus linear reference-count token conservation (`#alloc`, `#dup`, `#drop`, `#reuse`, `#use`),
   and 2D affine wavefront hyperplane legality and unimodularity.
3. **Binary & Constant-Time Replayer (`binary_replayer.zed`)** — 1-bit `#secret` constant-time
   `MOp` trace verification (rejecting secret-dependent branches, memory addresses, and non-DIT
   variable-time ops), bitvector peephole equivalence witnesses, and canonical `CertBundle` wire
   attestation.

---

## 1. Quick Start — Arithmetic Domain & Farkas Witness Replay

Every replayer returns a typed verdict struct (`DomainVerdict`, `RuntimeVerdict`, `BinaryVerdict`)
carrying a closed status union (`#ok` or the exact failure reason) alongside the failing index.

```zed
PortCaps = [];

import src.cert_oracle.domain_replayer.{
    Congruence,
    FarkasWitness,
    IntInterval,
    LinearConstraint,
    replay_congruence_entails,
    replay_div_safe,
    replay_farkas_witness,
    replay_interval_add,
};

example_domain_replay() -> bool {
    // 1. Checked interval addition: [10, 20] + [3, 5] <= [13, 25]
    iv_v = replay_interval_add(
        IntInterval(lo: 10, hi: 20),
        IntInterval(lo: 3, hi: 5),
        IntInterval(lo: 13, hi: 25),
    );

    // 2. Modular congruence entailment: x == 6 (mod 8) implies x == 2 (mod 4)
    cg_v = replay_congruence_entails(
        Congruence(rem: 6, modulus: 8),
        Congruence(rem: 2, modulus: 4),
    );

    // 3. Safe Euclidean division: denominator [2, 100] excludes 0 and avoids INT_MIN / -1
    div_v = replay_div_safe(
        IntInterval(lo: -100, hi: 100),
        IntInterval(lo: 2, hi: 100),
        -9223372036854775807,
    );

    // 4. Presburger/Farkas witness: 1*(x <= 4) + 1*(-x <= -5) => 0*x <= -1
    fw = FarkasWitness(
        constraints: [
            LinearConstraint(coeffs: [1], rhs: 4),
            LinearConstraint(coeffs: [-1], rhs: -5),
        ],
        lambdas: [1, 1],
        target_coeffs: [0],
        target_rhs: -1,
    );
    fk_v = replay_farkas_witness(fw);

    iv_v.status == #ok && cg_v.status == #ok && div_v.status == #ok && fk_v.status == #ok
}
```

---

## 2. Runtime Safety Replay — Termination, Perceus RC & 2D Wavefronts

`src.cert_oracle.runtime_replayer` checks lexicographic measure decreases, exact linear RC token
conservation across slots (rejecting leaks, double drops, and use-after-drop), and 2D unimodular
affine wavefront schedules.

```zed
PortCaps = [];

import src.cert_oracle.runtime_replayer.{
    DepVec2D,
    Hyperplane2D,
    MeasureEdge,
    RcOp,
    replay_lex_termination,
    replay_perceus_rc_trace,
    replay_wavefront_2d,
};

example_runtime_replay() -> bool {
    // Lexicographic termination: (2, 0) -> (1, 9) -> (1, 4) -> (0, 100)
    term_v = replay_lex_termination(
        [
            MeasureEdge(src_vec: [2, 0], dst_vec: [1, 9]),
            MeasureEdge(src_vec: [1, 9], dst_vec: [1, 4]),
            MeasureEdge(src_vec: [1, 4], dst_vec: [0, 100]),
        ],
        2,
    );

    // Perceus linear RC trace over 1 slot: alloc -> dup -> use -> drop -> reuse -> drop (0 live)
    rc_v = replay_perceus_rc_trace(
        1,
        [
            RcOp(kind: #alloc, slot: 0),
            RcOp(kind: #dup, slot: 0),
            RcOp(kind: #use, slot: 0),
            RcOp(kind: #drop, slot: 0),
            RcOp(kind: #reuse, slot: 0),
            RcOp(kind: #drop, slot: 0),
        ],
    );

    // 2D unimodular wavefront hyperplane (det = 1*0 - 1*(-1) = 1) with positive dependence dots
    wf_v = replay_wavefront_2d(
        Hyperplane2D(hi: 1, hj: 1, u00: 1, u01: 1, u10: -1, u11: 0),
        [DepVec2D(di: 1, dj: 0), DepVec2D(di: 0, dj: 1)],
    );

    term_v.status == #ok && rc_v.status == #ok && rc_v.live_tokens == 0 && wf_v.status == #ok
}
```

---

## 3. Binary Constant-Time Replay & Sealed `CertBundle` Attestation

`src.cert_oracle.binary_replayer` tracks 1-bit secret taint across registers during `MOp` execution,
verifies bitvector peephole identities, and seals/verifies canonical attestation bundles.

```zed
PortCaps = [];

import src.cert_oracle.binary_replayer.{
    BvPeepholeWitness,
    MOpInstr,
    replay_bv_peephole,
    replay_mop_constant_time,
    seal_cert_bundle,
    serialize_cert_bundle,
    verify_cert_bundle_bytes,
};

example_binary_attestation() -> bool {
    // Register 0 is public (0), Register 1 is secret (1); DIT ALU + select preserve constant-time
    ct_v = replay_mop_constant_time(
        3,
        [0, 1, 0],
        [
            MOpInstr(kind: #aluDit, dst: 2, src_a: 0, src_b: 1),
            MOpInstr(kind: #selectDit, dst: 2, src_a: 1, src_b: 0),
        ],
    );

    // Bitvector peephole witness: x * 2^3 == x << 3 (8-bit)
    peep_v = replay_bv_peephole(
        BvPeepholeWitness(op: #mulPow2, bit_width: 8, imm: 3, sample_x: 11, claimed_y: 88),
    );

    // Seal, serialize, and independently verify the canonical attestation bundle
    bundle = seal_cert_bundle(1, 1, ct_v.digest, [42, 7, 99]);
    raw = serialize_cert_bundle(bundle);
    att_v = verify_cert_bundle_bytes(raw);

    ct_v.status == #ok && peep_v.status == #ok && att_v.status == #ok
}
```

---

## 4. Public API Reference

### Domain Replayer (`src/cert_oracle/domain_replayer.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `DomainStatus` | `#ok \| #emptyInterval \| #intervalViolation \| #invalidModulus \| #congruenceViolation \| #divByZeroRisk \| #divOverflowRisk \| #shiftOutOfRange \| #invalidMultiplier \| #lengthMismatch \| #witnessMismatch \| #overflow` |
| `IntInterval` / `Congruence` | `{ lo: int, hi: int }` / `{ rem: int, modulus: int }` |
| `LinearConstraint` / `FarkasWitness` | `{ coeffs: [int], rhs: int }` / `{ constraints, lambdas, target_coeffs, target_rhs }` |
| `DomainVerdict` | `{ status: DomainStatus, detail_index: int, computed_rhs: int }` |
| `safe_add_checked(a, b)` / `safe_mul_checked(a, b)` | Checked signed integer addition/multiplication returning `int \| #overflow` |
| `replay_interval_subset(sub, sup)` | Checks `sub` is non-empty and contained in `sup` (`DomainVerdict`) |
| `replay_interval_add(a, b, claimed)` | Checks `a + b` is contained in `claimed` without signed overflow |
| `replay_congruence_value(val, cong)` | Checks `val == cong.rem (mod cong.modulus)` |
| `replay_congruence_entails(strong, weak)` | Checks `strong` modular congruence entails `weak` |
| `replay_div_safe(num, den, min_signed)` | Checks denominator excludes `0` and avoids `min_signed / -1` overflow |
| `replay_shift_safe(shift_amt, bit_width)` | Checks shift interval stays within `[0, bit_width - 1]` |
| `replay_farkas_witness(w)` | Replays multi-variable non-negative Farkas cutting-plane combination |
| `replay_farkas_1d(lambdas, a_col, b_vec, target_a, target_b)` | Fast 1D Farkas combination replayer |

### Runtime Replayer (`src/cert_oracle/runtime_replayer.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `RcOpKind` | `#alloc \| #dup \| #drop \| #reuse \| #use` |
| `RuntimeStatus` | `#ok \| #lengthMismatch \| #unboundedBelow \| #nonDecreasingMeasure \| #invalidSlot \| #rcLeak \| #doubleDrop \| #useAfterDrop \| #illegalWavefront \| #nonUnimodular` |
| `MeasureEdge` / `RcOp` | `{ src_vec: [int], dst_vec: [int] }` / `{ kind: RcOpKind, slot: int }` |
| `DepVec2D` / `Hyperplane2D` | `{ di: int, dj: int }` / `{ hi, hj, u00, u01, u10, u11: int }` |
| `RuntimeVerdict` | `{ status: RuntimeStatus, failing_step: int, live_tokens: int }` |
| `replay_lex_termination(edges, arity)` | Verifies non-negative lexicographic decrease across every edge |
| `replay_perceus_rc_trace(num_slots, ops)` | Verifies Perceus linear RC conservation with zero leaks, double drops, or UAF |
| `replay_wavefront_2d(plane, deps)` | Verifies 2D unimodularity (`\|det\| == 1`) and positive dependence dot products |
| `wavefront_dot_interval_o1(di, dj, hi, hj, lo, hi_bound)` | Zero-allocation `O(1)` scalar wavefront dot-product interval check (`-1` on failure) |

### Binary & Attestation Replayer (`src/cert_oracle/binary_replayer.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `MOpKind` | `#aluDit \| #branch \| #load \| #store \| #varTimeDiv \| #selectDit` |
| `BvPeepholeOp` | `#addZero \| #mulPow2 \| #andMask \| #xorSelf \| #shrZero` |
| `BinaryStatus` | `#ok \| #invalidReg \| #secretBranch \| #secretMemAddr \| #forbiddenNonDitOp \| #peepholeMismatch \| #truncatedBundle \| #badBundleVersion \| #badBundleDigest` |
| `MOpInstr` / `BvPeepholeWitness` | `{ kind, dst, src_a, src_b }` / `{ op, bit_width, imm, sample_x, claimed_y }` |
| `CertBundle` / `BinaryVerdict` | `{ version, domain_code, runtime_code, ct_code, payload, digest }` / `{ status, failing_index, digest }` |
| `replay_mop_constant_time(num_regs, init_secret, instrs)` | 1-bit secret-taint constant-time trace verifier returning `#ok` + trace digest |
| `replay_bv_peephole(w)` | Verifies a bitvector peephole rewrite witness for `w.bit_width >= 1` |
| `compute_bundle_digest(version, domain_code, runtime_code, ct_code, payload)` | Deterministic 60-bit attestation digest over bundle header and payload |
| `seal_cert_bundle(domain_code, runtime_code, ct_code, payload)` | Constructs a versioned `CertBundle` stamped with its canonical digest |
| `serialize_cert_bundle(b)` | Serializes `b` into a canonical `[int]` wire word array |
| `verify_cert_bundle_bytes(raw)` | Fail-closed wire verifier checking length, version, and attestation digest |

---

## 5. Submodule & Contents Map (`src/cert_oracle/`)

| File | Capabilities | Responsibilities |
|---|---|---|
| `domain_replayer.zed` | `PortCaps = []` | Checked interval, congruence, division/shift safety, and Presburger/Farkas witness replayers |
| `runtime_replayer.zed` | `PortCaps = []` | Lexicographic termination, Perceus RC conservation, and 2D unimodular wavefront replayers |
| `binary_replayer.zed` | `PortCaps = []` | Constant-time `MOp` taint replayer, bitvector peephole checker, and `CertBundle` wire attestation |
| `parity_driver.zed` | `PortCaps = []` | 4-way differential parity driver returning checksum `1111` across all 3 replayers + bundle attestation |
| `bench_pmu.zed` | `PortCaps = []` | Hardware-PMU `1x -> 8x` `O(n)` and `O(1)` (`ExpectZero`) scaling benchmarks + negative controls |
| `cert_oracle_test.zed` | `PortCaps = []` | Core positive and single-field tamper-ablation negative-control unit tests (9 test functions) |
| `tests/cert_oracle_full_tests.zed` | `PortCaps = []` | Exhaustive branch, overflow, and edge-case tests covering all 5 library/driver modules (5 test functions) |

---

## 6. Running Tests & Parity Drivers

From the `libzed` repository root:

```bash
# Type-check all test and driver suites
zedc check src/cert_oracle/cert_oracle_test.zed
zedc check src/cert_oracle/tests/cert_oracle_full_tests.zed
zedc check src/cert_oracle/parity_driver.zed
zedc check src/cert_oracle/bench_pmu.zed

# Run unit & tamper-ablation test suites
zedc test --dot-assign src/cert_oracle/cert_oracle_test.zed
zedc test --dot-assign src/cert_oracle/tests/cert_oracle_full_tests.zed

# Run 4-way differential parity driver (returns 1111 when all 4 stages pass)
zedc run src/cert_oracle/parity_driver.zed
```
