# `libzed` — The Platform Standard Library of the ZedPL (`zedpl`) Programming Language

`libzed` (`ZedPL/libzed`) is the **Tier 1** pure-Zed **Platform Standard Library** shipped
alongside the `zedpl` compiler (`ZedPL/zedc`), housing the merged user-facing prelude modules
(`src/core/prelude.zed`, `src/math/{prelude,algebras}.zed`, `src/linalg/structured.zed`,
`src/codec/{layer,bin_layers,text_layers}.zed`, `src/collections/{search,bimap_dyn,btree,btree_scan,deque,interval_set}.zed`,
`src/text/text.zed`, and `src/sys/cli/{args,args_parse}.zed`) alongside all platform-core domains.
Every compilation unit in `libzed` is organized into explicit **packages** with zero ambient
capabilities by default (`PortCaps = []`).

## 3-Tier Library Architecture (`libzed` vs `libzed-framework`)

```text
Tier 0: ZedPL/zedc (compiler & pure-Zed runtime)
          ▲  zero dependencies on libzed or libzed-framework
Tier 1: ZedPL/libzed (Platform Standard Library + Core Dense Linear Algebra — THIS REPO, shipped with compiler)
          ▲  strictly downward-only (`libzed -> libzed-framework` = 0 imports)
Tier 2: ZedPL/libzed-framework (Domain Frameworks & Vertical Engines — 29 migrated packages)
          ▲
Tier 3: Downstream Applications & Benchmarks (e.g., ZedPL/zed-benchmarks)
```

- **Platform Core & Canonical Linear Algebra (`ZedPL/libzed`):** Ships with the compiler and
  owns all **18** domain package directories under `src/` (`algo`, `codec`, `collections`,
  `compress`, `core`, `crypto`, `geom`, `graph`, `linalg`, `math`, `net`, `parsing`, `proto`,
  `random`, `sys`, `tensor`, `text`, `vfs`), including the canonical dense numerical engine in
  `src/linalg/` (`7` `.zed` files) and its zero-duplication compatibility facade and test suites in
  `src/tensor/` (`10` `.zed` files). Zero upward imports into `libzed-framework`.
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

All **`422`** `.zed` files under `src/` (plus **`18`** per-domain `README.md` guides, **`440`**
total files; zero flat `src/*.zed` files) are organized across **`18`** domain package directories.
Every pure package carries zero ambient capabilities (`PortCaps = []`); only capability-safe I/O
modules receive explicit least-privilege grants in [`zed.manifest`](zed.manifest).

| Domain Directory | `.zed` Files | Capabilities (`zed.manifest`) | Summary |
|---|---:|---|---|
| [`src/algo/`](src/algo/README.md) | 26 | `PortCaps = []` | Iterative CSR graphs, Tarjan SCC, Bourdoncle WTO, dominators, fixpoints, e-graphs, incremental DAGs, PEG, semantic diff/patch |
| [`src/codec/`](src/codec/README.md) | 60 | `PortCaps = []` | Binary/text codecs, merged prelude codec layers (`layer`, `bin_layers`, `text_layers`), `const_stack`, CRC-32, DEFLATE/GZIP/BZIP2/XZ/LZMA2, TAR/ZIP/RAR archives |
| [`src/collections/`](src/collections/README.md) | 21 | `PortCaps = []` | Robin Hood hash maps, `FastMap`, binary heap, unique arenas, backlinked graphs, and merged prelude containers (`bimap_dyn`, `btree`, `btree_scan`, `deque`, `interval_set`, `search`) |
| [`src/compress/`](src/compress/README.md) | 6 | `PortCaps = []` | Pure-Zed streaming LZ4 frame, Zstandard block/tables, and XXH32 ring codecs |
| [`src/core/`](src/core/README.md) | 24 | `PortCaps = []` | Merged `prelude.zed` (`Ordering`, `compare`, bit intrinsics), nominal brands, flat arenas/BitSet/UnionFind/radix sort, BLAKE3/FNV/XXH64/SplitMix64, string interning & SymSpell, IEEE-754 & `sort_f64` |
| [`src/crypto/`](src/crypto/README.md) | 10 | `PortCaps = []` | Constant-time `@cryptosafe` ChaCha20-Poly1305 AEAD, HKDF-BLAKE3, X25519/Ed25519, and TLS 1.3 key schedule & record FSM |
| [`src/geom/`](src/geom/README.md) | 5 | `PortCaps = []` | Strict-IEEE `f64` BVH/R-Tree spatial indices and GJK/convex-hull computational geometry |
| [`src/graph/`](src/graph/README.md) | 34 | `PortCaps = []` | Shortest paths, APSP, MST, connectivity, network flow & matching, centrality, community detection, and cyclic arena C-FFI |
| [`src/linalg/`](src/linalg/README.md) | 7 | `PortCaps = []` | Canonical platform-core strided N-D tensors, BLAS-1/2/3 contractions, LU/Cholesky/QR/Jacobi `eigh` & SVD (`core`, `ops`, `contract`, `linalg`, `qr`, `eigen`), and merged `structured.zed` matrices |
| [`src/math/`](src/math/README.md) | 12 | `PortCaps = []` | Merged `prelude.zed` & `algebras.zed`, exact number theory & intervals (`num.zed`), IEEE-754 `f128` & float canonicalization, and tensor layout / AD Revolve (`tensor_ad.zed`) |
| [`src/net/`](src/net/README.md) | 25 | `grants: net` (live sockets/DNS); pure codecs `PortCaps = []` | IPv4/IPv6, URL, DNS, HTTP/1.1, WebSocket, HTTP/2 HPACK, QUIC v1 frames, plus live pure-RT sockets (`socket`, `socket_rt`, `socket_unix`, `dns_live`) |
| [`src/parsing/`](src/parsing/README.md) | 5 | `PortCaps = []` | Linear-time ReDoS-immune regex engine: AST, character classes, Thompson NFA, and compiled DFA matcher |
| [`src/proto/`](src/proto/README.md) | 10 | `PortCaps = []` | Strict RFC 8259 JSON parser/serializer, LSP/MCP JSON-RPC 2.0 framing, and zero-allocation Protobuf wire codecs |
| [`src/random/`](src/random/README.md) | 5 | `PortCaps = []` | Immutable `SplitMix64`/`Xoshiro256++` PRNG, NIST SP 800-90B RCT/APT entropy monitor, and ChaCha20 DRBG CSPRNG |
| [`src/sys/`](src/sys/README.md) | 127 | `grants: fs, proc, env, pmu` on I/O modules; pure modules `PortCaps = []` | Two-axis `S0` OS/ISA substrate (`arch.zed` pure `*_plan` constructors + runtime target introspection), monotonic timers, event loop, EOP resilience SDK, caches, CLI + merged `cli/{args,args_parse}`, parallel DAGs, QSBR, FFI handle kit, signal/deadlines, FS/Proc/PMU |
| [`src/tensor/`](src/tensor/README.md) | 10 | `PortCaps = []` | Zero-duplication compatibility facade (`core`, `ops`, `contract`, `linalg`, `qr`, `eigen`) delegating to `src/linalg/`, plus 4 dense tensor & linear-algebra test suites |
| [`src/text/`](src/text/README.md) | 12 | `grants: stdio, clock, log` on `log.zed`; pure modules `PortCaps = []` | Merged UTF-8/ASCII text utilities (`text.zed`, `text/ascii.zed`, `text/utf8_slices.zed`), `line_index`, Unicode case folding, `diag` + fix plans, and capability-checked structured logging (`log.zed`) |
| [`src/vfs/`](src/vfs/README.md) | 23 | `PortCaps = []` | Container-agnostic VFS facade, zero-copy slices, retry/hedge policies, tiered LRU cache, TAR/ZIP/RAR archive views, and `PerceusResource` lifecycle accounting |

### `src/core/` — Prelude Core, Nominal Brands, Data Structures, Hashing & Interning (24 `.zed` files)
- `src/core/prelude.zed`: Merged user-facing core prelude (`Ordering`, `compare`, bit manipulation `@intrinsic` wrappers, and canonical core helpers).
- `src/core/brand.zed`: Zero-byte `#semantic brand(#tag)` nominal handle facets (`ArenaIdx`, `NodeIdx`, `EdgeIdx`, `SymIdx`, `FileIdx`, `ByteOff`, `LineIdx`, `DiagIdx`, `WorkId`, `TxMark`, `SeedKey`, `FrameTag`).
- `src/core/ds.zed` (`src/core/ds/{arrays,bit_ops,bitset,radix,union_find}.zed`): Flat `IntArena`/`StrArena`, direct-indexed `DenseIntMap`, 60-bit unboxed word-packed `BitSet`, iterative path-compressing `UnionFind`, `O(edits)` transactional `UndoLog`, and stable 8-bit LSD radix sort.
- `src/core/hash.zed` (`src/core/hash/{blake3,det,fx,xxh64}.zed`): Domain-separated length-framed BLAKE3-256 (`FramedHasher`, `Digest256`, full multi-block/multi-chunk Merkle tree), exact 64-bit FNV-1a, XXH64, FxHash, and reproducible keyed `SplitMix64` PRNG.
- `src/core/intern.zed` (`src/core/intern/{avl,spelling}.zed`): Arena `StringInterner`, dense `SymMap`/`SymSet`, `O(L)` Mersenne-prime (`2^61 - 1`) rolling prefix hashes, bounded Damerau-Levenshtein distance, and SymSpell single-edit `SpellingIndex`.
- `src/core/{bytes_util,ieee754_bits,sort_f64}.zed`: Canonical deduplicated byte-manipulation, IEEE-754 bit-encoding, and total-order `f64` sorting leaf modules shared across `libzed`.

### `src/collections/` — Open-Addressed Containers, Arenas & Merged Prelude Collections (21 `.zed` files)
- `src/collections/{robin_hood,robin_hood_core,robin_hood_rc1,robin_hood_unique,fast_map}.zed`: Backshift-deleting Robin Hood hash map (`O(1)` amortized lookup/insert/remove, bounded probe-sequence length, Perceus `RC == 1` reuse, and `rh_verify_invariants`) plus `FastMap`.
- `src/collections/{binary_heap,unique_arena,keyed_graph_backlinks}.zed`: Indexed binary heaps, unique-handle arenas, and keyed graph backlink containers.
- `src/collections/{bimap_dyn,btree,btree_scan,deque,interval_set,search}.zed`: Merged user-facing prelude containers (bijective dynamic maps, B-trees with range scans, ring deques, coalesced interval sets, and binary/galloping search).

### `src/linalg/` & `src/tensor/` — Canonical Platform-Core Dense Linear Algebra & Tensor Facade (7 + 10 `.zed` files)
- `src/linalg/{core,ops,contract,linalg,qr,eigen}.zed`: Canonical zero-copy strided N-D `Tensor` views, NumPy-style broadcasting, numerically stable reductions (`logsumexp`/`softmax`), BLAS-1/2/3 contractions & `einsum`, dense factorizations (`LU`, `Cholesky`, Householder `QR`, cyclic Jacobi `eigh`, one-sided Jacobi `SVD`), overflow-safe norms, and compile-time `with units(...)` mechanics.
- `src/linalg/structured.zed`: Merged prelude structured matrix types (`Diagonal`, `UpperTriangular`, `LowerTriangular`, `Symmetric`, `Hermitian`, `Orthogonal`, `Unitary`, `Banded`, `Spd`) and `[[f64]]` linear-algebra operations.
- `src/tensor/`: Thin zero-duplication compatibility facade delegating directly to `src/linalg/*` plus unit test suites (`core_ops_test.zed`, `linalg_test.zed`, `tests/{core_ops_extra_tests,linalg_qr_eigen_extra_tests}.zed`).
- *(ML/AD/quantization/DLPack v1.0 modules live in `ZedPL/libzed-framework/src/tensor/` and import `libzed.linalg.*` / `libzed.tensor.*` downward.)*

### `src/math/` — Merged Math/Algebras Prelude, Exact Number Theory, `f128` & Autograd Primitives (12 `.zed` files)
- `src/math/{prelude,algebras}.zed`: Merged user-facing math prelude (`@intrinsic` IEEE-754 operations) and algebraic structures (`Complex`, `Quaternion`, `Dual`, vector/ring traits).
- `src/math/{num,f128,float_canon}.zed`: Exact unbounded number theory (`floor_div`, `ceil_div`, `egcd`, `mod_inv`, refusal-safe `crt`, `pow_mod`), canonical exact `Rat`, unbounded `IntInterval` & `Congruence` domains, software IEEE-754 `f128`, and canonical IEEE `f64` total ordering.
- `src/math/tensor_ad.zed`: Hierarchical `(Shape, Stride)` layout combinators, GF(2) bank-conflict-free XOR swizzle algebra, Deterministic Autograd Contract (`jvp`/`vjp`/`hvp`), and Griewank-Walther Revolve checkpoint scheduler.

### `src/random/` — Immutable PRNG, ChaCha20 CSPRNG & NIST SP 800-90B Entropy Monitor (5 `.zed` files)
- `src/random/{prng,entropy_monitor,csprng,random}.zed`: Immutable value-threaded `Random` (`SplitMix64` + `Xoshiro256++`, Lemire unbiased ranges, 53-bit `[0.0, 1.0)` `f64`, Fisher-Yates shuffle), NIST SP 800-90B continuous RCT/APT entropy health monitor, and fail-closed ChaCha20 DRBG CSPRNG (`#nonCryptoRng` guard on `#seededPrng`).

### `src/algo/` — Graphs, Fixpoints, E-Graphs, PEG, Incremental DAGs & Semantic Diff (26 `.zed` files)
- `src/algo/graph.zed`: Flat CSR `DiGraph`, deterministic Kahn `topo_sort`, strictly iterative `O(V + E)` Tarjan SCC, iterative Bourdoncle Weak Topological Ordering (`bourdoncle_wto`), iterative immediate dominators & dominance frontiers, and canonical `O(V + E)` shortest cycle extraction.
- `src/algo/fixpoint.zed`: Iterative Bourdoncle WTO chaotic fixpoint solver over exact `Interval`, `Congruence`, Granger reduced product, and UTVPI relational domains.
- `src/algo/egraph.zed`: Flat-arena congruence-closure equality-saturation e-graph, Knuth-Dijkstra acyclic extractor, and independent proof-forest congruence verifier.
- `src/algo/incremental.zed`: Incremental dependency DAG, dirty-cone invalidation, Adapton early-cutoff memoization, and 5-tier `ChangeStratum` budget planner.
- `src/algo/peg.zed`: Packrat / left-recursive PEG grammar compiler & runtime plus bijective pretty-printer combinators.
- `src/algo/diff_patch.zed`: Alpha-invariant structural DAG diffing, CSR impact cones, and atomic hash-checked multi-edit patch application.

### `src/graph/` & `src/geom/` — Extended Graph Analytics & Spatial Geometry (34 + 5 `.zed` files)
- `src/graph/`: Pure-Zed shortest paths, APSP, spanning trees, network flow, matching, centrality, spectral/community kernels, and cyclic arena FFI support.
- `src/geom/`: Bounded BVH/R-Tree spatial indices (`bvh_rtree.zed`) and GJK/convex-hull computational geometry (`gjk_convex_hull.zed`).

### `src/text/` & `src/parsing/` — Text, Spans, Diagnostics, Structured Logging & Regex (12 + 5 `.zed` files)
- `src/text/{text,line_index,unicode_case,unicode_case_table}.zed`: Strict RFC 3629 UTF-8 byte validation & scalar boundary clamping, merged ASCII predicates & integer formatting (`text/ascii.zed`), newline normalization, `Span`, `O(log L)` `LineIndex`, `SourceMap`, and Unicode case folding.
- `src/text/diag.zed`: Immutable `DiagDoc`/`DiagBag`, verified closed repair menus, non-overlapping `FixPlan` builder, control-character sanitizer, and deterministic plain / ANSI / JSON renderers.
- `src/text/log.zed` (`grants: stdio, clock, log`): Level-filtered structured `LogRecord`/`LogSink` with monotonic sequence IDs, deterministic logical clock, plain / JSON formatters, and capability-checked OS clock (`clockNow`/`now`/`wallTime`), log (`logWrite`), and explicit `MainArgs` stdio entrypoints.
- `src/parsing/`: Linear-time regex AST, character-class, Thompson NFA, and DFA matcher (`regex_ast_nfa.zed`, `regex_char_class.zed`, `regex_dfa_match.zed`) with bounded complexity guards.

### `src/sys/` — OS & ISA Substrate, Timer, Event Loop, Caches, CLI, EOP, QSBR, I/O, PMU & Parallelism (127 `.zed` files)
- `src/sys/arch.zed` (`src/sys/arch/{spec,os,isa}.zed` and OS/ISA adapters): Two-axis stratum-`S0` OS & ISA substrate (`PortCaps = []`) — immutable host-independent `TargetSpec` / `BuildEnv` with all 7 release constructors, pure host-independent `*_plan` constructors dispatched by `match spec.os` / `match spec.isa` (zero conditional compilation; zero host I/O), and runtime target-introspection helpers (`arch_host_is_little_endian`, `arch_pointer_bits`, `arch_default_page_size`).
- `src/sys/timer.zed`: Low-overhead nanosecond monotonic timer (`InstantNs`, `DurationNs`, `Timer`, `#monoTimerFast` `S0` OS dispatch, 128-bit overflow-safe QPC/Mach tick scaling, and fail-closed `#nonMonotonic` guards).
- `src/sys/event_loop/` & `src/sys/signal_deadline/`: Pure deterministic event loop with bounded `SourceQueue` / `GlobalPressure` byte-cap high/low-water hysteresis, typed SPSC/MPSC channels, binary heap timers, `O(1)` exponential backoff supervision, `EINTR`-safe monotonic deadlines, and scoped signal ports.
- `src/sys/cache.zed` & `src/sys/cli.zed`: Content-addressed flat/LRU/refcount-GC caches and pure deterministic CLI subcommand/flag/option parser with SymSpell typo suggestions plus merged declarative `@cli` runtime schema & scalar parsers (`src/sys/cli/{args,args_parse,validators}.zed`).
- `src/sys/eop.zed` (`src/sys/eop/{schedule,workflow,resilience,cache,wire,test_clock,virtual_clock}.zed`): Effect-Oriented Programming workflow & resilience SDK (`Schedule`, `retry_with`, `RateLimiter`, `Bulkhead`, `CircuitBreaker`, `SingleflightCache`, `WireGraph`, `TestClock`/`TestRandom`).
- `src/sys/qsbr_epoch.zed` & `src/sys/ffi_handle_kit.zed`: Wave-scoped QSBR epoch reclamation with intrusive `RetireQueue` freelist recycling and generation-tagged 64-bit C-ABI `HandleTable`.
- `src/sys/fs.zed` (`grants: fs`): Lexical path normalization with `#pathTraversal` rejection, segment-boundary prefix checks, `FsCap` allowlist, deterministic `VirtualFs`, transactional `AtomicStage` with BLAKE3 digest guards, and capability-checked OS filesystem port entrypoints.
- `src/sys/parallel.zed`: Cost-guarded `ForkMode` admission, balanced `0..<n` chunk partitioning, explicit `WorkBudget`, amortized-`O(1)` FIFO `WorkQueue`, Kahn level-synchronized DAG waves, canonical balanced-tree associative reductions, and multicore parallel `&&&`/`|||` combinators.
- `src/sys/pmu.zed` (`grants: pmu`): Capability-checked hardware PMU counter handle registry, heap-allocation telemetry helpers, exact integer-ratio `1x -> 8x` scaling verdict evaluator (`<= 9.0x` preferred, `< 10.5x` hard cap, `<= 1.5x` `O(1)` `#expectZero`, `<= 2.0x` `O(log n)`), and `zedc.bench.v1` JSON formatter.
- `src/sys/proc.zed` (`grants: proc, env`): Hermetic `EnvFilter`, least-privilege `ProcCap` allowlists, `ProcSpec`, deterministic `MockProcRunner`, and capability-checked OS process execution.

### `src/crypto/`, `src/net/`, `src/proto/` — Cryptography, Networking & RPC Framing (10 + 25 + 10 `.zed` files)
- `src/crypto/`: Constant-time ChaCha20-Poly1305 AEAD, HKDF-BLAKE3, X25519/Ed25519 curve primitives, and TLS 1.3 key schedule & record FSM.
- `src/net/`: IPv4/IPv6 wire/address parsing, URL & DNS codecs, capability-checked pure-RT sockets & live DNS (`grants: net`), HTTP/1.1 & WebSocket framing, HTTP/2 HPACK header compression (`http2_hpack.zed`), and QUIC v1 frame codecs (`quic_v1_frames.zed`).
- `src/proto/`: Strict RFC 8259 iterative JSON lexer/parser/serializer plus `Content-Length` (LSP) and NDJSON (MCP stdio) JSON-RPC 2.0 frame codecs (`json_rpc.zed`), and wire-level Protobuf codecs (`protobuf.zed`, `protobuf_rev.zed`).

### `src/codec/`, `src/compress/` & `src/vfs/` — Binary, Compression, Archive Codecs & Container-Agnostic VFS (60 + 6 + 23 `.zed` files)
- `src/codec/{base,layer,bin_layers,text_layers}.zed` & `src/codec/const_stack/`: Lossless binary stream `BinWriter`/`BinReader` (fixed-width endian ints, ULEB128/SLEB128, magic+version frames with base-byte `BadEncoding` offsets), strict Hex & Base64 codecs, streaming `JsonWriter`, RFC 4180 CSV encoder, merged composable codec layers, and constant-stack lazy views.
- `src/codec/{crc,deflate_huff,deflate,gzip,bzip2_dec,bzip2,lzma2,xz,compress}.zed`: Pure-Zed CRC-32, DEFLATE/GZIP, BZIP2, and XZ/LZMA2 compression codecs with bounded inflation guards.
- `src/codec/{archive_base,tar,zip,rar_lzss,rar,archive}.zed`: Pure-Zed TAR, ZIP, RAR4/RAR5, and unified container archive codecs with strict path-traversal (`..`, leading `/`, backslashes, NUL) and decompression-bomb guards.
- `src/compress/`: Pure-Zed LZ4 frame (`lz4_frame.zed`), Zstd block/tables (`zstd_block.zed`, `zstd_tables.zed`), and XXH32 ring (`ring_xxh32.zed`) codecs.
- `src/vfs/{core,slice,policy,cache,zip_view,tar_view,rar_view,container,resource}.zed`: Unified VFS facade, recursive directory walk, nested archive resolution, zero-copy slices, retry/hedge policies, tiered LRU cache, and `PerceusResource` lifecycle accounting.

## Architecture, Verification & Code Hygiene

- Full package inventory and complexity contracts: [`docs/bootstrap_manifest.md`](docs/bootstrap_manifest.md)
- Post-bootstrap push-down extraction plan: [`docs/extract_plan.md`](docs/extract_plan.md)
- Package manifest & capability grants: [`zed.manifest`](zed.manifest)
- License: [`LICENSE`](LICENSE)
- Standard `zedpl` verification checks (`zedc` / `s1_v25`, pure `SyntaxMode::DotAssign`, `<= 500` LOC/file, `<= 110` cols, `<= 80` LOC/prod fn, `//!` + `///` ZedDoc, `0` `.py` files):
  - `zedc fmt --check <file>`
  - `zedc check --deny-warnings --dot-assign <file>` (0 errors, 0 warnings)
  - `zedc test --dot-assign <test_file>`
  - `zedc doc --strict-links --dot-assign --out <dir> src/`
- Platform verification & benchmark suites (**`57`** total `.zed` files under `tests/` including `*/cases*.zed` submodules, plus per-package `src/*/tests/*.zed` suites):
  - Core, math, collections, graph, geom, parsing, text & diagnostics: `tests/ds_math_test.zed`, `tests/text_diag_test.zed`, `tests/all_test.zed`, `tests/bench_drivers.zed`, `tests/robin_hood_handle_test.zed`, `tests/cyclic_arena_ffi_test.zed`, `tests/geom_spatial_test.zed`, `tests/parsing_regex_test.zed`, `tests/collections_cover_tests.zed`
  - Capability-safe I/O, PMU, QSBR, event loop & EOP workflows: `tests/io_sys_test.zed`, `tests/io_sys_live.zed`, `tests/pmu_test.zed`, `tests/qsbr_epoch_test.zed`, `tests/sys_eventloop_audit_test.zed`, `tests/sys_eventloop_audit_bench.zed`, `tests/eop_test.zed`, `tests/eop_bench.zed`
  - Two-axis OS & ISA substrate (all 7 `TargetSpec` profiles + target introspection): `tests/sys_arch_test.zed`, `tests/sys_arch_audit_test.zed`, `tests/sys_arch_bench.zed`, `tests/w320_sys_arch_rtg_tests.zed`
  - Push-down algorithms & hardening: `tests/pushdown_test.zed`, `tests/pushdown_bench.zed`, `tests/hardening_test.zed`, `tests/hardening_bench.zed`
  - Compression, archives, crypto, net & VFS: `tests/codec_archive_test.zed`, `tests/codec_archive_bench.zed`, `tests/compress_codec_test.zed`, `tests/crypto_ct_test.zed`, `tests/tls13_test.zed`, `tests/net_http2_quic_test.zed`, `tests/vfs_test.zed`, `tests/vfs_bench.zed`
  - Platform audits: `tests/pre_v001_audit_test.zed`, `tests/wave4_audit_test.zed`
