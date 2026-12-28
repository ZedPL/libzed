# `libzed::net_server` — Hardened Pure-Zed HTTP/1.1 Server Core, Router & Sharded Reactor

`libzed::net_server` (`src/net_server/`) is a pure, value-threaded HTTP/1.1 server engine inside
`libzed` with **zero ambient capabilities (`PortCaps = []`)**. It provides a DoS-hardened HTTP/1.1
connection state machine, deterministic parameterized routing, capability-confined static asset
serving with ETag conditional responses, streaming multipart upload parsing, RFC 1950 (zlib) and
RFC 1952 (gzip) compression wrappers, two-tier hysteresis backpressure, and a deterministic
multi-shard reactor driver verified for bit-identical `1-shard == N-shard` response parity.

### Key Design Invariants

- **Zero ambient capabilities (`PortCaps = []`):** Every connection FSM, router, compressor, and
  reactor step is a pure value transition with no implicit OS I/O or ambient network access.
- **Hardened HTTP/1.1 framing (`conn.zed`):** Enforces strict limits (`CONN_LIMITS`: `4096 B` max
  header line, `64` max headers, `1 MiB` max body, `1.25 MiB` max `rx_buf`, `30` slowloris ticks),
  rejects `Content-Length` + `Transfer-Encoding` smuggling, validates RFC 7230 header token names,
  and blocks CRLF header injection.
- **Fail-closed static confinement (`router_static.zed`):** `confine_static_path` rejects `..`,
  leading `/`, backslashes, NUL bytes, and percent-encoded traversal sequences (`%2e`, `%2f`,
  `%5c`, `%00`) with `#pathTraversal`.
- **Two-tier hysteresis backpressure (`http_arena_server.zed`):** `BackpressureState` pauses new
  admissions at `high_water` and only resumes once `inflight` drops to or below `low_water`,
  preventing oscillation under load.

---

## 1. Quick Start — Pipelined HTTP/1.1 Connection FSM & Response Formatting

Feed raw wire chunks into `ConnFsm`, parse pipelined keep-alive requests, and format compliant
HTTP/1.1 responses.

```zed
PortCaps = [];

import src.net_server.conn.{
    ConnError,
    HttpHeader,
    HttpRequest,
    HttpResponse,
    conn_feed_bytes,
    conn_new,
    conn_parse_pipeline,
    format_http1_response,
};

example_http1_pipeline() -> Utf8String | ConnError {
    wire = "GET /plaintext HTTP/1.1\r\nHost: localhost\r\n\r\n"
        ++ "GET /json HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n";
    c0 = conn_feed_bytes(conn_new(1), wire);
    match conn_parse_pipeline(c0) {
        (e is ConnError) -> e,
        (_, reqs) -> {
            resp = HttpResponse(
                status: 200,
                headers: [HttpHeader(name: "Content-Type", value: "text/plain")],
                body: "parsed=" ++ if reqs.len == 2 { "2" } else { "other" },
                keep_alive: false,
            );
            format_http1_response(resp)
        },
    }
}
```

---

## 2. Routing, Confined Static Serving & Multipart Uploads

`src.net_server.router_static` matches static, `:param`, and prefix wildcard routes, serves
in-memory static assets with automatic ETag (`304 Not Modified`) handling, and computes FNV-1a
digests for streaming multipart uploads.

```zed
PortCaps = [];

import src.net_server.conn.{HttpResponse};
import src.net_server.router_static.{
    RouteDef,
    RouteMatch,
    SecurityError,
    StaticAsset,
    compute_etag,
    infer_content_type,
    route_lookup,
    serve_static_asset,
};

example_router_and_static() -> bool {
    routes = [
        RouteDef(method: "GET", pattern: "/users/:id", handler_id: 10),
        RouteDef(method: "GET", pattern: "/static/*", handler_id: 20),
    ];
    route_ok = match route_lookup(routes, "GET", "/users/42") {
        (m is RouteMatch) -> m.handler_id == 10 && m.param_key == "id" && m.param_val == "42",
        (e is SecurityError) -> false,
    };

    body = "hello from zedpl";
    etag = compute_etag(body);
    assets = [
        StaticAsset(
            rel_path: "index.txt",
            content_type: infer_content_type("index.txt"),
            body:,
            etag:,
        ),
    ];
    // Conditional GET with matching ETag returns 304 Not Modified
    cond_ok = match serve_static_asset(assets, "index.txt", etag, true) {
        (r is HttpResponse) -> r.status == 304,
        (e is SecurityError) -> false,
    };
    // Path traversal is rejected fail-closed
    sec_ok = match serve_static_asset(assets, "../etc/passwd", "", true) {
        #pathTraversal -> true,
        _ -> false,
    };

    route_ok && cond_ok && sec_ok
}
```

---

## 3. Deterministic Multi-Shard Reactor (`run_sharded_reactor`)

Compose `ArenaServerState` with `run_sharded_reactor` to dispatch pipelined batches across `N`
shards keyed by `conn_id` with bit-identical results across shard counts.

```zed
PortCaps = [];

import src.net_server.http_arena_server.{arena_init_state};
import src.net_server.server_driver.{
    ReactorConfig,
    ShardWorkItem,
    run_sharded_reactor,
};

example_sharded_reactor() -> int {
    init = arena_init_state(8, 16, 4);
    batch = [
        ShardWorkItem(
            conn_id: 1,
            raw_http: "GET /plaintext HTTP/1.1\r\nHost: localhost\r\n\r\n",
        ),
        ShardWorkItem(
            conn_id: 2,
            raw_http: "GET /json HTTP/1.1\r\nHost: localhost\r\nAccept-Encoding: gzip\r\n\r\n",
        ),
    ];
    (st1, results) = run_sharded_reactor(
        ReactorConfig(num_shards: 4, drain_on_shutdown: true),
        init,
        batch,
    );
    st1.total_served + results.len
}
```

---

## 4. Public API Reference

### Connection State Machine & HTTP/1.1 Codec (`src/net_server/conn.zed`)

| Symbol | Signature / Description |
|---|---|
| `ConnState` | `#idle \| #readingHeaders \| #readingBody \| #dispatching \| #writingResponse \| #closing` |
| `ConnError` | `#headerTooLarge \| #tooManyHeaders \| #bodyTooLarge \| #requestTimeout \| #malformedRequest` |
| `CONN_LIMITS` / `HTTP_STATUS` / `HTTP_STATUS_REASON` | Hardened DoS limits (`4096 B` header line, `64` headers, `1 MiB` body, `30` ticks) and status tables |
| `HttpHeader` / `HttpRequest` / `HttpResponse` / `ConnFsm` | Core message and connection state structs (`keep_alive`, `rx_buf`, `ticks_elapsed`, `requests_served`) |
| `conn_new(conn_id)` | Creates a fresh `#idle` keep-alive `ConnFsm` |
| `conn_tick(c, max_ticks)` | Advances slowloris timer; returns `#requestTimeout` when exceeded on incomplete requests |
| `conn_feed_bytes(c, chunk)` | Appends incoming wire bytes to `c.rx_buf` |
| `decode_chunked_body(raw, start, max_body)` | Decodes RFC 9112 chunked body -> `(body, next_pos) \| ConnError` |
| `parse_http1_request(raw, max_line, max_headers, max_body)` | Parses a single HTTP/1.1 request -> `(HttpRequest, consumed) \| ConnError` |
| `conn_parse_pipeline(c)` | Drains all complete pipelined requests from `c.rx_buf` -> `(ConnFsm, [HttpRequest]) \| ConnError` |
| `header_get(headers, name)` | Case-insensitive header lookup (returns `""` if absent) |
| `status_reason(code)` / `status_class_scalar(code)` / `int_to_dec(n)` | Status phrase, `O(1)` status class (`2..5`), and integer formatting |
| `format_http1_response(resp)` | Serializes `HttpResponse` with `Content-Length` and `Connection` headers |

### Router, Static Confinement & Multipart Uploads (`src/net_server/router_static.zed`)

| Symbol | Signature / Description |
|---|---|
| `SecurityError` | `#pathTraversal \| #notFound \| #methodNotAllowed` |
| `RouteDef` / `RouteMatch` / `StaticAsset` / `UploadPart` | Route definitions, matched `:param` bindings, static assets, and multipart part digests |
| `route_lookup(routes, method, path)` | Matches static, `:param`, and `*` prefix routes -> `RouteMatch \| SecurityError` |
| `route_lookup_scalar(method_tag, path_tag)` | Allocation-free `O(1)` scalar route classifier |
| `confine_static_path(rel_path)` | Fail-closed path normalizer rejecting traversal, backslashes, NULs, and encoded escapes |
| `infer_content_type(path)` / `compute_etag(body)` / `fnv1a_32(s)` | MIME-type inference, deterministic FNV-1a 32-bit ETag generator, and FNV-1a hash |
| `serve_static_asset(assets, req_path, if_none_match, keep_alive)` | Serves confined asset (`200 OK` or `304 Not Modified`) -> `HttpResponse \| SecurityError` |
| `parse_multipart_upload(body, boundary)` | Streaming multipart upload parser returning `[UploadPart] \| SecurityError` |

### Compression, Backpressure & Arena Endpoints (`src/net_server/http_arena_server.zed`)

| Symbol | Signature / Description |
|---|---|
| `EncodingKind` | `#identity \| #gzip \| #deflate` |
| `ArenaKvRow` / `BackpressureState` / `ArenaServerState` | In-memory KV rows, hysteresis controller (`high_water`/`low_water`), and server state |
| `negotiate_encoding(accept_enc, body_len)` | Selects `#gzip`, `#deflate`, or `#identity` (threshold `>= 64 B`) |
| `adler32_bytes(data)` / `crc32_ieee_bytes(data)` | Pure-Zed Adler-32 and IEEE CRC-32 checksums |
| `wrap_deflate_rfc1950(data)` / `wrap_gzip_rfc1952(data)` / `str_to_byte_arr(s)` | Pure-Zed RFC 1950 zlib and RFC 1952 gzip wire wrappers |
| `bp_admit(bp)` / `bp_release(bp)` | Hysteresis admission (`(BackpressureState, admitted)`) and release |
| `arena_init_state(num_rows, high_water, low_water)` | Initializes `ArenaServerState` with seeded KV rows and default static assets |
| `arena_handle_request(st, req)` | Dispatches HttpArena endpoints (`/plaintext`, `/json`, `/baseline`, `/queries`, `/updates`, `/static/*`, `/upload`) |

### Multi-Shard Reactor, Parity & PMU Benchmarks (`server_driver.zed`, `parity_driver.zed`, `bench_pmu.zed`)

| Symbol | Module | Description |
|---|---|---|
| `ShardWorkItem` / `ShardResult` / `ReactorConfig` | `server_driver` | Batch work item, per-connection wire output, and shard configuration |
| `run_sharded_reactor(cfg, init_state, batch)` | `server_driver` | Runs deterministic `#perCore` / `#keyed(conn_id)` reactor over a pipelined batch |
| `bench_alloc_{http1_pipeline,multipart_digest,sharded_dispatch}(n)` / `bench_o1_route_status_lookup(n)` | `bench_pmu` | `1x -> 8x` hardware-PMU scaling benchmarks and `test_pmu_scaling_negative_controls()` |
| `main()` | `parity_driver` | 4-way differential parity driver returning checksum across all 5 core suites |

---

## 5. Submodule & Contents Map (`src/net_server/`)

| File | Capability | Lines | Responsibility |
|---|---|---:|---|
| `src/net_server/conn.zed` | `PortCaps = []` | 488 | HTTP/1.1 connection FSM, pipelining, chunked decoding, DoS/slowloris/smuggling guards |
| `src/net_server/router_static.zed` | `PortCaps = []` | 360 | Deterministic router (`:param`, `*`), static path confinement, ETag serving, multipart uploads |
| `src/net_server/http_arena_server.zed` | `PortCaps = []` | 414 | `Accept-Encoding` negotiation, RFC 1950/1952 wrappers, hysteresis backpressure, arena handler |
| `src/net_server/server_driver.zed` | `PortCaps = []` | 148 | Deterministic multi-shard reactor (`1-shard == N-shard` parity) and graceful drain |
| `src/net_server/parity_driver.zed` | `PortCaps = []` | 26 | 4-way differential parity driver (`eval == vm == wasm == aot`) |
| `src/net_server/bench_pmu.zed` | `PortCaps = []` | 196 | Hardware-PMU `1x -> 8x` scaling benchmarks and fail-closed negative controls |
| `src/net_server/server_test.zed` | `PortCaps = []` | 420 | Core unit and security test suite (pipelining, DoS, traversal, compression, sharding) |
| `src/net_server/tests/net_server_coverage_tests.zed` | `PortCaps = []` | 430 | Strict branch & function coverage suite across all `src.net_server` modules |

---

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check all test, parity, and benchmark suites
zedc check src/net_server/server_test.zed
zedc check src/net_server/tests/net_server_coverage_tests.zed
zedc check src/net_server/parity_driver.zed
zedc check src/net_server/bench_pmu.zed

# Run unit & security test suites
zedc test src/net_server/server_test.zed
zedc test src/net_server/tests/net_server_coverage_tests.zed

# Run 4-way differential parity driver
zedc run src/net_server/parity_driver.zed
```
