# `libzed::sys` — OS & ISA Substrate, Timers, Event Loop, EOP Resilience, Caches, CLI, Parallelism, QSBR & Capability-Safe I/O

`libzed::sys` (`src/sys/`, `123` `.zed` files) is the systems-programming layer of `libzed` for the
ZedPL (`zedpl`) programming language. It provides the stratum-`S0` OS/ISA target model, nanosecond
monotonic timers, a deterministic multiplexed event loop with bounded channels and structured loop
groups, an Effect-Oriented Programming (EOP) workflow and resilience SDK, deterministic caches, a
pure CLI parser, parallel worklists and DAG scheduling, wave-scoped QSBR epoch reclamation with an
explicit-state TLA+ verifier, generation-tagged FFI handle tables, `EINTR`-safe monotonic deadlines
and scoped signal doubles, hardware PMU scaling telemetry, and capability-safe filesystem and
process APIs.

### Capability Model (`zed.manifest`)

`libzed::sys` follows least-privilege capability isolation with **zero ambient capabilities by
default**:

| Module(s) | Capability Grant (`zed.manifest`) | Notes |
|---|---|---|
| `arch`, `timer`, `cache`, `cli`, `eop`, `event_loop`, `ffi_handle_kit`, `parallel`, `qsbr_epoch`, `signal_deadline`, `sys_audit_bench` | `PortCaps = []` | 100% pure, deterministic, host-independent; testable without OS I/O |
| `src.sys.fs` (`src/sys/fs.zed`, `src/sys/fs/paths.zed`) | `grants: fs` | Lexical path normalization + `FsCap` allowlist before any OS port call; pure `VirtualFs` & `AtomicStage` |
| `src.sys.proc` (`src/sys/proc.zed`) | `grants: proc, env` | Hermetic `EnvFilter` (`PATH=/nonexistent`, `LC_ALL=C`, `TZ=UTC`) + `ProcCap` allowlist; deterministic `MockProcRunner` |
| `src.sys.pmu` (`src/sys/pmu.zed`, `src/sys/pmu/scaling.zed`) | `grants: pmu` | Excluded from `@pure` and `@cryptosafe` scopes; fail-closed multiplexing rejection |

### Key Design Invariants

- **Value-threaded Perceus `RC = 1` updates:** Stateful handles (`Timer`, `EventLoop`, `Channel`,
  `SingleflightCache`, `QsbrDomain`, `HandleTable`, `VirtualFs`) thread state by value so unique
  references update in-place with zero memory leaks.
- **Zero conditional compilation (`#ifdef`):** `src.sys.arch` dispatches across all 7 release
  targets via ordinary `match spec.os` and `match spec.isa`; stratum-`S0` partial evaluation and
  tree-shaking erase unselected targets to `0 B`.
- **Fail-closed security & correctness guards:** Path traversal (`#pathTraversal`), symlink escape,
  W^X violations (`#wxViolation`), ABA/double-free (`#staleGeneration` / `#doubleFree`), PMU kernel
  multiplexing (`#pmuMultiplexed`), and `EINTR` relative-timeout prolongation are rejected explicitly.

---

## 1. Quick Start & Idiomatic Usage Examples

### 1.1 Two-Axis OS/ISA Substrate (`src.sys.arch`) & Monotonic Timer (`src.sys.timer`)

Inspect a stratum-`S0` `TargetSpec` (one of the 7 canonical release targets: `x86_64-linux`,
`aarch64-linux`, `x86_64-macos`, `aarch64-macos`, `x86_64-windows`, `aarch64-windows`,
`wasm32-wasi`), verify cryptosafe instruction whitelisting, and sample a monotonic `#monoTimerFast`
timer without wall-clock jumps:

```zed
import src.sys.arch.{
    ArchProfile,
    FsOpenPlan,
    arch_profile,
    cs_whitelisted,
    fs_open_plan,
    fs_root_grant,
    target_x86_64_linux,
};
import src.sys.timer.{
    instant_ns,
    timer_avoids_wall_clock,
    timer_lap,
    timer_sample,
    timer_start,
    to_ms,
};

example_arch_and_timer() -> int {
    spec = target_x86_64_linux();
    prof: ArchProfile = arch_profile(spec);
    root = fs_root_grant("/srv/app", false);
    plan_ok = fs_open_plan(spec, root, "config/settings.toml", false) is FsOpenPlan;
    ct_ok = cs_whitelisted(spec.isa, "cmov");

    t0 = timer_start(spec, instant_ns(1_000_000));
    (d1, t1) = timer_sample(t0, instant_ns(3_500_000));
    (lap, t2) = timer_lap(t1, instant_ns(6_500_000));
    if plan_ok && ct_ok && timer_avoids_wall_clock(t2) && prof.vm_granule > 0 {
        to_ms(d1) + to_ms(lap)
    } else {
        -1
    }
}
```

### 1.2 Deterministic Event Loop & Bounded SPSC Channel (`src.sys.event_loop.facade`)

Create a deterministic `EventLoop`, attach a source, ingest and pop an event in strict `(at_ms, seq)`
chronological order, and transfer an item through a bounded SPSC `Channel`:

```zed
import src.sys.event_loop.channel.{Channel, ChannelItem};
import src.sys.event_loop.facade.{
    chan_attach_reader,
    chan_attach_writer,
    chan_recv,
    chan_send,
    default_queue_bounds,
    el_attach,
    el_default_loop,
    el_default_spsc_channel,
    el_ingest,
    el_next_event,
};
import src.sys.event_loop.heap.{EventRecord};
import src.sys.event_loop.reactor.{EventLoop};
import src.sys.event_loop.types.{SourceSpec};

example_event_loop_and_channel() -> int {
    lp_res = el_default_loop(100, 42);
    loop_ok = if lp_res is EventLoop {
        spec = SourceSpec(
            tag: "ingest",
            kind: #socket,
            priority: 0,
            wait: #registered(trigger: #level),
            keep_alive: #none,
            on_close: #removePort,
            liveness: #availability,
            queue: default_queue_bounds(#block),
        );
        match el_attach(lp_res, spec) {
            (lp1, sid) -> match el_ingest(lp1, sid, 77, 128, 105) {
                (lp2, out) -> if out is #ok {
                    (_, ev_res) = el_next_event(lp2);
                    if ev_res is EventRecord then ev_res.payload_id else -1
                } else {
                    -2
                },
                _ -> -3,
            },
            _ -> -4,
        }
    } else {
        -5
    };

    ch_res = el_default_spsc_channel(100);
    chan_ok = if ch_res is Channel {
        c1 = chan_attach_reader(chan_attach_writer(ch_res));
        (c2, send_res) = chan_send(c1, ChannelItem(value_id: 99, bytes: 64, sent_at_ms: 100), 100);
        if send_res is #ok {
            (_, recv_res) = chan_recv(c2, 0);
            match recv_res {
                #item(item, _) -> item.value_id,
                _ -> -2,
            }
        } else {
            -3
        }
    } else {
        -1
    };
    loop_ok + chan_ok
}
```

### 1.3 EOP Schedules, Resilience State Machines & Service Wiring (`src.sys.eop`)

Compose a capped exponential retry schedule, guard calls with a `RateLimiter` and `CircuitBreaker`,
coalesce concurrent fetches with `SingleflightCache`, and topologically resolve a `WireGraph`:

```zed
import src.sys.eop.{
    WirePlan,
    cb_allow,
    cb_record_failure,
    eop_default_cache,
    eop_default_circuit_breaker,
    eop_default_retry_schedule,
    rate_limiter_new,
    rate_limiter_try_acquire,
    sched_collect_delays,
    sf_cache_acquire,
    sf_cache_complete,
    wire_add_layer,
    wire_graph_new,
    wire_layer,
    wire_resolve,
};

example_eop_resilience() -> int {
    sched = eop_default_retry_schedule(50, 1_000, 3);
    delays = sched_collect_delays(sched, 10);

    rl0 = rate_limiter_new(4, 2, 0);
    (_, rl_dec) = rate_limiter_try_acquire(rl0, 0, 1);

    cb0 = eop_default_circuit_breaker(2, 500);
    cb1 = cb_record_failure(cb_record_failure(cb0, 100), 110);
    (_, cb_dec) = cb_allow(cb1, 200);

    sc0 = eop_default_cache(16, 1_000);
    (sc1, acq1) = sf_cache_acquire(sc0, 42, 1, 10);
    (sc2, acq2) = sf_cache_acquire(sc1, 42, 2, 10);
    (_, waiters) = sf_cache_complete(sc2, 42, 9001, 10, 1_000);

    g0 = wire_add_layer(wire_graph_new(), wire_layer("db", "DbPort", []));
    g1 = wire_add_layer(g0, wire_layer("svc", "UserSvc", ["DbPort"]));
    w_res = wire_resolve(g1);
    wired_len = if w_res is WirePlan then w_res.order.len else 0;

    rl_ok = if rl_dec is #allowed then 1 else 0;
    cb_open = if cb_dec is #circuitOpen then 1 else 0;
    sf_ok = if (acq1 is #fetchLeader) && (acq2 is #coalesced) then 1 else 0;
    delays.len + rl_ok + cb_open + sf_ok + waiters.len + wired_len
}
```

### 1.4 Capability-Safe `VirtualFs`, `AtomicStage` & Hermetic `ProcSpec` (`src.sys.fs`, `src.sys.proc`)

Normalize paths with `#pathTraversal` rejection, commit BLAKE3-checked writes atomically on a
capability-scoped `VirtualFs`, and validate/run a hermetic `ProcSpec` against `ProcCap`:

```zed
import src.sys.fs.{
    VirtualFs,
    fs_cap_from_strings,
    stage_commit,
    stage_new,
    stage_write,
    vfs_file_digest,
    vfs_new,
    vfs_read,
};
import src.sys.proc.{
    EnvVar,
    ProcOutput,
    env_filter_apply,
    env_filter_hermetic,
    env_filter_set,
    mock_proc_new,
    mock_proc_register,
    mock_proc_run,
    proc_cap_allow_program,
    proc_cap_new,
    proc_output_ok,
    proc_spec_new,
};

example_fs_and_proc() -> bool {
    cap = fs_cap_from_strings(["/app/data"], false);
    vfs0 = vfs_new(cap);
    path = [47, 97, 112, 112, 47, 100, 97, 116, 97, 47, 107]; // "/app/data/k"
    st = stage_write(stage_new(), path, [111, 107]);
    c_res = stage_commit(st, vfs0);
    fs_ok = if c_res is VirtualFs {
        rd = vfs_read(c_res, path);
        dg = vfs_file_digest(c_res, path);
        (rd is [int]) && !(dg is #notFound)
    } else {
        false
    };

    ef = env_filter_set(env_filter_hermetic(), "APP_MODE", "test");
    clean_env = env_filter_apply(ef, [EnvVar(key: "SECRET", val: "leak")]);
    pcap = proc_cap_allow_program(proc_cap_new(5_000, false), "/usr/bin/echo");
    pspec = proc_spec_new("/usr/bin/echo", ["hello"], "/app") with { env = clean_env };
    runner = mock_proc_register(
        mock_proc_new(),
        "/usr/bin/echo",
        ProcOutput(exit_code: 0, stdout: [104, 105], stderr: []),
    );
    out_res = mock_proc_run(runner, pcap, pspec);
    proc_ok = if out_res is ProcOutput then proc_output_ok(out_res) else false;
    fs_ok && proc_ok
}
```

### 1.5 CLI Parser, Flat Cache, FFI Handle Table, QSBR Epochs & `EINTR`-Safe Deadlines

```zed
import src.sys.cache.{flat_cache_get_o1, flat_cache_insert, flat_cache_new};
import src.sys.cli.{CommandSpec, FlagSpec, ParsedCli, cli_has_flag, parse_cli};
import src.sys.ffi_handle_kit.{AllocResult, ht_alloc, ht_free, ht_lookup_typed, ht_new};
import src.sys.qsbr_epoch.{
    qsbr_advance_wave,
    qsbr_drain_quantum,
    qsbr_grace_barrier,
    qsbr_new,
    qsbr_retire,
    qsbr_worker_enter,
    qsbr_worker_quiesce,
};
import src.sys.signal_deadline.deadline.{clock_new, deadline_after, dur_ms, wait_retry_eintr};

example_sys_utilities() -> bool {
    // 1. Pure CLI parsing
    cmd = CommandSpec(
        name: "tool",
        summary: "Demo",
        flags: [FlagSpec(long_name: "verbose", short_name: "v", kind: #boolFlag, help: "Verbose")],
        subcommands: ["run"],
    );
    p_res = parse_cli(cmd, ["run", "-v", "input.zed"]);
    cli_ok = if p_res is ParsedCli {
        p_res.command == "run" && cli_has_flag(p_res, "verbose")
    } else {
        false
    };

    // 2. O(1) FlatCache lookup
    fc = flat_cache_insert(flat_cache_new(16), 11, 22, 42);
    cache_ok = flat_cache_get_o1(fc, 11, 22) == 42;

    // 3. ABA-safe generation-tagged HandleTable
    a_res = ht_alloc(ht_new(8), 123, 7);
    ht_ok = if a_res is AllocResult {
        lv = ht_lookup_typed(a_res.table, a_res.handle, 7);
        (if lv is int then lv == 123 else false) && ht_free(a_res.table, a_res.handle).ok
    } else {
        false
    };

    // 4. Wave-scoped QSBR reclamation
    d0 = qsbr_worker_enter(qsbr_new(1), 0);
    d1 = qsbr_advance_wave(qsbr_retire(d0, 1, 64));
    d2 = qsbr_grace_barrier(qsbr_worker_quiesce(d1, 0));
    qsbr_ok = qsbr_drain_quantum(d2, 4).drained_count == 1;

    // 5. EINTR-safe absolute monotonic deadline
    clk = clock_new(1_000_000);
    dl = deadline_after(clk, dur_ms(10));
    wr = wait_retry_eintr(clk, dl, [#eintr(dur_ms(3)), #ready(1)]);
    dl_ok = wr.eintr_retries == 1 && (match wr.status { #ready(1) -> true, _ -> false });

    cli_ok && cache_ok && ht_ok && qsbr_ok && dl_ok
}
```

---

## 2. Public API Reference

### 2.1 OS & ISA Substrate (`src.sys.arch`)

Re-exports `src.sys.arch.spec`, `src.sys.arch.os`, `src.sys.arch.os.contract`, `src.sys.arch.os.text16`,
`src.sys.arch.isa`, and `src.sys.arch.isa.contract`.

| Type / Function | Signature / Purpose |
|---|---|
| `OsKind` / `IsaKind` / `AbiKind` / `BinFormat` / `SimdTier` | Target axes: `#linux \| #macos \| #windows \| #wasi`; `#x86_64 \| #aarch64 \| #wasm32`; ABIs, binary formats, SIMD tiers |
| `TargetSpec` / `BuildEnv` | Immutable host-independent target descriptor and hermetic build knob record |
| `target_{x86_64,aarch64}_{linux,macos,windows}()`, `target_wasm32_wasi()`, `target_all()` | Constructors for all 7 canonical release targets |
| `target_from_triple(triple)` / `target_with_tier(t, tier)` / `target_single_core(t)` | Parse target triple, specialize SIMD tier, or enable single-core serial mode |
| `target_is_valid(t)` / `target_is_posix(t)` / `target_is_serial(t)` | Target validation and axis predicates |
| `build_env_new(target)` / `build_env_is_hermetic(env)` / `build_env_key(env)` | Hermetic `BuildEnv` construction, validation, and canonical cache key |
| `vm_alloc_plan(spec, bytes, guard_pages, jit)` / `vm_protect_plan(spec, plan, to)` / `vm_native_prot(os, p)` | Virtual memory allocation, `PROT_NONE` guard pages, and W^X JIT transition plans |
| `fs_root_grant(root_path, writable)` / `fs_root_deny()` / `fs_open_plan(spec, root, rel, want_dir)` / `fs_map_error(...)` | Confined OS filesystem open plans (`openat2`, `O_NOFOLLOW_ANY`, `NtCreateFile`, WASI `path_open`) |
| `proc_spawn_plan(spec, req)` / `proc_exit_plan(spec, code)` | OS process spawn & sandbox plans (`clone3`+Landlock/seccomp, `posix_spawn`+Seatbelt, `CreateProcessW`+Job/AppContainer, WASI fail-closed) |
| `net_poller_plan(spec, completion, max_events)` / `net_register_ops(os, interest)` / `net_decode_ready(os, filter, raw)` | OS network poller plans (`#epoll`, `#ioUring`, `#kqueue`, `#wsaPoll`, `#iocp`, `#pollOneoff`) |
| `time_clock_plan(spec, kind)` / `time_timer_plan(spec)` / `time_realtime_ns(os, hi, lo)` / `time_entropy_plan(spec, bytes)` / `time_thread_plan(spec)` | OS clock, `#monoTimerFast` timer, entropy, and threading/serial-scheduler plans |
| `console_plan(spec, stream, is_tty)` / `console_encode(os, is_tty, text)` / `args_decode(os, raw)` / `env_decode(os, raw)` | Console encoding and `argv`/`envp` decoding (plus UTF-16 helpers `str_to_utf16`, `utf16_to_str`, `utf16_to_le_bytes`, `le_bytes_to_utf16`) |
| `pmu_open_plan(spec, grant)` / `pmu_read_count(os, sample)` / `pmu_metric(spec, grant)` / `rt_heap_{new,alloc,free,live_bytes}` | OS hardware counter plans (`perf_event_open`, Apple `kpc`, Windows ETW PMC, WASI RT heap fallback) |
| `cs_whitelisted(isa, mnemonic)` / `cs_check(isa, instrs)` / `cs_prologue(spec)` / `cs_epilogue(spec)` / `cs_wipe_seq(spec, stack_bytes)` | ISA constant-time instruction auditor (`DOIT` on x86-64, `FEAT_DIT` on AArch64, branchless Wasm32) |
| `simd_tiers(isa)` / `simd_tier_info(isa, tier)` / `simd_select(isa, host_mask, candidates)` / `simd_target_info(spec)` | ISA SIMD tier registry and host feature-mask selection |
| `rc_mode(spec)` / `rc_plan(spec)` / `probe_plan(spec, frame_bytes)` | Atomic vs. plain Perceus RC lowering plans and 4 KiB stack-probe sequences |
| `arch_profile(t)` / `arch_profile_with(t, vm_bytes, root, rel, completion)` | End-to-end `ArchProfile` summary across all OS and ISA subsystems |

### 2.2 Monotonic Timer (`src.sys.timer`)

| Type / Function | Signature / Purpose |
|---|---|
| `InstantNs`, `DurationNs`, `Timer`, `TimerError` | Value-threaded nanosecond instant/duration wrappers, timer state, and `#nonMonotonic \| #invalidFrequency \| #negativeTicks` |
| `timer_plan(spec)` / `timer_avoids_wall_clock(t)` | Resolves `#monoTimerFast` `TimerPlan` for `spec` and verifies wall-clock avoidance |
| `instant_ns(ns)` / `instant_from_raw(raw_ns)` / `clamp_monotonic(prev, observed)` | Construct monotonic instants and clamp non-monotonic raw readings |
| `duration_ns(ns)` / `duration_from_{us,ms,secs}(...)` / `duration_add(a, b)` / `to_{us,ms,secs_f64}(d)` | Exact integer nanosecond duration construction and unit conversions |
| `checked_sub(later, earlier)` / `saturating_sub(later, earlier)` | Fail-closed (`#nonMonotonic`) or saturating instant subtraction |
| `qpc_scale_ns(ticks, freq)` / `qpc_scale_checked(ticks, freq)` / `mach_scale_ns(ticks, numer, denom)` | Overflow-safe 128-bit Windows QPC and macOS Mach tick-to-nanosecond scaling |
| `timer_start(spec, start)` / `elapsed_ns(t, raw_now)` / `timer_sample(t, raw_now)` / `timer_lap(t, raw_now)` / `timer_reset(t, new_start)` | Zero-alloc value-threaded timer sampling (`(DurationNs, Timer)`) and QPC/Mach variants (`timer_sample_qpc`, `timer_sample_mach`) |

### 2.3 Deterministic Event Loop, Channels & Loop Groups (`src.sys.event_loop.facade`)

| Category | Key Types & Functions |
|---|---|
| **Config & Validation** | `LoopConfig`, `LoopBounds`, `QueueBounds`, `SourceSpec`, `WaitMode`, `SourceKind`, `DispatchMode`, `OverflowPolicy`, `LoopCmd`, `EventLoopError`; `default_{loop_config,loop_bounds,queue_bounds}`, `validate_{source_spec,wait_mode,keep_alive,reopen_policy,queue_bounds,loop_bounds}` |
| **Chrono Heap & Backpressure** | `ChronoHeap`, `EventRecord`, `ArrivalStamp`, `SourceQueue`, `EnqueueOutcome`; `heap_{new,len,push,pop,drain_all}`, `stamp_lt`, `sq_{new,push,pop}`, `hysteresis_next_armed` |
| **Supervision & Backoff** | `KeepAlivePolicy`, `ReopenPolicy`, `BackoffPolicy`, `JitterKind`, `ClosePolicy`, `PortState`, `LivenessEvent`; `compute_backoff_delay`, `backoff_exp_base_o1` |
| **EventLoop Reactor** | `EventLoop`, `BatchArrival`, `ReplayEntry`; `el_new`, `el_default_loop`, `el_attach`, `el_detach`, `el_ingest`, `el_ingest_batch`, `el_next_event`, `el_notify_close`, `el_advance_time`, `el_dispatch_{begin,complete}`, `el_apply_cmds` |
| **Bounded Channels** | `Channel`, `BiChannel`, `ChannelPolicy`, `ChannelTopology` (`#spsc \| #mpsc \| #broadcast`), `ChannelState`, `ChannelItem`, `SendOutcome`, `RecvOutcome`; `chan_{new,len,clone_writer,attach_writer,attach_reader,check_timeout,send,recv,close_writer,abort_writer,close_reader}`, `bichan_{new,attach_a,attach_b,send_a_to_b,recv_b,send_b_to_a,recv_a,close_a_write,close_b_write,close_both}`, `el_default_{spsc_channel,bichannel,source_queue}` |
| **Structured LoopGroup** | `LoopGroup`, `LoopNodeSpec`, `ChannelEdge`, `GroupExitPolicy`, `RestartPolicy`, `HandoverPolicy`, `TopologyCert`; `lg_new`, `el_default_group`, `lg_add_loop`, `lg_add_edge`, `lg_verify_topology` (`O(V + E)` Kosaraju SCC cycle-deadlock check), `lg_on_loop_crash`, `lg_tick_restarts` |

### 2.4 Effect-Oriented Programming SDK (`src.sys.eop`)

| Category | Key Types & Functions |
|---|---|
| **Schedules** (`eop.schedule`) | `Schedule`, `SchedKind`, `SchedStep` (`#continue(delay_ms, next) \| #stop`); `sched_{once,forever,recurs,spaced,exponential,jittered,and_then,both,intersect,either,union,while_output,while_elapsed,step,step_while,collect_delays,exp_delay_o1,node_count}`, `eop_default_retry_schedule` |
| **Workflows** (`eop.workflow`) | `EopError`, `WorkflowThunk`, `AttemptThunk`, `EffectContract` (`#pureRead \| #idempotentWrite \| #nonIdempotentWrite`), `WorkflowRun`, `TimedResult`, `CollectOutcome`; `contract_allows_retry`, `retry_with`, `retry_with_contract`, `retry_attempts`, `repeat_with`, `repeat_attempts`, `timeout_check`, `timed`, `or_else`, `or_else_fail`, `tap_error`, `tap_error_observe`, `collect_all_successes`, `ffi_attempt` |
| **Resilience** (`eop.resilience`) | `RateLimiter` / `RateLimitDecision` (`rate_limiter_{new,available,can_acquire_o1,try_acquire}`), `Bulkhead` / `BulkheadDecision` (`bulkhead_{new,can_admit_o1,acquire,release}`), `CircuitBreaker` / `BreakerState` / `BreakerDecision` (`circuit_breaker_{new,with_window}`, `cb_{state,failure_rate_pct,can_allow_o1,allow,record_success,record_failure}`, `eop_default_circuit_breaker`) |
| **Singleflight Cache** (`eop.cache`) | `SingleflightCache`, `CacheAcquire` (`#hit \| #fetchLeader \| #coalesced`); `sf_cache_{new,peek_o1,put,acquire,complete,fail_flight,in_flight,waiter_count,get_or_load}`, `eop_default_cache` |
| **Wiring & Config** (`eop.wire`) | `WireGraph`, `LayerSpec`, `WirePlan`, `WireError`, `ConfigFieldSpec`, `ConfigFieldKind`, `ConfigValue`, `ConfigError`, `BoundConfig`; `wire_{layer,graph_new,add_layer,resolve,render_tree}`, `cfg_field`, `parse_config_{env,lines}`, `bind_config`, `cfg_get_{str,int,bool}` |
| **Virtual Clock & Aspects** (`eop.virtual_clock`) | `TestClock`, `TimerEntry`, `HangCheck`, `TestRandom`, `TestAspect`, `TestRunConfig`, `TestAspectOutcome`; `test_clock_{new,now,pending,peek_next_ms,schedule_at,schedule_after,adjust,add_waiter,release_waiter,detect_hang,hostile_backwards}`, `test_random_{new,const,next_int,next_range,split}`, `test_aspect_{defaults,apply,run}`, `test_aspects_compose`, `eop_default_test_clock` |

### 2.5 Caches (`src.sys.cache`) & CLI (`src.sys.cli`)

| Module | Key Types & Functions |
|---|---|
| `src.sys.cache` | `FlatCache`: `flat_cache_{new,get_o1,get_digest,insert,delete}`, `cache_digest_key_{lo,hi}`. `LruCache`: `lru_cache_{new,evict_to_budget,put,touch}`. `RcCache`: `rc_cache_{new,insert,retain,release,sweep_zero}`. |
| `src.sys.cli` | `FlagKind` (`#boolFlag \| #valueFlag \| #multiFlag`), `FlagSpec`, `CommandSpec`, `ParsedCli`, `CliError` (`#unknownFlag \| #missingValue \| #unexpectedValue \| #unknownCommand`); `parse_cli(spec, argv)`, `cli_has_flag`, `cli_get_value`, `cli_get_multi`, `split_flag_eq_u8`, `suggest_flag_u8`, `render_usage`. |

### 2.6 Capability-Safe Filesystem (`src.sys.fs`), Process (`src.sys.proc`) & PMU (`src.sys.pmu`)

| Module | Capability | Key Types & Functions |
|---|---|---|
| `src.sys.fs` | `grants: fs` | `FsError`, `OsFsError`, `FsCap`, `VirtualFs`, `StageOp`, `AtomicStage`, `OsFsStageReport`; lexical path ops (`normalize_path_u8`, `path_join_u8`, `path_parent_u8`, `path_extension_u8`, `path_is_under_u8`), capability checks (`fs_cap_{new,from_strings,can_read,can_write}`), `vfs_{new,exists,read,write,delete,file_digest}`, `stage_{new,len,write,write_checked,delete,commit}`, OS port ops (`os_fs_{validate_path,read,write,exists,read_dir,file_digest,stage_write_verify}`). |
| `src.sys.proc` | `grants: proc, env` | `EnvVar`, `EnvFilter`, `ProcSpec`, `ProcCap`, `ProcError`, `ProcOutput`, `MockProcRunner`, `OsProcError`, `OsProcResult`, `OsProcAudit`; `exit_{ok,err,usage}`, `env_filter_{hermetic,allow,set,apply}`, `env_lookup`, `proc_spec_new`, `proc_cap_{deny_all,new,allow_program,validate}`, `mock_proc_{new,register,run}`, `os_proc_{run,run_hermetic,audit_allowlist}`. |
| `src.sys.pmu` | `grants: pmu` | `PmuError`, `PmuCap`, `PmuSample`, `PmuHandle`, `PmuPort`, `ScalingClass` (`#o1 \| #ologn \| #linear \| #nlogn`), `BytesPolicy` (`#expectZero \| #mustAllocate \| #anyBytes`), `BenchVerdict`, `ScalingInput`; `pmu_cap_{deny_all,grant,with_scope,allowed}`, `pmu_port_{new,with_samples,record_heap,open,start,stop_read,close,heap_alloc_bytes,heap_live_objects}`, `pmu_validate_sample`, `bench_eval_{scaling,samples}`, `bench_verdict_{passed,code,name}`, `format_bench_verdict_json`. |

### 2.7 Parallelism (`src.sys.parallel`), QSBR (`src.sys.qsbr_epoch`), FFI Handles (`src.sys.ffi_handle_kit`) & Signal/Deadline (`src.sys.signal_deadline`)

| Module | Key Types & Functions |
|---|---|
| `src.sys.parallel` | `ForkMode` (`#inline \| #guarded(threshold) \| #always`), `ChunkSpan`, `WorkBudget`, `BudgetError`, `WorkQueue`, `DagWaves`; `choose_fork_mode`, `partition_chunks`, `budget_{new,charge,remaining_work,remaining_mem}`, `wq_{len,is_empty,push,pop}`, `schedule_dag_waves`, `reduce_tree_{add,max,f64_add}`, `par_{and,or,all_pair,any_pair,all_guarded,any_guarded,all_quad,any_quad,all_slice,any_slice,chunk_reduce_add}`. |
| `src.sys.qsbr_epoch` | `WorkerStatus`, `EpochQuiesce`, `RetiredBlock`, `RetireQueue`, `QsbrDomain`, `DrainStats`, `DrainResult`; `qsbr_{new,min_active_epoch,can_reclaim,worker_epoch,worker_status,active_worker_count,worker_enter,worker_quiesce,worker_park,advance_wave,grace_barrier,retire,drain_quantum,drain_quantum_ids,try_advance_and_drain}`. *(The TLA+ BFS model `qsbr_epoch_tla.zed` moved to `ZedPL/libzed-framework/src/tla_model/`.)* |
| `src.sys.ffi_handle_kit` | `HandleErr`, `HandleSlot`, `HandleTable`, `AllocResult`, `FreeResult`, `LookupResult`; `ht_{new,next_gen,pack,slot,gen,live_count,capacity,stale_rejects,alloc,lookup,lookup_typed,update,free,verify_invariants}`. |
| `src.sys.signal_deadline.deadline` | `MonotonicClock`, `Deadline`, `WaitStepOutcome`, `WaitStatus`, `WaitResult`; `sat_{add,sub,mul}_ns`, `dur_{ns,us,ms,s}`, `ns_to_seconds`, `seconds_to_ns`, `ms_to_ns_unit`, `us_to_ns_unit`, `clock_{new,now_ns,advance}`, `deadline_{after,remaining_o1,remaining_ns,is_expired}`, `wait_retry_eintr`, `wait_naive_relative_reset`. |
| `src.sys.signal_deadline.signal_port` | `SignalKind`, `SignalDisposition`, `SignalTraceKind`, `SignalTraceEvent`, `SignalScopeGuard`, `MockSignalPort`; `signal_{index,bit,port_new,disposition,is_blocked,pending_count,trace_len,block,unblock,raise,install_scoped,restore_scoped,poll_next,drain_unblocked}`. |

---

## 3. Submodule & Contents Map (`src/sys/`)

Complete inventory of all `123` `.zed` files under `src/sys/`:

### 3.1 OS & ISA Substrate (`src/sys/arch.zed` & `src/sys/arch/` — 49 files)

| File | Role |
|---|---|
| `src/sys/arch.zed` | Public two-axis OS & ISA substrate facade and `ArchProfile` summary |
| `src/sys/arch/spec.zed` | Stratum-`S0` `TargetSpec`, `BuildEnv`, and all 7 canonical release constructors |
| `src/sys/arch/os.zed` | Stratum-`S0` `match spec.os` dispatcher over Linux, macOS, Windows, and WASI adapters |
| `src/sys/arch/os/contract.zed` | Uniform capability-gated OS substrate plan records and error unions |
| `src/sys/arch/os/path.zed` | Portable relative-path component grammar shared by all four OS filesystem adapters |
| `src/sys/arch/os/posix.zed` | Shared POSIX program-resolution and NUL-safety helpers for Linux and macOS |
| `src/sys/arch/os/text16.zed` | Strict UTF-8 <-> UTF-16 / UTF-16LE transcoding for Windows console, args, and paths |
| `src/sys/arch/os/linux/{console_args,fs,net,pmu,proc,time_sync,vm}.zed` | 7 Linux OS adapters (`openat2`, `epoll`/`io_uring`, `perf_event_open`, `clone3`+Landlock/seccomp, vDSO clocks/futex, `mmap` W^X) |
| `src/sys/arch/os/macos/{console_args,fs,net,pmu,proc,time_sync,vm}.zed` | 7 macOS OS adapters (`O_NOFOLLOW_ANY`+`F_GETPATH`, `kqueue`, Apple `kpc`, `posix_spawn`+Seatbelt, `CLOCK_UPTIME_RAW`, `MAP_JIT`) |
| `src/sys/arch/os/wasi/{console_args,fs,net,pmu,proc,time_sync,vm}.zed` | 7 WASI OS adapters (`path_open`, `poll_oneoff`, RT heap fallback, fail-closed `proc_exit`, `SerialScheduler`, linear memory `memory.grow`) |
| `src/sys/arch/os/windows/{console_args,fs,net,pmu,proc,time_sync,vm}.zed` | 7 Windows OS adapters (`WriteConsoleW`/`GetCommandLineW`, `NtCreateFile`, `WSAPoll`/IOCP, ETW PMC, `CreateProcessW`, QPC/`BCryptGenRandom`, `VirtualAlloc`) |
| `src/sys/arch/isa.zed` | Stratum-`S0` `match spec.isa` dispatcher over x86-64, AArch64, and Wasm32 adapters |
| `src/sys/arch/isa/contract.zed` | Uniform ISA contract (`CsInstr`/`CsVerdict`, `SimdTierInfo`, `RcOpPlan`, `ProbePlan`) |
| `src/sys/arch/isa/x86_64/{atomics,cryptosafe,simd,stack_probe}.zed` | 4 x86-64 ISA adapters (`lock xadd`/`pause`, Intel DOIT + `cmovcc`, SSE2..AVX-512 `v4+`, 4 KiB `zed_rt_stack_enter`/`__chkstk`) |
| `src/sys/arch/isa/aarch64/{atomics,cryptosafe,simd,stack_probe}.zed` | 4 AArch64 ISA adapters (FEAT_LSE / `ldxr`+`stxr`, Arm FEAT_DIT + `csel`, NEON/crypto/SVE2, 4 KiB `str xzr, [sp]`) |
| `src/sys/arch/isa/wasm32/{atomics,cryptosafe,simd,stack_probe}.zed` | 4 Wasm32 ISA adapters (plain `i32.load`/`store` RC, branchless masking, MVP/`simd128`, `$__stack_limit` shadow-stack probe) |

### 3.2 Event Loop (`src/sys/event_loop/` — 16 files)

| File | Role |
|---|---|
| `src/sys/event_loop/facade.zed` | Public facade re-exporting all reactor, backpressure, supervision, channel, and loop-group APIs |
| `src/sys/event_loop/types.zed` | Normative domain types, policies, `LoopCmd`, `EventLoopError`, and static validators |
| `src/sys/event_loop/heap.zed` | Strict chronological `(at_ms, seq)` `O(log S)` binary min-heap (`ChronoHeap`) |
| `src/sys/event_loop/backpressure.zed` | Per-source bounded ring `SourceQueue` and two-tier hysteresis `GlobalPressure` controller |
| `src/sys/event_loop/supervision.zed` | Keep-alive FSM, reopen/backoff scheduling with `SplitMix64` jitter, and `ReopenFrequencyCap` |
| `src/sys/event_loop/reactor.zed` | Unified multi-port/stream `EventLoop` reactor core and dispatch modes |
| `src/sys/event_loop/reactor_ops.zed` | Low-level reactor record builders, pressure-delta, and slot-init helpers |
| `src/sys/event_loop/reactor_lifecycle.zed` | Lifecycle supervision, virtual-time progression, and atomic `LoopCmd` execution |
| `src/sys/event_loop/channel.zed` | Bounded typed `Channel` (`#spsc`/`#mpsc`/`#broadcast`) with 6-state endpoint lifecycle FSM |
| `src/sys/event_loop/channel_ops.zed` | Low-level Perceus `RC = 1` ring-cursor and index helpers for channels |
| `src/sys/event_loop/bichannel.zed` | Bidirectional duplex `BiChannel` composed of two bounded `Channel` rings |
| `src/sys/event_loop/loop_group.zed` | Structured multi-loop `LoopGroup`, `#keepChannels` restart handover, and cycle-deadlock checks |
| `src/sys/event_loop/loop_group_topo.zed` | Iterative `O(V + E)` Kosaraju SCC topology verifier for `LoopGroup` |
| `src/sys/event_loop/reactor_test.zed` | Standalone executable unit & negative-control test driver for `EventLoop` |
| `src/sys/event_loop/channel_group_test.zed` | Standalone executable lifecycle, handover, and deadlock test driver for `Channel`/`LoopGroup` |
| `src/sys/event_loop/bench_pmu.zed` | Hardware-PMU `1x -> 8x` scaling benchmark & 4-way parity driver for `event_loop` |

### 3.3 EOP SDK (`src/sys/eop.zed` & `src/sys/eop/` — 9 files)

| File | Role |
|---|---|
| `src/sys/eop.zed` | Public EOP facade re-exporting all six submodules plus default constructors |
| `src/sys/eop/schedule.zed` | Composable deterministic retry/repeat `Schedule` algebra |
| `src/sys/eop/workflow.zed` | Deferred `WorkflowThunk`/`AttemptThunk` combinators (`retry_with`, `repeat_with`, `timed`, `or_else`, `collect_all_successes`) |
| `src/sys/eop/resilience.zed` | Shareable `RateLimiter`, `Bulkhead`, and sliding-window `CircuitBreaker` state machines |
| `src/sys/eop/cache.zed` | Singleflight / thundering-herd-proof bounded-LRU TTL `SingleflightCache` |
| `src/sys/eop/cache_ops.zed` | Perceus `RC = 1` open-addressed hash table, doubly-linked LRU, and singleflight slot helpers |
| `src/sys/eop/wire.zed` | `O(V + E)` acyclic `WireGraph` dependency assembler and typed `BoundConfig` binder |
| `src/sys/eop/virtual_clock.zed` | Programmable deterministic `TestClock`, `TestRandom`, and `TestAspect` runner |
| `src/sys/eop/test_clock.zed` | Backwards-compatible re-export facade for `src.sys.eop.virtual_clock` |

### 3.4 Core Systems, Capability-Safe I/O, Concurrency & Audits (19 files)

| File | Role |
|---|---|
| `src/sys/timer.zed` | Low-overhead `#monoTimerFast` nanosecond monotonic `Timer`, `InstantNs`, `DurationNs`, QPC/Mach scaling |
| `src/sys/cache.zed` | Public facade for `FlatCache` (`O(1)` zero-alloc lookup), `LruCache`, and `RcCache` |
| `src/sys/cache/flat_ops.zed` | Flat-array and open-addressed hash-table slot scanners for `src.sys.cache` |
| `src/sys/cache/evict_ops.zed` | Doubly-linked index-array LRU wiring and zero-refcount sweep for `src.sys.cache` |
| `src/sys/cli.zed` | Pure deterministic CLI subcommand, flag, and option parser (`parse_cli`) |
| `src/sys/cli/helpers.zed` | `--flag=value` splitting, SymSpell typo suggestions, and `--help` usage renderer |
| `src/sys/cli/validators.zed` | Declarative typed CLI flag parsers (`uint`/`pos_int`/`range`/`bool`/`enum`), positional checks, and conflict/requires validators (`PortCaps = []`) |
| `src/sys/cli/args.zed` | Declarative `@cli` runtime schema, short-flag stacking engine, conditional requirement validator (`requiredIf`), and auto-`--help` formatter (`PortCaps = []`) |
| `src/sys/cli/args_parse.zed` | Strict typed `@cli` scalar parsers (`int`, bounded `int[a..=b]`, finite `f64`, `bool`, UTF-8 `char`, Gregorian `IsoDate` `YYYY-MM-DD`, `PortCaps = []`) |
| `src/sys/fs.zed` | Capability-safe filesystem (`grants: fs`), `FsCap`, `VirtualFs`, `AtomicStage`, and OS FS entrypoints |
| `src/sys/fs/paths.zed` | Pure lexical POSIX byte-path normalization, `#pathTraversal` rejection, and prefix checks |
| `src/sys/proc.zed` | Capability-safe process specs (`grants: proc, env`), `EnvFilter`, `ProcCap`, `MockProcRunner`, OS proc |
| `src/sys/pmu.zed` | Capability-checked hardware PMU port (`grants: pmu`), heap telemetry, and `1x -> 8x` scaling verdicts |
| `src/sys/pmu/scaling.zed` | Slot array helpers, threshold constants, and exact integer-ratio scaling arithmetic |
| `src/sys/parallel.zed` | Cost-guarded `ForkMode`, `ChunkSpan`, `WorkBudget`, `WorkQueue`, balanced-tree reductions, `&&&`/`|||` |
| `src/sys/parallel/dag.zed` | Deterministic Kahn level-synchronized `O(V + E)` DAG wave scheduler |
| `src/sys/qsbr_epoch.zed` | Wave-scoped QSBR `EpochQuiesce`, intrusive `RetireQueue`, grace-period barrier, `O(1)` quantum drain |
| `src/sys/ffi_handle_kit.zed` | Generation-tagged 64-bit C-ABI `HandleTable` preventing ABA, UAF, double-free, and tag confusion |
| `src/sys/signal_deadline/deadline.zed` | `EINTR`-safe absolute `CLOCK_MONOTONIC` deadline engine (`wait_retry_eintr`) and unit conversions |
| `src/sys/signal_deadline/signal_port.zed` | Deterministic scoped `MockSignalPort` with FIFO queueing, bitmask blocking, and RAII scope guards |
| `src/sys/signal_deadline/sig_deadline_test.zed` | Unit and negative-control test helpers for `signal_deadline` |
| `src/sys/sys_audit_bench.zed` | Hardware-PMU `1x -> 8x` scaling & zero-alloc audit benchmark covering `libzed::sys` |

### 3.5 Unit & Integration Test Suites (`src/sys/tests/` — 30 files)

| File | Coverage |
|---|---|
| `src/sys/tests/arch_isa_spec_tests.zed` | `arch.spec`, `arch.isa.contract`, `arch.isa` dispatcher |
| `src/sys/tests/arch_isa_wasm_tests.zed` | All 4 `wasm32` ISA adapters |
| `src/sys/tests/arch_isa_x86_a64_tests.zed` | All 8 `x86_64` and `aarch64` ISA adapters |
| `src/sys/tests/arch_os_core_tests.zed` | `arch.os.{path,posix,text16}` shared OS helpers |
| `src/sys/tests/arch_os_facade_tests.zed` | `arch`, `arch.os`, `arch.os.contract` |
| `src/sys/tests/arch_os_linux_tests.zed` | All 7 Linux OS adapters |
| `src/sys/tests/arch_os_macos_tests.zed` | All 7 macOS OS adapters |
| `src/sys/tests/arch_os_wasi_tests.zed` | All 7 WASI OS adapters |
| `src/sys/tests/arch_os_windows_io_tests.zed` | Windows `console_args`, `fs`, and `net` adapters |
| `src/sys/tests/arch_os_windows_sys_tests.zed` | Windows `pmu`, `proc`, `time_sync`, and `vm` adapters |
| `src/sys/tests/cache_tests.zed` | `FlatCache`, `LruCache`, `RcCache`, `flat_ops`, `evict_ops` |
| `src/sys/tests/cli_tests.zed` | `cli` parser, repeated flags, `--`, SymSpell hints, usage rendering |
| `src/sys/tests/cli_validators_tests.zed` | Declarative typed CLI flag extractors, range/enum/bool parsers, and conflict/dependency constraints |
| `src/sys/tests/eop_cache_resilience_tests.zed` | `RateLimiter`, `Bulkhead`, `CircuitBreaker`, `SingleflightCache` |
| `src/sys/tests/eop_clock_sched_tests.zed` | `Schedule` combinators, `TestClock`, `TestRandom`, `TestAspect` |
| `src/sys/tests/eop_facade_tests.zed` | End-to-end `src.sys.eop` public facade integration |
| `src/sys/tests/eop_wire_workflow_tests.zed` | `Workflow` retry/repeat/timeout combinators, `WireGraph`, `BoundConfig` |
| `src/sys/tests/event_loop_bp_sup_tests.zed` | `SourceQueue`, two-tier hysteresis backpressure, keep-alive & reopen policies |
| `src/sys/tests/event_loop_channel_group_tests.zed` | `Channel`, `BiChannel`, Kosaraju SCC `loop_group_topo`, `LoopGroup` |
| `src/sys/tests/event_loop_core_tests.zed` | `event_loop` validators, kind predicates, and `ChronoHeap` |
| `src/sys/tests/event_loop_facade_bench_tests.zed` | `event_loop.facade` and `event_loop.bench_pmu` helpers |
| `src/sys/tests/event_loop_reactor_tests.zed` | `EventLoop` dispatch modes, supervision, virtual clock, atomic `LoopCmd` |
| `src/sys/tests/ffi_handle_kit_tests.zed` | Packing, generation wrap, freelist reuse, ABA/double-free/tag rejection |
| `src/sys/tests/fs_tests.zed` | Lexical paths, `#pathTraversal`, `FsCap`, `VirtualFs`, `AtomicStage` |
| `src/sys/tests/parallel_tests.zed` | `ForkMode`, `partition_chunks`, `WorkBudget`, `WorkQueue`, Kahn DAG, reductions |
| `src/sys/tests/pmu_tests.zed` | `PmuCap`, `PmuPort`, multiplexing rejection, `1x -> 8x` scaling verdicts & JSON |
| `src/sys/tests/proc_tests.zed` | Hermetic `EnvFilter`, `ProcCap` allowlists, `MockProcRunner` |
| `src/sys/tests/qsbr_tests.zed` | `QsbrDomain` wave reclamation and TLA+ BFS safety/deadlock proofs |
| `src/sys/tests/signal_deadline_tests.zed` | `EINTR`-safe monotonic deadlines and scoped `MockSignalPort` |
| `src/sys/tests/sys_audit_bench_tests.zed` | `sys_audit_bench` scaling helpers and fail-closed negative controls |
| `src/sys/tests/timer_tests.zed` | `Timer`, `InstantNs`, `DurationNs`, QPC/Mach scaling, `#monoTimerFast` dispatch |

---

## 4. Running Tests & Benchmarks

Run all commands from the `libzed` repository root:

```bash
# Type-check all 30 unit test suites under src/sys/tests/
for f in src/sys/tests/*.zed; do
    zedc check "$f"
done

# Run unit test suites (e.g., arch, timer, event_loop, eop, fs, proc, pmu, qsbr)
zedc test src/sys/tests/arch_os_facade_tests.zed
zedc test src/sys/tests/timer_tests.zed
zedc test src/sys/tests/event_loop_reactor_tests.zed
zedc test src/sys/tests/eop_facade_tests.zed
zedc test src/sys/tests/fs_tests.zed
zedc test src/sys/tests/proc_tests.zed
zedc test src/sys/tests/pmu_tests.zed
zedc test src/sys/tests/qsbr_tests.zed
zedc test src/sys/tests/ffi_handle_kit_tests.zed
zedc test src/sys/tests/signal_deadline_tests.zed

# Type-check & run standalone executable event_loop test and PMU benchmark drivers
zedc check src/sys/event_loop/reactor_test.zed
zedc run   src/sys/event_loop/reactor_test.zed
zedc check src/sys/event_loop/channel_group_test.zed
zedc run   src/sys/event_loop/channel_group_test.zed
zedc check src/sys/event_loop/bench_pmu.zed
zedc run   src/sys/event_loop/bench_pmu.zed

# Type-check & run the libzed::sys audit benchmark & negative controls
zedc check src/sys/sys_audit_bench.zed
zedc run   src/sys/sys_audit_bench.zed
```
