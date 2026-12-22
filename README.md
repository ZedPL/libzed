# `libzed` — The Standard Library of the Zed Programming Language

`libzed` is the pure-Zed standard library layered cleanly atop the embedded Zed
prelude (`core`, `math`, `text`, `interval_set`, `algebras`, `linalg`, `codec`,
`codec_text`, `codec_bin`).

## Domain Directory Layout (`src/`)

All `450` `.zed` files under `src/` (including internal submodules and package
tests) are organized across **35** domain directories (zero flat `src/*.zed`
files). Every pure module carries zero ambient capabilities (`PortCaps = []`);
only capability-safe I/O modules receive explicit least-privilege grants in
[`zed.manifest`](zed.manifest).

### `src/core/` — Nominal Brands, Data Structures, Hashing & Interning
- `src/core/brand.zed`: Zero-byte `#semantic brand(#tag)` nominal handle facets (`ArenaIdx`, `NodeIdx`, `EdgeIdx`, `SymIdx`, `FileIdx`, `ByteOff`, `LineIdx`, `DiagIdx`, `WorkId`, `TxMark`, `SeedKey`, `FrameTag`).
- `src/core/ds.zed`: Flat `IntArena`/`StrArena`, direct-indexed `DenseIntMap`, 60-bit unboxed word-packed `BitSet`, iterative path-compressing `UnionFind`, `O(edits)` transactional `UndoLog`, and stable 8-bit LSD radix sort.
- `src/core/hash.zed`: Domain-separated length-framed BLAKE3-256 (`FramedHasher`, `Digest256`, full multi-block/multi-chunk Merkle tree), exact 64-bit FNV-1a, and reproducible keyed `SplitMix64` PRNG.
- `src/core/intern.zed`: Arena `StringInterner`, dense `SymMap`/`SymSet`, `O(L)` Mersenne-prime (`2^61 - 1`) rolling prefix hashes, bounded Damerau-Levenshtein distance, and SymSpell single-edit `SpellingIndex`.

### `src/collections/` — High-Performance Open-Addressed Containers
- `src/collections/robin_hood.zed`: Backshift-deleting Robin Hood hash map with `O(1)` amortized lookup/insert/remove, bounded probe-sequence length, and structural invariant verification (`rh_verify_invariants`).

### `src/math/` — Exact Number Theory, Tensors & Autograd
- `src/math/num.zed`: Exact unbounded number theory (`floor_div`, `ceil_div`, `egcd`, `mod_inv`, refusal-safe `crt`, `pow_mod`), canonical exact `Rat`, unbounded `IntInterval` & `Congruence` domains, canonical IEEE `f64` total ordering, tensor shape/stride/broadcasting & quantization/AD Revolve descriptors, and scaling-ratio predicates.
- `src/math/tensor_ad.zed`: Hierarchical `(Shape, Stride)` layout combinators, GF(2) bank-conflict-free XOR swizzle algebra, Deterministic Autograd Contract (`jvp`/`vjp`/`hvp`), and Griewank-Walther Revolve checkpoint scheduler.

### `src/algo/` — Graphs, Fixpoints, E-Graphs, PEG, Incremental DAGs & Semantic Diff
- `src/algo/graph.zed`: Flat CSR `DiGraph`, deterministic Kahn `topo_sort`, strictly iterative `O(V + E)` Tarjan SCC, iterative Bourdoncle Weak Topological Ordering (`bourdoncle_wto`), iterative immediate dominators & dominance frontiers, and canonical `O(V + E)` shortest cycle extraction.
- `src/algo/fixpoint.zed`: Iterative Bourdoncle WTO chaotic fixpoint solver over exact `Interval`, `Congruence`, Granger reduced product, and UTVPI relational domains.
- `src/algo/egraph.zed`: Flat-arena congruence-closure equality-saturation e-graph, Knuth-Dijkstra acyclic extractor, and independent proof-forest congruence verifier.
- `src/algo/incremental.zed`: Incremental dependency DAG, dirty-cone invalidation, Adapton early-cutoff memoization, and 5-tier `ChangeStratum` budget planner.
- `src/algo/peg.zed`: Packrat / left-recursive PEG grammar compiler & runtime plus bijective pretty-printer combinators.
- `src/algo/diff_patch.zed`: Alpha-invariant structural DAG diffing, CSR impact cones, and atomic hash-checked multi-edit patch application.

### `src/graph/` — Extended Graph Analytics & Flows
- `src/graph/`: Pure-Zed shortest paths, spanning trees, network flow, matching, centrality, and spectral/community graph kernels.

### `src/text/` — Text, Spans, Diagnostics & Structured Logging
- `src/text/text.zed`: Strict RFC 3629 UTF-8 byte validation & scalar boundary clamping, ASCII predicates, newline normalization, `Span`, `O(log L)` `LineIndex`, `SourceMap`, and exact decimal/hex formatting & parsing.
- `src/text/diag.zed`: Immutable `DiagDoc`/`DiagBag`, verified closed repair menus, non-overlapping `FixPlan` builder, control-character sanitizer, and deterministic plain / ANSI / JSON renderers.
- `src/text/log.zed` (`grants: stdio, clock, log`): Level-filtered structured `LogRecord`/`LogSink` with monotonic sequence IDs, deterministic logical clock, plain / JSON formatters, and capability-checked OS clock (`clockNow`/`now`/`wallTime`), log (`logWrite`), and explicit `MainArgs` stdio entrypoints.

### `src/sys/` — OS & ISA Substrate, Event Loop, Caches, CLI, EOP Workflows, Capability-Safe I/O, Hardware PMU & Parallelism
- `src/sys/arch.zed` (`src/sys/arch/{spec,os,isa}.zed` and OS/ISA adapters): Two-axis stratum-`S0` OS & ISA substrate — immutable host-independent `TargetSpec` / `BuildEnv` with all 7 release constructors and uniform capability-checked contracts dispatched by `match spec.os` / `match spec.isa` (zero conditional compilation; unselected targets erased to `0 B` by `S0` PE + tree-shaking).
- `src/sys/event_loop/`: Pure deterministic event loop with bounded `SourceQueue` / `GlobalPressure` byte-cap high/low-water hysteresis, typed SPSC/MPSC channels, binary heap timers, and `O(1)` exponential backoff supervision.
- `src/sys/cache.zed`: Content-addressed open-addressed flat cache, bounded LRU cache, and refcount-GC eviction cache.
- `src/sys/cli.zed`: Pure deterministic CLI subcommand/flag/option parser (`--long`, `-s`, `--`, repeated flags, `--flag=value` splitting, SymSpell typo suggestions, and usage renderer).
- `src/sys/eop.zed` (`src/sys/eop/{schedule,workflow,resilience,cache,wire,test_clock}.zed`): Effect-Oriented Programming workflow & resilience SDK (`Schedule`, `retry_with`, `RateLimiter`, `Bulkhead`, `CircuitBreaker`, `SingleflightCache`, `WireGraph`, `TestClock`/`TestRandom`).
- `src/sys/fs.zed` (`grants: fs`): Lexical path normalization with `#pathTraversal` rejection, segment-boundary prefix checks, `FsCap` allowlist, deterministic `VirtualFs`, transactional `AtomicStage` with BLAKE3 digest guards, and capability-checked OS filesystem port entrypoints.
- `src/sys/parallel.zed`: Cost-guarded `ForkMode` admission, balanced `0..<n` chunk partitioning, explicit `WorkBudget`, amortized-`O(1)` FIFO `WorkQueue`, Kahn level-synchronized DAG waves, canonical balanced-tree associative reductions, and multicore parallel `&&&`/`|||` combinators.
- `src/sys/pmu.zed` (`grants: pmu`): Capability-checked hardware PMU counter handle registry, heap-allocation telemetry helpers, exact integer-ratio `1x -> 8x` scaling verdict evaluator (`<= 9.0x` preferred, `< 10.5x` hard cap, `<= 1.5x` `O(1)` `#expectZero`, `<= 2.0x` `O(log n)`), and `zedc.bench.v1` JSON formatter.
- `src/sys/proc.zed` (`grants: proc, env`): Hermetic `EnvFilter`, least-privilege `ProcCap` allowlists, `ProcSpec`, deterministic `MockProcRunner`, and capability-checked OS process execution.

### `src/proto/` — Protocols & RPC Framing
- `src/proto/json_rpc.zed`: Strict RFC 8259 iterative JSON lexer/parser/serializer plus `Content-Length` (LSP) and NDJSON (MCP stdio) JSON-RPC 2.0 frame codecs with nesting depth and frame-size guards.

### `src/codec/` — Binary, Text, Compression & Archive Codecs
- `src/codec/base.zed`: Lossless binary stream `BinWriter`/`BinReader` (fixed-width endian ints, ULEB128/SLEB128, magic+version frames with base-byte `BadEncoding` offsets), strict Hex & Base64 codecs, streaming `JsonWriter`, and RFC 4180 CSV encoder.
- `src/codec/{crc,deflate_huff,deflate,gzip,bzip2_dec,bzip2,lzma2,xz,compress}.zed`: Pure-Zed CRC-32, DEFLATE/GZIP, BZIP2, and XZ/LZMA2 compression codecs with bounded inflation guards.
- `src/codec/{archive_base,tar,zip,rar_lzss,rar,archive}.zed`: Pure-Zed TAR, ZIP, RAR4/RAR5, and unified container archive codecs with strict path-traversal (`..`, leading `/`, backslashes, NUL) and decompression-bomb guards.

### `src/vfs/` — Container-Agnostic Virtual Filesystem & Perceus Resources
- `src/vfs/{core,slice,policy,cache,zip_view,tar_view,rar_view,container,resource}.zed`: Unified VFS facade, recursive directory walk, nested archive resolution, zero-copy slices, retry/hedge policies, tiered LRU cache, and `PerceusResource` lifecycle accounting.

### `src/net_server/` & `src/http_arena_server/` — Hardened HTTP/1.1 & Pure Arena Web Server
- `src/net_server/{conn,router_static}.zed`: Pure-Zed HTTP/1.1 connection state machine with CL+TE smuggling rejection, header/body/line bounds, parameterized route matching, static-path confinement (`#pathTraversal` fail-closed), and ETag/conditional serving.
- `src/http_arena_server/`: Arena-backed HTTP endpoint router, query parser, middleware, and static asset handlers composed on top of `src/sys/event_loop/` and `src/net_server/`.

### `src/tensor/`, `src/dataframe/`, `src/charting/` & `src/bench_charts/` — Data Science, Vectorized Tables & Charting v2
- `src/tensor/`: Dense N-D tensor core, checked broadcasting/slicing, reductions, linear algebra, and numerically stable operators.
- `src/dataframe/`: Typed columnar `DataFrame`, filtering, groupby aggregations, joins, window statistics, and CSV/JSON interchange.
- `src/charting/`: Publication-grade pure-Zed Charting v2 SVG engine — `Scene2D` flat arena, `editorial_palette`, `render_header_band`, `render_uniform_legend`, `decollide_1d` label decollision, statistical & relational plots (`lineplot`, `scatterplot`, `residplot`, etc.), fail-closed geometric/typography gate (`audit_scene` enforcing `0` overlaps, `0` OOB, `min_font_px >= 12.0`), and XML-escaped `render_svg` emitting `tabular-nums` `<style>` blocks.
- `src/bench_charts/`: Automated benchmark and PMU scaling chart generators built atop `src/charting/`.

### `src/ml/`, `src/ml_ext/` & `src/ml_unified/` — Pure-Zed Machine Learning & Unified Estimators
- `src/ml/`: Lossless GGUF v3 binary codec (`llama_gguf.zed`), `Q4_0`/`Q8_0` quantized transformer inference (`llama.zed`), dense tensor/autograd layers (`torch_tensor.zed`, `torch_nn.zed`), and functional `vmap`/`scan`/ODE integrators (`jax.zed`).
- `src/ml_ext/`: Extended optimizers, loss functions, schedulers, and evaluation metrics.
- `src/ml_unified/`: Unified classical ML & tabular estimators (linear/logistic regression, trees, clustering, preprocessing, cross-validation, and pipelines).

### `src/copper/`, `src/arduino/`, `src/mcu_emit/` & `src/embedded_synth/` — Robotics, Real-Time Control & Embedded ISA Tooling
- `src/copper/`: Pure-Zed robotics control & flight-log pipelines, including Joseph-form Extended Kalman Filter (`control_ekf.zed`) preserving covariance symmetry and positive-definiteness.
- `src/arduino/`: Pure-Zed microcontroller HAL primitives (input debouncing, PWM/servo pulse bounds, NeoPixel GRB 24-bit encoding, and pin state machines).
- `src/mcu_emit/`: Checked instruction encoders/decoders for AVR8, ARM Thumb, and RISC-V RV32 plus contiguous Intel HEX and UF2 firmware image codecs (`firmware_image.zed`).
- `src/embedded_synth/`: Fixed-point Q30 CORDIC trigonometric synthesis (`fixed_cordic.zed`), DSP filters, and bounded control synthesis.

### `src/smt/`, `src/fuzz_smt/`, `src/tla_model/`, `src/cert_oracle/`, `src/meta/`, `src/compiler_ext/`, `src/gpu_sym/`, `src/cache_abi/`, `src/backlink/`, `src/cluster/` & `src/sim/` — Verification, Symbolic & Systems Toolkits
- `src/smt/`, `src/fuzz_smt/`, `src/tla_model/`, `src/cert_oracle/`: Pure-Zed SMT solvers, grammar/SMT fuzzing harnesses, TLA+ state-space model checking, and independent proof/certificate oracles.
- `src/meta/`, `src/compiler_ext/`, `src/gpu_sym/`, `src/cache_abi/`: Metaprogramming AST utilities, compiler extension passes, symbolic GPU kernel modeling, and cache-line ABI layout verifiers.
- `src/backlink/`, `src/cluster/`, `src/sim/`: Backlink graph indexing, deterministic cluster consensus/membership protocols, and discrete-event simulation kernels.

### `src/integration_tests/` — Cross-Package End-to-End Integration, Parity & PMU Verification
- `src/integration_tests/ds_pipeline_test.zed`, `robotics_mcu_test.zed`, `systems_verify_test.zed`, `parity_driver.zed`, `bench_pmu.zed`: Baseline cross-package pipelines across Data Science, Robotics/MCU, and Systems/Verification.
- `src/integration_tests/e2e_charting_v2_test.zed`: Data (`math`/`tensor`/`ml_unified`) -> Charting v2 (`editorial_palette`, `render_header_band`, `render_uniform_legend`, `decollide_1d`, `lineplot`, `audit_scene`, `render_svg`) with fail-closed collision & tiny-font negative controls.
- `src/integration_tests/e2e_sys_codec_http_test.zed`: `codec/{archive_base,zip,base}` + `proto/json_rpc` + `sys/event_loop/{backpressure,channel,supervision}` + `net_server` + `http_arena_server` security and framing round-trips.
- `src/integration_tests/e2e_algo_collections_mcu_test.zed`: `collections/robin_hood` + `algo/{egraph,fixpoint}` + `copper/control_ekf` + `arduino/hal` + `embedded_synth/fixed_cordic` + `mcu_emit/{avr8,thumb,rv32,firmware_image}`.
- `src/integration_tests/e2e_parity_driver.zed` & `e2e_pmu_bench.zed`: 4-way differential parity driver (`--interp == --opt off == --opt release == stripped AOT ELF < 1 MB`) and hardware-PMU `1x -> 8x` scaling benchmarks with fail-closed negative controls.

## Architecture & Verification

- Full 22-package compiler inventory and complexity contracts: [`docs/bootstrap_manifest.md`](docs/bootstrap_manifest.md)
- Post-bootstrap push-down extraction plan: [`docs/extract_plan.md`](docs/extract_plan.md)
- Package manifest & capability grants: [`zed.manifest`](zed.manifest)
- License: [`LICENSE`](LICENSE)
- Verification & benchmark suites (`38` total `.zed` files under `tests/` including `*/cases*.zed` submodules, plus `10` cross-package suites under `src/integration_tests/`):
  - Core, math, text & diagnostics: `tests/ds_math_test.zed`, `tests/text_diag_test.zed`, `tests/all_test.zed`, `tests/bench_drivers.zed`
  - Capability-safe I/O, PMU & EOP workflows: `tests/io_sys_test.zed`, `tests/io_sys_live.zed`, `tests/pmu_test.zed`, `tests/eop_test.zed`, `tests/eop_bench.zed`
  - Push-down algorithms & hardening: `tests/pushdown_test.zed`, `tests/pushdown_bench.zed`, `tests/hardening_test.zed`, `tests/hardening_bench.zed`
  - Compression, archives & VFS: `tests/codec_archive_test.zed`, `tests/codec_archive_bench.zed`, `tests/vfs_test.zed`, `tests/vfs_bench.zed`
  - Two-axis OS & ISA substrate (all 7 `TargetSpec` profiles): `tests/sys_arch_test.zed`
  - Pure-Zed ML (`llama`, `torch`, `jax` + native `grad` + audit): `tests/ml_test.zed`, `tests/ml_torch_test.zed`, `tests/ml_jax_ad_test.zed`, `tests/ml_wave3_audit_test.zed`
  - Runtime, library, deep-audit & OOM/DoS security audits: `tests/wave4_audit_test.zed`, `tests/deep_audit_test.zed`, `tests/sec_oom_dos_test.zed`
  - Cross-package E2E integration, Charting v2 `audit_scene`, 4-way parity & PMU suites: `src/integration_tests/*.zed`
