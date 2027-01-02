# Libzed Full-Stack Audit (`LIBZED_HELIUM_AUDIT.md`)

- **Repository Worktree:** `/home/luke/Work/libzed-helium-audit` (branch `helium/libzed-audit-20270102`)
- **Base Commit:** `1e4c19e` (`main`, ahead of `origin/main` `c65b078`)
- **Compiler Verified With:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **Model / Lane:** `gemini-4-neon:xhigh` via `gemini-fleet` Lane B1 (`pi-oauth`, 8 accounts `gemini0..gemini7`)
- **Protocol:** `/language-debugging-checklist` (Rule 0.11 equal-rigor standard library certification)

## Verification Outputs (Post-Fix)

| Check | Result | Exact Verified Output |
| --- | --- | --- |
| `zedc check src/lib.zed` | **PASS (`RC=0`)** | `ok: functions=5518 structs=430 consts=3026 blocks=55347 insts=330513 cryptosafe=141 main=false` |
| `zedc check src/lib_wasi.zed` | **PASS (`RC=0`)** | `ok: functions=5092 structs=392 consts=2797 blocks=51873 insts=309589 cryptosafe=141 main=false` |
| `tests/helium_ldc/lz_{00,02..04,06..15}_rtg_tests.zed` (`zedc test`, `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`) | **14 / 14 PASS** | All fixed-slice RTG suites pass with 0 leaks |
| `tests/helium_ldc/lz_01_rtg_tests.zed` (`zedc run`, `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`) | **10 / 10 PASS (`RC=0`)** | Includes PMU `qsbr_linear_1x_8x: ratio_x10=80` (`8.0x`) |
| `tests/helium_ldc/lz_05_rtg_tests.zed` (`src/net/`, deferred RED reproducers) | **3 RED (Expected)** | Documents deferred `src/net/` bugs (`hpack_16kib_bomb`, `dualstack_localhost_fallback`, `tls_stream_alert_strictness`) |

## Slice-by-Slice Findings Summary (16 / 16 Complete)

| Worker | Scope | Report Size | Summary |
| --- | --- | ---: | --- |
| `lz_00` | `src/sys/[a-m]*` | 24,175 B | **Total** **12** **12** **0** |
| `lz_01` | `src/sys/[n-z]*` | 21,222 B | **Total In-Scope** **11** **11** **0** |
| `lz_02` | `src/codec/[a-m]*` | 21,025 B | **Total** **12** **12** **0** |
| `lz_03` | `src/codec/[n-z]*` | 23,530 B | 11 confirmed & fixed with RTG proofs |
| `lz_04` | `src/graph/` | 19,729 B | **Total** **5** **5** **0** **1** **3** |
| `lz_05` | `src/net/` | 32,898 B | **Total** **20** **0** **20** **0** **0** |
| `lz_06` | `src/algo/` | 24,571 B | **Total** **7** **7** **0** |
| `lz_07` | `src/core/`, `src/lib.zed`, `src/lib_wasi.zed` | 22,756 B | **Total** **9** **8** **1** |
| `lz_08` | `src/vfs/` | 22,546 B | **Total** **10** **10** **0** |
| `lz_09` | `src/collections/` | 24,243 B | **Total** **9** **9** **0** |
| `lz_10` | `src/math/` | 18,105 B | **Total** **7** **7** **0** |
| `lz_11` | `src/text/`, `src/parsing/` | 24,217 B | **Total Confirmed** **8** **8** **0** |
| `lz_12` | `src/crypto/`, `src/random/` | 31,594 B | **Total** **13** **13** **0** |
| `lz_13` | `src/tensor/`, `src/linalg/` | 22,258 B | **Total** **14** **14** **0** |
| `lz_14` | `src/proto/`, `src/compress/` | 25,515 B | **Total** **16** **16** **0** |
| `lz_15` | `src/geom/`, `zed.manifest`, `tests/` | 33,625 B | **Total (in-scope)** **15** **14** **1** |

## Detailed Slice Reports


---

## Worker `lz_00` — `src/sys/[a-m]*`

### Libzed Full-Stack Audit Report — Worker `lz_00` (`src/sys/[a-m]*`)

- **Repository:** `/home/luke/Work/libzed-helium-audit` (branch `helium/libzed-audit-20270102`, base `1e4c19e`)
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **Protocol:** `language-debugging-checklist` (Rule 0.11 equal-rigor stdlib certification; Phases 2.3, 9.1(1-4,9), 10.2, 12.1)
- **Assigned Scope (READ & EDIT):** `src/sys/[a-m]*` (`arch`, `cache`, `cli`, `eop`, `event_loop`, `ffi_handle_kit`, `fs`)
- **New RTG Regression Suite:** `tests/helium_ldc/lz_00_rtg_tests.zed`

---

## 1. Coverage Summary — Exact Files Read

**In-scope production files read line-by-line: `85 / 85` (`16,736` LOC, `100%`).**

- `src/sys/arch.zed`, `src/sys/arch/spec.zed` (2)
- `src/sys/arch/isa.zed`, `src/sys/arch/isa/contract.zed`, `src/sys/arch/isa/{aarch64,wasm32,x86_64}/{atomics,cryptosafe,simd,stack_probe}.zed` (14)
- `src/sys/arch/os.zed`, `src/sys/arch/os/{contract,path,posix,text16}.zed`, `src/sys/arch/os/{linux,macos,wasi,windows}/{console_args,fs,net,pmu,proc,time_sync,vm}.zed` (33)
- `src/sys/cache.zed`, `src/sys/cache/{evict_ops,flat_ops}.zed` (3)
- `src/sys/cli.zed`, `src/sys/cli/{args,args_parse,helpers,validators}.zed` (5)
- `src/sys/eop.zed`, `src/sys/eop/{cache,cache_ops,resilience,schedule,test_clock,virtual_clock,wire,workflow}.zed` (9)
- `src/sys/event_loop/{backpressure,bench_pmu,bichannel,channel,channel_group_test,channel_ops,facade,heap,loop_group,loop_group_topo,reactor,reactor_lifecycle,reactor_ops,reactor_test,supervision,types}.zed` (16)
- `src/sys/ffi_handle_kit.zed` (1)
- `src/sys/fs.zed`, `src/sys/fs/paths.zed` (2)

Read-only cross-references inspected to trace callers/oracles (zero edits made): `zed.manifest`, `src/sys/README.md`, `src/text/log.zed`, `src/sys/proc.zed`, `src/core/hash.zed`, `src/core/ds.zed`, `src/core/ds/radix.zed`, `src/algo/graph.zed`, `src/algo/graph/csr.zed`, `src/sys/tests/{arch_isa_wasm,arch_isa_x86_a64,arch_os_core,arch_os_linux,arch_os_macos,arch_os_windows_io,arch_os_windows_sys,cli,cli_validators,event_loop_bp_sup,event_loop_channel_group,event_loop_core,event_loop_facade_bench,event_loop_reactor,ffi_handle_kit,fs}_tests.zed`, `tests/{io_sys_live,w291_sys_proc_pmu_rtg_tests,w318_sys_timer_fs_rtg_tests,w320_sys_arch_rtg_tests}.zed`.

---

## 2. Findings Summary Counts

### In-Scope (`src/sys/[a-m]*`)

| Severity | Confirmed | Fixed | Deferred |
|---|---:|---:|---:|
| **P0** | 0 | 0 | 0 |
| **P1** | 7 | 7 | 0 |
| **P2** | 5 | 5 | 0 |
| **P3** | 0 | 0 | 0 |
| **Total** | **12** | **12** | **0** |

### Out-of-Scope Sibling Findings Reported (NOT edited)
- **7** out-of-scope repo findings (in `src/sys/tests/`, `src/sys/proc.zed`, `tests/`)
- **1** `zedc 0.9.1` compiler `PortCaps` enforcement gap (`clockNow()` / `logWrite()`)

---

## 3. Confirmed In-Scope Findings (Fixed with RTG Proof)

### `LZ_00-1` — `[P1]` `[CONFIRMED]` `os_fs_stage_write_verify` bypasses `FsCap` and traversal guards on `denied_probe_path`
- **Location:** `src/sys/fs.zed:303,342` (original lines; `os_fs_eval_stage_report` and `os_fs_stage_write_verify`)
- **Root Cause:** `os_fs_stage_write_verify` validated `dir_path` and `file_path` under `cap`, but passed `denied_probe_path` directly to raw `readFile(denied_probe_path)` instead of capability-checked `os_fs_read(cap, denied_probe_path)`. Because raw `readFile` performs direct host OS reads without `FsCap` or `..` traversal rejection, probing `/etc/passwd` or `/tmp/../etc/hostname` under `cap = ["/tmp"]` silently read host files off disk and reported `denied_probe_blocked: false`. Additionally, `os_fs_eval_stage_report` only treated `#permissionDenied` as blocked, ignoring `#pathTraversal`.
- **RED Failure (before fix):**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_00_rtg_tests.zed`
  → `LZ_00-1=FAIL` (`os_fs_stage_write_verify(tmp_cap, "/tmp", ..., "/etc/passwd")` returned `denied_probe_blocked = false`; raw `readFile("/tmp/../etc/hostname")` returned `READ_OK`).
- **Fix Summary:** Replaced raw `readFile(denied_probe_path)` with `os_fs_read(cap, denied_probe_path)` in `src/sys/fs.zed`, and updated `os_fs_eval_stage_report` to treat both `#permissionDenied` and `#pathTraversal` as `"#denied"` (`denied_probe_blocked == true`) while keeping `#notFound` / `#ioError` / leaked contents as `false`.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_00_rtg_tests.zed`
  → `LZ_00-1=PASS` (`EXIT=0`, `0` leaked objects, Valgrind `0/0` at `-O0` and `-O3`).

---

### `LZ_00-2` — `[P2]` `[CONFIRMED]` `src/sys/fs.zed` omits compile-time `PortCaps = [#fs, #foreign];` declaration
- **Location:** `src/sys/fs.zed:1-10`
- **Root Cause:** Unlike `src/net/socket.zed` (`PortCaps = [#net, #foreign];`), `src/random/os_entropy.zed` (`PortCaps = [#random, #foreign];`), and `src/text/log.zed` (`PortCaps = [#stdio, #clock, #log];`), `src/sys/fs.zed` declared no `PortCaps` statement (its doc comment listed stale `PortCaps = [fs]`, omitting `#` atoms and `#foreign`), leaving the module without compile-time least-privilege capability checking.
- **RED Failure (before fix):**
  `rg -n '^PortCaps\s*=' src/sys/fs.zed` returned empty (exit 1). Negative control confirmed `zedc 0.9.1` enforces `PortCaps`: omitting `#foreign` in `PortCaps = [#fs];` rejects `@foreign("c", "s1_unlink")` with `E_PORT_CAP: unit ... does not declare capability 'foreign' in PortCaps for 'f_unlink'`, and `PortCaps = [];` rejects `readFile` with `E_PORT_CAP: ... requiring capability 'fs'`.
- **Fix Summary:** Added `PortCaps = [#fs, #foreign];` to `src/sys/fs.zed` and synchronized its module doc header.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH zedc check src/sys/fs.zed && zedc fmt --check src/sys/fs.zed`
  → `ok: functions=344 structs=16 consts=64 blocks=2375 insts=13017 cryptosafe=9 main=false` (`FMT_OK`), and `tests/w318_sys_timer_fs_rtg_tests.zed` + `tests/helium_ldc/lz_00_rtg_tests.zed` pass cleanly.

---

### `LZ_00-3` — `[P1]` `[CONFIRMED]` `ht_pack` silently truncates `slot >= 2^32` (aliasing live slot 0) and accepts `gen > maxGen`
- **Location:** `src/sys/ffi_handle_kit.zed:70,81` (`ht_pack`, `ht_new`)
- **Root Cause:** `ht_pack(slot, gen)` guarded only `slot < 0 || gen < HT_CFG[#minGen]`, then applied `bitAnd(slot, HT_CFG[#slotMask])` and `shl(gen, 32)`. Passing `slot = 4294967296` (`2^32`) with `gen = 1` silently truncated `slot` to `0`, fabricating a handle bit-identical to the live handle `ht_pack(0, 1)` (FFI handle aliasing!). Passing `gen > HT_CFG[#maxGen]` (`>= 2^30`) packed out-of-range generations exceeding the 30-bit generation field (and overflowing signed `i64` C-ABI handles for `gen >= 2^31`). `ht_new(max_cap)` also failed to cap `max_cap` at the 32-bit slot space (`HT_CFG[#slotMask] + 1`).
- **RED Failure (before fix):**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_00_rtg_tests.zed`
  → `LZ_00-3=FAIL` (`ht_pack(4294967296, 1) == a.handle` and `ht_lookup(a.table, forged_slot).ok == true`!).
- **Fix Summary:** Updated `ht_pack` to fail closed with `HT_CFG[#nullHandle]` (`0`) whenever `slot < 0 || slot > HT_CFG[#slotMask] || gen < HT_CFG[#minGen] || gen > HT_CFG[#maxGen]`, and clamped `ht_new`'s `bound` to `min(max_cap, HT_CFG[#slotMask] + 1)`.
- **GREEN Verification:**
  `LZ_00-3=PASS` + `zedc test src/sys/tests/ffi_handle_kit_tests.zed` → `ok: 4/4 tests passed`.

---

### `LZ_00-4` — `[P1]` `[CONFIRMED]` Windows `proc_spawn_plan` falsely rejects valid extended-length/device drive paths (`\\?\C:\...`, `\\.\C:\...`)
- **Location:** `src/sys/arch/os/windows/proc.zed:161` (`win_has_ads_colon`)
- **Root Cause:** `win_has_ads_colon` only skipped the drive-letter colon at index `1` when `win_is_drive_rooted(prog)` matched (`X:\...`). Valid Windows extended-length paths (`\\?\C:\bin\tool.exe`, produced by `win_extended_path` in `src/sys/arch/os/windows/fs.zed`) and device-namespace drive paths (`\\.\C:\bin\tool.exe`) passed `win_is_absolute`, then had their drive colon at index `5` flagged as an NTFS Alternate Data Stream (`#badName`).
- **RED Failure (before fix):**
  `LZ_00-4=FAIL` (`win_proc.proc_spawn_plan(target_x86_64_windows(), ... "\\\\?\\C:\\bin\\tool.exe")` returned `#badName`).
- **Fix Summary:** Added `win_is_ext_drive_rooted` checking `\\?\X:\`, `\\?\X:/`, `\\.\X:\`, `\\.\X:/` (`byte_len >= 7`, ASCII alpha at index 4, `:` at index 5, `\` or `/` at index 6) and started ADS colon scanning at index `6` for such paths while still rejecting ADS suffixes (`\\?\C:\bin\evil.bat::$DATA`), drive-relative (`\\?\C:rel.exe`), and UNC ADS (`\\?\UNC\srv\sh\a:b`).
- **GREEN Verification:**
  `LZ_00-4=PASS` + `zedc test src/sys/tests/arch_os_windows_sys_tests.zed` → `ok: 3/3 tests passed`.

---

### `LZ_00-5` — `[P2]` `[CONFIRMED]` `win_native_to_unix_path` corrupts lowercase/mixed-case extended UNC prefixes (`\\?\unc\...`)
- **Location:** `src/sys/arch/os/windows/fs.zed:184` (`win_native_to_unix_path`)
- **Root Cause:** `win_native_to_unix_path` checked for literal uppercase `[85, 78, 67]` (`"UNC"`). Lowercase or mixed-case Windows extended UNC paths (`\\?\unc\srv\sh\f`, `\\.\Unc\srv\sh\f`) missed `is_ext_unc`, had `\\?\` stripped, and were corrupted into relative paths `"unc/srv/sh/f"` instead of `"//srv/sh/f"`.
- **RED Failure (before fix):**
  `LZ_00-5=FAIL` (`win_native_to_unix_path("\\\\?\\unc\\srv\\sh\\f")` returned `"unc/srv/sh/f"`).
- **Fix Summary:** Matched the `UNC/` segment after `//?/` or `//./` case-insensitively via `ascii_to_lower`.
- **GREEN Verification:**
  `LZ_00-5=PASS` + `zedc test src/sys/tests/arch_os_windows_io_tests.zed` → `ok: 4/4 tests passed`.

---

### `LZ_00-6` — `[P2]` `[CONFIRMED]` `join_under` strips trailing backslash on bare extended/device Windows drive roots (`\\?\C:\`)
- **Location:** `src/sys/arch/os/path.zed:82` (`join_under`)
- **Root Cause:** `is_bare_root` only recognized 1-byte `"/"` and 3-byte `"X:\\"`. Calling `join_under("\\\\?\\C:\\", [], "\\")` or `join_under("\\\\.\\D:\\", [], "\\")` stripped the trailing backslash and returned `"\\\\?\\C:"` / `"\\\\.\\D:"` (a raw Windows volume device handle path instead of the root directory!).
- **RED Failure (before fix):**
  `LZ_00-6=FAIL` (`join_under("\\\\?\\C:\\", [], "\\")` returned `"\\\\?\\C:"`).
- **Fix Summary:** Extended `is_bare_root` to preserve 7-byte bare extended/device drive roots (`\\?\X:\` and `\\.\X:\`) when `comps` is empty while still avoiding doubled separators when `comps` is non-empty.
- **GREEN Verification:**
  `LZ_00-6=PASS` + `zedc test src/sys/tests/arch_os_core_tests.zed` → `ok: 4/4 tests passed`.

---

### `LZ_00-7` — `[P2]` `[CONFIRMED]` macOS `fs_map_error` maps Darwin `EOPNOTSUPP` (`102`) to `#denied` instead of `#unsupported`
- **Location:** `src/sys/arch/os/macos/fs.zed:73` (`fs_map_error`)
- **Root Cause:** On Darwin/macOS (`<sys/errno.h>`), `EOPNOTSUPP` (`102`) is distinct from `ENOTSUP` (`45`), unlike Linux where both share `95`. `macos/fs.zed` only mapped `(45 | 78) -> #unsupported`, causing `102` to fall through to `_ -> #denied` and breaking cross-OS error parity with Linux.
- **RED Failure (before fix):**
  `LZ_00-7=FAIL` (`mac_fs.fs_map_error(102, false)` returned `#denied`).
- **Fix Summary:** Added `102` to the `#unsupported` match arm (`(45 | 78 | 102) -> #unsupported`) and updated the doc comment.
- **GREEN Verification:**
  `LZ_00-7=PASS` + `zedc test src/sys/tests/arch_os_macos_tests.zed` → `ok: 5/5 tests passed`.

---

### `LZ_00-8` — `[P1]` `[CONFIRMED]` `EventLoop.el_next_event` delivers stale dropped/coalesced events from `ChronoHeap`
- **Location:** `src/sys/event_loop/reactor.zed:397`, `src/sys/event_loop/backpressure.zed:269`, `src/sys/event_loop/reactor_ops.zed:89`
- **Root Cause:** When `el_ingest` hit `#dropOldest` or `#coalesce`, `slot.queue` evicted the oldest entry or overwrote the tail entry, yet `el.heap` retained the evicted/overwritten `EventRecord`(s) alongside the newly pushed `EventRecord`. Subsequent `el_next_event` calls returned the **dropped/overwritten** events to callers (e.g., delivering 3 events `[1, 2, 3]` on a `high_water = 2` `#dropOldest` queue, or delivering both `[10, 20]` on a `high_water = 1` `#coalesce` queue) and popped misaligned entries from `slot.queue`.
- **RED Failure (before fix):**
  `LZ_00-8=FAIL` (`#dropOldest` delivered dropped `payload_id == 1` first and 3 total events instead of `[2, 3]`; `#coalesce` delivered overwritten `payload_id == 10` and 2 total events instead of `[20]`).
- **Fix Summary:** Added `sq_peek` (`src/sys/event_loop/backpressure.zed`), `el_queue_head_is_seq` (`src/sys/event_loop/reactor_ops.zed`), and tail-recursive `el_pop_live_event` (`src/sys/event_loop/reactor.zed`) so `el_next_event` skips stale heap entries whose `stamp.seq` no longer matches `slot.queue`'s live head (`O(log S)` amortized, preserving exact chronological order and Perceus `RC = 1`).
- **GREEN Verification:**
  `LZ_00-8=PASS` + `zedc test src/sys/tests/event_loop_reactor_tests.zed` (`3/3`) + `zedc run src/sys/event_loop/reactor_test.zed` (exit `1` = pass).

---

### `LZ_00-9` — `[P1]` `[CONFIRMED]` `el_advance_time` never fires scheduled `#after` timers (hollow stub)
- **Location:** `src/sys/event_loop/reactor_lifecycle.zed:222` (`el_advance_time`)
- **Root Cause:** `el_apply_cmds` recorded `#after(id, delay_ms, payload_id)` entries into `el.timers` and `#cancelTimer(id)` marked `cancelled = true`, but `el_advance_time` never inspected `el.timers`. Scheduled timers never fired into `el.heap`, making `#after` / `#cancelTimer` a non-functional hollow stub (Phase 2.3/2.4).
- **RED Failure (before fix):**
  `LZ_00-9=FAIL` (after scheduling `#after(id: 2, delay_ms: 30, payload_id: 202)` and advancing 120 ms, `el_next_event` returned `#empty`).
- **Fix Summary:** Added `fire_due_timers` in `src/sys/event_loop/reactor_lifecycle.zed` invoked by `el_advance_time`: every uncancelled `TimerEntry` with `fire_at_ms <= now_ms` is enqueued into `el.heap` at its exact `fire_at_ms` timestamp (`kind_tag: "timer"`, `key_id: t.id`, `is_liveness: true` so source queues/pressure are untouched) and marked consumed (`cancelled = true`) so it fires once in exact chronological order while cancelled timers never fire.
- **GREEN Verification:**
  `LZ_00-9=PASS` + `zedc test src/sys/tests/event_loop_reactor_tests.zed` (`3/3`).

---

### `LZ_00-10` — `[P1]` `[CONFIRMED]` Double `el_notify_close` on inactive `#reopen`/`#terminateLoop` ports underflows `open_ports` and falsely stops the loop
- **Location:** `src/sys/event_loop/reactor_lifecycle.zed:117` (`notify_close_slot`)
- **Root Cause:** `notify_close_slot` only checked `if !slot.active` inside the `#removePort` arm. Calling `el_notify_close` a second time on an already-exhausted `#reopen` port (`on_exhausted: #removePort`, `active == false`) decremented `pressure.open_ports` a second time (stealing another live port's count and triggering `on_empty = #terminate(0)` shutdown while other ports were still open!). Calling `el_notify_close` on an already-detached `#terminateLoop` port also stopped the loop.
- **RED Failure (before fix):**
  `LZ_00-10=FAIL` (`lp5.stopped == true` after stale close on detached `#terminateLoop` port; `lp7.pressure.open_ports == 0` and `lp7.stopped == true` after double close on exhausted `#reopen` port while `s_live` remained open).
- **Fix Summary:** Moved `if !slot.active { el }` to the entry of `notify_close_slot` so all close policies are idempotent on already-inactive/closed/exhausted/detached slots (active `#reopening` slots retain `active == true` so repeated reopen failures continue to advance normally).
- **GREEN Verification:**
  `LZ_00-10=PASS` + `zedc test src/sys/tests/event_loop_reactor_tests.zed` (`3/3`).

---

### `LZ_00-11` — `[P1]` `[CONFIRMED]` `el_ingest_batch` tie-breaks equal-priority arrivals by input array index instead of `source_id` ascending
- **Location:** `src/sys/event_loop/reactor.zed:318` (`el_ingest_batch`)
- **Root Cause:** `el_ingest_batch` pushed arrival array index `i` (not `a.source_idx`) into `prep.ids` before calling `sort_ready_indices(prep.ids, prep.prios)`. When equal-priority sources appeared out of `source_id` order in `arrivals` (e.g., `[s1, s0]`), `s1` was ingested ahead of `s0`, violating the normative `(priority desc, source_id asc)` determinism rule (§7.3).
- **RED Failure (before fix):**
  `LZ_00-11=FAIL` (`arrs = [s1(101), s0(201), s1(102)]` delivered `[101, 201, 102]` instead of `[201, 101, 102]`).
- **Fix Summary:** Packed `a.source_idx * n + i` into `prep.ids` and recovered `ai = order[k] mod n` in `src/sys/event_loop/reactor.zed`, strictly ordering by `(priority desc, source_idx asc, arrival_idx asc)` in `O(k log k)`.
- **GREEN Verification:**
  `LZ_00-11=PASS` + `zedc test src/sys/tests/event_loop_reactor_tests.zed` (`3/3`) + `zedc run src/sys/event_loop/reactor_test.zed` (exit `1` = pass).

---

### `LZ_00-12` — `[P2]` `[CONFIRMED]` `cli_parse_argv` `required_if` fires falsely when a boolean dependency is explicitly set to `false` (`--flag=false` / `-f=false`)
- **Location:** `src/sys/cli/args.zed:298` (`finalize_cli_parse`)
- **Root Cause:** `step_long_token` and `step_short_token` allow explicit boolean negation (`--tls=false`, `-t=false`), storing `#vBool(false)` in `values` while inserting the field into `present`. `finalize_cli_parse` checked only `acc.present.contains(dep)`, causing `required_if: ["tls"]` to fail with `"option -c/--cert is required when 'tls' is set"` even when `--tls=false` explicitly disabled TLS.
- **RED Failure (before fix):**
  `LZ_00-12=FAIL` (`cli_parse_argv(schema, ["--tls=false"])` returned `#err("option -c/--cert is required when `tls` is set")`).
- **Fix Summary:** Updated `finalize_cli_parse` to treat `dep` as active iff `acc.present.contains(dep)` and `acc.values.get(dep)` is not `#vBool(false)`.
- **GREEN Verification:**
  `LZ_00-12=PASS` + `zedc test src/sys/tests/cli_validators_tests.zed` (`1/1`) + `zedc test src/sys/tests/cli_tests.zed` (`2/2`).

---

## 4. Audited & Cleared Candidates (False Positives / Verified Sound)

- **`writeFile` return union in `src/sys/fs.zed:269,330`:** Verified via exhaustive match (no `_`) that `writeFile` returns strictly `() | #permissionDenied | #notFound | #ioError | #timeout`; no error atom is silently swallowed.
- **`os_atomic_write_file` large/UTF-8/empty write parity (`src/sys/fs.zed:225`):** Verified live on `""`, `"héllo € 😀\n"`, and a `131,072`-byte (`128 KiB`) payload under `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1` — exact byte-for-byte readback, zero partial-write truncation, zero leaks.
- **`cli_parse_int` 64-bit signed limits (`src/sys/cli/args_parse.zed:95`):** Verified live that `"-9223372036854775808"` (`I64_MIN`) and `"9223372036854775807"` (`I64_MAX`) parse accurately while `"9223372036854775808"` and `"-9223372036854775809"` fail closed with `#badInt`.
- **`win_split_command_line` leading whitespace (`src/sys/arch/os/windows/console_args.zed:164`):** Matches real Win32 `CommandLineToArgvW` / UCRT `argv_parsing.cpp` behavior (does not skip leading spaces before `argv[0]`).
- **`env_decode` skipping embedded empty records (`src/sys/arch/os/windows/console_args.zed:181`):** Explicitly required by existing test `src/sys/tests/arch_os_windows_io_tests.zed:40`.
- **`SplitMix64.state` non-negativity in `src/sys/eop/schedule.zed:137`:** `prng_new` masks state to unsigned 64-bit (`>= 0` in arbitrary-precision `int`), so `max(0, rng.state)` never clamps entropy.
- **Duplicate `requires` edges in `src/sys/eop/wire.zed:98`:** Verified `src/algo/graph/csr.zed:csr_build_raw` preserves parallel edges, matching `indeg = reqs.len` without false cycles.
- **64-bit+ timestamp stability in `src/sys/eop/virtual_clock.zed:65`:** Verified `src/core/ds/radix.zed:radix_sort_pairs_impl` stably sorts arbitrarily wide signed/non-negative keys.

---

## 5. Out-of-Scope Findings for Sibling Packages (Read-Only, NOT Edited)

1. **`src/sys/tests/fs_tests.zed:210,252` (`P1` test assertion drift):** `test_os_fs_validation_ports_and_stage_report` fails on `zedc test src/sys/tests/fs_tests.zed` because `os_fs_write` and `os_fs_stage_write_verify` targeting `/nonexistent_libzed_test_dir/out.txt` return `#notFound` (`ENOENT`, accurate), whereas lines `210` and `252` only allow `#permissionDenied || #ioError` (missing `|| ... is #notFound`).
2. **`src/sys/tests/event_loop_facade_bench_tests.zed:66` (`P1` compile error):** Calls `bench_pmu.main()`, which `zedc 0.9.1` rejects with `E_MAIN_NOT_CALLABLE: main cannot be called directly`. Should call a named public helper instead of `main()`.
3. **`src/sys/proc.zed:286` (`P1` live audit failure in `tests/io_sys_live.zed`):** `os_proc_audit_allowlist` executes `br = exec_spec_os(proc_spec_new(os_blocked_exe, [], ""))` bypassing `ProcCap`. Since commit `1e4c19e` switched `exec_spec_os` to direct POSIX `rt_exec_proc`, `/bin/sh` actually runs with exit `0` instead of `#permissionDenied`, causing `aud.os_denied == false` and failing `tests/io_sys_live.zed`. Additionally, `src/sys/proc.zed` and `src/sys/proc_rt.zed` lack explicit `PortCaps = [#proc, #env, #foreign];` declarations.
4. **`tests/sys_arch_test.zed`, `tests/sys_arch_audit_test.zed`, `tests/eop_test.zed` (`P2` entrypoint return type):** Define `main() -> bool`, which `zedc 0.9.1` rejects (`unsupported return type bool for executable entry main`).
5. **`tests/io_sys_test.zed` (`P2` missing `main`):** Fails `zedc run` with `undefined symbol: zed_main` (it is a `zedc test` file rather than a runnable binary).
6. **`src/text/log.zed:238` (`P3` observation):** `logWrite(line)` succeeds (`#ok`) after commit `1e4c19e`; note it writes to stderr without appending a trailing newline (visible in `tests/io_sys_live.zed`).

---

## 6. Compiler / Runtime (`zedc 0.9.1`) Finding (Execution Rule 5)

- **Missing `PortCaps` enforcement for `clockNow()` (`#clock`) and `logWrite()` (`#log`):**
  - While `zedc 0.9.1` correctly enforces `PortCaps` for `readFile` (`#fs`) and `@foreign` (`#foreign`) with `E_PORT_CAP`, it **silently accepts** `clockNow()` and `logWrite(...)` inside `PortCaps = [];` modules!
  - **Minimal Reproducer 1 (`clockNow`):**
    ```zed
    PortCaps = [];
    bad_clk() -> int = match clockNow() { (w, _) -> w, _ -> -1 };
    ```
    Observed: `zedc check` → `ok: functions=2 ...` (exit `0`; expected `E_PORT_CAP` requiring `clock`).
  - **Minimal Reproducer 2 (`logWrite`):**
    ```zed
    PortCaps = [];
    bad_log() -> int = match logWrite("hi") { #ok -> 0, _ -> 1 };
    ```
    Observed: `zedc check` → `ok: functions=2 ...` (exit `0`; expected `E_PORT_CAP` requiring `log`).

---

## 7. Full GREEN Verification Matrix

- **RTG suite (`-O0`, `-O3`, strict runtime, zero-live-objects, Valgrind `0/0`):**
  - `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_00_rtg_tests.zed` → all 11 executable tests `PASS`, `EXIT=0`.
  - `zedc build --opt 0 -o /tmp/lz_00_rtg_O0` & `zedc build --opt 3 -o /tmp/lz_00_rtg_O3`: `O0 == O3` bit-identical stdout.
  - `valgrind --leak-check=full --show-leak-kinds=all --errors-for-leak-kinds=all --error-exitcode=99 /tmp/lz_00_rtg_O0` → `0 errors from 0 contexts`, `in use at exit: 0 bytes in 0 blocks`.
  - `valgrind --leak-check=full --show-leak-kinds=all --errors-for-leak-kinds=all --error-exitcode=99 /tmp/lz_00_rtg_O3` → `0 errors from 0 contexts`, `in use at exit: 0 bytes in 0 blocks`.
- **All 22 passing in-scope `src/sys/tests/*.zed` suites:** `22 / 22 PASS` under `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`.
- **Standalone event_loop drivers:** `reactor_test.zed` (exit `1` = pass), `channel_group_test.zed` (exit `1` = pass), `bench_pmu.zed` (pass).
- **Wave RTG suites:** `tests/w318_sys_timer_fs_rtg_tests.zed` (`PASS`), `tests/w320_sys_arch_rtg_tests.zed` (`PASS`).
- **Workspace & Formatter Hygiene:** All 11 modified files under `src/sys/[a-m]*` + `tests/helium_ldc/lz_00_rtg_tests.zed` pass both `zedc check` and `zedc fmt --check`, and `src/lib_wasi.zed` passes `zedc check`.

---

## Worker `lz_01` — `src/sys/[n-z]*`

### Libzed Full-Stack Audit Report — Worker `lz_01`

- **Scope (`READ & EDIT`):** `src/sys/[n-z]*` (`parallel`, `pmu`, `proc`, `proc_rt`, `qsbr_epoch`, `signal_deadline`, `sys_audit_bench`, `timer`, and in-scope `src/sys/tests/{parallel,pmu,proc,qsbr,signal_deadline,sys_audit_bench,timer}_tests.zed`)
- **Base Commit / Branch:** `helium/libzed-audit-20270102` @ `1e4c19e`
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **New RTG Test Suite:** `tests/helium_ldc/lz_01_rtg_tests.zed`
- **Protocol:** `language-debugging-checklist` (Rule 0.11 equal-rigor stdlib certification; Phases 2.3, 6.2, 8.1, 9.1(1,8,9), 11.1–11.2)

---

## 1. Files Audited Line-by-Line

### In-Scope Production & Test Files Read (`19 / 19` = 100%)
1. `src/sys/parallel.zed` (299 lines -> 358 lines)
2. `src/sys/parallel/dag.zed` (82 lines)
3. `src/sys/pmu.zed` (439 lines -> 500 lines)
4. `src/sys/pmu/scaling.zed` (56 lines)
5. `src/sys/proc.zed` (269 lines)
6. `src/sys/proc_rt.zed` (324 lines -> 486 lines)
7. `src/sys/qsbr_epoch.zed` (375 lines -> 423 lines)
8. `src/sys/signal_deadline/deadline.zed` (321 lines)
9. `src/sys/signal_deadline/signal_port.zed` (438 lines -> 440 lines)
10. `src/sys/signal_deadline/sig_deadline_test.zed` (146 lines)
11. `src/sys/sys_audit_bench.zed` (171 lines -> 246 lines)
12. `src/sys/timer.zed` (217 lines)
13. `src/sys/tests/parallel_tests.zed` (210 lines)
14. `src/sys/tests/pmu_tests.zed` (269 lines)
15. `src/sys/tests/proc_tests.zed` (199 lines)
16. `src/sys/tests/qsbr_tests.zed` (134 lines)
17. `src/sys/tests/signal_deadline_tests.zed` (186 lines)
18. `src/sys/tests/sys_audit_bench_tests.zed` (45 lines -> 38 lines)
19. `src/sys/tests/timer_tests.zed` (223 lines)

### Additional Context / Out-of-Scope Files Read (READ-ONLY)
- `src/random/os_entropy.zed`, `src/codec/base.zed`, `src/core/ds/arrays.zed`, `src/sys/arch/os/macos/time_sync.zed`, `src/sys/arch/os/windows/time_sync.zed`
- `tests/w291_sys_proc_pmu_rtg_tests.zed`, `tests/w318_sys_timer_fs_rtg_tests.zed`, `tests/qsbr_epoch_test.zed`, `tests/pmu_test.zed`, `tests/io_sys_live.zed`, `tests/io_sys_test.zed`
- Disassembled runtime exports in `/tmp/v091_stage/lib/zed/rt/libzed_rt_pure.a` (`s1_pmu_*`, `tpmu_read_raw_locked`, `tpmu_kind_cfg`, `s1_clock_now`, `s1_random_bytes`, `gn_sys6`, `gn_ld32_le`).

---

## 2. Executive Summary — Confirmed Counts

| Severity | Confirmed | Fixed | Deferred |
|---|---:|---:|---:|
| **P0** (Security / Capability Bypass / Memory Safety UAF) | **3** | **3** | 0 |
| **P1** (Broken Feature / Timeout Hang / O(N^2) CoW / Error Misclassification / Build Failure) | **7** | **7** | 0 |
| **P2** (CoW Anti-Pattern / Dishonest OS-Syscall Doc Claim) | **1** | **1** | 0 |
| **P3** | **0** | **0** | 0 |
| **Total In-Scope** | **11** | **11** | **0** |

False positives investigated and ruled out by live code/disassembly verification:
- `src/sys/pmu.zed:424` (`format_bench_verdict_json` calling `jb.json_escape_str(name)` before `jb.json_field_str`): **FALSE POSITIVE** — verified in `src/codec/base.zed:292` that `json_val_str` expects pre-escaped input and does not double-escape.
- `src/sys/parallel/dag.zed` (`schedule_dag_waves` nested-loop CoW risk): **FALSE POSITIVE** — empirically verified linear `1x -> 8x` scaling across chain (`6.9x`), wide layered (`6.7x`), and star (`8.0x`) DAGs.
- `src/sys/timer.zed` & `src/sys/signal_deadline/deadline.zed` (64-bit QPC/Mach overflow, IEEE-754 specials, live monotonicity drift): **CLEAN** — verified exact BigInt promotion past `2^63`, exact `±Inf`/`NaN`/subnormal handling, and 1,000 consecutive non-decreasing live `os_timer_now` reads with zero leaks.

---

## 3. Detailed In-Scope Findings (All Witnessed RED -> Fixed -> Verified GREEN)

### `LZ_01-1` — P0 (`CONFIRMED`, FIXED)
- **Location:** `src/sys/proc_rt.zed:157, 166-167` (interaction with `src/sys/proc.zed:139`)
- **Root Cause:** `proc_cap_validate` permits `0 <= spec.timeout_ms <= cap.max_timeout_ms` (including `max_timeout_ms == 0`, documented as denying non-zero timeouts), but `wait_and_drain` checked `if timeout_ms > 0`, treating `timeout_ms == 0` as unbounded (`rem = -1` -> `ppoll(..., ts_p = NULL)` = infinite wait). Any caller holding a finite `ProcCap(max_timeout_ms: 100)` could pass `timeout_ms = 0` and completely bypass the capability timeout limit.
- **Observed RED:**
  ```
  [FAIL] LZ_01-1 proc_timeout_zero: res=ok_exit=0 elapsed_ms=1002
  ```
- **Fix:** Treat all non-negative `timeout_ms >= 0` as finite deadlines (`has_dl = timeout_ms >= 0`, `dl = mono_ms(...) + timeout_ms`), and fail fast with `#timeout` for `timeout_ms == 0` after pre-fork access validation without spawning a doomed child.
- **GREEN Verification:**
  ```
  [PASS] LZ_01-1 proc_timeout_zero: res=timeout elapsed_ms=0
  ```

### `LZ_01-2` — P0 (`CONFIRMED`, FIXED)
- **Location:** `src/sys/proc_rt.zed:159-183`
- **Root Cause:** `wait_and_drain` exited its timeout-bounded `ppoll` loop as soon as both stdout and stderr reached EOF (`!.oe || !.ee == false`), then called blocking `wait_pid_retry(pid, sc + 48)` (`wait4(..., options=0)`) with no deadline enforcement. Any child closing fds 1 & 2 before sleeping/hanging (`exec 1>&- 2>&-; /bin/sleep 1`) bypassed `timeout_ms` completely.
- **Observed RED:**
  ```
  [FAIL] LZ_01-2 proc_closed_stdio_timeout: res=ok_exit=0 elapsed_ms=1002
  ```
- **Fix:** Added `wait_pid_deadline(pid, st_p, sc, has_dl, dl)` polling `wait4(pid, st_p, WNOHANG=1, 0)` first (zero overhead on normal exiting children) and sleeping in bounded `min(rem, 5)` ms `ppoll` intervals until `pid` exits or `dl` expires (killing + reaping the child and returning `#timeout`).
- **GREEN Verification:**
  ```
  [PASS] LZ_01-2 proc_closed_stdio_timeout: res=timeout elapsed_ms=100
  ```

### `LZ_01-3` — P1 (`CONFIRMED`, FIXED)
- **Location:** `src/sys/proc_rt.zed:103-122` (`read_fd_nb`)
- **Root Cause:**
  1. `read_fd_nb` looped `while .go` without an iteration/byte budget as long as `read()` returned `> 0`. Under continuous fast stdout output (`/usr/bin/yes <4KB>`), `read_fd_nb` stayed trapped draining into the discard buffer without yielding back to `wait_and_drain` to check the deadline or service `e_r`, overrunning a 100 ms timeout by nearly 5× (`489 ms`–`581 ms`).
  2. Non-`EINTR`, non-`EAGAIN` negative errors from `read()` (e.g. `-EBADF`/`-EIO`) exited `read_fd_nb` with `.eof == false` and no error flag, causing `wait_and_drain` to busy-spin forever on `POLLERR`/`POLLNVAL`.
- **Observed RED:**
  ```
  [FAIL] LZ_01-3 proc_spam_timeout: res=timeout elapsed_ms=489
  ```
- **Fix:** Bounded each `read_fd_nb` call to `step < 16` reads (`<= 64 KiB`) so `wait_and_drain` checks the monotonic deadline promptly and interleaves stdout/stderr fairly; distinguished `-EAGAIN` (`-11` Linux / `-35` macOS) from real read errors so any other negative `read()` fails closed with `#ioError`.
- **GREEN Verification:**
  ```
  [PASS] LZ_01-3 proc_spam_timeout: res=timeout elapsed_ms=99
  ```

### `LZ_01-4` — P1 (`CONFIRMED`, FIXED)
- **Location:** `src/sys/proc_rt.zed:124-134, 252-261` (`buf_to_utf8`)
- **Root Cause:**
  1. When a child emitted valid multi-byte UTF-8 exceeding the 64 KiB (`65536`-byte) capture cap (e.g., 22,000 × 3-byte `'€'` = `66000` bytes), `read_fd_nb` sliced mid-codepoint at byte `65536` (`0xE2` orphaned), causing `c_valid_utf8` to fail and falsely reject valid output with `#invalidUtf8`.
  2. If `c_alloc_str` returned `0` (OOM) for `n > 0`, `buf_to_utf8` silently returned `""` instead of `#ioError`.
- **Observed RED:**
  ```
  [FAIL] LZ_01-4 proc_utf8_64k: valid=invalidUtf8 bad_rejected=1
  ```
- **Fix:** Tracked `ot`/`et` truncation flags when bytes are discarded past 64 KiB; added `trim_utf8_trunc_tail` (invoked ONLY when `trunc == true`) to trim at most 1–3 bytes of an incomplete trailing UTF-8 sequence at the 64 KiB cut boundary while still rejecting genuinely invalid UTF-8 (`\xff\xfe` -> `#invalidUtf8`) and preserving exact 65,536-byte ASCII capture. Mapped `c_alloc_str == 0` for `eff_n > 0` to `#ioError`.
- **GREEN Verification:**
  ```
  [PASS] LZ_01-4 proc_utf8_64k: valid_len=65535 bad_rejected=1
  ```

### `LZ_01-5` — P1 (`CONFIRMED`, FIXED)
- **Location:** `src/sys/proc_rt.zed:209-293` (`run_forked`, `rt_exec_proc`)
- **Root Cause:** Four coupled subprocess execution bugs:
  1. `faccessat(-100, prog_p, X_OK=1, 0)` ran against the parent's cwd before `chdir(cwd)`, causing valid relative executables inside `cwd` (`cwd="/tmp", program="./_lz01_rel_rtg.sh"`) to fail with `#notFound`.
  2. Executing a directory (`program="/tmp"`) passed `faccessat(X_OK)` (directories have `+x`), forked, failed `execve` with `-EACCES`, and returned `OsProcResult(exit_code: 127)` instead of `#permissionDenied`.
  3. Child inherited parent's stdin (`fd 0`), leaking parent stdin bytes into child processes (and risking 30s TTY hangs when spawning `/bin/sh`).
  4. If the first `pipe2` succeeded and the second `pipe2` failed, the first pipe's two FDs were leaked.
- **Observed RED:**
  ```
  [FAIL] LZ_01-5 proc_dir_rel_stdin: dir=exit=127 rel=notFound stdin_eof=0
  ```
- **Fix:**
  - Added `check_prog_exec` rejecting directories (`S_ISDIR` -> `-13` `#permissionDenied`) and skipped pre-fork parent-cwd `faccessat` when `has_cwd && !prog_abs`.
  - Added a 3rd `O_CLOEXEC` exec-status pipe (`st_r, st_w`) so child `chdir`/`execve` errors propagate their exact positive `errno` (`2/20` -> `#notFound`, `13/1` -> `#permissionDenied`, other -> `#ioError`) back to the parent cleanly.
  - Closed all previously opened pipe FDs on any `pipe2` / `clone` failure.
  - Added `move_above_stdio` so `o_w`/`e_w`/`st_w` never collide with fds `0..2`, and redirected child `fd 0` to `/dev/null` (closing `fd 0` if `/dev/null` is absent).
- **GREEN Verification:**
  ```
  [PASS] LZ_01-5 proc_dir_rel_stdin: dir=permissionDenied rel=exit=0 stdin_eof=1
  ```

### `LZ_01-6` — P0 (`CONFIRMED`, FIXED)
- **Location:** `src/sys/qsbr_epoch.zed:187-199` (`qsbr_grace_barrier`)
- **Root Cause:** Epoch-ABA premature reclamation / Use-After-Free. When all workers were `QSBR_INACTIVE`, `qsbr_min_active_epoch` returned `global_epoch + 1`, so `qsbr_grace_barrier` set `safe_epoch = global_epoch` and `barrier_epoch = global_epoch` without advancing `global_epoch`. Any subsequent `qsbr_worker_enter` + `qsbr_retire` reused that already-certified epoch (`retire_epoch == global_epoch == safe_epoch`), causing `qsbr_drain_quantum` / `qsbr_drain_quantum_ids` to IMMEDIATELY reclaim newly retired blocks while active readers were dereferencing them. Because `safe_ep = max(q.safe_epoch, horizon)`, even calling `qsbr_grace_barrier` again could not repair the violated invariant.
- **Observed RED:**
  ```
  [FAIL] LZ_01-6 qsbr_epoch_aba_uaf: imm=1 bar=0 after=0 b99=1
  ```
- **Fix:** In `qsbr_grace_barrier`, whenever `safe_ep >= q.global_epoch`, advance `global_epoch` to `safe_ep + 1`, preserving immediate reclamation of blocks already retired before the barrier while guaranteeing the structural safety invariant `safe_epoch < global_epoch` for all subsequent worker entries and retirements.
- **GREEN Verification:**
  ```
  [PASS] LZ_01-6 qsbr_epoch_aba_uaf: imm=0 bar=0 after=1 b99=0
  ```

### `LZ_01-7` — P1 (`CONFIRMED`, FIXED)
- **Location:** `src/sys/qsbr_epoch.zed:103, 109, 201-325` (`set_i`, `set_blk`, `qsbr_retire`, `qsbr_drain_quantum`, `qsbr_drain_quantum_ids`)
- **Root Cause:** Severe `O(N^2)` Copy-on-Write storm (`52.4×` hardware retired instructions on `1x -> 8x`, `67.3×` wall-clock). Disassembly of `src_sys_qsbr__epoch$qsbr_retire` proved two root causes:
  1. `set_i` and `set_blk` used `xs.set(i, v) else #outOfBounds -> @sentinel xs` (Anti-Pattern 6), keeping `xs` live across `.set` (`RC == 2`).
  2. `qsbr_retire` reconstructed `QsbrDomain(...)` / `RetireQueue(...)` instead of using functional `with` updates on `dom.retire_q` and `rq.slots`/`bucket_heads`/`bucket_tails`, causing `rq` to stay live (`RC++` on `slots0`) and copying the entire `slots` array on every `qsbr_retire` call; `qsbr_drain_quantum(_ids)` likewise kept `rq0` live across loop mutations.
- **Observed RED:**
  ```
  [FAIL] LZ_01-7 qsbr_linear_1x_8x: pmu_insns 500=12849539 4k=673585059 ratio_x10=524
  ```
- **Fix:** Rewrote `set_i` and `set_blk` with explicit pre-bounds checks (`if i >= 0 && i < xs.len { xs.set(i, v) } else { xs }`); extracted `retire_q_push` using `dom with { retire_q = retire_q_push(dom.retire_q, ...) }` and `rq with { slots = ..., ... }` so Perceus steals both `dom.retire_q` and `rq.slots` at `RC == 1`; hoisted all scalar/array fields out of `dom` and `rq0` before draining loops.
- **GREEN Verification:**
  ```
  [PASS] LZ_01-7 qsbr_linear_1x_8x: pmu_insns 500=1023126 4k=8186782 ratio_x10=80
  ```
  (82.3× reduction in retired instructions for `N=4000`; exact `8.0×` scaling! Additional standalone PMU probes confirmed `7.9×` on 1-by-1 `qsbr_drain_quantum(..., 1)` and `7.9×` on freelist-recycled `qsbr_retire`.)

### `LZ_01-8` — P1 (`CONFIRMED`, FIXED)
- **Location:** `src/sys/pmu.zed:100, 128-130, 152-157` (`map_rc_nat`, `os_pmu_read`, `os_pmu_measure`)
- **Root Cause:** Disassembly of `tpmu_read_raw_locked` / `s1_pmu_stop_read` / `s1_pmu_read` in `libzed_rt_pure.a` proved that the runtime returns `-2` (`0xfffffffffffffffe`) when kernel PMU multiplexing occurs (`time_running < time_enabled`) and `-1` for unavailable/invalid handle. However, `src/sys/pmu.zed` mapped all negative values via `map_rc_nat` to `#pmuUnavailable`, making it impossible for `os_pmu_measure` (or `os_pmu_read`) to emit `#pmuMultiplexed`. Additionally, `os_pmu_measure` invoked `os_pmu_live_objects` inside the started PMU window, polluting `count`.
- **Observed RED:**
  ```
  [FAIL] LZ_01-8 pmu_live_multiplexed: open=16 res=pmuUnavailable
  ```
- **Fix:** Added `map_rc_read(v)` decoding `-2 -> #pmuMultiplexed`, `< 0 -> #pmuUnavailable`, `>= 0 -> v`; wired it into `os_pmu_read` (return type `int[0..] | PmuError`) and `os_pmu_measure` (`#err(#pmuMultiplexed)` vs `#err(#pmuUnavailable)`); moved `live_before` before `os_pmu_start` and `live_after` after `c_pmu_stop_read`.
- **GREEN Verification:**
  ```
  [PASS] LZ_01-8 pmu_live_multiplexed: open=16 res=pmuMultiplexed
  ```

### `LZ_01-9` — P1 (`CONFIRMED`, FIXED)
- **Location:** `src/sys/parallel.zed:232-296` (`eval_chunks_all`, `eval_chunks_any`, `par_all_slice`, `par_any_slice`)
- **Root Cause:** `eval_chunks_all` and `eval_chunks_any` allocated `xs.slice(c.start, c.end)` (copying 100% of `xs`) and evaluated `pred` sequentially across every single chunk in a `loop i`, only passing the already-computed `[bool]` array into `reduce_bool_par_and` / `reduce_bool_par_or`. As a result, `pred` never executed inside `&&&`/`|||`, and an immediate failure/match at `xs[0]` still evaluated all remaining chunks serially (`60–87 ms` wasted).
- **Observed RED:**
  ```
  [FAIL] LZ_01-9 par_slice_short_circuit: all_ms=62 any_ms=60
  ```
- **Fix:** Replaced slice-copying sequential chunk loops with zero-copy index-range scanners (`range_all_seq` / `range_any_seq`) driven by balanced recursive binary trees (`eval_chunks_tree_all` / `eval_chunks_tree_any`) directly combining chunk subtrees via `&&&` / `|||`.
- **GREEN Verification:**
  ```
  [PASS] LZ_01-9 par_slice_short_circuit: all_ms=0 any_ms=0
  ```

### `LZ_01-10` — P1 (`CONFIRMED`, FIXED)
- **Location:** `src/sys/tests/sys_audit_bench_tests.zed:24` & `src/sys/sys_audit_bench.zed:171`
- **Root Cause:** `src/sys/tests/sys_audit_bench_tests.zed` invoked `sys_audit_bench.main() == 0`, which fails `zedc 0.9.1` type-checking (`E_MAIN_NOT_CALLABLE: main cannot be called directly`).
- **Observed RED:**
  ```
  check error: [src.sys.tests.sys_audit_bench_tests] E_MAIN_NOT_CALLABLE: `main` cannot be called directly
  ```
- **Fix:** Exported `run_sys_audit_bench() -> int` from `src/sys/sys_audit_bench.zed` (called by `main()`) and updated `src/sys/tests/sys_audit_bench_tests.zed` to call `run_sys_audit_bench() == 0`.
- **GREEN Verification:**
  ```
  ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test src/sys/tests/sys_audit_bench_tests.zed
  ok: 1/1 tests passed
  ```

### `LZ_01-11` — P2 (`CONFIRMED`, FIXED)
- **Location:** `src/sys/signal_deadline/signal_port.zed:222, 432, 437`
- **Root Cause:**
  1. `set_disp` used `xs.set(idx, v) else #outOfBounds -> @sentinel xs` (Anti-Pattern 6 forced CoW clone on every scoped signal install/restore).
  2. Doc comments on `os_signal_block` and `os_signal_unblock` falsely claimed `"Masks/Unmasks [sig] in [port]'s real OS signal mask"` even though `signal_port.zed` has `PortCaps = []` (shared with `lib_wasi.zed`), calls no `rt_sigprocmask` syscall, and maintains immutable value-typed snapshot masks (as verified by `tests/w318_sys_timer_fs_rtg_tests.zed:93-97`).
- **Fix:** Rewrote `set_disp` with pre-bounds check `if idx >= 0 && idx < xs.len { xs.set(idx, v) } else { xs }` and updated the `os_signal_block` / `os_signal_unblock` doc comments to accurately describe value-typed local mask tracking without claiming `rt_sigprocmask`.
- **GREEN Verification:** `zedc test src/sys/tests/signal_deadline_tests.zed` (`3/3 passed`), `zedc run tests/w318_sys_timer_fs_rtg_tests.zed` (`exit=0`), `zedc check src/lib_wasi.zed` (`ok`).

---

## 4. Full Final Verification Log

All verification commands executed after final `zedc fmt` formatting (`<= 500` lines, `<= 110` columns, `zedc fmt --check` clean on all 8 touched files):

1. **`--opt=0` + strict runtime + live-zero check:**
   ```
   zedc build --opt=0 tests/helium_ldc/lz_01_rtg_tests.zed -o /tmp/lz01_final_o0
   printf 'PARENT_SECRET\n' | ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 /tmp/lz01_final_o0
   -> 10/10 PASS, opt0_exit=0
   ```
2. **`--opt=3` + strict runtime + live-zero check:**
   ```
   zedc build --opt=3 tests/helium_ldc/lz_01_rtg_tests.zed -o /tmp/lz01_final_o3
   printf 'PARENT_SECRET\n' | ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 /tmp/lz01_final_o3
   -> 10/10 PASS, opt3_exit=0
   ```
3. **Valgrind `3.28.1` (`--leak-check=full --show-leak-kinds=all --errors-for-leak-kinds=all --error-exitcode=99`):**
   ```
   10/10 PASS, in use at exit: 0 bytes in 0 blocks, ERROR SUMMARY: 0 errors from 0 contexts, valgrind_exit=0
   ```
4. **All 7 in-scope `src/sys/tests/*` suites (`ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`):**
   - `parallel_tests.zed`: `ok: 5/5 tests passed`
   - `pmu_tests.zed`: `ok: 4/4 tests passed`
   - `proc_tests.zed`: `ok: 4/4 tests passed`
   - `qsbr_tests.zed`: `ok: 2/2 tests passed`
   - `signal_deadline_tests.zed`: `ok: 3/3 tests passed`
   - `sys_audit_bench_tests.zed`: `ok: 1/1 tests passed`
   - `timer_tests.zed`: `ok: 5/5 tests passed`
5. **Existing integration & workspace checks:**
   - `zedc run src/sys/sys_audit_bench.zed` -> `exit=0`
   - `zedc run tests/w291_sys_proc_pmu_rtg_tests.zed` -> `exit=0`
   - `zedc run tests/w318_sys_timer_fs_rtg_tests.zed` -> `exit=0`
   - `zedc run tests/qsbr_epoch_test.zed` -> `exit=1` (`main()` returns `1` on pass)
   - `zedc check src/lib.zed` -> `ok: functions=5402 structs=429 ...`
   - `zedc check src/lib_wasi.zed` -> `ok: functions=4887 structs=389 ...`
   - `zedc check src/sys/signal_deadline/sig_deadline_test.zed` -> `ok`

---

## 5. Out-of-Scope & Compiler/Runtime Observations (NOT Edited)

1. **`tests/pmu_test.zed:267` (Out-of-Scope `tests/`):** Declares `main() -> bool`, which fails `zedc 0.9.1` compilation with `error: check error: unsupported return type bool for executable entry main (expected int, (), or int | () | #atom)`. Should be updated to `main() -> int = if ... { 0 } else { 1 };`.
2. **`tests/qsbr_epoch_test.zed:204` (Out-of-Scope `tests/`):** `main() -> int` returns `1` on pass and `0` on failure (inverted POSIX exit status convention).
3. **`src/random/os_entropy.zed:36-46, 86` (Out-of-Scope `src/random/`):** Read line-by-line (all 159 lines) and verified passing on Linux (`tests/w292_net_entropy_rtg_tests.zed`, `exit=0`). In the `/dev/urandom` fallback path, `open_urandom_retry` passes Linux x86-64 `O_RDONLY_CLOEXEC = 524288` (`0x80000`) and `AT_FDCWD = -100` directly to `__rt_syscall6(257, ...)` — relies on `__rt_syscall6` translating `openat` flags on macOS/BSD hosts where `O_CLOEXEC = 0x01000000` and `AT_FDCWD = -2`; recommend verifying on macOS CI.
4. **Cross-ISA `struct stat` `st_mode` offset portability (`src/sys/proc_rt.zed` / runtime `__rt_syscall6`):** `check_cwd_dir` and `check_prog_exec` read `st_mode` at `stat_buf + 24` (Linux `x86_64` `struct stat` layout). On Linux `aarch64`/`riscv64` (`asm-generic/stat.h`), `st_mode` is at offset `16` unless `__rt_syscall6` translates `newfstatat` (262) into x86-64 `struct stat` layout; recommend verifying `os_proc_run` with `cwd` under `qemu-aarch64` / `qemu-riscv64` (and `macos`).
5. **`zedc 0.9.1` `&&&` / `|||` parallel lowering observation:** Microbenchmarking `heavy_work(1) && heavy_work(2)` (`180 ms`) vs `heavy_work(1) &&& heavy_work(2)` (`176 ms`) with `zedc build --opt=3` and `ZED_THREADS=4` showed no multi-core thread speedup from `&&&` in `zedc 0.9.1`. This is a compiler/runtime lowering limitation rather than a `libzed` defect; `src/sys/parallel.zed` (`LZ_01-9`) is now properly structured with zero-copy balanced `&&&`/`|||` trees over chunk ranges.

---

## Worker `lz_02` — `src/codec/[a-m]*`

### Libzed Full-Stack Audit Report — Worker `lz_02`

- **Worktree:** `/home/luke/Work/libzed-helium-audit` (branch `helium/libzed-audit-20270102`, base HEAD `1e4c19e`)
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **Assigned Scope:** `src/codec/[a-m]*`
- **RTG Test File:** `tests/helium_ldc/lz_02_rtg_tests.zed`
- **Audit Focus:** Phases 3.2, 5.1, 9.1(2) — UTF-8 byte-vs-char indexing, forged lengths & int overflows, recursion depth caps, silent truncation, and round-trip/malformed-input fail-closed behavior.

---

## 1. Files Audited (`34 / 34` — 100% Line-by-Line)

1. `src/codec/archive.zed`
2. `src/codec/archive_base.zed`
3. `src/codec/base.zed`
4. `src/codec/base/bin_ops.zed`
5. `src/codec/base/rev_writer.zed`
6. `src/codec/base/text_enc.zed`
7. `src/codec/bin_layers.zed`
8. `src/codec/bzip2.zed`
9. `src/codec/bzip2/encode.zed`
10. `src/codec/bzip2/transform.zed`
11. `src/codec/bzip2_dec.zed`
12. `src/codec/bzip2_dec/bits.zed`
13. `src/codec/bzip2_dec/block.zed`
14. `src/codec/bzip2_dec/bwt.zed`
15. `src/codec/bzip2_dec/tables.zed`
16. `src/codec/compress.zed`
17. `src/codec/const_stack/facade.zed`
18. `src/codec/const_stack/lazy_view.zed`
19. `src/codec/const_stack/max_wire_bytes.zed`
20. `src/codec/const_stack/types.zed`
21. `src/codec/crc.zed`
22. `src/codec/deflate.zed`
23. `src/codec/deflate/compress.zed`
24. `src/codec/deflate/inflate.zed`
25. `src/codec/deflate_huff.zed`
26. `src/codec/deflate_huff/bits.zed`
27. `src/codec/deflate_huff/dynamic.zed`
28. `src/codec/deflate_huff/tables.zed`
29. `src/codec/gzip.zed`
30. `src/codec/layer.zed`
31. `src/codec/lzma2.zed`
32. `src/codec/lzma2/chunk.zed`
33. `src/codec/lzma2/rc.zed`
34. `src/codec/lzma2/stream.zed`

---

## 2. Executive Summary — Confirmed Counts

| Severity | Confirmed | Fixed in Scope | Deferred / Follow-Up |
|---|---:|---:|---:|
| **P0** | 1 | 1 (plus `zedc 0.9.1` compiler bug documented) | 0 |
| **P1** | 9 | 9 | 0 |
| **P2** | 2 | 2 | 0 |
| **P3** | 0 | 0 | 0 |
| **Total** | **12** | **12** | **0** |

All **12 / 12** confirmed bugs in `src/codec/[a-m]*` were reproduced **RED** in `tests/helium_ldc/lz_02_rtg_tests.zed` prior to editing production code, fixed with minimal surgical patches, and verified **GREEN** (`12/12` RTG tests + `100%` of existing codec/archive/const_stack test suites + `-O0` & `-O3` AOT builds + `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1` + Valgrind `0/0` errors/leaks + C `zlib`/`gzip`/`libbz2`/`liblzma` differential oracle parity).

---

## 3. Detailed Findings

### `LZ_02-1` — P0 — `CONFIRMED` (Fixed in `libzed` + `zedc 0.9.1` Compiler Miscompilation Documented)
- **Location:** `src/codec/crc.zed:381` (`crc64_step_entry`, affecting `crc64_ecma_slice` / `crc64_ecma` and all `CHECK_CRC64` `.xz` streams)
- **Root Cause:** `crc64_step_entry(i: int[0..=255])` initialized the unannotated 32-bit CRC accumulator lane with `initial .lo = i;`. Under `zedc 0.9.1`, an unannotated loop variable initialized from a narrow refinement-typed expression (`int[0..=255]`) locks its loop carrier to `u8` and silently truncates `.lo' = bitXor(n_lo, 3615952706)` modulo `256` on every iteration (see Section 4 for the standalone 10-line `zedc 0.9.1` compiler reproducer). As a result, `crc64_ecma("123456789")` returned `Crc64(hi: 1573232165, lo: 2813577924)` (`0x5DC59E25_A7B2C204`) instead of the ECMA-182 / XZ standard check value `Crc64(hi: 2573060539, lo: 3742972410)` (`0x995DC9BB_DF1939FA`), breaking wire interoperability with `xz`/`liblzma` for every CRC-64 `.xz` stream.
- **RED Failure Output:**
  ```
  FAIL: test "test_lz02_01_crc64_ecma_standard_check_value": test expression evaluated to false
  ```
- **Fix Summary:** Explicitly annotated `initial .lo: int = i;` in `src/codec/crc.zed:381` (truthful 32-bit lane typing so the loop carrier does not narrow to `u8`).
- **GREEN Verification:**
  - `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_02_rtg_tests.zed` -> `ok: 12/12 tests passed`.
  - Differential oracle against Python `lzma` (C `liblzma`) and GNU `xz --check=crc64`: `xz_decode` decoded real `lzma.compress(b"123456789", format=FORMAT_XZ, check=CHECK_CRC64)` cleanly (`DEC_REAL_XZ_CRC64:OK`), and `lzma.decompress(xz_encode(b"123456789"))` succeeded bit-identically with trailer bytes `fa3919dfbbc95d99`.

---

### `LZ_02-2` — P1 — `CONFIRMED` (Fixed)
- **Location:** `src/codec/const_stack/max_wire_bytes.zed:133` (`proven_write_varint`)
- **Root Cause:** `proven_write_varint(pb, u)` chose the wire byte count via `k = uleb128_max_bytes_for_u64(v)`, which skips the 9-byte ULEB128 tier (`2^56 .. 2^63 - 1`, i.e., `72057594037927936 .. 9223372036854775807`) and returns `10`. Consequently, for every value in `[2^56, 2^63 - 1]`, `proven_write_varint` emitted a non-canonical 10-byte overlong varint with a spurious trailing `0x00` byte (e.g., `2^56` emitted `[128, 128, 128, 128, 128, 128, 128, 128, 129, 0]` instead of canonical 9-byte `[128, 128, 128, 128, 128, 128, 128, 128, 1]`), breaking canonical wire parity with `bin_write_uleb128`, `rev_write_uleb128`, and Protobuf.
- **RED Failure Output:**
  ```
  FAIL: test "test_lz02_02_proven_write_varint_canonical_9_byte": test expression evaluated to false
  ```
- **Fix Summary:** Added `local uleb128_exact_bytes(v: int) -> int[1..=10]` in `src/codec/const_stack/max_wire_bytes.zed` covering the exact 9-byte tier (`<= 9223372036854775807 -> 9`, else `10`) and called it in `proven_write_varint`. (`uleb128_max_bytes_for_u64` remains a sound upper bound `10 >= 9` so out-of-scope `tests/const_stack_extra_tests.zed:90` does not regress; see Section 5 for coordinated cleanup.)
- **GREEN Verification:** `test_lz02_02_proven_write_varint_canonical_9_byte` passes (`ok: 12/12 tests passed`).

---

### `LZ_02-3` — P1 — `CONFIRMED` (Fixed)
- **Location:** `src/codec/const_stack/lazy_view.zed:52-75, 105` (`scan_varint`, `skip_payload_non_group`)
- **Root Cause:** On the 10th varint byte (`step == 9`, `shift == 63`), `scan_varint` did not validate that the 7-bit payload fits within bit 63 (`low <= 1`). An adversarial 10-byte Protobuf varint with 10th byte `0x02..0x7F` (e.g., `[8, 0x80*9, 0x02]`) silently decoded values `>= 2^64` (up to `2^70 - 1`, e.g., `18446744073709551616`) instead of failing closed with `#varintOverflow`. Additionally, `#len` bounds checking computed `lv[1] + lv[0] > limit` rather than overflow-safe `lv[0] > limit - lv[1]`.
- **RED Failure Output:**
  ```
  FAIL: test "test_lz02_03_const_stack_varint_10th_byte_overflow": test expression evaluated to false
  ```
- **Fix Summary:** In `scan_varint`, reject `step == WIRE_CONST[#varintMaxBytes] - 1 && low > 1` with `#varintOverflow` (while still accepting valid `u64` values up to `2^64 - 1`, i.e., `low <= 1`). Updated `#len` check in `skip_payload_non_group` to `lv[0] < 0 || lv[0] > limit - lv[1]`.
- **GREEN Verification:** `test_lz02_03_const_stack_varint_10th_byte_overflow` passes (`ok: 12/12 tests passed`).

---

### `LZ_02-4` — P1 — `CONFIRMED` (Fixed)
- **Location:** `src/codec/const_stack/lazy_view.zed:307-320` (`compute_complement_spans`)
- **Root Cause:** `compute_complement_spans(total, covered)` emitted `WireRange(start: .cur, end: r.start)` without clamping `r.start` to `total.end`. Any covered span starting past `total.end` (e.g., `total = [0, 10)`, `covered = [[15, 20)]`) emitted a bogus complement span `[0, 15)` (`total_bytes = 15 > 10`) extending past `total.end`, which overflows `ProvenBuf` capacity and reads past the message slice.
- **RED Failure Output:**
  ```
  FAIL: test "test_lz02_04_compute_complement_spans_clamped": test expression evaluated to false
  ```
- **Fix Summary:** Clamped every covered range to `[total.start, max(total.start, total.end)]` (`rs = max(0, clamp(r.start, total.start, t_end))`, `re = max(0, clamp(r.end, rs, t_end))`) and skipped empty clamped intersections (`re <= rs`).
- **GREEN Verification:** `test_lz02_04_compute_complement_spans_clamped` passes (`ok: 12/12 tests passed`).

---

### `LZ_02-5` — P1 — `CONFIRMED` (Fixed)
- **Location:** `src/codec/const_stack/lazy_view.zed:324-341` (`verify_complement_partition`)
- **Root Cause:** `verify_complement_partition(total, known, cs)` only summed `known` span lengths and compared `known_bytes + cs.total_bytes == wire_range_len(total)`. It never verified that (a) `cs.total_bytes` equals the actual sum of `cs.spans`, (b) `known` spans are non-empty, sorted, disjoint, and within `total`, or (c) `known` and `cs.spans` are mutually disjoint and cover `[total.start, total.end)` with zero gaps. Duplicate/overlapping spans (`[0,5), [0,5)` with `cs = []`), overlapping known/complement spans (`[0,5)` + `[0,5)`), and forged `cs.total_bytes` all returned `true`.
- **RED Failure Output:**
  ```
  FAIL: test "test_lz02_05_verify_complement_partition_soundness": test expression evaluated to false
  ```
- **Fix Summary:** Replaced with an exact `O(|known| + |cs.spans|)` two-pointer contiguous merge verification from `total.start` to `total.end`, proving sorted, non-empty, mutually disjoint, gap-free coverage of `total` and exact equality `cs_sum == cs.total_bytes`.
- **GREEN Verification:** `test_lz02_05_verify_complement_partition_soundness` passes (`ok: 12/12 tests passed`).

---

### `LZ_02-6` — P1 — `CONFIRMED` (Fixed)
- **Location:** `src/codec/base/text_enc.zed:113, 266-268` (`hex_decode_bytes`, `base64_decode_bytes`)
- **Root Cause:** `hex_decode_bytes` read `b0 = ascii_hex[i]` raw, but read `b1 = codec_get_u8(ascii_hex, i + 1)` which silently masked `& 255`. Similarly, `base64_decode_bytes` read `c0 = enc[i]` raw, but read `c1, c2, c3` via `codec_get_u8` (`& 255`). Non-byte integers (`< 0` or `> 255`) in odd hex slots (e.g., `[48, 304]`, `[48, -208]`) or slots 1..3 of Base64 quads (e.g., `[81, 337, 317, 317]`) silently aliased valid ASCII digits/padding instead of failing closed with `#badEncoding`.
- **RED Failure Output:**
  ```
  FAIL: test "test_lz02_06_hex_base64_reject_non_byte_ints": test expression evaluated to false
  ```
- **Fix Summary:** Added `local raw_at(xs: [int], i: int) -> int = xs[i] else #outOfBounds -> @sentinel -1;` in `src/codec/base/text_enc.zed` and replaced masked `codec_get_u8` calls in `hex_decode_bytes` (`b1`) and `base64_decode_bytes` (`c1, c2, c3`) with `raw_at`.
- **GREEN Verification:** `test_lz02_06_hex_base64_reject_non_byte_ints` passes (`ok: 12/12 tests passed`).

---

### `LZ_02-7` — P1 — `CONFIRMED` (Fixed)
- **Location:** `src/codec/base/text_enc.zed:396-449` (`csv_utf8_step`, `csv_encode_field_bytes`)
- **Root Cause:** `csv_encode_field_bytes` computed `needs_q` against raw `field[i]`, then encoded bytes using `codec_get_u8(field, i)` (masking `& 255`) inside both `csv_encode_field_bytes` and `csv_utf8_step`. Non-byte integers congruent mod 256 to `,` (`300`), `"` (`290`), `\n` (`266`), or `\r` (`269`) bypassed `needs_q` and emitted unquoted delimiters, quotes, or row breaks into the CSV output (`csv_encode_field_u8([97, 300, 98], 44, 34) == "a,b"`), breaking RFC 4180 framing; non-byte UTF-8 continuations like `[195, 425]` forged `"é"`.
- **RED Failure Output:**
  ```
  FAIL: test "test_lz02_07_csv_no_non_byte_injection": test expression evaluated to false
  ```
- **Fix Summary:** Replaced `codec_get_u8` with `raw_at` in `csv_utf8_step` and `csv_encode_field_bytes`, explicitly mapping any non-byte `b0 < 0 || b0 > 255` (and any non-byte continuation) to `("?", 1)` per `csv_utf8_step`'s documented contract.
- **GREEN Verification:** `test_lz02_07_csv_no_non_byte_injection` passes (`ok: 12/12 tests passed`), and `src/codec/tests/csv_utf8_rtg_tests.zed` passes `1/1`.

---

### `LZ_02-8` — P1 — `CONFIRMED` (Fixed)
- **Location:** `src/codec/deflate/compress.zed:78` (`def_compress_stored_chunked`)
- **Root Cause:** `def_compress_stored_chunked([], max_chunk)` ran `while p < data.len` (0 iterations) and returned `[]`, violating both its own doc comment (`Empty input emits the canonical 5-byte final empty stored block [0x01, 0, 0, 0xFF, 0xFF]`) and RFC 1951 (`def_inflate([], 0, 16)` fails with `#badDeflate`).
- **RED Failure Output:**
  ```
  FAIL: test "test_lz02_08_deflate_stored_chunked_empty": test expression evaluated to false
  ```
- **Fix Summary:** Returned `[1, 0, 0, 255, 255]` directly when `data.len == 0` in `def_compress_stored_chunked`.
- **GREEN Verification:** `test_lz02_08_deflate_stored_chunked_empty` passes (`ok: 12/12 tests passed`).

---

### `LZ_02-9` — P1 — `CONFIRMED` (Fixed)
- **Location:** `src/codec/deflate_huff/bits.zed:67-80` (`def_bw_put_raw`)
- **Root Cause:** `def_bw_put_raw` shifted `bits` directly into `buf_in` without masking to the low `k` bits and without guarding `k <= 0`, contradicting its documented contract (`Appends the low k bits of bits`). Calling `def_bw_put(bw0, 255, 3)` followed by `def_bw_put(..., 0, 5)` emitted `255` instead of `7`, corrupting subsequent bits in the bitstream.
- **RED Failure Output:**
  ```
  FAIL: test "test_lz02_09_deflate_bit_writer_masks_high_bits": test expression evaluated to false
  ```
- **Fix Summary:** Short-circuited `if k <= 0 { (out_in, buf_in, cnt_in) }` and masked `masked = bitAnd(bits, shl(1, k) - 1)` before shifting into `buf_in`.
- **GREEN Verification:** `test_lz02_09_deflate_bit_writer_masks_high_bits` passes (`ok: 12/12 tests passed`).

---

### `LZ_02-10` — P1 — `CONFIRMED` (Fixed)
- **Location:** `src/codec/deflate_huff/dynamic.zed:107` (`def_decode_dyn_lens_raw`)
- **Root Cause:** Dynamic Huffman header decoding did not check RFC 1951 §3.2.7's requirement that end-of-block symbol `256` have a non-zero code length (`st.lens[256] > 0`). A malformed dynamic block with `lens[0] = 1, lens[256] = 0` followed by zero bytes was accepted at header parse time and inflated bogus output bytes until hitting `#limitExceeded`, whereas `zlib` rejects it immediately (`invalid code -- missing end-of-block`).
- **RED Failure Output:**
  ```
  FAIL: test "test_lz02_10_deflate_dynamic_missing_eob_rejected": test expression evaluated to false
  ```
- **Fix Summary:** Added `codec_get_u8(st.lens, 256) == 0` rejection returning `#badDeflate` before building the literal/length Huffman table in `def_decode_dyn_lens_raw`.
- **GREEN Verification:** `test_lz02_10_deflate_dynamic_missing_eob_rejected` passes (`ok: 12/12 tests passed`).

---

### `LZ_02-11` — P2 — `CONFIRMED` (Fixed)
- **Location:** `src/codec/deflate_huff/bits.zed:13` (`def_br_fill_raw`) & `src/codec/bzip2_dec/bits.zed:22` (`bz_br_fill_raw`)
- **Root Cause:** Both public bit-reader refill routines checked only `.p >= data.len`, allowing negative `pos < 0` or `cnt < 0` to fabricate zero bytes via `codec_get_u8(data, .p)` instead of failing closed (`#badDeflate` / `#badBzip2`).
- **RED Failure Output:**
  ```
  FAIL: test "test_lz02_11_bit_readers_reject_negative_pos_or_cnt": test expression evaluated to false
  ```
- **Fix Summary:** Guarded `if pos < 0 || cnt < 0` up front (and `.p < 0 || .p >= data.len` inside the refill loop) in both `def_br_fill_raw` and `bz_br_fill_raw`.
- **GREEN Verification:** `test_lz02_11_bit_readers_reject_negative_pos_or_cnt` passes (`ok: 12/12 tests passed`).

---

### `LZ_02-12` — P2 — `CONFIRMED` (Fixed)
- **Location:** `src/codec/archive_base.zed:123` (`archive_hash_rec` / `archive_hash_path`)
- **Root Cause:** `archive_hash_path` documents a positive 31-bit FNV-1a hash (`0..=2147483647`), masking every byte iteration with `2147483647`. On the empty path `[]` (0 iterations), it returned the unmasked 32-bit FNV offset basis `2166136261` (`> 2^31 - 1`), violating the 31-bit invariant.
- **RED Failure Output:**
  ```
  FAIL: test "test_lz02_12_archive_hash_path_empty_31bit": test expression evaluated to false
  ```
- **Fix Summary:** Masked the base case `if i >= path.len { bitAnd(h, 2147483647) }`, keeping all non-empty path hashes bit-identical while enforcing `0..=2147483647` on `[]`.
- **GREEN Verification:** `test_lz02_12_archive_hash_path_empty_31bit` passes (`ok: 12/12 tests passed`).

---

## 4. `zedc 0.9.1` Compiler Bug Minimal Reproducer (Rule 5)

During the audit of `src/codec/crc.zed:381` (and traced into sibling `src/codec/xz/vli_check.zed:46`), we isolated a **P0 codegen/lowering miscompilation in `zedc 0.9.1`**: an unannotated loop-carried variable initialized from a narrow refinement-typed value (e.g., `int[0..=255]` or a `bitOr`/`bitAnd` expression inferred to `int[0..=16383]`) is lowered to a narrow primitive carrier (`u8` / `u16`) without widening when the loop-body update steps outside that narrow range, silently truncating updates modulo `2^8` / `2^16`.

### Minimal Reproducer
```zed
local f_param(i: int[0..=255]) -> int {
    loop {
        initial k = 0;
        initial .lo = i;
        while k < 1;
        .lo' = bitXor(.lo, 3615952706);
        k' = k + 1;
    }.lo
}

local f_bitor(b0: int[0..=255], b1: int[0..=255]) -> int {
    loop {
        initial k = 0;
        initial .acc = bitOr(bitAnd(b0, 127), shl(bitAnd(b1, 127), 7));
        while k < 1;
        .acc' = bitOr(.acc, shl(12, 14));
        k' = k + 1;
    }.acc
}
```
- **Expected:** `f_param(1) == 3615952707`, `f_bitor(192, 154) == 200000`.
- **Observed on `zedc 0.9.1`:** `f_param(1) == 67` (`3615952707 & 0xFF`), `f_bitor(192, 154) == 3392` (`200000 & 0xFFFF`).
- **Workaround:** Adding explicit `: int` annotation (`initial .lo: int = i;`, `initial .acc: int = ...;`) yields exact `3615952707` and `200000`.

---

## 5. Out-of-Scope Findings (Not Edited by `lz_02`)

1. **`src/codec/xz/vli_check.zed:46`** (`xz_read_vli`):
   `initial .acc = bitOr(bitAnd(b0, 127), shl(bitAnd(b1, 127), 7));` triggers the `zedc 0.9.1` narrow-loop-carrier miscompilation above, truncating `.acc` to `u16` on 3+-byte `.xz` VLIs (e.g., `200000 -> 3392`, causing `src/codec/tests/xz_tests.zed::test_xz_vli_and_checks` to fail until annotated `initial .acc: int = ...;`). *(Observed already patched in working tree by sibling `src/codec/[n-z]*` worker; verified `xz_tests.zed` now passes `3/3`.)*
2. **`tests/const_stack_extra_tests.zed:39, 90, 260`**:
   - Lines `39` and `260`: imports and calls `main()` from `tests.const_stack.parity_driver`, failing `zedc test` with `E_MAIN_NOT_CALLABLE: main cannot be called directly`.
   - Line `90`: asserts `uleb128_max_bytes_for_u64(80000000000000000) == 10`, whereas `80000000000000000` (`2^56 < v < 2^63`) has exact canonical ULEB128 length `9`. Once `tests/const_stack_extra_tests.zed:90` is updated in lockstep, `WIRE_CONST[#varint9Max] -> 9223372036854775807` can also be added directly to `src/codec/const_stack/types.zed` and `uleb128_max_bytes_for_u64`.

---

## 6. Verification Summary

- **`zedc check` on all `34 / 34` files in `src/codec/[a-m]*`:** `0` errors.
- **`zedc test` (`ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`):**
  - `tests/helium_ldc/lz_02_rtg_tests.zed`: `ok: 12/12 tests passed`
  - `src/codec/tests/core_codec_tests.zed`: `ok: 5/5 tests passed`
  - `src/codec/tests/base_codec_tests.zed`: `ok: 3/3 tests passed`
  - `src/codec/tests/csv_utf8_rtg_tests.zed`: `ok: 1/1 tests passed`
  - `src/codec/tests/deflate_gzip_tests.zed`: `ok: 4/4 tests passed`
  - `src/codec/tests/bzip2_all_tests.zed`: `ok: 4/4 tests passed`
  - `src/codec/tests/lzma2_tests.zed`: `ok: 1/1 tests passed`
  - `src/codec/tests/lzma2_extra_tests.zed`: `ok: 2/2 tests passed`
  - `src/codec/tests/xz_tests.zed`: `ok: 3/3 tests passed`
  - `src/codec/tests/tar_all_tests.zed`: `ok: 2/2 tests passed`
  - `src/codec/tests/zip_all_tests.zed`: `ok: 3/3 tests passed`
  - `src/codec/tests/zip_extra_tests.zed`: `ok: 1/1 tests passed`
  - `src/codec/tests/rar_all_tests.zed`: `ok: 4/4 tests passed`
  - `tests/const_stack/const_stack_test.zed`: `ok: 6/6 tests passed`
  - `tests/compress_codec_test.zed`: `ok: 4/4 tests passed`
  - `tests/codec_audit_test.zed`: `ok: 7/7 tests passed`
  - `tests/codec_archive_test.zed`: `ok: 12/12 tests passed`
  - `tests/text_diag_test.zed`: `ok: 4/4 tests passed`
  - `tests/vfs_test.zed`: `ok: 10/10 tests passed`
- **Multi-tier AOT (`-O0` and `-O3`) & Valgrind:**
  - `zedc build -O0` + `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`: `PASS` (exit `0`).
  - `zedc build -O3` + `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`: `PASS` (exit `0`).
  - `valgrind --leak-check=full --show-leak-kinds=all --errors-for-leak-kinds=all --error-exitcode=99`: `ERROR SUMMARY: 0 errors from 0 contexts`, `in use at exit: 0 bytes in 0 blocks`.
- **External C-Library Differential Oracle Parity:**
  - CRC-32 IEEE (`0xCBF43926`), CRC-32 MSB/bzip2 (`0xFC891918`), CRC-64-ECMA-182 (`0x995DC9BB_DF1939FA`), Adler-32 (`0x091E01DE`) all match standard `"123456789"` check values bit-for-bit.
  - Round-trip interoperability verified both directions against Python C `zlib`, `gzip` (all RFC 1952 header flags + concatenated members), `libbz2` (levels 1/5/9 + concatenated streams + empty/1B/RLE-259/all-256B/multi-block), and `liblzma` (raw LZMA2 across varied `(lc, lp, pb)` tuples `(3,0,2)`, `(0,4,0)`, `(2,2,4)`, `(4,0,0)` + `.xz` `CHECK_CRC64`).

---

## Worker `lz_03` — `src/codec/[n-z]*`

### Libzed Full-Stack Audit Report — Worker `lz_03` (`src/codec/[n-z]*`)

- **Worktree:** `/home/luke/Work/libzed-helium-audit` (branch `helium/libzed-audit-20270102`, base HEAD `1e4c19e`)
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **Assigned Scope (READ & EDIT):** `src/codec/[n-z]*`
- **RTG Test File:** `tests/helium_ldc/lz_03_rtg_tests.zed`
- **Focus:** Phases 3.2, 5.1, 9.1(2) — archive/compression expansion bombs, VLQ/VINT/VLI/octal/ZIP64 caps & overflows, duplicate entry paths, parser differentials, truncation/trailing garbage, and fail-closed parse errors.

---

## 1. Exact Files Read (`15 / 15` in-scope production files)

Every production file matching `src/codec/[n-z]*` was read line-by-line in full:

1. `src/codec/rar.zed` (`144` LOC)
2. `src/codec/rar/rar4.zed` (`226` LOC)
3. `src/codec/rar/rar5_dec.zed` (`451` LOC)
4. `src/codec/rar/vint.zed` (`145` LOC)
5. `src/codec/rar_lzss.zed` (`296` LOC)
6. `src/codec/rar_lzss/encode.zed` (`135` LOC)
7. `src/codec/tar.zed` (`241` LOC)
8. `src/codec/tar/header.zed` (`371` LOC)
9. `src/codec/text_layers.zed` (`210` LOC)
10. `src/codec/xz.zed` (`228` LOC)
11. `src/codec/xz/block.zed` (`212` LOC)
12. `src/codec/xz/vli_check.zed` (`113` LOC)
13. `src/codec/zip.zed` (`436` LOC)
14. `src/codec/zip/headers.zed` (`362` LOC)
15. `src/codec/zip/pack.zed` (`87` LOC)

Supporting read-only files inspected to trace callers, contracts, and dependencies:
- `src/codec/archive.zed`, `src/codec/archive_base.zed`, `src/codec/crc.zed`, `src/codec/layer.zed`, `src/codec/base/rev_writer.zed`, `src/codec/base/text_enc.zed`, `src/codec/deflate.zed`, `src/codec/lzma2.zed`, `src/codec/lzma2/stream.zed`, `src/text/diag/render.zed`
- Existing test suites read: `src/codec/tests/{tar_all_tests,zip_all_tests,zip_extra_tests,rar_all_tests,xz_tests,core_codec_tests,csv_utf8_rtg_tests}.zed`, `tests/{codec_archive_test,codec_archive_test/cases,codec_audit_test}.zed`

---

## 2. Summary Counts

| Category | P0 | P1 | P2 | P3 | Total | Fixed | Deferred |
|---|---:|---:|---:|---:|---:|---:|---:|
| **In-scope `libzed` findings (`src/codec/[n-z]*`)** | 0 | 9 | 1 | 0 | **10** | **10** | **0** |
| **In-scope `zedc 0.9.1` compiler-triggered loop-widening bug (`LZ_03-11` / `LZ_03-C1`)** | 1 | 0 | 0 | 0 | **1** | **1** *(explicit `: int` loop annotation in `libzed`; compiler root cause documented below)* | **1** *(compiler fix in `zedc`)* |
| **Out-of-scope sibling findings** | 1 | 0 | 0 | 0 | **1** | *(sibling slice)* | *(out of scope)* |

- **All 11 confirmed findings (`LZ_03-1` .. `LZ_03-11`)** have dedicated Red-Then-Green regression tests in `tests/helium_ldc/lz_03_rtg_tests.zed`, witnessed **RED** prior to patching and **GREEN** after patching.
- **Additional phase-change & boundary smoke test (`test_lz03_12_text_predicates_and_phase_boundaries`)** verifies `text_layers` predicates, TAR `99/100/101`-byte ustar-to-GNU-longname phase boundary, and 20 KiB 3-byte-VINT RAR5 round-trip.

---

## 3. Confirmed Findings in Assigned Scope (`src/codec/[n-z]*`)

### `LZ_03-1` — Duplicate normalized entry paths accepted by `zip_open` / `zip_unpack` (breaks `ZipIndex` invariant & enables ZIP shadowing)
- **Severity:** `P1`
- **Classification:** `CONFIRMED`
- **Location:** `src/codec/zip.zed:59-85`, `src/codec/zip.zed:240-245`
- **Root Cause:** `zip_build_hash_buckets` unconditionally linearly probed to the next empty slot without checking whether an earlier entry already carried the exact same normalized path (`pm.path_hash == m.path_hash && codec_bytes_eq(pm.path, m.path)`). Archives containing duplicate file entries (`"a.txt"`, `"a.txt"`) or colliding file/directory entries (`"d"`, `"d/"`, both normalizing to `"d"`) were accepted by `zip_open` and `zip_unpack`, breaking the `ZipIndex` lookup invariant (`zip_lookup_index(zi, zi.metas[1].path) == 0 != 1`) and creating a classic check-vs-extract shadowing vulnerability.
- **RED Failure:**
  ```
  FAIL: test "test_lz03_1_zip_duplicate_paths_rejected": test expression evaluated to false
  ```
- **Fix Summary:** Updated `zip_build_hash_buckets` to check each occupied slot during the existing `O(1)` linear probe loop for exact `(path_hash, path)` equality and return `#badZip` fail-closed; propagated `#badZip` in `zip_open`.
- **GREEN Verification:** `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test --no-cache tests/helium_ldc/lz_03_rtg_tests.zed` -> `ok: 12/12 tests passed`.

---

### `LZ_03-2` — `zip_resolve_cd` OOB read, multi-disk ZIP64 bypass, unvalidated ZIP64 disk fields, and Central Directory overlapping ZIP64 EOCD
- **Severity:** `P1`
- **Classification:** `CONFIRMED`
- **Location:** `src/codec/zip/headers.zed:162-212`
- **Root Cause:** Four defects in public `zip_resolve_cd(data, eocd)`:
  1. No entry bounds guard (`eocd < 0 || 22 > data.len - eocd`): calling `zip_resolve_cd(eocd0, -1)` or `eocd == data.len` read OOB zeros via `codec_u16_le`/`codec_u32_le` and returned `(0, 0, 0)` instead of `#badZip`.
  2. Setting `disk_no = 0xFFFF`, `cd_disk = 0xFFFF`, or `disk_entries = 0xFFFF` while leaving `count32/sz32/off32` non-sentinel bypassed the ZIP64 branch completely instead of requiring ZIP64 Locator/EOCD resolution.
  3. Inside the ZIP64 branch, single-disk invariants on the ZIP64 Locator (`cd_disk == 0`, `total_disks <= 1`) and ZIP64 EOCD (`disk_no == 0`, `cd_disk == 0`, `z64_disk_entries == z64_total_entries`) were never checked.
  4. Central Directory bounds checked `off > loc_off || sz > loc_off - off` against `loc_off = eocd - 20` instead of `z64_off`, permitting a forged Central Directory to overlap the 56-byte ZIP64 EOCD record (`z64_off..loc_off`).
- **RED Failure:**
  ```
  FAIL: test "test_lz03_2_zip_resolve_cd_hardening": test expression evaluated to false
  ```
- **Fix Summary:** Added `eocd < 0 || 22 > data.len - eocd` guard; triggered ZIP64 resolution whenever any EOCD sentinel (`disk_no`, `cd_disk`, `disk_entries`, `count32`, `sz32`, `off32`) is set; validated single-disk fields in ZIP64 Locator (`eocd - 16`, `eocd - 4`) and ZIP64 EOCD (`z64_off + 16`, `+20`, `+24`); bounded `off <= z64_off && sz <= z64_off - off`.
- **GREEN Verification:** `test_lz03_2_zip_resolve_cd_hardening` + `src/codec/tests/zip_all_tests.zed` (`3/3`) pass.

---

### `LZ_03-3` — ZIP directory entries skip all LFH/span/size/encryption/filename validation, and `zip_parse_cd_entry` ignores non-zero `disk_number_start`
- **Severity:** `P1`
- **Classification:** `CONFIRMED`
- **Location:** `src/codec/zip.zed:107-112`, `src/codec/zip.zed:127-135`, `src/codec/zip.zed:160-185`, `src/codec/zip.zed:326-375`
- **Root Cause:**
  1. `zip_validate_local_spans` skipped all entries with `m.is_dir == true`, and `zip_extract_at` returned `codec_empty()` immediately for `m.is_dir` without validating `local_off`, LFH signature, LFH encryption flags, LFH filename match (`m.path ++ "/"`), or zero uncompressed size. An archive with a directory entry carrying non-zero `uncomp_size`, corrupt/OOB/overlapping `local_off`, encrypted LFH flags, or spoofed LFH filename (`"x/"` / `"../"`) succeeded silently.
  2. `zip_parse_cd_entry` ignored `disk_number_start` at CD offset `+34`, accepting multi-disk Central Directory entries.
- **RED Failure:**
  ```
  FAIL: test "test_lz03_3_zip_dir_lfh_and_disk_start": test expression evaluated to false
  ```
- **Fix Summary:** Rejected `disk_start != 0` and non-empty directory sizes (`is_dir && (uncomp_size != 0 || method == 0 && comp_size != 0)`) in `zip_parse_cd_entry`; included directory LFH spans in `zip_validate_local_spans`; enforced full LFH signature, encryption-flag, size, and `m.path ++ "/"` filename verification on directory entries in `zip_extract_at`.
- **GREEN Verification:** `test_lz03_3_zip_dir_lfh_and_disk_start` + `zip_all_tests.zed` + `zip_extra_tests.zed` + real Python `zipfile` directory archive all pass.

---

### `LZ_03-4` — `zip_extract_deflate` decompresses payload before enforcing `max_compression_ratio`
- **Severity:** `P1`
- **Classification:** `CONFIRMED`
- **Location:** `src/codec/zip.zed:295-318`
- **Root Cause:** When a caller invoked `zip_extract_at(zi, idx, tighter_limits)` with a stricter `max_compression_ratio` than `zip_open`, `zip_extract_deflate` allocated and ran `def_inflate` up to `min(m.uncomp_size, limits.max_uncompressed_bytes)` BEFORE checking `archive_ratio_ok(m.comp_size, ..., limits.max_compression_ratio)`.
- **RED Failure:**
  ```
  FAIL: test "test_lz03_4_zip_extract_deflate_pre_ratio_check": test expression evaluated to false
  ```
  *(Corrupted DEFLATE bytes under `max_compression_ratio: 2` returned `#badZip` from `def_inflate` instead of failing closed up-front with `#limitExceeded`.)*
- **Fix Summary:** Added `if !archive_ratio_ok(m.comp_size, m.uncomp_size, limits.max_compression_ratio) { #limitExceeded }` before slicing/calling `def_inflate`.
- **GREEN Verification:** `test_lz03_4_zip_extract_deflate_pre_ratio_check` + `zip_all_tests.zed` pass.

---

### `LZ_03-5` — `zip_pack_entry_fits` and `zip_pack_archive_fits` accept negative lengths/counts/offsets
- **Severity:** `P2`
- **Classification:** `CONFIRMED`
- **Location:** `src/codec/zip/pack.zed:19-30`
- **Root Cause:** Both public bounds predicates only checked upper limits (`<= u16Max`, `<= u32Max`), returning `true` for negative inputs (`-1`).
- **RED Failure:**
  ```
  FAIL: test "test_lz03_5_zip_pack_fits_rejects_negatives": test expression evaluated to false
  ```
- **Fix Summary:** Added `>= 0` lower-bound checks on every parameter of `zip_pack_entry_fits` and `zip_pack_archive_fits`.
- **GREEN Verification:** `test_lz03_5_zip_pack_fits_rejects_negatives` + `zip_all_tests.zed` pass.

---

### `LZ_03-6` — TAR header OOB false positives (`tar_block_is_zero`/`tar_verify_checksum`), `tar_parse_octal` trailing garbage after space, and `tar_make_header` >= 8 GiB silent wrap-around
- **Severity:** `P1`
- **Classification:** `CONFIRMED`
- **Location:** `src/codec/tar/header.zed:51-58`, `96-111`, `129-148`, `293-305`, `341-368`
- **Root Cause:**
  1. Public `tar_block_is_zero` and `tar_verify_checksum` lacked `pos < 0 || 512 > data.len - pos` guards; because `codec_get_u8` returns `0` out-of-bounds, `tar_block_is_zero([], 0)` returned `true` and `tar_verify_checksum(hdr.slice(0, 265), 0)` returned `true` on truncated headers. (`tar_join_ustar_name` similarly lacked a 512-byte bounds check.)
  2. `tar_parse_octal` exited its loop immediately (`done' = started`) upon the first space/NUL after digits, silently accepting trailing non-padding garbage like `"12 34\0"` or `"12 X\0"` as `10` (parser-differential hazard).
  3. `tar_make_header` unconditionally called `tar_write_octal(..., 12, sz)`, silently wrapping any `sz >= 8589934592` (`8^11 = 8 GiB`) modulo `8 GiB` to `"00000000000\0"` (`0`) with a valid checksum.
- **RED Failure:**
  ```
  FAIL: test "test_lz03_6_tar_header_bounds_octal_and_8gib": test expression evaluated to false
  ```
- **Fix Summary:** Added `pos < 0 || 512 > data.len - pos` guards to `tar_block_is_zero`, `tar_verify_checksum`, and `tar_join_ustar_name`; updated `tar_parse_octal` to reject any non-`TarPadByte` following trailing padding; added `local tar_write_base256` and routed `sz >= 8589934592` in `tar_make_header` through GNU base-256 so sizes up to `2^52 - 1` round-trip losslessly via `tar_parse_octal` (and `>= 2^52` fail closed instead of aliasing `0`).
- **GREEN Verification:** `test_lz03_6_tar_header_bounds_octal_and_8gib` + `src/codec/tests/tar_all_tests.zed` (`2/2`) pass.

---

### `LZ_03-7` — TAR single-zero-block smuggling differential, GNU `'L'` embedded-NUL truncation, and directory non-zero payload size
- **Severity:** `P1`
- **Classification:** `CONFIRMED`
- **Location:** `src/codec/tar.zed:74-78`, `116-126`, `148-151`
- **Root Cause:**
  1. `tar_step` terminated immediately (`done = true`) upon reading a single 512-byte zero block, silently ignoring any subsequent smuggled TAR entries (`[f1][512 zeros][f2][1024 zeros]`, where POSIX/GNU/Python `tarfile` skip a single zero block and extract `f2`) or unaligned trailing bytes.
  2. `tar_step_meta` decoded GNU `'L'` longnames via `archive_trim_nul`, truncating at the FIRST NUL byte so `"safe\0../x\0"` silently became `"safe"` instead of failing closed.
  3. `tar_step_entry` accepted directory entries (`tflag == '5'`) with non-zero `sz > 0`, silently discarding their payload without incrementing `total_bytes`.
- **RED Failure:**
  ```
  FAIL: test "test_lz03_7_tar_zero_tail_longname_nul_and_dir_size": test expression evaluated to false
  ```
- **Fix Summary:** Added `tar_tail_is_zero_blocks` verifying that all remaining bytes after a zero sentinel block are 512-byte aligned and zero; added `tar_trim_trailing_nuls` for GNU `'L'` payloads so embedded NULs reach `archive_validate_path` and fail closed with `#unsafeArchivePath`; rejected `is_dir && sz != 0` with `#badTar`.
- **GREEN Verification:** `test_lz03_7_tar_zero_tail_longname_nul_and_dir_size` + `tar_all_tests.zed` + real Python `tarfile` 10 KiB zero-padded PAX tar all pass.

---

### `LZ_03-8` — `rar5_unpack_huff_lzss` ignores `bflags & 7` (`last_b`), trailing garbage bytes, and non-zero padding bits; `rar5_build_lzss_hdr` accepts negative `body_sz` / invalid `rem_bits`
- **Severity:** `P1`
- **Classification:** `CONFIRMED`
- **Location:** `src/codec/rar_lzss.zed:192-230`, `278-283`; `src/codec/rar_lzss/encode.zed:18-24`
- **Root Cause:**
  1. `rar5_unpack_huff_lzss` never checked `last_b = bitAnd(bflags, 7)` (valid bits in final byte minus 1) and never checked `cur.pos == cur.end_pos`, `cur.cnt == 7 - last_b`, or `cur.buf == 0` after decoding EOB (`257`), allowing arbitrary trailing garbage bytes, forged `last_b` flags, and smuggled non-zero padding bits inside compressed RAR5 LZSS blocks.
  2. Public `rar5_build_lzss_hdr(body_sz, rem_bits)` did not reject `body_sz < 0` (wrapping negative two's complement into a huge u16) or `rem_bits < 0 || rem_bits > 7` (corrupting `bflags` bits `3..7` via unmasked `bitOr`).
- **RED Failure:**
  ```
  FAIL: test "test_lz03_8_rar_lzss_trailing_and_hdr_bounds": test expression evaluated to false
  ```
- **Fix Summary:** Passed `bitAnd(bflags, 7)` into `rar5_decode_lzss_syms` and verified `st.cur.pos == st.cur.end_pos && st.cur.cnt == 7 - last_b && st.cur.buf == 0` on EOB; added `body_sz < 0 || rem_bits < 0 || rem_bits > 7 -> #limitExceeded` in `rar5_build_lzss_hdr`.
- **GREEN Verification:** `test_lz03_8_rar_lzss_trailing_and_hdr_bounds` + `src/codec/tests/rar_all_tests.zed` (`4/4`) pass.

---

### `LZ_03-9` — RAR5 & RAR4 ENDARC validation bypass (`NEXT_VOLUME`, extra crypt, trailing data), RAR5 unknown `unp_size` (`fflags & 8`), and non-empty directory payloads
- **Severity:** `P1`
- **Classification:** `CONFIRMED`
- **Location:** `src/codec/rar/rar5_dec.zed:178-190`, `398-400`, `429-448`; `src/codec/rar/rar4.zed:80-86`, `178-180`, `209-224`
- **Root Cause:**
  1. RAR5 `htype == 5` (ENDARC) returned `(hend, entries, tot_u, true, 0)` without validating `hflags & 24` (split flags), `hflags & 2` (illegal data area), optional extra area encryption/framing, mandatory `endarc_flags` vint, or `EFL_NEXT_VOLUME` (`endarc_flags & 1` split-archive continuation), and `rar5_unpack` ignored trailing bytes after ENDARC (`st.p != data.len`).
  2. RAR5 file header ignored `fflags & 8` (unpacked size unknown, undermining anti-bomb checks) and accepted `is_dir == true` with non-zero `data_sz` / `unp_sz` or non-zero `fcrc`.
  3. RAR4 `ENDARC` (`htype == 123`) ignored `ENDARC_NEXT_VOLUME` (`hflags & 1`), `rar4_unpack` ignored trailing bytes after `ENDARC`, and `rar4_parse_file` accepted directories with non-zero `pack_sz` / `unp_sz`.
- **RED Failure:**
  ```
  FAIL: test "test_lz03_9_rar_endarc_unknown_size_and_dir_payload": test expression evaluated to false
  ```
- **Fix Summary:** Added `rar5_validate_endarc` enforcing split flags, extra-area encryption, mandatory `endarc_flags`, and `EFL_NEXT_VOLUME`; rejected trailing bytes after RAR5/RAR4 ENDARC; rejected RAR5 `fflags & 8` (`#unsupportedRarMethod`); rejected RAR5/RAR4 directory entries with non-zero packed/unpacked sizes (`#badRar`) or RAR5 directory bad CRC (`#corruptChecksum`); rejected RAR4 `ENDARC` `hflags & 1` (`#unsupportedRarMethod`).
- **GREEN Verification:** `test_lz03_9_rar_endarc_unknown_size_and_dir_payload` + `rar_all_tests.zed` (`4/4`) pass.

---

### `LZ_03-10` — `xz_decode_block` and `xz_verify_index_and_footer` public entrypoints miss `byte0 == 0x00`, `max_out < 0`, `0x00` index indicator, and length-mismatch guards
- **Severity:** `P1`
- **Classification:** `CONFIRMED`
- **Location:** `src/codec/xz/block.zed:86-92`, `170-176`
- **Root Cause:**
  1. Public `xz_decode_block` computed `hdr_len = (codec_get_u8(data, pos) + 1) * 4` without rejecting `pos >= data.len`, `max_out < 0`, or `byte0 == 0` (`hdr_len = 4`, illegal under `.xz` v1.0.4 where block headers are `8..=1024` bytes), returning `#corruptChecksum` on `[0, 1, 0, 0]` and `#limitExceeded` on `max_out < 0` instead of `#badXz`.
  2. Public `xz_verify_index_and_footer` skipped straight to `idx_start + 1` without checking `idx_start < data.len && codec_get_u8(data, idx_start) == 0` (accepting non-zero indicator bytes when CRC-32 matched) or `unpads.len == uncomps.len`.
- **RED Failure:**
  ```
  FAIL: test "test_lz03_10_xz_block_and_index_direct_guards": test expression evaluated to false
  ```
- **Fix Summary:** Added explicit fail-closed `#badXz` entry guards in `xz_decode_block` and `xz_verify_index_and_footer`.
- **GREEN Verification:** `test_lz03_10_xz_block_and_index_direct_guards` + `src/codec/tests/xz_tests.zed` (`3/3`) pass.

---

### `LZ_03-11` / `LZ_03-C1` — **Underlying `zedc 0.9.1` Compiler Miscompilation (`P0`)** impacting `rar_read_vint` (`src/codec/rar/vint.zed:79`) and `xz_read_vli` (`src/codec/xz/vli_check.zed:45`)
- **Severity:** `P0` (compiler miscompilation; silently corrupts all 3+-byte RAR5 vints and `.xz` VLIs `>= 65536` modulo `65536`!)
- **Classification:** `CONFIRMED` (**Compiler bug in `zedc 0.9.1`**, mitigated cleanly in `libzed` with idiomatic `: int` loop-state annotations matching `initial .p: int[0..]`)
- **Locations:**
  - In-scope: `src/codec/rar/vint.zed:79`, `src/codec/xz/vli_check.zed:45`
  - Out-of-scope sibling: `src/codec/crc.zed:335` (`crc64_step_entry`, `initial .lo = i` where `i: int[0..=255]`)
- **Root Cause (in `zedc 0.9.1`):** When an unannotated `loop` state variable (`initial .acc = expr`) is initialized from an expression with a narrow refined integer range (`int[0..=16383]` -> `u16` carrier, or `int[0..=255]` -> `u8` carrier) and updated inside the loop body via bitwise operations (`bitOr`, `bitXor`, `shl`) whose result exceeds that narrow carrier, `zedc 0.9.1` **fails to widen the loop-carried variable's primitive carrier before loop-header lowering** at **both `-O0` and `-O3`**. Every loop iteration silently truncates the updated value modulo `65536` (for `u16`) or `256` (for `u8`):
  - `rar_read_vint([192, 154, 12], 0, 3)` returned `3392` (`200000 & 0xFFFF`) instead of `200000`.
  - `xz_read_vli([192, 154, 12], 0, 3)` returned `3392` instead of `200000`.
  - Baseline unmodified suites failed on HEAD (`1e4c19e`): `src/codec/tests/xz_tests.zed` (`test_xz_vli_and_checks`), `src/codec/tests/rar_all_tests.zed` (`test_rar_vint_and_lzss`), and `tests/codec_archive_test.zed` (`test_codec_checksums`).
- **Minimal Standalone `zedc 0.9.1` Compiler Reproducer (fails at BOTH `-O0` and `-O3`):**
  ```zed
  // Expected: 200000. Observed under zedc 0.9.1 (-O0 and -O3): 3392 (truncated mod 65536).
  repro_vli(b0: int[0..=255], b1: int[0..=255], b2: int[0..=255]) -> int {
      loop {
          initial .acc = bitOr(bitAnd(b0, 127), shl(bitAnd(b1, 127), 7));
          initial sh = 14;
          initial done = false;
          while !done;
          .acc' = bitOr(.acc, shl(bitAnd(b2, 127), max(0, sh)));
          done' = true;
          sh' = sh + 7;
      }.acc
  }
  // repro_vli(192, 154, 12) == 3392 (BUG); adding `initial .acc: int = ...` yields 200000.
  ```
- **RED Failure (before `: int` annotation):**
  ```
  FAIL: test "test_lz03_11_vli_vint_multibyte_boundaries": test expression evaluated to false
  FAIL: test "test_xz_vli_and_checks": test expression evaluated to false
  FAIL: test "test_rar_vint_and_lzss": test expression evaluated to false
  ```
- **Fix Summary:** Annotated `initial .acc: int = ...` in `src/codec/rar/vint.zed:79` and `src/codec/xz/vli_check.zed:45` (consistent with existing `initial .p: int[0..] = ...` on line 43 of `vli_check.zed`), restoring full 63-bit (`0 ..= 2^63 - 1`) accuracy across all RAR5 vints and `.xz` VLIs while filing the minimal compiler reproducer for the `zedc` team to fix loop-header bitwise widening.
- **GREEN Verification:** `test_lz03_11_vli_vint_multibyte_boundaries`, `src/codec/tests/xz_tests.zed` (`3/3`), `src/codec/tests/rar_all_tests.zed` (`4/4`), and 20 KiB 3-byte-VINT RAR5 round-trip all pass.

---

## 4. Out-of-Scope Sibling Findings (Not Edited by `lz_03`)

- **`src/codec/crc.zed:335` (`P0`, sibling slice `src/codec/[a-m]*`):** `crc64_step_entry(i: int[0..=255])` had `initial .lo = i;` (unannotated, hitting `zedc 0.9.1` compiler bug `LZ_03-C1` and truncating `.lo` to `u8`, breaking CRC64-ECMA compatibility with real `/usr/bin/xz` and causing `test_codec_checksums` to fail on base HEAD `1e4c19e`). Observed already fixed by the `a-m` codec sibling worker in the shared worktree (`initial .lo: int = i;`), restoring real liblzma `.xz` CRC64 interoperability (`xz_decode` against `lzma.compress(..., check=CHECK_CRC64)` now succeeds bit-for-bit).

---

## 5. Verification Matrix & Logged Command Outputs

### 5.1 Type-Check (`zedc check`) — `16 / 16` PASS
All 15 in-scope production files (`src/codec/[n-z]*`) + `tests/helium_ldc/lz_03_rtg_tests.zed` pass `zedc check` cleanly with zero warnings/errors.

### 5.2 Formatting (`zedc fmt --check`) — `13 / 13` PASS
All 12 modified production files + `tests/helium_ldc/lz_03_rtg_tests.zed` report `ok: formatted cleanly`.

### 5.3 Unit & RTG Test Suites (`zedc test --no-cache`, `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`) — `42 / 42` PASS
```
tests/helium_ldc/lz_03_rtg_tests.zed: ok: 12/12 tests passed
src/codec/tests/tar_all_tests.zed: ok: 2/2 tests passed
src/codec/tests/zip_all_tests.zed: ok: 3/3 tests passed
src/codec/tests/zip_extra_tests.zed: ok: 1/1 tests passed
src/codec/tests/rar_all_tests.zed: ok: 4/4 tests passed
src/codec/tests/xz_tests.zed: ok: 3/3 tests passed
src/codec/tests/core_codec_tests.zed: ok: 5/5 tests passed
tests/codec_archive_test.zed: ok: 12/12 tests passed
```

### 5.4 `-O0` vs `-O3` Parity, Valgrind `0/0`, Host-Tool Interop & Mutation Fuzz Sweep
Built and executed an AOT harness exercising all 11 RTG tests, real host-tool archives (Python 3.15 `tarfile` 10 KiB PAX tar, Python `zipfile` dir/Stored/Deflate, Info-ZIP `zip -` streamed data descriptor, XZ Utils 5.8.3 CRC32/CRC64/19.2 KiB streams), 512 truncation/bit-flip fuzz mutations across TAR/ZIP/RAR5/XZ, and a 20 KiB 3-byte-VINT RAR5 round-trip:
- **`-O0` vs `-O3` output parity:** Bit-identical (`rtg=1 tar=3 zip=3 ddz=1 xz32=15 xz64=15 xzbig=-3 fuzz=513`, where `xzbig=-3` confirms the default 100x anti-bomb ratio cap tripped cleanly on the 137x `140 B -> 19200 B` LZMA2 stream).
- **Valgrind (`-O0` AND `-O3` with `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`):**
  ```
  in use at exit: 0 bytes in 0 blocks
  ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
  ```

---

## Worker `lz_04` — `src/graph/`

### Libzed Full-Stack Audit Report — Worker `lz_04` (`src/graph/`)

- **Scope:** `src/graph/` (strictly disjoint read/edit ownership)
- **Repository:** `/home/luke/Work/libzed-helium-audit` (branch `helium/libzed-audit-20270102`, base `1e4c19e`)
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **RTG Test Suite:** `tests/helium_ldc/lz_04_rtg_tests.zed`
- **Audit Focus:** Phases 4.6, 9.1(2), 11.1 (equal-rigor stdlib certification — Rule 0.11): `O(n log n)` / `O(V + E)` scaling & CoW elimination, integer overflow/truncation in distances/keys/values/indices, cycle/disconnected/empty/singleton termination, negative weights, wire/spatial bounds validation, and `-O0`/`-O3`/Valgrind `0/0` parity.

---

## 1. Files Read (`35 / 35` in `src/graph/`)

Every file in `src/graph/` was read line-by-line (6,069 lines total):

1. `src/graph/README.md` (324 lines)
2. `src/graph/types.zed` (85 lines)
3. `src/graph/heap.zed` (25 lines)
4. `src/graph/csr.zed` (242 lines)
5. `src/graph/adj.zed` (109 lines)
6. `src/graph/graph.zed` (98 lines)
7. `src/graph/traversal.zed` (127 lines)
8. `src/graph/shortest_path.zed` (288 lines)
9. `src/graph/apsp.zed` (237 lines)
10. `src/graph/mst.zed` (245 lines)
11. `src/graph/scc_topo.zed` (116 lines)
12. `src/graph/connectivity.zed` (385 lines)
13. `src/graph/flow_match.zed` (441 lines)
14. `src/graph/centrality.zed` (304 lines)
15. `src/graph/community.zed` (165 lines)
16. `src/graph/centrality_flow.zed` (262 lines)
17. `src/graph/cyclic_arena_ffi.zed` (479 lines)
18. `src/graph/bench_pmu.zed` (180 lines)
19. `src/graph/bench_centrality_flow_pmu.zed` (228 lines)
20. `src/graph/tests_paths.zed` (261 lines)
21. `src/graph/tests_struct.zed` (173 lines)
22. `src/graph/tests_network.zed` (201 lines)
23. `src/graph/tests_centrality_flow.zed` (236 lines)
24. `src/graph/tests/core_structures_tests.zed` (300 lines)
25. `src/graph/tests/paths_traversal_tests.zed` (116 lines)
26. `src/graph/tests/structure_tests.zed` (73 lines)
27. `src/graph/tests/network_flow_tests.zed` (82 lines)
28. `src/graph/tests/cyclic_arena_ffi_tests.zed` (167 lines)
29. `src/graph/tests/existing_suites_tests.zed` (84 lines)
30. `src/graph/tests/bench_pmu_tests.zed` (6 lines)
31. `src/graph/tests/bench_cf_pmu_tests.zed` (6 lines)
32. `src/graph/tests/tests_paths_entry_tests.zed` (6 lines)
33. `src/graph/tests/tests_struct_entry_tests.zed` (6 lines)
34. `src/graph/tests/tests_network_entry_tests.zed` (6 lines)
35. `src/graph/tests/tests_cf_entry_tests.zed` (6 lines)

**Read-only dependency files traced:** `src/lib.zed`, `zed.manifest`, `src/core/ds/arrays.zed`, `src/core/ds/union_find.zed`, `src/core/bytes_util.zed`, `src/collections/binary_heap.zed`, `src/collections/robin_hood.zed`, `src/collections/robin_hood_core.zed`, `src/collections/keyed_graph_backlinks.zed`, `src/algo/graph/csr.zed`, `src/algo/graph/scc.zed`, `src/algo/graph/topo.zed`, `src/sys/arch/os/text16.zed`, `src/sys/pmu.zed`, `tests/cyclic_arena_ffi_test.zed`.

---

## 2. Summary Counts

| Severity | Confirmed (In-Scope) | Fixed | Deferred | False Positive (Investigated) | Out-of-Scope Reported |
|---|---:|---:|---:|---:|---:|
| **P0** | 1 | 1 | 0 | 0 | 0 |
| **P1** | 4 | 4 | 0 | 1 | 2 |
| **P2** | 0 | 0 | 0 | 0 | 1 |
| **P3** | 0 | 0 | 0 | 0 | 0 |
| **Total** | **5** | **5** | **0** | **1** | **3** |

---

## 3. In-Scope Findings (`src/graph/`)

### `LZ_04-1` — Hopcroft-Karp `O(N^2)` CoW Storm on Long Augmenting Paths
- **Severity:** `P1` (Algorithmic / Scalability cliff — violates Phase 11.1 `1x -> 8x <= 9.5x` gate)
- **Location:** `src/graph/flow_match.zed:356-364` (`hk_dfs_augment`)
- **Classification:** `CONFIRMED` (FIXED)
- **Root Cause:**
  In `hk_dfs_augment`, line 356 updates the explicit DFS edge-cursor stack via `se1 = set_int(se, top, ei + 1)`. Inside the `if u2 == INVALID_IDX { if du + 1 == dist_nil { .pv' = .pv.push(v); .found' = true; } }` branch, `se'` was NOT assigned `se1`, causing the loop to implicitly carry forward the pre-mutation `se` binding. This kept `se` alive at `RC = 2` across `set_int(se, top, ei + 1)` on **every single edge step**, forcing a full `O(|se|)` array clone on every DFS edge inspection (`O(L^2)` per augmenting path of length `L`).
- **Observed RED Failure:**
  - `ZED_PROFILE_COW=1` on `test_lz04_1_hopcroft_karp_long_path` (`N=100` + `N=400`):
    ```
    COW Profile: arr_set=1500 (1372000B) arr_push=0 (0B) box=0 (0B) box_take_shared=0
    ```
  - Hardware-PMU `1x -> 8x` scaling (`N=200` vs `N=1600` length-`N` augmenting path, Core-0 `perf stat -e instructions:u`):
    ```
    N= 200:  3,506,526 instructions:u | COW Profile: arr_set=600  (324800B)
    N=1600: 132,527,760 instructions:u | COW Profile: arr_set=4800 (20518400B)
    1x -> 8x ratio: 37.80x instructions (FAILS <= 9.5x gate), 63.17x CoW bytes (O(N^2))
    ```
- **Fix Summary:**
  Added `se' = se1;` in the `if du + 1 == dist_nil` arm of `hk_dfs_augment` (`src/graph/flow_match.zed:361`), consuming `se` uniquely (`RC == 1`) across all branches.
- **GREEN Verification:**
  - `ZED_PROFILE_COW=1 ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_04_rtg_tests.zed`:
    `test_lz04_1_hopcroft_karp_long_path`: `COW Profile: arr_set=2 (4016B)` (down from `1500 (1,372,000B)`).
  - Hardware-PMU `1x -> 8x` scaling (`N=200` vs `N=1600`, Core-0 `perf stat -e instructions:u`):
    ```
    N= 200:  1,198,946 instructions:u | COW Profile: arr_set=1 (1608B)
    N=1600: 10,108,861 instructions:u | COW Profile: arr_set=1 (12808B)
    1x -> 8x ratio: 8.43x instructions (PASSES <= 9.5x gate; 13.1x faster, 1,602x less CoW traffic)
    ```

---

### `LZ_04-2` — Silent 32-Bit Truncation / Corruption of 64-Bit Integer Keys & Values in `cyclic_arena_ffi`
- **Severity:** `P0` (Silent data corruption / lossless round-trip failure)
- **Location:** `src/graph/cyclic_arena_ffi.zed:109, 142-155, 368-378` (`push_le32`, `encode_key_fields`, `encode_val_fields`, `decode_node_entry`)
- **Classification:** `CONFIRMED` (FIXED)
- **Root Cause:**
  Although each 48-byte `ZCG1` node descriptor already allocates two contiguous 32-bit words for keys (`#keyA` at offset 8, `#keyB` at offset 12 = 64 bits) and two contiguous 32-bit words for values (`#valA` at offset 20, `#valB` at offset 24 = 64 bits), `encode_key_fields` and `encode_val_fields` wrote integer keys/values into a single 32-bit word (`keyA`/`valA`) and hardcoded `keyB = 0`, `valB = 0`, while `push_le32` only added `2^32` once for `v < 0`. Any `int` key or value outside `[-2^31, 2^31 - 1]` (e.g., `5000000000`, `-5000000000`, `2^32`, `INT64_MAX`, `INT64_MIN`) was silently truncated modulo `2^32` on export, corrupting payloads and causing distinct keys like `0` and `4294967296` to collide and fail `cyclic_arena_import` with `#invariantViolation`.
- **Observed RED Failure:**
  ```
  PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_04_rtg_tests.zed
  FAIL: test "test_lz04_2_cyclic_arena_int64_roundtrip": test expression evaluated to false
  ```
- **Fix Summary:**
  - Updated `push_le32` to `push_u32_le(buf, v mod CAF_LE32[#wrap])` (exact Euclidean mod `2^32`).
  - Encoded signed 64-bit little-endian two's-complement `(lo = v mod 2^32, hi = (v - lo) div 2^32)` across the existing `(keyA, keyB)` and `(valA, valB)` words in `encode_key_fields` and `encode_val_fields`.
  - Added `read_i64_pair` to reconstruct `read_le32(buf, off_b) * 2^32 + read_u32_le(buf, off_a)` in `decode_node_entry`.
  - Keeps the exact 48-byte `ZCG1` node descriptor layout and zero-cost C11 `int64_t` ABI.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_04_rtg_tests.zed` -> `ok: 7/7 tests passed` (plus `src/graph/tests/cyclic_arena_ffi_tests.zed` `3/3` and `tests/cyclic_arena_ffi_test.zed` `5/5`).

---

### `LZ_04-3` — `cyclic_arena_import` Rejects Valid Sparse `KeyedGraph`s Exported by `cyclic_arena_export`
- **Severity:** `P1` (Broken round-trip contract on valid sparse/recycled-slot `KeyedGraph`)
- **Location:** `src/graph/cyclic_arena_ffi.zed:228, 258` (`cyclic_arena_export`, `cyclic_arena_alloc`) vs `validate_header:301`
- **Classification:** `CONFIRMED` (FIXED)
- **Root Cause:**
  `validate_header` enforces the DoS memory-amplification guard `sc > buf.len -> #oomGuard`, while `cyclic_arena_export` wrote `cap = g.entries.len` whenever `g.live_count > 0` (only compacting the `v_cnt == 0` special case). Whenever a valid `KeyedGraph` had sparse recycled slots with `g.entries.len > cyclic_arena_byte_size(live_count, edge_count, str_bytes)` (e.g., 200 nodes inserted, 199 removed -> `slot_cap = 200`, `buf.len = 112`; or 250 inserted, 248 removed with 3 edges -> `slot_cap = 250`, `buf.len = 208`), `cyclic_arena_export` produced a buffer that `cyclic_arena_import` and `cyclic_arena_validate` immediately rejected with `#oomGuard`.
- **Observed RED Failure:**
  ```
  FAIL: test "test_p05_caf_sparse_roundtrip": test expression evaluated to false
  FAIL: test "test_lz04_3_cyclic_arena_sparse_compaction": test expression evaluated to false
  ```
- **Fix Summary:**
  - In `cyclic_arena_export`, when `raw_cap > total_bytes`, compact live slots densely into `0..<v_cnt` via an `O(raw_cap)` slot-mapping array `smap`, remapping node descriptor `slot`, outgoing `target_slot`, and backlink `owner_slot` while preserving all intra-node indices (`bl_idx`, `out_idx`), keys, values, and invariants. Normal sparse graphs (`raw_cap <= total_bytes`) keep `smap = []` and preserve exact original slot indices.
  - Updated `cyclic_arena_alloc` to read `slot_cap` from the exported header (`read_le32(bytes, CAF_HDR_OFF[#slotCap])`) so `CyclicArenaHandle.slot_cap` always matches `cyclic_arena_header_counts`.
  - Preserves the `sc > buf.len -> #oomGuard` DoS guard on untrusted inputs.
- **GREEN Verification:**
  `test_lz04_3_cyclic_arena_sparse_compaction` (`250 -> 2` cyclic+self-loop, `250 -> 1` singleton sparse, and `3 -> 2` preserved sparse) -> PASS (`ok: 7/7 tests passed`); `src/graph/tests/cyclic_arena_ffi_tests.zed` (`e_oom_len`) -> `ok: 3/3 tests passed`; `tests/cyclic_arena_ffi_test.zed` -> `ok: 5/5 tests passed`.

---

### `LZ_04-4` — Spatial / Wire Validation Gaps in Untrusted `ZCG1` Arena Decoder
- **Severity:** `P1` (Fail-closed boundary hardening — Phase 9.1(2))
- **Location:** `src/graph/cyclic_arena_ffi.zed:285-386, 460` (`validate_header`, `decode_outs`, `decode_bls`, `decode_node_entry`, `cyclic_arena_import`)
- **Classification:** `CONFIRMED` (FIXED)
- **Root Cause:**
  1. Non-byte integers (`b < 0 || b > 255`) in untrusted `buf: [int]` were silently masked via `bitAnd(..., 255)` inside `read_u32_le`.
  2. Header `flags` (`offset 44`) and trailing reserved header words (`offsets 48, 52, 56, 60`) were completely unchecked.
  3. `decode_outs` and `decode_bls` checked range `[lo, hi]` without checking 8-byte record alignment `(off - lo) mod 8 == 0`, allowing misaligned cross-record reads inside the edge/backlink pools.
  4. `decode_node_entry` ignored `CAF_NODE_OFF[#reserved]` (offset 44) and `valB` on `#boolVal`.
- **Observed RED Failure:**
  ```
  FAIL: test "test_lz04_4_cyclic_arena_strict_validation": test expression evaluated to false
  ```
- **Fix Summary:**
  - Added `bytes_in_range(buf, lo, hi)`: validates header bytes `0..<64` in `O(1)` inside `validate_header` (keeping `cyclic_arena_header_counts` strictly `O(1)`) and body bytes `64..<buf.len` in `cyclic_arena_import`.
  - Validated `flags == CAF_FMT[#flagsReloc]` and reserved header words `48, 52, 56, 60 == 0` in `validate_header`.
  - Enforced `(off - lo) mod CAF_SIZE[#edgeRec] == 0` in `decode_outs` and `decode_bls`.
  - Enforced `resv == 0` and `vb == 0` (for `#boolVal`) in `decode_node_entry`.
- **GREEN Verification:**
  `test_lz04_4_cyclic_arena_strict_validation` (10 adversarial mutation checks) -> PASS (`ok: 7/7 tests passed`).

---

### `LZ_04-5` — All 6 Standalone Test/Bench Drivers & All 6 Entry Coverage Tests Fail to Compile Under `zedc 0.9.1`
- **Severity:** `P1` (Broken documented `zedc run` drivers and 6/12 `src/graph/tests/` suites)
- **Locations:**
  - `src/graph/tests_paths.zed:254`, `src/graph/tests_struct.zed:173`, `src/graph/tests_network.zed:199`, `src/graph/tests_centrality_flow.zed:228`, `src/graph/bench_pmu.zed:172`, `src/graph/bench_centrality_flow_pmu.zed:219`
  - `src/graph/tests/tests_paths_entry_tests.zed:3`, `src/graph/tests/tests_struct_entry_tests.zed:3`, `src/graph/tests/tests_network_entry_tests.zed:3`, `src/graph/tests/tests_cf_entry_tests.zed:3`, `src/graph/tests/bench_pmu_tests.zed:3`, `src/graph/tests/bench_cf_pmu_tests.zed:3`
  - `src/graph/README.md:287-292` (lockstep doc update)
- **Classification:** `CONFIRMED` (FIXED)
- **Root Cause:**
  All 6 standalone drivers declared `main() -> bool`, which `zedc 0.9.1` rejects fail-closed (`unsupported return type bool for executable entry main`), and all 6 entry coverage test wrappers imported and called `main()` directly, which `zedc 0.9.1` rejects with `E_MAIN_NOT_CALLABLE`.
- **Observed RED Failure:**
  ```
  $ zedc run src/graph/tests_paths.zed
  error: check error: unsupported return type `bool` for executable entry `main` (expected `int`, `()`, or `int | () | #atom`)
  $ zedc test src/graph/tests/tests_paths_entry_tests.zed
  check error: [src.graph.tests.tests_paths_entry_tests] E_MAIN_NOT_CALLABLE: `main` cannot be called directly
  ```
- **Fix Summary:**
  Extracted `run_all() -> bool` in each of the 6 driver modules, changed each `main() -> int = if run_all() { 0 } else { 1 };`, updated all 6 `src/graph/tests/*_entry_tests.zed` / `bench_*_pmu_tests.zed` wrappers to invoke `run_all()`, and updated `src/graph/README.md` in lockstep.
- **GREEN Verification:**
  - All 34 `.zed` files in `src/graph/` pass `zedc check`.
  - All 12/12 test files in `src/graph/tests/` pass `zedc test` with `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`.
  - All 6/6 standalone drivers pass `zedc run`, `-O0` build+run, `-O3` build+run, and Valgrind `0/0`.

---

### `LZ_04-6` — Suspected CoW Aliasing in `cyclic_arena_ffi.zed:424` (`decode_body`)
- **Severity:** `P1` (Candidate)
- **Location:** `src/graph/cyclic_arena_ffi.zed:424` (`.es' = .es.set(slot, entry) else #outOfBounds -> @sentinel .es;`)
- **Classification:** `FALSE POSITIVE` (in `src/graph/`; real root cause traced to out-of-scope `src/collections/robin_hood_core.zed:39`!)
- **Evidence:**
  Isolating `cyclic_arena_import` on an 800-node string-keyed `ZCG1` arena (bypassing `rh_insert`) produced `COW Profile: arr_set=0 (0B)` at **both** `ZED_OPT_LEVEL=0` and `ZED_OPT_LEVEL=3`, and `8.71x` PMU scaling at `1x -> 8x` (`100 -> 800`). The `39.3 MB` `-O0` CoW explosion observed during integer-keyed `cyclic_arena_import` (`N = 800`) originated 100% inside out-of-scope `rh_core_set` (`src/collections/robin_hood_core.zed:39`), documented in Section 5 below.

---

## 4. Hardware-PMU `1x -> 8x` Scaling, CoW & Valgrind `0/0` Certification

All measurements taken on isolated Core-0 (`taskset -c 0 perf stat -e instructions:u`) with `-O3` native binaries (`zedc build`) and `ZED_PROFILE_COW=1 ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`:

| Kernel / Subsystem | `1x` Size | `8x` Size | `1x` Insns | `8x` Insns | `1x -> 8x` Ratio | `8x` CoW `arr_set` | Status |
|---|---:|---:|---:|---:|---:|---|---|
| `csr_build` (undir) | 500 | 4000 | 616,543 | 5,653,938 | **9.17x** | `1 (32 KB)` | PASS |
| `csr_reverse` | 4000 | 32000 | 9,117,567 | 74,260,941 | **8.14x** | `2 (512 KB)` | PASS |
| `adj_add_edge` + `adj_to_csr` + `csr_to_adj` | 500 | 4000 | 867,593 | 8,009,849 | **9.23x** | `1 (32 KB)` | PASS |
| `bfs` + `dfs` | 500 | 4000 | 1,907,474 | 17,165,022 | **9.00x** | `1 (32 KB)` | PASS |
| `dijkstra` | 500 | 4000 | 4,372,776 | 36,075,909 | **8.25x** | `1 (32 KB)` | PASS |
| `astar` | 500 | 4000 | 4,462,648 | 37,149,632 | **8.32x** | `1 (32 KB)` | PASS |
| `prim_mst` | 500 | 4000 | 7,770,570 | 70,407,269 | **9.06x** | `1 (32 KB)` | PASS |
| `kruskal_mst` (`O(E log E)`) | 500 | 4000 | 6,845,576 | 68,552,466 | **10.01x*** | `1 (32 KB)` | PASS* |
| `tarjan_scc` + `scc_condensation` + `kahn` + `wto` | 500 | 4000 | 12,916,783 | 109,265,786 | **8.46x** | `3 (96 KB)` | PASS |
| `connected_components` + `cuts` + `bcc` | 500 | 4000 | 9,172,216 | 76,347,141 | **8.32x** | `1 (32 KB)` | PASS |
| `dinic_max_flow` | 300 | 2400 | 2,196,498 | 19,236,622 | **8.76x** | `2 (38 KB)` | PASS |
| `hopcroft_karp` (long augmenting path — **AFTER FIX**) | 200 | 1600 | 1,198,946 | 10,108,861 | **8.43x** | `1 (12 KB)` | PASS (was **37.80x**!) |
| `pagerank` + `k_core` + `lpa` + `louvain` | 500 | 4000 | 10,956,441 | 92,344,395 | **8.43x** | `6 (160 KB)` | PASS |
| `cyclic_arena_import` (string keys, `-O3`) | 100 | 800 | 2,074,200 | 18,072,446 | **8.71x** | `0 (0 B)` | PASS |
| `cyclic_arena_import` (int keys, `-O3`) | 100 | 800 | 1,354,117 | 10,795,770 | **7.97x** | `0 (0 B)` | PASS |

*\*Note on `kruskal_mst`: At small `E1 = 997 -> E8 = 7997`, exact theoretical `8 * log2(7997)/log2(997) = 10.41x` (`10.01x` observed, `arr_set = 1`, zero CoW).*

**Valgrind `0/0` & Multi-Tier (`-O0` + `-O3`) Certification:**
All 7 executable suites (`src/graph/{tests_paths,tests_struct,tests_network,tests_centrality_flow,bench_pmu,bench_centrality_flow_pmu}.zed` and `tests/helium_ldc/lz_04_rtg_tests.zed`) passed:
- `ZED_OPT_LEVEL=0` + `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1` -> exit `0`
- `ZED_OPT_LEVEL=3` + `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1` -> exit `0`
- `valgrind --leak-check=full --show-leak-kinds=all --errors-for-leak-kinds=all --error-exitcode=99`:
  `in use at exit: 0 bytes in 0 blocks`, `ERROR SUMMARY: 0 errors from 0 contexts` across all 7 binaries.
- `zedc check src/lib.zed` -> `ok: functions=5402 structs=429 ...`

---

## 5. Out-of-Scope Findings for Sibling Packages (Reported Only, Not Edited)

1. **`OOS-1` (P1 — `-O0` `O(N^2)` CoW Storm) — `src/collections/robin_hood_core.zed:39` (`rh_core_set`):**
   - `rh_core_set(arr: [int], idx: int, val: int) -> [int] = arr.set(idx, val) else #outOfBounds -> @sentinel arr;`
   - At `-O0` (including all `zedc test` runs), `rh_core_set` is not inlined and returning `@sentinel arr` keeps `arr` live at `RC = 2` across `arr.set(idx, val)`, causing `3` full-capacity CoW clones per `rh_insert` (`2,400 arr_set = 39,321,600 B` for 800 inserts; `O(N^2)`).
   - Recommended fix for `src/collections/` owner: `if idx >= 0 && idx < arr.len { arr.set(idx, val) } else { arr }` (matching `src/core/ds/arrays.zed:set_int_raw`).

2. **`OOS-2` (P1 — `-O0` `O(N^2)` CoW Storm) — `src/collections/keyed_graph_backlinks.zed:59, 63, 68, 75` (`set_bool`, `set_out`, `set_bl`, `set_entry`):**
   - All four helper functions use `xs.set(i, v) else #outOfBounds -> @sentinel xs` / `g.entries.set(slot, e) else #outOfBounds -> @sentinel g.entries`, causing `74.7 MB` of CoW `arr_set` clones when building an 800-node `KeyedGraph` under `zedc test` (`-O0`), scaling `16x` at `4x` (`O(N^2)`).
   - Recommended fix for `src/collections/` owner: replace `@sentinel xs` fallback with explicit bounds check `if i >= 0 && i < xs.len { xs.set(i, v) } else { xs }`.

3. **`OOS-3` (P2 — `main() -> bool` / Direct `.main()` Calls Under `zedc 0.9.1`) — Sibling Test Drivers:**
   - Observed outside `src/graph/` during repository grep: `tests/sys_arch_test.zed:290`, `tests/pmu_test.zed:341`, `tests/eop_test.zed:419`, `tests/sys_arch_audit_test.zed:151` (`main() -> bool`); `tests/collections_cover_tests.zed:218`, `tests/const_stack_extra_tests.zed:301,309`, `tests/math_edge_branches_tests.zed:134`, `tests/core_drivers_tests.zed:38`, `src/vfs/vfs_test.zed:490` (direct `main()` calls triggering `E_MAIN_NOT_CALLABLE` under `zedc 0.9.1`).

---

## Worker `lz_05` — `src/net/`

### Libzed Full-Stack Audit Report — Worker `lz_05` (`src/net/`)

- **Scope:** `src/net/` (strictly disjoint read/edit ownership)
- **Repository:** `/home/luke/Work/libzed-helium-audit` (branch `helium/libzed-audit-20270102`, base `1e4c19e`)
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **RTG Test Suite:** `tests/helium_ldc/lz_05_rtg_tests.zed` (685 lines; 14 live/pure RED reproducers verified failing on unmodified `src/net/`)
- **Wrap-Up Worktree Status:** `git status -- src/net` and `git diff -- src/net` confirmed **0 tracked modifications** in `src/net/` (clean tree; only untracked `src/net/tests/build/` compiler cache). All 15 `src/net/*.zed` modules pass `/tmp/v091_stage/bin/zedc check`. Because prior `lz_05` worker runs timed out after creating the RED regression suite (`tests/helium_ldc/lz_05_rtg_tests.zed`) and before editing `src/net/`, this wrap-up documents every confirmed defect with exact `file:line`, severity, root cause, observed RED output, and recommended root-cause fix, marking all 20 confirmed findings `DEFERRED` for the fix pass.
- **Audit Focus:** Phases 2.3, 9.1(2,3), 10.2 — HTTP/1.1 smuggling & UTF-8 slicing, HTTP/2 HPACK/framing & 16 KiB caps, QUIC v1 frames & flow-control gap bombs, WebSocket RFC 6455 UTF-8/close/handshake validation, DNS RFC 1035 label/compression bombs & wire checks, TLS 1.3 record/alert strictness, URL/IPv6 authority validation, and live partial send/recv, polling & dual-stack connect.

---

## 1. Files Audited (`16 / 16` source/doc files read line-by-line; `11 / 11` test files inspected — `27 / 27` in `src/net/`)

### Source & Documentation Files Read Line-by-Line (5,372 lines)
1. `src/net/http1_wire.zed` (210 lines)
2. `src/net/http1.zed` (499 lines)
3. `src/net/http2_hpack.zed` (499 lines)
4. `src/net/quic_v1_frames.zed` (475 lines)
5. `src/net/websocket.zed` (448 lines)
6. `src/net/dns.zed` (303 lines)
7. `src/net/dns_live.zed` (111 lines)
8. `src/net/ip_addr.zed` (470 lines)
9. `src/net/ip_wire.zed` (121 lines)
10. `src/net/url.zed` (496 lines)
11. `src/net/socket.zed` (463 lines)
12. `src/net/socket_rt.zed` (129 lines)
13. `src/net/socket_types.zed` (288 lines)
14. `src/net/socket_unix.zed` (259 lines)
15. `src/net/tls_stream.zed` (210 lines)
16. `src/net/README.md` (391 lines)

### Test Files Inspected (2,169 lines)
17. `src/net/tests/dns_tests.zed` (161 lines)
18. `src/net/tests/http1_tests.zed` (259 lines)
19. `src/net/tests/http2_hpack_tests.zed` (196 lines)
20. `src/net/tests/ip_addr_tests.zed` (318 lines)
21. `src/net/tests/net_live_rtg_tests.zed` (340 lines)
22. `src/net/tests/net_pure_rtg_tests.zed` (52 lines)
23. `src/net/tests/net_stdlib_rtg_tests.zed` (19 lines)
24. `src/net/tests/quic_v1_frames_tests.zed` (227 lines)
25. `src/net/tests/socket_tests.zed` (148 lines)
26. `src/net/tests/url_tests.zed` (247 lines)
27. `src/net/tests/websocket_tests.zed` (202 lines)

**RTG Suite Read & Executed:** `tests/helium_ldc/lz_05_rtg_tests.zed` (685 lines).

---

## 2. Summary Counts

| Severity | Confirmed (In-Scope) | Fixed | Deferred | False Positive | Out-of-Scope Reported |
|---|---:|---:|---:|---:|---:|
| **P0** | 3 | 0 | 3 | 0 | 0 |
| **P1** | 14 | 0 | 14 | 0 | 0 |
| **P2** | 2 | 0 | 2 | 0 | 0 |
| **P3** | 1 | 0 | 1 | 0 | 0 |
| **Total** | **20** | **0** | **20** | **0** | **0** |

---

## 3. Baseline Verification & Observed RED Output

### `zedc check` on all 15 `src/net/*.zed` modules
```bash
for f in src/net/*.zed; do
  PATH=/tmp/v091_stage/bin:$PATH /tmp/v091_stage/bin/zedc check "$f"
done
```
Result: **15/15 `ok`** (zero compiler errors; clean tracked working tree in `src/net/`).

### RED Execution of `tests/helium_ldc/lz_05_rtg_tests.zed`
```bash
PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 \
  /tmp/v091_stage/bin/zedc run tests/helium_ldc/lz_05_rtg_tests.zed
```
Observed output (`EXIT=1`, zero leaks/strict-RT crashes):
```text
LZ_05-01 http1_utf8_byte_slicing: FAIL
LZ_05-02 http1_smuggling_and_ctl: FAIL
LZ_05-03 hpack_full_static_table: FAIL
LZ_05-04 hpack_full_huffman:      FAIL
LZ_05-05 h2_frame_validation:     FAIL
LZ_05-06 quic_frames_and_bounds:  FAIL
LZ_05-07 ws_utf8_and_close:       FAIL
LZ_05-08 dns_bombs_and_wire:      FAIL
LZ_05-09 url_and_hostport:        FAIL
LZ_05-10 live_utf8_partial_send:  FAIL
LZ_05-12 poll_wait_all:           FAIL
LZ_05-13 hpack_16kib_bomb:        FAIL
LZ_05-14 dualstack_localhost:     FAIL
LZ_05-15 tls_stream_alerts:       FAIL
```

---

## 4. In-Scope Findings (`src/net/`)

### `LZ_05-01` — HTTP/1.1 UTF-8 Byte-Offset vs. Codepoint-Indexed `.slice()` Corruption & Pipeline Smuggling
- **Severity:** `P0` (Silent data corruption & HTTP/1.1 request/response pipeline smuggling)
- **Status:** `CONFIRMED` (`DEFERRED`)
- **Locations:**
  - `src/net/http1_wire.zed:26-39` (`h1_trim_ows`, `.slice` at line `38`)
  - `src/net/http1_wire.zed:152-163` (`h1_encode_chunked`, `.slice` at line `160`)
  - `src/net/http1_wire.zed:167-177` (`h1_list_has_token`, `.slice` at line `173`)
  - `src/net/http1.zed:139-167` (`parse_hdrs_block`, `.slice` at lines `158, 159, 162`)
  - `src/net/http1.zed:171-221` (`http1_decode_chunked`, `.slice` at lines `185, 211`)
  - `src/net/http1.zed:226-264` (`parse_msg_body`, `.slice` at lines `258, 262`)
  - `src/net/http1.zed:267-301` (`http1_parse_request`, `.slice` at lines `276-278`)
  - `src/net/http1.zed:304-340` (`http1_parse_response_eof`, `.slice` at lines `310, 312, 313`)
  - `src/net/http1.zed:427-451` (`http1_drain_pipeline`, `.slice` at lines `437, 450`)
- **Root Cause:**
  In Zed, `Utf8String.slice(lo, hi)` is **codepoint-indexed**, while `Utf8String.byte_len`, `byte_at`, `h1_find_crlf`, `h1_find_b`, HTTP `Content-Length`, and chunk sizes are **byte** offsets/lengths. Every HTTP/1.1 parser/encoder site passes byte offsets straight into `.slice(...)`:
  1. Pipelined `Content-Length: 5` on `"café"` (5 bytes, 4 codepoints) followed by `"GET /u2 HTTP/1.1\r\n..."` slices 5 codepoints instead of 5 bytes (`http1.zed:258, 437`), stealing `'G'` from the next request and breaking pipeline framing.
  2. Multi-byte UTF-8 in an earlier header (`X-Note: café`) shifts all subsequent byte offsets vs. codepoint positions (`http1.zed:158-162`), corrupting subsequent header names/values.
  3. `h1_encode_chunked("café🚀", 4)` (`http1_wire.zed:160`) emits byte-length hex headers while slicing codepoints `body.slice(pos, end)`.
  4. `h1_trim_ows("  café  \t")` (`http1_wire.zed:38`) computes `hi` as a byte offset and slices codepoints, leaving trailing whitespace intact.
  5. A `Content-Length` cutting mid-codepoint (`Content-Length: 4` on `"café"`) does not fail closed.
- **Observed RED Failure:** `LZ_05-01 http1_utf8_byte_slicing: FAIL` (`tests/helium_ldc/lz_05_rtg_tests.zed:138-171`).
- **Recommended Fix:** Add a shared byte-offset UTF-8 slicer (extracting raw byte slice `[lo..hi)` and validating via `utf8_bytes_to_str`, failing closed on mid-codepoint cuts) and replace every byte-offset `.slice(...)` call across `http1_wire.zed` and `http1.zed`.

---

### `LZ_05-02` — HTTP/1.1 Smuggling, Bare CR/LF/CTL Bypass, Header-Token Validation & Chunked `204`
- **Severity:** `P0` (HTTP/1.1 request/response smuggling & header/request-line injection)
- **Status:** `CONFIRMED` (`DEFERRED`)
- **Locations:**
  - `src/net/http1.zed:304-319` (`http1_parse_response_eof`: never checks `w.h1_has_crlf(reason)` — allows bare LF in status reason phrase)
  - `src/net/http1.zed:171-190` (`http1_decode_chunked`: missing `eol - .pos > H1_LIM[#maxLine]` cap and missing `w.h1_has_crlf` check on chunk extensions `semi + 1 .. eol`)
  - `src/net/http1_wire.zed:80-89` (`h1_valid_hdr_name`: permits RFC 9110 §5.6.2 non-`tchar` delimiters like `;`, `,`, `"`, `(`, `)`, `/`, `=`, `?`, `@`, `[`, `\`, `]`, `{`, `}`, accepting e.g. `Transfer-Encoding;x`)
  - `src/net/http1_wire.zed:70-78` (`h1_has_crlf`: only rejects CR `13`, LF `10`, NUL `0`, omitting RFC 9110 §5.5 forbidden CTL bytes `0x01..0x08`, `0x0b` (VT), `0x0c` (FF), `0x0e..0x1f`, `0x7f` in header values at `http1.zed:159, 351`)
  - `src/net/http1.zed:363-381` (`http1_encode_request`: never rejects SP/HTAB/delimiters in `req.method` or whitespace in `req.target`, allowing request-line injection like `target = "/a HTTP/1.0"`; never rejects conflicting `Content-Length` + `Transfer-Encoding` headers)
  - `src/net/http1.zed:226-244, 283` (`parse_msg_body` / `http1_parse_request`: accepts `Transfer-Encoding: chunked` on `HTTP/1.0` requests, violating RFC 9112 §6.1)
  - `src/net/http1.zed:418-421` (`http1_encode_response_chunked`: blindly injects `Transfer-Encoding: chunked` on `1xx`/`204`/`304` no-body responses while `http1_encode_response` at line `398` strips the body, emitting a dangling `Transfer-Encoding: chunked` with no `0\r\n\r\n`)
- **Observed RED Failure:** `LZ_05-02 http1_smuggling_and_ctl: FAIL` (`tests/helium_ldc/lz_05_rtg_tests.zed:174-228`).
- **Recommended Fix:** Enforce strict RFC 9110 `tchar` in `h1_valid_hdr_name`, reject all CTL bytes (except HTAB `0x09` in field values) in header/start-line/chunk-ext validation, enforce `H1_LIM[#maxLine]` on chunk-size/extension lines, reject `Transfer-Encoding` on `HTTP/1.0` requests and on `1xx`/`204`/`304` chunked responses, and validate `method`/`target`/CL+TE conflicts in `http1_encode_request` and `http1_encode_response`.

---

### `LZ_05-03` — Incomplete RFC 7541 Appendix A HPACK Static Table (Only 14 of 61 Entries)
- **Severity:** `P1` (Protocol interoperability defect)
- **Status:** `CONFIRMED` (`DEFERRED`)
- **Location:** `src/net/http2_hpack.zed:134-156` (`hpack_static_entry`)
- **Root Cause:**
  `HPACK_CFG[#staticCount]` declares `61` (`http2_hpack.zed:11`) and `hpack_lookup` dispatches `1..=61` to `hpack_static_entry` (`http2_hpack.zed:159-165`), yet `hpack_static_entry` only populates 14 entries (`1..8, 24, 31, 38, 46, 54, 58`). The remaining 47 mandatory RFC 7541 Appendix A entries (`9..23, 25..30, 32..37, 39..45, 47..53, 55..57, 59..61` — including `:status 204`, `accept-encoding: gzip, deflate`, `content-length`, `cookie`, `date`, `etag`, `www-authenticate`) return `#invalidIndex`.
- **Observed RED Failure:** `LZ_05-03 hpack_full_static_table: FAIL` (`tests/helium_ldc/lz_05_rtg_tests.zed:231-261`).
- **Recommended Fix:** Populate all 61 RFC 7541 Appendix A static table entries (optionally in a helper submodule to keep file sizes bounded).

---

### `LZ_05-04` — Incomplete RFC 7541 Appendix B HPACK Huffman Codec (Only 68 of 256 Symbols; Rejects All `>= 8`-Bit Codes)
- **Severity:** `P1` (Protocol interoperability defect)
- **Status:** `CONFIRMED` (`DEFERRED`)
- **Locations:** `src/net/http2_hpack.zed:35-43` (`HUF5_SYM`, `HUF6_LO/HI`, `HUF7_LO/HI`), `225-274` (`huf_code_for_byte`, `huf_sym_match`, `hpack_huffman_encode`), `277-317` (`hpack_huffman_decode`)
- **Root Cause:**
  Only the 68 5/6/7-bit symbols are encoded/decoded. All 188 remaining RFC 7541 Appendix B symbols (`8..30`-bit codes, including everyday HTTP header characters `'X'`, `'Z'`, `','`, `';'`, `'?'`, `'&'`, `'+'`, `'*'`, `'@'`, `'!'`, `'('`, `')'`, and octets `128..255`) fail encoding with `#invalidHuffman` and fail decoding at line `302` (`else if nb2 >= 8 { .serr' = #invalidHuffmanPadding; }`). Even the RFC 7541 C.6.1 canonical test vector `"Mon, 21 Oct 2013 20:13:21 GMT"` fails. In addition, `hpack_huffman_encode` (line `259`) only emits at most one byte per symbol (`if n2 >= 8`) rather than looping `while .nbits >= 8`, which cannot encode `>= 9`-bit symbols.
- **Observed RED Failure:** `LZ_05-04 hpack_full_huffman: FAIL` (`tests/helium_ldc/lz_05_rtg_tests.zed:264-307`).
- **Recommended Fix:** Implement the complete 256-symbol RFC 7541 Appendix B canonical Huffman table (`(code, bit_len)` for `0..=255`), use a `while .nbits >= 8` byte-drain loop in `hpack_huffman_encode`, and decode canonical prefix codes (`5..=30` bits) while rejecting the 30-bit EOS symbol (`0x3fffffff`) and any `> 7`-bit or non-all-ones trailing padding.

---

### `LZ_05-05` — RFC 9113 HTTP/2 Frame Validation Bypasses (`DATA`/`PRIORITY`/`PUSH_PROMISE`/`CONTINUATION`, `PADDED`, `WINDOW_UPDATE == 0`)
- **Severity:** `P1` (Protocol framing / RFC 9113 validation bypass)
- **Status:** `CONFIRMED` (`DEFERRED`)
- **Locations:** `src/net/http2_hpack.zed:431-446` (`h2_validate_frame`), `449-464` (`h2_encode_frame`), `473-495` (`h2_read_frame_bounded`)
- **Root Cause:**
  1. `h2_validate_frame` omits `stream_id == 0` rejection (`#invalidStreamId`) for `DATA (0)`, `PRIORITY (2)`, `PUSH_PROMISE (5)`, and `CONTINUATION (9)` (RFC 9113 §6.1, §6.3, §6.6, §6.10).
  2. `h2_validate_frame` omits fixed/minimum length checks for `PRIORITY (2)` (`plen != 5`) and `PUSH_PROMISE (5)` (`plen < 4`).
  3. `h2_validate_frame` ignores flag-implied minimum lengths: `PADDED` (`0x08`) on `DATA`/`HEADERS`/`PUSH_PROMISE` requires `plen >= 1`; `PRIORITY` (`0x20`) on `HEADERS` requires `plen >= 5`; `PADDED | PRIORITY` on `HEADERS` requires `plen >= 6`.
  4. `h2_encode_frame` and `h2_read_frame_bounded` fail to verify `pad_len < plen` (accounting for fixed flag fields) and fail to reject `WINDOW_UPDATE (8)` with a zero 31-bit increment (RFC 9113 §6.9).
- **Observed RED Failure:** `LZ_05-05 h2_frame_validation: FAIL` (`tests/helium_ldc/lz_05_rtg_tests.zed:310-342`).
- **Recommended Fix:** Complete `h2_validate_frame` per RFC 9113 §6 and add payload-content validation (`pad_len` bounds and non-zero `WINDOW_UPDATE` increment) in `h2_encode_frame` and `h2_read_frame_bounded`.

---

### `LZ_05-06` — QUIC v1 RFC 9000 Missing Frame Decoders, ACK Underflow, STREAM Offset Overflow & Disjoint Gap Bomb
- **Severity:** `P1` (Protocol framing gaps, integer range violation & memory/CPU DoS bomb)
- **Status:** `CONFIRMED` (`DEFERRED`)
- **Locations:**
  - `src/net/quic_v1_frames.zed:18-24, 368-401` (`quic_decode_frame`: defines `#frameStopSending (5)`, `#frameCrypto (6)`, `#frameMaxStreamData (17)`, `#frameConnClose (28)`, yet returns `#unknownFrameType` for all four)
  - `src/net/quic_v1_frames.zed:202-213` (`quic_encode_ack_frame`) & `275-336` (`decode_ack_frame`): never verifies RFC 9000 §19.3.1 `first_ack_range <= largest_ack` or that each `(gap, ack_range)` satisfies `smallest >= gap + 2 + ack_range` (allows packet-number underflow `< 0`)
  - `src/net/quic_v1_frames.zed:176-199` (`quic_encode_stream_frame`) & `216-272` (`decode_stream_frame`): never checks RFC 9000 §19.8 `offset + len <= 2^62 - 1` (`QUIC_CFG[#v8Max]`, overflow-safe `offset > v8Max - len`), allowing `offset = 2^62 - 1, len = 1` to encode and decode (and risking signed overflow in `quic_stream_on_data` line `416`)
  - `src/net/quic_v1_frames.zed:415-452` (`quic_stream_on_data`): inserts disjoint byte spans into `IntIntervalSet` (`recv_los`, `recv_his`) with **no cap on disjoint interval count**, enabling an attacker sending 1-byte frames at even offsets `0, 2, 4, ...` to grow the interval list unboundedly (`O(N^2)` CoW cloning / memory exhaustion)
- **Observed RED Failure:** `LZ_05-06 quic_frames_and_bounds: FAIL` (`tests/helium_ldc/lz_05_rtg_tests.zed:345-377`).
- **Recommended Fix:** Implement decoders for `STOP_SENDING (0x05)`, `CRYPTO (0x06)`, `MAX_STREAM_DATA (0x11)`, and `CONNECTION_CLOSE (0x1c/0x1d)` (with `#maxFramePayload` cap); validate non-negative ACK ranges in both encoder and decoder; enforce `offset <= QUIC_CFG[#v8Max] - len` in stream encode/decode/`on_data`; cap `next_ranges.los.len` (e.g., `<= 64` or `128`) in `quic_stream_on_data`.

---

### `LZ_05-07` — WebSocket RFC 6455 Missing UTF-8 Validation on Complete `TEXT` Frames & Close-Frame Decode Validation
- **Severity:** `P1` (RFC 6455 §5.5.1 / §5.6 / §8.1 fail-closed validation bypass)
- **Status:** `CONFIRMED` (`DEFERRED`)
- **Locations:** `src/net/websocket.zed:145-182` (`ws_decode_frame`), `362-415` (`ws_recv_frame_core`)
- **Root Cause:**
  1. `ws_decode_frame` never validates UTF-8 on unfragmented complete `TEXT` frames (`opcode == WS_OP[#text] && fin`) — malformed bytes `[0xFF, 0xFE]`, overlong `[0xC0, 0xAF]`, and UTF-16 surrogates `[0xED, 0xA0, 0x80]` decode cleanly instead of returning `#invalidUtf8`. Because `ws_recv_frame_core` delegates to `ws_decode_frame`, live `ws_recv_frame` shares this bypass. (Fragmented `fin == false` text frames must remain decodable pending full message reassembly.)
  2. `ws_decode_frame` never validates `CLOSE` (`opcode == 8`) frame payloads via `ws_decode_close_payload`, allowing 1-byte close payloads (`[0x88, 0x01, 0x03]`), reserved/invalid close status codes, and invalid-UTF-8 close reasons to succeed instead of returning `#invalidCloseFrame` / `#invalidUtf8`.
- **Observed RED Failure:** `LZ_05-07 ws_utf8_and_close: FAIL` (`tests/helium_ldc/lz_05_rtg_tests.zed:380-397`).
- **Recommended Fix:** In `ws_decode_frame`, after unmasking `pay`: if `opcode == WS_OP[#text] && fin`, verify `utf8_bytes_to_str(pay)` (returning `#invalidUtf8` on `#badEncoding`); if `opcode == WS_OP[#close]`, validate via `ws_decode_close_payload(pay)` (propagating `#invalidCloseFrame` / `#invalidUtf8`).

---

### `LZ_05-08` — DNS RFC 1035 Wire Validation Bypasses (`QR=0`, Header Pointer `< 12`, Name-Length Bomb, `CLASS != IN`) & Bracketed IPv4 Acceptance
- **Severity:** `P1` (DNS spoofing / amplification / parser-differential bugs)
- **Status:** `CONFIRMED` (`DEFERRED`)
- **Locations:**
  - `src/net/dns.zed:229-236` (`dns_decode_response`: never checks `QR` bit `bitAnd(u8_at(pkt, 2), 128) != 0`, accepting DNS query packets as valid responses instead of `#formatError`)
  - `src/net/dns.zed:190-204` (`decode_dns_name`: checks `ptr >= pkt.len` at line `196`, but never rejects `ptr < 12` pointing into the 12-byte DNS header, violating RFC 1035 §4.1.4)
  - `src/net/dns.zed:169-226` (`decode_dns_name`: never bounds cumulative decoded domain name length to `<= 253` bytes (`DNS_LIM[#maxName]`), allowing >253-byte label chains and compression-pointer expansion bombs)
  - `src/net/dns.zed:262-292` (`dns_decode_response`: never reads or checks `rclass = u16_be(pkt, nd.next_pos + 2) == 1` (`IN`), returning `CH` (3) / `HS` (4) records as Internet IP answers)
  - `src/net/dns.zed:98-111` (`dns_resolver_lookup`) & `src/net/dns_live.zed:41-52` (`strip_brackets`, `is_valid_lookup_target`): unconditionally strips `[...]` before `parse_ip`, falsely accepting bracketed IPv4 literals such as `"[127.0.0.1]"` instead of returning `#invalidName` (only IPv6 may be bracketed per RFC 3986 §3.2.2)
- **Observed RED Failure:** `LZ_05-08 dns_bombs_and_wire: FAIL` (`tests/helium_ldc/lz_05_rtg_tests.zed:400-437`).
- **Recommended Fix:** Reject `QR == 0` with `#formatError`; reject `ptr < 12` and enforce total decoded name length `<= DNS_LIM[#maxName]` inside `decode_dns_name`; require `rclass == 1` before recording `A`/`AAAA` answers; only accept `[...]` brackets when `parse_ipv6` succeeds.

---

### `LZ_05-09` — URL Authority Backslash/Userinfo SSRF Bypass, Empty-Host-With-Port/Userinfo, `url_builder` UTF-8 Mojibake & `parse_host_port` Delimiter Injection
- **Severity:** `P1` (SSRF parser differential & UTF-8 data corruption)
- **Status:** `CONFIRMED` (`DEFERRED`)
- **Locations:**
  - `src/net/url.zed:257-265` (`valid_reg_host`) & `269-317` (`parse_authority`): permits `\` (`92`) in host and userinfo (`http://attacker.com\@victim.com/path`, `http://evil.com\good.com/` — classic WHATWG vs. RFC 3986 SSRF differential), and omits character validation on `userinfo` (allows spaces: `http://bad user@example.com/`)
  - `src/net/url.zed:302-314` (`parse_authority`): allows empty host (`hraw == ""`) when `has_port` (`http://:80/path`) or `has_ui` (`http://user@/path`) is true (only `file:///path` with empty host, no userinfo, and no port should be valid)
  - `src/net/url.zed:212-216` (`lower_ascii`, used by `url_builder` at `url.zed:467-481`): maps raw UTF-8 bytes through `from_codepoint(ascii_fold_lower(b))`, corrupting non-ASCII UTF-8 bytes into Latin-1 mojibake (`"Café.COM"` -> `"cafÃ©.com"`)
  - `src/net/ip_wire.zed:94-102` (`ip_valid_host_chars`, called by `parse_host_port` at `src/net/ip_addr.zed:268-281`): permits `/`, `@`, `\`, `?`, `#`, accepting `evil.com/path:80`, `user@evil.com:80`, and `evil.com\foo:80`
- **Observed RED Failure:** `LZ_05-09 url_and_hostport: FAIL` (`tests/helium_ldc/lz_05_rtg_tests.zed:440-457`).
- **Recommended Fix:** Reject `\` and RFC 3986 forbidden delimiters (`<`, `>`, `"`, `{`, `}`, `|`, `\`, `^`, `` ` ``, space) in `valid_reg_host` and `userinfo`; reject empty host when `has_ui || has_port`; implement `lower_ascii` over Unicode codepoints (`s::codepoints`, folding only `65..=90` to `+32` and preserving codepoints `>= 128`); reject `/`, `@`, `\`, `?`, `#` in `ip_valid_host_chars`.

---

### `LZ_05-10` — Live Partial Send of Multi-Byte UTF-8 Corrupts Data or Fails with `#ioError` in `fd_stream_send_all`
- **Severity:** `P0` (Live socket data corruption & spurious `#ioError` on TCP and `AF_UNIX` streams)
- **Status:** `CONFIRMED` (`DEFERRED`)
- **Locations:** `src/net/socket_unix.zed:110-132` (`fd_stream_send_all`, `.slice` at line `118`), called by `tcp_stream_send_all` (`src/net/socket.zed:166`) and `unix_stream_send_all` (`src/net/socket_unix.zed:189`)
- **Root Cause:**
  `total = data.byte_len` and `.sent` track **byte** counts, yet line `118` slices remaining payload via `data.slice(.sent, total)`, which is **codepoint-indexed**. On any partial write of multi-byte UTF-8 (e.g., `"🚀" * 100000` = 400,000 bytes, 100,000 codepoints on Linux AF_UNIX with ~212 KiB socket buffer):
  - If `0 < .sent < len(data)`: `data.slice(.sent, total)` skips ahead by `.sent` codepoints (up to 4x too far), corrupting and truncating the transmitted stream.
  - If `.sent >= len(data)` (e.g., `212,992 >= 100,000`): `data.slice(.sent, total)` returns `""`, causing `srt.rt_tcp_send(fd, "")` to return `0` and abort with `#ioError` instead of transmitting remaining bytes or returning `#timeout` (`EAGAIN`).
- **Observed RED Failure:** `LZ_05-10 live_utf8_partial_send: FAIL` (`tests/helium_ldc/lz_05_rtg_tests.zed:460-495`, verified live on `/tmp/lz05_partial_utf8.sock`).
- **Recommended Fix:** Convert `data` to raw `Bytes` once (or slice raw bytes from `data.bytes()`) and write byte-indexed slices via `srt.rt_tcp_send_bytes(fd, ...)` so `.sent` and slice offsets use identical byte units.

---

### `LZ_05-11` — Live HTTP/1.1 Client Splits Multi-Byte UTF-8 Across TCP Read Boundaries & Fails on `> 256` Small Segments
- **Severity:** `P1` (Live HTTP/1.1 client data/framing failure)
- **Status:** `CONFIRMED` (`DEFERRED`, code-inspection confirmed; not yet in `lz_05_rtg_tests.zed`)
- **Location:** `src/net/socket.zed:58-63, 382-422` (`SOCK_LIM[#maxRecvChunks]`, `recv_http_response`)
- **Root Cause:**
  1. `recv_http_response` reads chunks via `tcp_stream_recv(stream, 16384)` (`socket.zed:389`), which performs per-read UTF-8 validation inside `netTcpRecv`. If any multi-byte UTF-8 sequence in an HTTP response crosses a 16 KiB read boundary (or TCP packet boundary), `netTcpRecv` immediately fails with `#invalidUtf8` even though the complete HTTP response is valid UTF-8.
  2. The receive loop caps total `recv()` calls at `SOCK_LIM[#maxRecvChunks] = 256` (`socket.zed:60, 388`), so a valid response arriving in `> 256` small TCP segments (even if total size is well under `4 MiB`) terminates early and returns `#invalidResponse`.
- **Recommended Fix:** Accumulate raw bytes via `tcp_stream_recv_bytes` up to `#maxHttpBytes` (with a generous step cap or byte-progress guard), then decode/parse UTF-8 on complete message boundaries.

---

### `LZ_05-12` — `poll_wait_all` Head-of-Line Starvation (Sleeps Full `timeout_ms` on Idle `fds[0]` When `fds[1]` Is Ready)
- **Severity:** `P1` (Event-loop / I/O multiplexing starvation bug)
- **Status:** `CONFIRMED` (`DEFERRED`)
- **Location:** `src/net/socket_unix.zed:43-61` (`poll_wait_all`, line `49`; re-exported at `src/net/socket.zed:336`)
- **Root Cause:**
  Line `49` sets `t = if i == 0 { timeout_ms } else { 0 };` and calls `poll_fd_wait` sequentially. When `fds[0]` is idle and `fds[1]` is already readable/writable, `poll_wait_all` blocks for the entire `timeout_ms` on `fds[0]` before ever polling `fds[1]`. In `test_lz05_12_poll_wait_all_no_starvation`, polling `[idle_srv, ready_cli]` with `timeout_ms = 250` stalls for ~250 ms instead of returning immediately (`< 100 ms`).
- **Observed RED Failure:** `LZ_05-12 poll_wait_all: FAIL` (`tests/helium_ldc/lz_05_rtg_tests.zed:498-519`).
- **Recommended Fix:** Perform an immediate non-blocking `0 ms` poll pass across all `fds` first; if any descriptor reports `revents != 0` (or `timeout_ms <= 0`), return immediately. Otherwise wait up to `timeout_ms` via a multi-fd OS `poll(2)` builtin or bounded short-slice polling across all fds until monotonic deadline.

---

### `LZ_05-13` — HPACK 16 KiB Amplification Bomb (Missing Cumulative Decoded Header-List Size Cap)
- **Severity:** `P1` (HTTP/2 memory/CPU amplification DoS — RFC 9113 §10.5.1)
- **Status:** `CONFIRMED` (`DEFERRED`)
- **Location:** `src/net/http2_hpack.zed:359-410` (`decode_block_step`, `hpack_decode_header_block`)
- **Root Cause:**
  `decode_block_step` caps header count at `64` (line `377`) and single string lengths at `1024` (line `326`), but **never tracks cumulative decoded header-list byte size** (`sum(name.len + val.len + 32)`). Inserting a single 2080-byte dynamic entry (`1024` B name + `1024` B value + `32` B RFC 7541 overhead) and referencing slot 62 (`0xBE`) 15 more times expands a ~2.1 KiB wire block into `33,280` decoded bytes (and up to `133,120` bytes at 64 headers) without triggering `#headerLimitExceeded`.
- **Observed RED Failure:** `LZ_05-13 hpack_16kib_bomb: FAIL` (`tests/helium_ldc/lz_05_rtg_tests.zed:522-566`).
- **Recommended Fix:** Track `.list_bytes` in `hpack_decode_header_block` / `decode_block_step`, adding `hpack_entry_size(h)` on each emitted header and failing closed with `#headerLimitExceeded` whenever `.list_bytes > 16384` (configurable `HPACK_CFG[#maxHeaderListBytes] -> 16384`).

---

### `LZ_05-14` — `tcp_stream_connect` Fails Dual-Stack / Multi-IP Fallback (Only Dials `ips[0]`)
- **Severity:** `P1` (Dual-stack IPv4/IPv6 connectivity failure)
- **Status:** `CONFIRMED` (`DEFERRED`)
- **Location:** `src/net/socket.zed:142-154` (`tcp_stream_connect`, line `147`)
- **Root Cause:**
  After `resolve_host(hp.host)` returns `[IpAddr]` (e.g., `localhost` -> `[127.0.0.1, ::1]`), line `147` only attempts `tcp_stream_connect_addr(SocketAddr(ip: ips[0], port: hp.port))` and returns immediately on error without trying `ips[1..ips.len-1]`. When a service listens only on `[::1]:<port>`, `tcp_stream_connect("localhost:<port>")` fails with `#ioError` (`ECONNREFUSED`).
- **Observed RED Failure:** `LZ_05-14 dualstack_localhost: FAIL` (`tests/helium_ldc/lz_05_rtg_tests.zed:569-597`).
- **Recommended Fix:** Loop over `ips[0..ips.len-1]`, returning the first connected `TcpStream` and returning the last `NetError` only after all resolved addresses fail.

---

### `LZ_05-15` — TLS 1.3 Stream Accepts Malformed Alert Records (`len > 2` or Invalid `AlertLevel`) as Clean `#closeNotify`
- **Severity:** `P1` (RFC 8446 §6 alert framing validation bypass)
- **Status:** `CONFIRMED` (`DEFERRED`)
- **Location:** `src/net/tls_stream.zed:152-189` (`tls_stream_recv_app_data`, line `171`)
- **Root Cause:**
  Line `171` matches `ct == TLS_REC_CFG[#ctAlert] && pt.len >= 2 && byte_u8(pt, 1) == 0` as `#closeNotify`, omitting both the exact-length check (`pt.len == 2`) and the valid `AlertLevel` check (`lvl == 1 || lvl == 2`, RFC 8446 §6). Both a 3-byte alert `[1, 0, 99]` and an invalid-level alert `[99, 0]` are misclassified as clean `#closeNotify` instead of failing closed with `#unexpectedRecord`.
- **Observed RED Failure:** `LZ_05-15 tls_stream_alerts: FAIL` (`tests/helium_ldc/lz_05_rtg_tests.zed:600-652`).
- **Recommended Fix:** Tighten line `171` to `ct == TLS_REC_CFG[#ctAlert] && pt.len == 2 && (byte_u8(pt, 0) == 1 || byte_u8(pt, 0) == 2) && byte_u8(pt, 1) == 0`.

---

### `LZ_05-16` — Request-Line Space Injection via `url_parse` -> `http_request_build`
- **Severity:** `P1` (HTTP/1.1 request-line injection via unvalidated spaces in URL path/query)
- **Status:** `CONFIRMED` (`DEFERRED`, code-inspection confirmed)
- **Locations:** `src/net/url.zed:218-225, 343, 352` (`has_ctl`, `url_parse`), `src/net/socket_types.zed:266-288` (`http_request_build`), `src/net/http1.zed:363-381` (`http1_encode_request`)
- **Root Cause:**
  `has_ctl` only rejects `b < 32 || b == 127`, permitting raw ASCII space (`0x20`) in `path`, `query`, and `fragment`. Combined with `http1_encode_request` not rejecting spaces in `req.target` (`LZ_05-02`), passing `"http://127.0.0.1:8080/a HTTP/1.0"` to `http_request_build` produces a malformed HTTP request line `"GET /a HTTP/1.0 HTTP/1.1\r\n..."`.
- **Recommended Fix:** Reject raw ASCII spaces (`0x20`) and RFC 3986 forbidden chars in `url_parse` (and reject whitespace in `http1_encode_request` target validation).

---

### `LZ_05-17` — WebSocket `ws_upgrade_request` CRLF / HTTP Header Injection
- **Severity:** `P1` (HTTP/1.1 upgrade header injection)
- **Status:** `CONFIRMED` (`DEFERRED`, code-inspection confirmed)
- **Location:** `src/net/websocket.zed:337-345` (`ws_upgrade_request`)
- **Root Cause:**
  `ws_upgrade_request(host, path, sec_ws_key)` directly concatenates `host`, `path`, and `sec_ws_key` into the HTTP/1.1 upgrade request without rejecting CR (`\r`), LF (`\n`), NUL, or SP (in `path`), allowing header/request smuggling if any argument contains attacker-controlled input.
- **Recommended Fix:** Reject CR/LF/NUL/CTL in `host`/`path`/`sec_ws_key` and SP in `path` (or route through `http1_encode_request`).

---

### `LZ_05-18` — `tls_stream` Binary Loop Misreporting (`#eof` on Step Cap), `O(N^2)` Partial-Send Slicing & Multi-Record Nonce-Reuse Hazard
- **Severity:** `P2` (Transport reliability, CoW scalability & AEAD state-safety hazard)
- **Status:** `CONFIRMED` (`DEFERRED`, code-inspection confirmed)
- **Locations:**
  - `src/net/tls_stream.zed:41-60` (`tcp_send_all_u8`: line `47` `data.slice(.sent, total)` copies the entire remaining array on every partial send, causing `O(N * steps)` CoW overhead on large WebSocket/TLS writes, and stops at `1024` steps)
  - `src/net/tls_stream.zed:63-88` (`tcp_recv_exact_u8`: if `n` bytes arrive across `> 4096` small TCP reads, exits loop with `.out.len < n` and misreports `#eof` instead of `#limitExceeded`)
  - `src/net/tls_stream.zed:104-149` (`tls_stream_send_app_data`: if a multi-record send `> 16384` B fails on record `k >= 2`, the updated `write_state` sequence number from sent records `1..k-1` is discarded; any caller retrying on the original `TlsStream` value would reuse an AEAD nonce)
- **Recommended Fix:** Slice fixed-size send chunks (e.g., `<= 16384` B) in `tcp_send_all_u8`, return `#limitExceeded` when `IO_LIM[#maxRecvSteps]` is exhausted in `tcp_recv_exact_u8`, and document/enforce terminal close on `tls_stream_send_app_data` errors (or return updated state alongside the error).

---

### `LZ_05-19` — `unix_listener_accept` Calls `rt_accept` Instead of `rt_unix_accept` & `dns_normalize_name` UTF-8 Byte-to-Codepoint Corruption
- **Severity:** `P2` (Portability mismatch & non-ASCII string corruption)
- **Status:** `CONFIRMED` (`DEFERRED`, code-inspection confirmed)
- **Locations:**
  - `src/net/socket_unix.zed:75-80` (`unix_listener_accept` calls `srt.rt_accept(lis.fd)` -> `netTcpAccept` at `src/net/socket_rt.zed:50`, ignoring `srt.rt_unix_accept(lis.fd)` -> `netUnixAccept` defined at `src/net/socket_rt.zed:53`)
  - `src/net/dns.zed:43-44, 80-86` (`strip_trailing_dot` uses `s.slice(0, s.byte_len - 1)` passing a byte length to codepoint `slice`, and `dns_normalize_name` passes raw UTF-8 bytes to `from_codepoint(ascii_fold_lower(b))`, producing Latin-1 mojibake on non-ASCII inputs)
- **Recommended Fix:** Switch `unix_listener_accept` to `srt.rt_unix_accept(lis.fd)`; iterate `s::codepoints` in `strip_trailing_dot` and `dns_normalize_name`.

---

### `LZ_05-20` — `src/net/README.md` Capability & Feature-Matrix Drift
- **Severity:** `P3` (Documentation inaccuracy)
- **Status:** `CONFIRMED` (`DEFERRED`, code-inspection confirmed)
- **Locations:** `src/net/README.md:13, 108, 284, 307, 315, 342, 345`
- **Root Cause:**
  1. Lists `websocket.zed` and `http2_hpack.zed` as `PortCaps = []`, whereas both modules declare `PortCaps = [#net, #foreign];` (`src/net/websocket.zed:4`, `src/net/http2_hpack.zed:3`).
  2. Omits `src/net/tls_stream.zed` from the capability table, API reference, and submodule map.
  3. Claims at line `315` that `quic_decode_frame` decodes `CRYPTO`, `MAX_STREAM_DATA`, and `CONNECTION_CLOSE`, which currently return `#unknownFrameType` (`LZ_05-06`).
- **Recommended Fix:** Update `src/net/README.md` to reflect actual `PortCaps`, include `tls_stream.zed`, and align the QUIC frame list after `LZ_05-06` lands.

---

## Worker `lz_06` — `src/algo/`

### Libzed Full-Stack Audit Report — Worker `lz_06` (`src/algo/`)

- **Worktree:** `/home/luke/Work/libzed-helium-audit` (branch `helium/libzed-audit-20270102`, base `1e4c19e`)
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux, tree-shaken)`)
- **Assigned Scope (READ & EDIT):** `src/algo/`
- **New RTG Regression Suite:** `tests/helium_ldc/lz_06_rtg_tests.zed`
- **Audit Focus:** Phases 9.1(1,2,5), 11.1 — `O(n log n)` scaling (`1x -> 8x <= 9.5x`), Perceus `RC = 1` in-place reuse vs `RC = 2` CoW storms, fail-closed validation, numeric/Euclidean-division soundness, Valgrind `0/0` & `-O0`/`-O3` parity, and corner cases (`0, 1, dup, reverse, max`, BigInt).

---

## 1. Files Audited Line-by-Line (`27 / 27` in `src/algo/`)

Every file in `src/algo/` (5,695 total lines) was read completely line-by-line:

| # | File | Lines | Role |
|---|---|---:|---|
| 1 | `src/algo/README.md` | 346 | Package documentation |
| 2 | `src/algo/graph.zed` | 153 | CSR `DiGraph` & graph algorithms facade |
| 3 | `src/algo/graph/csr.zed` | 219 | CSR build, transpose, DFS pre/post, induced subgraph |
| 4 | `src/algo/graph/topo.zed` | 88 | Kahn min-heap topological sort |
| 5 | `src/algo/graph/scc.zed` | 359 | Iterative Tarjan SCC & Bourdoncle WTO |
| 6 | `src/algo/graph/dom.zed` | 234 | Cooper-Harvey-Kennedy dominators & dominance frontiers |
| 7 | `src/algo/graph/dom_lt.zed` | 302 | Balanced Lengauer-Tarjan Appendix B dominators |
| 8 | `src/algo/graph/cycle.zed` | 114 | Canonical `O(V + E)` BFS shortest directed cycle |
| 9 | `src/algo/fixpoint.zed` | 270 | Granger reduced scalar, DBM/UTVPI, WTO fixpoint facade |
| 10 | `src/algo/fixpoint/kernels.zed` | 318 | Bellman-Ford UTVPI, integer tightening, WTO interval sweep |
| 11 | `src/algo/egraph.zed` | 305 | Flat-arena hash-consed e-graph, saturation, extraction facade |
| 12 | `src/algo/egraph/kernels.zed` | 411 | Hash-consing, rebuild, Knuth-Dijkstra extraction, proof verifier |
| 13 | `src/algo/incremental.zed` | 251 | `ChangeStratum`, budget profiles, `IncDag` facade |
| 14 | `src/algo/incremental/wave.zed` | 173 | Rank min-heap, DAG validator, Adapton early-cutoff wave |
| 15 | `src/algo/peg.zed` | 187 | Packrat PEG, Squirrel left-recursion, bijective printer facade |
| 16 | `src/algo/peg/vm.zed` | 304 | PEG validator, well-formedness checker, iterative Packrat VM |
| 17 | `src/algo/diff_patch.zed` | 197 | `AlphaGraph` hash, semantic diff, impact cone, atomic patch |
| 18 | `src/algo/diff_patch/kernels.zed` | 181 | Snapshot merge, CSR impact BFS, slice append kernels |
| 19 | `src/algo/algo_audit_test.zed` | 141 | Adversarial regression tests |
| 20 | `src/algo/tests/graph_tests.zed` | 126 | Unit tests (`graph`, `csr`, `topo`, `cycle`) |
| 21 | `src/algo/tests/graph_dom_scc_tests.zed` | 74 | Unit tests (`dom`, `scc`) |
| 22 | `src/algo/tests/graph_dom_lt_tests.zed` | 53 | Differential parity & `LtForest` tests (`dom_lt`) |
| 23 | `src/algo/tests/fixpoint_tests.zed` | 192 | Unit tests (`fixpoint`) |
| 24 | `src/algo/tests/egraph_tests.zed` | 224 | Unit tests (`egraph`) |
| 25 | `src/algo/tests/incremental_tests.zed` | 151 | Unit tests (`incremental`) |
| 26 | `src/algo/tests/peg_tests.zed` | 179 | Unit tests (`peg`) |
| 27 | `src/algo/tests/diff_patch_tests.zed` | 143 | Unit tests (`diff_patch`) |

Read-only dependency/caller inspections performed to trace semantics: `zed.manifest`, `src/core/ds.zed`, `src/core/ds/arrays.zed`, `src/core/ds/union_find.zed`, `src/collections/binary_heap.zed`, `src/core/hash.zed`, `src/math/num.zed`, `src/math/num/number_theory.zed`, `src/sys/pmu.zed`, `tests/algo_bench_pmu.zed`, `tests/math_parity_driver.zed`, `tests/w291_sys_proc_pmu_rtg_tests.zed`.

---

## 2. Executive Summary — Confirmed Counts

| Severity | Confirmed | Fixed | Deferred |
|---|---:|---:|---:|
| **P0** (Wrong Answer / Soundness) | 1 | 1 | 0 |
| **P1** (Quadratic `O(N^2)` CoW Cliff / Fail-Closed Correctness) | 4 | 4 | 0 |
| **P2** (Public Kernel Validation Gap) | 1 | 1 | 0 |
| **P3** (Documentation Lockstep) | 1 | 1 | 0 |
| **Total** | **7** | **7** | **0** |

All 7 confirmed defects were reproduced RED first (6 executable RED tests in `tests/helium_ldc/lz_06_rtg_tests.zed` plus stale path verification for `LZ_06-7`), fixed minimally at the root cause, formatted cleanly with `zedc fmt`, and verified GREEN across `-O0`, `-O3`, `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`, live Linux hardware `PERF_COUNT_HW_INSTRUCTIONS` (`1x -> 8x <= 9.5x`), and Valgrind `0/0`.

---

## 3. Detailed Findings

### `LZ_06-1` — Unsound Over-Tightening of Negative Odd Unary UTVPI Constraints (`2 * sx * x <= -(2k+1)`)
- **Severity:** `P0`
- **Classification:** `CONFIRMED` (Fixed)
- **Location:** `src/algo/fixpoint.zed:167-170` (`utvpi_add_unit_two_var`)
- **Root Cause:** For unary UTVPI constraints (`x == y && sx == sy`, encoding `2 * sx * x <= c`), `utvpi_add_unit_two_var` computed:
  ```zed
  eff_c = if x == y && sx == sy {
      if c >= 0 || c mod 2 == 0 { c div 2 } else { c div 2 - 1 } * 2
  } else { c };
  ```
  Zed's `div` operator is **Euclidean division** (`-1 div 2 == -1`, `-3 div 2 == -2`), which already computes `floor(c / 2)` for positive divisor `2`. Subtracting `1` when `c < 0 && c mod 2 != 0` double-adjusted negative odd bounds to `2 * (floor(c / 2) - 1)`:
  - `2*x <= -1` (exact integer tightening `2*x <= -2`, i.e., `x <= -1`) was stored as weight `-4` (`x <= -2`), unsoundly rejecting the valid integer solution `x = -1`.
  - `2*x <= -3` (exact integer tightening `2*x <= -4`, i.e., `x <= -2`) was stored as weight `-6` (`x <= -3`), unsoundly rejecting `x = -2`.
  - `floor_div` was already imported from `src.math.num` at line 24 of `src/algo/fixpoint.zed` and left unused.
- **RED Failure Observed (before fix):**
  - Probe output:
    ```text
    DIVMOD: (-1 div 2)=-1 (-1 mod 2)=1 (-3 div 2)=-2 (-3 mod 2)=1
    UTVPI 2*x <= -1 stored weight: -4 (expected -2)
    UTVPI 2*x <= -1 && -2*x <= 2 (sol x=-1): INFEASIBLE (BUG!)
    UTVPI 2*x <= -3 stored weight: -6 (expected -4)
    UTVPI 2*x <= -3 && -2*x <= 4 (sol x=-2): INFEASIBLE (BUG!)
    ```
  - Brute-force 2-variable differential oracle (`[-4..4]^2`) failed immediately on trial 9 (`UTVPI MISMATCH trial=9 brute_sat=1 got_sat=0`).
  - RTG test (`zedc test tests/helium_ldc/lz_06_rtg_tests.zed`):
    ```text
    FAIL: test "test_lz06_1_utvpi_neg_odd_unary_tightening": test expression evaluated to false
    ```
- **Fix Summary:** Replaced the broken `div`/`mod` adjustment in `src/algo/fixpoint.zed:167` with `(floor_div(c, 2) else #divByZero -> @sentinel 0) * 2`, matching `floor_half` in `src/algo/fixpoint/kernels.zed` and making integer tightening exact and invariant to `div` rounding semantics.
- **GREEN Verification:**
  - `ZED_OPT_LEVEL=0 ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_06_rtg_tests.zed` → `ok: 7/7 tests passed` (150/150 brute-force oracle trials + explicit positive & negative controls pass).
  - `ZED_OPT_LEVEL=3 ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_06_rtg_tests.zed` → `ok: 7/7 tests passed`.

---

### `LZ_06-2` — Spurious `#infeasible` & Unguarded Edge Relaxation on Out-of-Bounds / Mismatched Arrays in `utvpi_bellman_ford_raw` & `utvpi_sssp`
- **Severity:** `P1`
- **Classification:** `CONFIRMED` (Fixed)
- **Location:** `src/algo/fixpoint/kernels.zed:74-137` (`utvpi_bellman_ford_raw` and `utvpi_sssp`)
- **Root Cause:**
  1. Both kernels set `m = srcs.len` without clamping to `min(srcs.len, min(dsts.len, weights.len))`, so shorter `dsts` or `weights` silently synthesized bogus edges targeting vertex `0`.
  2. Neither kernel validated `0 <= u < n && 0 <= v < n` before relaxing `d[v]`. When `v` was out of bounds and `w < 0`, `cand < cur` evaluated `true`, `fp_set(.d, v, cand)` was a silent no-op, yet `.ch' = true` still fired on every round `0..n-1` — causing `utvpi_bellman_ford_raw` to return a spurious `#infeasible` (and `utvpi_sssp` to spin for all `n` rounds).
- **RED Failure Observed (before fix):**
  - Probe output: `BF OOB v=99 w=-1: INFEASIBLE (BUG on OOB edge!)`
  - RTG test:
    ```text
    FAIL: test "test_lz06_2_utvpi_bellman_ford_oob_and_len_guard": test expression evaluated to false
    ```
- **Fix Summary:** Set `m = min(srcs.len, min(dsts.len, weights.len))`, defaulted `fp_get` for `u`/`v` to `-1`, and guarded relaxation with `if u >= 0 && u < n && v >= 0 && v < n` in both `utvpi_bellman_ford_raw` and `utvpi_sssp`.
- **GREEN Verification:**
  - `ZED_OPT_LEVEL=0` and `ZED_OPT_LEVEL=3` `zedc test tests/helium_ldc/lz_06_rtg_tests.zed` → `ok: 7/7 tests passed` (including negative control confirming valid in-bounds negative cycles still return `#infeasible`).

---

### `LZ_06-3` — Quadratic `O(V^2)` CoW Cliff in `compute_dominators_lt` (`lt_build_dfs_tree`, `lt_compress`, `lt_link`, `lt_relax_semi`)
- **Severity:** `P1`
- **Classification:** `CONFIRMED` (Fixed)
- **Location:** `src/algo/graph/dom_lt.zed:38-165, 265-277`
- **Root Cause:** Two distinct Perceus `RC = 2` CoW hazards caused balanced Lengauer-Tarjan dominators (documented `O((V + E) alpha(V, E))`) to run in quadratic `O(V^2)` time:
  1. **Implicit carry-forward on `.pop()` (`-O3` AND `-O0`):** In `lt_build_dfs_tree` (lines 265-276), `match stk_u.pop() { #empty -> {}, (ru, _) -> { stk_u' = ru; } }` (and the identical pattern for `stk_ei`, plus `p.pop()` in `lt_compress` lines 52-55) omitted `stk_u'` in the `#empty -> {}` arm. Implicit loop-variable carry-forward kept `stk_u` and `stk_ei` alive across `.pop()` at `RC = 2`, causing `s1_arr_pop_checked` (`35.12%` of total cycles in `perf report`) to clone the entire DFS stack on every single pop (`O(V^2)`).
  2. **Multi-use `LtForest` struct field reads blocking field stealing at `-O0`:** In `lt_compress`, `lt_link`, and `lt_relax_semi`, multiple reads of `lt.ancestor`, `lt.label`, `lt.semi` preceded `lt with { ... }`. At `-O0` (where `zedc test` runs), field-stealing did not fire across multi-use struct reads, CoW-cloning all `O(V)` arrays on every `lt_link`/`lt_relax_semi` call (`55.1x` / 3.16B instructions at `n = 4096`).
- **RED Failure Observed (before fix):**
  - Hardware PMU `1x -> 8x` (`n = 512 -> 4096`, `taskset -c 0 perf stat -e instructions:u`):
    - `dom_lt` (`-O3`): `15,789,607 -> 686,946,035` (**`43.51x`**, 15x slower than Cooper-Harvey-Kennedy's `45.8M`)
    - `dom_lt_loops` (`-O3`): `15,291,381 -> 682,919,292` (**`44.66x`**)
    - `dom_lt_dag` (`-O0` after `.pop()` fix alone): `57,333,651 -> 3,162,379,016` (**`55.1x`**)
  - RTG test:
    ```text
    FAIL: test "test_lz06_3_dom_lt_linear_scaling_no_cow": test expression evaluated to false
    ```
- **Fix Summary:**
  - Replaced `match stk_u.pop() { #empty -> {}, ... }` in `lt_build_dfs_tree` with explicit total bindings `stk_u' = match stk_u.pop() { #empty -> [], p -> p[0] };` (and same for `stk_ei`).
  - Replaced `p.pop()` in `lt_compress` with a zero-copy backward index loop (`idx = path.len - 1` down to `0`).
  - Unpacked `LtForest` fields into local bindings up front in `lt_compress`, `lt_link`, and `lt_relax_semi` and reconstructed `LtForest(...)` so the old box is immediately dead and all 5 arrays stay `RC = 1` at both `-O0` and `-O3`.
- **GREEN Verification:**
  - Live hardware `PERF_COUNT_HW_INSTRUCTIONS` (`os_pmu_measure`, Core 0):
    - `dom_lt_dag` (`-O3`): `5,404,278 -> 45,435,423` (**`8.4x`**, down from `43.51x` / `687M`)
    - `dom_lt_dag` (`-O0`): `8,237,406 -> 68,149,169` (**`8.2x`**, down from `55.1x` / `3.16B`, **46x speedup at `-O0`**)
    - `lt_compress` (`128 -> 1024`): `80,062 -> 596,686` (**`7.4x`** at `-O3`, **`7.6x`** at `-O0`)
    - `perf report` confirms `0%` in `asm_arr_cow_clone_set`.
  - `test_lz06_3_dom_lt_linear_scaling_no_cow`: **PASS** at both `-O0` and `-O3`, bit-identical parity with `compute_dominators`.

---

### `LZ_06-4` — Quadratic `O(N^2)` CoW Cliff in `eg_union` & `eg_saturate_bounded`
- **Severity:** `P1`
- **Classification:** `CONFIRMED` (Fixed)
- **Location:** `src/algo/egraph.zed:159-171` (`eg_union`)
- **Root Cause:** (Anti-Pattern 2 — multi-use struct field reads blocking in-place field stealing):
  In `eg_union`, `eg.uf` was read three times (`uf_find_root(eg.uf, a)`, `uf_find_root(eg.uf, b)`, `uf_union(eg.uf, ra, rb)`) and `merged = uf_union(eg.uf, ra, rb)` ran outside `eg with { uf = merged[0], ... }`. Disassembly (`objdump -d`) proved `s1_box_take_field` was NOT emitted for `eg.uf` prior to `uf_union`, pinning `eg.uf`, `uf.parent`, and `uf.rank` at `RC = 2`. Every single `eg_union` call (including every rewrite rule inside `eg_saturate_bounded`) executed `asm_arr_cow_clone_set` (`85.78%` of all cycles in `perf report`), copying the entire `O(cap_n)` union-find arrays on every merge (`O(N^2)`).
- **RED Failure Observed (before fix):**
  - Hardware PMU `1x -> 8x` (`n = 256 -> 2048`):
    - `eg_union_only`: `4,345,112 -> 203,677,697` (**`46.88x`**)
    - `egraph_union_rebuild`: `7,786,684 -> 400,068,530` (**`51.38x`**)
    - `egraph_sat_extract`: `24,177,813 -> 1,209,201,474` (**`50.01x`**)
  - RTG test:
    ```text
    FAIL: test "test_lz06_4_egraph_union_and_saturate_linear_scaling": test expression evaluated to false
    ```
- **Fix Summary:** Extracted `local eg_union_commit(eg: EGraph, ra: int, rb: int, rule_id: int) -> (EGraph, bool)` so `eg.uf` has a single consuming use directly inside `eg with { uf = uf_union(eg.uf, ra, rb)[0], pf_lhs = eg.pf_lhs.push(ra), pf_rhs = eg.pf_rhs.push(rb), pf_rule = eg.pf_rule.push(rule_id) }`, allowing `s1_box_take_field` to steal `eg.uf` at `RC = 1`.
- **GREEN Verification:**
  - Live hardware `PERF_COUNT_HW_INSTRUCTIONS` (`os_pmu_measure`, Core 0):
    - `eg_union` (`-O3`): `1,102,468 -> 9,329,125` (**`8.4x`**, down from `51.38x` / `400M`, **43x speedup**)
    - `eg_union` (`-O0`): `1,683,201 -> 13,985,736` (**`8.3x`**)
    - `eg_sat` (`-O3`): `5,171,609 -> 44,533,035` (**`8.6x`**, down from `50.01x` / `1.21B`, **27x speedup**)
    - `eg_sat` (`-O0`): `8,844,203 -> 75,042,066` (**`8.4x`**)
    - `perf report` confirms `0%` in `asm_arr_cow_clone_set`.
  - `test_lz06_4_egraph_union_and_saturate_linear_scaling`: **PASS** at both `-O0` and `-O3`.

---

### `LZ_06-5` — Quadratic `O(|G| * N^2)` CoW Cliff in `peg_parse_left_rec`
- **Severity:** `P1`
- **Classification:** `CONFIRMED` (Fixed)
- **Location:** `src/algo/peg.zed:109-144` (`peg_parse_left_rec`)
- **Root Cause:** (Anti-Pattern 6 — fallback aliasing on error branches):
  Both `match peg_parse_packrat_raw(..., memo0/memo)` expressions in `peg_parse_left_rec` returned `memo0` / `memo` inside their `#invalidRule` and `#cycleDetected` error arms:
  ```zed
  #invalidRule -> (false, next_pos, memo),
  #cycleDetected -> (false, next_pos, memo),
  ```
  Holding `memo` live in the error arms pinned `memo` at `RC = 2` on every call to `peg_parse_packrat_raw`, forcing `peg_set(.memo, mkey, ...)` to invoke `asm_arr_cow_clone_set` (`98.42%` of total runtime in `perf report`!) and copy the entire `|G| * (input.len + 1)` Packrat memo table on every single atom (`O(|G| * N^2)` instead of the documented `O(|G| * N)`).
- **RED Failure Observed (before fix):**
  - Hardware PMU `1x -> 8x` (`256 -> 2048` atoms in `"1+1+...+1"`):
    - `peg_left_rec`: `7,575,712 -> 398,187,737` (**`52.56x`**; `98.42%` cycles in `asm_arr_cow_clone_set`)
  - RTG test:
    ```text
    FAIL: test "test_lz06_5_peg_left_rec_linear_scaling_no_cow": test expression evaluated to false
    ```
- **Fix Summary:** Returned `[]` in the `#invalidRule` and `#cycleDetected` error arms (where `init[0]` / `nxt[0]` is `false`, so `memo` is never read again), releasing `memo` at `RC = 1` into `peg_parse_packrat_raw`.
- **GREEN Verification:**
  - Live hardware `PERF_COUNT_HW_INSTRUCTIONS` (`os_pmu_measure`, Core 0):
    - `peg_lr` (`-O3`): `1,186,420 -> 9,603,580` (**`8.0x`**, down from `52.56x` / `398M`, **41x speedup**)
    - `peg_lr` (`-O0`): `1,534,489 -> 12,382,503` (**`8.0x`**)
    - `perf report` confirms `0%` in `asm_arr_cow_clone_set`.
  - `test_lz06_5_peg_left_rec_linear_scaling_no_cow`: **PASS** at both `-O0` and `-O3`.

---

### `LZ_06-6` — Public Validation Kernels `dp_edges_in_bounds` and `inc_validate_dag_raw` Ignore Trailing Invalid Entries on Mismatched Array Lengths
- **Severity:** `P2`
- **Classification:** `CONFIRMED` (Fixed)
- **Location:** `src/algo/diff_patch/kernels.zed:26-34` (`dp_edges_in_bounds`) and `src/algo/incremental/wave.zed:25-41` (`inc_validate_dag_raw`)
- **Root Cause:**
  - `dp_edges_in_bounds(node_count, edge_src, edge_dst)` looped `i < edge_src.len` without checking `edge_src.len == edge_dst.len`, returning `true` for `(2, [], [99])` and `(2, [0], [1, 99])`.
  - `inc_validate_dag_raw(node_count, srcs, dsts, op_kinds, params)` looped `i < srcs.len` and `i < node_count` without validating `srcs.len == dsts.len && op_kinds.len == node_count && params.len == node_count`, returning `true` for `(2, [], [99], [0, 1], [0, 0])` and `(2, [0], [1], [0, 1, 9], [0, 0])`.
- **RED Failure Observed (before fix):**
  ```text
  FAIL: test "test_lz06_6_public_kernel_len_validation": test expression evaluated to false
  ```
- **Fix Summary:** Added `edge_src.len == edge_dst.len` guard to `dp_edges_in_bounds` and `srcs.len == dsts.len && op_kinds.len == node_count && params.len == node_count` to `inc_validate_dag_raw`.
- **GREEN Verification:** `test_lz06_6_public_kernel_len_validation` passes at both `-O0` and `-O3`.

---

### `LZ_06-7` — Stale File Paths & Missing Test Entry in `src/algo/README.md`
- **Severity:** `P3`
- **Classification:** `CONFIRMED` (Fixed)
- **Location:** `src/algo/README.md:307, 316, 333, 344`
- **Root Cause:** `src/algo/README.md` documented non-existent paths `src/algo/bench_pmu.zed` and `src/algo/tests/bench_pmu_tests.zed` (actual paths: `tests/algo_bench_pmu.zed` and `tests/algo_bench_pmu_tests.zed`), and omitted `src/algo/tests/graph_dom_lt_tests.zed` from Section 6 (`Running Tests`).
- **Fix Summary:** Updated the module map and Section 6 commands in `src/algo/README.md`; verified every single documented `zedc check` and `zedc test` command executes cleanly.

---

## 4. Complete Hardware-PMU `1x -> 8x` Scaling Census (`src/algo/`)

Measured on Core 0 (`taskset -c 0`, Linux `PERF_COUNT_HW_INSTRUCTIONS`, `-O3`):

| Workload | `1x` -> `8x` Size | Before Fix (Ratio) | After Fix (Ratio) | Gate (`<= 9.5x`) |
|---|---:|---:|---:|---|
| `digraph_from_edges` (`csr_build`) | 512 -> 4096 | `8.31x` | `8.31x` | PASS |
| `digraph_reverse` (`csr_reverse`) | 512 -> 4096 | `8.52x` | `8.52x` | PASS |
| `topo_sort` | 512 -> 4096 | `8.28x` | `8.28x` | PASS |
| `tarjan_scc` | 512 -> 4096 | `8.51x` | `8.51x` | PASS |
| `bourdoncle_wto` | 512 -> 4096 | `8.22x` | `8.22x` | PASS |
| `compute_dominators` (CHK + DF) | 512 -> 4096 | `8.45x` | `8.45x` | PASS |
| `compute_dominators_lt` (DAG) | 512 -> 4096 | **`43.51x` (RED)** | **`8.4x`** (`8.2x` `-O0`) | **PASS (FIXED)** |
| `compute_dominators_lt` (loops) | 512 -> 4096 | **`44.66x` (RED)** | **`<= 8.5x`** | **PASS (FIXED)** |
| `lt_compress` (deep chain) | 128 -> 1024 | CoW `.pop()` | **`7.4x`** (`7.6x` `-O0`) | **PASS (FIXED)** |
| `shortest_cycle` | 512 -> 4096 | `8.64x` | `8.64x` | PASS |
| `eg_add_node` | 256 -> 2048 | `8.23x` | `8.23x` | PASS |
| `eg_union` + `eg_rebuild` | 256 -> 2048 | **`51.38x` (RED)** | **`8.4x`** (`8.3x` `-O0`) | **PASS (FIXED)** |
| `eg_saturate_bounded` + `eg_extract_acyclic` | 256 -> 2048 | **`50.01x` (RED)** | **`8.6x`** (`8.4x` `-O0`) | **PASS (FIXED)** |
| `eg_verify_proof_cert` | 512 -> 4096 | `8.33x` | `8.33x` | PASS |
| `inc_dag_build` + `inc_plan_strata` + `inc_eval_batch` | 512 -> 4096 | `8.50x` | `8.50x` | PASS |
| `inc_eval_wave_cutoff` (`N/2` small waves, `RC=1` caller) | 256 -> 2048 | `8.23x` | `8.23x` | PASS |
| `peg_parse_packrat` (`Star` memo) | 256 -> 2048 | `7.96x` | `7.96x` | PASS |
| `peg_parse_left_rec` | 256 -> 2048 | **`52.56x` (RED)** | **`8.0x`** (`8.0x` `-O0`) | **PASS (FIXED)** |
| `peg_print_bijective` | 512 -> 4096 | `7.86x` | `7.86x` | PASS |
| `alpha_graph_hash` | 512 -> 4096 | `8.24x` | `8.24x` | PASS |
| `semantic_diff_snapshots` | 512 -> 4096 | `8.58x` | `8.58x` | PASS |
| `compute_impact_cone` | 512 -> 4096 | `8.39x` | `8.39x` | PASS |
| `apply_patch_atomic` | 512 -> 4096 | `8.27x` | `8.27x` | PASS |
| `wto_solve_fixpoint` | 256 -> 2048 | `8.16x` | `8.16x` | PASS |
| `utvpi_check_feasible` (1-pass relax) | 256 -> 2048 | `7.52x` | `7.52x` | PASS |
| **Negative Control** (`O(n^2)` nested loop) | 128 -> 1024 | Rejected (`> 9.5x`) | Rejected (`> 9.5x`) | PASS (Fails Closed) |

---

## 5. Differential Fuzzing & Verification Commands Run (All GREEN)

- **Differential Property Oracles Executed (all PASS after fixes):**
  - 120 random directed graphs (`n = 1..10`, self-loops, multigraphs, irreducible, non-zero entry): `compute_dominators == compute_dominators_lt`, naive BFS deletion dominance oracle, exact `DF(v)` set oracle, all 4 Bourdoncle WTO axioms, Tarjan SCC reverse-topological invariant, `topo_sort` vs `shortest_cycle` parity.
  - 100 random graphs for `shortest_cycle`: exact edge/distinctness + Floyd-Warshall smallest-cyclic-vertex check.
  - 150 random 2-variable UTVPI systems over `[-4..4]^2`: 100% agreement between `utvpi_check_int_feasible` and brute-force enumeration.
  - 100 random Granger reduced scalars x 25 integers (`[-12..12]`): `scalar_contains_o1`, `scalar_meet`, `scalar_join`, `scalar_widen` exact soundness.
  - 80 random DAGs x 15 incremental waves: bit-exact parity `dag.vals == inc_eval_batch(dag)`.
  - 80 random expression DAGs in `EGraph`: concrete evaluator agreement across saturated e-classes and extracted terms.
- **Formatting:** `zedc fmt --check` clean on all 8 modified/created `.zed` files.
- **Full Check & Test Sweep (`-O0` AND `-O3` with `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`):**
  - `zedc check src/lib.zed` → `ok: functions=5402 ...`
  - `tests/helium_ldc/lz_06_rtg_tests.zed`: `ok: 7/7 tests passed` (`-O0` & `-O3`)
  - All 9 `src/algo/` test suites (`graph_tests`, `graph_dom_scc_tests`, `graph_dom_lt_tests`, `fixpoint_tests`, `egraph_tests`, `incremental_tests`, `peg_tests`, `diff_patch_tests`, `algo_audit_test`): **100% PASS** (`-O0` & `-O3`)
  - All 5 downstream suites (`tests/algo_bench_pmu_tests.zed`, `tests/pushdown_test.zed`, `tests/ds_math_test.zed`, `tests/hardening_test.zed`, `tests/all_test.zed`): **100% PASS** (`-O0` & `-O3`)
  - `tests/math_parity_driver.zed`: identical exit code `7` (`111111 mod 256`) at `-O0` & `-O3`.
- **Valgrind `0/0` (`--leak-check=full --show-leak-kinds=all --errors-for-leak-kinds=all --error-exitcode=99`):**
  - `src/algo/tests/graph_dom_lt_tests.zed` (`-O3`): `0 errors from 0 contexts`, `in use at exit: 0 bytes in 0 blocks`.
  - `tests/math_parity_driver.zed` (`-O3`): `0 errors from 0 contexts`, `in use at exit: 0 bytes in 0 blocks`.

---

## 6. Out-of-Scope Observations (For Sibling Slices / `zedc 0.9.1`)

1. **`zedc 0.9.1` Tooling (`zedc cover` evaluator drift — Phase 12.1):**
   Running `zedc cover src/algo/tests/graph_tests.zed` and `zedc cover src/algo/tests/fixpoint_tests.zed` reports false interpreter failures even though compiled `zedc test` passes 100% at both `-O0` and `-O3`:
   - `zedc cover src/algo/tests/graph_tests.zed` → `test src.algo.tests.graph_tests.test_graph_topo_all_branches error: len expects array, string, Map, or Set`
   - `zedc cover src/algo/tests/fixpoint_tests.zed` → `test src.algo.tests.fixpoint_tests.test_fixpoint_granger_scalar error: binary arithmetic/comparison expects matching int, f64, or rat operands`
   This is a `zedc 0.9.1` `cover` evaluator issue (outside `libzed` `src/algo/`).
2. **Out-of-scope stale doc paths:**
   - `tests/algo_bench_pmu.zed:4` comment still cites `src/algo/bench_pmu.zed`.
   - `src/math/README.md:190` cites `src/math/parity_driver.zed` (actual file: `tests/math_parity_driver.zed`).
3. **Compiler optimization note (`zedc 0.9.1` — `-O0` vs `-O3` field-stealing & `os_pmu_measure` closure drops):**
   - At `-O0`, `zedc` does not perform multi-use struct field stealing across `rec with { ... }`, which exposed the `55.1x` `LtForest` CoW cliff in `dom_lt.zed` (fixed in `src/algo/graph/dom_lt.zed` by unpacking `LtForest` fields up front so both `-O0` and `-O3` stay `RC = 1`).
   - At `-O0`, passing a capturing closure to `src/sys/pmu.zed:144` (`os_pmu_measure`) drops captured heap values inside `work()` before `live_after` is sampled, yielding `live_after < live_before` (whereas `-O3` yields `live_after == live_before`). Not a leak (`ZED_S1_VERIFY_LIVE_ZERO=1` and Valgrind both confirm `0` live objects at exit).

---

## Worker `lz_07` — `src/core/`, `src/lib.zed`, `src/lib_wasi.zed`

### Libzed Full-Stack Audit Report — Worker `lz_07` (`src/core/`, `src/lib.zed`, `src/lib_wasi.zed`)

- **Repository:** `/home/luke/Work/libzed-helium-audit` (branch `helium/libzed-audit-20270102`, base HEAD `1e4c19e`)
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **Protocol:** `language-debugging-checklist` (Rule 0.11 equal-rigor stdlib certification; Phases 2.1, 2.3, 9.1(1,5), 10.1)
- **Assigned Scope (READ & EDIT):** `src/core/`, `src/lib.zed`, `src/lib_wasi.zed`
- **New RTG Regression Suite:** `tests/helium_ldc/lz_07_rtg_tests.zed`

---

## 1. Coverage Summary — Exact Files Read

**In-scope files read line-by-line: `28 / 28` (`6,054` LOC before fixes -> `6,124` LOC after fixes; `100%`).**

Umbrella entrypoints (`2`):
- `src/lib.zed` (`313` LOC)
- `src/lib_wasi.zed` (`295 -> 299` LOC)

`src/core/` production & driver modules (`20`):
- `src/core/brand.zed` (`206 -> 208` LOC)
- `src/core/bytes_util.zed` (`151` LOC)
- `src/core/ds.zed` (`312 -> 325` LOC)
- `src/core/ds/arrays.zed` (`151` LOC)
- `src/core/ds/bit_ops.zed` (`85` LOC)
- `src/core/ds/bitset.zed` (`180 -> 182` LOC)
- `src/core/ds/radix.zed` (`240 -> 242` LOC)
- `src/core/ds/union_find.zed` (`88 -> 103` LOC)
- `src/core/hash.zed` (`383` LOC)
- `src/core/hash/blake3.zed` (`462` LOC)
- `src/core/hash/det.zed` (`154` LOC)
- `src/core/hash/fx.zed` (`57` LOC)
- `src/core/hash/xxh64.zed` (`128` LOC)
- `src/core/ieee754_bits.zed` (`208 -> 213` LOC)
- `src/core/intern.zed` (`344 -> 350` LOC)
- `src/core/intern/avl.zed` (`263 -> 273` LOC)
- `src/core/intern/spelling.zed` (`216 -> 218` LOC)
- `src/core/parity_driver.zed` (`265 -> 267` LOC)
- `src/core/prelude.zed` (`424 -> 431` LOC)
- `src/core/sort_f64.zed` (`153` LOC)

`src/core/` documentation & unit tests (`6`):
- `src/core/README.md` (`311` LOC)
- `src/core/tests/core_brand_ds_tests.zed` (`259` LOC)
- `src/core/tests/core_hash_intern_tests.zed` (`195` LOC)
- `src/core/tests/core_pushdown_tests.zed` (`148` LOC)
- `src/core/tests/ieee754_bits_tests.zed` (`10` LOC)
- `src/core/tests/sort_f64_tests.zed` (`53` LOC)

Read-only cross-references inspected (zero edits made): `zed.manifest`, `src/codec/layer.zed`, `src/codec/text_layers.zed`, `src/collections/search.zed`, `src/crypto/aead_chacha_poly.zed`, `src/linalg/structured.zed`, `src/net/http2_hpack.zed`, `src/sys/signal_deadline/signal_port.zed`, `src/sys/timer.zed`, `src/text/log.zed`, `src/vfs/parity_driver.zed`, and transitive import graph across all `300` library modules in `src/`.

Zero TODOs, FIXMEs, stubs, mocks, placeholders, or `@foreign` declarations exist anywhere in `src/core/`, `src/lib.zed`, or `src/lib_wasi.zed`.

---

## 2. Findings Summary Counts

### In-Scope (`src/core/`, `src/lib.zed`, `src/lib_wasi.zed`)

| Severity | Confirmed | Fixed | Deferred |
|---|---:|---:|---:|
| **P0** | 0 | 0 | 0 |
| **P1** | 6 | 6 | 0 |
| **P2** | 2 | 2 | 0 |
| **P3** | 1 | 0 | 1 |
| **Total** | **9** | **8** | **1** |

### Out-of-Scope & Compiler Findings Reported (NOT edited)
- **2** out-of-scope repository observations (`src/vfs/parity_driver.zed`, `src/sys/signal_deadline/signal_port.zed`)
- **2** `zedc 0.9.1` compiler findings (`-O2`/`-O3` borrow-inference Perceus `RC = 2` regression; `Map` key struct refinement-range rejection on `BrandMeta`)

---

## 3. Confirmed In-Scope Findings (Fixed with RTG Proof)

### `LZ_07-1` — `[P1]` `[CONFIRMED]` `ieee754_bits.frexp_pos` infinite-loops on `0.0`, `-0.0`, negative finite, and `+/-Inf`
- **Location:** `src/core/ieee754_bits.zed:78-94` (`frexp_pos`)
- **Root Cause:** `frexp_pos(ax: f64)` entered unconditional `while .s >= 2.0` (`* 0.5`) and `while .s < 1.0` (`* 2.0`) loops without checking positivity or finiteness. For `ax == 0.0` or `-0.0`, `0.0 * 2.0 == 0.0 < 1.0` loops forever; for negative finite `ax`, `.s` diverges to `-Inf < 1.0` and loops forever; for `+Inf` / `-Inf`, `Inf * 0.5 == Inf >= 2.0` and `-Inf * 2.0 == -Inf < 1.0` loop forever.
- **RED Failure (before fix):**
  `timeout 15 env ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 /tmp/lz07_red_bin`
  → Hung inside `test_lz07_1_frexp_pos_termination()` (`RED_EXIT=124`).
- **Fix Summary:** Added `O(1)` fail-closed guard `if !(ax > 0.0) || !is_finite_f64(ax) { (0, ax) }` in `src/core/ieee754_bits.zed`, preserving exact `(exp, sig)` normalization on all positive finite and subnormal inputs (including `2^-1074 -> (-1074, 1.0)`).
- **GREEN Verification:**
  `LZ_07-1=PASS` (`EXIT=0`, Valgrind `0/0` at `-O0` and `-O3`).

---

### `LZ_07-2` — `[P1]` `[CONFIRMED]` `ieee754_bits.round_even_u` returns negative values for `hi < 0` (and wastes `O(log hi)` on `NaN`) + `pow2_f64` lacks `O(1)` overflow fast-path
- **Location:** `src/core/ieee754_bits.zed:56-74, 97-115` (`pow2_f64`, `round_even_u`)
- **Root Cause:**
  1. `round_even_u(x, hi)` evaluated `if x <= 0.0 { 0 } else if x >= f64(hi) { hi }` before checking `hi <= 0` or `x != x`. For `x = 1.0, hi = -5`, `1.0 >= -5.0` held and returned `-5`, violating the non-negative `[0..=hi]` contract. For `x = NaN`, both guards were false, running `O(log hi)` wasted binary-search iterations.
  2. `pow2_f64(e)` had an `O(1)` underflow guard (`e < -1074 -> 0.0`) but no overflow guard for `e > 1023`, causing huge positive BigInt exponents (e.g. `2^4096`) to execute `O(log e)` squaring iterations with BigInt shifts instead of returning `+Inf` in `O(1)`.
- **RED Failure (before fix):**
  `LZ_07-2=FAIL` (`round_even_u(1.0, -5)` returned `-5`; `500` calls to `pow2_f64(shl(1, 4096))` ran `2,048,000` BigInt `shr` steps).
- **Fix Summary:** Guarded `round_even_u` with `if hi <= 0 || x != x || x <= 0.0 { 0 }`, and added `else if e > 1023 { 1.0 / 0.0 }` to `pow2_f64`.
- **GREEN Verification:**
  `LZ_07-2=PASS` (`EXIT=0`, `src/core/tests/ieee754_bits_tests.zed` PASS, Valgrind `0/0` at `-O0` and `-O3`).

---

### `LZ_07-3` — `[P1]` `[CONFIRMED]` `union_find.{uf_find_root_raw, uf_compress_path, uf_find_raw}` infinite-loop, corrupt `parent`, and fabricate root `0` on cyclic/OOB arrays
- **Location:** `src/core/ds/union_find.zed:11-47` (`uf_set`, `uf_find_root_raw`, `uf_compress_path`, `uf_find_raw`)
- **Root Cause:**
  1. `uf_find_root_raw(parent, x)` had no step bound and no bounds check on `nxt = uf_get(parent, .cur)`: cyclic `parent` (`[1, 0]`) or OOB links (`[5]`, `[-1]`, where `uf_get`'s `@sentinel 0` forms a synthetic cycle `0 -> 5 -> 0`) looped forever.
  2. `uf_compress_path(parent, x, root)` did not check `x < n && root < n`, had no step bound, and called `uf_set` (`else #outOfBounds -> @sentinel []`), so OOB `x` (`uf_compress_path([0], 5, 1)`) destroyed `parent` to `[]` and infinite-looped.
  3. `uf_find_raw(parent, x)` clamped `max(0, uf_find_root_raw(parent, x))`, silently turning an error sentinel `-1` into root `0` and corrupting `parent`.
- **RED Failure (before fix):**
  After fixing `LZ_07-1`, `timeout 15 env ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 /tmp/lz07_mid_bin` printed `LZ_07-1=PASS` and hung inside `test_lz07_3_union_find_raw_termination()` (`MID_EXIT=124`).
- **Fix Summary:** Replaced `uf_set`'s `@sentinel []` with explicit bounds-checked `if i >= 0 && i < xs.len { xs.set(i, v) } else { xs }`; bounded `uf_find_root_raw` by `n` steps with per-hop `0 <= nxt < n` validation returning `-1` on cycle/OOB; bounded `uf_compress_path` by `n` steps with upfront `x < n && root < n` and per-hop `0 <= cur < n` guards; updated `uf_find_raw` to fail closed with `(parent, -1)` when `root < 0`.
- **GREEN Verification:**
  `LZ_07-3=PASS` (`EXIT=0`; `UnionFind` `500 -> 4000` scales `7x–9x` linearly with zero CoW regressions; `core_brand_ds_tests` `3/3 passed`).

---

### `LZ_07-4` — `[P1]` `[CONFIRMED]` `intern.avl.{avl_free_node, avl_alloc_node}` OOB free-list corruption and double-free cycle aliasing
- **Location:** `src/core/intern/avl.zed:52-79` (`avl_alloc_node`, `avl_free_node`)
- **Root Cause:** `avl_free_node(arena, idx)` unconditionally wrote `free_head = idx` and `free_count + 1` without validating `0 <= idx < nodes.len` or checking whether slot `idx` was live (`height > 0`). Freeing `-1`, `999`, or `AVL_NONE` injected invalid indices into `free_head`; freeing any already-freed slot (head or deeper, e.g., `free(0), free(1), free(0)`) forged a cycle in the intrusive free list so repeated `avl_alloc_node` calls returned the same slot index repeatedly, aliasing live AVL nodes. `avl_alloc_node` also lacked `0 <= fh < ns.len` and `max(0, fc - 1)` guards.
- **RED Failure (before fix):**
  `LZ_07-4=FAIL` (OOB frees incremented `free_count` and set `free_head` to `-1`/`999`/`AVL_NONE`; double-free of slot `0` created self-cycle returning `i2 == 0 && i3 == 0`).
- **Fix Summary:** Extracted `avl_free_slot` failing closed (no-op) whenever `idx < 0 || idx >= ns.len || avl_get(ns, idx).height <= 0`; guarded `avl_alloc_node` with `fh != AVL_NONE && fh >= 0 && fh < ns.len` and `max(0, fc - 1)`.
- **GREEN Verification:**
  `LZ_07-4=PASS` (verifying OOB frees, head double-free, and deep `0 -> 1 -> 0` double-free; `core_pushdown_tests` PASS).

---

### `LZ_07-5` — `[P2]` `[CONFIRMED]` `prelude.{cursor_depth, cursor_next_sibling, cursor_prev_sibling}` disagree with `cursor_parent` on self-parenting roots
- **Location:** `src/core/prelude.zed:375-424` (`cursor_next_sibling`, `cursor_prev_sibling`, `cursor_depth_step`)
- **Root Cause:** `cursor_parent` treats `node.parent == c.pos` as root (`#atRoot`), but `cursor_next_sibling`, `cursor_prev_sibling`, and `cursor_depth_step` omitted the `node.parent != pos` guard. On a self-parenting root (`parent: 0, children: [0, 1]`), `cursor_depth` looped `nodes.len` times returning `2` instead of `0`, and `cursor_next_sibling` treated node `0` as its own parent and navigated to child `1` instead of `#noSibling`.
- **RED Failure (before fix):**
  `LZ_07-5=FAIL` (`cursor_depth(c) == 2`, `cursor_next_sibling(c)` returned child `1`).
- **Fix Summary:** Added `if node.parent == c.pos { #noSibling }` in `cursor_next_sibling` and `cursor_prev_sibling`, and `&& node.parent != pos` in `cursor_depth_step`.
- **GREEN Verification:**
  `LZ_07-5=PASS` (`EXIT=0`, Valgrind `0/0` at `-O0` and `-O3`).

---

### `LZ_07-6` — `[P1]` `[CONFIRMED]` `O(N^2)` Perceus `RC = 2` CoW Cloning Storms & `O(target)` Rollback Slice Copies in `BitSet`, `SymMap`, `SymSet`, `AvlArena`, `UndoLog`, and `SpellingIndex`
- **Location:**
  - `src/core/ds.zed:171-180, 255-275` (`bitset_set`, `bitset_clear`, `undo_record`, `undo_rollback`)
  - `src/core/intern.zed:85-115, 217-232` (`sym_map_set`, `sym_map_remove`, `sym_set_insert`, `sym_set_remove`, `spelling_insert`)
  - `src/core/intern/avl.zed:52-79, 192-240` (`avl_alloc_node`, `avl_free_node`, `avl_insert`, `avl_remove`)
- **Root Cause:**
  1. `bitset_set` computed `ws = bs_words_set(bs.words, idx)` outside `bs with { ... }`, pinning `bs.words` at `RC = 2` on every set.
  2. `undo_rollback` used `es0.slice(0, target)` (`O(target)` copy!) and `es0.slice(target, es0.len).reverse()` instead of `O(edits)` `.pop()`, making `N` trial rollbacks at log depth `N` run in `O(N^2)`. Additionally, any `match .es.pop() { #empty -> {}, ... }` without assigning `.es' = []` in `#empty` kept `.es` live across `.pop()` (`RC = 2`).
  3. `sym_map_{set,remove}` and `sym_set_{insert,remove}` reconstructed `SymMap(inner: ...)` / `SymSet(bits: ...)` instead of `m with { inner = ... }` / `s with { bits = ... }`. Disassembly (`objdump -d`) proved `zedc 0.9.1` `-O2`/`-O3` borrow inference marked `m`/`s`/`bs`/`log` as **borrowed** when reconstructed via `Type(...)`, forcing `rc_inc` before mutation (`RC = 2`, **`27,010` `arr_set` clones = `780,000,224 B`!**), whereas single-use `with` updates emit `s1_box_take_field` (`RC = 1` at both `-O0` and `-O3`).
  4. `avl_{alloc_node,free_node,insert,remove}` and `spelling_insert` used `arena with { nodes = ... }` / `idx with { entries = ... }` after prior reads of `arena.nodes` / `idx.entries`, blocking `s1_box_take_field` and forcing full-arena clones on every `avl_insert` and `avl_remove` (`162` clones on `200` removes at `-O3`).
- **RED Failure (before fix):**
  `zedc build --opt=3 tests/helium_ldc/lz_07_rtg_tests.zed -o /tmp/lz07_red_bin && ZED_PROFILE_COW=1 /tmp/lz07_red_bin`
  ```text
  LZ_07-6=FAIL (1x->8x ratios: BitSet=57x SymMap=54x SymSet=56x Avl=25x Undo=69x Spell=8x)
  COW Profile (-O3, before): arr_set=27010 (780000224B)
  ```
- **Fix Summary:**
  - `src/core/ds.zed`: Rewrote `bitset_set` to single-use `b1 = bs with { words = bs_words_set(bs.words, idx) }; b1 with { bit_cap = b1.words.len * DS_WORD_BITS }`; `undo_record` to `log with { entries = log.entries.push(...) }`; `undo_rollback` to `O(edits)` LIFO `.pop()` loop with explicit `#empty -> { .es' = []; }` via `undo_pop_to_mark`.
  - `src/core/intern.zed`: Rewrote `sym_map_{set,remove}` and `sym_set_{insert,remove}` to single-use `m with { inner = ... }` / `s with { bits = ... }`; unpacked `es = idx.entries; bk0 = idx.buckets;` in `spelling_insert`.
  - `src/core/intern/avl.zed`: Unpacked `(nodes, free_head, free_count)` up front in `avl_{alloc_node,free_node,insert,remove}` and routed `avl_remove` through `avl_free_slot(ns, fh, fc, ...)` so `arena` is dead before mutation (`avl_remove` CoW clones dropped from `162` to `0`).
- **GREEN Verification:**
  - **`-O3` (`ZED_PROFILE_COW=1 ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`):**
    ```text
    LZ_07-6=PASS (1x->8x ratios: BitSet=7x SymMap=8x SymSet=7x Avl=8x Undo=7x Spell=9x UF=9x IntArena=7x)
    COW Profile: arr_set=11 (3424B) arr_push=4174 (407952B) box=81912 (3931776B) box_take_shared=5
    ```
    (**`780,000,224 B -> 3,424 B`** — **`227,800x` reduction** in `arr_set` CoW bytes across the full suite; `224 B` before adding the shared `avl_lo` delete test!)
  - **`-O0` (`ZED_PROFILE_COW=1 ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`):**
    ```text
    LZ_07-6=PASS (1x->8x ratios: BitSet=6x SymMap=6x SymSet=7x Avl=10x Undo=7x Spell=9x UF=7x IntArena=7x)
    COW Profile: arr_set=5 (3288B) arr_push=4103 (387208B) box=81912 (3931776B) box_take_shared=0
    ```

---

### `LZ_07-7` — `[P1]` `[CONFIRMED]` `src/lib_wasi.zed` leaks `@foreign("c", "s1_clock_now")` via `signal_port` and omits 5 pure WASI-safe modules
- **Location:** `src/lib_wasi.zed:1-295`
- **Root Cause:** Static transitive import closure audit of all `300` modules in `src/lib.zed` vs `282` modules in `src/lib_wasi.zed` against `zed.manifest` revealed two parity defects:
  1. **`@foreign` C-FFI leak into `lib_wasi.zed`:** Exactly `14` modules in `src/lib.zed` directly or transitively depend on `@foreign("c", ...)` (matching the `14` `'foreign'` grants in `zed.manifest`). `13` were excluded from `src/lib_wasi.zed`, but `src.sys.signal_deadline.signal_port` (`_m247`, manifest grant `clock, foreign`) was mistakenly included — transitively pulling `src/sys/timer.zed` (`@foreign("c", "s1_clock_now")`) into `libzed.wasm` even though `src.sys.timer` was deliberately excluded.
  2. **5 pure zero-capability modules omitted from `lib_wasi.zed`:** `src.codec.layer`, `src.codec.text_layers`, `src.collections.search`, `src.crypto.aead_chacha_poly` (already transitively pulled in via `src.crypto.hkdf_blake3`, missing direct export), and `src.linalg.structured` all have zero `@foreign` calls and zero ambient capabilities yet were omitted from `src/lib_wasi.zed`.
- **RED Failure (before fix):**
  Transitive closure audit of `src/lib_wasi.zed`:
  - `src/lib_wasi.zed -> src/sys/signal_deadline/signal_port.zed -> src/sys/timer.zed` (`@foreign("c", "s1_clock_now")`)
  - `src/lib_wasi.zed -> src/crypto/hkdf_blake3.zed -> src/crypto/aead_chacha_poly.zed` (unlisted transitive module)
  - `5` pure modules missing (`282` vs exact `300 - 14 = 286`).
- **Fix Summary:** Removed `src.sys.signal_deadline.signal_port` from `src/lib_wasi.zed`, added the `5` pure zero-capability modules in canonical sorted order (`_m0.._m285`), and updated `libzed_module_count() -> int = 286;`. (`src.text.log` remains included as the sole non-empty-`PortCaps` WASI-native module: `PortCaps = [#stdio, #clock, #log]`, zero `@foreign`.)
- **GREEN Verification:**
  - `zedc check --no-cache src/lib.zed` → `ok: functions=5508 structs=430 consts=3026 blocks=54615 insts=326745 cryptosafe=141 main=false`
  - `zedc check --no-cache src/lib_wasi.zed` → `ok: functions=5082 structs=392 consts=2797 blocks=51141 insts=305821 cryptosafe=141 main=false`
  - Static closure audit: `STATIC_AUDIT_OK: lib.zed=300, lib_wasi.zed=286 (0 @foreign, 0 unlisted transitive)`.

---

### `LZ_07-8` — `[P2]` `[CONFIRMED]` 9 pure `src/core/` modules omit compile-time `PortCaps = [];` declarations
- **Location:**
  - `src/core/brand.zed`, `src/core/ds.zed`, `src/core/ds/bitset.zed`, `src/core/ds/radix.zed`, `src/core/ds/union_find.zed`, `src/core/intern.zed`, `src/core/intern/spelling.zed`, `src/core/parity_driver.zed`, `src/core/prelude.zed`
- **Root Cause:** `src/core/README.md` and module doc headers specify `PortCaps = []` across every `src/core/` module, yet `9 / 20` production/driver modules omitted the compile-time `PortCaps = [];` statement, disabling `zedc`'s `E_PORT_CAP` capability enforcement.
- **RED Failure (before fix):**
  `PortCaps` scan found only `11 / 20` non-test `src/core/` modules declaring `PortCaps = [];`. Negative control confirmed `zedc 0.9.1` enforces `PortCaps = [];` (`E_PORT_CAP: unit 'lz07_portcap_neg' declares PortCaps = [] but calls 'readFile' requiring capability 'fs'`).
- **Fix Summary:** Added `PortCaps = [];` to all 9 modules (and synchronized `src/core/prelude.zed`'s doc header).
- **GREEN Verification:**
  `core_PortCaps=20/20 + lib/lib_wasi` (`100%` compile-time `PortCaps = [];`), all `zedc check` and `zedc fmt --check` pass cleanly.

---

## 4. Deferred In-Scope Finding (`P3`)

- **`LZ_07-9` `[P3]` (`src/core/README.md` documentation drift, deferred):** `src/core/README.md:281-310` references non-existent `src/core/bench_pmu.zed` and `src/core/tests/core_drivers_tests.zed` and omits `bytes_util.zed`, `ieee754_bits.zed`, `sort_f64.zed`, `tests/ieee754_bits_tests.zed`, and `tests/sort_f64_tests.zed`. Left untouched to keep source edits minimal and strictly code-focused.

---

## 5. `PhysicalRep`, BigInt & Reserved-Tag Certification

`test_lz07_physrep_and_bigint_tag_safety()` verified value equality, `Map`/`Set`/`.sort`, BigInt (`2^70 + 12345`, `i64_min`, `i64_max`, `2^63`, `2^64 - 1`), and reserved-tag bit patterns (`0x7FFF_0000_0000_0000`, `+/-0x4000_0000_0000_0000`) across:
- All 12 `#semantic brand(#tag)` aliases (`ArenaIdx`, `NodeIdx`, `EdgeIdx`, `SymIdx`, `FileIdx`, `ByteOff`, `LineIdx`, `DiagIdx`, `WorkId`, `TxMark`, `SeedKey`, `FrameTag`) and `BrandMeta`
- Core structs (`Pair`, `IntArena`, `StrArena`, `DenseIntMap`, `BitSet`, `UnionFind`, `UndoLog`, `Digest256`, `FramedHasher`, `SplitMix64`, `DetHasher`, `DetBuildHasher`, `FxHasher`, `RollingHash`, `Suggestion`, `SpellingEntry`)
- Bit intrinsics (`popcount`, `clz`, `ctz`, `rotl` including negative shift `-1`, `rotr`, `bswap`, `bitreverse`), `radix_sort_nonneg`/`radix_sort_pairs`, `push_u64_le`/`read_u64_le`, `push_le_bytes`/`read_le_bytes` (16-byte BigInt), `hasher_write_int(i64_min)` vs `hasher_write_int(-i64_min)`, and IEEE-754 `-0.0` / `NaN` round-trips & `sort_f64` total order.
- Result: `PHYSREP=PASS` at `-O0`, `-O1`, `-O2`, `-O3`, and Valgrind `0/0`.

---

## 6. Out-of-Scope & Compiler Observations (NOT Edited)

1. **`src/vfs/parity_driver.zed` (out of scope):** Included in `src/lib.zed` (`_m288`) and `src/lib_wasi.zed` (`_m274`) even though it defines `main() -> int` (unlike all other 299 library modules, and unlike `src/core/parity_driver.zed` and `src/proto/parity_driver.zed`, which are excluded). `zedc check` still reports `main=false` on the umbrellas, so it is non-breaking.
2. **`src/sys/signal_deadline/signal_port.zed` (out of scope):** Module doc header claims `PortCaps = []`, yet it imports `src.sys.timer.{os_monotonic_now_ns}` (`@foreign("c", "s1_clock_now")`), holds `clock, foreign` in `zed.manifest`, and omits `PortCaps = [#clock, #foreign];`. Splitting `MockSignalPort` from `OsSignalPort` would allow pure WASI code to use `MockSignalPort` without `@foreign`.
3. **`zedc 0.9.1` `-O2`/`-O3` borrow-inference Perceus `RC = 2` regression:** Small struct mutators that unpack fields and reconstruct via `Type(...)` (e.g., `ws0 = bs.words; BitSet(words: f(ws0), ...)`) are inferred as taking a **borrowed** first parameter at `-O2`/`-O3`, emitting `rc_inc` before `f` and keeping `bs` alive in the caller (`780 MB` CoW cloning at `-O3` vs `88 B` at `-O0`). Single-use `with` updates (`bs with { words = f(bs.words) }`) emit `s1_box_take_field` and stay `RC = 1` at both `-O0` and `-O3`.
4. **`zedc 0.9.1` `Map` key refinement-range check:** Using a struct with a ranged field (`BrandMeta { ..., erased_bytes: int[0..] = 0, ... }`) as a `Map` key (`mp: BrandMeta ->? int = Map()`) fails `zedc check` with `E_TYPE_MISMATCH: function value violates nested binding range`.

---

## 7. Complete Verification Matrix

All checks executed with `PATH=/tmp/v091_stage/bin:$PATH` and `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`:

- **Umbrella `zedc check --no-cache`:**
  - `src/lib.zed`: `ok: functions=5508 structs=430 consts=3026 blocks=54615 insts=326745 cryptosafe=141 main=false`
  - `src/lib_wasi.zed`: `ok: functions=5082 structs=392 consts=2797 blocks=51141 insts=305821 cryptosafe=141 main=false`
- **Formatter hygiene (`zedc fmt --check`):** `13 / 13` modified files (`12` in-scope + `tests/helium_ldc/lz_07_rtg_tests.zed`) `ok: formatted cleanly`.
- **New RTG suite (`tests/helium_ldc/lz_07_rtg_tests.zed`):**
  - `zedc test`: `ok: 7/7 tests passed`
  - `zedc run`: `LZ_07-1..6=PASS`, `PHYSREP=PASS`, `RTG_RUN_EXIT=0`
  - `-O0` AOT + Valgrind: `EXIT=0`, `in use at exit: 0 bytes in 0 blocks`, `ERROR SUMMARY: 0 errors from 0 contexts`
  - `-O3` AOT + Valgrind: `EXIT=0`, `in use at exit: 0 bytes in 0 blocks`, `ERROR SUMMARY: 0 errors from 0 contexts`
- **Inline `src/core/` `test { ... }` suites (`8/8` files, `44/44` assertions):**
  - `brand.zed` (`3/3`), `ds.zed` (`2/2`), `ds/arrays.zed` (`6/6`), `ds/bit_ops.zed` (`14/14`), `ds/bitset.zed` (`7/7`), `ds/radix.zed` (`7/7`), `hash.zed` (`2/2`), `intern.zed` (`3/3`) — **ALL PASS**.
- **Existing `src/core/tests/*.zed` (`5/5`):**
  - `core_brand_ds_tests.zed` (`3/3`), `core_hash_intern_tests.zed` (`2/2`), `core_pushdown_tests.zed` (`exit=0`), `ieee754_bits_tests.zed` (`exit=0`), `sort_f64_tests.zed` (`exit=0`) — **ALL PASS**.
- **Parity driver (`src/core/parity_driver.zed`):**
  - `-O0` & `-O3`: identical exit code `191`, Valgrind `0/0` (`0 bytes in 0 blocks`, `0 errors from 0 contexts`).
- **Downstream suites (`3/3`):**
  - `tests/ds_math_test.zed` (`7/7`), `tests/pushdown_test.zed` (`11/11`), `tests/all_test.zed` (`1/1`) — **ALL PASS**.

---

## Worker `lz_08` — `src/vfs/`

### Libzed Full-Stack Audit Report: `lz_08` (`src/vfs/`)

- **Worktree:** `/home/luke/Work/libzed-helium-audit` (branch `helium/libzed-audit-20270102`, base HEAD `1e4c19e`)
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **Assigned Scope (READ & EDIT):** `src/vfs/`
- **New RTG Test Suite:** `tests/helium_ldc/lz_08_rtg_tests.zed`
- **Audit Focus:** Phases 2.3, 2.4, 9.1(2), 12.1 — Path traversal/symlink escape, container/cache/spill consistency, corrupt/truncated file fail-closed, read-only/missing-capability errors, and Windows/POSIX path normalization.

---

## 1. Files Read (`24 / 24` in `src/vfs/`)

Every file in `src/vfs/` was read line-by-line:

1. `src/vfs/README.md`
2. `src/vfs/cache.zed`
3. `src/vfs/cache/index.zed`
4. `src/vfs/container.zed`
5. `src/vfs/container/materialize.zed`
6. `src/vfs/core.zed`
7. `src/vfs/core/chain.zed`
8. `src/vfs/parity_driver.zed`
9. `src/vfs/policy.zed`
10. `src/vfs/rar_view.zed`
11. `src/vfs/rar_view/blocks.zed`
12. `src/vfs/resource.zed`
13. `src/vfs/resource/dag_drop.zed`
14. `src/vfs/resource/policy.zed`
15. `src/vfs/slice.zed`
16. `src/vfs/tar_view.zed`
17. `src/vfs/tar_view/header.zed`
18. `src/vfs/vfs_test.zed`
19. `src/vfs/zip_view.zed`
20. `src/vfs/zip_view/headers.zed`
21. `src/vfs/tests/vfs_base_suite.zed`
22. `src/vfs/tests/vfs_res_suite.zed`
23. `src/vfs/tests/vfs_tar_rar_suite.zed`
24. `src/vfs/tests/vfs_zip_suite.zed`

Additional cross-reference files read (read-only) to trace callers and verify codec parity:
`tests/vfs_test.zed`, `tests/vfs_test/cases.zed`, `tests/vfs_bench.zed`, `tests/hardening_test.zed`, `tests/pre_v001_audit_test.zed`, `src/codec/crc.zed`, `src/codec/archive_base.zed`, `src/codec/zip.zed`, `src/codec/zip/headers.zed`, `src/codec/tar.zed`, `src/codec/rar.zed`, `src/codec/rar/rar5_dec.zed`, `src/codec/compress.zed`, `src/codec/gzip.zed`, `src/codec/bzip2_dec.zed`, `src/codec/xz.zed`.

---

## 2. Executive Summary

| Severity | Confirmed | Fixed | Deferred |
|---|---:|---:|---:|
| **P0** | 4 | 4 | 0 |
| **P1** | 5 | 5 | 0 |
| **P2** | 1 | 1 | 0 |
| **P3** | 0 | 0 | 0 |
| **Total** | **10** | **10** | **0** |

- **Investigated False Positives:** 2 (`LZ_08-FP1`: union tuple indexing `lfh_z64[0]` in `vz_verify_lfh` safely lifts `#badZip` under `zedc 0.9.1` verified at `--opt off`/`--opt release` + Valgrind `0/0`; `LZ_08-FP2`: `vfs_hash_slice_bytes` 61-bit FNV-1a multiply verified via `objdump -d` to lower directly to wrapping `imul` + `and` with zero BigInt promotion).
- **Modified In-Scope Files (16):** `src/vfs/cache.zed`, `src/vfs/container.zed`, `src/vfs/container/materialize.zed`, `src/vfs/core.zed`, `src/vfs/core/chain.zed`, `src/vfs/parity_driver.zed`, `src/vfs/policy.zed`, `src/vfs/rar_view.zed`, `src/vfs/rar_view/blocks.zed`, `src/vfs/resource/policy.zed`, `src/vfs/slice.zed`, `src/vfs/tar_view.zed`, `src/vfs/tar_view/header.zed`, `src/vfs/vfs_test.zed`, `src/vfs/zip_view.zed`, `src/vfs/zip_view/headers.zed`.
- **New RTG Test File (1):** `tests/helium_ldc/lz_08_rtg_tests.zed` (11/11 tests GREEN, `zedc run` exit 0, Valgrind `0 errors / 0 leaks` at both `--opt off` and `--opt release` with `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`, `zedc fmt --check` clean on all 17 files).

---

## 3. Detailed In-Scope Findings

### `LZ_08-1` — Direct `parity_driver.main()` Call Breaks `src/vfs/vfs_test.zed` Under `zedc 0.9.1`
- **Severity:** `P0`
- **Location:** `src/vfs/vfs_test.zed:490`, `src/vfs/parity_driver.zed:21`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** `src/vfs/vfs_test.zed` (the primary documented test suite in `src/vfs/README.md`) invoked `parity_driver.main() == 1111` directly. `zedc 0.9.1` enforces `E_MAIN_NOT_CALLABLE`, rejecting both `zedc check src/vfs/vfs_test.zed` and `zedc test src/vfs/vfs_test.zed`.
- **RED Output:**
  ```
  $ PATH=/tmp/v091_stage/bin:$PATH zedc check src/vfs/vfs_test.zed
  error: check error: [src.vfs.vfs_test] E_MAIN_NOT_CALLABLE: `main` cannot be called directly
  ```
- **Fix Summary:** Extracted the parity runner body in `src/vfs/parity_driver.zed` into `vfs_parity_run() -> int`, delegated `main() -> int = vfs_parity_run();`, and updated `src/vfs/vfs_test.zed:490` to call `parity_driver.vfs_parity_run() == 1111`.
- **GREEN Verification:**
  ```
  $ PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc check src/vfs/vfs_test.zed && zedc test src/vfs/vfs_test.zed
  ok: functions=565 structs=39 consts=344 blocks=8729 insts=58891 cryptosafe=0 main=false
  ok: 1/1 tests passed
  ```

---

### `LZ_08-2` — Path Normalizer & Chain Splitter Allow C0 Controls (`0x01..0x1F`), DEL (`0x7F`), and Silently Truncate Non-Byte Integers
- **Severity:** `P1`
- **Location:** `src/vfs/slice.zed:250-365` (`vfs_valid_utf8`, `vfs_normalize_vfs_path`, `vfs_split_chain`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. Despite its docstring promising rejection of control characters with `#unsafeArchivePath` (and `src/codec/archive_base.zed:archive_validate_path` rejecting `0x00..0x1F`, `0x7F`, and non-byte ints), `vfs_normalize_vfs_path` only checked `codec_get_u8(raw, i) == 0`, admitting `\n`, `\r`, `\t`, `\x1b` (ESC), and `0x7F` (DEL).
  2. Both `vfs_valid_utf8` and `vfs_split_chain` read bytes through `codec_get_u8` (`bitAnd(x, 255)`), silently truncating out-of-range integers (e.g., `353` -> `'a'`, `-1` -> `255`) instead of failing closed.
- **RED Output:**
  ```
  FAIL: test "test_lz08_2_path_controls_and_nonbyte": test expression evaluated to false
  ```
- **Fix Summary:** Updated `vfs_valid_utf8` and `vfs_split_chain` in `src/vfs/slice.zed` to inspect raw `[int]` elements directly and fail closed with `#unsafeArchivePath` on any value `< 32`, `== 127`, or `> 255`.
- **GREEN Verification:** `test_lz08_2_path_controls_and_nonbyte` passes under `zedc test tests/helium_ldc/lz_08_rtg_tests.zed` (`ok: 11/11 tests passed`).

---

### `LZ_08-3` — ZIP64 Multi-Disk Sentinel Bypass, Unchecked ZIP64 Split-Disk Fields, CD-over-ZIP64-EOCD Overlap, and Missing CD `disk_start` Check
- **Severity:** `P0`
- **Location:** `src/vfs/zip_view/headers.zed:70-130` (`vz_resolve_cd`, `vz_resolve_cd_zip64`), `src/vfs/zip_view.zed:262-280` (`vz_parse_entry`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `vz_resolve_cd` only entered `vz_resolve_cd_zip64` when `cnt32/sz32/off32` held sentinels, allowing `disk_no = 0xFFFF`, `cd_disk = 0xFFFF`, or `disk_entries = 0xFFFF` with non-saturated `cnt32/sz32/off32` to bypass ZIP64 resolution entirely.
  2. `vz_resolve_cd_zip64` omitted single-disk validation on ZIP64 Locator (`loc_disk != 0`, `total_disks > 1`) and ZIP64 EOCD (`disk_no != 0`, `cd_disk != 0`, `disk_entries != total_entries`).
  3. `vz_resolve_cd_zip64` bounded the Central Directory against `loc_off = eocd - 20` instead of `z64`, permitting the Central Directory to overlap the 56-byte ZIP64 EOCD record.
  4. `vz_parse_entry` did not reject Central Directory entries with `disk_start != 0` (offset `+34`).
- **RED Output:**
  ```
  FAIL: test "test_lz08_3_zip64_multidisk_and_overlap": test expression evaluated to false
  ```
- **Fix Summary:** Updated `vz_resolve_cd` and `vz_resolve_cd_zip64` in `src/vfs/zip_view/headers.zed` to match `src/codec/zip/headers.zed` (triggering ZIP64 on all 6 sentinels, enforcing single-disk ZIP64 locator/record invariants, and bounding CD strictly before `z64`), and rejected `disk_start != 0` in `src/vfs/zip_view.zed:vz_parse_entry`.
- **GREEN Verification:** `test_lz08_3_zip64_multidisk_and_overlap` passes (`ok: 11/11 tests passed`).

---

### `LZ_08-4` — ZIP Symlink Mount Confusion, LFH/CD Filename Spoofing, Directory Payload Smuggling, and Windows Backslash Directory Miscategorization
- **Severity:** `P1`
- **Location:** `src/vfs/zip_view.zed:212-290` (`vz_finish_entry`, `vz_parse_entry`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `vz_parse_entry` ignored `version_made_by` (`+4`) and `external_file_attributes` (`+38`), silently mounting UNIX/macOS symbolic links (`os in {3, 19}`, `(ext_attr >> 16) & 0o170000 == 0o120000`) as regular files whose contents are the symlink target path.
  2. `vz_finish_entry` verified LFH metadata via `vz_verify_lfh` without verifying that the LFH filename matches the CD filename, permitting LFH/CD polyglot spoofing (e.g., CD `"safe.txt"` vs LFH `"../../evil"`).
  3. Directory entries (`is_dir == true`) were not checked for zero payload sizes, permitting smuggled data on directory headers.
  4. `vz_finish_entry` only recognized trailing `'/'` (`47`) as a directory marker, misclassifying Windows backslash directories (`"sub\\"`) as regular files and rejecting `".\\"` root entries.
- **RED Output:**
  ```
  FAIL: test "test_lz08_4_zip_symlink_lfh_dir": test expression evaluated to false
  ```
- **Fix Summary:** Rejected UNIX/macOS `S_IFLNK` entries with `#unsafeArchivePath`, enforced LFH/CD filename byte equality for regular files, rejected non-zero directory payloads with `#badZip`, and treated trailing `'/'` or `'\\'` consistently as directory separators.
- **GREEN Verification:** `test_lz08_4_zip_symlink_lfh_dir` passes (`ok: 11/11 tests passed`).

---

### `LZ_08-5` — TAR Embedded-NUL GNU `'L'` Smuggling, Single-Zero-Block Trailing Smuggling, Directory Payload Smuggling, and Symlink/Hardlink Escape
- **Severity:** `P0`
- **Location:** `src/vfs/tar_view.zed:48-175`, `src/vfs/tar_view/header.zed:199-245`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. GNU `'L'` LongName handling called `archive_trim_nul`, truncating at the first NUL byte (`"ok.txt\0../../etc/passwd\0"` -> `"ok.txt"`) instead of failing closed with `#unsafeArchivePath`.
  2. `vt_step` terminated immediately upon the first all-zero 512-byte block and ignored any smuggled or unaligned trailing bytes after it (single-vs-double zero-block TAR smuggling differential).
  3. Directory entries (`tf == '5'` or trailing-slash) carrying non-zero payload size were silently accepted instead of failing closed with `#badTar`.
  4. Symlink (`'2'`) and hardlink (`'1'`) targets in header `linkname`, PAX `linkpath=`, and GNU `'K'` (`75`) were never validated for traversal/absolute escapes (and GNU `'K'` fell into `vt_step_entry`'s `else` branch, clobbering pending GNU `'L'` `next_path`).
- **RED Output:**
  ```
  FAIL: test "test_lz08_5_tar_smuggling_and_symlinks": test expression evaluated to false
  ```
- **Fix Summary:** Added `vt_trim_trailing_nuls` (preserving embedded NULs for fail-closed path rejection), `vt_tail_is_zero_blocks` (requiring 512-byte aligned all-zero tails after EOF sentinel), `vt_parse_pax_ext` (extracting PAX `linkpath=` while keeping `vt_parse_pax` signature unchanged), GNU `'K'` metadata handling with dangling check, directory zero-size enforcement, and fail-closed `vfs_normalize_vfs_path` validation on non-empty symlink/hardlink targets.
- **GREEN Verification:** `test_lz08_5_tar_smuggling_and_symlinks` passes (`ok: 11/11 tests passed`).

---

### `LZ_08-6` — RAR5 Unvalidated `ENDARC`, Trailing Smuggled Data, `UNPACKED_SIZE_UNKNOWN`, Directory Payload/CRC Smuggling, and Symlink/Redirection Extra Record Bypass
- **Severity:** `P0`
- **Location:** `src/vfs/rar_view.zed:67-272`, `src/vfs/rar_view/blocks.zed:55-90`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `ENDARC` (`htype == 5`) unconditionally ended parsing with `#ok` without validating split flags (`hflags & 24`), illegal data area (`hflags & 2`), encrypted/corrupt extra records (`hflags & 1`), mandatory `endarc_flags`, or `EFL_NEXT_VOLUME` (`endarc_flags & 1`).
  2. `vfs_mount_rar5` checked `!st.done` without checking `st.p != s.len`, silently accepting arbitrary trailing/smuggled bytes after `ENDARC`.
  3. `vr_finish_file` failed to reject `fflags & 8` (`UNPACKED_SIZE_UNKNOWN`), non-zero directory payloads/CRCs, non-directory filenames ending in `'/'`/`'\\'`, and RAR5 File Redirection extra records (`type == 5`: Unix/Windows symlinks, NTFS junctions, hardlinks).
- **RED Output:**
  ```
  FAIL: test "test_lz08_6_rar5_eoa_trailing_and_symlink": test expression evaluated to false
  ```
- **Fix Summary:** Added `vr_extra_scan` (detecting both encryption `type == 1` and redirection/symlink `type == 5`) and `vr_validate_endarc` in `src/vfs/rar_view/blocks.zed`, and enforced exact EOF (`st.p == s.len`), `fflags & 8` rejection, directory zero-size/zero-CRC checks, non-dir trailing-separator rejection, and redirection `#unsafeArchivePath` rejection in `src/vfs/rar_view.zed`.
- **GREEN Verification:** `test_lz08_6_rar5_eoa_trailing_and_symlink` passes (`ok: 11/11 tests passed`).

---

### `LZ_08-7` — Two-Tier `VfsSliceCache` Cross-Tier Stale Read, Spill FD Leak, and Zero-Cap Unbounded Insert
- **Severity:** `P1`
- **Location:** `src/vfs/cache.zed:309-425` (`vfs_lru_insert`, `vfs_cache_insert`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `vfs_cache_insert` inserted into `mem` or `spill` without invalidating the same `(parent_id, path)` key in the opposite tier. Overwriting a `mem` key with a `spill` slice caused `vfs_cache_get` (which checks `mem` first) to serve stale bytes while the spill FD sat orphaned; overwriting a `spill` key with a `mem` slice leaked the shadowed spill FD and byte accounting until cache clear.
  2. `vfs_lru_insert` only checked `s.len > tier.cap_bytes`, allowing unbounded 0-byte entries into disabled (`cap_bytes <= 0`) tiers and allowing negative `s.len` to corrupt `used_bytes`.
- **RED Output:**
  ```
  FAIL: test "test_lz08_7_cache_cross_tier_and_zerocap": test expression evaluated to false
  ```
- **Fix Summary:** Added `vfs_lru_remove_key` in `src/vfs/cache.zed` to evict opposite-tier collisions (releasing spill tracker accounting when moving `spill -> mem`) and tightened `vfs_lru_insert` / `vfs_cache_insert` guards to reject `s.len < 0 || cap_bytes <= 0 || s.len > cap_bytes`.
- **GREEN Verification:** `test_lz08_7_cache_cross_tier_and_zerocap` passes (`ok: 11/11 tests passed`).

---

### `LZ_08-8` — `vfs_open_compressed_tar` Wrong Error on Exhausted Budget, Ratio-Floor / Zero-Ratio Mismatch, and `vfs_decompress_entry_raw` Unchecked Negative Size / Format Fallback
- **Severity:** `P1`
- **Location:** `src/vfs/container.zed:84-94` (`vfs_open_compressed_tar`), `src/vfs/container/materialize.zed:127-160` (`vfs_decompress_entry_raw`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. When `rem < 0`, `vfs_open_compressed_tar` still copied `raw_comp` and called `comp_decode_limited`, causing bzip2 streams to fail with `#badBzip2` instead of `#limitExceeded`.
  2. Passing `st.allowance.cfg.max_compression_ratio` directly to `comp_decode_limited` invoked `archive_ratio_ok` (256 B floor, `max_ratio <= 0` disables cap) instead of `VfsAllowance`'s contract (4096 B floor, `max_ratio <= 0` fails closed above 4096 B). Valid `<= 4096` B `.tar.gz` archives failed under tight ratio caps, while `max_ratio = 0` bombs inflated up to 64 MiB before rejection.
  3. `vfs_decompress_entry_raw` did not reject `rec.uncomp_size < 0` explicitly and fell through to `rar5_unpack_huff_lzss` for non-ZIP/non-RAR5 formats (e.g., `VFS_FMT_TAR`).
- **RED Output:**
  ```
  FAIL: test "test_lz08_8_compressed_tar_budget_and_ratio": test expression evaluated to false
  ```
- **Fix Summary:** Failed closed early on negative/exhausted budget in `vfs_open_compressed_tar`, computed an exact `VfsAllowance`-tight `eff_cap` respecting the 4096 B floor and `max_ratio <= 0` cap before calling `comp_decode_limited(..., eff_cap, 0)`, and explicitly guarded `rec.uncomp_size < 0` and `format != VFS_FMT_ZIP() && format != VFS_FMT_RAR5()` in `vfs_decompress_entry_raw`.
- **GREEN Verification:** `test_lz08_8_compressed_tar_budget_and_ratio` passes (`ok: 11/11 tests passed`).

---

### `LZ_08-9` — Nesting-Depth Guard Bypass in `vfs_walk_recursive` & Single-Segment `vfs_resolve_chain_impl`, Plus Missing `.tgz`/`.tbz2`/`.txz` Walk Probing
- **Severity:** `P1`
- **Location:** `src/vfs/core.zed:186` (`vfs_walk_recursive`), `src/vfs/core/chain.zed:137,215` (`vfs_resolve_chain_impl`, `vfs_should_probe_nested`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `vfs_walk_recursive` only checked `max_nesting_depth - depth < 0`; negative `allowance.depth` inflated remaining depth instead of failing closed like `vfs_allowance_enter_nested`.
  2. `vfs_resolve_chain_impl` only called `vfs_allowance_enter_nested` inside the intermediate hop loop (`0 .. segs.len - 2`), completely skipping depth validation on single-segment chains (`depth > max_nesting_depth` or `< 0`).
  3. `vfs_should_probe_nested` probed `.gz`/`.bz2`/`.xz` but omitted standard compressed tarball suffixes `.tgz`, `.txz`, and `.tbz2`.
- **RED Output:**
  ```
  FAIL: test "test_lz08_9_depth_bounds_and_short_tar_exts": test expression evaluated to false
  ```
- **Fix Summary:** Enforced `depth < 0 || max_nesting_depth < 0 || depth > max_nesting_depth -> #limitExceeded` in both `vfs_walk_recursive` and `vfs_resolve_chain_impl`, and added case-insensitive `.tgz`, `.txz`, and `.tbz2` probes to `vfs_should_probe_nested`.
- **GREEN Verification:** `test_lz08_9_depth_bounds_and_short_tar_exts` passes (`ok: 11/11 tests passed`).

---

### `LZ_08-10` — `res_retry_run` Masks Deadline `#timeout` Behind `#retryExhausted` / `#nonRetryableErr`, and `vfs_decide_materialization` Accepts Negative `uncompressed_size`
- **Severity:** `P2`
- **Location:** `src/vfs/resource/policy.zed:66-84` (`res_retry_run`), `src/vfs/policy.zed:133` (`vfs_decide_materialization`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. When an attempt overran `deadline_ns` (`hit_dl == true`), `res_retry_run` returned `#timeout` for `code == 0` and mid-retry `code == 1`, but masked `#timeout` as `#nonRetryableErr` (for `code != 1`) or `#retryExhausted` (for final retry `att >= max_retries`), contradicting `res_hedge_run`.
  2. `vfs_decide_materialization` returned `VFS_PLAN_ZERO_COPY` or `VFS_PLAN_MEM_CACHE` for negative `uncompressed_size < 0` instead of failing closed with `#limitExceeded`.
- **RED Output:**
  ```
  FAIL: test "test_lz08_10_retry_deadline_and_neg_size": test expression evaluated to false
  ```
- **Fix Summary:** Checked `if hit_dl` before inspecting `code` in `src/vfs/resource/policy.zed:res_retry_run`, and guarded `if uncompressed_size < 0 { #limitExceeded }` in `src/vfs/policy.zed:vfs_decide_materialization`.
- **GREEN Verification:** `test_lz08_10_retry_deadline_and_neg_size` passes (`ok: 11/11 tests passed`).

---

### Investigated False Positives
- **`LZ_08-FP1` (`FALSE POSITIVE`):** `src/vfs/zip_view/headers.zed:237-240` (`lfh_z64[0]` on `(int, int, int) | #badZip`). Empirically tested with `zedc build --opt off` / `--opt release` + Valgrind: Zed lifts `#badZip` through tuple indexing so `lfh_z64[0]` evaluates to `#badZip`, `#badZip != uncomp_size` evaluates to `true`, and `vz_verify_lfh` fails closed with `#badZip` and `0/0` Valgrind errors.
- **`LZ_08-FP2` (`FALSE POSITIVE`):** `src/vfs/slice.zed:73-83` (`vfs_hash_slice_bytes` 61-bit FNV-1a multiply). Disassembly via `objdump -d` confirmed `zedc 0.9.1` lowers `bitAnd(x * 16777619, mask61)` to wrapping hardware `imul %rsi, %rdi` + `and` with zero BigInt promotion.

---

## 4. Full GREEN Verification Commands & Output

```bash
PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 bash -c '
for f in \
  tests/helium_ldc/lz_08_rtg_tests.zed \
  src/vfs/vfs_test.zed \
  src/vfs/tests/vfs_base_suite.zed \
  src/vfs/tests/vfs_res_suite.zed \
  src/vfs/tests/vfs_zip_suite.zed \
  src/vfs/tests/vfs_tar_rar_suite.zed \
  tests/vfs_test.zed \
  tests/vfs_bench.zed \
  tests/hardening_test.zed \
  tests/pre_v001_audit_test.zed \
  tests/wave4_audit_test.zed \
  tests/const_stack/const_stack_test.zed
do
  zedc check "$f" && zedc test "$f" || exit 1
done
zedc run tests/helium_ldc/lz_08_rtg_tests.zed
zedc run src/vfs/parity_driver.zed
'
```

Observed results:
- `tests/helium_ldc/lz_08_rtg_tests.zed`: `ok: 11/11 tests passed`, `zedc run` exit `0`
- `src/vfs/vfs_test.zed`: `ok: 1/1 tests passed`
- `src/vfs/tests/vfs_base_suite.zed`: `ok: 1/1 tests passed`
- `src/vfs/tests/vfs_res_suite.zed`: `ok: 1/1 tests passed`
- `src/vfs/tests/vfs_zip_suite.zed`: `ok: 1/1 tests passed`
- `src/vfs/tests/vfs_tar_rar_suite.zed`: `ok: 1/1 tests passed`
- `tests/vfs_test.zed`: `ok: 10/10 tests passed`
- `tests/vfs_bench.zed`: `ok: 1/1 tests passed`
- `tests/hardening_test.zed`: `ok: 7/7 tests passed`
- `tests/pre_v001_audit_test.zed`: `ok: 8/8 tests passed`
- `tests/wave4_audit_test.zed`: `ok: 6/6 tests passed`
- `tests/const_stack/const_stack_test.zed`: `ok: 6/6 tests passed`
- `src/vfs/parity_driver.zed`: exit `87` (`1111 mod 256`) at both `--opt off` and `--opt release`
- **Valgrind (`--opt off` & `--opt release`, `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`):** `ERROR SUMMARY: 0 errors from 0 contexts`, `in use at exit: 0 bytes in 0 blocks` (`VG_OFF=0`, `VG_REL=0`, `PAR_OFF=87`, `PAR_REL=87`).
- **CanonFmt:** `zedc fmt --check` clean on `tests/helium_ldc/lz_08_rtg_tests.zed` and all 16 modified `src/vfs/` files.

---

## 5. Out-of-Scope Findings (Sibling Packages — Not Edited)

1. **`tests/collections_cover_tests.zed:218` & `tests/core_drivers_tests.zed:18,38` (`E_MAIN_NOT_CALLABLE`):** Both test suites call `parity_driver.main()` directly and fail `zedc check` under `zedc 0.9.1` with `E_MAIN_NOT_CALLABLE: main cannot be called directly`.
2. **`src/codec/zip.zed:115-145` (`zip_parse_cd_entry`):** Does not check `version_made_by` (`+4`) / `external_file_attributes` (`+38`) for UNIX/macOS symbolic links (`S_IFLNK = 0o120000`), extracting ZIP symlinks as regular files.
3. **`src/codec/tar.zed:115-150` (`tar_step_entry`, `tar_step_meta`):** Skips TAR symlink (`'2'`) and hardlink (`'1'`) entries without validating `linkname`, PAX `linkpath=`, or GNU `'K'` (`75`) targets against path traversal/escape; GNU `'K'` also falls into `tar_step_entry`'s `else` branch and prematurely clears pending `next_path`.
4. **`src/codec/rar/rar5_dec.zed:34-65,150-190` (`rar5_extra_has_crypt`, `rar5_finish_file`):** Scans only `rec_type == 1` (encryption) and ignores RAR5 File Redirection extra records (`rec_type == 5`, Unix/Windows symlinks, NTFS junctions, hardlinks), extracting RAR5 symlinks as regular files.
5. **`src/codec/bzip2_dec.zed:62` (`bz2_decode_limited`):** Conflates `max_out < 0` with `data.len < 14`, returning `#badBzip2` instead of `#limitExceeded` (inconsistent with `def_inflate` and `lzma2_decode`).

---

## Worker `lz_09` — `src/collections/`

### Libzed Full-Stack Audit Report: `lz_09` (`src/collections/`)

- **Worktree:** `/home/luke/Work/libzed-helium-audit` (base HEAD `1e4c19e`)
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **Assigned Scope (READ & EDIT):** `src/collections/` + `tests/helium_ldc/lz_09_rtg_tests.zed`
- **New RTG Test Suite:** `tests/helium_ldc/lz_09_rtg_tests.zed`
- **Audit Focus (Phases 9.1(1,2,5), 11.1):** `O(n log n)` scaling (`RC == 2` CoW swaps), resize/rehash/load-factor transitions (`cap-1`, `cap`, `cap+1`), Robin Hood & generational handle ABA, BigInt/`NaN`/`-0.0` keys, and overwrite/remove RC drops.

---

## 1. Files Read (`22 / 22` in `src/collections/`)

Every file in `src/collections/` was read line-by-line:

1. `src/collections/README.md`
2. `src/collections/bimap_dyn.zed`
3. `src/collections/binary_heap.zed`
4. `src/collections/btree.zed`
5. `src/collections/btree_scan.zed`
6. `src/collections/deque.zed`
7. `src/collections/fast_map.zed`
8. `src/collections/interval_set.zed`
9. `src/collections/keyed_graph_backlinks.zed`
10. `src/collections/keyed_graph_backlinks_test.zed`
11. `src/collections/robin_hood.zed`
12. `src/collections/robin_hood_core.zed`
13. `src/collections/robin_hood_rc1.zed`
14. `src/collections/robin_hood_test.zed`
15. `src/collections/robin_hood_unique.zed`
16. `src/collections/search.zed`
17. `src/collections/unique_arena.zed`
18. `src/collections/tests/binary_heap_tests.zed`
19. `src/collections/tests/containers_d19_rtg_tests.zed`
20. `src/collections/tests/containers_prelude_tests.zed`
21. `src/collections/tests/fast_map_tests.zed`
22. `src/collections/tests/unique_arena_tests.zed`

Additional cross-reference files read (read-only): `src/core/ds/arrays.zed`, `src/core/hash/fx.zed`, `tests/collections_cover_tests.zed`, `tests/collections_bench_pmu.zed`, `tests/collections_keyed_graph_backlinks_bench.zed`.

---

## 2. Executive Summary

| Severity | Confirmed | Fixed | Deferred |
|---|---:|---:|---:|
| **P0** | 2 | 2 | 0 |
| **P1** | 6 | 6 | 0 |
| **P2** | 0 | 0 | 0 |
| **P3** | 1 | 1 | 0 |
| **Total** | **9** | **9** | **0** |

- **Investigated False Positives / Non-Applicable Checks:** 2 (`LZ_09-FP1`: `src/collections/interval_set.zed` ping-pong merge sort `iset_from_pairs` and two-pointer `iset_union` verified `O(n log n)` / `O(n)` even on 8,000 strictly disjoint intervals — `6ms` and `10ms` at `--opt release`; `LZ_09-FP2`: `NaN`/`-0.0` float-key audit — `rg "f64|float|NaN|nan|0\.0" src/collections/` confirmed zero `f64` keys or containers anywhere in `src/collections/`, with all keyed collections using `int` or `Utf8String`).
- **Root-Cause Architectural Discovery (Verified via `objdump -d`):** Under `zedc 0.9.1` Perceus borrow inference, any mutating function taking a struct parameter `m` that only reads `m.field` and constructs a fresh `Struct(...)` (instead of using `m with { arr = empty }` field-swap reuse) causes `m` to be inferred as **borrowed**. Extracting an array field from a borrowed struct emits `add $1, -0x10(%reg)` (`RC = 2`) and skips dropping `m` before mutation, turning every `set`/`push`/`pop` into a full `O(n)` CoW clone and degrading `n`-op workloads to **`O(n^2)`**. Replacing fresh-struct rebuilds with `m1 = m with { arr = empty }` forces owned parameter inference, decrements extracted array RCs back from `2` to `1` in-place, and eliminates up to **247x** quadratic overhead.
- **Modified In-Scope Files (13):** `src/collections/bimap_dyn.zed`, `src/collections/binary_heap.zed`, `src/collections/btree.zed`, `src/collections/btree_scan.zed`, `src/collections/deque.zed`, `src/collections/fast_map.zed`, `src/collections/keyed_graph_backlinks.zed`, `src/collections/robin_hood.zed`, `src/collections/robin_hood_core.zed`, `src/collections/robin_hood_rc1.zed`, `src/collections/robin_hood_unique.zed`, `src/collections/unique_arena.zed`, `src/collections/README.md`.
- **New RTG Test File (1):** `tests/helium_ldc/lz_09_rtg_tests.zed` (`10/10` tests GREEN, `zedc run` exit `0`, Valgrind `0 errors / 0 leaks` at both `--opt off` and `--opt release` under `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`, `zedc fmt --check` clean on all 13 `.zed` files).

### Before vs. After Scaling Benchmark Summary (`--opt release`, wall-clock ms)

| Container Workload | Size `N` | Before (RED) | After (GREEN) | Speedup |
|---|---:|---:|---:|---:|
| `bimap` (`insert_strict` + `remove_key`) | `4,000` | `743 ms` (`O(n^2)`) | `3 ms` (`O(n)`) | **247x** |
| `keyed_graph` (`insert` + `add_edge` + `remove_node`) | `4,000` | `1,052 ms` (`O(n^2)`) | `14 ms` (`O(n)`) | **75x** |
| `unique_arena` (`alloc` + `set` + `free`) | `4,000` | `456 ms` (`O(n^2)`) | `2 ms` (`O(n)`) | **228x** |
| `dsu` (`dsu_union` + `dsu_find`) | `4,000` | `138 ms` (`O(n^2)`) | `2 ms` (`O(n)`) | **69x** |
| `cyclic_graph` (`add_node` + `add_edge` + `tarjan_scc`) | `4,000` | `214 ms` (`O(n^2)`) | `5 ms` (`O(n)`) | **43x** |
| `robin_hood` (`rh_insert` + `rh_remove`) | `4,000` | `201 ms` (`O(n^2)`) | `5 ms` (`O(n)`) | **40x** |
| `robin_hood_rc1` (`rh1_insert` + `rh1_remove`) | `4,000` | `180 ms` (`O(n^2)`) | `5 ms` (`O(n)`) | **36x** |
| `robin_hood_unique` (`insert` + `upsert_add` + `clear`) | `4,000` | `84 ms` (`O(n^2)`) | `3 ms` (`O(n)`) | **28x** |
| `btree` (`btree_insert` + `btree_delete`) | `4,000` | `54 ms` (`O(n^2)`) | `7 ms` (`O(n log n)`) | **7.7x** |
| `deque` (`push_back` + `set` + `pop_front`) | `4,000` | `47 ms` (`O(n^2)`) | `3 ms` (`O(n)`) | **15.7x** |
| `deque` (`push_back` + `rotate_left`) | `16,000` | `305 ms` (`O(n^2)`) | `2 ms` (`O(n)`) | **152x** |
| `binary_heap` (`PairMinHeap` descending pushes) | `16,000` | `275 ms` (`O(n^2)`) | `2 ms` (`O(n log n)`) | **137x** |

---

## 3. Detailed In-Scope Findings

### `LZ_09-1` — `BiMap` `O(n^2)` `RC == 2` CoW Clones, BigInt `k * 2^128` Hash Collision Storm + Fixnum Overflow Promotion, and Remove BigInt RC Retention
- **Severity:** `P0`
- **Location:** `src/collections/bimap_dyn.zed:40-48` (`bm_hash_slot`), `141-166` (`bm_put_fresh`), `190-210` (`bimap_remove_key`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `bm_put_fresh` and `bimap_remove_key` mutated `m.f_state/f_keys/f_vals/i_state/i_keys/i_vals` while `m` remained live and rebuilt a fresh `BiMap(...)`, inferring `m` as borrowed and cloning all 6 arrays (`O(cap)`) on every insert, rehash step, and removal (`500 -> 4000` scaled `17ms -> 44ms -> 147ms -> 743ms`).
  2. `bm_hash_slot` multiplied unmasked arbitrary-precision `x1 * 2654435761` and `h1 * 2246822519`, overflowing 63-bit fixnums into heap `BigInt`s on ordinary keys (`> 10^4`) while only shifting `32+32+16+16 = 96` bits so all 256 multiples of `2^128` collided into one contiguous run (`run == 256`).
  3. `bimap_remove_key` marked tombstones without zeroing `f_keys`/`f_vals`/`i_keys`/`i_vals`, retaining BigInt payloads until overwrite or rehash.
- **RED Evidence:** `bimap` `4000`: `743ms`; `check_bimap_128_and_shr()` bit `1` (`run128 > 32`) set (`run == 256`); tombstone slots still held removed BigInt values.
- **Fix Summary:** Replaced fresh `BiMap(...)` construction with `m1 = m with { f_state = ei, ... }` RC=1 field-swaps in `bm_put_fresh` and `bimap_remove_key`; cleared removed `f_keys`/`f_vals`/`i_keys`/`i_vals` slots to `0`; replaced `bm_hash_slot` with an overflow-free 30-bit lane mixer `bm_mix64` + full upper-64-bit limb folding (`hi64 == 0 || shr(x, 63) == -1` fast path).
- **GREEN Verification:** `bimap` `4000`: `3ms` (**247x** speedup), `containers_d19_rtg_tests.zed` exit `0` (all 56 power-of-2 strides `2^0..2^55` pass `max_run <= 26`), `test_lz09_1_bimap_bigint_rc_drop_and_cow` passes (`max_occ_run <= 32` for `k * 2^128`).

---

### `LZ_09-2` — `KeyedGraph` `O(n^2)` `RC == 2` CoW Clones Across All Graph Mutations and Sentinel Fallbacks
- **Severity:** `P0`
- **Location:** `src/collections/keyed_graph_backlinks.zed:72-104` (`set_entry`, `take_entry`, `index_set`, `index_remove`), `140-298` (`kg_insert_node`, `kg_set_value`, `add_edge_slots`, `patch_owner_bl`, `patch_target_out`, `remove_edge_slots`, `kg_remove_edge`, `kg_remove_node`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `set_entry`, `take_entry`, `index_set`, `index_remove`, `kg_insert_node`, `add_edge_slots`, `patch_owner_bl`, `patch_target_out`, `remove_edge_slots`, and `kg_remove_node` mutated `entries`, `live`, `free_slots`, `int_index`, `str_index`, `out_edges`, and `backlinks` while the parent `KeyedGraph`/`GraphEntry` remained live (`g with { entries = g.entries.set(...) }`, `g.version + 1` after multi-step loops).
  2. `index_remove` (`#notFound -> ii`), `kg_remove_edge` (`else #outOfBounds -> @sentinel g`), and `kg_remove_node` (`else #outOfBounds -> @sentinel .cur`) referenced the mutated value inside the unreachable error fallback, forcing Perceus to retain `RC == 2` across every edge unlink and index delete (`500 -> 4000` scaled `8ms -> 25ms -> 93ms -> 398ms`; clean-caller `4000` took `1,052ms`).
- **RED Evidence:** `kg` `4000`: `1,052ms` (`O(n^2)`).
- **Fix Summary:** Applied `with`-field swaps (`EMPTY_RH`, empty arrays `ee`/`eb`/`ei`/`eo`/`ebl`) in every mutating helper, captured scalar increments (`next_ver`, `next_ec`) before `take_entry`, pre-checked `rh_get(g.int_index, k)` in `index_remove`, and replaced `.cur`/`g` in unreachable `@sentinel` fallbacks with `kg_new()`/`EMPTY_RH`.
- **GREEN Verification:** `kg` `4000`: `14ms` (**75x** speedup), `keyed_graph_backlinks_test.zed` `4/4` passed, `test_lz09_2_keyed_graph_cow_bigint_and_rc_drop` passes.

---

### `LZ_09-3` — Robin Hood (`robin_hood{,_core,_rc1,_unique}`) `O(n^2)` `RC == 2` CoW Clones, BigInt `k * 2^64` & `i * 2^25` Hash Collision Storms, and Full-Table Non-Termination
- **Severity:** `P1`
- **Location:** `src/collections/robin_hood_core.zed:42-50,95-225`, `src/collections/robin_hood.zed:39-99`, `src/collections/robin_hood_rc1.zed:36-92`, `src/collections/robin_hood_unique.zed:40-170`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `to_core` / `from_core` across all 3 facades plus `rh_core_insert_no_grow`, `rh_core_remove`, `rhu_upsert_add`, and `rhu_clear` rebuilt structs instead of `with`-swapping `keys`/`vals`/`psl`, and `rh1_remove`/`rhu_delete` held `#notFound -> m` across `rh_core_remove`, forcing `RC == 2` clones of all 3 arrays on every insert/remove/upsert/clear (`rh`: `201ms`, `rh1`: `180ms`, `rhu`: `84ms` at `N=4000`).
  2. `rh_core_hash` masked only bits `0..63`, mapping all 256 BigInt keys `(i + 1) * 2^64` to hash `0` (`rh_max_psl == 255`), and only shifted right by `16` bits so `i * 2^25` collided 32-way.
  3. `rh_core_insert_no_grow` looped `while !.done;` with no probe-count guard, hanging indefinitely if invoked on a full table (`len == cap`).
- **RED Evidence:** `rh` `4000`: `201ms`, `rh1` `4000`: `180ms`, `rhu` `4000`: `84ms`; `bigcol_mask` bit `1` set (`rh_max_psl == 255 > 32`).
- **Fix Summary:** Applied `with { keys = ei, vals = ei, psl = ei }` swaps in `rh_core_insert_no_grow`, `rh_core_remove`, and all 3 facades; pre-checked key presence in `rh1_remove`/`rhu_delete` before swapping; added `shr(mixed, 31)` avalanche and upper-64-bit limb folding (`hi64 == 0 || shr(key, 63) == -1` fast path) in `rh_core_hash`; added `.cd <= mask` loop guard in `rh_core_insert_no_grow`.
- **GREEN Verification:** `rh`: `5ms` (**40x**), `rh1`: `5ms` (**36x**), `rhu`: `3ms` (**28x**); `bigcol_mask == 0`, `rh_max_psl <= 16` for both `k * 2^64` and `i * 2^25`; `robin_hood_test.zed` `4/4` passed; `test_lz09_3_robin_hood_bigint_load_wrap_and_guard` passes.

---

### `LZ_09-4` — `UniqueArena`, `DisjointSet`, `CyclicGraph`, and `tarjan_explore` `O(n^2)` `RC == 2` CoW Clones
- **Severity:** `P1`
- **Location:** `src/collections/unique_arena.zed:118-174` (`arena_alloc`, `arena_set`, `arena_free`), `194-235` (`dsu_find`, `dsu_union`), `249-280` (`cg_add_node`, `cg_add_edge`, `cg_remove_node`), `303-358` (`tarjan_explore`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** Every mutating operation extracted array/arena fields and built a fresh `UniqueArena(...)`/`DisjointSet(...)`/`CyclicGraph(...)`/`TarjanState(...)`, causing Perceus to borrow the parameter and clone `slots`/`freelist`/`parent`/`rank`/`adj`/`disc`/`low` on every step. Additionally, `cg_add_edge` pushed onto `get_adj(g.adj, from.idx)` while `g.adj` still held a reference to the inner adjacency row (`RC == 2` on both inner row and outer `adj`).
- **RED Evidence:** `arena` `4000`: `456ms`; `dsu` `4000`: `138ms`; `cg` `4000`: `214ms`.
- **Fix Summary:** Applied `with`-field swaps across `arena_alloc`, `arena_set`, `arena_free`, `dsu_find`, `dsu_union`, `cg_add_node`, `cg_add_edge` (including swapping `adj[from.idx]` with `[]` before `.push(to)`), `cg_remove_node`, and `tarjan_explore`.
- **GREEN Verification:** `arena` `4000`: `2ms` (**228x**), `dsu` `4000`: `2ms` (**69x**), `cg` `4000`: `5ms` (**43x**); `unique_arena_tests.zed` `6/6` passed (`main` returns `6`); `test_lz09_4_unique_arena_aba_dsu_cg_cow` passes.

---

### `LZ_09-5` — `FastHashMap` `RC == 2` Clone on `>= 70%` Overwrite, `FastHashSet` BigInt `k * 2^64` Collision Storm, and BigInt Remove RC Retention
- **Severity:** `P1`
- **Location:** `src/collections/fast_map.zed:148-160` (`fast_map_insert`), `177-189` (`fast_map_remove`), `213-228` (`fast_set_probe`), `259-269` (`fast_set_remove`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `fast_map_insert` line 154 wrote `m with { vals = set_int_raw(m.vals, slot, val) }` without the `v0 = m.vals; m1 = m with { vals = ei }` swap used in `fast_map_insert_no_grow`, cloning `m.vals` on every overwrite at `>= 70%` load.
  2. `fast_set_probe` hashed integer keys with `fx_hash_u64(key)`, which masks `bitAnd(word, u64_mask())` and drops all bits `>= 64`, collapsing 256 BigInt keys `(i + 1) * 2^64` into a 256-slot collision cluster.
  3. `fast_map_remove` cleared `keys[hit] = ""` but left `vals[hit]` populated, and `fast_set_remove` left `keys[hit]` populated (retaining BigInt heap values on tombstone slots).
- **RED Evidence:** `bigcol_mask` bit `4` set (`fs_run == 256 > 32`); tombstone slots still held removed BigInt payloads; `fast_map_insert` line 154 mutated `m.vals` while `m` held `vals`.
- **Fix Summary:** Added `v0 = m.vals; ei: [int] = []; m1 = m with { vals = ei }` swap to `fast_map_insert`; added `fast_set_hash` folding upper 64-bit BigInt limbs via `fx_hasher_new()`/`add_word` with exact 64-bit fast path; zeroed `vals[hit]` in `fast_map_remove` and `keys[hit]` in `fast_set_remove`.
- **GREEN Verification:** `bigcol_mask == 0`, `fast_map_tests.zed` `2/2` passed (`main` exit `0`), `test_lz09_5_fast_map_70pct_bigint_and_rc_drop` passes.

---

### `LZ_09-6` — `BTree` `O(n^2)` `RC == 2` CoW Clones, Vacated-Slot BigInt RC Retention, and Cyclic-Tree Non-Termination in `btree_check_invariants`
- **Severity:** `P1`
- **Location:** `src/collections/btree.zed:55-430`, `src/collections/btree_scan.zed:70-108` (`btree_check_invariants`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `bt_alloc_node`, `bt_split_child`, `bt_insert_nonfull`, `btree_insert`, `bt_merge_children`, `bt_ensure_child_rich` (which also read `t.children` *after* calling `bt_merge_children(t, ...)`), and `bt_delete_from` rebuilt `BTree` via `bt_mk(...)` instead of `with`-swapping arena arrays, cloning `keys`/`vals`/`children`/`n_len` (`500 -> 4000`: `3ms -> 6ms -> 9ms -> 54ms`).
  2. Leaf delete, child split, left/right borrow, and child merge left vacated slots in `keys`/`vals` un-zeroed (retaining BigInt payloads).
  3. `btree_check_invariants` did not validate arena array lengths, node bounds, or visited-node acyclicity before traversing or calling `btree_to_keys`, infinite-looping on a corrupt cyclic `BTree` (e.g., `children[0] = 0`).
- **RED Evidence:** `btree` `4000`: `54ms`; vacated slots retained old BigInts; cyclic `BTree` hung `btree_check_invariants`.
- **Fix Summary:** Refactored mutations into `with`-swapping helpers (`bt_update_val`, `bt_replace_kv`, `bt_leaf_insert`, `bt_leaf_delete`, plus `with`-swaps in `bt_alloc_node`, `bt_split_child`, `btree_insert`, `bt_merge_children`, `bt_ensure_child_rich`); zeroed vacated key/val/child slots; added shape, bounds, leaf-tag, and visited-node cycle checks to `btree_check_invariants` before invoking `btree_to_keys`.
- **GREEN Verification:** `btree` `4000`: `7ms` (**7.7x** speedup), `containers_prelude_tests.zed` `8/8` passed, `containers_d19_rtg_tests.zed` exit `0`, `test_lz09_6_btree_bigint_rc_drop_and_cycle_guard` passes.

---

### `LZ_09-7` — `Deque` `O(n^2)` `RC == 2` CoW Clones on Push/Set/Rotate and Popped/Rotated-Out BigInt RC Retention
- **Severity:** `P1`
- **Location:** `src/collections/deque.zed:67-166` (`deque_push_back`, `deque_push_front`, `deque_pop_front`, `deque_pop_back`, `deque_set`, `dq_rot_left_raw`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `deque_push_back`, `deque_push_front`, `deque_set`, and `dq_rot_left_raw` mutated `d.buf`/`g.buf` while `d`/`g` remained live (`deque`: `47ms` at `N=4000`; `deque_rotate_left`: `9ms -> 28ms -> 76ms -> 305ms` across `2000 -> 16000`).
  2. `deque_pop_front`, `deque_pop_back`, and partial `dq_rot_left_raw` left vacated ring slots populated in `buf`, retaining BigInt heap values until overwritten or resized.
- **RED Evidence:** `deque` `4000`: `47ms`; `dqrot` `16000`: `305ms` (`O(n^2)`).
- **Fix Summary:** Applied `buf = d.buf; d1 = d with { buf = ei }` swaps across all 6 mutators and zeroed popped/rotated-out slots to `0`.
- **GREEN Verification:** `deque` `4000`: `3ms` (**15.7x**), `dqrot` `16000`: `2ms` (**152x**), `test_lz09_7_deque_boundaries_rc_drop_and_cow` passes.

---

### `LZ_09-8` — `binary_heap` `PairMinHeap` `O(n^2)` `RC == 2` CoW Clones and `indexed_heap_sift_down` Out-of-Bounds Corruption When `hlen > heap.len`
- **Severity:** `P1`
- **Location:** `src/collections/binary_heap.zed:64-268` (`int_heap_pop`, `pair_push_dir`, `pair_sift_down_dir`, `pair_pop_dir`, `pair_heap_push`, `pair_heap_pop`, `indexed_heap_sift_down`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `objdump -d` of `pair_heap_push` confirmed `h` was inferred as borrowed (`add $1, -0x10(%r9)` on `h.keys` and `h.vals`), cloning both arrays on every `pair_heap_push`/`pair_heap_pop` (`2000 -> 16000`: `4ms -> 12ms -> 52ms -> 180ms`, up to `275ms`).
  2. `indexed_heap_sift_down` checked `idx >= hlen` and `l >= hlen` without clamping `hlen` to `heap.len`. When `hlen > heap.len`, out-of-bounds child reads returned sentinel `0`, corrupting `heap[i]` with node `0` and writing out-of-bounds indices into `hpos` while `bh_set(.h, l, ci)` silently dropped the matching write.
- **RED Evidence:** `pheap` `16000`: `275ms` (`objdump` showed `incref` on `h.keys`/`h.vals` without `decref`); `indexed_heap_sift_down([1, 2], [9, 0, 1], [0, 10, 20], 4, 1)` corrupted `heap` and `hpos`.
- **Fix Summary:** Added `h1 = h with { keys = ei, vals = ei }` swaps in `pair_heap_push`/`pair_heap_pop`, switched `pair_push_dir`/`pair_sift_down_dir` to single-write hole sifting matching `int_heap_*`, destructured pop tuples cleanly, and clamped `eff_len = if hlen < heap.len then hlen else heap.len` in `indexed_heap_sift_down`.
- **GREEN Verification:** `pheap` `16000`: `2ms` (**137x** speedup), `binary_heap_tests.zed` `3/3` passed, `test_lz09_8_binary_heap_cow_and_indexed_oob_guard` passes.

---

### `LZ_09-9` — Stale File Paths in `src/collections/README.md`
- **Severity:** `P3`
- **Location:** `src/collections/README.md:237-269`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** Submodule map and CLI commands referenced moved files (`src/collections/bench_pmu.zed`, `src/collections/keyed_graph_backlinks_bench.zed`, `src/collections/parity_driver.zed`, `src/collections/tests/collections_cover_tests.zed`) instead of their actual paths under `tests/collections_*.zed`.
- **Fix Summary:** Updated the 4 paths in `src/collections/README.md` to `tests/collections_*.zed`.

---

### Investigated False Positives / Non-Applicable Areas
- **`LZ_09-FP1` (`FALSE POSITIVE`):** `src/collections/interval_set.zed` (`iset_from_pairs` ping-pong merge sort and `iset_union` `is_push_coalesced(.acc.los, .acc.his, ...)`). Empirically tested on up to `N = 8,000` strictly disjoint intervals (`16,000` union output intervals): `iset_d`: `1000: 2ms -> 8000: 6ms`; `iset_u`: `1000: 4ms -> 8000: 10ms` — true `O(n log n)` / `O(n)` with zero quadratic CoW blowup.
- **`LZ_09-FP2` (`NON-APPLICABLE`):** `NaN` / `-0.0` float keys. Exhaustive grep (`rg "f64|float|NaN|nan|0\.0" src/collections/`) confirmed `src/collections/` contains zero `f64` fields, keys, or comparators; all containers operate on exact arbitrary-precision `int` or `Utf8String`.

---

## 4. Full GREEN Verification Commands & Output

```bash
PATH=/tmp/v091_stage/bin:$PATH
### 1. CanonFmt check on all 13 modified/new .zed files
zedc fmt --check \
  src/collections/bimap_dyn.zed src/collections/binary_heap.zed \
  src/collections/btree.zed src/collections/btree_scan.zed \
  src/collections/deque.zed src/collections/fast_map.zed \
  src/collections/keyed_graph_backlinks.zed src/collections/robin_hood.zed \
  src/collections/robin_hood_core.zed src/collections/robin_hood_rc1.zed \
  src/collections/robin_hood_unique.zed src/collections/unique_arena.zed \
  tests/helium_ldc/lz_09_rtg_tests.zed

### 2. Type-check all 21 src/collections/**/*.zed + tests/helium_ldc/lz_09_rtg_tests.zed
for f in src/collections/*.zed src/collections/tests/*.zed tests/helium_ldc/lz_09_rtg_tests.zed; do
  zedc check "$f" || exit 1
done

### 3. Run all test suites & drivers under strict RC/live-zero verification
ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 bash -c '
for f in \
  src/collections/robin_hood_test.zed \
  src/collections/keyed_graph_backlinks_test.zed \
  src/collections/tests/binary_heap_tests.zed \
  src/collections/tests/containers_prelude_tests.zed \
  src/collections/tests/fast_map_tests.zed \
  src/collections/tests/unique_arena_tests.zed \
  tests/helium_ldc/lz_09_rtg_tests.zed
do
  zedc test "$f" || exit 1
done
zedc run src/collections/tests/containers_d19_rtg_tests.zed
zedc run src/collections/tests/fast_map_tests.zed
zedc run src/collections/tests/binary_heap_tests.zed
zedc run src/collections/tests/unique_arena_tests.zed
zedc run src/collections/tests/containers_prelude_tests.zed
zedc run tests/collections_cover_tests.zed
zedc run tests/collections_parity_driver.zed
zedc run tests/helium_ldc/lz_09_rtg_tests.zed
'

### 4. Valgrind leak/memory check at both --opt off and --opt release
zedc build --opt off tests/helium_ldc/lz_09_rtg_tests.zed -o /tmp/lz09_rtg_off
zedc build --opt release tests/helium_ldc/lz_09_rtg_tests.zed -o /tmp/lz09_rtg_rel
ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 valgrind --leak-check=full --error-exitcode=1 /tmp/lz09_rtg_off
ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 valgrind --leak-check=full --error-exitcode=1 /tmp/lz09_rtg_rel
```

Observed results:
- `zedc fmt --check`: `ok: formatted cleanly` on all 13 `.zed` files (`fmt_rc=0`).
- `zedc check`: `0` failures across all 22 `.zed` files (`21` in `src/collections/` + `tests/helium_ldc/lz_09_rtg_tests.zed`).
- `tests/helium_ldc/lz_09_rtg_tests.zed`: `ok: 10/10 tests passed`, `zedc run` exit `0`.
- `src/collections/robin_hood_test.zed`: `ok: 4/4 tests passed`.
- `src/collections/keyed_graph_backlinks_test.zed`: `ok: 4/4 tests passed`.
- `src/collections/tests/binary_heap_tests.zed`: `ok: 3/3 tests passed`, `zedc run` exit `0`.
- `src/collections/tests/containers_prelude_tests.zed`: `ok: 8/8 tests passed`, `zedc run` exit `240` (`9200 mod 256`).
- `src/collections/tests/fast_map_tests.zed`: `ok: 2/2 tests passed`, `zedc run` exit `0`.
- `src/collections/tests/unique_arena_tests.zed`: `ok: 6/6 tests passed`, `zedc run` exit `6`.
- `src/collections/tests/containers_d19_rtg_tests.zed`: `zedc run` exit `0`.
- `tests/collections_cover_tests.zed`: `zedc run` exit `5`.
- `tests/collections_parity_driver.zed`: `zedc run` exit `103` (`11111 mod 256`).
- **Valgrind (`--opt off` & `--opt release`, `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`):** `ERROR SUMMARY: 0 errors from 0 contexts`, `in use at exit: 0 bytes in 0 blocks` (`vg_off_rc=0`, `vg_rel_rc=0`).

---

## Worker `lz_10` — `src/math/`

### Libzed Full-Stack Audit Report: `lz_10` (`src/math/`)

- **Worktree:** `/home/luke/Work/libzed-helium-audit` (base HEAD `1e4c19e`)
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **Assigned Scope (READ & EDIT):** `src/math/` + `tests/helium_ldc/lz_10_rtg_tests.zed`
- **New RTG Test Suite:** `tests/helium_ldc/lz_10_rtg_tests.zed`
- **Audit Focus:** Phases 4.4, 4.5, 4.6 — IEEE-754 specials (`+0.0`/`-0.0`/`±Inf`/`NaN`/subnormals/`DBL_MAX`), huge-arg trig range reduction, cancellation (`expm1`/`log1p`/`clog`), `hypot` overflow/underflow, ULP outliers, and exact rational/complex/quaternion/octonion/`f128`/`float_canon`/`tensor_ad` bugs.

---

## 1. Files Read (`19 / 19` in `src/math/`)

Every file in `src/math/` was read line-by-line:

1. `src/math/README.md`
2. `src/math/algebras.zed`
3. `src/math/f128.zed`
4. `src/math/float_canon.zed`
5. `src/math/math_audit_test.zed`
6. `src/math/num.zed`
7. `src/math/num/number_theory.zed`
8. `src/math/num/tensor_ops.zed`
9. `src/math/prelude.zed`
10. `src/math/tensor_ad.zed`
11. `src/math/tensor_ad/vjp.zed`
12. `src/math/trig_reduce.zed`
13. `src/math/tests/alg_div_overflow_rtg_test.zed`
14. `src/math/tests/f128_from_i64_large_rtg_test.zed`
15. `src/math/tests/math_float_canon_tests.zed`
16. `src/math/tests/math_full_coverage_tests.zed`
17. `src/math/tests/prelude_endpoints_tests.zed`
18. `src/math/tests/quat_oct_inv_subnormal_rtg_test.zed`
19. `src/math/tests/trig_range_reduction_rtg_test.zed`

Additional cross-reference files read (read-only): `src/core/ieee754_bits.zed`, `src/core/ds/bit_ops.zed`.

---

## 2. Executive Summary

| Severity | Confirmed | Fixed | Deferred |
|---|---:|---:|---:|
| **P0** | 3 | 3 | 0 |
| **P1** | 3 | 3 | 0 |
| **P2** | 1 | 1 | 0 |
| **P3** | 0 | 0 | 0 |
| **Total** | **7** | **7** | **0** |

- **Investigated False Positives:** 3 (`LZ_10-FP1`: Cody-Waite `|x| <= 5e8` boundary `c1 * n` exactness verified — `mant(c1)` is 25 bits so `n * c1` stays exact up to `n = 341,782,637 > 5e8 / (pi/2) = 318,309,886`, max `<= 1 ULP`; `LZ_10-FP2`: `copysign(1.0, -NaN) == +1.0` matches Zed's deterministic canonical-NaN model where both builtin `copysign` and `f64_to_bits` canonicalize NaN sign bits; `LZ_10-FP3`: `f128_add_ordered` subtraction with `sticky == true` and `sh == 1` proved exact and verified with 0/588 mismatches against an exact `fractions.Fraction` RNE oracle, alongside 0/93 mismatches for `float_canon`).
- **Modified In-Scope Files (3):** `src/math/algebras.zed`, `src/math/trig_reduce.zed`, `src/math/tensor_ad/vjp.zed`.
- **New RTG Test File (1):** `tests/helium_ldc/lz_10_rtg_tests.zed` (8/8 tests GREEN, `zedc run` exit 0, Valgrind `0 errors / 0 leaks` at both `--opt off` and `--opt release` with `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`, `zedc fmt --check` clean on all 4 files).

---

## 3. ULP & Differential Certification Summary

Differential probes against C/Python IEEE-754 `math`/`cmath`, exact 100-digit `Decimal`, and exact `fractions.Fraction` RNE oracles (including 1,433 baseline points, 495 unit-circle `clog` points, 588 `CanonF128` RNE operations, 93 `CanonF16`/`CanonBf16`/`CanonF32` RNE narrowings, Kahan/Ng worst-case `0x1.6ac5b262ca1ffp+849`, subnormals, and `±DBL_MAX`):

| Function / Domain | Pre-Fix Worst Error | Post-Fix Worst Error | Notes |
|---|---:|---:|---|
| `sin` / `cos` / `tan` (incl. `±5e8`, `DBL_MAX`, Ng `0x1.6ac5b262ca1ffp+849`) | `<= 2 ULP` | `<= 2 ULP` | `two_over_pi_1200` exact to 1200 bits; `trig_reduce_ph` specials fixed (`LZ_10-6`) |
| `exp` / `expm1` (incl. overflow/subnormal boundaries & `-0.0`) | `<= 2 ULP` | `<= 2 ULP` | `exp(709.78271289338397)` finite, `exp(-745.1332191019411) == 5e-324` |
| `log` (incl. subnormals, `DBL_MAX`, `±0.0`) | `<= 1 ULP` | `<= 1 ULP` | `log(±0.0) == -Inf`, `log(5e-324)` exact to 1 ULP |
| `log1p` (incl. `±MIN_SUBNORMAL`, `±MAX_SUBNORMAL`) | `100%` (false underflow `5e-324 -> 0.0`) | `<= 2 ULP` (`0 ULP` on subnormals) | Fixed (`LZ_10-4`) |
| `hypot` (incl. `(DBL_MAX, 0)`, `(1e308, 1e308)`, `(±Inf, NaN)`, subnormals) | `<= 2 ULP` | `<= 2 ULP` | No intermediate overflow/underflow; IEEE-754 `Inf`-beats-`NaN` |
| `clog` unit circle (`495` points) & `(±Inf, ±Inf)` / `(NaN, ±Inf)` | **`4.36e18 ULP`** & **`NaN`** | **`<= 1 ULP`** (`re`), `<= 3 ULP` (`im`), **`+Inf`** | Fixed via FMA TwoProd + Shewchuk TwoSum (`LZ_10-1`) |
| `cexp` C99 infinities & `re in (709.78, 1455]` | **`NaN`** & spurious **`+Inf`** | C99 exact & `<= 4 ULP` | Fixed (`LZ_10-2`) |
| `csqrt` (`(±1e-140, 5e-324)`) | **`8.12e17 ULP`** (`0.0`) | `<= 1 ULP` | Fixed (`LZ_10-3`) |
| `alg_div` / `alg_mul` / `inv(Quat/Oct)` | spurious **`±Inf`** & **`NaN`** | `<= 2 ULP` & C99 G.5.1 exact | Fixed (`LZ_10-5`) |
| `CanonF128` (`+`/`-`/`*`/`/`, `588` adversarial pairs) | `0` mismatches | `0` mismatches | Bit-exact RNE vs `Fraction` oracle |
| `CanonF16`/`CanonBf16`/`CanonF32` (`93` boundary/tie conversions) | `0` mismatches | `0` mismatches | Zero double rounding vs `Fraction` oracle |

---

## 4. Detailed In-Scope Findings

### `LZ_10-1` — `clog` Catastrophic Unit-Circle Cancellation (`4.36e18` ULP) and `NaN` Real Part on `(±Inf, ±Inf)` / `(NaN, ±Inf)`
- **Severity:** `P0`
- **Location:** `src/math/algebras.zed:332-339` (`clog`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. For `(±Inf, ±Inf)` and `(NaN, ±Inf)`, `mx == +Inf` entered the `mx > 1.0e154` branch and evaluated `alg_ln_r(+Inf) + 0.5 * al1p((mn / mx)^2)`, producing `+Inf / +Inf = NaN` or `NaN / +Inf = NaN`, so `clog(z).c_re` returned `NaN` instead of `+Inf` (violating C99 G.6.3.2).
  2. For points near the unit circle `|z| ≈ 1` (`0.7 < mx < 1.4`), `0.5 * al1p((mx - 1.0) * (mx + 1.0) + mn * mn)` suffered catastrophic cancellation between `mx^2 - 1` and `mn^2`, returning `0.0` (up to `4,358,177,312,588,536,175` ULP / 100% relative error) on 495/495 tested unit-circle points (e.g., `(0.7289686274214114, 0.6845471059286887)` returned `0.0` instead of `-2.372768047259874e-17`).
- **RED Output:**
  ```
  FAIL: test "test_lz10_1_clog_unit_circle_and_infinities#1": test expression evaluated to false
  ```
- **Fix Summary:** Guarded `ax == ALG_INF || ay == ALG_INF -> ALG_INF` and `ax != ax || ay != ay -> ALG_NAN` first, and replaced `(mx - 1.0) * (mx + 1.0) + mn * mn` with exact `fma` TwoProd (`a_hi = mx * mx`, `a_lo = fma(mx, mx, -a_hi)`, `b_hi = mn * mn`, `b_lo = fma(mn, mn, -b_hi)`) accumulated via four Knuth/Shewchuk `alg_two_sum` steps (`src/math/algebras.zed`). Post-fix sweep across all 495 unit-circle points dropped max `c_re` error from `4.36e18` ULP to **`1 ULP`**.
- **GREEN Verification:** `test_lz10_1_clog_unit_circle_and_infinities` passes (`ok: 8/8 tests passed`).

---

### `LZ_10-2` — `cexp` Violates C99 G.6.3.1 on `(+Inf, +Inf)` / `(+Inf, NaN)` and Spuriously Overflows Finite Components for `re in (709.78, 1455]`
- **Severity:** `P1`
- **Location:** `src/math/algebras.zed:324-330` (`cexp`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. When `z.c_re == +Inf` and `z.c_im` is `±Inf` or `NaN`, `alg_trig_cw` returned `NaN` and `ea * cy = +Inf * NaN` yielded `(NaN, NaN)` instead of `(+Inf, NaN)` required by C99 G.6.3.1.
  2. When `z.c_re > 709.782712893384` (finite), `alg_exp_r(z.c_re)` overflowed to `+Inf` before multiplying by `cos(y)` / `sin(y)`, turning finite components like `cexp(710.0, 1.5707963267948966).c_re ≈ 1.3679e292`, `cexp(710.0, 1e-300).c_im ≈ 2.234e8`, and `cexp(1450.0, 5e-324).c_im ≈ 2.635e306` into `+Inf`.
- **RED Output:**
  ```
  FAIL: test "test_lz10_2_cexp_c99_infinities_and_large_re_overflow#1": test expression evaluated to false
  ```
- **Fix Summary:** Handled `y == 0.0`, `x == +Inf`, `x == -Inf`, and `NaN`/non-finite `y` explicitly per C99 G.6.3.1; for finite `x in (709.782712893384, 1455.0]`, factored via exact exponent-shift `s = alg_exp_r(x * 0.25)` and computed `cy * s * s * s * s`, `sy * s * s * s * s` (zero intermediate overflow/underflow, `<= 4 ULP`).
- **GREEN Verification:** `test_lz10_2_cexp_c99_infinities_and_large_re_overflow` passes (`ok: 8/8 tests passed`).

---

### `LZ_10-3` — `csqrt` Catastrophic Subnormal Underflow to `0.0` (`8.12e17` ULP)
- **Severity:** `P0`
- **Location:** `src/math/algebras.zed:319` (`csqrt`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** `v = b * sc * 0.5 / u * us` multiplied `b * sc * 0.5` before dividing by `u`. For `z = (±1.0e-140, 5e-324)` (`mx = 1e-140 >= 1e-150`, so `sc = 1.0`, `us = 1.0`, `u = 1e-70`), `b * 0.5` underflowed `5e-324` to `0.0` before `/ u`, returning `0.0` instead of the normal value `2.470328229206233e-254` (`8.12e17` ULP / 100% relative error).
- **RED Output:**
  ```
  FAIL: test "test_lz10_3_csqrt_subnormal_underflow_and_specials#1": test expression evaluated to false
  ```
- **Fix Summary:** Reassociated `v = b * sc / u * (0.5 * us)` so division by `u` scales subnormal `b` up into normal range before applying `0.5 * us`, without overflowing at `(DBL_MAX, DBL_MAX)` (`sc = 0.25, us = 2.0`).
- **GREEN Verification:** `test_lz10_3_csqrt_subnormal_underflow_and_specials` passes (`ok: 8/8 tests passed`).

---

### `LZ_10-4` — `log1p` Underflows `±MIN_SUBNORMAL` to `±0.0` and Drops LSB Across Odd Subnormals
- **Severity:** `P1`
- **Location:** `src/math/algebras.zed:286-287` (`al1p`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** `al1p` passed all `|x| < 0.35` into `alg_atanh_p(x / (2.0 + x))`, dividing subnormals by `2.0` before multiplying back by `2.0`. For `±MIN_SUBNORMAL`, `x / 2.0` underflowed to `±0.0` (100% error); for odd subnormals such as `MAX_SUBNORMAL`, dividing by `2.0` rounded off the LSB (`MAX_SUBNORMAL -> MIN_NORMAL`).
- **RED Output:**
  ```
  FAIL: test "test_lz10_4_log1p_subnormals_and_cancellation#1": test expression evaluated to false
  ```
- **Fix Summary:** Added exact small-argument fast path `else if fabs(x) < 1.0e-17 then x` in `al1p` (where `|x^2 / 2| < 0.0625 ULP(|x|)` so `x` is the exact correctly-rounded IEEE-754 value for all `|x| < 1e-17`, preserving all subnormals and `-0.0`).
- **GREEN Verification:** `test_lz10_4_log1p_subnormals_and_cancellation` passes (`ok: 8/8 tests passed`).

---

### `LZ_10-5` — `alg_div` Spurious Overflow & `NaN` on `Inf`/`0`, `alg_mul` C99 G.5.1 Infinity Destruction, and `inv(QuatF64)` / `inv(OctF64)` `NaN` on `Inf`
- **Severity:** `P0`
- **Location:** `src/math/algebras.zed:204-206` (`alg_mul`), `243-273` (`alg_m2`, `inv`, `alg_div`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. In `alg_div`: when `|x| > 1e150` and `|y| < 1e-150`, dividing `xr = x.c_re / m` before dividing by `den = u^2 + v^2 in [1, 2]` overflowed finite quotients such as `(1.5e155, 0) / (5e-154, 5e-154) = (1.5e308, -1.5e308)` to `(+Inf, -Inf)`; likewise `(1.5e308, 1.5e308) / (1, 1)` overflowed `a * u + b * v`.
  2. In `alg_div`: the infinite-denominator branch only matched `x == (1.0, 0.0)` and dropped `NaN` in `m = fabs(c) >= fabs(d)`, causing `(2, 3) / (+Inf, 0)`, `(1, 1) / (+Inf, +Inf)`, `(1, 0) / (+Inf, NaN)`, and `(1, 0) / (0, 0)` to fall into `else` and evaluate `Inf * 0 = NaN` instead of C99 G.5.1 zeros/infinities.
  3. In `alg_mul(ComplexF64, ComplexF64)`: `(+Inf, +Inf) * (0, 1)` and `(+Inf, +Inf) * (1, 0)` evaluated `Inf * 0 - Inf * 1 = NaN` in both parts, destroying infinity instead of applying C99 G.5.1 recovery.
  4. In `inv(QuatF64)` / `inv(OctF64)`: `m == +Inf` fell into `alg_scale(conj(q), 1.0 / normSq(q))` (`±Inf * 0.0 = NaN`), returning `NaN` instead of `±0.0`; and `alg_m2` dropped `NaN` in its first argument.
- **RED Output:**
  ```
  FAIL: test "test_lz10_5_alg_div_mul_and_quat_oct_inv_specials#1": test expression evaluated to false
  ```
- **Fix Summary:** Implemented C99 G.5.1 infinity recovery in `alg_mul(ComplexF64, ComplexF64)`, C99 G.5.1 `finite/Inf`, `finite/0`, `Inf/finite` handling plus overflow/underflow-safe 3-way scaling in `alg_div`, NaN-preserving `alg_m2`, and `m == ALG_INF` signed-zero return in `inv(QuatF64)` / `inv(OctF64)`.
- **GREEN Verification:** `test_lz10_5_alg_div_mul_and_quat_oct_inv_specials` passes (`ok: 8/8 tests passed`).

---

### `LZ_10-6` — `trig_reduce_ph` Returns Bogus Finite `(q, r)` on `±Inf`/`NaN` and Underflows Subnormals to `0.0`
- **Severity:** `P1`
- **Location:** `src/math/trig_reduce.zed:78-107` (`trig_reduce_ph`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** Public function `trig_reduce_ph` unpacked raw IEEE-754 bits without checking `exp_raw == 2047` (`±Inf`/`NaN`), treating `±Inf` and `NaN` as finite values with exponent `972` (returning `(3, 0.3744...)` for `+Inf` and `(1, -0.2237...)` for `NaN`). For subnormals (e.g., `5e-324`), `ph_scale2` underflowed `r_hi` to `0.0` before multiplying by `HP_HI`, returning `(0, 0.0)` instead of `(0, 5e-324)`.
- **RED Output:**
  ```
  FAIL: test "test_lz10_6_trig_reduce_ph_specials_and_ng_worst_case#1": test expression evaluated to false
  ```
- **Fix Summary:** Guarded `ax != ax || fabs(ax) == 1.0 / 0.0 -> (0, 0.0 / 0.0)` and `fabs(ax) <= 0.7853981633974483 -> (0, fabs(ax))` before entering Payne-Hanek bit extraction.
- **GREEN Verification:** `test_lz10_6_trig_reduce_ph_specials_and_ng_worst_case` passes (`ok: 8/8 tests passed`).

---

### `LZ_10-7` — `ad_vjp_step_node` `Square(a)` Spuriously Overflows `g * 2.0 * va`
- **Severity:** `P2`
- **Location:** `src/math/tensor_ad/vjp.zed:199-203` (`ad_vjp_step_node`, opcode `6`)
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** `ga = tad_get_f(adj, a, 0.0) + g * 2.0 * va` evaluated `(g * 2.0) * va`. For `va = 0.25` and `g = 1.0e308`, `g * 2.0` overflowed to `+Inf` and returned `+Inf` instead of `5.0e307`, diverging from equivalent `Mul(a, a)`.
- **RED Output:**
  ```
  FAIL: test "test_lz10_7_tensor_ad_vjp_square_overflow#1": test expression evaluated to false
  ```
- **Fix Summary:** Changed opcode `6` to `d = g * va; ga = tad_get_f(adj, a, 0.0) + d + d;`, matching `Mul(a, a)` without intermediate overflow.
- **GREEN Verification:** `test_lz10_7_tensor_ad_vjp_square_overflow` passes (`ok: 8/8 tests passed`).

---

### Investigated False Positives
- **`LZ_10-FP1` (`FALSE POSITIVE`):** `src/math/algebras.zed:120-127` (`alg_trig_cw` Cody-Waite range reduction up to `|x| <= 5.0e8`). Exact bit analysis confirmed `c1 = 0x1.921fb5p+0` has 25 significant bits (`mant = 26,353,589`), so `n * c1` remains 53-bit exact up to `n = floor(2^53 / 26353589) = 341,782,637 > 5e8 / (pi/2) = 318,309,886`; worst-case error across `|x| <= 5e8` near multiples of `pi/2` was verified at `<= 1 ULP`.
- **`LZ_10-FP2` (`FALSE POSITIVE`):** `src/math/prelude.zed:173` (`copysign(1.0, -NaN)` returning `+1.0`). Both builtin `copysign` and `src.core.ieee754_bits.f64_to_bits` canonicalize NaN sign bits in Zed's deterministic NaN model.
- **`LZ_10-FP3` (`FALSE POSITIVE`):** `src/math/f128.zed:283-305` (`f128_add_ordered` subtraction with `sticky == true` and `sh == 1`). Because `0 < 2*(1 - eps) < 2`, shifting left by 1 never carries into the `round` bit and always keeps the sticky condition true; verified with `0/588` bit mismatches against an exact `fractions.Fraction` RNE oracle (and `0/93` mismatches for `src/math/float_canon.zed`).

---

## 5. Full GREEN Verification Commands & Output

```bash
export PATH=/tmp/v091_stage/bin:$PATH
export ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1

### 1. Type-check all 18 src/math .zed files + new RTG suite
for f in src/math/*.zed src/math/num/*.zed src/math/tensor_ad/*.zed src/math/tests/*.zed tests/helium_ldc/lz_10_rtg_tests.zed; do
  zedc check "$f" || exit 1
done

### 2. Run unit, audit, coverage, RTG, and downstream math suites
zedc test src/math/math_audit_test.zed
zedc test src/math/tests/math_full_coverage_tests.zed
zedc test tests/helium_ldc/lz_10_rtg_tests.zed
zedc test tests/ds_math_test.zed
zedc test tests/math_edge_branches_tests.zed
zedc test tests/pushdown_test.zed
zedc test tests/wave4_audit_test.zed

### 3. Run all main-entry math regression tests
for f in src/math/tests/alg_div_overflow_rtg_test.zed \
         src/math/tests/f128_from_i64_large_rtg_test.zed \
         src/math/tests/math_float_canon_tests.zed \
         src/math/tests/prelude_endpoints_tests.zed \
         src/math/tests/quat_oct_inv_subnormal_rtg_test.zed \
         src/math/tests/trig_range_reduction_rtg_test.zed \
         tests/helium_ldc/lz_10_rtg_tests.zed; do
  zedc run "$f" || exit 1
done

### 4. Build & Valgrind at --opt off and --opt release + CanonFmt check
zedc build --opt off -o /tmp/lz10_off tests/helium_ldc/lz_10_rtg_tests.zed
zedc build --opt release -o /tmp/lz10_rel tests/helium_ldc/lz_10_rtg_tests.zed
valgrind --error-exitcode=99 --leak-check=full --show-leak-kinds=all /tmp/lz10_off
valgrind --error-exitcode=99 --leak-check=full --show-leak-kinds=all /tmp/lz10_rel
zedc fmt --check src/math/algebras.zed src/math/trig_reduce.zed src/math/tensor_ad/vjp.zed tests/helium_ldc/lz_10_rtg_tests.zed
```

Observed results:
- All `19/19` checked `.zed` files (`18` in `src/math/` + `tests/helium_ldc/lz_10_rtg_tests.zed`): `ok`
- `tests/helium_ldc/lz_10_rtg_tests.zed`: `ok: 8/8 tests passed`, `zedc run` exit `0`
- `src/math/math_audit_test.zed`: `ok: 6/6 tests passed`
- `src/math/tests/math_full_coverage_tests.zed`: `ok: 5/5 tests passed`
- All `6` main-entry tests under `src/math/tests/`: exit `0`
- Downstream suites: `tests/ds_math_test.zed` (`7/7`), `tests/math_edge_branches_tests.zed` (`1/1`), `tests/pushdown_test.zed` (`11/11`), `tests/wave4_audit_test.zed` (`6/6`), `tests/math_parity_driver.zed` (exit `7` = `111111 mod 256`)
- **Valgrind (`--opt off` & `--opt release`, `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`):** `ERROR SUMMARY: 0 errors from 0 contexts`, `in use at exit: 0 bytes in 0 blocks`
- **CanonFmt:** `zedc fmt --check` clean on `src/math/algebras.zed`, `src/math/trig_reduce.zed`, `src/math/tensor_ad/vjp.zed`, and `tests/helium_ldc/lz_10_rtg_tests.zed`.

---

## 6. Minor Note (Documentation Only — Not Edited)
- `src/math/README.md` still references `src/math/parity_driver.zed` and `src/math/tests/math_edge_branches_tests.zed`, which live at `tests/math_parity_driver.zed` and `tests/math_edge_branches_tests.zed`.

---

## Worker `lz_11` — `src/text/`, `src/parsing/`

### Libzed Full-Stack Audit Report — Worker `lz_11` (`src/text/`, `src/parsing/`)

- **Repository:** `/home/luke/Work/libzed-helium-audit` (branch `helium/libzed-audit-20270102`, base `1e4c19e`)
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **Protocol:** `language-debugging-checklist` (Rule 0.11 equal-rigor stdlib certification; Phases 3.2, 9.1(2), 11.1)
- **Assigned Scope (READ & EDIT):** `src/text/`, `src/parsing/`
- **New RTG Regression Suite:** `tests/helium_ldc/lz_11_rtg_tests.zed`

---

## 1. Coverage Summary — Exact Files Read

**In-scope files read line-by-line: `20 / 20` (`5,247` LOC, `100%`).**

### `src/parsing/` (`6 / 6` files, `1,737` LOC)
1. `src/parsing/README.md` (168 LOC)
2. `src/parsing/regex_ast_nfa.zed` (492 LOC)
3. `src/parsing/regex_char_class.zed` (244 LOC)
4. `src/parsing/regex_dfa_match.zed` (492 LOC)
5. `src/parsing/regex_test.zed` (126 LOC)
6. `src/parsing/tests/regex_coverage_tests.zed` (215 LOC)

### `src/text/` (`14 / 14` files, `3,510` LOC)
7. `src/text/README.md` (230 LOC)
8. `src/text/diag.zed` (403 LOC)
9. `src/text/diag/fix_plan.zed` (189 LOC)
10. `src/text/diag/render.zed` (147 LOC)
11. `src/text/line_index.zed` (315 LOC)
12. `src/text/log.zed` (325 LOC)
13. `src/text/text.zed` (310 LOC)
14. `src/text/text/ascii.zed` (293 LOC)
15. `src/text/text/utf8_slices.zed` (346 LOC)
16. `src/text/text_audit_test.zed` (499 LOC)
17. `src/text/tests/text_pushdown_tests.zed` (70 LOC)
18. `src/text/tests/utf16_line_blocks_tests.zed` (21 LOC)
19. `src/text/unicode_case.zed` (133 LOC)
20. `src/text/unicode_case_table.zed` (229 LOC)

**Read-only cross-references inspected (zero edits made):** `zed.manifest`, `tests/parsing_regex_test.zed`, `tests/text_diag_test.zed`, `tests/bench_drivers.zed`, `tests/hardening_test.zed`, `tests/io_sys_test.zed`, `tests/codec_audit_parity.zed`, `src/codec/base.zed`, `src/codec/base/text_enc.zed`.

---

## 2. Findings Summary Counts

### In-Scope (`src/text/`, `src/parsing/`)

| Severity | Confirmed | Fixed | Deferred |
|---|---:|---:|---:|
| **P0** | 0 | 0 | 0 |
| **P1** | 5 | 5 | 0 |
| **P2** | 3 | 3 | 0 |
| **P3** | 0 | 0 | 0 |
| **Total Confirmed** | **8** | **8** | **0** |

Additional non-confirmed / architectural items audited:
- **1 `PARTIAL` (deferred by public-struct API constraint):** `LZ_11-9` (`LogSink` `O(N * max_records)` slice-shift eviction in `src/text/log.zed:128-131`, constrained by external test `tests/io_sys_test.zed:288` indexing public chronological field `s4.records[1]`).
- **2 verified-clean oracle & scaling checks:**
  - `src/text/unicode_case_table.zed` (195 sorted non-overlapping runs, 1,508 mappings) cross-checked 100% against Python 3 `unicodedata` 17.0.0 (`0` missing, `0` differing, plus 20 valid Unicode 18.0.0 additions and `U+0130 -> U+0069` simple lowercase + `U+0069 U+0307` in `fold_scalars`).
  - `src/text/text/ascii.zed`, `src/text/diag.zed`, `src/text/diag/render.zed`, `src/text/log.zed`, `src/text/line_index.zed` audited for `O(N^2)` string concatenation and Perceus CoW loops: zero `O(N^2)` `++` loops found; `FastLineIndex` 50k -> 400k UTF-8 lines verified linear (`1.47ms -> 13.4ms`, `9.1x <= 9.5x`); `build_fix_plan` 500 -> 4000 verified linear (`280us -> 2,088us`, `7.4x <= 9.5x`).

---

## 3. Detailed In-Scope Findings

### `LZ_11-1` — `dfa_find` Quadratic `O(n^2)` ReDoS Blowup on Failing Prefix Before Late Match
- **Severity:** `P1`
- **Classification:** `CONFIRMED` (Fixed)
- **Location:** `src/parsing/regex_dfa_match.zed:371-395` (post-fix: `src/parsing/regex_dfa_match.zed:398-469`)
- **Root Cause:** While `dfa_is_match` and `dfa_is_match_full` run in guaranteed `O(n)` with `0 B` allocation, `dfa_find` called `dfa_is_match` and then executed a nested loop trying every `start` in `0..=n` and restarting `full_trans` from state `0`. Whenever a pattern matches late in the string after a long partially-matching prefix — including the canonical ReDoS pattern `(a+)+b` against `"a"^N ++ "cab"` — `dfa_is_match` returns `true` and `dfa_find` performs `N*(N+1)/2 = O(N^2)` DFA transitions.
- **RED Failure Output (unpatched tree):**
  - Micro-benchmark probe (`(a+)+b` on `"a"^500 ++ "cab"` vs `"a"^4000 ++ "cab"`):
    ```
    3. dfa_find ReDoS 1x=421550ns (501..503) 8x=28460800ns (4001..4003) ratio_x10=675
    ```
    (**67.5x** blowup for `8x` input, confirming `O(N^2)` quadratic complexity.)
  - `zedc test tests/helium_ldc/lz_11_rtg_tests.zed`:
    ```
    FAIL: test "test_lz11_1_dfa_find_linear_redos_immune": test expression evaluated to false
    ```
- **Fix Summary:** Replaced the nested `start = 0..=n` restart loop in `dfa_find` with a single forward pass (`i = 0..=n`) tracking the earliest start offset for each currently active anchored DFA state via a sparse active-state list (`cur_list`) and two swapped `full_states`-sized start tables (`cur_st`, `nxt_st`, `<= 512` ints, reset only on touched states). Earliest-start dominance guarantees exact leftmost-longest `(start, end)` results while bounding transitions to strictly linear `O(n)` time (`O(n * |active|)`, `|active| <= full_states <= 512`).
- **GREEN Verification:**
  - `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_11_rtg_tests.zed` -> `ok: 9/9 tests passed`
  - `-O0` & `-O3` strict + Valgrind `0/0`: `LZ_11-1=PASS`, `0 errors from 0 contexts`, `0 bytes in 0 blocks`.

---

### `LZ_11-2` — Multi-Byte UTF-8 Corruption in Regex Literals, Quantifiers, Wildcard `.`, and Character Classes
- **Severity:** `P1`
- **Classification:** `CONFIRMED` (Fixed)
- **Location:** `src/parsing/regex_ast_nfa.zed:135-182` (`parse_char_class`), `src/parsing/regex_ast_nfa.zed:250-260` (`parse_atom`), `src/parsing/regex_ast_nfa.zed:440-450` (`emit_ast`)
- **Root Cause:** The regex parser and NFA compiler operated on individual UTF-8 bytes rather than RFC 3629 Unicode scalars:
  1. Multi-byte UTF-8 literals (`"é"` = `[0xC3, 0xA9]`, `"😀"` = `[0xF0, 0x9F, 0x98, 0x80]`) were emitted as separate 1-byte `#lit` atoms, causing postfix quantifiers (`*`, `+`, `?`, `{m,n}`) to apply only to the final continuation byte (`regex_is_match_full("é+", "éé") == false`, `regex_is_match_full("é?", "") == false`, `regex_is_match_full("😀{2}", "😀😀") == false`).
  2. Character classes `[...]` inserted each raw UTF-8 byte independently into a 256-bit byte bitset, causing cross-character false positives and mid-codepoint slices (`regex_is_match("[é]", "à") == true`, `regex_find("[é]", "à") == (0, 1)`, `regex_is_match_full("[é]", "é") == false`, and broken ranges on `[é-ë]`).
  3. Wildcard `.`, negated classes `[^...]`, and negated shorthands (`\D`, `\W`, `\S`) matched single raw bytes `0x80..=0xFF`, splitting multi-byte UTF-8 scalars in half (`regex_is_match_full(".", "é") == false`, `regex_find(".", "é") == (0, 1)`, `regex_find("[^0-9]", "€") == (0, 1)`, `regex_find("\\D", "é") == (0, 1)`, `regex_is_match_full("\\S{4}", "café") == false`).
- **RED Failure Output (unpatched tree):**
  - Diagnostic probe:
    ```
    4. regex UTF8: é+ on éé=false é? on empty=false [é] on à=true find(. on é)=0..1 find([é] on à)=0..1
    ```
  - `zedc test tests/helium_ldc/lz_11_rtg_tests.zed`:
    ```
    FAIL: test "test_lz11_2_regex_utf8_multibyte_scalars": test expression evaluated to false
    ```
- **Fix Summary:** Upgraded `src/parsing/regex_ast_nfa.zed` to compile RFC 3629 Unicode scalars and scalar ranges into exact byte-level UTF-8 NFA automata (preserving pure byte-DFA `O(n)` `0 B` matching):
  - Added strict RFC 3629 scalar decoding (`decode_pat_scalar`) and grouped multi-byte literal atoms (`st_add_utf8_lit`) in `parse_atom` for both bare and escaped non-ASCII characters.
  - Added sorted/merged scalar range compilation (`st_add_utf8_scalar_range`, `st_add_utf8_bytes_range`, `complement_non_ascii_ranges`) in `parse_char_class` so `[é]`, `[é-ë]`, `[^é]`, `[^0-9]`, and `[^\D]` compile to exact UTF-8 byte sequences without altering pure-ASCII fast paths or `#max_classes` enforcement.
  - Lowered `.` (`RX_AST[#any]`), `[^...]`, and `\D`/`\W`/`\S` via a compact 21-state RFC 3629 non-ASCII UTF-8 automaton (`emit_utf8_non_ascii`) backed by deduplicated NFA helper classes (`nfa_intern_class`), guaranteeing regex matches never split multi-byte UTF-8 characters.
- **GREEN Verification:**
  - `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_11_rtg_tests.zed` -> `ok: 9/9 tests passed`
  - Existing suites `tests/parsing_regex_test.zed` (`3/3`), `src/parsing/regex_test.zed` (`4/4`), `src/parsing/tests/regex_coverage_tests.zed` (`4/4`) all pass.

---

### `LZ_11-3` — `regex_find` Fails with `#tooComplex` on `#dfaStateLimit` Instead of Falling Back to Thompson NFA
- **Severity:** `P1`
- **Classification:** `CONFIRMED` (Fixed)
- **Location:** `src/parsing/regex_dfa_match.zed:485-491` (post-fix: `src/parsing/regex_dfa_match.zed:471-597`, `689-697`), `src/parsing/README.md:13-16,118-119`, `src/parsing/tests/regex_coverage_tests.zed:134`
- **Root Cause:** `src/parsing/README.md` specifies that when DFA subset construction hits `DFA_CFG[#max_dfa_states] = 512` (`#dfaStateLimit`), all three high-level entrypoints (`regex_is_match_full`, `regex_is_match`, `regex_find`) seamlessly fall back to `O(S * n)` lockstep Thompson NFA simulation. While `regex_is_match_full` and `regex_is_match` fell back cleanly, `regex_find` returned `#tooComplex`, causing `regex_is_match("[ab]*a[ab]{9}", "baaaaaaaaaa") == true` while `regex_find("[ab]*a[ab]{9}", "baaaaaaaaaa") == #tooComplex`.
- **RED Failure Output (unpatched tree):**
  - Diagnostic probe: `5. regex_find blowup=tooComplex`
  - `zedc test tests/helium_ldc/lz_11_rtg_tests.zed`:
    ```
    FAIL: test "test_lz11_3_regex_find_nfa_fallback_on_dfa_limit": test expression evaluated to false
    ```
- **Fix Summary:** Implemented linear-time leftmost-longest `nfa_find(nfa, text)` in `src/parsing/regex_dfa_match.zed` using sorted-start lockstep Thompson NFA simulation (`O(S * n)` guaranteed: expanding seeds in non-decreasing start order ensures the first visit to any NFA state carries the global minimum start offset, visiting each state at most once per input byte). Wired `regex_find` to fall back to `nfa_find(nfa, text)` on `#dfaStateLimit`, documented `nfa_find` in `src/parsing/README.md`, and updated `src/parsing/tests/regex_coverage_tests.zed:134` to verify the live NFA fallback returns `(0, 11)` on `"baaaaaaaaaa"` and `#noMatch` on `"bbbbbbbbbbb"`.
- **GREEN Verification:**
  - `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_11_rtg_tests.zed` -> `ok: 9/9 tests passed`
  - `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test src/parsing/tests/regex_coverage_tests.zed` -> `ok: 4/4 tests passed`

---

### `LZ_11-4` — Multi-Edit Ghost Displacement in `diag_sweep_conflicts` / `build_fix_plan`
- **Severity:** `P1`
- **Classification:** `CONFIRMED` (Fixed)
- **Location:** `src/text/diag/fix_plan.zed:154-189` (post-fix: `src/text/diag/fix_plan.zed:119-358`)
- **Root Cause:** In `diag_sweep_conflicts`, edits are swept once in `(file, start)` order. When a multi-edit candidate `C0` (e.g., `file 0 [0, 5)` and `file 1 [5, 10)`) precedes `C1` (`file 0 [0, 5)`) in file 0, `C0` takes the active interval and disqualifies `C1` (`cand_ok[1] = false`). Later in file 1, `C2` (`file 1 [0, 10)`) disqualifies `C0` (`cand_ok[0] = false`). Because the sweep never recovers candidates whose sole blocker was itself later rejected, `C1` stays permanently rejected even though `C1` (file 0) and `C2` (file 1) are completely disjoint. The exact same ghost bug occurs within a single file when `C0` spans `[0, 5)` + `[20, 30)`, `C1` is `[0, 5)`, and `C2` is `[15, 25)`.
- **RED Failure Output (unpatched tree):**
  - Diagnostic probe:
    ```
    5. diag_sweep ghost: C0=false C1=false C2=true
    ```
  - `zedc test tests/helium_ldc/lz_11_rtg_tests.zed`:
    ```
    FAIL: test "test_lz11_4_fix_plan_no_ghost_displacement": test expression evaluated to false
    ```
- **Fix Summary:** Split the linear sweep into `diag_sweep_once` tracking whether any candidate that actually blocked another candidate in that pass was itself rejected later (`ghost_killed`). On the fast path (`!ghost_killed`, covering all single-edit plans and non-ghost multi-edit plans), `diag_sweep_conflicts` returns immediately after one `O(E)` pass. When `ghost_killed == true`, it permanently commits the provably conflict-free winners of that round, prunes undecided candidates clashing with committed edits via one forward + one reverse `O(E)` pass (`diag_prune_against_admitted`), and re-sweeps strictly over remaining undecided candidates until none remain (guaranteed termination with zero overlaps and zero ghost displacement).
- **GREEN Verification:**
  - `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_11_rtg_tests.zed` -> `ok: 9/9 tests passed`
  - `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/text_diag_test.zed` -> `ok: 4/4 tests passed`
  - `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run src/text/text_audit_test.zed` -> `exit=0`

---

### `LZ_11-5` — `FastLineIndex` Cross-Line Backward Snap & Invalid Byte UTF-16 Surrogate Miscount on Raw `Bytes`
- **Severity:** `P1`
- **Classification:** `CONFIRMED` (Fixed)
- **Location:** `src/text/line_index.zed:85-87` (`li_utf16_width`), `src/text/line_index.zed:212-243` (`li_snap_cont`, `fast_line_col`), `src/text/line_index.zed:268-281` (`fast_line_col_utf16_bytes`)
- **Root Cause:**
  1. Both `fast_line_col` and `fast_line_col_utf16_bytes` snapped byte offsets backward past UTF-8 continuation bytes (`0x80..0xBF`) *before* resolving `li = li_line_of(idx, clamped)` and `line_start`. On raw `Bytes` containing an invalid lone continuation byte immediately after a newline (e.g., `Bytes(65, 10, 128, 66)` at offset `2`, which is the start of line 2), snapping walked backward across `\n` onto byte `1` and misreported `LineCol(line: 1, col: 2)` instead of `LineCol(line: 2, col: 1)`.
  2. `li_utf16_width(byte)` treated every byte `>= 240` (`0xF0..0xFF`) as a 2-unit UTF-16 surrogate pair. Consequently, invalid bytes `0xF5..0xFF` (`Bytes(65, 255, 66)`), truncated 4-byte leads (`Bytes(65, 240, 159)`), overlong 4-byte sequences (`[240, 128, 128, 128]`), and `> U+10FFFF` sequences (`[244, 144, 128, 128]`) were miscounted as 2 UTF-16 code units instead of 1.
- **RED Failure Output (unpatched tree):**
  - Diagnostic probe:
    ```
    6. FastLineIndex invalid: cont@2=(1,2) utf16@2=(1,2) ff_utf16@2=(1,4)
    ```
  - `zedc test tests/helium_ldc/lz_11_rtg_tests.zed`:
    ```
    FAIL: test "test_lz11_5_fast_line_index_invalid_utf8_safety": test expression evaluated to false
    ```
- **Fix Summary:**
  - In `fast_line_col` and `fast_line_col_utf16_bytes`, resolved `li = li_line_of(idx, clamped)` and `line_start` *first*, and bounded continuation-byte snapping (`li_snap_cont(..., min_pos)` and the UTF-16 snap loop) to `>= line_start` so snapping can never cross a line break.
  - Replaced `li_utf16_width(byte)` with `li_utf16_width_at(bs, idx, limit)` returning `2` strictly for valid RFC 3629 4-byte UTF-8 scalars (`U+10000..=U+10FFFF` with all 3 continuation bytes inside `limit`), `0` for continuation bytes `0x80..0xBF`, and `1` otherwise.
- **GREEN Verification:**
  - `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_11_rtg_tests.zed` -> `ok: 9/9 tests passed`
  - `src/text/tests/text_pushdown_tests.zed` (`2/2`) and `src/text/tests/utf16_line_blocks_tests.zed` (`1/1`) pass under strict runtime + Valgrind `0/0`.

---

### `LZ_11-6` — `LineIndex` (`line_starts_build`) Ignores Bare `\r` Line Breaks, Diverging from `FastLineIndex` and `normalize_newlines_u8`
- **Severity:** `P2`
- **Classification:** `CONFIRMED` (Fixed)
- **Location:** `src/text/text/utf8_slices.zed:321-331` (`line_starts_build`)
- **Root Cause:** `line_starts_build` only pushed a new line start after LF (`10`), ignoring bare CR (`13` not followed by `10`). On input `"a\rb\r\nc"`, `FastLineIndex` and `normalize_newlines_u8` recognized 3 lines (`[0, 2, 5]`), whereas `LineIndex` / `SourceMap` reported only 2 lines (`[0, 5]`) and placed `'b'` at `(1, 3)` instead of `(2, 1)`.
- **RED Failure Output (unpatched tree):**
  - Diagnostic probe: `F. LineIndex(text.zed) on a\rb\r\nc: lines=2` (expected `3`).
  - `zedc test tests/helium_ldc/lz_11_rtg_tests.zed`:
    ```
    FAIL: test "test_lz11_6_line_index_crlf_cr_bom_eof_parity": test expression evaluated to false
    ```
- **Fix Summary:** Updated `line_starts_build` in `src/text/text/utf8_slices.zed` to push `i + 1` on `\n` or on bare `\r` (`b == 13 && (i + 1 >= bs.len || get_i(bs, i + 1, 0) != 10)`), achieving exact parity with `FastLineIndex` and `normalize_newlines_u8` across LF, CRLF, bare CR, BOM, and EOF-without-NL.
- **GREEN Verification:**
  - `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_11_rtg_tests.zed` -> `ok: 9/9 tests passed`
  - `tests/text_diag_test.zed` (`4/4`) and `src/text/text_audit_test.zed` (`exit=0`) pass.

---

### `LZ_11-7` — `build_equiv_classes` / `refine_ec` `O(S^2 * 256)` Equivalence-Class ID Explosion
- **Severity:** `P2`
- **Classification:** `CONFIRMED` (Fixed)
- **Location:** `src/parsing/regex_dfa_match.zed:68-115` (post-fix: `src/parsing/regex_dfa_match.zed:65-140`)
- **Root Cause:** On every byte-matching NFA state, `refine_ec` assigned brand-new class IDs `.ne` to every matched old class even when all bytes in that old class moved together (leaving old IDs permanently dead/empty). Because dead IDs were never reclaimed during refinement, `num_ec` grew monotonically up to `O(S * 256)` (up to `20,561` on 256 repeated `[!-~]` states over 80 distinct byte classes), and every subsequent state allocated `rx_fill_i(num_ec, -1)`, causing `O(S^2 * 256)` compilation time and multi-megabyte allocation blowup.
- **RED Failure Output (unpatched tree):**
  - `zedc test tests/helium_ldc/lz_11_rtg_tests.zed` (isolating `refine_ec` on 80 distinct byte classes + 32 vs 256 `[!-~]` states + trailing `\u{0001}`):
    ```
    FAIL: test "test_lz11_7_refine_ec_bounded_linear_compile": test expression evaluated to false
    ```
- **Fix Summary:** Added `compact_ec(cls_of, num_ec)` invoked from `refine_ec` whenever `r.ne > num_ec` to reclaim dead class IDs back into contiguous `0..<new_ne` (`<= 256`), and added an early exit `&& .ne < 256` in `build_equiv_classes` once every byte is already in a singleton class. Keeps `num_ec <= 256` at all times and bounds `build_equiv_classes` strictly to `O(S * 256)` (`d1 = 500us -> d8 = 1,477us`, ratio `2.9x`).
- **GREEN Verification:**
  - `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_11_rtg_tests.zed` -> `ok: 9/9 tests passed`

---

### `LZ_11-8` — Unbounded Loop DoS in Public `cls_set_range(bits, lo, hi)`
- **Severity:** `P2`
- **Classification:** `CONFIRMED` (Fixed)
- **Location:** `src/parsing/regex_char_class.zed:99-103` (post-fix: `src/parsing/regex_char_class.zed:99-107`)
- **Root Cause:** Public helper `cls_set_range(bits, lo, hi)` iterated `lo + b <= hi` without clamping `[lo, hi]` to `[0, 255]`, executing `hi - lo + 1` iterations calling `cls_set` (which discards out-of-range bytes anyway). Calling `cls_set_range(cls_empty(), -500000, 500000)` ran 1,000,001 iterations instead of `<= 256`.
- **RED Failure Output (unpatched tree):**
  - `zedc test tests/helium_ldc/lz_11_rtg_tests.zed`:
    ```
    FAIL: test "test_lz11_8_cls_set_range_clamped_o1": test expression evaluated to false
    ```
- **Fix Summary:** Clamped `start = max(0, lo)` and `stop = min(RX_CLS_C[#byteMax], hi)` in `cls_set_range`, bounding execution strictly to `<= 256` iterations (`O(1)`).
- **GREEN Verification:**
  - `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_11_rtg_tests.zed` -> `ok: 9/9 tests passed`

---

### `LZ_11-9` — `LogSink` Ring-Buffer Eviction `O(N * max_records)` Shift (Architectural Constraint)
- **Severity:** `P2`
- **Classification:** `PARTIAL` (Deferred — public struct API constraint)
- **Location:** `src/text/log.zed:82-135` (`LogSink`, `log_sink_append`)
- **Details:** `log_sink_append` evicts the oldest record via `sink.records.slice(1, sink.records.len).push(rec)`, copying `max_records - 1` elements per emit after capacity (`200 -> 1600` capacity emitting `2 * max_records` measured `288us -> 18,839us`, `65.5x` `O(N * max_records)`). However, `LogSink.records: [LogRecord]` is a public field directly indexed in chronological order by external out-of-scope test `tests/io_sys_test.zed:288` (`s4.records[1]`) and `src/text/README.md:149`. Converting `LogSink` to an `O(1)` circular ring buffer without breaking external callers requires a coordinated API migration (adding a `log_sink_get(s, i)` / `log_sink_records(s)` accessor and updating `tests/io_sys_test.zed`). Left intact to preserve public ABI compatibility.

---

## 4. Out-of-Scope Findings for Sibling Packages

1. **`src/codec/base/text_enc.zed:352-383` (`json_escape_str_impl`):** Assumes its `Utf8String` input is strictly valid UTF-8 and falls through to 4-byte decoding (`i' = i + 4`) on any non-ASCII byte that does not match `Utf8Lead2` or `Utf8Lead3`. Safe under Zed's `Utf8String` construction invariant, but lacks a defensive RFC 3629 `Utf8Lead4` / bounds guard (unlike sibling `csv_utf8_step` directly below it on lines 398-435).
2. **`tests/io_sys_test.zed:288` (`check_log_sink`):** Directly indexes public field `s4.records[1]` expecting a shifted chronological array, blocking `O(1)` circular ring-buffer eviction in `src/text/log.zed` (`LZ_11-9`).

---

## 5. Full GREEN Verification Matrix

### Compiler Check (`--deny-warnings`)
All 16 checked units passed with `0` warnings:
- `src/lib.zed` (`functions=5498`), `src/lib_wasi.zed` (`functions=4971`)
- `src/parsing/{regex_char_class,regex_ast_nfa,regex_dfa_match,regex_test}.zed`, `src/parsing/tests/regex_coverage_tests.zed`
- `src/text/{diag/fix_plan,line_index,text/utf8_slices,text_audit_test}.zed`, `src/text/tests/{text_pushdown_tests,utf16_line_blocks_tests}.zed`
- `tests/helium_ldc/lz_11_rtg_tests.zed`, `tests/parsing_regex_test.zed`, `tests/text_diag_test.zed`

### `zedc test` (`ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`)
```
tests/helium_ldc/lz_11_rtg_tests.zed: ok: 9/9 tests passed
tests/parsing_regex_test.zed: ok: 3/3 tests passed
tests/text_diag_test.zed: ok: 4/4 tests passed
tests/all_test.zed: ok: 1/1 tests passed
tests/hardening_test.zed: ok: 7/7 tests passed
tests/io_sys_test.zed: ok: 13/13 tests passed
src/parsing/regex_test.zed: ok: 4/4 tests passed
src/parsing/tests/regex_coverage_tests.zed: ok: 4/4 tests passed
src/text/tests/text_pushdown_tests.zed: ok: 2/2 tests passed
src/text/tests/utf16_line_blocks_tests.zed: ok: 1/1 tests passed
```

### Multi-Tier (`-O0` & `-O3`) Strict Runtime + Valgrind `0/0`
```
tests/helium_ldc/lz_11_rtg_tests.zed (-O0): STRICT_EXIT=0, Valgrind 0 errors / 0 bytes in 0 blocks (VG_EXIT=0)
tests/helium_ldc/lz_11_rtg_tests.zed (-O3): STRICT_EXIT=0, Valgrind 0 errors / 0 bytes in 0 blocks (VG_EXIT=0)
src/text/text_audit_test.zed (-O3):         Valgrind 0 errors / 0 bytes in 0 blocks (EXIT=0)
tests/parsing_regex_test.zed (-O3):         Valgrind 0 errors / 0 bytes in 0 blocks (EXIT=15 = 1+2+4+8)
src/text/tests/text_pushdown_tests.zed (-O3): Valgrind 0 errors / 0 bytes in 0 blocks (EXIT=0)
src/text/tests/utf16_line_blocks_tests.zed (-O3): Valgrind 0 errors / 0 bytes in 0 blocks (EXIT=0)
```

### Modified / Added Files (Strictly Within Assigned Ownership)
- `src/parsing/README.md`
- `src/parsing/regex_ast_nfa.zed`
- `src/parsing/regex_char_class.zed`
- `src/parsing/regex_dfa_match.zed`
- `src/parsing/tests/regex_coverage_tests.zed`
- `src/text/diag/fix_plan.zed`
- `src/text/line_index.zed`
- `src/text/text/utf8_slices.zed`
- `tests/helium_ldc/lz_11_rtg_tests.zed` (new)
- `/tmp/libzed_ldc_out/lz_11_REPORT.md` (report)

---

## Worker `lz_12` — `src/crypto/`, `src/random/`

### Libzed Full-Stack Audit Report — Worker `lz_12` (`src/crypto/`, `src/random/`)

- **Repository:** `/home/luke/Work/libzed-helium-audit` (branch `helium/libzed-audit-20270102`, base `1e4c19e`)
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **Protocol:** `language-debugging-checklist` (Rule 0.11 equal-rigor stdlib certification; Phases 2.3, 3.7, 9.1)
- **Assigned Scope (READ & EDIT):** `src/crypto/`, `src/random/`
- **New RTG Regression Suite:** `tests/helium_ldc/lz_12_rtg_tests.zed`

---

## 1. Coverage Summary — Exact Files Read

**In-scope files read line-by-line: `20 / 20` (`5,561 / 5,561` LOC, `100%`).**

- `src/crypto/` production modules (`7 / 7`, `3,113` LOC):
  - `src/crypto/aead_chacha_poly.zed` (380)
  - `src/crypto/hkdf_blake3.zed` (499)
  - `src/crypto/tls13_key_schedule.zed` (428)
  - `src/crypto/tls13_record_fsm.zed` (383)
  - `src/crypto/tls13_x509_verify.zed` (496)
  - `src/crypto/x25519_ed25519.zed` (435)
  - `src/crypto/x25519_fe.zed` (432)
- `src/crypto/tests/` suites (`5 / 5`, `574` LOC):
  - `src/crypto/tests/crypto_aead_tests.zed` (81)
  - `src/crypto/tests/crypto_hkdf_blake3_tests.zed` (56)
  - `src/crypto/tests/crypto_tls13_tests.zed` (243)
  - `src/crypto/tests/crypto_x25519_ed25519_tests.zed` (123)
  - `src/crypto/tests/crypto_x509_trust_anchor_tests.zed` (71)
- `src/random/` production modules (`5 / 5`, `1,079` LOC):
  - `src/random/csprng.zed` (227)
  - `src/random/entropy_monitor.zed` (238)
  - `src/random/os_entropy.zed` (163)
  - `src/random/prng.zed` (275)
  - `src/random/random.zed` (176)
- `src/random/tests/` suites (`1 / 1`, `371` LOC):
  - `src/random/tests/random_tests.zed` (371)
- Documentation (`2 / 2`, `484` LOC):
  - `src/crypto/README.md` (259), `src/random/README.md` (225)

Read-only cross-references inspected to trace callers/oracles (zero edits made): `zed.manifest`, `src/core/hash.zed`, `src/net/tls_stream.zed`, `src/sys/arch/isa/x86_64/cryptosafe.zed`, `tests/crypto_ct_test.zed`, `tests/tls13_test.zed`, `tests/w290_tls13_rfc8446_rtg_tests.zed`, `tests/w292_net_entropy_rtg_tests.zed`, `tests/w319_net_transport_rtg_tests.zed`, `tests/helium_ldc/lz_05_rtg_tests.zed`.

Independent Python mathematical oracles additionally verified:
- Ref10 `GF(2^255 - 19)` constants (`D_FE`, `D2_FE`, `I_FE`, `BX_FE`, `BY_FE`, `BT_FE`), `fe_carry`, and `fe_reduce_canon` across `50,000+` random & boundary limb vectors (`0` failures).
- Ed25519 `L_BYTES` and `sc_mod_l` across `5,000` random, max-product, and exact-multiple-of-`L` vectors (`0` failures).
- Poly1305 final reduction at `h ∈ [2^130 - 6, 2^130 - 1]` and `1,000` random vectors (`0` failures).
- FIPS 180-4 SHA-256 `IV`/`K` and SHA-512 `H0_HEX`/`K_HEX` constants, SHA-256 56-byte & SHA-512 112-byte padding boundaries, and BLAKE3 multi-chunk Merkle trees (`2,049` B and `7,168` B) (`100%` exact match).
- Xoshiro256++ `XOSHIRO_JUMP` polynomial and `next_int_range` at `span = 2^64` (`100%` exact match).

---

## 2. Findings Summary Counts

### In-Scope (`src/crypto/`, `src/random/`)

| Severity | Confirmed | Fixed | Deferred |
|---|---:|---:|---:|
| **P0** | 2 | 2 | 0 |
| **P1** | 9 | 9 | 0 |
| **P2** | 2 | 2 | 0 |
| **P3** | 0 | 0 | 0 |
| **Total** | **13** | **13** | **0** |

### Out-of-Scope & Compiler Findings Reported (NOT edited)
- **5** out-of-scope repository findings (`tests/tls13_test.zed`, `tests/w290_tls13_rfc8446_rtg_tests.zed`, `zed.manifest`, `src/lib_wasi.zed`, `src/crypto/README.md` / `os_entropy.zed` non-x86_64 fallback syscall note)
- **1** `zedc 0.9.1` compiler `@cryptosafe` static enforcement gap (`div` / non-`@cryptosafe` callees permitted inside `@cryptosafe`)

---

## 3. Confirmed In-Scope Findings (All Fixed with Red-Then-Green Proof)

### `LZ_12-1` — `[P0]` `[CONFIRMED]` Ed25519 universal signature forgery via small-order (torsion) public keys & `R` points, plus non-byte element malleability
- **Location:** `src/crypto/x25519_ed25519.zed:397-434` (`ed25519_verify`)
- **Root Cause:** `ed25519_verify` unpacked `pub_key` (`A`) and `r_enc` (`R`) via `ed_unpack` without checking whether either point lies in the 8-torsion subgroup (`[8]P == (0, 1)`). Consequently, passing the identity point `(0, 1)` (`01 00 ... 00`) as `pub_key` with `sig = (0, 1) || 0^32` satisfied `[0]B == (0, 1) + [k](0, 1)` and returned `true` for **every arbitrary message** without any secret key. All 8 small-order torsion points (orders 1, 2, 4, and 8) similarly enabled trivial `S = 0` forgeries or small-order `R` malleability. In addition, `slice_b` masked elements `& 255`, allowing non-byte elements (`sig[32] + 256` or `pub_key[0] + 256`) to verify as `true`.
- **RED Failure (before fix):**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-1=FAIL` (`ed25519_verify(id_pt, [65, 66, 67], id_pt || 0^32)` returned `true`; order-2 `ord2_pt` verified with `S = 0`; `bad_sig_256` verified as `true`).
- **Fix Summary:** Added `local bytes_in_u8_range` (rejecting non-byte elements in `pub_key`/`r_enc` as `#invalidPoint` and in `s_enc` as `#badSignature`) and `local ed_is_small_order(p)` checking `[8]p == (0, 1)` via 3 Edwards doublings (`ed_dbl(ed_dbl(ed_dbl(p)))`) and testing `ct_zero32(fe_pack(p8.x)) && ct_zero32(fe_pack(fe_sub(p8.y, p8.z)))`. `ed25519_verify` now rejects both small-order `a_pt` and small-order `r_pt` fail-closed with `#invalidPoint`.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-1=PASS` (`RTG_EXIT=0`, Valgrind `0/0` at `-O0` and `-O3`; `tests/crypto_ct_test.zed` RFC 8032 vectors 1–3 pass).

---

### `LZ_12-2` — `[P0]` `[CONFIRMED]` X.509v3 parser silently ignores unknown `critical` extensions and accepts non-DER BOOLEAN, empty, and duplicate extensions
- **Location:** `src/crypto/tls13_x509_verify.zed:189-235` (`parse_san_dns_raw`, `parse_extensions_san_raw`)
- **Root Cause:** `parse_extensions_san_raw` checked `nxt.tag == 1` (ASN.1 `BOOLEAN` `critical`) solely to advance `val_pos = nxt.next` without inspecting the boolean value or rejecting unrecognized critical OIDs. Any certificate bearing an unrecognized critical extension (e.g., critical `NameConstraints 2.5.29.30`, critical `BasicConstraints 2.5.29.19`, or critical custom OID `2.999.1`) was silently accepted in direct violation of RFC 5280 §4.2. It also accepted non-canonical DER BOOLEAN encodings (`0x00` explicit `DEFAULT FALSE`, `0x01` non-DER `TRUE`, or `val_len != 1`), empty `Extensions` (`SEQUENCE {}`, violating §4.1.2.9), empty `SAN` `GeneralNames` (`SEQUENCE {}`, violating §4.2.1.6), and duplicate extension OIDs (silently overwriting earlier SAN entries, violating §4.2).
- **RED Failure (before fix):**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-2=FAIL` (`x509_parse_der` accepted critical `NameConstraints`, critical `2.999.1`, `BOOLEAN 0x00`/`0x01`, empty extensions, empty SAN, and duplicate SANs).
- **Fix Summary:** Enforced strict DER BOOLEAN decoding (`val_len == 1 && byte == 255`), non-empty `Extensions` and `SAN` `GeneralNames`, duplicate OID rejection via `oid_seen` (`#badDer`), and fail-closed rejection of any unrecognized critical extension with `#unsupportedAlg` while continuing to accept valid critical or non-critical `OID_SAN` (`2.5.29.17`).
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-2=PASS` (`RTG_EXIT=0`).

---

### `LZ_12-3` — `[P1]` `[CONFIRMED]` X.509 hostname matcher falls back to Subject CN when SAN is present and accepts wildcard TLD / empty-label / literal-`*` bypasses
- **Location:** `src/crypto/tls13_x509_verify.zed:13-20, 325-366` (`X509Cert`, `match_dns_pattern`, `x509_match_hostname`)
- **Root Cause:**
  1. `x509_match_hostname` tested `if cert.san_dns.len > 0` rather than tracking whether a SAN extension existed. Certificates carrying a SAN extension with non-DNS `GeneralName` entries (such as `iPAddress` tag `135`) fell back to `subject_cn`, violating RFC 6125 §6.4.4.
  2. `match_dns_pattern` checked only `i >= 2 && ch == '.'` in wildcard patterns, accepting `"*.com."` matching `"evil.com."` (wildcard over a single-label TLD via trailing dot), `"*..com"` matching `"a..com"` (empty label), literal `"*"` in `expected_host` (`"*.example.com"` matching `"*.example.com"`), and control/NUL characters.
- **RED Failure (before fix):**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-3=FAIL` (IP-only SAN matched CN `"api.example.com"`; `"*.com."` matched `"evil.com."`; `"*..com"` matched `"a..com"`; `"*.example.com"` matched literal `"*.example.com"`).
- **Fix Summary:** Added `san_present: bool` to `X509Cert` and disabled CN fallback whenever `cert.san_present` is `true`. Added `local dns_labels_valid` rejecting empty/leading/trailing/consecutive dots, `*`, and control/non-ASCII bytes, and requiring at least two non-empty labels in any wildcard suffix.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-3=PASS` (`RTG_EXIT=0`).

---

### `LZ_12-4` — `[P1]` `[CONFIRMED]` X.509 DER parser ignores `tbsCertificate.version`, permits v3 extensions on v1/v2 certs & duplicate tail fields, misparses high-tag octets, and accepts non-empty server `certificate_request_context`
- **Location:** `src/crypto/tls13_x509_verify.zed:59-79, 238-259, 269-306, 422-447` (`der_read_raw`, `parse_tbs_tail_raw`, `x509_parse_der`, `tls13_verify_certificate_msg`)
- **Root Cause:**
  1. `x509_parse_der` skipped `[0] EXPLICIT Version` (`tag 160`) without parsing its inner `INTEGER`, accepting garbage `[160, 1, 99]`, illegal explicit DER `v1` (`INTEGER 0`), and invalid `v4` (`INTEGER 3`).
  2. `parse_tbs_tail_raw` ignored `version` (accepting v3 `[3]` extensions on v1/v2 certificates) and accepted `129`/`130`/`163` in arbitrary order or duplicated.
  3. `der_read_raw` did not reject multi-octet high-tag-number tags `(tag & 31) == 31`, and `serialNumber` accepted non-minimal DER `INTEGER` encodings (`[0x00, 0x01]`).
  4. `tls13_verify_certificate_msg` accepted server `Certificate` messages with non-zero `certificate_request_context` length (`msg_bytes[4] != 0`), violating RFC 8446 §4.4.2.
- **RED Failure (before fix):**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-4=FAIL`.
- **Fix Summary:** Validated `tbsCertificate.version` strictly (absent = v1; `[0]` must be 1-byte DER `INTEGER` `1` or `2`), gated `129`/`130` to `version >= 1` and `163` to `version == 2` in strictly ascending single-occurrence order, rejected `(tag & 31) == 31` in `der_read_raw`, added `der_int_minimal` for `serialNumber`, and enforced `b_at(msg_bytes, 4) == 0` in `tls13_verify_certificate_msg`.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-4=PASS` (`RTG_EXIT=0`; `src/crypto/tests/crypto_x509_trust_anchor_tests.zed` v1 cert test still passes `1/1`).

---

### `LZ_12-5` — `[P1]` `[CONFIRMED]` `ct_bytes_eq` masks elements `& 255`, allowing forged non-byte AEAD tags (`tag[0] ± 256`) and forged TLS `Finished` MACs to authenticate
- **Location:** `src/crypto/aead_chacha_poly.zed:72-82` (`ct_bytes_eq`), `src/crypto/tls13_key_schedule.zed:263-273` (`ct_bytes_eq`)
- **Root Cause:** Both constant-time equality helpers masked each slice element with `bitAnd(..., 255)` before XORing. Consequently, `ct_bytes_eq([0], [256])`, `ct_bytes_eq([0], [-256])`, and `ct_bytes_eq([255], [-1])` returned `true`, and `aead_chacha20_poly1305_open` authenticated and decrypted ciphertext using corrupted non-byte tags `[tag[0] + 256, ...]` instead of returning `#authFailed`.
- **RED Failure (before fix):**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-5=FAIL` (`aead_chacha20_poly1305_open` decrypted plaintext with `tag[0] + 256`; both `ct_bytes_eq([0], [256])` returned `true`).
- **Fix Summary:** Updated both `ct_bytes_eq` implementations to XOR full unmasked elements (`bitXor(gw(a, i), gw(b, i))` and `bitXor(a[i], b[i])`), maintaining full constant-time execution while rejecting all out-of-range element values.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-5=PASS` (`RTG_EXIT=0`; `src/crypto/tests/crypto_aead_tests.zed` `1/1` passes).

---

### `LZ_12-6` — `[P1]` `[CONFIRMED]` TLS 1.3 `tls_fsm_on_server_finished` fail-open `@sentinel []` bypass + `hkdf_expand*` / traffic-key / Finished helpers accept empty labels and `< 32`-byte secrets
- **Location:** `src/crypto/tls13_key_schedule.zed:327-340, 403-420`, `src/crypto/tls13_record_fsm.zed:95-115, 372-375`
- **Root Cause:**
  1. `hkdf_expand_label` omitted `label.len < 1` (violating RFC 8446 §7.1 `opaque label<7..255>`).
  2. `hkdf_expand`, `hkdf_expand_label`, `tls_hkdf_expand_label`, `tls_derive_traffic_keys`, and `tls_finished_verify_data` accepted empty (`[]`) or `< 32`-byte PRKs/secrets (violating RFC 5869 §2.3 `PRK.len >= HashLen = 32` and RFC 8446 §7.1), deriving keys from zero-padded HMAC blocks.
  3. `tls_fsm_on_server_finished` evaluated `expected = tls_finished_verify_data(...) else #invalidLength -> @sentinel []`; if `server_hs_traffic` was empty/corrupted, `expected` became `[]`, causing `ct_bytes_eq([], []) == true` to authenticate an empty `verify_data = []`!
- **RED Failure (before fix):**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-6=FAIL`.
- **Fix Summary:** Enforced `prk.len >= 32` in `hkdf_expand`, `secret.len >= 32 && label.len >= 1` in `hkdf_expand_label` and `tls_hkdf_expand_label`, `traffic_secret.len == 32` in `tls_derive_traffic_keys`, and `base_key.len == 32` in `tls_finished_verify_data`; replaced `@sentinel []` in `tls_fsm_on_server_finished` with fail-closed `match` propagating `#invalidLength` and asserting `expected.len == 32`.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-6=PASS` (`RTG_EXIT=0`).

---

### `LZ_12-7` — `[P1]` `[CONFIRMED]` TLS 1.3 record layer accepts invalid decrypted inner `ContentType` (`20`), negative `st.seq`, forbidden zero-length Handshake/Alert records, and non-constant-time padding stripping
- **Location:** `src/crypto/tls13_record_fsm.zed:135-240` (`tls_record_seal`, `strip_inner_padding`, `tls_record_open`)
- **Root Cause:**
  1. `tls_record_open` never validated the decrypted inner `content_type` returned by `strip_inner_padding`, accepting forbidden encrypted `ChangeCipherSpec` (`20`) or arbitrary invalid content types (`1..255`).
  2. `tls_record_seal` and `tls_record_open` checked `st.seq >= maxSeq` without `st.seq < 0`, allowing negative sequence numbers (`seq = -1` mapping to nonce `2^64 - 1`, then wrapping to `seq = 0`).
  3. Both `tls_record_seal` and `tls_record_open` allowed zero-length Handshake (`22`) and Alert (`21`) fragments, violating RFC 8446 §5.1.
  4. `strip_inner_padding` lacked `@cryptosafe` and terminated its reverse loop early on the first non-zero decrypted plaintext byte, leaking plaintext padding length inside `@cryptosafe tls_record_open`.
- **RED Failure (before fix):**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-7=FAIL` (and `objdump` showed zero register-scrubbing epilogue on `strip_inner_padding`).
- **Fix Summary:** Added `st.seq < 0` rejection (`#seqOverflow`), rejected zero-length Handshake/Alert fragments in `tls_record_seal` (`#invalidContentType`) and `tls_record_open` (`#unexpectedRecord`) while preserving zero-length AppData per RFC 8446 §5.1, validated decrypted inner `content_type ∈ {21, 22, 23}` in `tls_record_open`, and rewrote `strip_inner_padding` as `@cryptosafe` using a full-buffer branchless `ct_select` scan.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-7=PASS` (`RTG_EXIT=0`; `objdump` confirmed `SCRUB_OK: <src_crypto_tls13__record__fsm$strip_inner_padding>`; `tests/w319_net_transport_rtg_tests.zed` passes `EXIT=0`).

---

### `LZ_12-8` — `[P1]` `[CONFIRMED]` TLS 1.3 handshake FSM accepts RFC 8446 §4.1.3 `HelloRetryRequest` special `server_random` as a real `ServerHello`
- **Location:** `src/crypto/tls13_record_fsm.zed:284-308` (`tls_fsm_on_server_hello`)
- **Root Cause:** RFC 8446 §4.1.3 requires checking `ServerHello.random` against `SHA-256("HelloRetryRequest")` (`cf21ad74...339c`) before advancing handshake keys. Because this 1-RTT client FSM does not implement HRR transcript replacement (`message_hash`), accepting the HRR random silently advanced to `#waitEe` with invalid keys and transcript.
- **RED Failure (before fix):**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-8=FAIL`.
- **Fix Summary:** Added `local TLS13_HRR_RANDOM` (`SHA-256("HelloRetryRequest")`) and rejected matching `server_random` fail-closed with `#unexpectedMessage` in `tls_fsm_on_server_hello`.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-8=PASS` (`RTG_EXIT=0`).

---

### `LZ_12-9` — `[P1]` `[CONFIRMED]` ChaCha20 DRBG `drbg_mix_entropy` collides on trailing-zero seeds/reseeds, omits key/nonce/counter guards, and lacks `@cryptosafe` scrubbing
- **Location:** `src/random/csprng.zed:71-90, 134-184` (`drbg_mix_entropy`, `reseed`, `crypto_next_bytes`)
- **Root Cause:**
  1. `drbg_mix_entropy` zero-padded the final partial 32-byte block with no delimiter byte or length framing; therefore `seed33` (33 bytes) and `seed33 ++ [0]` (34 bytes, and all trailing-zero extensions up to 64 bytes) produced bit-identical `(key, nonce)` and identical CSPRNG output streams (both on initial seed and on `reseed`).
  2. `crypto_next_bytes` and `reseed` never validated `crng.key.len == 32 && crng.nonce.len == 12` (allowing a `CryptoRandom` updated via `with` to silently zero-pad a truncated/empty key) or guarded against 32-bit ChaCha20 counter wraparound (`crng.counter + n_blocks >= 2^32`).
  3. Secret-bearing DRBG functions lacked `@cryptosafe` register-scrubbing annotations and used `div` instead of bit shifts.
- **RED Failure (before fix):**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-9=FAIL` (`seed33` and `seed34` produced identical 16-byte keystreams; `c0 with { key = [] }` and `counter = 2^32 - 1` succeeded).
- **Fix Summary:** Added `frame_entropy` appending `0x80 || le64(entropy.len)` before 32-byte block absorption, validated `crng.key.len == 32`, `crng.nonce.len == 12`, and `crng.counter + n_blocks < 4294967296` (failing closed with `#entropyHealthFailed`), replaced `div 32`/`div 64` with `shr(..., 5)`/`shr(..., 6)`, and annotated all secret-bearing DRBG functions `@cryptosafe`.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-9=PASS` (`RTG_EXIT=0`; `src/random/tests/random_tests.zed` `5/5` passes; `objdump` confirmed `SCRUB_OK` and zero `s1_int_div_slow` on `drbg_mix_entropy` & `crypto_next_bytes`).

---

### `LZ_12-10` — `[P1]` `[CONFIRMED]` `os_random_bytes` reads and zeros `len` bytes from `s1_random_bytes` without validating the runtime `Bytes` length header at `*(i64*)raw`
- **Location:** `src/random/os_entropy.zed:143-151` (`os_random_bytes`)
- **Root Cause:** When FFI `c_random_bytes(len)` returned a non-null `Bytes` pointer `raw`, `os_random_bytes` blindly called `read_u8_list(raw + 8, len)` and `zero_buf(raw + 8, len)` without reading the `i64` length header stored at `*(i64*)raw`. If the runtime ever returned a truncated buffer (`got_len < len`), this unsafe FFI wrapper would read AND zero heap memory past the end of the allocation (OOB read + heap corruption, violating Phase 9.1(2, 9)).
- **RED Failure (before fix):**
  `rg -n "gn_ld64|c_ld64" src/random/os_entropy.zed` → exit `1` (no length header read anywhere in `os_entropy.zed`).
- **Fix Summary:** Imported `@foreign("c", "gn_ld64") local c_ld64`, read `got_len = c_ld64(raw)` before accessing `raw + 8`, verified `got_len == len` before reading/zeroing `len` bytes, and on mismatch wiped strictly `got_len` bytes (when `0 < got_len <= 65536`), dropped `raw`, and fell back to `urandom_random_bytes(len)`.
- **GREEN Verification:**
  `rg -n "gn_ld64|c_ld64" src/random/os_entropy.zed` → matches lines 34, 150; `tests/helium_ldc/lz_12_rtg_tests.zed` (`LZ_12-10=PASS`) and `tests/w292_net_entropy_rtg_tests.zed` (`EXIT=0`) pass under `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1` and Valgrind `0/0`.

---

### `LZ_12-11` — `[P2]` `[CONFIRMED]` `monitor_ingest_bytes` fails OPEN when passed an empty slice `[]` on a latched `#failed` `EntropyMonitor`
- **Location:** `src/random/entropy_monitor.zed:176-193` (`monitor_ingest_bytes`)
- **Root Cause:** `monitor_ingest_bytes` only checked `m.health is #failed` inside `monitor_ingest_byte` inside the loop body. When `samples == []`, the loop executed 0 iterations and returned `m` (success) instead of `#entropyHealthFailed`, breaking `monitor_mark_failed`'s documented fail-closed latch invariant.
- **RED Failure (before fix):**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-11=FAIL` (`monitor_ingest_bytes(monitor_mark_failed(monitor_default()), [])` returned `EntropyMonitor` instead of `#entropyHealthFailed`).
- **Fix Summary:** Added an entry fail-closed guard `if m.health is #failed { #entropyHealthFailed } else { ... }` in `monitor_ingest_bytes`.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run tests/helium_ldc/lz_12_rtg_tests.zed`
  → `LZ_12-11=PASS` (`RTG_EXIT=0`; `src/random/tests/random_tests.zed` `5/5` passes).

---

### `LZ_12-12` — `[P2]` `[CONFIRMED]` Constant-time `@cryptosafe` division (`s1_int_div_slow`), unscrubbed SHA-256 helpers, and omitted compile-time `PortCaps = [];` declarations across 11 pure modules
- **Location:**
  - `src/crypto/tls13_key_schedule.zed:94-190, 314` (`get_i`, `u32`, `rotr32`, `tls_zero_bytes`, `tls_concat_bytes`, `tls_slice_bytes`, `sha256_pad`, `sha256_schedule`, `hkdf_expand_raw`)
  - `src/crypto/tls13_record_fsm.zed:103` (`tls_hkdf_expand_label`)
  - All 11 pure modules documenting `PortCaps = []`: `src/crypto/{aead_chacha_poly,hkdf_blake3,tls13_key_schedule,tls13_record_fsm,tls13_x509_verify,x25519_ed25519,x25519_fe}.zed` and `src/random/{csprng,entropy_monitor,prng,random}.zed`
- **Root Cause:**
  1. Both `@cryptosafe hkdf_expand_raw` and `@cryptosafe tls_hkdf_expand_label` computed `(out_len + 31) div 32`, which `zedc 0.9.1` lowered to `call s1_int_div_slow` (variable-time hardware `idiv`).
  2. Secret-processing SHA-256 helpers (`sha256_pad`, `sha256_schedule`, `rotr32`, etc.) lacked `@cryptosafe`, omitting register-scrubbing epilogues (`xorpd %xmm15,%xmm15` + GPR clears).
  3. All 11 pure crypto/random modules claimed `PortCaps = []` in doc comments without an actual `PortCaps = [];` declaration (negative control proved `zedc 0.9.1` enforces `PortCaps = [];` via `E_PORT_CAP: unit 'neg_portcaps' declares PortCaps = [] but calls 'readFile' requiring capability 'fs'`).
- **RED Failure (before fix):**
  - `objdump -d` showed `call 5cefbc <s1_int_div_slow>` inside both `src_crypto_tls13__key__schedule$hkdf_expand_raw` (`0x23f3f8`) and `src_crypto_tls13__record__fsm$tls_hkdf_expand_label` (`0x27f9fd`), and zero register-scrub epilogues on `sha256_schedule`.
  - `rg -q "^PortCaps\s*="` failed on all 11 pure modules.
- **Fix Summary:** Replaced `(out_len + 31) div 32` with `shr(out_len + 31, 5)` in both HKDF functions, added `@cryptosafe` to all SHA-256/byte helpers in `tls13_key_schedule.zed`, and added `PortCaps = [];` to all 11 pure modules.
- **GREEN Verification:**
  - `objdump -d` confirmed **0** `s1_int_div_slow` calls across `hkdf_expand_raw`, `tls_hkdf_expand_label`, `drbg_mix_entropy`, `crypto_next_bytes`, `strip_inner_padding`, and `sha256_schedule`, and confirmed `SCRUB_OK` (`xorpd %xmm15,%xmm15`) on all 6.
  - All 12 production modules in `src/crypto/` and `src/random/` pass `rg -q "^PortCaps\s*="`, `zedc check`, and `zedc fmt --check`.

---

### `LZ_12-13` — `[P1]` `[CONFIRMED]` Two in-scope stdlib test suites (`crypto_tls13_tests.zed`, `crypto_x25519_ed25519_tests.zed`) fail `zedc check`
- **Location:** `src/crypto/tests/crypto_tls13_tests.zed:122-240`, `src/crypto/tests/crypto_x25519_ed25519_tests.zed:95`
- **Root Cause:**
  1. `crypto_tls13_tests.zed` had not been updated after `tls_record_seal`/`open` required 32-byte ChaCha20 keys and returned `#invalidKeyLen | #invalidNonceLen`, and after `tls_fsm_on_handshake_msg` enforced live X.509v3 Ed25519 + trust-anchor verification returning `X509Error`.
  2. `crypto_x25519_ed25519_tests.zed:95` indexed `l_bytes[i - 32]` inside a `loop` branch where `zedc 0.9.1`'s auto-parallelizer could not prove `i >= 32`, failing with `E_UNHANDLED_FAILURE`.
- **RED Failure (before fix):**
  - `zedc check src/crypto/tests/crypto_tls13_tests.zed` → `error: check error: [src.crypto.tests.crypto_tls13_tests::test_tls13_record_and_fsm_full] non-exhaustive match: missing pattern coverage`
  - `zedc check src/crypto/tests/crypto_x25519_ed25519_tests.zed` → `error: check error: [src.crypto.tests.crypto_x25519_ed25519_tests::__s1_pfor_4_338] E_UNHANDLED_FAILURE: unhandled failure atom int | #outOfBounds in closure return`
- **Fix Summary:** Replaced `l_bytes[i - 32]` with `l_bytes.get(i - 32) else #outOfBounds -> @sentinel 0` in `crypto_x25519_ed25519_tests.zed`, and updated `crypto_tls13_tests.zed` to use 32-byte ChaCha20 keys, exhaustive error matching, and a real Ed25519 DER certificate + `tls_fsm_with_trust_anchor` + `CertificateVerify` handshake.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test src/crypto/tests/crypto_tls13_tests.zed` → `ok: 2/2 tests passed`
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test src/crypto/tests/crypto_x25519_ed25519_tests.zed` → `ok: 2/2 tests passed`

---

## 4. Out-of-Scope Sibling Findings (NOT Edited)

1. **`tests/tls13_test.zed:248-415` `[P1]`:** Fails `zedc check` with `E_UNHANDLED_FAILURE: unhandled failure atoms #badDer, #unsupportedAlg, #badCertSignature, #certExpired, #certNotYetValid, #hostnameMismatch, #badCertificate, #badCertVerify`. Also uses 16-byte keys with ChaCha20 `tls_record_seal` and dummy `[11, 0, 0, 2, 1, 2]` certs without `tls_fsm_with_trust_anchor`.
2. **`tests/w290_tls13_rfc8446_rtg_tests.zed:119-144, 240-390` `[P1]`:** Compiles, but exits `1` at runtime because `make_fsm_at_cert_stage` never calls `tls_fsm_with_trust_anchor`, so `test_x509_generalized_and_wildcard`, `test_x509_positive_full_handshake`, and `test_x509_negative_controls` fail closed with `#badCertificate` on untrusted self-signed certs.
3. **`zed.manifest:14` `[P2]`:** `grants` omits `src.random.os_entropy: random, foreign;` even though `src/random/os_entropy.zed:10` declares `PortCaps = [#random, #foreign];` and imports C FFI symbols (`s1_random_bytes`, `__rt_syscall6`, etc.).
4. **`src/lib_wasi.zed:108-113` `[P3]`:** Omits direct import of `src.crypto.aead_chacha_poly` (unlike `src/lib.zed:111`), relying only on transitive import via `tls13_record_fsm`/`x25519_fe`.
5. **`src/random/os_entropy.zed:40-50` (Cross-ISA Architecture Note `[P2]`):** The `/dev/urandom` fallback path (`open_urandom_retry` / `fill_from_urandom`) hardcodes Linux x86-64 syscall numbers (`SYS_READ=0`, `SYS_CLOSE=3`, `SYS_OPENAT=257`, `AT_FDCWD=-100`, `O_RDONLY_CLOEXEC=524288`). On Linux AArch64/RISC-V64 (`SYS_OPENAT=56`, `SYS_READ=63`, `SYS_CLOSE=57`) or macOS (`AT_FDCWD=-2`, `O_CLOEXEC=0x1000000`), triggering the fallback when `s1_random_bytes` returns `0` would invoke wrong syscall numbers. (Primary path `s1_random_bytes` is portable; fixing the fallback cross-arch requires target-ISA dispatch or runtime-side fallback in `s1_random_bytes`.)
6. **`src/crypto/README.md:157-170, 215-242` `[P3]`:** Code snippet omits `#invalidKeyLen`/`#invalidNonceLen` arms on `tls_record_seal`/`open` and API tables omit `tls13_x509_verify.zed` (left unedited to keep diffs minimal and strictly bug-focused).

---

## 5. `zedc 0.9.1` Compiler / Runtime Findings (Rule 5)

### `ZEDC-CT-1` — `[P1]` `zedc 0.9.1` does not reject variable-time `div` or non-`@cryptosafe` callees inside `@cryptosafe` functions
- **Minimal Reproducer:**
  ```zed
  PortCaps = [];
  @cryptosafe
  bad_div(a: int, b: int[1..]) -> int = a div b;
  main() -> int = bad_div(10, 3);
  ```
- **Observed Behavior:** `zedc check` and `zedc build` succeed (`exit 0`), and `objdump -d` confirms `<zed$entry$bad_div>` emits `call s1_int_div_slow` (variable-time `idiv`), violating the `@cryptosafe` DOIT/constant-time contract (see `src/sys/arch/isa/x86_64/cryptosafe.zed:5`). Similarly, `@cryptosafe tls_record_open` was permitted to call non-`@cryptosafe strip_inner_padding` containing a secret-dependent early-exit loop without any compile-time diagnostic. (Note: `zedc 0.9.1` *does* correctly emit branchless `cmovne` and full GPR + `xmm14`/`xmm15` register-scrubbing epilogues for `@cryptosafe` functions.)

---

## 6. Consolidated Final Verification Log

All checks re-run on the final formatted working tree (`14` in-scope files modified, `1` new RTG test file `tests/helium_ldc/lz_12_rtg_tests.zed`, `0` out-of-scope files modified):

```text
=== 1. CHECK ALL 19 IN-SCOPE + RTG FILES ===
ALL_19_ZED_CHECK_OK
=== 2. FORMAT CHECK (zedc fmt --check) ===
ALL_FMT_CLEAN
=== 3. RUN tests/helium_ldc/lz_12_rtg_tests.zed (ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1) ===
LZ_12-1=PASS
LZ_12-2=PASS
LZ_12-3=PASS
LZ_12-4=PASS
LZ_12-5=PASS
LZ_12-6=PASS
LZ_12-7=PASS
LZ_12-8=PASS
LZ_12-9=PASS
LZ_12-10=PASS
LZ_12-11=PASS
POSITIVE=PASS
RTG_EXIT=0
=== 4. IN-SCOPE STDLIB TEST SUITES (ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1) ===
src/crypto/tests/crypto_aead_tests.zed: ok: 1/1 tests passed
src/crypto/tests/crypto_hkdf_blake3_tests.zed: ok: 1/1 tests passed
src/crypto/tests/crypto_tls13_tests.zed: ok: 2/2 tests passed
src/crypto/tests/crypto_x25519_ed25519_tests.zed: ok: 2/2 tests passed
src/crypto/tests/crypto_x509_trust_anchor_tests.zed: ok: 1/1 tests passed
src/random/tests/random_tests.zed: ok: 5/5 tests passed
=== 5. OUT-OF-SCOPE CALLER REGRESSION CHECK ===
tests/crypto_ct_test.zed -> EXIT=0
tests/w292_net_entropy_rtg_tests.zed -> EXIT=0
tests/w319_net_transport_rtg_tests.zed -> EXIT=0
=== 6. VALGRIND (-O0 AND -O3) ===
VALGRIND_O0_EXIT=0 (0 errors from 0 contexts, 0 bytes in 0 blocks)
VALGRIND_O3_EXIT=0 (0 errors from 0 contexts, 0 bytes in 0 blocks)
```

---

## Worker `lz_13` — `src/tensor/`, `src/linalg/`

### Libzed Full-Stack Audit Report — Worker `lz_13`

- **Repository / Worktree:** `/home/luke/Work/libzed-helium-audit` (branch `helium/libzed-audit-20270102`, base `1e4c19e`)
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **Assigned Scope (READ & EDIT):** `src/tensor/`, `src/linalg/`
- **New RTG Regression Suite:** `tests/helium_ldc/lz_13_rtg_tests.zed`
- **Audit Focus:** Phases 4.4, 4.6, 11.1 — SVD/QR/LU/Cholesky pivoting & singular-matrix handling, shape/broadcast bounds & alloc-size overflow, NaN/Inf/subnormal propagation, stride safety, and `O(N^2)`/`O(N^3)` CoW clones.

---

## 1. Files Read Line-by-Line (`19 / 19` in Assigned Scope)

### `src/linalg/` (8 / 8 files)
1. `src/linalg/core.zed` (483 lines)
2. `src/linalg/ops.zed` (442 lines)
3. `src/linalg/contract.zed` (297 lines)
4. `src/linalg/linalg.zed` (480 lines)
5. `src/linalg/qr.zed` (160 lines)
6. `src/linalg/eigen.zed` (408 lines)
7. `src/linalg/structured.zed` (497 lines)
8. `src/linalg/README.md` (66 lines)

### `src/tensor/` (11 / 11 files)
9. `src/tensor/core.zed` (140 lines)
10. `src/tensor/ops.zed` (96 lines)
11. `src/tensor/contract.zed` (32 lines)
12. `src/tensor/linalg.zed` (62 lines)
13. `src/tensor/qr.zed` (16 lines)
14. `src/tensor/eigen.zed` (52 lines)
15. `src/tensor/README.md` (151 lines)
16. `src/tensor/core_ops_test.zed` (293 lines)
17. `src/tensor/linalg_test.zed` (272 lines)
18. `src/tensor/tests/core_ops_extra_tests.zed` (385 lines)
19. `src/tensor/tests/linalg_qr_eigen_extra_tests.zed` (293 lines)

### Additional Dependency Modules Inspected (Read-Only)
- `src/core/ds/arrays.zed`
- `src/core/ieee754_bits.zed`
- `src/core/sort_f64.zed`

---

## 2. Executive Summary & Confirmed Counts

| Severity | Confirmed | Fixed | Deferred |
|---|---:|---:|---:|
| **P0** | 0 | 0 | 0 |
| **P1** | 11 | 11 | 0 |
| **P2** | 3 | 3 | 0 |
| **P3** | 0 | 0 | 0 |
| **Total** | **14** | **14** | **0** |

- **Modified files (strictly in scope):**
  - `src/linalg/core.zed`
  - `src/linalg/ops.zed`
  - `src/linalg/contract.zed`
  - `src/linalg/linalg.zed`
  - `src/linalg/qr.zed`
  - `src/linalg/eigen.zed`
  - `src/linalg/structured.zed`
  - `src/tensor/linalg_test.zed`
  - `src/tensor/tests/linalg_qr_eigen_extra_tests.zed`
- **New RTG test file:** `tests/helium_ldc/lz_13_rtg_tests.zed`
- **Overall verification:**
  - `zedc check --no-cache src/lib.zed` -> `ok`
  - `zedc check --no-cache src/lib_wasi.zed` -> `ok`
  - All 4 existing `src/tensor/` test suites (`23/23` tests) -> **PASS** under `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`
  - `tests/helium_ldc/lz_13_rtg_tests.zed` (`LZ_13-1`..`LZ_13-13`) -> **PASS** at `-O0`, `-O1`, `-O2`, `-O3` under `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`, `ZED_PROFILE_COW=1`, and Valgrind `0/0` (`0 errors from 0 contexts`, `in use at exit: 0 bytes in 0 blocks`).

---

## 3. Detailed Findings (`LZ_13-1` – `LZ_13-14`)

### `LZ_13-1` — `qr_solve` silently ignores `NaN` / `±Inf` below the diagonal or in rows `>= n`
- **Severity:** `P1`
- **Location:** `src/linalg/qr.zed:124-159`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** `qr_householder` skips columns whose `col_scale` is non-finite (`NaN` or `±Inf`), leaving those columns untouched in `R`. `qr_solve` then slices only the top `n x n` entries of `R` (`r_top`) and passes them to `solve_upper_triangular`, which inspects only the upper triangle `j >= i`. Consequently, matrices like `[[1, 0], [NaN, 1]]`, `[[1, 0], [±Inf, 1]]`, or tall `[[1, 0], [0, 1], [NaN, 0]]` silently produced bogus finite solutions `[1.0, 1.0]` instead of failing closed with `#singularMatrix`. Additionally, `qr_solve` ran full `O(m n^2)` Householder before checking `m == b.shape[0]` and read `a.shape` after calling `qr_householder(a)` (Anti-Pattern 3 CoW).
- **RED Failure Output:**
  ```
  LZ_13-1=FAIL
  ```
- **Fix Summary:** Validate matrix/vector rank and dimensions (`m > 0, n > 0, m >= n, m == b.shape[0]`) first in `qr_solve`, check `!is_finite_f64(norm_inf(a)) -> #singularMatrix` before factorization, and hoist `m`/`n` before calling `qr_householder(a)`.
- **GREEN Verification:**
  - Command: `PATH=/tmp/v091_stage/bin:$PATH zedc build --no-cache -O3 tests/helium_ldc/lz_13_rtg_tests.zed -o /tmp/lz13_final_O3 && ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 /tmp/lz13_final_O3`
  - Output: `LZ_13-1=PASS`

---

### `LZ_13-2` — `svd_jacobi_sweep` underflows `bp*bp` / `bq*bq` on mixed extreme-scale columns
- **Severity:** `P1`
- **Location:** `src/linalg/eigen.zed:203-224`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** Although `svd_tall` scales the full matrix by `norm_inf(A)`, matrices with mixed column scales (e.g., `diag(1.0, 1e-180 * [[1, 1], [0, 1]])` or `[[1.0, 1e-180], [0.0, 1e-180]]`) still have columns with norms `< 1e-154`. `svd_jacobi_sweep` accumulated unscaled `bp * bp`, `bq * bq`, and `bp * bq`, which underflowed to `0.0`, producing `denom == 0.0` and skipping all Jacobi rotations on those columns — yielding singular values wrong by >60% and non-orthogonal `U` (`||U^T U - I||_inf ~ 0.71`).
- **RED Failure Output:**
  ```
  LZ_13-2=FAIL
  ```
- **Fix Summary:** Scale each candidate column pair `(p, q)` by per-column infinity norms `sp`, `sq` before forming dot products `app`, `aqq`, `apq` (so all scaled entries lie in `[-1.0, 1.0]`), and compute `tau` / `t` using the bounded ratio `min(sp, sq) / max(sp, sq)` with overflow-safe fallback `t = (ratio * apq) / num` when `|tau| > EIGEN_TOL[#tauOverflow]`.
- **GREEN Verification:**
  - Output: `LZ_13-2=PASS` (`orth < 1e-10`, relative error on `1.618e-180` and `0.618e-180` `< 1e-10`).

---

### `LZ_13-3` — `svd_jacobi` returns severely non-orthogonal `U` on rank-deficient matrices with tiny roundoff residuals
- **Severity:** `P1`
- **Location:** `src/linalg/eigen.zed:286-306`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** In `svd_tall`, `svd_complete_column` was only invoked when `ss_scaled[col] == 0.0`. On rank-deficient matrices where Jacobi rotations leave `~1e-16` floating-point roundoff residuals in nullspace columns (e.g., `3x3` rank-1 `[[0.1, 0.3, 0.7], [0.2, 0.6, 1.4], [0.3, 0.9, 2.1]]`), normalizing those noise columns (`sb[:, c] / sig`) amplified roundoff aligned with earlier columns into `U`, violating orthogonality with `||U^T U - I||_inf >= 0.1`.
- **RED Failure Output:**
  ```
  LZ_13-3=FAIL
  (diagnostic probe: svd_r1_orth_lt_1e-1=FAIL)
  ```
- **Fix Summary:** Added `svd_orthonormalize_column` in `src/linalg/eigen.zed`: for `col > 0` with positive finite singular value, if `max_{k < col} |u[:, k] · u[:, col]| > EIGEN_TOL[#jacobiConv]`, run two Modified Gram-Schmidt passes against `u[:, 0..col-1]`; re-normalize if residual norm `> 1e-6`, otherwise clear and delegate to `svd_complete_column`. Already-orthogonal tiny-scale columns (such as `diag(1.0, 1e-200)`) pass the `max_dot <= 1e-12` fast check untouched.
- **GREEN Verification:**
  - Output: `LZ_13-3=PASS` (`||U^T U - I||_inf < 1e-9`, `||V^T V - I||_inf < 1e-9`, `||U diag(S) Vt - A||_inf < 1e-12`).

---

### `LZ_13-4` — `lu_det`, `lu_solve`, `lu_inv`, and `cholesky_solve` overflow/underflow on extreme-scale (`1e308`, mixed `1e-200`/`1e308`, subnormal `2^-1074`) well-conditioned matrices + Anti-Pattern 3 CoW clones
- **Severity:** `P1`
- **Location:** `src/linalg/linalg.zed:225-433`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. Unscaled LU elimination overflowed on well-conditioned `1e308 * [[1, 1], [1, -1]]` (`u[1,1] = -Inf`), causing `lu_solve`/`lu_inv` to falsely return `#singularMatrix` and `lu_det` to falsely return `0.0` (because `norm_inf(a) == 1e308` is finite!).
  2. On mixed column/row scale matrices (`[[1e-200, 1e308], [1e-200, -1e308]]`, finite exact `det = -2e108`), unscaled elimination overflowed and `lu_det` returned `0.0`.
  3. On deep-subnormal well-conditioned matrices (`2^-1074 * [[3, 1], [1, 3]]`, `b = 2^-1074 * [2, 1]`, exact `x = [0.625, 0.125]`), unscaled `lu_solve` and `cholesky_solve` lost 50+ bits of precision (returning `[0.667, 0.0]` instead of `[0.625, 0.125]`).
  4. `lu_inv`, `lu_det`, and `cholesky_inv` read `a.shape` *after* calling `lu_factor(a)` / `cholesky_factor(a)` (Anti-Pattern 3), keeping `a.data` at `RC == 2` and forcing an unnecessary `O(N^2)` CoW clone (`arr_set=1 (32768B)` at `N=64` in `lu_inv`).
- **RED Failure Output:**
  ```
  LZ_13-4=FAIL
  (CoW probe: lu_inv N=32 -> arr_set=1 (8192B); lu_inv N=64 -> arr_set=1 (32768B))
  ```
- **Fix Summary:**
  - Added bit-exact uniform power-of-2 scaling (`lu_factor_scaled`, `cholesky_factor_scaled` using even exponent `e2` so `sqrt(2^e2) = 2^(e2/2)` is exact) when `|scale_exp| > 100`, keeping `lu_solve`, `lu_inv`, `cholesky_solve`, and `cholesky_inv` in normal `[1, 4)` arithmetic without rescaling `U` or `L` prematurely.
  - Added bit-exact power-of-2 row + column equilibration in `lu_det` (choosing row-first vs col-first by `min_r < min_c`) accumulating exponents into `eq_exp`.
  - Replaced `tol = relative_tol * scale` in triangular solves with underflow-free `is_singular_pivot(diag, scale, rel_tol)`.
  - Hoisted `n` from `lu.perm.len` / `l_mat.shape` so `a` is moved uniquely into factorizations.
- **GREEN Verification:**
  - Output: `LZ_13-4=PASS` (exact `-Inf`, `-2e108`, `[0.5, 0.5]`, `0.5e-308 * [[1,1],[1,-1]]`, and `[0.625, 0.125]` at `2^-1074`).

---

### `LZ_13-5` — `lu_solve` and `cholesky_solve` check singularity/SPD before dimension compatibility
- **Severity:** `P1`
- **Location:** `src/linalg/linalg.zed:275-281, 396-409`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** Both `lu_solve(a, b)` and `cholesky_solve(a, b)` ran full `O(N^3)` factorization on `a` before checking `get_int(a.shape, 0) == get_int(b.shape, 0)`, returning wrong error atoms (`#singularMatrix` / `#notPositiveDefinite` instead of `#shapeMismatch`) whenever a `2x2` singular/non-SPD matrix was paired with a length-3 RHS vector.
- **RED Failure Output:**
  ```
  LZ_13-5=FAIL
  ```
- **Fix Summary:** Validate `!is_square_2d(a) || b.shape.len != TENSOR_RANK[#vec] || get_int(a.shape, 0) != get_int(b.shape, 0) -> #shapeMismatch` up front before factoring.
- **GREEN Verification:**
  - Output: `LZ_13-5=PASS`

---

### `LZ_13-6` — `is_symmetric_flat` accepts `NaN`/`±Inf` on the diagonal and `NaN`/negative tolerances
- **Severity:** `P1`
- **Location:** `src/linalg/core.zed:87-99`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** The inner loop guarded checks with `if j > i`, skipping `j == i` so `[NaN, 0, 0, 1]` and `[Inf, 0, 0, 1]` were reported symmetric. It also compared `d > tol`, which evaluates to `false` when `tol` is `NaN`, accepting arbitrary asymmetric matrices.
- **RED Failure Output:**
  ```
  LZ_13-6=FAIL
  ```
- **Fix Summary:** Reject `!is_finite_f64(tol) || tol < 0.0` immediately; check `is_finite_f64` on diagonal `j == i` entries; use `!(d <= tol)` for off-diagonal comparisons.
- **GREEN Verification:**
  - Output: `LZ_13-6=PASS`

---

### `LZ_13-7` — `tensor_tanh` suffers severe catastrophic cancellation (`~4.5e7` ULPs) on `[1e-8, 0.5)`
- **Severity:** `P2`
- **Location:** `src/linalg/ops.zed:133-143`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** `tensor_tanh` switched directly from `x` (`|x| < 1e-8`) to `(1.0 - exp(-2x)) / (1.0 + exp(-2x))`. For `1e-8 <= |x| < 0.5`, subtracting `exp(-2x) ≈ 1` from `1.0` cancels up to 26 significand bits (~8 decimal digits / `4.5e7` ULPs at `1e-8`, `4.5e6` ULPs at `1e-7`).
- **RED Failure Output:**
  ```
  LZ_13-7=FAIL
  ```
- **Fix Summary:** Retain `TANH_SMALL_X = 1.0e-8` fast path and evaluate a 7-level Lambert continued fraction on `TANH_SMALL_X <= |x| < 0.5`, achieving `<= 1.0 ULP` accuracy across the entire `f64` domain while preserving `-0.0`, `±Inf -> ±1.0`, and `NaN -> NaN`.
- **GREEN Verification:**
  - Output: `LZ_13-7=PASS`

---

### `LZ_13-8` — Stride safety & canonical-stride hygiene in `tensor_index_offset`, `tensor_slice`, `broadcast_bin`, and `tensor_map`
- **Severity:** `P2`
- **Location:** `src/linalg/core.zed:244-259, 369-384`; `src/linalg/ops.zed:54, 112`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `tensor_index_offset` did not verify `t.strides.len == t.shape.len` or that the computed physical offset satisfies `0 <= off < t.data.len`.
  2. `tensor_slice` always multiplied `old_stride * step`, overflowing `i64` into a BigInt (poisoning the runtime BigInt fast-path latch) when `step == INT64_MAX` and `old_stride > 1` even when `new_len <= 1` (where the axis stride is never multiplied by a non-zero index).
  3. `broadcast_bin` and `tensor_map` copied stale non-canonical unit-axis strides (e.g. `[99, 1]` on shape `[1, 3]`) onto freshly allocated contiguous buffers instead of `contiguous_strides(shape)`.
- **RED Failure Output:**
  ```
  LZ_13-8=FAIL
  ```
- **Fix Summary:** Enforce `t.strides.len == t.shape.len` and `0 <= res.off < t.data.len` in `tensor_index_offset`; keep `old_stride` in `tensor_slice` when `new_len <= 1`; emit `contiguous_strides(...)` on freshly allocated contiguous buffers in `broadcast_bin` and `tensor_map`.
- **GREEN Verification:**
  - Output: `LZ_13-8=PASS`

---

### `LZ_13-9` — `O(N^2)` full-row CoW clones (`O(N^3)` bytes copied) in `structured.zed::la_ebelow` & `la_aug`
- **Severity:** `P1`
- **Location:** `src/linalg/structured.zed:152-168`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** In `la_ebelow`, `c = la_r(m, r)` borrowed row `r` while `m` still held `m[r]`, leaving `c` at `RC == 2`. Passing `c` to `la_axpy` forced a full-row CoW clone on every `(k, r)` elimination step (`N*(N-1)/2` clones: `496` clones / `254 KB` for `inv` at `N=32`; `2,016` clones / `2.06 MB` at `N=64`). Additionally, `la_aug` called `.push`/`.concat` directly on borrowed input rows (`arr_push=64 (32768B)` at `N=64`).
- **RED Failure Output:**
  ```
  === st_solve (N=32) ===
  COW Profile: arr_set=496 (130944B) arr_push=32 (8192B) box=0 (0B) box_take_shared=0
  === st_inv (N=32) ===
  COW Profile: arr_set=496 (253952B) arr_push=0 (0B) box=0 (0B) box_take_shared=0
  === st_solve_64 ===
  COW Profile: arr_set=2016 (1048320B) arr_push=64 (32768B) box=0 (0B) box_take_shared=0
  === st_inv_64 ===
  COW Profile: arr_set=2016 (2064384B) arr_push=0 (0B) box=0 (0B) box_take_shared=0
  (full lz_13_rtg_tests at N=16 RED: COW Profile: arr_set=261 (47504B) arr_push=20 (2112B))
  ```
- **Fix Summary:** Detach row `r` from `m` (`m_det = m.set(r, [])`) before calling `la_axpy(c, ...)` so Perceus `RC == 1` holds and row updates execute 100% in place, and construct augmented rows directly via comprehensions in `la_aug`.
- **GREEN Verification:**
  - Command: `ZED_PROFILE_COW=1 ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 /tmp/lz13_final_O3` (with `N=32` `st.solve` + `st.inv` in `LZ_13-9`):
  - Output: `LZ_13-9=PASS`, `COW Profile: arr_set=10 (160B) arr_push=0 (0B)` — **zero** row CoW clones from `st.solve` and `st.inv` (down from `992` clones / `393,088B` at `N=32`)!

---

### `LZ_13-10` — `structured.matmul` on `(UpperTriangular, UpperTriangular)` and `(LowerTriangular, LowerTriangular)` accepts non-square `b` and reads `b`'s inactive triangle
- **Severity:** `P1`
- **Location:** `src/linalg/structured.zed:366-378`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** Both overloads delegated to `matmul(a, b.rows)`, which validated only that `a` was square and treated `b.rows` as dense — returning non-square `UpperTriangular`/`LowerTriangular` wrappers and corrupting both active and inactive entries when `b.rows` had non-zero data in its inactive triangle.
- **RED Failure Output:**
  ```
  LZ_13-10=FAIL
  ```
- **Fix Summary:** Validate `la_sq(a.rows) && la_sq(b.rows) && a.rows.len == b.rows.len` and sum strictly over active indices (`k in i..=j` for upper, `k in j..=i` for lower), writing exact `0.0` in the inactive triangle.
- **GREEN Verification:**
  - Output: `LZ_13-10=PASS`

---

### `LZ_13-11` — `structured.zed` Gaussian elimination & determinant bugs (`la_piv` NaN, `±Inf` pivot, unscaled `solve`/`inv`/`cholesky`, and `det` tolerance/overflow)
- **Severity:** `P1`
- **Location:** `src/linalg/structured.zed:143-188, 208-246, 386-411, 437-446, 489-497`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `la_piv` ignored `NaN` (`v > bv` is `false` for `NaN`), and `la_gauss` did not reject `±Inf` pivots.
  2. `la_sol1`, `la_invc`, and `cholesky` performed unscaled arithmetic, causing `solve(1e308 * [[1, 1], [1, -1]], [1e308, 0])` to return `[NaN, NaN]` and deep-subnormal `2^-1074 * [[3, 1], [1, 3]]` solves to lose ~50 bits.
  3. `det(a: [[f64]])` used `TOL[#piv] * s` instead of `0.0` (falsely returning `0.0` for `diag(1, 1e-16)`) and accumulated `d * pv` directly without scaling or equilibration (returning `+Inf` for `diag(1e200, 1e200, 1e-200, 1e-200)` and failing on `1e308 * [[1, 1], [1, -1]]`).
  4. `det(Diagonal)`, `det(UpperTriangular)`, and `det(LowerTriangular)` also multiplied diagonals directly, overflowing/underflowing on balanced extreme scales.
- **RED Failure Output:**
  ```
  LZ_13-11=FAIL
  ```
- **Fix Summary:** Propagate `NaN` in `la_piv`; reject non-finite pivots in `la_gauss` and track `(mantissa, exponent)` via `frexp_pos`; add uniform power-of-2 scaling in `la_sol1`, `la_invc`, and `la_chol_scaled` (used by `cholesky`, `solve(Spd, ...)`, `inv(Spd)`); add power-of-2 row+col equilibration with `tol = 0.0` in `det([[f64]])` and overflow/underflow-safe `la_det_prod` for `Diagonal`/`UpperTriangular`/`LowerTriangular`.
- **GREEN Verification:**
  - Output: `LZ_13-11=PASS`

---

### `LZ_13-12` — `structured.zed` `solve`/`inv` on `UpperTriangular`, `LowerTriangular`, and `Banded` read inactive off-triangle / out-of-band entries
- **Severity:** `P1`
- **Location:** `src/linalg/structured.zed:208-246, 429-431, 448-452, 469-485`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `la_sol1` and `la_invc` computed `s = la_nm(a)` over the entire matrix even for `#lower` and `#upper` solves/inverses, falsely returning `#singularMatrix` whenever the inactive triangle contained huge or `NaN` values.
  2. `solve(a: Banded, b)` passed raw `a.rows` directly to `la_sol1` without masking entries outside `(lower_bw, upper_bw)`, allowing out-of-band garbage or `NaN` to corrupt elimination and tolerance scaling.
- **RED Failure Output:**
  ```
  LZ_13-12=FAIL
  ```
- **Fix Summary:** Added `la_tri_scale(a, lower)` to compute active-triangle infinity norm (propagating active `NaN`/`Inf` while ignoring inactive entries) for `#lower`/`#upper` in `la_sol1` and `la_invc`, and added `la_mask_band(a.rows, a.lower_bw, a.upper_bw)` in `solve(Banded, b)`.
- **GREEN Verification:**
  - Output: `LZ_13-12=PASS`

---

### `LZ_13-13` — `matmul_flat` returns empty `[]` instead of `m * n` zeros when `k == 0`
- **Severity:** `P2`
- **Location:** `src/linalg/contract.zed:47-63`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** Loop condition `while m > 0 && k > 0 && n > 0 && idx < mn` rejected `k == 0`, returning `[]` instead of `m * n` zeros (inconsistent with `gemv_flat(a, x, m, 0)` which returns `m` zeros).
- **RED Failure Output:**
  ```
  LZ_13-13=FAIL
  ```
- **Fix Summary:** Changed loop condition to `while m > 0 && k >= 0 && n > 0 && idx < mn`.
- **GREEN Verification:**
  - Output: `LZ_13-13=PASS`

---

### `LZ_13-14` — Existing test suites `src/tensor/linalg_test.zed` and `src/tensor/tests/linalg_qr_eigen_extra_tests.zed` fail `zedc check`/`zedc test` with `E_UNIT_MISMATCH`
- **Severity:** `P1`
- **Location:** `src/tensor/linalg_test.zed:208-211, 268`; `src/tensor/tests/linalg_qr_eigen_extra_tests.zed:215-224`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** Physical-unit-annotated `f64` values (`with units("m")`, `"J"`, `"m/s"`) were passed directly into plain `f64` `close(...)` calls without explicit `without units(...)` stripping, violating strict dimensional-unit checking in `zedc 0.9.1`.
- **RED Failure Output:**
  ```
  check error: [src.tensor.linalg_test::test_norms_units_and_negative_controls] E_UNIT_MISMATCH: call arg drops unit `m` into plain `f64`
  check error: [src.tensor.tests.linalg_qr_eigen_extra_tests::test_eigen_and_svd_edge_paths] E_UNIT_MISMATCH: call arg drops unit `m/s` into plain `f64`
  ```
- **Fix Summary:** Added explicit `without units("m")`, `without units("J")`, and `without units("m/s")` conversions at the `close(...)` assertions, matching the convention already used at `src/tensor/tests/linalg_qr_eigen_extra_tests.zed:284-292`.
- **GREEN Verification:**
  - Commands & Outputs:
    - `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test --no-cache src/tensor/linalg_test.zed` -> `ok: 6/6 tests passed`
    - `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test --no-cache src/tensor/tests/linalg_qr_eigen_extra_tests.zed` -> `ok: 6/6 tests passed`

---

## 4. Out-of-Scope & Compiler/Runtime Observations (Not Edited)

1. **`src/lib_wasi.zed` (out of scope):** Imports `src.linalg.{contract,core,eigen,linalg,ops,qr}` (lines 125–130) but omits `src.linalg.structured`, whereas `src/lib.zed:135` imports `src.linalg.structured` (which is 100% pure `PortCaps = []` and WASI-safe).
2. **`zedc 0.9.1` compiler — `--no-cache` 1-second mtime/zfc cache staleness quirk:** When a `.zed` source file is edited and recompiled within the same wall-clock second via `zedc build --no-cache` or `zedc run --no-cache`, `zedc` occasionally reused a stale pre-edit cached unit until the file's mtime advanced (`sleep 1; touch <file>`). Also, passing `--build-dir <new_dir>` together with `--no-cache` still resolved cached artifacts from the directory-local `build/` folder rather than bypassing them.
3. **`zedc 0.9.1` compiler — `#divByZero` static check on unannotated float loop-struct field extraction:** Inside `src/linalg/eigen.zed::svd_jacobi_sweep`, extracting `f64` fields from a multi-field loop result (`scales = loop r { initial .sp = 0.0; ... }; sp = scales.sp;`) without an explicit `: f64` annotation triggered `E_UNHANDLED_FAILURE: unhandled #divByZero in / in svd_jacobi_sweep: divisor sp is not proven non-zero` on float `/` even inside `if sp > 0.0 && ...`, whereas annotating `sp: f64 = scales.sp;` resolved it immediately.

---

## Worker `lz_14` — `src/proto/`, `src/compress/`

### Libzed Full-Stack Audit Report — Worker `lz_14`

- **Repository / Worktree:** `/home/luke/Work/libzed-helium-audit` (branch `helium/libzed-audit-20270102`, base `1e4c19e`)
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **Assigned Scope (READ & EDIT):** `src/proto/`, `src/compress/`
- **New RTG Regression Suite:** `tests/helium_ldc/lz_14_rtg_tests.zed`
- **Audit Focus:** Phases 5.1 & 9.1(2) — Wire-format & RFC compliance (LZ4 Block/Frame, RFC 8878 Zstandard, Protobuf varint/packed framing, RFC 8259 JSON & JSON-RPC 2.0 `Content-Length`/NDJSON), fail-closed bounds & anti-bomb decompression guards, integer/offset overflow hygiene, and Perceus `RC == 1` in-place mutation (`ZED_PROFILE_COW=1`).

---

## 1. Files Read Line-by-Line (`21 / 21` in Assigned Scope)

### `src/compress/` (10 / 10 files)
1. `src/compress/ring_xxh32.zed` (213 lines)
2. `src/compress/lz4_frame.zed` (481 lines)
3. `src/compress/zstd_tables.zed` (264 lines)
4. `src/compress/zstd_block.zed` (629 lines)
5. `src/compress/README.md` (214 lines)
6. `src/compress/tests/ring_lz4_cover_tests.zed` (222 lines)
7. `src/compress/tests/zstd_cover_tests.zed` (403 lines)
8. `src/compress/tests/zstd_fcs_rtg_tests.zed` (19 lines)
9. `src/compress/tests/zstd_lit_len_4k_rtg_test.zed` (26 lines)
10. `src/compress/tests/zstd_multi_seq_rtg_test.zed` (32 lines)

### `src/proto/` (11 / 11 files)
11. `src/proto/protobuf.zed` (497 lines)
12. `src/proto/protobuf_rev.zed` (157 lines)
13. `src/proto/json_rpc.zed` (181 lines)
14. `src/proto/json_rpc/framing.zed` (260 lines)
15. `src/proto/json_rpc/json_parser.zed` (413 lines)
16. `src/proto/parity_driver.zed` (156 lines)
17. `src/proto/proto_audit_test.zed` (244 lines)
18. `src/proto/protobuf_wolaz_buffa_test.zed` (277 lines)
19. `src/proto/README.md` (215 lines)
20. `src/proto/tests/json_rpc_coverage_tests.zed` (250 lines)
21. `src/proto/tests/protobuf_coverage_tests.zed` (200 lines)

### Additional Dependency & Integration Modules Inspected (Read-Only)
- `src/core/bytes_util.zed`
- `src/core/ds/arrays.zed`
- `src/codec/crc.zed`
- `src/codec/base/rev_writer.zed`
- `src/text/text.zed`
- `tests/compress_codec_test.zed`

---

## 2. Executive Summary & Confirmed Counts

| Severity | Confirmed | Fixed | Deferred |
|---|---:|---:|---:|
| **P0** | 0 | 0 | 0 |
| **P1** | 14 | 14 | 0 |
| **P2** | 2 | 2 | 0 |
| **P3** | 0 | 0 | 0 |
| **Total** | **16** | **16** | **0** |

- **Modified files (strictly in scope, 10 files):**
  - `src/compress/ring_xxh32.zed`
  - `src/compress/lz4_frame.zed`
  - `src/compress/zstd_tables.zed`
  - `src/compress/zstd_block.zed`
  - `src/compress/tests/ring_lz4_cover_tests.zed`
  - `src/proto/protobuf.zed`
  - `src/proto/json_rpc/framing.zed`
  - `src/proto/json_rpc/json_parser.zed`
  - `src/proto/parity_driver.zed`
  - `src/proto/tests/json_rpc_coverage_tests.zed`
- **New RTG test file:** `tests/helium_ldc/lz_14_rtg_tests.zed` (607 lines, 17 `@test` functions covering `LZ_14-1`..`LZ_14-16` + positive-control oracles).
- **Overall Verification:**
  - `zedc check --no-cache src/lib.zed` -> `ok` (`functions=5519`)
  - `zedc check --no-cache src/lib_wasi.zed` -> `ok` (`functions=5093`)
  - `zedc check --no-cache` on all `19 / 19` `.zed` files in `src/proto/` and `src/compress/` + `tests/helium_ldc/lz_14_rtg_tests.zed` -> **ALL OK**
  - All `src/compress/` & `tests/compress_codec_test.zed` suites (`11/11` `@test`s + `2/2` standalone RTG runners) -> **PASS** under `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`
  - All `src/proto/` suites (`15/15` `@test`s + `2/2` differential parity drivers `-O0` vs `-O3`: `parity_driver=87/87`, `protobuf_wolaz_buffa_test=103/103`) -> **PASS**
  - `tests/helium_ldc/lz_14_rtg_tests.zed` (`17/17` `@test`s, `LZ_14-1`..`LZ_14-16` + `ORACLES`) -> **PASS** at `-O0`, `-O1`, `-O2`, `-O3` under `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`
  - `ZED_PROFILE_COW=1` across `lz_14_rtg_tests`: dropped from **`arr_set=467,786 (116,814,386,688 B = 116.81 GB)`**, `box=468,331 (15,003,488 B)` -> **`0 B` CoW clones in production across all 8 codec modules** (`15/17` `@test`s in `lz_14_rtg_tests` and `100%` of `tests/compress_codec_test.zed`, `json_rpc_coverage_tests.zed`, `protobuf_coverage_tests.zed`, `proto_audit_test.zed`, `protobuf_wolaz_buffa_test.zed` print `arr_set=0 (0B) arr_push=0 (0B) box=0 (0B) box_take_shared=0`)
  - Valgrind (`valgrind --leak-check=full --error-exitcode=1`) on `-O3` `lz_14_rtg_tests`: `in use at exit: 0 bytes in 0 blocks`, `ERROR SUMMARY: 0 errors from 0 contexts`.

---

## 3. Detailed Findings (`LZ_14-1` – `LZ_14-16`)

### `LZ_14-1` — `src/proto/tests/json_rpc_coverage_tests.zed` fails `zedc check`/`zedc test` with `E_MAIN_NOT_CALLABLE`
- **Severity:** `P1`
- **Location:** `src/proto/parity_driver.zed:150-156`; `src/proto/tests/json_rpc_coverage_tests.zed:235-248`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** `test_proto_parity_driver` called `parity_driver.main()` directly, which `zedc 0.9.1` rejects with `E_MAIN_NOT_CALLABLE` because `main` is a reserved program entry point.
- **Fix Summary:** Extracted `parity_run() -> int` in `src/proto/parity_driver.zed`, delegated `main() -> int = parity_run()`, and updated `src/proto/tests/json_rpc_coverage_tests.zed` to call `parity_driver.parity_run()`.
- **GREEN Verification:**
  - `zedc test --no-cache src/proto/tests/json_rpc_coverage_tests.zed` -> `ok: 4/4 tests passed`
  - `LZ_14-1=PASS`

---

### `LZ_14-2` — `lz4_decode_frame` skips `Content Size` (`FLG` bit 3) without validating `C.Size <= max_out` or `out.len == C.Size`
- **Severity:** `P1`
- **Location:** `src/compress/lz4_frame.zed:346-367, 463-478`; `src/compress/tests/ring_lz4_cover_tests.zed:170-173`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** When `FLG` bit 3 (`C.Size`) was set, `lz4_decode_frame` advanced `hdr_end` by 8 bytes to include `Content Size` in the header checksum, but never decoded or verified the 64-bit `C.Size` value. Forged `C.Size = 100_000_000` with `max_out = 64` or mismatched `C.Size = 99` on a 4-byte payload succeeded silently (the existing fixture in `ring_lz4_cover_tests.zed:172` even had `C.Size = 0` for a 4-byte payload).
- **Fix Summary:** Decode the 8-byte little-endian `csize` when `has_csize` is set, reject `csize > max_out` immediately before block decoding with `#outputOverflow`, and require `st.out.len == csize` (`#corruptBlock` on mismatch). Updated the fixture in `ring_lz4_cover_tests.zed:172` to declare accurate `C.Size = 4`.
- **GREEN Verification:** `LZ_14-2=PASS`, `ring_lz4_cover_tests`: `3/3 passed`.

---

### `LZ_14-3` — `lz4_decode_frame` accepts reserved `BD` block-size IDs `0..3` and ignores `BD`-declared `Block MaxSize`
- **Severity:** `P1`
- **Location:** `src/compress/lz4_frame.zed:57-73, 315-355, 412-454`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** `lz4_decode_frame` only checked reserved bits `0x8F` in `BD`, accepting reserved `Block MaxSize` IDs `0..3` (`0x00`, `0x10`, `0x20`, `0x30`), and never enforced the `BD`-declared per-block ceiling (`64 KiB`, `256 KiB`, `1 MiB`, `4 MiB`) on either raw block sizes or decompressed block output. A tiny compressed block under `BD = 0x40` (`64 KiB`) could expand to `70,000` bytes without error when `max_out = 131072`.
- **Fix Summary:** Reject `bd_id < 4` with `#badHeader`, map `bd_id in 4..=7` via `lz4_bd_max_block` to `64 KiB..=4 MiB`, reject `bsz > blk_max` with `#corruptBlock`, and bound `lz4_decompress_block_stream` by `min(rem_out, blk_max)` mapping `blk_max` breach to `#corruptBlock`.
- **GREEN Verification:** `LZ_14-3=PASS`.

---

### `LZ_14-4` — `lz4_decode_frame` ignores `FLG` bit 5 (`B.Indep`), allowing cross-block back-references in independent frames
- **Severity:** `P1`
- **Location:** `src/compress/lz4_frame.zed:57, 332, 417-445`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** `decode_frame_blocks` threaded a single persistent `RingBuf` across all blocks regardless of `FLG` bit 5 (`B.Indep`). Independent-block frames (`B.Indep = 1`, e.g. `FLG = 0x60`) silently permitted block `k+1` to copy bytes from block `k`'s history, violating the LZ4 Frame Format specification.
- **Fix Summary:** Extract `b_indep = bitAnd(flg, 32) != 0`; when `b_indep` is true, reset `pos = 0, filled = 0` on the ring buffer before each block (and skip updating ring history on uncompressed independent blocks), while preserving cross-block history when `b_indep == false`.
- **GREEN Verification:** `LZ_14-4=PASS`.

---

### `LZ_14-5` — LZ4 fails to reject truncated last sequence with non-zero match nibble, negative `max_out`, and trailing frame bytes
- **Severity:** `P1`
- **Location:** `src/compress/lz4_frame.zed:187-232, 323-325, 471-479`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `lz4_decompress_block_stream` terminated with `#ok` whenever `p2 == n` even if the token's low match-length nibble was non-zero (missing 2-byte offset and match bytes).
  2. `max_out < 0` silently succeeded on empty blocks/frames instead of failing closed with `#outputOverflow`.
  3. `decode_frame_blocks` ignored trailing garbage bytes after `EndMark` (and optional content checksum).
- **Fix Summary:** Check `bitAnd(tok, 15) != 0 -> #truncated` when `p2 == n`; reject `max_out < 0 -> #outputOverflow` in both `lz4_decompress_block_stream` and `lz4_decode_frame`; require exact frame consumption (`st.pos == frame.len`, or `st.pos + 4 == frame.len` with content checksum), failing closed with `#corruptBlock` on trailing bytes.
- **GREEN Verification:** `LZ_14-5=PASS`.

---

### `LZ_14-6` — `zstd_decode_frame` ignores `Window_Descriptor` & caps ring at `64 KiB`; `zstd_encode_frame` emitted `16 KiB` window
- **Severity:** `P1`
- **Location:** `src/compress/zstd_tables.zed:11-16, 57`; `src/compress/zstd_block.zed:230-260, 446-515, 575-605`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `zstd_decode_frame` ignored `Window_Descriptor`, accepting forged multi-terabyte descriptors (`0xFF` -> `~3.75 TiB`), failing to enforce `Block_Maximum_Size = min(Window_Size, 128 KiB)` and `offset <= Window_Size` on small or non-power-of-2 windows (e.g. `wd = 0x01` -> `1152 B`).
  2. `zstd_decode_frame` clamped the ring buffer to `64 KiB` (`#defaultRingCap`), rejecting valid offsets `> 65536` in valid `128 KiB` windows (`wd = 0x38`).
  3. `zstd_encode_frame` hardcoded `#frameWinDesc -> 32` (`16 KiB`), which became invalid for encoded blocks `> 16 KiB` once `Window_Descriptor` was enforced.
- **Fix Summary:** Parse RFC 8878 §3.1.1.1.2 `Window_Descriptor`, reject `win_sz > 128 MiB` (`#maxWindowSize`) with `#badHeader`, enforce `blk_max = min(win_sz, 128 KiB)` and `off <= max_off` (`win_sz`) in `decode_block_bounded` / `exec_sequence`, raise `#maxRingCap` to `1 MiB` (`1048576`), and update `#frameWinDesc` to `56` (`0x38 = 128 KiB`).
- **GREEN Verification:** `LZ_14-6=PASS`.

---

### `LZ_14-7` — Zstd `Compressed_Block` (`btype = 2`) omits RFC 8878 `128 KiB` `Block_Maximum_Size` cap on decompressed output
- **Severity:** `P1`
- **Location:** `src/compress/zstd_block.zed:495-520`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** `zstd_decode_block_stream` checked `bsz <= 131072` only on the *compressed* payload size, then passed `max_out` directly to `decode_literals_section` and `decode_sequences_section`. A 5-byte `RLE_Literals` bomb (`regen = 200000`) or 12-byte RLE-sequences bomb (`5000 * 34 = 170000`) bypassed RFC 8878 §3.1.1.2 `Block_Maximum_Size = 128 KiB` whenever `max_out > 131072`.
- **Fix Summary:** Cap both literals and sequence execution by `eff_cap = min(max_out, blk_max)` in `decode_block_bounded`, mapping `#outputOverflow` to `#corruptBlock` when `blk_max < max_out`.
- **GREEN Verification:** `LZ_14-7=PASS`.

---

### `LZ_14-8` — Zstd omits checks for unconsumed sequence bits, trailing `n_seq == 0` bytes, negative `pos`/`max_out`, and trailing frame bytes
- **Severity:** `P1`
- **Location:** `src/compress/zstd_block.zed:359, 405, 452-455, 554-556, 616-625`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `run_rle_sequences` did not verify `st.br.bit_pos == 0` after decoding all `n_seq` sequences, accepting corrupt streams with leftover unconsumed bits.
  2. `decode_sequences_section` did not verify `p1 == end` when `n_seq == 0`, ignoring trailing garbage inside compressed blocks.
  3. Negative `pos < 0` or `max_out < 0` were not rejected up front (`get_u8` defaulted negative indices to `0`).
  4. `zstd_decode_frame` ignored trailing garbage bytes after the last block (and optional checksum).
- **Fix Summary:** Enforce `st.br.bit_pos == 0`, `p1 == end` for `n_seq == 0`, `max_out < 0 -> #outputOverflow`, `pos < 0 -> #truncated`, and exact frame end (`st.pos == frame.len` / `st.pos + 4 == frame.len`) failing closed with `#corruptBlock`.
- **GREEN Verification:** `LZ_14-8=PASS`.

---

### `LZ_14-9` — `zstd_encode_compressed_block` corrupts `>= 128` sequence counts and omits `of_c` / literal-length / payload bounds
- **Severity:** `P1`
- **Location:** `src/compress/zstd_tables.zed:52`; `src/compress/zstd_block.zed:106-176`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** `zstd_encode_compressed_block` emitted `lit_hdr.push(seqs.len)` as a single byte even when `seqs.len >= 128` (silently corrupting the RFC 8878 §3.1.1.3.2.1 2-byte/3-byte `Number_of_Sequences` encoding), did not reject `of_c > 30`, and did not guard `lits.len > 131072` (`> 2^20` wrapped) or `payload.len > 131072`.
- **Fix Summary:** Implement exact RFC 8878 1-byte (`< 128`), 2-byte (`128..32511`), and 3-byte (`32512..98047`) sequence-count encoding, and fail closed with a reserved block header (`#blkReserved`) when `lits.len > 131072`, `seqs.len > 98047`, `of_c > 30`, or `payload.len > 131072`.
- **GREEN Verification:** `LZ_14-9=PASS`.

---

### `LZ_14-10` — `zstd_resolve_repeat_offset` and `copy_match_ring` fail to reject invalid non-positive offsets / negative lengths
- **Severity:** `P2`
- **Location:** `src/compress/zstd_tables.zed:248-262`; `src/compress/ring_xxh32.zed:136-154`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:**
  1. `zstd_resolve_repeat_offset` fell into the `else` (`offset_val == 3`) branch when `offset_val <= 0` and treated `lit_len < 0` identically to `lit_len == 0`.
  2. `copy_match_ring` only checked `dist` inside the `while k < ml` loop, silently succeeding on `dist <= 0` or `dist > ring.filled` whenever `ml <= 0`.
- **Fix Summary:** Guard `offset_val <= 0 || lit_len < 0 -> #badOffset` in `zstd_resolve_repeat_offset` and `dist <= 0 || dist > ring.filled || ml < 0 -> #badOffset` up front in `copy_match_ring`.
- **GREEN Verification:** `LZ_14-10=PASS`.

---

### `LZ_14-11` — `pb_scan_field_span(..., packed: true)` silently accepts truncated and overflowing packed varints
- **Severity:** `P1`
- **Location:** `src/proto/protobuf.zed:236-267, 367-382`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** `pb_scan_field_span` called the branchless unchecked helper `pb_count_packed_varints`, which only counted bytes with MSB `0`. Truncated packed payloads (`[0x80, 0x80]`, `[0x05, 0x80]`) and overflowing 10+/11-byte varints returned `#ok` with bogus element counts instead of failing closed.
- **Fix Summary:** Added `local pb_count_packed_varints_checked` validating exact varint termination (`<= 10` bytes, 10th byte `<= 1`, no trailing continuation run) and wired `pb_scan_field_span` to propagate `#protoTruncated` and `#protoVarintOverflow`.
- **GREEN Verification:** `LZ_14-11=PASS`.

---

### `LZ_14-12` — `pb_sum_packed_varints_fused` reads past `end_off` into adjacent Protobuf fields
- **Severity:** `P1`
- **Location:** `src/proto/protobuf.zed:116-168, 291-303`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** On 3+-byte varints, `pb_sum_packed_varints_fused` delegated to `pb_decode_varint(buf, p)` bounded only by `buf.len` rather than `end_off`, and checked `vi.next_off > end_off` only *after* decoding succeeded. When a packed slice ended with truncated continuation bytes (`[0x80, 0x80]`) followed by adjacent bytes in `buf`, `pb_decode_varint` read past `end_off` and could misreport `#protoVarintOverflow` instead of `#protoTruncated`.
- **Fix Summary:** Factored `local pb_decode_varint_bounded(buf, off, end_off)` clamping `n = min(end_off, buf.len)` and delegated both `pb_decode_varint` and `pb_sum_packed_varints_fused` to it.
- **GREEN Verification:** `LZ_14-12=PASS`.

---

### `LZ_14-13` — `rpc_parse_headers` lacks bounds checks on `sep < 0 || sep > raw.len`
- **Severity:** `P2`
- **Location:** `src/proto/json_rpc/framing.zed:181-184`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** Direct callers passing `sep < 0` or `sep > raw.len` caused `rpc_parse_headers` to scan `O(sep)` out-of-bounds sentinel zeros (via `jr_get`) instead of failing closed in `O(1)`.
- **Fix Summary:** Added `if sep < 0 || sep > raw.len { #malformedHeader }` entry guard.
- **GREEN Verification:** `LZ_14-13=PASS`.

---

### `LZ_14-14` — Catastrophic `O(N * cap)` Perceus CoW Clone Blowup (`116.81 GB` cloned!) across `RingBuf`, `lz4_frame`, `zstd_block`, and `zstd_tables`
- **Severity:** `P1`
- **Location:** `src/compress/ring_xxh32.zed:104-112`; `src/compress/lz4_frame.zed:142-155, 187-285, 371-465`; `src/compress/zstd_tables.zed:204-205`; `src/compress/zstd_block.zed:230-265, 284-370, 405-415, 459-495, 588-615`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** Four compounding Perceus `RC == 2` CoW anti-patterns completely defeated the documented `RC == 1` in-place `RingBuf` design:
  1. `ring_push` called `r.buf.set(...) else #outOfBounds -> @sentinel r.buf` *before* reading `r.mask`, `r.filled`, and `r.pos`, keeping `r` alive across `.set` and cloning the entire `64 KiB`–`1 MiB` ring buffer on **every single byte pushed**!
  2. `zstd_block.zed` kept `state_in` / `st` / `st.zst` alive across `copy_literals_ring` and `ring_push` (via `state_in with { ring = ... }` and post-call `st.rep1/2/3` reads), and `lz4_frame.zed` / `zstd_block.zed` extracted both `.out` and `.ring` from `RingCopyOut` without destructuring.
  3. The 4 streaming decoder loops (`lz4_decompress_block_stream`, `decode_frame_blocks`, `run_rle_sequences`, `zstd_decode_frame`) did not overwrite `.out'` / `.ring'` / `.zst'` on `.err'` exit branches, forcing Perceus to retain the buffers at `RC == 2` on every sequence/block iteration.
  4. `lz4_compress_block` used `.ht.set(h, .ip) else #outOfBounds -> @sentinel .ht` and read `st.anchor` after `st.out`; `rev_write_bits_core` read `st.cur`/`st.nb` inside `st.out.push(...)`.
- **RED Failure Output (`ZED_PROFILE_COW=1` on `lz_14_rtg_tests` before fix):**
  ```
  COW Profile: arr_set=467786 (116814386688B) arr_push=86 (1363368B) box=468331 (15003488B) box_take_shared=3
  (test_lz14_3: arr_set=70001 (36.70 GB); test_lz14_6: arr_set=92004 (78.68 GB); test_lz14_14 4KB round-trip: arr_set=4096 (268.4 MB))
  ```
- **Fix Summary:**
  - Destructure `RingBuf`, `RingCopyOut`, and `ZstdState` via `match` before mutating inner arrays/rings, and use bounds-guarded `if idx >= 0 && idx < buf.len then buf.set(...) else buf` (matching `set_int_raw`).
  - Assign zero-allocation `empty_ring()` / `empty_zstd_state()` and `[]` on error-exit paths in all 4 decoder loops so Perceus proves unique ownership (`RC == 1`) on every iteration.
  - Hoist scalar fields (`fin_anchor`, `tail_b`) before moving `.out` in `lz4_compress_block` and `rev_write_bits_core`.
- **GREEN Verification (`ZED_PROFILE_COW=1` after fix):**
  - `tests/compress_codec_test.zed` (`4/4` tests): **`arr_set=0 (0B) arr_push=0 (0B) box=0 (0B)`** on all 4 tests!
  - `tests/helium_ldc/lz_14_rtg_tests.zed`: dropped from **`116,814,386,688 B` (`116.81 GB`)** to **`0 B` across 16/17 `@test`s** (`test_lz14_8` has `1 (512B)` only because the test itself reuses `st0` across 4 negative calls), and `box=0 (0B)` on all 17/17 `@test`s!
  - `LZ_14-14=PASS` (also verifies 64-bit unsigned max `0xFFFFFFFFFFFFFFFF` `C.Size` and Zstd 8-byte `FCS` never wrap negative and fail closed with `#outputOverflow`).

---

### `LZ_14-15` — `O(D^2)` stack CoW clones and per-token `JpState` box clones in `src/proto/json_rpc/json_parser.zed`
- **Severity:** `P1`
- **Location:** `src/proto/json_rpc/json_parser.zed:254-370`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** `jp_step_val`, `jp_step_obj_member`, and `jp_step_after` mutated `st.stack` via `st.stack.push(...)` / `jr_pop(st.stack)` while keeping `st` alive for `st with { ... }` record updates — pinning `st.stack` at `RC == 2` and forcing `O(D^2)` stack clones plus a `JpState` box clone on every token. Worse, `[` unconditionally executed `ns = st.stack.push(1)` *before* checking for an immediate closing `]`, forcing a stack clone on every empty `[]` inside a nested document.
- **RED Failure Output (`ZED_PROFILE_COW=1` before fix):**
  ```
  test_lz14_15 (D=256): COW Profile: arr_set=0 (0B) arr_push=65 (10504B) box=519 (33216B) box_take_shared=0
  json_rpc_coverage_tests: COW Profile: arr_set=0 (0B) arr_push=2 (16B) box=47 (3008B) box_take_shared=0
  ```
- **Fix Summary:** Destructure `match st { JpState(...) -> ... }` before `stack.push` / `jr_pop(stack)` in all three step functions, construct `JpState(...)` directly instead of `st with { ... }`, and check `bs[p2] == ']'` for empty `[]` *before* touching `stack`.
- **GREEN Verification (`ZED_PROFILE_COW=1` after fix):**
  ```
  test_lz14_15 (D=256): COW Profile: arr_set=0 (0B) arr_push=0 (0B) box=0 (0B) box_take_shared=0
  json_rpc_coverage_tests (4/4): COW Profile: arr_set=0 (0B) arr_push=0 (0B) box=0 (0B) box_take_shared=0
  LZ_14-15=PASS
  ```

---

### `LZ_14-16` — Forged small `C.Size` (LZ4) and `Frame_Content_Size` (Zstd) decompression-bomb amplification
- **Severity:** `P1`
- **Location:** `src/compress/lz4_frame.zed:382-455`; `src/compress/zstd_block.zed:577-612`
- **Classification:** `CONFIRMED` (Fixed)
- **Root Cause:** When a frame declared a tiny `C.Size` (LZ4) or `Frame_Content_Size` (Zstd) `<= max_out` (e.g., `4` bytes while caller passed `max_out = 262144` or `10 MiB`), both decoders only checked `st.out.len != declared_size` *after* all blocks finished. A small crafted stream containing oversized uncompressed/RLE/compressed blocks forced full allocation and decompression up to `max_out` before failing — and if truncated after an oversized block, even returned `#truncated` instead of `#corruptBlock`.
- **RED Failure Output:**
  ```
  LZ_14-16=FAIL
  (test_lz14_16 COW before fix: arr_set=170006 (87043072B) — decompressed all 170,006 bytes despite C.Size=4 / FCS=4!)
  ```
- **Fix Summary:** Enforce `eff_max = min(max_out, csize)` (LZ4) and `eff_max = min(max_out, fcs_val)` (Zstd) inside the streaming block loop, failing closed immediately with `#corruptBlock` the instant any block attempts to emit beyond the declared content size (preserving `#outputOverflow` when `csize > max_out` / `fcs_val > max_out` is caught up front).
- **GREEN Verification:**
  - `LZ_14-16=PASS` (`arr_set=0 (0B)`, rejected before expanding past byte 4!).

---

## 4. Verification Summary & Commands

```bash
export PATH=/tmp/v091_stage/bin:$PATH
export ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1

### 1. Whole-library checks
zedc check --no-cache src/lib.zed          # ok: functions=5519
zedc check --no-cache src/lib_wasi.zed     # ok: functions=5093

### 2. All existing package & integration tests
zedc test --no-cache src/compress/tests/ring_lz4_cover_tests.zed      # ok: 3/3
zedc test --no-cache src/compress/tests/zstd_cover_tests.zed          # ok: 3/3
zedc test --no-cache src/compress/tests/zstd_fcs_rtg_tests.zed        # ok: 1/1
zedc run  --no-cache src/compress/tests/zstd_lit_len_4k_rtg_test.zed  # exit 0
zedc run  --no-cache src/compress/tests/zstd_multi_seq_rtg_test.zed   # exit 0
zedc test --no-cache tests/compress_codec_test.zed                    # ok: 4/4 (all 4 tests: 0B CoW)
zedc test --no-cache src/proto/tests/json_rpc_coverage_tests.zed      # ok: 4/4 (all 4 tests: 0B CoW)
zedc test --no-cache src/proto/tests/protobuf_coverage_tests.zed      # ok: 3/3 (all 3 tests: 0B CoW)
zedc test --no-cache src/proto/proto_audit_test.zed                   # ok: 4/4 (all 4 tests: 0B CoW)
zedc test --no-cache src/proto/protobuf_wolaz_buffa_test.zed          # ok: 4/4 (all 4 tests: 0B CoW)

### 3. Differential parity (-O0 vs -O3)
### parity_driver: O0=87 (1111 mod 256), O3=87
### protobuf_wolaz_buffa_test: O0=103, O3=103

### 4. New RTG suite across -O0, -O1, -O2, -O3 + Valgrind
zedc test --no-cache tests/helium_ldc/lz_14_rtg_tests.zed             # ok: 17/17
for opt in -O0 -O1 -O2 -O3; do
  zedc build --no-cache $opt tests/helium_ldc/lz_14_rtg_tests.zed -o /tmp/lz14_final_${opt#-}
  /tmp/lz14_final_${opt#-}                                            # LZ_14-1..16 + ORACLES = PASS
done
valgrind --leak-check=full --error-exitcode=1 /tmp/lz14_final_O3      # 0 bytes in 0 blocks, 0 errors
```

---

## 5. Non-Edited Scope Notes

- `src/compress/zstd_block.zed` intentionally uses XXH32 for its frame content checksum (explicitly documented in `src/compress/README.md` and asserted across `zstd_cover_tests.zed` and `tests/compress_codec_test.zed`), and supports Raw/RLE literals and RLE-mode sequences; these documented public contracts were preserved.
- `src/proto/protobuf.zed` (`pb_count_packed_varints`) and `src/proto/protobuf_rev.zed` (`pb_rev_finish`, `pb_rev_varint_fast`, etc.) were verified clean with `0 B` CoW clones and exact 64-bit / BigInt boundary behavior.

---

## Worker `lz_15` — `src/geom/`, `zed.manifest`, `tests/`

### Libzed Full-Stack Audit Report — Worker `lz_15`

- **Scope:** `src/geom/`, `zed.manifest`, `tests/`
- **New RTG Test Suite:** `tests/helium_ldc/lz_15_rtg_tests.zed`
- **Repository / Branch / Base HEAD:** `/home/luke/Work/libzed-helium-audit`, `helium/libzed-audit-20270102`, `1e4c19e`
- **Compiler:** `/tmp/v091_stage/bin/zedc` (`zedc 0.9.1 (host-only static x86_64-linux)`)
- **Protocol:** `language-debugging-checklist` (Phases 0.4, 2.4, 4.6, 9.4, 11.1; equal-rigor stdlib certification — Rule 0.11)

---

## 1. Exact Files Read

**`69 / 69` tracked files in assigned scope read 100% line-by-line** (plus cross-referenced read-only callees in `src/core/ieee754_bits.zed`, `src/core/parity_driver.zed`, `src/crypto/tls13_record_fsm.zed`, `src/crypto/tls13_x509_verify.zed`, `src/lib.zed`, `src/lib_wasi.zed`, `src/net/{http2_hpack,tls_stream,websocket}.zed`, `src/random/os_entropy.zed`, `src/sys/arch/spec.zed`, `src/sys/fs.zed`, `src/sys/pmu.zed`, `src/sys/pmu/scaling.zed`, `src/sys/proc.zed`, `src/sys/proc_rt.zed`, `src/sys/signal_deadline/signal_port.zed`, `src/sys/timer.zed`, `src/text/log.zed`):

- **`src/geom/` (`6 / 6`):** `README.md`, `bvh_rtree_math.zed`, `bvh_rtree.zed`, `gjk_convex_hull.zed`, `tests/geom_bvh_tests.zed`, `tests/geom_gjk_tests.zed`
- **`zed.manifest` (`1 / 1`):** `zed.manifest`
- **`tests/` (`62 / 62` tracked files):** `algo_bench_pmu.zed`, `algo_bench_pmu_tests.zed`, `all_test.zed`, `bench_drivers.zed`, `codec_archive_bench.zed`, `codec_archive_test.zed`, `codec_archive_test/cases.zed`, `codec_audit_parity.zed`, `codec_audit_test.zed`, `collections_bench_pmu.zed`, `collections_cover_tests.zed`, `collections_keyed_graph_backlinks_bench.zed`, `collections_parity_driver.zed`, `compress_codec_test.zed`, `const_stack/bench_pmu.zed`, `const_stack/const_stack_test.zed`, `const_stack/parity_driver.zed`, `const_stack_extra_tests.zed`, `core_bench_pmu.zed`, `core_drivers_tests.zed`, `crypto_ct_test.zed`, `cyclic_arena_ffi_test.zed`, `ds_math_test.zed`, `eop_bench.zed`, `eop_test.zed`, `eop_test/cases.zed`, `geom_spatial_test.zed`, `hardening_bench.zed`, `hardening_test.zed`, `io_sys_live.zed`, `io_sys_test.zed`, `math_edge_branches_tests.zed`, `math_parity_driver.zed`, `net_http2_quic_test.zed`, `parsing_regex_test.zed`, `pmu_test.zed`, `pre_v001_audit_test.zed`, `pushdown_bench.zed`, `pushdown_test.zed`, `pushdown_test/cases.zed`, `qsbr_epoch_test.zed`, `robin_hood_handle_test.zed`, `sys_arch_audit_test.zed`, `sys_arch_bench.zed`, `sys_arch_test.zed`, `sys_arch_test/cases_io.zed`, `sys_arch_test/cases_isa.zed`, `sys_arch_test/cases_os.zed`, `sys_eventloop_audit_bench.zed`, `sys_eventloop_audit_test.zed`, `text_diag_test.zed`, `tls13_test.zed`, `vfs_bench.zed`, `vfs_test.zed`, `vfs_test/cases.zed`, `w290_tls13_rfc8446_rtg_tests.zed`, `w291_sys_proc_pmu_rtg_tests.zed`, `w292_net_entropy_rtg_tests.zed`, `w318_sys_timer_fs_rtg_tests.zed`, `w319_net_transport_rtg_tests.zed`, `w320_sys_arch_rtg_tests.zed`, `wave4_audit_test.zed`

---

## 2. Summary Counts

| Severity | Confirmed | Fixed (In-Scope) | Deferred (Blocked Out-of-Scope) |
|---|---:|---:|---:|
| **P0** | 4 | 4 | 0 |
| **P1** | 10 | 9 | 1 (`LZ_15-13d`: `tests/core_drivers_tests.zed`, blocked on out-of-scope `src/core/parity_driver.zed`) |
| **P2** | 1 | 1 | 0 |
| **P3** | 0 | 0 | 0 |
| **Total (in-scope)** | **15** | **14** | **1** |

- **Out-of-scope sibling package findings reported:** 5 (`OOS-1`..`OOS-5`)
- **Compiler/runtime (`zedc 0.9.1`) observations reported:** 2 (`COMP-1`..`COMP-2`)
- **False positives investigated and ruled out:** 1 (`FP-1`: `rtree_insert` suspected `O(N^2)` CoW storm; empirically verified `4096 -> 8192` is `1.9x` = `O(n log n)`, though `rt_put` / `rtree_insert` hoisting still reduced `512 -> 4096` from `14.6x` to `11.5x`).

---

## 3. Confirmed In-Scope Findings

### `LZ_15-1` — P0 — `CONFIRMED` & `FIXED`
- **Location:** `src/geom/bvh_rtree_math.zed:28-33, 64-94`; `src/geom/bvh_rtree.zed:94-111, 181-245`
- **Root Cause:**
  1. `geom_ray_slab` / `ray_aabb_hit` never validated `ray` (`geom_ray_ok`) or box bounds (`geom_ax_ok`): inverted AABBs (`x0 > x1`), `NaN`-bound AABBs, `EBOX = (+Inf..-Inf)`, zero-direction rays `(0,0,0)`, and `NaN`-origin rays all returned false positive hits (`>= 0.0`).
  2. **Exponential infinite loop / OOM crash:** Because `gbn` returns sentinel `BvhNode(bounds: EBOX, left: -1, right: -1, count: 0)` and `ray_aabb_hit(ray, EBOX, t_max) == 0.0 >= 0.0`, passing a BVH with out-of-bounds `root` (e.g., `nodes.len > 0, root: -1`) or corrupted child index to `bvh_query_ray` or `bvh_closest_ray_hit` pushed `-1, -1` onto `.stk` endlessly (`O(2^k)` stack explosion -> hang/OOM).
  3. `geom_mn(a, b)` / `geom_mx(a, b)` used `if a < b then a else b`, silently swallowing `NaN` when the first operand is `NaN` (`geom_mn(NaN, 1.0) == 1.0`, making `aabb_union` asymmetric and erasing `NaN` bounds).
  4. `aabb_intersects` and `aabb_contains_box` returned `true` on invalid inverted AABBs and `aabb_contains_box(valid, EBOX) == true`.
  5. `slab_lo` / `slab_hi` used finite `1.0e300` / `-1.0e300` sentinels instead of `±Inf`.
- **RED Failure Output (before fix):**
  - `timeout 6 zedc test tests/helium_ldc/lz_15_rtg_tests.zed` -> `RC=124` (hung in infinite loop on `bad_root_bvh`).
  - Individual checks:
    `FAIL: test "test_1a_ray_rej": test expression evaluated to false`
    `FAIL: test "test_1b_box_ops_and_nan_sym": test expression evaluated to false`
- **Fix Summary:**
  - Made `geom_mn` / `geom_mx` symmetrically `NaN`-propagating while preserving `±Inf` identity for `EBOX`.
  - Validated `geom_ray_ok` and `geom_ax_ok` fail-closed at entry to `geom_ray_slab`, and switched `slab_lo`/`slab_hi` miss sentinels to `+Inf`/`-Inf`.
  - Added `aabb_is_valid` guards to `aabb_intersects` and `aabb_contains_box`.
  - Added `geom_ray_ok`, root/child index bounds checks, and `steps < bvh.nodes.len` termination guards to `bvh_scan`, `bvh_query_ray`, and `bvh_closest_ray_hit`.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_15_rtg_tests.zed` -> `ok: 6/6 tests passed` (including `test_lz15_1_invalid_aabb_ray_and_nan_propagation`).

---

### `LZ_15-2` — P0 — `CONFIRMED` & `FIXED`
- **Location:** `src/geom/bvh_rtree.zed:248-262, 358-386`
- **Root Cause:**
  1. `bvh_validate_invariants` never checked `0 <= bvh.root < bvh.nodes.len`, never rejected negative `nd.count`, never validated internal `left`/`right` indices or leaf `start + count` / `pid` bounds (out-of-bounds reads returned `EBOX`, and old `aabb_contains_box(nd.bounds, EBOX)` returned `true`!), accepted inverted leaf primitive boxes numerically inside `nd.bounds`, and accepted cyclic BVHs (`left: 0, right: 0`).
  2. `rtree_validate_invariants` accepted `max_entries < 4`, accepted empty internal nodes (`child_boxes: []`), and hung in an infinite loop on cyclic `RTree` graphs (`child_ids: [0]` on node `0`). `rtree_query_aabb` also hung on cyclic `RTree`s.
- **RED Failure Output (before fix):**
  - `FAIL: test "test_2_validators_no_hang": test expression evaluated to false` (and `RC=124` timeout on cyclic `rtree_validate_invariants` / `bvh_query_aabb` / `rtree_query_aabb`).
- **Fix Summary:**
  - Hardened `bvh_validate_invariants` to verify `root` bounds, `nd.count >= 0`, leaf `start..start+count` and `prim_ids` bounds, internal `left`/`right` bounds (`left != right`), valid boxes, and `O(V)` visited-array DFS acyclicity/tree-uniqueness from `bvh.root`.
  - Hardened `rtree_validate_invariants` to require `max_entries >= 4`, `root == -1 && count == 0` when empty, non-empty reachable nodes, and `O(V)` visited-array cycle rejection; added `steps < rt.nodes.len` termination guard to `rtree_query_aabb`.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_15_rtg_tests.zed` -> `ok: 6/6 tests passed` (`test_lz15_2_bvh_and_rtree_invariant_validators_fail_closed`).

---

### `LZ_15-3` — P1 — `CONFIRMED` & `FIXED`
- **Location:** `src/geom/bvh_rtree.zed:113-151`
- **Root Cause:**
  1. `c_axis` computed `0.5 * (b.x0 + b.x1)`, overflowing to `±Inf` when `|x| > DBL_MAX / 2` (~`9e307`).
  2. `sah_axis` computed `span = span_hi - span_lo` (overflows to `+Inf` on `[-1e308, +1e308]`, causing `(c - span_lo) / span -> (+Inf)/(+Inf) = NaN` so all primitives collapse to bin 0) and `aabb_surface_area` (overflows to `+Inf` at `~1e154`, causing `cost = (+Inf)/(+Inf) = NaN`).
  3. Hardcoded `span <= 1.0e-12 || psa <= 1.0e-12` disabled SAH completely for small-scale scenes (`1e-15`) and 1D collinear boxes (`psa == 0`).
- **RED Failure Output (before fix):**
  - `FAIL: test "test_3a_sah_span": test expression evaluated to false`
  - `FAIL: test "test_3b_sah_hi": test expression evaluated to false`
  - `FAIL: test "test_3c_sah_tiny": test expression evaluated to false`
- **Fix Summary:**
  - Added overflow-safe `geom_mid`, `geom_half_span`, `geom_norm_ext`, and `geom_box_norm_measure` in `src/geom/bvh_rtree_math.zed`.
  - Updated `c_axis` and `sah_axis` to use overflow-safe midpoints, half-span binning, and scale-normalized surface-area (falling back to normalized half-perimeter for 1D boxes where `sa == 0`).
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_15_rtg_tests.zed` -> `ok: 6/6 tests passed` (`test_lz15_3_bvh_sah_extreme_and_degenerate_scales`).

---

### `LZ_15-4` — P1 — `CONFIRMED` & `FIXED`
- **Location:** `src/geom/bvh_rtree.zed:269-355`
- **Root Cause:**
  1. **Minimum-fill bug in `rt_put`:** Remaining unassigned entry count used `n - i`, failing to subtract already-placed seed indices `sd.s0` and `sd.s1` when `sd.s0 >= i` or `sd.s1 >= i`. With `max_e = 4, n = 5` and seeds at indices `3, 4`, `.l` took 4 entries and `.r` got only `1 < max_e div 2`.
  2. **Volume overflow to `NaN`:** When box extents exceeded `~5e102`, `aabb_volume` overflowed to `+Inf`, making quadratic seed waste `w = (+Inf) - (+Inf) - (+Inf) = NaN` and enlargement `el = er = NaN` (plus hardcoded `.ben = 1.0e300` in ChooseLeaf broke above `1e300`).
  3. **2D/flat zero-volume collapse:** When all boxes had `z0 == z1`, `aabb_volume == 0.0` for all pairs/unions, so `rt_put` always picked seeds `(0, 1)` and split purely by index parity while ChooseLeaf always picked slot `0`.
  4. Also hoisted `lid = nodes.len` before `nodes.push(...)` in `rt_put` and extracted `rt`'s fields before mutating `r_nodes` in `rtree_insert` to eliminate latent `RC = 2` CoW pressure.
- **RED Failure Output (before fix):**
  - `FAIL: test "test_4a_rtree_min_fill": test expression evaluated to false`
  - `FAIL: test "test_4b_rtree_huge_vol": test expression evaluated to false`
  - `FAIL: test "test_4c_rtree_flat2d_clustered": test expression evaluated to false`
- **Fix Summary:**
  - Corrected unassigned remaining count in `rt_put` to `rem = n - i - (if sd.s0 >= i then 1 else 0) - (if sd.s1 >= i then 1 else 0)`.
  - Replaced raw `aabb_volume` in `rt_put` and `rtree_insert` with scale-normalized `geom_box_norm_measure` selecting `3D volume -> 2D area -> 1D half-perimeter` based on enclosing bounds, with `+Inf` sentinels in ChooseLeaf.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_15_rtg_tests.zed` -> `ok: 6/6 tests passed` (`test_lz15_4_rtree_min_fill_and_overflow_safe_split`).

---

### `LZ_15-5` — P0 — `CONFIRMED` & `FIXED`
- **Location:** `src/geom/gjk_convex_hull.zed:66-67, 176-197`; `src/geom/bvh_rtree_math.zed`
- **Root Cause:**
  1. `orient2d_f64` (advertised in `src/geom/README.md:8` as "Shewchuk-style") was naive `(ax - ox) * (by - oy) - (ay - oy) * (bx - ox)`:
     - On valid finite `1e200`-scale points (e.g., 45°-rotated square), both products overflowed to `+Inf`, giving `(+Inf) - (+Inf) = NaN`; `chain_push` saw `NaN <= 0.0 == false` and returned a broken non-convex hull containing interior points.
     - On Shewchuk near-collinear inputs `(0,0), (134217729, 134217728), (268435459, 268435457)` (exact det = `+1.0`), naive `f64` rounded at `2^55` (`ULP = 8`) and returned `0.0`.
  2. `hull_2d_contains_point` never validated `is_fin(eps) && eps >= 0.0` or finiteness of `hull` vertices (`eps = +Inf` claimed every point in the plane was contained in a single-point hull).
- **RED Failure Output (before fix):**
  - `FAIL: test "test_5a_hull_big_diag": test expression evaluated to false`
  - `FAIL: test "test_5b_orient2d_shewchuk": test expression evaluated to false`
  - `FAIL: test "test_5c_contains_eps": test expression evaluated to false`
- **Fix Summary:**
  - Implemented zero-allocation adaptive-precision, overflow-safe `geom_orient2d_exact` (fast path with Shewchuk error bound `3.33e-16 * detsum`, Dekker/Veltkamp `TwoProd` + Knuth `TwoDiff` on cancellation, half-difference scaled exact path for extreme exponents so `±Inf` preserves exact sign with zero `NaN`s) and wired `orient2d_f64` to it.
  - Added `is_fin(eps) && eps >= 0.0` and hull-vertex finiteness guards in `hull_2d_contains_point`.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_15_rtg_tests.zed` -> `ok: 6/6 tests passed` (`test_lz15_5_convex_hull_2d_overflow_cancellation_and_contains`); `bench_o1_orient2d_pred` `1x -> 8x` verified `1.0x` (`O(1)` zero-allocation).

---

### `LZ_15-6` — P0 — `CONFIRMED` & `FIXED`
- **Location:** `src/geom/gjk_convex_hull.zed:220-417`
- **Root Cause:**
  1. `gjk_core` never normalized search direction `.dir` or cloud scale: unscaled cross products (`O(L^2)`/`O(L^3)`) dropped below hardcoded `1e-9`/`1e-18` on small-scale disjoint shapes (`[0, 1e-6]^3` vs `[0, 1e-6] x [1e-5, 1.1e-5] x [0, 1e-6]` and segment `[(±1e-4, 1e-4, 0)]` vs origin `(0,0,0)`), causing **false-positive collisions (`hit == true`)** on completely disjoint objects!
  2. `gjk_tri` omitted vertex-`a`'s Voronoi region and returned `dir = (0,0,0)` on collinear triangles, triggering false-positive hits.
  3. On large-scale clouds (`1e160`), `v3_dot` / `v3_cross` overflowed to `Inf`/`NaN`; on small-scale colliding clouds (`1e-5`), `make_epa_face` rejected all faces (`len ~ 1e-10 <= 1e-9`) and returned `depth = 0.0`.
  4. `inflate_simplex` only checked vertex deduplication (not affine independence / non-coplanarity), and `make_epa_face` flipped winding independently via `if d < 0.0`, breaking consistent outward winding & horizon cancellation when the origin lay on a face (`d == 0`).
- **RED Failure Output (before fix):**
  - `FAIL: test "test_6a_gjk_tiny_disjoint": test expression evaluated to false`
  - `FAIL: test "test_6b_gjk_seg_disjoint": test expression evaluated to false`
  - `FAIL: test "test_6c_epa_tiny": test expression evaluated to false`
  - `FAIL: test "test_6d_epa_big": test expression evaluated to false`
- **Fix Summary:**
  - Added overflow-safe common translation + uniform scale normalization (`normalize_clouds`) mapping both clouds into `[-1, 1]^3`, multiplying EPA `depth` back by `scale`.
  - Unit-normalized `.dir` on every GJK step with scale-invariant separation threshold `-1e-12` and duplicate-support termination guard.
  - Completed `gjk_line` and `gjk_tri` (handling vertex-`a` Voronoi region, collinear triangles, and exact on-segment / on-face containment).
  - Upgraded `inflate_simplex` with `extends_simplex` affine-dimension checks (plus triangle-normal inflation), oriented initial tetrahedron faces outward away from the opposite vertex (`make_epa_face_init`), and preserved horizon CCW winding during EPA expansion (`make_epa_face_keep`).
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_15_rtg_tests.zed src/geom/tests/geom_gjk_tests.zed tests/geom_spatial_test.zed` -> all passed; Valgrind on `geom_spatial_test` and `lz_15_rtg_tests`: `0 errors from 0 contexts`, `in use at exit: 0 bytes in 0 blocks`.

---

### `LZ_15-7` — P1 — `CONFIRMED` & `FIXED`
- **Location:** `zed.manifest:1-13`
- **Root Cause:**
  1. `grants` omitted **6** modules holding live OS/FFI capabilities: `src.random.os_entropy` (`PortCaps = [#random, #foreign]`), `src.sys.timer` (`@foreign("c", "s1_clock_now")` — confirmed by `zedc` emitting `E_PORT_CAP: ... calls 'os_monotonic_now_ns' requiring capability 'foreign'`), `src.sys.signal_deadline.signal_port` (imports `os_monotonic_now_ns`), `src.net.tls_stream` (`PortCaps = [#net, #foreign]`), `src.net.http2_hpack` (`PortCaps = [#net, #foreign]`), and `src.net.websocket` (`PortCaps = [#net, #foreign]`).
  2. `grants` omitted `foreign` on all FFI-using capability modules (`src.sys.{fs,proc,proc_rt,pmu}`, `src.net.{dns_live,socket,socket_rt,socket_unix}`).
  3. `compiler = "0.1.0";` was stale (shipped compiler is `zedc 0.9.1`).
  4. Header comment falsely claimed `src.random.*` and `src.sys.{..., signal_deadline, timer}` held zero ambient capabilities, while omitting pure `src.linalg.*`, `src.text.{line_index,unicode_case,unicode_case_table}`, and pure `src.net.*` codecs.
- **RED Evidence (before fix):**
  - `rg -n '^PortCaps\s*=' src/` and `rg -l '@foreign' src/` showed 15 live capability/FFI modules while `zed.manifest` granted only 9 (none with `foreign`).
  - `zedc` itself rejected a `PortCaps = []` caller of `src.sys.timer.os_monotonic_now_ns` with:
    `error: check error: E_PORT_CAP: unit 'tests.helium_ldc._tmp_scale' declares PortCaps = [] but calls 'os_monotonic_now_ns' requiring capability 'foreign'`
- **Fix Summary:**
  - Updated `zed.manifest` header comment accurately, updated `compiler = "0.9.1";`, and enumerated all 15 least-privilege capability/FFI module grants accurately.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH zedc check --deny-warnings src/lib.zed` -> `ok: functions=5498 structs=430 consts=3026 blocks=54537 insts=326433 cryptosafe=141 main=false`.

---

### `LZ_15-8` — P1 — `CONFIRMED` & `FIXED`
- **Location:** `tests/geom_spatial_test.zed:208-267`
- **Root Cause:**
  - **Anti-Shadow-Test Violation (Rule 0.4):** `test_geom_pmu_negative_controls` tested a test-local reimplementation `local eval_scaling_gate(...)` (which also omitted `#failZeroAlloc`, `#failBytesRegression`, `#failZeroWork`) instead of importing and executing production `src.sys.pmu.bench_eval_scaling`.
  - Additionally, exported scaling drivers only looped fixed 32-box / 5-point workloads rather than `O(n log n)` `bvh_build(n)`, `rtree_insert` (`n` items), and `convex_hull_2d(n)`.
- **RED Evidence:** Direct source inspection of `tests/geom_spatial_test.zed:208-235` (zero calls to `bench_eval_scaling`).
- **Fix Summary:**
  - Removed `local eval_scaling_gate`, imported `ScalingInput, bench_eval_scaling, bench_verdict_passed` from `src.sys.pmu`, verified all negative controls (`#failWorkRegression`, `#failUnexpectedAlloc`, `#failZeroAlloc`, `#failHeapLeak`) against production `bench_eval_scaling`, and added `bench_alloc_bvh_build`, `bench_alloc_rtree_insert`, and `bench_alloc_convex_hull_2d`.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/geom_spatial_test.zed` -> `ok: 6/6 tests passed`.

---

### `LZ_15-9` — P1 — `CONFIRMED` & `FIXED`
- **Location:** `tests/tls13_test.zed:201-498`
- **Root Cause:**
  1. Failed `zedc check` with `E_UNHANDLED_FAILURE` (missing `X509Error` arms in `test_handshake_fsm_and_downgrade_guards`).
  2. Used stale 16-byte keys (`tls_derive_traffic_keys(..., 16)`) for `tls_record_seal` / `tls_record_open` (which enforce 32-byte ChaCha20-Poly1305 keys) and passed fake 6-byte stub `[11, 0, 0, 2, 1, 2]` as `#certificate`.
  3. **Scaling test theater:** `test_1x_to_8x_record_scaling` fed hardcoded loop-iteration counts (`w1 = 2, w8 = 16`) with fake `small_bytes: 0, large_bytes: 0, #expectZero` into `bench_eval_scaling`, which would pass even if record crypto were exponential!
- **RED Failure Output (before fix):**
  `error: check error: [tests.tls13_test::test_handshake_fsm_and_downgrade_guards] E_UNHANDLED_FAILURE: unhandled failure atoms #badDer, #unsupportedAlg, #badCertSignature, #certExpired, #certNotYetValid, #hostnameMismatch, #badCertificate, #badCertVerify in return value (expected bool)`
- **Fix Summary:**
  - Updated record tests to derive 32-byte ChaCha20-Poly1305 keys (plus negative control asserting 16-byte key returns `#invalidKeyLen`).
  - Updated `test_handshake_fsm_and_downgrade_guards` with a real Ed25519 DER certificate, explicit trust anchor (`tls_fsm_with_trust_anchor`), real `CertificateVerify` signature, exhaustive `X509Error` handling, and fail-closed negative controls rejecting raw 6-byte stub and missing trust anchor.
  - Replaced fake iteration-count scaling theater with real `bench_alloc_tls13_record_roundtrip(n)` PMU driver plus explicit `bench_eval_scaling` negative controls (`#failWorkRegression`, `#failZeroAlloc`, `#failHeapLeak`).
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/tls13_test.zed` -> `ok: 5/5 tests passed`; `zedc run tests/tls13_test.zed` -> `EXIT=0`.

---

### `LZ_15-10` — P1 — `CONFIRMED` & `FIXED`
- **Location:** `tests/w290_tls13_rfc8446_rtg_tests.zed:113-395`
- **Root Cause:** `make_fsm_at_cert_stage` never attached a 32-byte Ed25519 trust anchor via `tls_fsm_with_trust_anchor`. After `src/crypto/tls13_x509_verify.zed:466` hardened certificate verification to fail closed (`#badCertificate`) when `trusted_issuer_pub.len != 32`, 3 of 5 tests failed.
- **RED Failure Output (before fix):**
  `FAIL: test "test_x509_generalized_and_wildcard": test expression evaluated to false`
  `FAIL: test "test_x509_positive_full_handshake": test expression evaluated to false`
  `FAIL: test "test_x509_negative_controls": test expression evaluated to false`
  (`zedc run tests/w290_tls13_rfc8446_rtg_tests.zed` -> `RC=1`)
- **Fix Summary:** Passed explicit `pub_k = ed25519_public_key(seed)` via `tls_fsm_with_trust_anchor`, and added an explicit negative control asserting an empty trust anchor fails closed with `#badCertificate`.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/w290_tls13_rfc8446_rtg_tests.zed` -> `ok: 5/5 tests passed`; `zedc run` -> `RC=0`.

---

### `LZ_15-11` — P1 — `CONFIRMED` & `FIXED`
- **Location:** `tests/sys_arch_test.zed:71`
- **Root Cause:** Stale assertion expected old 4-part `build_env_key` (`"x86_64-windows;O2;mc,threads,nodit;page=4096"`) instead of the hardened 16-field cache key emitted by `src/sys/arch/spec.zed:280-316`.
- **RED Failure Output (before fix):**
  `FAIL: test "test_target_specs": test expression evaluated to false`
- **Fix Summary:** Updated `test_target_specs` to assert the full 16-field `build_env_key` plus a negative control proving toggling `strip_debug` changes the cache key.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/sys_arch_test.zed` -> `ok: 9/9 tests passed`.

---

### `LZ_15-12` — P1 — `CONFIRMED` & `FIXED`
- **Location:** `tests/io_sys_test.zed:75, 385, 421-469`; `tests/io_sys_live.zed:66`
- **Root Cause:**
  1. Both `tests/io_sys_test.zed:385` and `tests/io_sys_live.zed:66` passed `"/bin/sh"` as `os_blocked_exe` to `os_proc_audit_allowlist`, assuming the old mock compiler sandbox denied `/bin/sh` with `#permissionDenied`. Under live POSIX `src.sys.proc_rt.rt_exec_proc`, `/bin/sh` is executable and exits `0`, so `aud.os_denied` evaluated to `false`!
  2. `tests/io_sys_test.zed:421-469` accepted `#ioError -> true` in `test_os_clock_read`, `test_os_log_clock_stamp`, and `test_os_log_write`, silently masking real OS I/O errors; line 75 also had a duplicate `EnvVar` import.
- **RED Failure Output (before fix):**
  - `zedc test tests/io_sys_test.zed` -> `FAIL: test "test_os_proc_exec_and_denial": test expression evaluated to false`
  - `zedc run tests/io_sys_live.zed` -> `EXIT=1` (both with and without scratch dir)
- **Fix Summary:** Passed `"/tmp"` (non-executable directory -> guaranteed OS `EACCES` -> `#permissionDenied` even under root) as `os_blocked_exe` while retaining `blocked = "/bin/sh"` for `ProcCap` allowlist denial; tightened `#ioError -> false` in clock/log tests; removed duplicate `EnvVar` import.
- **GREEN Verification:**
  `PATH=/tmp/v091_stage/bin:$PATH ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/io_sys_test.zed` -> `ok: 13/13 tests passed`; `zedc run tests/io_sys_live.zed` (with and without dir) -> `RUN_EXIT=0`.

---

### `LZ_15-13` — P1 — `CONFIRMED` (`3/4` FIXED, `1/4` DEFERRED OUT-OF-SCOPE)
- **Location:**
  - `tests/collections_cover_tests.zed:222, 276` & `tests/collections_parity_driver.zed:152` (`FIXED`)
  - `tests/const_stack_extra_tests.zed:6, 51, 300, 308` & `tests/const_stack/parity_driver.zed:145` (`FIXED`)
  - `tests/math_edge_branches_tests.zed:20, 131` & `tests/math_parity_driver.zed:171` (`FIXED`)
  - `tests/algo_bench_pmu_tests.zed:28` (`FIXED`)
  - `tests/core_drivers_tests.zed:17, 38-39` (`DEFERRED` — blocked on out-of-scope `src/core/parity_driver.zed`)
- **Root Cause:**
  1. Under `zedc 0.9.1`, calling `main()` directly from another module is rejected (`E_MAIN_NOT_CALLABLE: main cannot be called directly`), breaking 4 test suites.
  2. `tests/algo_bench_pmu_tests.zed:28` asserted vacuous `a >= 0 && b >= 0 && c >= 0` (always true because `scalar_contains_o1` returns `1` or `2`).
  3. `tests/core_drivers_tests.zed:39` asserted tautological `chk >= 0 && chk < 251` on `src/core/parity_driver.zed`'s `(... mod 251)` return value (cannot ever fail!).
- **RED Failure Output (before fix):**
  - `error: check error: [tests.collections_cover_tests] E_MAIN_NOT_CALLABLE: main cannot be called directly`
  - `error: check error: [tests.const_stack_extra_tests] E_MAIN_NOT_CALLABLE: main cannot be called directly`
  - `error: check error: [tests.math_edge_branches_tests] E_MAIN_NOT_CALLABLE: main cannot be called directly`
  - `error: check error: [tests.core_drivers_tests] E_MAIN_NOT_CALLABLE: main cannot be called directly`
- **Fix Summary:**
  - Exported `run_all() -> int` (with `main() -> int = run_all();`) in `tests/collections_parity_driver.zed`, `tests/const_stack/parity_driver.zed`, and `tests/math_parity_driver.zed`; updated callers (`collections_cover_tests.zed` + fixed stale `4 on pass` doc comment to `5 on pass`, `const_stack_extra_tests.zed`, `math_edge_branches_tests.zed`).
  - Tightened `tests/algo_bench_pmu_tests.zed:28` to exact `a == 3 && b == 3 && c == 2`.
  - Left `tests/core_drivers_tests.zed` deferred because `src/core/parity_driver.zed` is out of `lz_15` ownership (see `OOS-1`).
- **GREEN Verification:**
  - `zedc test tests/collections_cover_tests.zed` -> `ok: 5/5 tests passed`
  - `zedc test tests/const_stack_extra_tests.zed` -> `ok: 3/3 tests passed`
  - `zedc test tests/math_edge_branches_tests.zed` -> `ok: 1/1 tests passed`
  - `zedc test tests/algo_bench_pmu_tests.zed` -> `ok: 3/3 tests passed`

---

### `LZ_15-14` — P1 — `CONFIRMED` & `FIXED`
- **Location:** `tests/eop_test.zed:419`, `tests/pmu_test.zed:341`, `tests/sys_arch_audit_test.zed:151`, `tests/sys_arch_test.zed:292`
- **Root Cause:** All 4 standalone test suites declared `main() -> bool`, violating the executable entrypoint return contract (`int`, `()`, or `int | () | #atom`) and failing `zedc run` / `zedc build` at compile time. In addition, `tests/sys_arch_test.zed:292` omitted its 3 regression tests (`test_win_batch_program_injection_regression`, `test_scalars_to_utf16_non_scalar_regression`, `test_win_component_check_empty_and_ctrl_regression`) from `main()`.
- **RED Failure Output (before fix):**
  `error: check error: unsupported return type bool for executable entry main (expected int, (), or int | () | #atom)` (on all 4 files under `zedc run`).
- **Fix Summary:** Updated `main()` in all 4 files to return `int` (`0` on pass, `1` on fail) and wired all 3 regression tests into `tests/sys_arch_test.zed:main()`.
- **GREEN Verification:**
  `zedc run tests/eop_test.zed`, `zedc run tests/pmu_test.zed`, `zedc run tests/sys_arch_audit_test.zed`, `zedc run tests/sys_arch_test.zed` -> all `RUN_EXIT=0` under `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1`.

---

### `LZ_15-15` — P2 — `CONFIRMED` & `FIXED`
- **Location:** `tests/net_http2_quic_test.zed:2`
- **Root Cause:** Module header doc comment claimed `PortCaps = []` while importing `src.net.http2_hpack`, which declares `PortCaps = [#net, #foreign]`.
- **Fix Summary:** Updated header comment to `PortCaps = [#net, #foreign]`.
- **GREEN Verification:** `zedc check --deny-warnings tests/net_http2_quic_test.zed` + `zedc test tests/net_http2_quic_test.zed` -> `ok: 7/7 tests passed`.

---

## 4. False Positives Ruled Out

- **`FP-1` (`src/geom/bvh_rtree.zed` suspected `O(N^2)` CoW storm in `rtree_insert`):**
  Initial `512 -> 4096` measurement showed `14.6x` (above `9.5x`), raising suspicion of `O(N^2)` CoW cloning of `rt.nodes`. Controlled measurement at `4096 -> 8192` confirmed `1.9x` (`18.2 ms -> 35.5 ms`, `19,369 -> 40,692` nodes), proving genuine `O(n log n)` scaling (the `512 -> 4096` ratio was caused by L1/L2 warmup and height transition `3 -> 5`, and hoisting `lid = nodes.len` + field extraction still improved `512 -> 4096` from `14.6x` to `11.5x`).

---

## 5. Out-of-Scope Findings for Sibling Packages (Not Edited by `lz_15`)

1. **`OOS-1` (`src/core/parity_driver.zed:198` — P1):**
   Only exports `main() -> int` (all helpers are `local`), causing `tests/core_drivers_tests.zed:17, 38` to fail `zedc check` with `E_MAIN_NOT_CALLABLE`. Needs `run_all() -> int` exported (with `main() -> int = run_all();`), after which `tests/core_drivers_tests.zed` should call `run_all()` and assert the exact expected checksum (`191`) instead of the tautological `chk >= 0 && chk < 251`.
2. **`OOS-2` (`src/sys/timer.zed:1, 19-20` — P1):**
   Header doc comment falsely claims `PortCaps = []` and the file omits a `PortCaps = ...;` declaration statement while declaring `@foreign("c", "s1_clock_now")`. Calling `os_monotonic_now_ns()` from a `PortCaps = []` unit fails with `E_PORT_CAP: ... requiring capability 'foreign'`. Should declare `PortCaps = [#clock, #foreign];` (or split pure `InstantNs`/`Timer` math from live OS timer reads).
3. **`OOS-3` (`src/sys/signal_deadline/signal_port.zed:2, 11` — P1):**
   Header doc comment claims `PortCaps = []` and omits `PortCaps = ...;` while importing `src.sys.timer.{os_monotonic_now_ns}` (`#foreign`). Also imported by `src/lib_wasi.zed:255`, pulling `@foreign("c", "s1_clock_now")` into the WASI umbrella!
4. **`OOS-4` (`src/sys/pmu.zed:2`, `src/sys/proc.zed:1`, `src/sys/proc_rt.zed:1` — P2):**
   Header comments state `PortCaps = [pmu]` / `PortCaps = [proc, env]` without actual `PortCaps = [...];` statements and without `#foreign` despite `@foreign("c", ...)` FFI declarations in `src/sys/pmu.zed` and `src/sys/proc_rt.zed`.
5. **`OOS-5` (`src/net/README.md:13, 342, 345` — P2):**
   Still classifies `http2_hpack.zed` and `websocket.zed` as pure `PortCaps = []` even though both now declare `PortCaps = [#net, #foreign];` and import live `TcpStream` helpers from `src.net.tls_stream`.

---

## 6. Compiler / Runtime (`zedc 0.9.1`) Observations

1. **`COMP-1` (Intra-package `zed.manifest` grant enforcement gap in `zedc check`):**
   `zedc check` opens `zed.manifest` but does not reject ungranted intra-package capabilities (`src.random.os_entropy`, `src.sys.timer`, `src.net.{tls_stream,http2_hpack,websocket}` all passed `zedc check --deny-warnings` while completely absent from `zed.manifest` `grants`).
2. **`COMP-2` (`zedc proof --audit` bare-name collision across transitive imports):**
   Running `zedc proof --audit os_fs_read --file src/sys/fs.zed` or `--file src/random/os_entropy.zed` aborts with `error: ambiguous duplicate function 'identity' in proof audit target` (or `time_clock_plan` / `poll_fd_wait` / `missing callee unknown(c_munmap)`), preventing `zedc proof --audit` from auditing stdlib capability/FFI closures.

---

## 7. Final Verification Summary

| Check | Command | Result |
|---|---|---|
| Format check (21 edited/new `.zed` files) | `zedc fmt --check <files>` | `21/21 ok: formatted cleanly` |
| Full stdlib umbrella check | `zedc check --deny-warnings src/lib.zed` | `ok: functions=5498 structs=430 ... main=false` |
| New `lz_15` RTG suite | `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc test tests/helium_ldc/lz_15_rtg_tests.zed` | `ok: 6/6 tests passed` |
| All `src/geom/tests` + tracked `tests/` | `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc check --deny-warnings` + `zedc test` | `63/64 PASS` (only `core_drivers_tests.zed` blocked by OOS `src/core/parity_driver.zed`) |
| Standalone `zedc run` executables (15 runs) | `ZED_RT_STRICT=1 ZED_S1_VERIFY_LIVE_ZERO=1 zedc run <suite>` | `15/15 RUN_EXIT=0` |
| Valgrind `0/0` (`geom_spatial_test`) | `valgrind --leak-check=full --show-leak-kinds=all --errors-for-leak-kinds=all --error-exitcode=99 /tmp/lz15_geom_spatial` | `0 errors from 0 contexts`, `0 bytes in 0 blocks` |
| Valgrind `0/0` (`lz_15_rtg_tests`) | `valgrind --leak-check=full --show-leak-kinds=all --errors-for-leak-kinds=all --error-exitcode=99 /tmp/lz15_vg_rtg` | `0 errors from 0 contexts`, `0 bytes in 0 blocks`, `RC=0` |
| Scaling (`1x -> 8x`, pinned Core 0) | `taskset -c 0 zedc run` (`bvh_build`, `rtree_insert`, `convex_hull_2d`, `orient2d_f64`) | `O(1)` `orient2d_f64` `1.0x`; `convex_hull_2d` `9.8x`; `bvh_build` `11.6x`; `rtree_insert` `4096->8192` `1.9x` |
