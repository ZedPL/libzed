# `libzed` — The Platform Standard Library of the ZedPL (`zedpl`) Programming Language

`libzed` (`ZedPL/libzed`) is the **Tier 1** pure-Zed **Platform Standard Library** shipped
alongside the `zedpl` compiler (`ZedPL/zedc`), layered cleanly atop the embedded `zedpl`
prelude (`core`, `math`, `text`, `interval_set`, `algebras`, `linalg`, `codec`, `codec_text`,
`codec_bin`). Every compilation unit in `libzed` is organized into explicit **packages** with
zero ambient capabilities by default (`PortCaps = []`).

## 3-Tier Library Architecture (`libzed` vs `libzed-framework`)

```text
Tier 0: ZedPL/zedc (embedded prelude & runtime)
          ▲  zero dependencies on libzed or libzed-framework
Tier 1: ZedPL/libzed (Platform Standard Library + Core Dense Linear Algebra — THIS REPO, shipped with compiler)
          ▲  strictly downward-only (`libzed -> libzed-framework` = 0 imports)
Tier 2: ZedPL/libzed-framework (Domain Frameworks & Vertical Engines — 29 migrated packages)
          ▲
Tier 3: Downstream Applications & Benchmarks (e.g., ZedPL/zed-benchmarks)
```

- **Platform Core & Canonical Linear Algebra (`ZedPL/libzed`):** Ships with the compiler and
  owns all **16** foundational platform packages (`core`, `collections`, `math`, `random`,
  `algo`, `graph`, `geom`, `text`, `parsing`, `sys`, `crypto`, `codec`, `compress`, `net`,
  `proto`, `vfs`) plus the **10** canonical core dense tensor & linear algebra modules in
  `src/tensor/` (`core`, `ops`, `contract`, `linalg`, `qr`, `eigen`, and their 4 unit test
  suites). Zero upward imports into `libzed-framework`.
- **Domain Frameworks & Vertical Engines (`ZedPL/libzed-framework`):** Separate Tier 2
  repository depending strictly downward on `libzed` (`dependencies = "libzed=../libzed";`).
  Houses all **29** migrated framework packages — databases & storage (`zedqlite`, `db`),
  ML/AD/quantization/DataFrames/charting (`tensor` ML/AD/quant/DLPack 19 modules, `ml`,
  `ml_ext`, `ml_unified`, `dataframe`, `charting`, `bench_charts`), web servers (`net_server`,
  `http_arena_server`), verification/solvers/fuzzing (`smt`, `fuzz_smt`, `tla_model` including
  relocated `qsbr_epoch_tla.zed`, `cert_oracle`), robotics/embedded/audio/DSP (`copper`,
  `arduino`, `mcu_emit`, `embedded_synth`, `audio`, `dsp`), distributed/simulation/GPU/meta
  tooling (`sim`, `cluster`, `gpu_sym`, `cache_abi`, `backlink`, `compiler_ext`, `meta`), and
  cross-package E2E integration suites (`integration_tests` + 25 migrated framework suites
  under `libzed-framework/tests/`).

## Domain Directory Layout (`src/`)

All **`392`** `.zed` files under `src/` (including internal submodules and package tests) are
organized across **`17`** domain package directories (`16` platform-core packages + `src/tensor/`
canonical core linear algebra; zero flat `src/*.zed` files). Every pure package carries zero
ambient capabilities (`PortCaps = []`); only capability-safe I/O packages receive explicit
least-privilege grants in [`zed.manifest`](zed.manifest).

### `src/core/` — Nominal Brands, Data Structures, Hashing, Interning & Canonical Leaf Utilities
- `src/core/brand.zed`: Zero-byte `#semantic brand(#tag)` nominal handle facets (`ArenaIdx`, `NodeIdx`, `EdgeIdx`, `SymIdx`, `FileIdx`, `ByteOff`, `LineIdx`, `DiagIdx`, `WorkId`, `TxMark`, `SeedKey`, `FrameTag`).
- `src/core/ds.zed`: Flat `IntArena`/`StrArena`, direct-indexed `DenseIntMap`, 60-bit unboxed word-packed `BitSet`, iterative path-compressing `UnionFind`, `O(edits)` transactional `UndoLog`, and stable 8-bit LSD radix sort.
- `src/core/hash.zed`: Domain-separated length-framed BLAKE3-256 (`FramedHasher`, `Digest256`, full multi-block/multi-chunk Merkle tree), exact 64-bit FNV-1a, and reproducible keyed `SplitMix64` PRNG.
- `src/core/intern.zed`: Arena `StringInterner`, dense `SymMap`/`SymSet`, `O(L)` Mersenne-prime (`2^61 - 1`) rolling prefix hashes, bounded Damerau-Levenshtein distance, and SymSpell single-edit `SpellingIndex`.
- `src/core/{bytes_util,ieee754_bits,sort_f64}.zed`: Canonical deduplicated byte-manipulation, IEEE-754 bit-encoding, and total-order `f64` sorting leaf modules shared across `libzed`.

### `src/collections/` — High-Performance Open-Addressed Containers & Arenas
- `src/collections/{robin_hood,robin_hood_rc1,robin_hood_unique}.zed`: Backshift-deleting Robin Hood hash map (`O(1)` amortized lookup/insert/remove, bounded probe-sequence length, Perceus `RC == 1` reuse, and `rh_verify_invariants`).
- `src/collections/{unique_arena,keyed_graph_backlinks}.zed`: Unique-handle arenas and keyed graph backlink containers.

### `src/math/` — Exact Number Theory, Intervals & Autograd Primitives
- `src/math/num.zed`: Exact unbounded number theory (`floor_div`, `ceil_div`, `egcd`, `mod_inv`, refusal-safe `crt`, `pow_mod`), canonical exact `Rat`, unbounded `IntInterval` & `Congruence` domains, canonical IEEE `f64` total ordering, tensor shape/stride/broadcasting & quantization/AD Revolve descriptors, and scaling-ratio predicates.
- `src/math/tensor_ad.zed`: Hierarchical `(Shape, Stride)` layout combinators, GF(2) bank-conflict-free XOR swizzle algebra, Deterministic Autograd Contract (`jvp`/`vjp`/`hvp`), and Griewank-Walther Revolve checkpoint scheduler.

### `src/tensor/` — Canonical Core Dense Tensors & Linear Algebra (10 `.zed` files)
- `src/tensor/{core,ops,contract}.zed`: Zero-copy strided N-D `Tensor` views, NumPy-style broadcasting, numerically stable reductions (`logsumexp`/`softmax`), and contractions (`dot`, `gemv`, `matmul`, `batched_matmul`, `outer`, `einsum`).
- `src/tensor/{linalg,qr,eigen}.zed`: Dense linear algebra (`LU`, `Cholesky`, Householder `QR`, cyclic Jacobi `eigh`, one-sided Jacobi `SVD`, overflow-safe norms, and compile-time `with units(...)` mechanics) plus unit tests (`core_ops_test.zed`, `linalg_test.zed`, `tests/{core_ops_extra_tests,linalg_qr_eigen_extra_tests}.zed`).
- *(ML/AD/quantization/DLPack v1.0 modules live in `ZedPL/libzed-framework/src/tensor/` and import `libzed.tensor.{core,ops,contract,linalg,qr,eigen}` downward.)*

### `src/random/` — Immutable PRNG, ChaCha20 CSPRNG & NIST SP 800-90B Entropy Monitor
- `src/random/{prng,entropy_monitor,csprng,random}.zed`: Immutable value-threaded `Random` (`SplitMix64` + `Xoshiro256++`, Lemire unbiased ranges, 53-bit `[0.0, 1.0)` `f64`, Fisher-Yates shuffle), NIST SP 800-90B continuous RCT/APT entropy health monitor, and fail-closed ChaCha20 DRBG CSPRNG (`#nonCryptoRng` guard on `#seededPrng`).

### `src/algo/` — Graphs, Fixpoints, E-Graphs, PEG, Incremental DAGs & Semantic Diff
- `src/algo/graph.zed`: Flat CSR `DiGraph`, deterministic Kahn `topo_sort`, strictly iterative `O(V + E)` Tarjan SCC, iterative Bourdoncle Weak Topological Ordering (`bourdoncle_wto`), iterative immediate dominators & dominance frontiers, and canonical `O(V + E)` shortest cycle extraction.
- `src/algo/fixpoint.zed`: Iterative Bourdoncle WTO chaotic fixpoint solver over exact `Interval`, `Congruence`, Granger reduced product, and UTVPI relational domains.
- `src/algo/egraph.zed`: Flat-arena congruence-closure equality-saturation e-graph, Knuth-Dijkstra acyclic extractor, and independent proof-forest congruence verifier.
- `src/algo/incremental.zed`: Incremental dependency DAG, dirty-cone invalidation, Adapton early-cutoff memoization, and 5-tier `ChangeStratum` budget planner.
- `src/algo/peg.zed`: Packrat / left-recursive PEG grammar compiler & runtime plus bijective pretty-printer combinators.
- `src/algo/diff_patch.zed`: Alpha-invariant structural DAG diffing, CSR impact cones, and atomic hash-checked multi-edit patch application.

### `src/graph/` & `src/geom/` — Extended Graph Analytics & Spatial Geometry
- `src/graph/`: Pure-Zed shortest paths, spanning trees, network flow, matching, centrality, spectral/community kernels, and cyclic arena FFI support.
- `src/geom/`: Bounded BVH/R-Tree spatial indices (`bvh_rtree.zed`) and GJK/convex-hull computational geometry (`gjk_convex_hull.zed`).

### `src/text/` & `src/parsing/` — Text, Spans, Diagnostics, Structured Logging & Regex
- `src/text/text.zed`: Strict RFC 3629 UTF-8 byte validation & scalar boundary clamping, ASCII predicates, newline normalization, `Span`, `O(log L)` `LineIndex`, `SourceMap`, and exact decimal/hex formatting & parsing.
- `src/text/diag.zed`: Immutable `DiagDoc`/`DiagBag`, verified closed repair menus, non-overlapping `FixPlan` builder, control-character sanitizer, and deterministic plain / ANSI / JSON renderers.
- `src/text/log.zed` (`grants: stdio, clock, log`): Level-filtered structured `LogRecord`/`LogSink` with monotonic sequence IDs, deterministic logical clock, plain / JSON formatters, and capability-checked OS clock (`clockNow`/`now`/`wallTime`), log (`logWrite`), and explicit `MainArgs` stdio entrypoints.
- `src/parsing/`: Linear-time regex AST, character-class, Thompson NFA, and DFA matcher (`regex_ast_nfa.zed`, `regex_char_class.zed`, `regex_dfa_match.zed`) with bounded complexity guards.

### `src/sys/` — OS & ISA Substrate, Timer, Event Loop, Caches, CLI, EOP, QSBR, I/O, PMU & Parallelism
- `src/sys/arch.zed` (`src/sys/arch/{spec,os,isa}.zed` and OS/ISA adapters): Two-axis stratum-`S0` OS & ISA substrate — immutable host-independent `TargetSpec` / `BuildEnv` with all 7 release constructors and uniform capability-checked contracts dispatched by `match spec.os` / `match spec.isa` (zero conditional compilation; unselected targets erased to `0 B` by `S0` PE + tree-shaking).
- `src/sys/timer.zed`: Low-overhead nanosecond monotonic timer (`InstantNs`, `DurationNs`, `Timer`, `#monoTimerFast` `S0` OS dispatch, 128-bit overflow-safe QPC/Mach tick scaling, and fail-closed `#nonMonotonic` guards).
- `src/sys/event_loop/` & `src/sys/signal_deadline/`: Pure deterministic event loop with bounded `SourceQueue` / `GlobalPressure` byte-cap high/low-water hysteresis, typed SPSC/MPSC channels, binary heap timers, `O(1)` exponential backoff supervision, `EINTR`-safe monotonic deadlines, and scoped signal ports.
- `src/sys/cache.zed` & `src/sys/cli.zed`: Content-addressed flat/LRU/refcount-GC caches and pure deterministic CLI subcommand/flag/option parser with SymSpell typo suggestions.
- `src/sys/eop.zed` (`src/sys/eop/{schedule,workflow,resilience,cache,wire,test_clock}.zed`): Effect-Oriented Programming workflow & resilience SDK (`Schedule`, `retry_with`, `RateLimiter`, `Bulkhead`, `CircuitBreaker`, `SingleflightCache`, `WireGraph`, `TestClock`/`TestRandom`).
- `src/sys/qsbr_epoch.zed` & `src/sys/ffi_handle_kit.zed`: Wave-scoped QSBR epoch reclamation with intrusive `RetireQueue` freelist recycling and generation-tagged 64-bit C-ABI `HandleTable`.
- `src/sys/fs.zed` (`grants: fs`): Lexical path normalization with `#pathTraversal` rejection, segment-boundary prefix checks, `FsCap` allowlist, deterministic `VirtualFs`, transactional `AtomicStage` with BLAKE3 digest guards, and capability-checked OS filesystem port entrypoints.
- `src/sys/parallel.zed`: Cost-guarded `ForkMode` admission, balanced `0..<n` chunk partitioning, explicit `WorkBudget`, amortized-`O(1)` FIFO `WorkQueue`, Kahn level-synchronized DAG waves, canonical balanced-tree associative reductions, and multicore parallel `&&&`/`|||` combinators.
- `src/sys/pmu.zed` (`grants: pmu`): Capability-checked hardware PMU counter handle registry, heap-allocation telemetry helpers, exact integer-ratio `1x -> 8x` scaling verdict evaluator (`<= 9.0x` preferred, `< 10.5x` hard cap, `<= 1.5x` `O(1)` `#expectZero`, `<= 2.0x` `O(log n)`), and `zedc.bench.v1` JSON formatter.
- `src/sys/proc.zed` (`grants: proc, env`): Hermetic `EnvFilter`, least-privilege `ProcCap` allowlists, `ProcSpec`, deterministic `MockProcRunner`, and capability-checked OS process execution.

### `src/crypto/`, `src/net/`, `src/proto/` — Cryptography, Networking & RPC Framing
- `src/crypto/`: Constant-time ChaCha20-Poly1305 AEAD, HKDF-BLAKE3, X25519/Ed25519 curve primitives, and TLS 1.3 key schedule & record FSM.
- `src/net/`: IPv4/IPv6 wire/address parsing, URL & DNS codecs, capability-checked sockets & live DNS (`grants: net`), HTTP/1.1 & WebSocket framing, HTTP/2 HPACK header compression (`http2_hpack.zed`), and QUIC v1 frame codecs (`quic_v1_frames.zed`).
- `src/proto/`: Strict RFC 8259 iterative JSON lexer/parser/serializer plus `Content-Length` (LSP) and NDJSON (MCP stdio) JSON-RPC 2.0 frame codecs (`json_rpc.zed`), and wire-level Protobuf codecs (`protobuf.zed`, `protobuf_rev.zed`).

### `src/codec/`, `src/compress/` & `src/vfs/` — Binary, Compression, Archive Codecs & Container-Agnostic VFS
- `src/codec/base.zed`: Lossless binary stream `BinWriter`/`BinReader` (fixed-width endian ints, ULEB128/SLEB128, magic+version frames with base-byte `BadEncoding` offsets), strict Hex & Base64 codecs, streaming `JsonWriter`, and RFC 4180 CSV encoder.
- `src/codec/{crc,deflate_huff,deflate,gzip,bzip2_dec,bzip2,lzma2,xz,compress}.zed`: Pure-Zed CRC-32, DEFLATE/GZIP, BZIP2, and XZ/LZMA2 compression codecs with bounded inflation guards.
- `src/codec/{archive_base,tar,zip,rar_lzss,rar,archive}.zed`: Pure-Zed TAR, ZIP, RAR4/RAR5, and unified container archive codecs with strict path-traversal (`..`, leading `/`, backslashes, NUL) and decompression-bomb guards.
- `src/compress/`: Pure-Zed LZ4 frame (`lz4_frame.zed`), Zstd block/tables (`zstd_block.zed`, `zstd_tables.zed`), and XXH32 ring (`ring_xxh32.zed`) codecs.
- `src/vfs/{core,slice,policy,cache,zip_view,tar_view,rar_view,container,resource}.zed`: Unified VFS facade, recursive directory walk, nested archive resolution, zero-copy slices, retry/hedge policies, tiered LRU cache, and `PerceusResource` lifecycle accounting.

## Architecture, Verification & Code Hygiene

- Full 22-package compiler inventory and complexity contracts: [`docs/bootstrap_manifest.md`](docs/bootstrap_manifest.md)
- Post-bootstrap push-down extraction plan: [`docs/extract_plan.md`](docs/extract_plan.md)
- Package manifest & capability grants: [`zed.manifest`](zed.manifest)
- License: [`LICENSE`](LICENSE)
- Standard `zedpl` verification gates (`zedc`, pure `SyntaxMode::DotAssign`, `<= 500` LOC/file, `<= 110` cols, `<= 80` LOC/prod fn, `//!` + `///` ZedDoc, `0` `.py` files):
  - `zedc fmt --check <file>`
  - `zedc check --deny-warnings --dot-assign <file>` (0 errors, 0 warnings)
  - `zedc test --dot-assign <test_file>`
  - `zedc doc --strict-links --dot-assign --out <dir> src/`
- Platform verification & benchmark suites (**`40`** total `.zed` files under `tests/` including `*/cases*.zed` submodules, plus per-package `src/*/tests/*.zed` suites):
  - Core, math, collections, graph, geom, parsing, text & diagnostics: `tests/ds_math_test.zed`, `tests/text_diag_test.zed`, `tests/all_test.zed`, `tests/bench_drivers.zed`, `tests/robin_hood_handle_test.zed`, `tests/cyclic_arena_ffi_test.zed`, `tests/geom_spatial_test.zed`, `tests/parsing_regex_test.zed`
  - Capability-safe I/O, PMU, QSBR, event loop & EOP workflows: `tests/io_sys_test.zed`, `tests/io_sys_live.zed`, `tests/pmu_test.zed`, `tests/qsbr_epoch_test.zed`, `tests/sys_eventloop_audit_test.zed`, `tests/sys_eventloop_audit_bench.zed`, `tests/eop_test.zed`, `tests/eop_bench.zed`
  - Two-axis OS & ISA substrate (all 7 `TargetSpec` profiles): `tests/sys_arch_test.zed`, `tests/sys_arch_audit_test.zed`, `tests/sys_arch_bench.zed`
  - Push-down algorithms & hardening: `tests/pushdown_test.zed`, `tests/pushdown_bench.zed`, `tests/hardening_test.zed`, `tests/hardening_bench.zed`
  - Compression, archives, crypto, net & VFS: `tests/codec_archive_test.zed`, `tests/codec_archive_bench.zed`, `tests/compress_codec_test.zed`, `tests/crypto_ct_test.zed`, `tests/tls13_test.zed`, `tests/net_http2_quic_test.zed`, `tests/vfs_test.zed`, `tests/vfs_bench.zed`
  - Platform audits: `tests/pre_v001_audit_test.zed`, `tests/wave4_audit_test.zed`
