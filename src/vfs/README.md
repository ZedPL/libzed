# `libzed::vfs` — Container-Agnostic Virtual Filesystem & Universal `PerceusResource` Lifecycle Engine

`libzed::vfs` (`src/vfs/`) is a pure-Zed, zero-capability (`PortCaps = []`) container-agnostic
virtual filesystem and resource-lifecycle package. It mounts **ZIP (including ZIP64)**, **TAR
(ustar / GNU `'L'` / PAX `'x'`/`'g'` / base-256)**, **RAR5**, and compressed TAR containers
(`.tar.gz`, `.tar.bz2`, `.tar.xz`) directly over zero-copy `VfsSlice` byte windows, resolves
nested `!/` archive chains and recursive directory walks under a shared anti-bomb budget, caches
decompressed entries in a genuine `O(log K)` binary min-heap + open-addressed hash-indexed LRU
cache, and provides a universal constant-stack `PerceusResource` dependency-DAG drop pool with
idempotency-enforced `retry` and `hedge` policies.

### Key Design Invariants

- **Zero ambient capabilities (`PortCaps = []`):** All container sniffing, mounting, decompression,
  path normalization, LRU caching, and resource accounting are pure and value-threaded; temporary
  disk spill requires an explicit `has_temp_dir_cap: true` policy flag (fail-closed
  `#missingTempDirCap` otherwise).
- **Zero-copy stored views (`VfsSlice`):** `vfs_slice_subslice` creates `O(1)` byte windows into
  the parent backing buffer without copying payload bytes, recording exact offsets for stored ZIP,
  TAR, and RAR5 entries.
- **Anti-bomb & path-confinement guards (`policy.zed`, `slice.zed`):** `VfsAllowance` enforces
  cumulative inflated bytes (`64 MiB` default), compression ratio (`100x` above `4 KiB`), nesting
  depth (`16`), open FD caps (`256`), and per-container entry caps (`100,000`). `vfs_normalize_vfs_path`
  rejects `..`, leading `/`, backslashes, drive letters, NULs, and invalid UTF-8 with
  `#unsafeArchivePath`.
- **Conserved `PerceusResource` DAG teardown (`resource.zed`, `resource/dag_drop.zed`):**
  Constant-stack iterative reverse-dependency release guarantees every acquired handle, FD, and
  spill file is physically finalized at most once (`res_is_conserved` and `vfs_context_is_clean`).

---

## 1. Quick Start — Zero-Copy `VfsSlice`, Path Normalization & Nested `!/` Chains

Construct zero-copy slices, normalize untrusted archive paths fail-closed, split `!/` nested
container chains, and configure a default `VfsContext`.

```zed
PortCaps = [];

import src.vfs.core.{
    vfs_context_default,
    vfs_context_is_clean,
    vfs_teardown_context,
};
import src.vfs.slice.{
    VfsSlice,
    vfs_normalize_entry_path,
    vfs_slice_from_bytes,
    vfs_slice_read_u8,
    vfs_slice_subslice,
    vfs_split_chain,
};

example_vfs_slice_and_paths() -> bool {
    // 1. Zero-copy subslice over a byte buffer ("hello world")
    root = vfs_slice_from_bytes([104, 101, 108, 108, 111, 32, 119, 111, 114, 108, 100]);
    sub_ok = match vfs_slice_subslice(root, 6, 5) {
        (s is VfsSlice) -> match vfs_slice_read_u8(s, 0) {
            119 -> s.len == 5,
            _ -> false,
        },
        #outOfBounds -> false,
    };

    // 2. Reject path traversal fail-closed ("../a")
    sec_ok = match vfs_normalize_entry_path([46, 46, 47, 97]) {
        #unsafeArchivePath -> true,
        _ -> false,
    };

    // 3. Split nested container chain ("a.zip!/b.txt")
    chain_ok = match vfs_split_chain([97, 46, 122, 105, 112, 33, 47, 98, 46, 116, 120, 116]) {
        #unsafeArchivePath -> false,
        segs -> segs.len == 2,
    };

    // 4. Default VfsContext cleanly tears down with zero leaked FDs/resources
    ctx0 = vfs_context_default();
    ctx1 = vfs_teardown_context(ctx0);

    sub_ok && sec_ok && chain_ok && vfs_context_is_clean(ctx1)
}
```

---

## 2. Two-Tier `O(log K)` LRU Cache & Cost-Driven Materialization Policy

Combine `vfs_decide_materialization` with `VfsSliceCache` to choose between `#zeroCopy`,
`#streamDirect`, `#memCache`, and `#tempSpill` and track cache hits, misses, and evictions.

```zed
PortCaps = [];

import src.vfs.cache.{
    vfs_cache_clear,
    vfs_cache_get,
    vfs_cache_insert_bytes,
    vfs_cache_new,
    vfs_cache_tracker_new,
};
import src.vfs.policy.{
    VFS_HINT_REPEATED,
    VFS_PLAN_MEM_CACHE,
    vfs_cache_policy_default,
    vfs_decide_materialization,
    vfs_tracker_is_clean,
};

example_vfs_cache_and_policy() -> bool {
    pol = vfs_cache_policy_default();
    plan_ok = match vfs_decide_materialization(pol, false, 1024, VFS_HINT_REPEATED(), 3) {
        (p is int) -> p == VFS_PLAN_MEM_CACHE(),
        _ -> false,
    };

    c0 = vfs_cache_new(4096, 8192);
    t0 = vfs_cache_tracker_new();
    path = [100, 97, 116, 97, 46, 98, 105, 110];
    (c1, t1) = vfs_cache_insert_bytes(c0, t0, 1, path, [1, 2, 3, 4]);
    (c2, t2, hit_slice, found) = vfs_cache_get(c1, t1, 1, path);
    (_, t3) = vfs_cache_clear(c2, t2);

    plan_ok && found && hit_slice.len == 4 && t2.cache_hits == 1 && vfs_tracker_is_clean(t3)
}
```

---

## 3. `PerceusResource` Dependency-DAG Pool & Idempotent Retry/Hedge Policies

Track dependent resource handles with guaranteed reverse-dependency finalization and enforce
`WriteIdempPolicy` before retrying or hedging external writes.

```zed
PortCaps = [];

import src.vfs.resource.{
    BACKOFF_EXP,
    RetryOut,
    res_acquire,
    res_acquire_with_deps,
    res_is_conserved,
    res_policy_idempotent,
    res_policy_non_idempotent,
    res_pool_new,
    res_release,
    res_retry_checked,
    res_spec_default,
    res_spec_spill_file,
};

example_perceus_resource_and_retry() -> bool {
    p0 = res_pool_new(true);
    (p1, parent_id) = res_acquire(p0, res_spec_spill_file(1, 512));
    match res_acquire_with_deps(p1, res_spec_default(2), [parent_id]) {
        #invalidResource -> false,
        (p2, child_id) -> {
            // Release parent first; child retains parent until child is released
            p3 = res_release(p2, parent_id);
            still_open = p3.open_resources == 2;
            p4 = res_release(p3, child_id);
            conserved = res_is_conserved(p4);

            // Non-idempotent external write is rejected before attempt 1
            non_idemp_rejected = match res_retry_checked(
                res_policy_non_idempotent(),
                3,
                BACKOFF_EXP(),
                10,
                2,
                100,
                0,
                500,
                [5, 5],
                [1, 0],
                42,
            ) {
                #nonIdempotentRetry -> true,
                _ -> false,
            };

            // Idempotent write succeeds on retry attempt 2
            idemp_ok = match res_retry_checked(
                res_policy_idempotent(),
                3,
                BACKOFF_EXP(),
                10,
                2,
                100,
                0,
                500,
                [5, 5],
                [1, 0],
                42,
            ) {
                (out is RetryOut) -> out.value == 42 && out.attempts == 2,
                _ -> false,
            };

            still_open && conserved && non_idemp_rejected && idemp_ok
        },
    }
}
```

---

## 4. Public API Reference

### Unified VFS Facade & Container Mount (`core.zed`, `container.zed`)

| Symbol | Module | Signature / Description |
|---|---|---|
| `VfsContext` / `VfsWalkItem` / `VfsWalkFrame` | `core` | Bundled `VfsState` + `ResPool`, recursive walk item (`virtual_path`, `depth`, `uncomp_size`, `is_dir`, `is_stored`), and stack frame |
| `vfs_state_new(policy, budget)` / `vfs_context_new(policy, budget)` / `vfs_context_default()` | `core` | Constructs VFS state and context with default or custom policy/budget |
| `vfs_teardown_state(st)` / `vfs_teardown_context(ctx)` / `vfs_context_is_clean(ctx)` | `core` | Clears transient cache/spill entries and verifies zero-leak conservation |
| `vfs_resolve_chain(root_slice, chain, leaf_hint, expected_reads, st0)` | `core` | Resolves arbitrary nested `!/` archive chains -> `(VfsSlice, VfsState) \| <errors>` |
| `vfs_walk_recursive(root_slice, max_depth, st0)` | `core` | Iterative depth-bounded recursive archive walk -> `([VfsWalkItem], VfsState) \| <errors>` |
| `VfsState` | `container` | Holds `allowance`, `policy`, `tracker`, `cache`, and `next_spill_id` |
| `vfs_sniff_slice(s)` | `container` | `O(1)` container magic sniffer returning format ID (`0..=6`) |
| `vfs_open_slice(s, st)` | `container` | Sniffs and mounts ZIP, TAR, RAR5, or compressed TAR (`.gz`/`.bz2`/`.xz`) -> `(VfsMount, VfsState) \| <errors>` |
| `vfs_open_entry(m, raw_path, hint, expected_reads, st)` | `container` | Opens and materializes a container entry by path using the cost policy and LRU cache |

### Slices, Paths, Policies & Anti-Bomb Budget (`slice.zed`, `policy.zed`)

| Symbol | Module | Signature / Description |
|---|---|---|
| `SliceBackingKind` (`#bytes \| #file \| #spill`) / `VfsSlice` | `slice` | Zero-copy byte window (`data`, `offset`, `len`, `backing_kind`, `backing_id`, `content_hash`) |
| `vfs_slice_from_bytes(data)` / `vfs_slice_from_backing(data, kind, id)` / `vfs_slice_identity(s)` | `slice` | Slice constructors and 61-bit cache identity hash |
| `vfs_slice_subslice(s, rel_off, sub_len)` / `vfs_slice_read_u8` / `vfs_slice_subslice_read_u8_o1` / `vfs_slice_u16_le` / `vfs_slice_u32_le` / `vfs_slice_read_all` | `slice` | Bounds-checked zero-copy slicing and little-endian readers |
| `vfs_normalize_vfs_path(raw)` / `vfs_normalize_entry_path(raw)` / `vfs_split_chain(spec)` / `vfs_path_hash(path)` | `slice` | Fail-closed path normalization, `!/` chain splitting, and path hashing |
| `VfsPlanKind` (`#zeroCopy \| #streamDirect \| #memCache \| #tempSpill`) / `VfsHintKind` (`#singleSeq \| #repeated \| #random \| #nested`) | `policy` | Materialization plans and access hints (plus `vfs_plan_*` / `vfs_hint_*` ID converters) |
| `VfsCachePolicy` / `vfs_cache_policy_default()` / `vfs_decide_materialization(...)` | `policy` | Cost-driven 4-plan selector with fail-closed `#missingTempDirCap` check |
| `VfsBudgetConfig` / `vfs_budget_default()` / `VfsAllowance` / `vfs_allowance_{new,enter_nested,check_ratio,reserve}` | `policy` | Shared anti-bomb budget enforcing nesting depth, ratio, and cumulative inflated bytes |
| `VfsTracker` / `vfs_tracker_{new,is_clean,open_spill,drop_spill}` | `policy` | Live/peak FD, spill-file, zero-copy, decompression, and cache telemetry |

### Two-Tier `O(log K)` LRU Cache (`cache.zed`, `cache/index.zed`)

| Symbol | Signature / Description |
|---|---|
| `VfsLruTier` / `VfsSliceCache` | Binary min-heap + open-addressed hash-indexed LRU tier (`mem` + `spill` tiers) |
| `vfs_lru_tier_new(cap_bytes)` / `vfs_lru_pop_oldest(tier)` / `vfs_lru_get_and_touch(...)` / `vfs_lru_insert(...)` | `O(1)` lookup / `O(log K)` touch and eviction tier primitives |
| `vfs_cache_new(max_mem_bytes, max_spill_bytes)` / `vfs_cache_tracker_new()` | Constructs a two-tier `VfsSliceCache` and `VfsTracker` |
| `vfs_cache_insert` / `vfs_cache_insert_bytes` / `vfs_cache_get` / `vfs_cache_evict_spill_for` / `vfs_cache_clear` | Cache operations maintaining `VfsTracker` hit/miss/eviction and spill FD telemetry |

### Container Parsers (`zip_view.zed`, `tar_view.zed`, `rar_view.zed`)

| Symbol | Module | Signature / Description |
|---|---|---|
| `VfsFmtKind` (`#unknown \| #zip \| #tar \| #rar5 \| #gzip \| #bzip2 \| #xz`) / `VfsEntryRec` / `VfsMount` | `zip_view` | Shared container mount and `O(1)` open-addressed path table |
| `vfs_build_mount(format, backing, entries)` / `vfs_mount_lookup(m, norm_path)` / `vfs_empty_entry_rec()` | `zip_view` | Builds duplicate-checked `VfsMount` and looks up normalized entry index (`-1` if absent) |
| `vfs_mount_zip(s, max_entries)` / `vfs_mount_zip_bytes(data, max_entries)` | `zip_view` | Zero-copy PKZIP/ZIP64 parser (Stored + Deflate, LFH cross-verification) |
| `vfs_tar_header_valid(s)` / `vfs_mount_tar(s, max_entries)` / `vfs_mount_tar_bytes(data, max_entries)` | `tar_view` | Zero-copy POSIX ustar / GNU `'L'` / PAX `'x'`/`'g'` / base-256 TAR parser |
| `vfs_rar5_has_magic(s)` / `vfs_mount_rar5(s, max_entries)` / `vfs_mount_rar5_bytes(data, max_entries)` | `rar_view` | Zero-copy RAR5 parser with CRC-32, encryption, and split/solid rejection |

### `PerceusResource` Pool, Retry & Hedge Policies (`resource.zed`)

| Symbol | Signature / Description |
|---|---|
| `BackoffKind` (`#const \| #linear \| #exp`) / `HedgeWinner` (`#primary \| #secondary`) | Retry backoff modes and hedge race winner tags |
| `ResSpec` / `res_spec_default(type_id)` / `res_spec_closing_on_error(type_id)` / `res_spec_spill_file(type_id, spill_bytes)` | Resource handle descriptors |
| `ResPool` / `res_pool_new(record_order)` / `res_is_conserved(p)` | SoA Perceus resource pool and conservation invariant check |
| `res_acquire` / `res_acquire_with_deps` / `res_clone` / `res_close_once` / `res_begin_borrow` / `res_end_borrow` / `res_notify_error` / `res_release` | Reference-counted DAG lifecycle with borrow-deferred physical close and error-triggered close |
| `res_is_closed_o1(p, id)` / `res_idemp_close_noop_o1(p, id)` | `O(1)` close-state and idempotent-close checks |
| `WriteIdempPolicy` / `res_policy_{pure,idempotent,non_idempotent,with_key,allows_retry_o1}` | Write-idempotency policy constructors and `O(1)` guard |
| `res_backoff_delay_ns(...)` / `res_retry_checked(...)` (`RetryOut`) / `res_hedge_checked(...)` (`HedgeOut`) | Deterministic deadline-bounded retry and hedged-request race evaluators |

---

## 5. Submodule & Contents Map (`src/vfs/`)

| File | Capability | Lines | Responsibility |
|---|---|---:|---|
| `src/vfs/core.zed` | `PortCaps = []` | 270 | Unified VFS & `PerceusResource` facade (`VfsContext`, `vfs_resolve_chain`, `vfs_walk_recursive`) |
| `src/vfs/core/chain.zed` | `PortCaps = []` | 264 | Nested `!/` chain resolution engine and recursive-walk probing helpers |
| `src/vfs/container.zed` | `PortCaps = []` | 269 | Container-agnostic mount (`vfs_open_slice`), format sniffer, and entry opening (`vfs_open_entry`) |
| `src/vfs/container/materialize.zed` | `PortCaps = []` | 197 | Low-level format sniffing, stored zero-copy extraction, decompression, and memory/spill materialization |
| `src/vfs/slice.zed` | `PortCaps = []` | 369 | Zero-copy `VfsSlice` byte windows, fail-closed path normalization, and `!/` chain splitting |
| `src/vfs/policy.zed` | `PortCaps = []` | 318 | 4-plan materialization policy, `VfsAllowance` anti-bomb budget, and `VfsTracker` telemetry |
| `src/vfs/cache.zed` | `PortCaps = []` | 466 | Two-tier `O(log K)` binary min-heap + open-addressed hash-indexed LRU decompression cache |
| `src/vfs/cache/index.zed` | `PortCaps = []` | 202 | Hash-table probing/rehashing/backshift-delete and binary min-heap sift kernels for `VfsLruTier` |
| `src/vfs/zip_view.zed` | `PortCaps = []` | 401 | Zero-copy ZIP/ZIP64 container parser and shared `VfsMount` `O(1)` open-addressed path index |
| `src/vfs/zip_view/headers.zed` | `PortCaps = []` | 259 | Low-level PKZIP/ZIP64 EOCD, Central Directory, extra-field, and Local File Header verifiers |
| `src/vfs/tar_view.zed` | `PortCaps = []` | 207 | Zero-copy `.tar` container parser (ustar / GNU `'L'` / PAX `'x'`/`'g'` / base-256) |
| `src/vfs/tar_view/header.zed` | `PortCaps = []` | 293 | Low-level ustar checksum, octal/base-256 integer, and PAX extended-header wire parsers |
| `src/vfs/rar_view.zed` | `PortCaps = []` | 291 | Zero-copy RAR5 container parser with magic, EOA, CRC-32, encryption, and split/solid checks |
| `src/vfs/rar_view/blocks.zed` | `PortCaps = []` | 167 | Low-level RAR5 vint decoding, extra-area encryption scan, and block/file-tail parsers |
| `src/vfs/resource.zed` | `PortCaps = []` | 495 | Extensible `PerceusResource` pool, conservation tracker, and `retry`/`hedge` idempotency policies |
| `src/vfs/resource/dag_drop.zed` | `PortCaps = []` | 142 | Constant-stack iterative `O(V + E)` reverse-dependency DAG teardown kernel |
| `src/vfs/resource/policy.zed` | `PortCaps = []` | 198 | Deterministic retry backoff schedule and hedged-request race kernels |
| `src/vfs/parity_driver.zed` | `PortCaps = []` | 33 | End-to-end differential parity driver emitting bit-identical `1111` across optimization tiers |
| `src/vfs/vfs_test.zed` | `PortCaps = []` | 491 | Full-stack unit test suite covering `container.*`, `core.*`, and all sub-suites |
| `src/vfs/tests/vfs_base_suite.zed` | `PortCaps = []` | 336 | Unit test suite for `slice`, `policy`, `cache.index`, and `cache` |
| `src/vfs/tests/vfs_res_suite.zed` | `PortCaps = []` | 218 | Unit test suite for `resource`, `resource.dag_drop`, and `resource.policy` |
| `src/vfs/tests/vfs_zip_suite.zed` | `PortCaps = []` | 410 | Unit test suite for `zip_view.headers` and `zip_view` |
| `src/vfs/tests/vfs_tar_rar_suite.zed` | `PortCaps = []` | 381 | Unit test suite for `tar_view.*` and `rar_view.*` |

---

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check all VFS test suites and the parity driver
zedc check src/vfs/vfs_test.zed
zedc check src/vfs/tests/vfs_base_suite.zed
zedc check src/vfs/tests/vfs_res_suite.zed
zedc check src/vfs/tests/vfs_zip_suite.zed
zedc check src/vfs/tests/vfs_tar_rar_suite.zed
zedc check src/vfs/parity_driver.zed

# Run VFS unit test suites
zedc test src/vfs/vfs_test.zed
zedc test src/vfs/tests/vfs_base_suite.zed
zedc test src/vfs/tests/vfs_res_suite.zed
zedc test src/vfs/tests/vfs_zip_suite.zed
zedc test src/vfs/tests/vfs_tar_rar_suite.zed

# Run differential parity driver (expected exit/output: 1111)
zedc run src/vfs/parity_driver.zed
```
