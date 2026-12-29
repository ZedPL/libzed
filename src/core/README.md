# `libzed::core` — Nominal Brands, Flat Data Structures, Hashing & Interning

`libzed::core` (`src/core/`) is the foundational zero-dependency core of the `libzed` standard
library. Every module carries **zero ambient capabilities (`PortCaps = []`)**, **zero global
mutable state**, and **Perceus `RC = 1` in-place mutation** across contiguous arenas, bitsets,
disjoint-set forests, cryptographic hashes, and string interners.

Core design invariants:
- **Zero-byte nominal isolation (`src/core/brand.zed`):** Twelve `#semantic brand(#tag)` aliases
  prevent accidental index mix-ups (e.g., `NodeIdx` vs. `SymIdx` vs. `ByteOff`) at compile time
  while erasing to `0 B` at runtime.
- **Unboxed 60-bit word packing & half-word arithmetic:** `BitSet` packs 60 bits per `int` word
  with zero-loop `O(1)` SWAR popcount; `fnv1a_64_*` and `SplitMix64` use 32-bit half-word
  arithmetic with zero inner-loop BigInt heap allocations.
- **Domain-separated BLAKE3-256 (`src/core/hash.zed`):** Full multi-chunk Merkle-tree BLAKE3-256
  with `"ZEDH" v1` length-framed hashing (`FramedHasher`) and 9 distinct `HashDomain` tags.
- **Deterministic interning & single-edit recall (`src/core/intern.zed`):** Monotonic `SymIdx`
  assignment, `O(L)` Mersenne-prime (`2^61 - 1`) rolling prefix hashes, bounded Damerau-Levenshtein
  edit distance, and SymSpell `SpellingIndex` with deterministic `(dist, sym)` tie-breaking.

---

## 1. Quick Start — Arenas, Nominal Brands, BitSets & Undo Logs

All mutating operations thread immutable values cleanly under Zed's Perceus memory model, updating
unique (`RC = 1`) buffers in place with zero leaks.

```zed
PortCaps = [];

import src.core.brand.{ArenaIdx, TxMark, arena_is_valid, arena_raw};
import src.core.ds.{
    BitSet,
    IntArena,
    UndoLog,
    UnionFind,
    bitset_count,
    bitset_new,
    bitset_ones,
    bitset_set,
    bitset_union,
    int_arena_get,
    int_arena_new,
    int_arena_push,
    radix_sort_nonneg,
    uf_connected,
    uf_new,
    uf_union,
    undo_mark,
    undo_record,
    undo_rollback,
};

example_core_ds() -> int {
    // 1. Nominal-indexed owning arena
    (a1, id0) = int_arena_push(int_arena_new(), 42);
    (a2, id1) = int_arena_push(a1, 99);
    v1 = match int_arena_get(a2, id1) {
        #outOfBounds -> 0,
        v -> v,
    };

    // 2. 60-bit word-packed BitSet algebra
    bs_a = bitset_set(bitset_set(bitset_new(128), 3), 65);
    bs_b = bitset_set(bitset_new(128), 65);
    bs_u = bitset_union(bs_a, bs_b);
    ones = bitset_ones(bs_u);

    // 3. Iterative path-compressing UnionFind
    (uf1, _) = uf_union(uf_new(4), 0, 2);
    same = uf_connected(uf1, 0, 2);

    // 4. Transactional O(edits) UndoLog rollback
    table0 = [10, 20, 30];
    log0 = UndoLog(entries: []);
    mk = undo_mark(log0);
    log1 = undo_record(log0, 1, 20);
    table1 = table0.set(1, 777) else #outOfBounds -> @sentinel [];
    (_, table_restored) = undo_rollback(log1, table1, mk);

    // 5. Stable 8-bit LSD radix sort
    sorted = radix_sort_nonneg([500, 12, 300, 12]);
    ok_sum = if arena_is_valid(id0) && same && bitset_count(bs_u) == 2 && ones.len == 2 then 1 else 0;
    v1 + arena_raw(id0) + (table_restored.get(1) else #outOfBounds -> @sentinel 0)
        + (sorted.get(0) else #outOfBounds -> @sentinel 0) + ok_sum
}
```

---

## 2. Domain-Separated BLAKE3 Hashing & Reproducible `SplitMix64`

Use `FramedHasher` to build collision-resistant, domain-separated digests across compiler stages
(`#source`, `#ast`, `#type`, `#value`, `#kernelTerm`, `#zir`, `#module`, `#cert`, `#tensor`), or
call `blake3_u8` / `blake3_bytes` directly for raw BLAKE3-256 digests.

```zed
PortCaps = [];

import src.core.hash.{
    Digest256,
    blake3_hex_u8,
    digest_eq,
    digest_to_hex,
    fnv1a_64_u8,
    hasher_finalize,
    hasher_new,
    hasher_write_bool,
    hasher_write_int,
    hasher_write_u8_slice,
    prng_new,
    prng_range,
    prng_split,
};

example_core_hash() -> (Utf8String, bool, int) {
    // Domain-separated framed BLAKE3-256
    h0 = hasher_new(#ast);
    h1 = hasher_write_bool(h0, true);
    h2 = hasher_write_int(h1, 2026);
    h3 = hasher_write_u8_slice(h2, [122, 101, 100]);
    d_ast = hasher_finalize(h3);

    // Same payload under a different HashDomain produces a distinct digest
    d_zir = hasher_finalize(
        hasher_write_u8_slice(hasher_write_int(hasher_write_bool(hasher_new(#zir), true), 2026), [122, 101, 100]),
    );
    separated = !digest_eq(d_ast, d_zir);

    // Raw BLAKE3 hex + 64-bit FNV-1a + reproducible SplitMix64 stream splitting
    _ = blake3_hex_u8([122, 101, 100]);
    _ = fnv1a_64_u8([122, 101, 100]);
    worker = prng_split(prng_new(1337), 2);
    (_, roll) = prng_range(worker, 100);
    (digest_to_hex(d_ast), separated, roll)
}
```

---

## 3. String Interning, Dense Symbol Tables & SymSpell Suggestions

`StringInterner` assigns sequential `SymIdx` handles backed by a contiguous array and hash map;
`SymMap` and `SymSet` provide `O(1)` dense side tables keyed by `SymIdx`; and `SpellingIndex`
provides single-edit recall via Mersenne-prime rolling delete hashes verified by bounded
Damerau-Levenshtein distance.

```zed
PortCaps = [];

import src.core.intern.{
    damerau_levenshtein,
    interner_intern,
    interner_new,
    interner_resolve,
    rolling_build,
    rolling_delete_hash,
    spelling_insert,
    spelling_new,
    spelling_suggest,
    sym_map_get,
    sym_map_new,
    sym_map_set,
    sym_set_insert,
    sym_set_new,
    sym_set_to_list,
};

example_core_intern() -> (Utf8String, int, int) {
    (it1, s_alpha) = interner_intern(interner_new(), "alpha");
    (it2, s_apply) = interner_intern(it1, "apply");

    m1 = sym_map_set(sym_map_new(8), s_alpha, 100);
    score = match sym_map_get(m1, s_alpha) {
        #notFound -> -1,
        v -> v,
    };

    ss = sym_set_insert(sym_set_insert(sym_set_new(8), s_apply), s_alpha);
    _ = sym_set_to_list(ss);

    // SymSpell single-edit spelling index ("alpha" vs typo "alhpa")
    alpha_bytes = [97, 108, 112, 104, 97];
    typo_bytes = [97, 108, 104, 112, 97];
    idx1 = spelling_insert(spelling_new(), s_alpha, alpha_bytes);
    sugg = spelling_suggest(idx1, typo_bytes, 1, 3);
    best_name = match sugg.get(0) {
        #outOfBounds -> "",
        hit -> match interner_resolve(it2, hit.sym) {
            #outOfBounds -> "",
            name -> name,
        },
    };

    rh = rolling_build(alpha_bytes);
    _ = rolling_delete_hash(rh, 2);
    dist = damerau_levenshtein(alpha_bytes, typo_bytes, 2);
    (best_name, score, dist)
}
```

---

## 4. Public API Reference

### Nominal Brands (`src/core/brand.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `BrandKind` | `#arenaIdx \| #nodeIdx \| #edgeIdx \| #symIdx \| #fileIdx \| #byteOff \| #lineIdx \| #diagIdx \| #workId \| #txMark \| #seedKey \| #frameTag` |
| Branded index aliases | `ArenaIdx`, `NodeIdx`, `EdgeIdx`, `SymIdx`, `FileIdx`, `ByteOff`, `LineIdx`, `DiagIdx`, `WorkId`, `TxMark`, `SeedKey`, `FrameTag` (`int with brand(#tag)`) |
| `BrandMeta` | `struct { tag: BrandKind, erased_bytes: int[0..], removable: bool, enters_value_eq: bool }` |
| `brand_tag_name(tag)` / `brand_tag_code(tag)` | Canonical camelCase tag name / stable `1..=12` domain code |
| `invalid_idx()` | Returns unassigned index sentinel `-1` |
| `arena_idx` / `arena_raw` / `arena_is_valid` | Wrap, unwrap, and validate `ArenaIdx` (`>= 0`) |
| `node_idx` / `node_raw` / `node_is_valid` / `node_cmp` | Wrap, unwrap, validate, and order `NodeIdx` |
| `edge_idx` / `edge_raw` / `edge_is_valid` | Wrap, unwrap, and validate `EdgeIdx` |
| `sym_idx` / `sym_raw` / `sym_is_valid` / `sym_cmp` | Wrap, unwrap, validate, and order `SymIdx` |
| `file_idx` / `file_raw` / `file_is_valid` | Wrap, unwrap, and validate `FileIdx` |
| `byte_off` / `byte_off_raw` / `byte_off_add` / `byte_off_diff` | Wrap, unwrap, translate, and diff `ByteOff` positions |
| `line_idx`/`line_raw`, `diag_idx`/`diag_raw`, `work_id`/`work_raw`, `tx_mark`/`tx_raw`, `seed_key`/`seed_raw`, `frame_tag`/`frame_raw` | Wrap and unwrap nominal line, diagnostic, work, transaction, PRNG seed, and frame tag handles |

### Flat Data Structures (`src/core/ds.zed` & `src/core/ds/{arrays,bitset,radix,union_find}.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `fill_ints(n, v)` / `fill_bools(n, v)` / `iota_ints(n)` | `O(N)` contiguous array constructors (`max(0, n)`) |
| `IntArena` | `int_arena_new()`, `int_arena_len(a)`, `int_arena_is_empty(a)`, `int_arena_push(a, val) -> (IntArena, ArenaIdx)`, `int_arena_get(a, id) -> int \| #outOfBounds`, `int_arena_set(a, id, val) -> IntArena \| #outOfBounds` |
| `StrArena` | `str_arena_new()`, `str_arena_len(a)`, `str_arena_push(a, val) -> (StrArena, ArenaIdx)`, `str_arena_get(a, id) -> Utf8String \| #outOfBounds` |
| `DenseIntMap` | `dense_map_new(cap)`, `dense_map_len(m)`, `dense_map_set(m, k, v)`, `dense_map_get(m, k) -> int \| #notFound`, `dense_map_contains(m, k)`, `dense_map_remove(m, k)` |
| `BitSet` | `bitset_new(num_bits)`, `bitset_set(bs, idx)`, `bitset_clear(bs, idx)`, `bitset_test(bs, idx)`, `bitset_count(bs)`, `bitset_is_empty(bs)`, `bitset_union(a, b)`, `bitset_inter(a, b)`, `bitset_diff(a, b)`, `bitset_ones(bs)` |
| `UnionFind` | `uf_new(n)`, `uf_len(uf)`, `uf_components(uf)`, `uf_find_root(uf, x)`, `uf_find(uf, x) -> (UnionFind, int)`, `uf_union(uf, a, b) -> (UnionFind, bool)`, `uf_connected(uf, a, b)` |
| `UndoLog` / `UndoEntry` | `undo_mark(log) -> TxMark`, `undo_record(log, slot, prev_val)`, `undo_rollback(log, table, mark) -> (UndoLog, [int])` |
| `radix_sort_pairs(keys, vals)` / `radix_sort_nonneg(xs)` | Stable 8-bit LSD radix sort for signed parallel pairs or keys-only arrays in `O(N * byte_width)` |

### Hashing & PRNG (`src/core/hash.zed` & `src/core/hash/blake3.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `Digest256` | `struct { words: [int] }` (8 little-endian 32-bit words); `digest_to_hex(d)`, `digest_eq(a, b)` (constant-time), `digest_cmp(a, b)` |
| `blake3_u8(msg)` / `blake3_bytes(bs)` / `blake3_hex_u8(msg)` | Unkeyed BLAKE3-256 over `[int]` or zero-copy `Bytes` |
| `HashDomain` | `#source \| #ast \| #type \| #value \| #kernelTerm \| #zir \| #module \| #cert \| #tensor`; `hash_domain_tag(d)`, `hash_domain_context(d)` |
| `FramedHasher` | `hasher_new(domain)`, `hasher_write_{bool,int,list_len,u8_slice,bytes,digest}`, `hasher_finalize(h) -> Digest256` |
| `fnv1a_64_u8(data)` / `fnv1a_64_bytes(bs)` | Exact 64-bit FNV-1a hash using unboxed 32-bit halves |
| `SplitMix64` | `prng_new(seed)`, `prng_next(p) -> (SplitMix64, int)`, `prng_range(p, bound) -> (SplitMix64, int)`, `prng_split(p, stream_id) -> SplitMix64` |
| `src.core.hash.blake3` | Low-level `u32_mask`, `u64_mask`, `u32_add`, `u64_add`, `u64_mul`, `b3_iv`, `b3_hash_with_key`, `b3_hash_bytes_with_key` |

### Interning & Spelling (`src/core/intern.zed` & `src/core/intern/spelling.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `StringInterner` | `interner_new()`, `interner_len(it)`, `interner_lookup(it, s) -> SymIdx \| #notFound`, `interner_intern(it, s) -> (StringInterner, SymIdx)`, `interner_resolve(it, id) -> Utf8String \| #outOfBounds` |
| `SymMap` | `sym_map_new(cap)`, `sym_map_len(m)`, `sym_map_set(m, k, v)`, `sym_map_get(m, k) -> int \| #notFound`, `sym_map_contains(m, k)`, `sym_map_remove(m, k)` |
| `SymSet` | `sym_set_new(cap)`, `sym_set_insert(s, k)`, `sym_set_remove(s, k)`, `sym_set_contains(s, k)`, `sym_set_len(s)`, `sym_set_to_list(s) -> [SymIdx]` |
| `RollingHash` | `rolling_build(bs)`, `rolling_slice(rh, lo, hi)`, `rolling_delete_hash(rh, del_idx)` (mod `2^61 - 1`) |
| `damerau_levenshtein(a, b, max_dist)` | Bounded Optimal String Alignment edit distance (`max_dist + 1` if exceeded) |
| `SpellingIndex` / `SpellingEntry` / `Suggestion` | `spelling_new()`, `spelling_len(idx)`, `spelling_insert(idx, sym, word_bytes)`, `spelling_suggest(idx, query_bytes, max_dist, limit) -> [Suggestion]` |

---

## 5. Submodule & Contents Map (`src/core/`)

| File | Role & Contents |
|---|---|
| `src/core/prelude.zed` | Core prelude types & helpers: `Ordering`, `IntOption`/`BoolOption`/`StrOption`, `IntResult`/`StrResult`, `Pair`, `compare`, `unwrap_or`/`result_or`, 64-bit `popcount`/`clz`/`ctz`/`rotl`/`rotr`/`bswap`/`bitreverse`, and `Cursor` tree navigation (`PortCaps = []`) |
| `src/core/brand.zed` | 12 zero-byte `#semantic brand(#tag)` index types, `BrandKind`, `BrandMeta`, wrap/unwrap/validate/compare helpers |
| `src/core/ds.zed` | Public facade for `IntArena`, `StrArena`, `DenseIntMap`, `BitSet`, `UnionFind`, `UndoLog`, and radix sort |
| `src/core/ds/arrays.zed` | Leaf `O(N)` array builders & bounds-checked `RC = 1` helpers (`fill_ints_raw`, `fill_bools_raw`, `iota_ints_raw`, `fill_f64_raw`, `zeros_f64_raw`, `get_int_raw`, `get_f64_raw`, `set_int_raw`, `set_f64_raw`, `next_pow2_clamped`, `is_pow2_min`) shared across `libzed` |
| `src/core/ds/bit_ops.zed` | 60-bit unboxed word primitives (`bs_word_bits`, `bs_word_mask`, `bs_word_not`, `bs_word_popcount`, `bs_word_ctz`) and `nonneg_bit_len` (`PortCaps = []`) |
| `src/core/ds/bitset.zed` | 60-bit word-packed bitset kernels delegating `bs_word_mask` / `bs_word_popcount` to `bit_ops` and `O(W + popcount)` `bs_words_ones` |
| `src/core/ds/radix.zed` | Stable 8-bit LSD radix sort kernels (`radix_sort_pairs_impl`, `radix_sort_keys_impl`) |
| `src/core/ds/union_find.zed` | Iterative two-pass path-compressing union-by-rank kernels (`uf_find_root_raw`, `uf_compress_path`, `uf_find_raw`, `uf_union_raw`) |
| `src/core/hash.zed` | `Digest256`, `HashDomain`, `"ZEDH" v1` `FramedHasher`, `blake3_u8`/`blake3_bytes`, 64-bit FNV-1a, `SplitMix64` PRNG |
| `src/core/hash/blake3.zed` | Official 7-round BLAKE3-256 compression, Merkle-tree chunking (`> 1024 B`), and 32/64-bit modular helpers |
| `src/core/hash/fx.zed` | Fast deterministic `rustc-hash` 64-bit `FxHasher` mixer (`fx_hasher_new`, `fx_hash_{u64,bytes,str}`, `PortCaps = []`) |
| `src/core/hash/det.zed` | Fixed-seed, platform-width-independent length-framed 64-bit `DetHasher` & `DetBuildHasher` (`PortCaps = []`) |
| `src/core/hash/xxh64.zed` | Official 64-bit `XXH64` non-cryptographic hash (`xxh64_u8`, `xxh64_bytes`, `xxh64_str`, `PortCaps = []`) |
| `src/core/intern.zed` | `StringInterner`, `SymMap`, `SymSet`, `RollingHash`, `damerau_levenshtein`, and SymSpell `SpellingIndex` |
| `src/core/intern/avl.zed` | Flat-arena iterative AVL symbol tree (`AvlArena`, `avl_insert`, `avl_remove`, `avl_in_order`) with free-list reuse (`PortCaps = []`) |
| `src/core/intern/spelling.zed` | Mersenne-prime (`2^61 - 1`) rolling prefix/delete hash arrays and banded 3-row OSA edit distance kernel |
| `src/core/bench_pmu.zed` | Hardware-PMU `1x -> 8x` scaling benchmarks and fail-closed negative controls for `libzed::core` |
| `src/core/parity_driver.zed` | 4-way differential parity driver (`main() -> int`) exercising all `src/core/` modules |
| `src/core/tests/core_brand_ds_tests.zed` | Unit & edge-case tests for `brand`, `ds`, `ds/arrays`, `ds/bitset`, `ds/radix`, `ds/union_find` |
| `src/core/tests/core_hash_intern_tests.zed` | Unit & edge-case tests for `hash`, `hash/blake3`, `intern`, and `intern/spelling` |
| `src/core/tests/core_pushdown_tests.zed` | Unit & vector tests for `ds/bit_ops`, `hash/{fx,det,xxh64}`, and `intern/avl` |
| `src/core/tests/core_drivers_tests.zed` | Smoke & coverage tests for `bench_pmu.zed` and `parity_driver.zed` |

---

## 6. Running Tests & Drivers

From the `libzed` repository root:

```bash
# Type-check all unit test suites and drivers
zedc check src/core/tests/core_brand_ds_tests.zed
zedc check src/core/tests/core_hash_intern_tests.zed
zedc check src/core/tests/core_drivers_tests.zed
zedc check src/core/parity_driver.zed

# Run unit test suites
zedc test src/core/tests/core_brand_ds_tests.zed
zedc test src/core/tests/core_hash_intern_tests.zed
zedc test src/core/tests/core_drivers_tests.zed

# Run the deterministic 4-way parity driver
zedc run src/core/parity_driver.zed

# Run Hardware-PMU 1x -> 8x scaling benchmarks (Linux with perf counters)
ZED_BENCH_REQUIRE_PMU=1 zedc bench --require-pmu src/core/bench_pmu.zed
```
