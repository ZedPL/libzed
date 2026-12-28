# `libzed::net` — Pure-Zed Network Protocol Codecs, Framing & Live Pure-RT Sockets

`libzed::net` (`src/net/`) is the standard networking package of `libzed`. It cleanly splits
**zero-capability protocol codecs and handle types** (`PortCaps = []`) from **capability-gated live
Linux x86-64 pure-RT sockets and RFC 1035 DNS** (`PortCaps = [#net]`), giving every pure module
deterministic, `--total`-friendly execution with zero ambient capabilities while exposing full
TCP, UDP, `AF_UNIX`, `poll`, DNS, and HTTP/1.1 client I/O to callers granted `#net`.

### Capability Model (`zed.manifest`)

| Layer | Capability | Modules |
|---|---|---|
| **Pure Codecs & Types** | `PortCaps = []` (zero ambient capabilities) | `ip_addr.zed`, `ip_wire.zed`, `url.zed`, `dns.zed`, `http1.zed`, `http1_wire.zed`, `http2_hpack.zed`, `quic_v1_frames.zed`, `websocket.zed`, `socket_types.zed` |
| **Live Pure-RT Networking** | `PortCaps = [#net]` (explicit `zed.manifest` grants) | `src.net.dns_live: net`, `src.net.socket: net`, `src.net.socket_rt: net`, `src.net.socket_unix: net` |

### Key Design Invariants

- **Strict RFC conformance & fail-closed parsing:** IPv4/IPv6 (RFC 5952 canonical compression and
  IPv4-mapped `::ffff:a.b.c.d`), URLs (RFC 3986), DNS (RFC 1035 with compression pointer-loop
  guards), HTTP/1.1 (RFC 9110/9112 with CRLF-injection and `Content-Length` + `Transfer-Encoding`
  smuggling rejection), WebSocket (RFC 6455 with strict masking & control-frame checks), HTTP/2
  HPACK (RFC 7541 with bounded dynamic tables and Huffman decoding), and QUIC v1 (RFC 9000 varints,
  frames, and receive stream flow-control state).
- **Bounded memory caps:** Every parser enforces explicit line, header, payload, table, and
  compression-jump limits so untrusted wire bytes cannot trigger unbounded allocations.
- **Explicit handle lifecycle:** Live socket handles (`TcpListener`, `TcpStream`, `UdpSocket`,
  `UnixListener`, `UnixStream`) carry an explicit `closed: bool` state and reject operations after
  close with `#closed`.

---

## 1. Quick Start — IP/CIDR, URLs & HTTP/1.1 Framing (`PortCaps = []`)

All addressing, URL, and HTTP/1.1 framing operations are pure and value-threaded with zero ambient
capabilities.

```zed
PortCaps = [];

import src.net.http1.{
    Http1Header,
    Http1Request,
    Http1RequestDecode,
    http1_encode_request,
    http1_header_get,
    http1_parse_request,
};
import src.net.ip_addr.{
    Cidr,
    IpAddr,
    cidr_contains,
    parse_cidr,
    parse_ip,
};
import src.net.url.{
    Url,
    url_builder,
    url_format,
    url_parse,
    url_request_target,
    url_with_path,
    url_with_query_param,
};

example_pure_net() -> Utf8String | #err {
    // 1. Parse CIDR block and verify IP membership
    match (parse_cidr("10.24.0.0/16"), parse_ip("10.24.5.19")) {
        ((subnet is Cidr), (peer is IpAddr)) -> if !cidr_contains(subnet, peer) {
            #err
        } else {
            // 2. Build and round-trip an RFC 3986 URL
            u0 = url_builder("https", "api.zedpl.org");
            u1 = url_with_query_param(url_with_path(u0, "/v1/items"), "limit", "25");
            match url_parse(url_format(u1)) {
                (parsed is Url) -> {
                    // 3. Encode and re-parse an HTTP/1.1 request
                    req = Http1Request(
                        method: "GET",
                        target: url_request_target(parsed),
                        version: "HTTP/1.1",
                        headers: [
                            Http1Header(name: "Host", value: "api.zedpl.org"),
                            Http1Header(name: "Accept", value: "application/json"),
                        ],
                        body: "",
                    );
                    match http1_encode_request(req) {
                        (wire is Utf8String) -> match http1_parse_request(wire) {
                            (dec is Http1RequestDecode) -> match http1_header_get(dec.request.headers, "accept") {
                                #notFound -> #err,
                                val -> dec.request.target ++ " (" ++ val ++ ")",
                            },
                            _ -> #err,
                        },
                        _ -> #err,
                    }
                },
                _ -> #err,
            }
        },
        _ -> #err,
    }
}
```

---

## 2. WebSocket, HTTP/2 HPACK & QUIC v1 Codecs (`PortCaps = []`)

Binary protocol codecs operate over bounded `[int]` byte arrays with explicit error unions and
deterministic state transitions.

```zed
PortCaps = [];

import src.net.http2_hpack.{
    HpackHeader,
    hpack_lookup,
    hpack_table_insert,
    hpack_table_new,
};
import src.net.quic_v1_frames.{
    FrameDecResult,
    quic_decode_frame,
    quic_encode_stream_frame,
    quic_stream_new,
    quic_stream_on_data,
};
import src.net.websocket.{
    WsFrameDecode,
    ws_accept_key,
    ws_decode_frame_checked,
    ws_encode_frame,
    ws_text_frame,
};

example_binary_protocols() -> bool {
    // 1. WebSocket RFC 6455 masked client frame + Sec-WebSocket-Accept
    accept = ws_accept_key("dGhlIHNhbXBsZSBub25jZQ==");
    frame = ws_text_frame("hello", true, [0x37, 0xfa, 0x21, 0x3d]);
    ws_ok = match ws_encode_frame(frame) {
        (wire is [int]) -> match ws_decode_frame_checked(wire, 0, 1024, true) {
            (d is WsFrameDecode) -> d.frame.fin && d.frame.payload.len == 5,
            _ -> false,
        },
        _ -> false,
    };

    // 2. HTTP/2 HPACK dynamic table insert & lookup (index 62 = first dynamic slot)
    tbl0 = hpack_table_new(4096, 65536);
    tbl1 = hpack_table_insert(tbl0, HpackHeader(name: [120, 45, 105, 100], val: [52, 50]));
    hpack_ok = match hpack_lookup(tbl1, 62) {
        (h is HpackHeader) -> h.val.len == 2,
        _ -> false,
    };

    // 3. QUIC v1 STREAM frame codec & receive stream flow-control state machine
    quic_ok = match quic_encode_stream_frame(4, 0, true, [1, 2, 3]) {
        (raw is [int]) -> {
            dec = quic_decode_frame(raw, 0);
            st0 = quic_stream_new(4, 1024);
            step = quic_stream_on_data(st0, dec.frame.offset, dec.frame.payload.len, dec.frame.fin);
            dec.ok && step.ok && step.stream.state == #dataRecvd
        },
        _ -> false,
    };

    accept == "s3pPLMBiTxaQ9kYGzzhZRbK+xOo=" && ws_ok && hpack_ok && quic_ok
}
```

---

## 3. Live Pure-RT TCP Loopback & DNS (`PortCaps = [#net]`)

Modules requiring live OS sockets or DNS declare `PortCaps = [#net]` and import `src.net.socket`
(or `src.net.dns_live` / `src.net.socket_unix`).

```zed
PortCaps = [#net];

import src.net.socket.{
    NetError,
    TcpListener,
    TcpStream,
    tcp_listener_accept,
    tcp_listener_bind,
    tcp_listener_close,
    tcp_listener_local_addr,
    tcp_stream_close,
    tcp_stream_connect,
    tcp_stream_recv,
    tcp_stream_send_all,
};

example_tcp_loopback() -> Utf8String | NetError {
    match tcp_listener_bind("127.0.0.1:0") {
        (e is NetError) -> e,
        (lis is TcpListener) -> match tcp_listener_local_addr(lis) {
            (e is NetError) -> {
                _ = tcp_listener_close(lis);
                e
            },
            (addr is Utf8String) -> match tcp_stream_connect(addr) {
                (e is NetError) -> {
                    _ = tcp_listener_close(lis);
                    e
                },
                (cli is TcpStream) -> match tcp_listener_accept(lis) {
                    (e is NetError) -> {
                        _ = tcp_stream_close(cli);
                        _ = tcp_listener_close(lis);
                        e
                    },
                    (srv is TcpStream) -> {
                        _ = tcp_stream_send_all(cli, "ping");
                        got = tcp_stream_recv(srv, 64);
                        _ = tcp_stream_close(cli);
                        _ = tcp_stream_close(srv);
                        _ = tcp_listener_close(lis);
                        got
                    },
                },
            },
        },
    }
}
```

---

## 4. Public API Reference

### IP Addresses, Socket Addresses & CIDR (`src/net/ip_addr.zed`, `PortCaps = []`)

| Symbol | Signature / Description |
|---|---|
| `NetAddrErr` | `#empty \| #invalidIpv4 \| #invalidIpv6 \| #invalidPort \| #invalidSocketAddr \| #invalidCidr \| #prefixOutOfRange` |
| `Ipv4Addr` / `Ipv6Addr` / `IpAddr` | `Ipv4Addr { a, b, c, d }`, `Ipv6Addr { segs: [int] }`, `IpAddr = #v4(Ipv4Addr) \| #v6(Ipv6Addr)` |
| `SocketAddr` / `HostPort` / `Cidr` | `SocketAddr { ip, port }`, `HostPort { host, port, is_ipv6 }`, `Cidr { ip, prefix_len }` |
| `ipv4_new(a, b, c, d)` / `ipv4_localhost()` / `ipv4_unspecified()` / `ipv4_broadcast()` | Checked IPv4 constructors and well-known constants |
| `ipv4_to_u32(ip)` / `ipv4_from_u32(v)` / `ipv4_eq(x, y)` | 32-bit big-endian conversion and equality |
| `ipv6_new(segs)` / `ipv6_from_hextets(s0..s7)` / `ipv6_localhost()` / `ipv6_unspecified()` | Checked IPv6 constructors (`8` 16-bit hextets) |
| `ipv6_seg(ip, idx)` / `ipv6_eq(x, y)` / `ip_eq(x, y)` | Hextet accessor and version-aware IP equality |
| `socket_addr_new(ip, port)` / `cidr_new(ip, prefix_len)` | Range-checked `SocketAddr` (`0..=65535`) and `Cidr` (`0..=32` / `0..=128`) constructors |
| `parse_ipv4(s)` / `parse_ipv6(s)` / `parse_ip(s)` / `parse_port(s)` | Strict parsers (rejecting leading zeros in IPv4 octets and malformed IPv6 `::`) |
| `parse_socket_addr(s)` / `parse_host_port(s)` / `parse_cidr(s)` | Parse `ip:port` / `[v6]:port`, `host:port`, and `ip/prefix` |
| `ipv4_format` / `ipv6_format` / `ip_format` / `socket_addr_format` / `host_port_format` / `cidr_format` | Canonical RFC 5952 string formatters |
| `ipv4_is_{loopback,private,link_local,multicast,unspecified,broadcast,cgnat,documentation}` | IPv4 address-class predicates |
| `ipv6_is_{loopback,unspecified,multicast,unique_local,link_local,ipv4_mapped,private}` / `ipv6_to_ipv4_mapped` | IPv6 predicates and IPv4-mapped extractor (`Ipv4Addr \| #none`) |
| `ip_is_{loopback,private,multicast,unspecified,link_local}` | Dual-stack `IpAddr` predicates |
| `cidr_network(c)` / `cidr_broadcast_v4(c)` / `cidr_contains(c, ip)` / `cidr_overlaps(a, b)` | CIDR subnet calculation, membership, and overlap checks |

### URL Parser, Builder & Query Codec (`src/net/url.zed`, `PortCaps = []`)

| Symbol | Signature / Description |
|---|---|
| `UrlErr` | `#empty \| #invalidScheme \| #invalidAuthority \| #invalidHost \| #invalidPort \| #invalidPercentEncoding \| #invalidUtf8 \| #controlChar \| #relativeUrl \| #limitExceeded` |
| `Url` / `QueryParam` | Structured RFC 3986 URL (`scheme`, `userinfo`, `host`, `port`, `path`, `query`, `fragment` + presence flags) and `QueryParam { key, value }` |
| `percent_encode(s)` / `percent_encode_path(s)` | RFC 3986 unreserved / path-safe percent encoders |
| `percent_decode_bytes(s)` / `percent_decode(s)` / `percent_decode_form(s)` | Strict percent decoders (`percent_decode_form` maps `+` to space) |
| `parse_query_list(q)` / `parse_query_map(q)` / `format_query_list(params)` | Bounded (`<= 512` params) query-string list/map codecs |
| `url_parse(raw)` / `url_format(u)` / `url_normalize_path(path)` | RFC 3986 parser, serializer, and dot-segment path normalizer |
| `url_default_port(scheme)` / `url_effective_port(u)` / `url_host_port(u)` / `url_request_target(u)` | Scheme default ports (`http:80`, `https:443`, `ws:80`, `wss:443`, etc.) and HTTP origin-form target |
| `url_query_params(u)` / `url_query_map(u)` | Extract decoded query parameters from a parsed `Url` |
| `url_builder(scheme, host)` / `url_with_{userinfo,port,path,query,query_param,fragment}` | Immutable fluent URL builder helpers |

### HTTP/1.1 Parser, Encoder & Chunked Framing (`src/net/http1.zed`, `PortCaps = []`)

| Symbol | Signature / Description |
|---|---|
| `Http1Err` | `#incomplete \| #malformedStartLine \| #malformedHeader \| #malformedChunk \| #headerTooLarge \| #tooManyHeaders \| #bodyTooLarge \| #invalidContentLength \| #conflictingFraming \| #invalidVersion \| #invalidStatus \| #crlfInjection \| #unsupportedTransferEncoding` |
| `Http1Header` / `Http1Request` / `Http1Response` | Core HTTP/1.1 message structs |
| `Http1RequestDecode` / `Http1ResponseDecode` / `Http1ChunkedDecode` | Decode results carrying exact `consumed` byte offsets (plus `trailers` for chunked) |
| `http1_status_reason(status)` | Standard RFC 9110 status reason phrase |
| `http1_header_{get,get_all,has,set,add,remove}(headers, name, ...)` | Case-insensitive header collection operations |
| `http1_is_keep_alive(version, headers)` | Persistent connection negotiation (`HTTP/1.1` default keep-alive, `HTTP/1.0` opt-in) |
| `http1_encode_chunked(body, chunk_size)` / `http1_decode_chunked(raw, start, max_body)` | RFC 9112 chunked transfer-encoding codec with trailer support |
| `http1_parse_request(raw)` / `http1_parse_response(raw)` / `http1_parse_response_eof(raw, eof)` | Single-message parsers with strict CL+TE smuggling guards |
| `http1_encode_request(req)` / `http1_encode_response(resp)` | Wire encoders with CRLF-injection validation |
| `http1_encode_request_chunked(req, chunk_size)` / `http1_encode_response_chunked(resp, chunk_size)` | Chunked wire encoders |
| `http1_parse_requests_pipeline(buf)` / `http1_parse_responses_pipeline(buf)` | Pipelined stream parsers returning `([msg], remaining_buf) \| Http1Err` |

### WebSocket RFC 6455 Codec (`src/net/websocket.zed`, `PortCaps = []`)

| Symbol | Signature / Description |
|---|---|
| `WS_OP` / `WS_CLOSE` | Opcode map (`#continuation`, `#text`, `#binary`, `#close`, `#ping`, `#pong`) and standard close-code map |
| `WsErr` | `#incomplete \| #reservedBitsSet \| #invalidOpcode \| #fragmentedControl \| #controlPayloadTooLarge \| #nonCanonicalLength \| #payloadTooLarge \| #missingMaskKey \| #invalidMaskKey \| #unmaskedClientFrame \| #maskedServerFrame \| #invalidCloseFrame \| #invalidUtf8` |
| `WsFrame` / `WsFrameDecode` / `WsClosePayload` | Frame struct, decode result (`frame`, `consumed`), and close payload (`code`, `reason`) |
| `ws_apply_mask(payload, mask_key)` | RFC 6455 4-byte XOR masking/unmasking |
| `ws_encode_frame(frame)` / `ws_decode_frame(buf, pos, max_payload)` / `ws_decode_frame_checked(buf, pos, max_payload, expect_masked)` | Frame wire codec across all 3 length tiers (7-bit, 16-bit, 64-bit) with canonical-length enforcement |
| `ws_{text,binary,ping,pong,close}_frame(...)` / `ws_decode_close_payload(payload)` | Convenience frame builders and close-frame payload validator |
| `ws_sha1(msg)` / `ws_accept_key(sec_ws_key)` / `ws_upgrade_request(host, path, sec_ws_key)` / `ws_upgrade_response(sec_ws_key)` | Pure-Zed SHA-1 and HTTP/1.1 WebSocket Upgrade handshake helpers |

### DNS Wire Codec & Live Resolver (`src/net/dns.zed`, `src/net/dns_live.zed`)

| Symbol | Module | Signature / Description |
|---|---|---|
| `DNS_TYPE` / `DnsErr` / `DnsAnswer` / `DnsResponse` / `DnsResolver` | `dns` (`PortCaps = []`) | Record types (`#a -> 1`, `#cname -> 5`, `#aaaa -> 28`), errors, decoded answers, and deterministic hosts resolver |
| `dns_is_valid_hostname(name)` / `dns_normalize_name(name)` | `dns` (`PortCaps = []`) | RFC 1035 label validation (`<= 63` B/label, `<= 253` B total) and lowercase canonicalization |
| `dns_resolver_new()` / `dns_resolver_add(r, host, ips)` / `dns_resolver_lookup(r, host)` / `dns_resolve_local(host)` | `dns` (`PortCaps = []`) | Pure hosts-table and loopback/literal resolver |
| `dns_parse_ip_strings(raw)` / `dns_encode_query(id, host, qtype)` / `dns_decode_response(pkt)` | `dns` (`PortCaps = []`) | RFC 1035 wire query encoder and response decoder with pointer-loop detection (`#pointerLoop`) |
| `resolve_strings(host)` / `resolve(host)` / `resolve_all(host)` / `resolve_primary(host)` | `dns_live` (`PortCaps = [#net]`) | Live pure-RT RFC 1035 forward DNS resolution (aliases: `dns_resolve`, `dns_resolve_all`) |
| `resolve_reverse(ip)` / `dns_resolve_reverse(ip)` / `resolve_with_fallback(resolver, host)` | `dns_live` (`PortCaps = [#net]`) | Live reverse PTR lookup and hosts-table-first fallback resolver |

### HTTP/2 HPACK & QUIC v1 Frames (`src/net/http2_hpack.zed`, `src/net/quic_v1_frames.zed`, `PortCaps = []`)

| Symbol | Module | Signature / Description |
|---|---|---|
| `HPACK_CFG` / `HpackErr` / `HpackHeader` / `HpackTable` | `http2_hpack` | Bounded dynamic-table config (`#entryOverhead -> 32`, `#staticCount -> 61`, `#defaultMaxTable -> 4096`, `#hardCapTable -> 65536`) |
| `hpack_table_new(max_size, hard_cap_bytes)` / `hpack_table_set_max_size(t, new_max)` / `hpack_table_insert(t, hdr)` | `http2_hpack` | FIFO-evicting dynamic table lifecycle |
| `hpack_static_entry(idx)` / `hpack_lookup(t, idx)` / `hpack_entry_size(h)` | `http2_hpack` | Static (`1..=61`) and unified static+dynamic lookup |
| `hpack_encode_int` / `hpack_decode_int` / `hpack_huffman_encode` / `hpack_huffman_decode` / `hpack_decode_string` / `hpack_decode_header_block` | `http2_hpack` | RFC 7541 prefix-integer, Huffman, string, and full header-block codecs |
| `QUIC_CFG` / `QuicErr` / `RecvStreamState` / `QuicFrame` / `QuicStream` | `quic_v1_frames` | RFC 9000 varint/frame limits (`#maxFramePayload -> 1200`, `#maxAckRanges -> 32`) and receive stream states (`#recv`, `#sizeKnown`, `#dataRecvd`, `#resetRecvd`) |
| `quic_varint_len(val)` / `quic_varint_encode(val)` / `quic_varint_decode(buf, pos, require_canonical)` | `quic_v1_frames` | 1/2/4/8-byte QUIC variable-length integer codec |
| `quic_encode_stream_frame` / `quic_encode_ack_frame` / `quic_decode_frame` | `quic_v1_frames` | `STREAM`, `ACK`, `RESET_STREAM`, `PADDING`, `PING`, `CRYPTO`, `MAX_DATA`, `MAX_STREAM_DATA`, `CONNECTION_CLOSE` codecs |
| `quic_stream_new(stream_id, max_stream_data)` / `quic_stream_on_data(s, offset, data_len, fin)` / `quic_stream_on_reset(s, error_code, final_size)` | `quic_v1_frames` | Flow-control and `final_size` consistency state machine |

### Sockets, `AF_UNIX`, `PollFd` & HTTP Client (`src/net/socket_types.zed`, `src/net/socket.zed`, `src/net/socket_unix.zed`)

| Category | Key Symbols |
|---|---|
| **Pure Types & Helpers** (`socket_types`, `PortCaps = []`) | `NetError`, `ShutdownHow` (`#read \| #write \| #both`), `SHUT_RD`/`SHUT_WR`/`SHUT_RDWR`, `POLL_IN`/`POLL_PRI`/`POLL_OUT`/`POLL_ERR`/`POLL_HUP`/`POLL_NVAL`, `TcpListener`, `TcpStream`, `UdpSocket`, `UdpDatagram`, `UdpBytesDatagram`, `UnixListener`, `UnixStream`, `PollFd`, `UNIX_PATH_MAX_LEN` (`107`), `poll_fd_{new,for_read,for_write,for_rw,tcp_listener,tcp_stream,udp_socket,unix_listener,unix_stream}`, `poll_fd_{is_readable,is_writable,has_error,has_hup,has_nval}`, `unix_path_is_valid`, `resolve_host_with`, `http_request_build` |
| **TCP Listener & Stream** (`socket`, `PortCaps = [#net]`) | `tcp_listener_{bind,bind_addr,local_addr,accept,set_read_timeout,set_nonblocking,poll,close}`, `tcp_stream_{connect,connect_addr,local_addr,peer_addr,send,send_all,recv,send_bytes,recv_bytes,shutdown,set_read_timeout,set_write_timeout,set_nodelay,set_keepalive,set_nonblocking,poll,close}` |
| **UDP Socket** (`socket`, `PortCaps = [#net]`) | `udp_socket_{bind,bind_addr,local_addr,send_to,recv_from,send_to_bytes,recv_from_bytes,set_read_timeout,set_write_timeout,set_nonblocking,poll,close}` |
| **`AF_UNIX` & Poll** (`socket_unix` & re-exported by `socket`, `PortCaps = [#net]`) | `poll_fd_wait`, `poll_wait_all`, `unix_listener_{bind,accept,set_read_timeout,set_nonblocking,poll,close}`, `unix_stream_{connect,send,send_all,recv,send_bytes,recv_bytes,shutdown,set_read_timeout,set_write_timeout,set_nonblocking,poll,close}` |
| **DNS & HTTP/1.1 Client** (`socket`, `PortCaps = [#net]`) | `resolve_host`, `resolve_host_with`, `http_request_build`, `http_exchange`, `http_get`, `http_get_with_headers`, `http_post`, `http_post_with_headers` |
| **Low-Level Pure-RT FFI** (`socket_rt`, `PortCaps = [#net]`) | `rt_{tcp_listen,tcp_connect,udp_bind,unix_listen,unix_connect,accept,tcp_send,tcp_send_bytes,tcp_recv,tcp_recv_bytes,tcp_shutdown,local_addr,peer_addr,set_read_timeout,set_write_timeout,set_nodelay,set_keepalive,set_nonblocking,poll,close,udp_send_to,udp_send_to_bytes,udp_recv_from,udp_recv_from_bytes}` |

---

## 5. Submodule & Contents Map (`src/net/`)

| File | Capability | Lines | Responsibility |
|---|---|---:|---|
| `src/net/ip_addr.zed` | `PortCaps = []` | 470 | IPv4/IPv6, `SocketAddr`, `HostPort`, CIDR parsing, RFC 5952 formatting, predicates |
| `src/net/ip_wire.zed` | `PortCaps = []` | 121 | Low-level IP/CIDR byte scanning, hex formatting, and subnet bitmask helpers |
| `src/net/url.zed` | `PortCaps = []` | 485 | RFC 3986 URL parser, fluent builder, percent-codec, dot-segment normalizer, query parser |
| `src/net/http1.zed` | `PortCaps = []` | 499 | RFC 9110/9112 HTTP/1.1 request/response parser, encoder, chunked codec, pipelining |
| `src/net/http1_wire.zed` | `PortCaps = []` | 210 | Low-level HTTP/1.1 wire scanning, ASCII case-folding, radix parsing, status reason table |
| `src/net/websocket.zed` | `PortCaps = []` | 405 | RFC 6455 WebSocket frame codec, masking, close payloads, SHA-1 handshake helpers |
| `src/net/dns.zed` | `PortCaps = []` | 303 | RFC 1035 DNS wire query/response codec, pointer-loop guard, deterministic `DnsResolver` |
| `src/net/dns_live.zed` | `PortCaps = [#net]` | 129 | Live pure-RT RFC 1035 forward & reverse DNS resolver adapter |
| `src/net/http2_hpack.zed` | `PortCaps = []` | 485 | RFC 7541 HTTP/2 HPACK static/dynamic header-table, prefix-int & Huffman codec |
| `src/net/quic_v1_frames.zed` | `PortCaps = []` | 465 | RFC 9000 QUIC v1 varint, frame codec & receive stream flow-control state machine |
| `src/net/socket_types.zed` | `PortCaps = []` | 288 | Pure socket handle structs, `NetError`, `ShutdownHow`, `PollFd` helpers, `http_request_build` |
| `src/net/socket_rt.zed` | `PortCaps = [#net]` | 488 | Live pure-RT Linux x86-64 socket syscall FFI bridge (`TCP`, `UDP`, `AF_UNIX`, `poll`) |
| `src/net/socket_unix.zed` | `PortCaps = [#net]` | 186 | Live `AF_UNIX` stream domain sockets and `PollFd` readiness polling |
| `src/net/socket.zed` | `PortCaps = [#net]` | 460 | High-level ergonomic TCP, UDP, `AF_UNIX`, `poll`, DNS, and HTTP/1.1 client facade |
| `src/net/tests/ip_addr_tests.zed` | `PortCaps = []` | 315 | Unit tests for IPv4/IPv6, RFC 5952 formatting, `SocketAddr`/`HostPort`, and CIDR |
| `src/net/tests/url_tests.zed` | `PortCaps = []` | 229 | Unit tests for RFC 3986 URL parsing, builder, percent-encoding, and query maps |
| `src/net/tests/http1_tests.zed` | `PortCaps = []` | 253 | Unit tests for HTTP/1.1 headers, round-trips, chunked transfer, pipelining, smuggling |
| `src/net/tests/websocket_tests.zed` | `PortCaps = []` | 211 | Unit tests for RFC 6455 frames, masking, control/close frames, and SHA-1 handshake |
| `src/net/tests/dns_tests.zed` | `PortCaps = []` | 160 | Unit tests for RFC 1035 hostnames, `DnsResolver`, query/response wire codec & pointer loops |
| `src/net/tests/http2_hpack_tests.zed` | `PortCaps = []` | 215 | Unit & boundary tests for HPACK static/dynamic tables, prefix ints, Huffman, blocks |
| `src/net/tests/quic_v1_frames_tests.zed` | `PortCaps = []` | 201 | Unit & boundary tests for QUIC v1 varints, frame codecs, and stream state machine |
| `src/net/tests/socket_tests.zed` | `PortCaps = [#net]` | 149 | Unit tests for socket wrappers, closed-handle guards, `resolve_host`, `http_request_build` |
| `src/net/tests/net_pure_rtg_tests.zed` | `PortCaps = []` | 49 | Pure-RT test runner executing all zero-capability `libzed::net` suites |
| `src/net/tests/net_stdlib_rtg_tests.zed` | `PortCaps = [#net]` | 56 | Complete `libzed::net` stdlib RTG runner (pure modules + socket wrapper tests) |
| `src/net/tests/net_live_rtg_tests.zed` | `PortCaps = [#net]` | 314 | Live loopback RTG suite (TCP, UDP, `AF_UNIX`, `poll`, DNS, and HTTP/1.1 loopback) |

---

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check pure & live test suites
zedc check src/net/tests/ip_addr_tests.zed
zedc check src/net/tests/url_tests.zed
zedc check src/net/tests/http1_tests.zed
zedc check src/net/tests/websocket_tests.zed
zedc check src/net/tests/dns_tests.zed
zedc check src/net/tests/http2_hpack_tests.zed
zedc check src/net/tests/quic_v1_frames_tests.zed
zedc check src/net/tests/socket_tests.zed
zedc check src/net/tests/net_pure_rtg_tests.zed
zedc check src/net/tests/net_stdlib_rtg_tests.zed
zedc check src/net/tests/net_live_rtg_tests.zed

# Run pure zero-capability RTG runner (ip_addr, url, http1, websocket, dns)
zedc run src/net/tests/net_pure_rtg_tests.zed

# Run complete stdlib RTG runner (pure modules + socket wrappers)
zedc run src/net/tests/net_stdlib_rtg_tests.zed

# Run live loopback networking RTG suite (TCP, UDP, AF_UNIX, poll, DNS, HTTP/1.1)
zedc run src/net/tests/net_live_rtg_tests.zed
```
