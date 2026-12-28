# `libzed::http_arena_server` — EventLoop-Backed Sharded Production Web Server & HttpArena Engine

`libzed::http_arena_server` (`src/http_arena_server/`) is a pure-Zed, zero-capability
(`PortCaps = []`) multi-shard production HTTP/1.1 web server and complete **HttpArena** benchmark
engine composed directly atop `libzed::net_server` and `libzed::sys::event_loop`. It wires
`LoopGroup` `#perCore` topology, bounded `Channel` accept fan-out, `#keyed(conn_id)` per-connection
dispatch, `BiChannel` transactional KV store round-trips, two-tier hysteresis backpressure,
slowloris timeout sweeping, `#keepChannels` hot-restart shard handovers, and a deterministic
virtual-clock latency percentile profiler (`p50`/`p95`/`p99`/`p99.9`).

### Key Design Invariants

- **Zero ambient capabilities (`PortCaps = []`):** Runs deterministically across virtual clocks,
  `1..=16` shards, and all compiler backends (`eval == vm == wasm == aot`).
- **Full 10-endpoint HttpArena matrix (`endpoints.zed`):** Serves `/plaintext`, `/json`,
  `/baseline11`, `/baseline2`, `/db`, `/queries`, `/update`, `/static/*`, `/upload`, and `/mixed`
  with strict HTTP method enforcement (`405 Method Not Allowed`), static path confinement (`403` /
  `404`), upload size bounds (`413 Payload Too Large`), and `Accept-Encoding` negotiation.
- **Per-shard EventLoop supervision (`shard_engine.zed`, `shard_lifecycle.zed`):** Enforces acyclic
  `LoopGroup` topologies, bounded per-connection `QueueBounds` + `LoopBounds`, `503 Service
  Unavailable` load shedding under backpressure, slowloris idle eviction via `server_tick`,
  `server_hot_restart_shard`, and zero-leak `server_graceful_drain`.
- **Transactional KV store (`store_kv.zed`):** Executes `#getDb`, `#getQueries`, and `#postUpdate`
  over shard `BiChannel` RPCs with monotonic `tx_version` tracking and query-count clamping
  (`1..=500`).

---

## 1. Quick Start — Facade Server Lifecycle & Pipelined Ingestion

Start a default 4-shard `ShardServer`, accept a connection, ingest pipelined HTTP/1.1 requests,
and perform a graceful drain.

```zed
PortCaps = [];

import src.http_arena_server.facade.{http_arena_default_server};
import src.http_arena_server.shard_engine.{
    ShardServer,
    server_accept_conn,
    server_ingest_http,
};
import src.http_arena_server.shard_lifecycle.{
    server_active_conns,
    server_graceful_drain,
};

example_shard_server() -> bool {
    match http_arena_default_server(0, 1_337) {
        #initFailed -> false,
        (srv0 is ShardServer) -> {
            (srv1, accepted) = server_accept_conn(srv0, 1, 10);
            wire = "GET /plaintext HTTP/1.1\r\nHost: localhost\r\n\r\n"
                ++ "GET /json HTTP/1.1\r\nHost: localhost\r\n\r\n";
            (srv2, resps) = server_ingest_http(srv1, 1, wire, 20);
            srv3 = server_graceful_drain(srv2);
            accepted
                && resps.len == 2
                && srv2.served_requests == 2
                && srv3.drained
                && server_active_conns(srv3) == 0
        },
    }
}
```

---

## 2. Deterministic Multi-Shard Load & Percentile Profiling

Use `http_arena_quick_profile` or `run_load_benchmark` to measure throughput and `p50`/`p95`/`p99`/
`p99.9` latencies deterministically across `1..=16` virtual shards.

```zed
PortCaps = [];

import src.http_arena_server.facade.{http_arena_quick_profile};
import src.http_arena_server.load_harness.{
    LoadProfile,
    LoadReport,
    run_load_benchmark,
};

example_load_profile() -> bool {
    quick = http_arena_quick_profile(4);
    custom = run_load_benchmark(
        LoadProfile(
            num_shards: 2,
            conns_per_shard: 2,
            pipeline_depth: 4,
            batches_per_conn: 2,
            seed: 2_026,
        ),
    );
    quick.total_requests > 0
        && quick.active_after_drain == 0
        && custom.ok_2xx == custom.total_requests
        && custom.p50_us <= custom.p99_us
}
```

---

## 3. Transactional `KvStore` & `O(1)` Fast-Path Admission

Query or mutate `KvStore` directly and evaluate the zero-allocation `O(1)` route + keep-alive
admission fast path.

```zed
PortCaps = [];

import src.http_arena_server.endpoints.{METHOD_TAG, ROUTE_FAST_IDS};
import src.http_arena_server.facade.{
    http_arena_fast_admit,
    http_arena_new_store,
};
import src.http_arena_server.store_kv.{
    kv_query_json,
    kv_update_rows,
};

example_kv_and_fastpath() -> bool {
    st0 = http_arena_new_store(32);
    q_json = kv_query_json(st0, 3, 0);
    (st1, _) = kv_update_rows(st0, 2, 0);
    rid = http_arena_fast_admit(
        METHOD_TAG[#get],
        ROUTE_FAST_IDS[#plaintext],
        true,
        500,
        5_000,
        false,
    );
    q_json.byte_len > 0 && st1.tx_version == 1 && rid == ROUTE_FAST_IDS[#plaintext]
}
```

---

## 4. Public API Reference

### High-Level Facade (`src/http_arena_server/facade.zed`)

| Symbol | Signature / Description |
|---|---|
| `http_arena_server_from_config(cfg, now_ms = 0)` | Constructs a `ShardServer` from `ShardServerConfig` -> `ShardServer \| #initFailed` |
| `http_arena_default_server(now_ms = 0, seed = DEFAULT_SEED)` | Creates a ready-to-use 4-shard `ShardServer` -> `ShardServer \| #initFailed` |
| `http_arena_quick_profile(num_shards = 4)` | Runs a quick multi-shard benchmark profile -> `LoadReport` |
| `http_arena_fast_admit(method_tag, path_tag, keep_alive, idle_ms, max_idle_ms, paused)` | Allocation-free `O(1)` route & keep-alive admission check -> route ID (`0` if rejected) |
| `http_arena_new_store(num_rows = 64)` | Creates a deterministic seeded `KvStore` |
| `http_arena_sort_latencies(xs)` | Sorts latency samples via `O(n log n)` iterative heapsort |

### Sharded Engine & Lifecycle (`shard_engine.zed`, `shard_lifecycle.zed`)

| Symbol | Module | Signature / Description |
|---|---|---|
| `SHARD_CFG` / `DEFAULT_SEED` / `DEFAULT_KA_IDLE_MS` / `DEFAULT_KA_INTERVAL_MS` | `shard_engine` | Default sharding, keep-alive, and pipeline limits (`#maxPipelineDepth -> 16`) |
| `ShardServerConfig` / `ConnSlot` / `ShardServer` / `ServerInitError` | `shard_engine` | Server config, active connection slot, full server state, and init errors (`#invalidConfig \| #topologyError \| #channelError \| #loopError`) |
| `default_shard_server_config(num_shards = 4, seed = DEFAULT_SEED)` | `shard_engine` | Builds DoS-safe `ShardServerConfig` with `event_loop` defaults |
| `server_accept_conn(srv, conn_id, now_ms)` | `shard_engine` | Accepts a connection onto its `#keyed(conn_id)` shard -> `(ShardServer, accepted)` |
| `server_ingest_http(srv, conn_id, raw_http, now_ms)` | `shard_engine` | Parses and dispatches pipelined HTTP/1.1 bytes -> `(ShardServer, [HttpResponse])` |
| `shard_is_paused(lp, sid)` / `conn_err_response(e)` | `shard_engine` | Inspects source backpressure state / maps `ConnError` to HTTP `400`/`408`/`413`/`431` |
| `server_new(cfg, now_ms)` / `server_new_with_group(cfg, grp_res, now_ms)` / `verify_shard_topo(is_acyclic, g)` | `shard_lifecycle` | Validates acyclic `LoopGroup` topology and initializes all worker shards |
| `server_tick(srv, delta_ms)` | `shard_lifecycle` | Advances virtual clock and evicts slowloris connections exceeding `slowloris_max_ticks` |
| `server_hot_restart_shard(srv, shard_idx, now_ms)` | `shard_lifecycle` | Performs `#keepChannels` hot-restart handover on a single worker shard |
| `server_graceful_drain(srv)` / `server_active_conns(srv)` | `shard_lifecycle` | Detaches active sources, drains worker loops, and counts active connections |

### Endpoints & Transactional KV Store (`endpoints.zed`, `store_kv.zed`)

| Symbol | Module | Signature / Description |
|---|---|---|
| `ROUTE_FAST_IDS` / `METHOD_TAG` / `DEFAULT_MAX_UPLOAD_BYTES` (`65_536`) | `endpoints` | Fast-path route/method tags and upload size cap |
| `arena_route_fast_id(method_tag, path_tag)` / `arena_keepalive_fast_ok(...)` | `endpoints` | `O(1)` route lookup and keep-alive idle/backpressure check |
| `split_path_query(raw_path)` / `query_parse_int(s, fallback)` / `query_get_param(query, key)` | `endpoints` | Query-string splitting and overflow-safe integer extraction |
| `default_static_assets()` / `apply_content_encoding(req, resp)` | `endpoints` | Built-in static assets and `Accept-Encoding` response wrapper |
| `dispatch_arena_endpoint(bc, store, assets, req, req_seq, max_upload_bytes, now_ms)` | `endpoints` | Dispatches all 10 HttpArena endpoints -> `(BiChannel, KvStore, HttpResponse)` |
| `KV_CFG` / `KV_OP` / `StoreOp` / `KvStore` | `store_kv` | Store config (`#defaultRows -> 64`, `#maxQueries -> 500`), `#getDb`/`#getQueries`/`#postUpdate` ops |
| `kv_new(num_rows = 64)` / `kv_clamp_queries(raw)` / `kv_get_row(st, idx)` | `store_kv` | Store initialization, query clamping, and indexed row read |
| `kv_row_to_json(r)` / `kv_query_json(st, count, start_idx)` / `kv_update_rows(st, count, start_idx)` | `store_kv` | JSON row/batch serialization and transactional versioned updates |
| `kv_encode_op(op)` / `kv_bichan_roundtrip(bc, st, op, start_idx, now_ms)` | `store_kv` | `BiChannel` store RPC encoding and deterministic request-response round-trip |

### Load Harness, Parity & PMU Benchmarks (`load_harness.zed`, `parity_driver.zed`, `bench_pmu.zed`)

| Symbol | Module | Description |
|---|---|---|
| `LoadProfile` / `LoadReport` | `load_harness` | Multi-shard load config and latency/throughput report (`p50`/`p95`/`p99`/`p99.9`, `shed_503`, `active_after_drain`) |
| `sort_latencies_heap(xs)` / `percentile_sorted(sorted, num, den)` / `build_mixed_pipeline_wire(depth)` | `load_harness` | Iterative heapsort, exact rational percentile lookup, and mixed pipeline generator |
| `run_load_benchmark(prof)` / `run_load_benchmark_with_cfg(prof, cfg)` | `load_harness` | Executes deterministic virtual-clock multi-shard benchmark |
| `parity_run()` / `parity_run_with_cfg(cfg)` / `main()` | `parity_driver` | 4-way differential parity checksum driver |
| `bench_alloc_{http1_pipeline,shard_bichannel,kv_json_batch}(n)` / `bench_o1_route_keepalive_fastpath(n)` / `bench_ologn_zero_shard_probe(n)` | `bench_pmu` | `1x -> 8x` PMU scaling kernels and `test_pmu_negative_controls()` |

---

## 5. Submodule & Contents Map (`src/http_arena_server/`)

| File | Capability | Lines | Responsibility |
|---|---|---:|---|
| `src/http_arena_server/facade.zed` | `PortCaps = []` | 79 | Public ergonomic facade (`http_arena_default_server`, `http_arena_quick_profile`, `http_arena_fast_admit`) |
| `src/http_arena_server/shard_engine.zed` | `PortCaps = []` | 418 | Sharded EventLoop server config, `#keyed(conn_id)` accept/ingest, backpressure shedding |
| `src/http_arena_server/shard_lifecycle.zed` | `PortCaps = []` | 276 | `LoopGroup` topology verification, `server_new`, slowloris `server_tick`, hot-restart, graceful drain |
| `src/http_arena_server/endpoints.zed` | `PortCaps = []` | 388 | Full 10-endpoint HttpArena router, query parser, static/upload guards, encoding wrapper |
| `src/http_arena_server/store_kv.zed` | `PortCaps = []` | 167 | Transactional in-memory `KvStore` and `BiChannel` RPC round-trip engine |
| `src/http_arena_server/load_harness.zed` | `PortCaps = []` | 267 | Deterministic virtual-clock load generator, heapsort, and `p50`/`p95`/`p99`/`p99.9` profiler |
| `src/http_arena_server/parity_driver.zed` | `PortCaps = []` | 100 | 4-way differential parity driver (`--interp == --opt off == --opt release == AOT`) |
| `src/http_arena_server/bench_pmu.zed` | `PortCaps = []` | 253 | Hardware-PMU `1x -> 8x` scaling benchmarks and fail-closed negative controls |
| `src/http_arena_server/server_test.zed` | `PortCaps = []` | 351 | Deterministic test suite (pipelining, compression, VFS/upload security, KV, backpressure, load) |
| `src/http_arena_server/tests/facade_cov_tests.zed` | `PortCaps = []` | 34 | Unit tests covering all exported facade helpers and `#initFailed` error paths |
| `src/http_arena_server/tests/bench_pmu_main_tests.zed` | `PortCaps = []` | 20 | Coverage test exercising `bench_pmu.main()` entry point |
| `src/http_arena_server/tests/http_arena_coverage_tests.zed` | `PortCaps = []` | 428 | Comprehensive `>= 95%` branch/function coverage suite across all `http_arena_server` modules |

---

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check all test, parity, and benchmark files
zedc check src/http_arena_server/server_test.zed
zedc check src/http_arena_server/tests/facade_cov_tests.zed
zedc check src/http_arena_server/tests/bench_pmu_main_tests.zed
zedc check src/http_arena_server/tests/http_arena_coverage_tests.zed
zedc check src/http_arena_server/parity_driver.zed
zedc check src/http_arena_server/bench_pmu.zed

# Run unit, security & coverage test suites
zedc test src/http_arena_server/server_test.zed
zedc test src/http_arena_server/tests/facade_cov_tests.zed
zedc test src/http_arena_server/tests/bench_pmu_main_tests.zed
zedc test src/http_arena_server/tests/http_arena_coverage_tests.zed

# Run standalone server test, parity driver, and PMU benchmark smoke runner
zedc run src/http_arena_server/server_test.zed
zedc run src/http_arena_server/parity_driver.zed
zedc run src/http_arena_server/bench_pmu.zed
```
