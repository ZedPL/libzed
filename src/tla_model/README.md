# `libzed::tla_model` — Pure-Zed Explicit-State Bounded BFS Model Checker

`tla_model` (`src/tla_model/`) is a pure-Zed explicit-state bounded BFS model checker and
runtime-protocol verification suite with **zero ambient capabilities (`PortCaps = []`)**.
It combines a generic open-addressed visited-state BFS engine (`checker.zed`) with four
bit-packed Zed runtime concurrency/memory models (`pool_cancel.zed` and `heap_iter_drop.zed`)
and six negative ablation bug modes that prove every invariant fails closed with a minimal
shortest-path counterexample trace.

Key design invariants:

1. **Zero-allocation scalar state packing & invariants:** All protocol states pack bijectively
   into a single non-negative `int` key, and every invariant predicate (`pool_invariant`,
   `cancel_invariant`, `heap_invariant`, `drop_invariant`) is zero-allocation `O(1)`.
2. **Deterministic shortest-path counterexamples:** BFS frontier exploration guarantees that any
   invariant violation (`#invariantViolation`) or non-terminal sink (`#deadlock`) yields a
   shortest-path `CounterexampleTrace` reconstructed via in-place reversal.
3. **Explicit bound reporting:** Exceeding `max_states` or `max_depth` never silently claims
   exhaustiveness — `CheckReport.bound_hit` is set to `true`.

---

## 1. Quick Start — Model-Checking a Custom State Machine

Pass an initial packed state, `max_states`, `max_depth`, a transition generator
`int -> [Transition]`, and a safety predicate `int -> bool` to `check_invariant` (or a terminal
predicate to `check_deadlock_free`).

```zed
PortCaps = [];

import src.tla_model.checker.{
    Transition,
    check_deadlock_free,
    check_invariant,
};

counter_step(s: int) -> [Transition] {
    if s < 4 {
        [Transition(action_id: 1, next_state: s + 1)]
    } else {
        []
    }
}

counter_inv(s: int) -> bool = s >= 0 && s <= 4;
counter_terminal(s: int) -> bool = s == 4;

example_custom_model() -> bool {
    inv_ok = match check_invariant(0, 64, 16, counter_step, counter_inv) {
        #counterexample(_) -> false,
        rep -> !rep.bound_hit && rep.states_explored == 5,
    };
    dl_ok = match check_deadlock_free(0, 64, 16, counter_step, counter_terminal) {
        #counterexample(_) -> false,
        rep -> !rep.bound_hit && rep.states_explored == 5,
    };
    inv_ok && dl_ok
}
```

---

## 2. Verifying Built-In Runtime Protocols & Negative Ablations

`pool_cancel.zed` and `heap_iter_drop.zed` model four core Zed runtime protocols:

- **`heartbeat_pool`** — Chase-Lev work-stealing deque + heartbeat epoch promotion (`#bugSkipMemoryFence`, `#bugDoubleSteal`).
- **`cancel_group`** — structured cancel-token propagation, child join barrier, and zero-orphan winner selection (`#bugOrphanChild`).
- **`heap_atomic`** — Perceus atomic RC + wave-scoped QSBR epoch reclamation + `INACTIVE` parked reader safety (`#bugPrematureReclaim`, `#bugSkipInactiveFlag`).
- **`iter_drop`** — bounded-stack iterative retire queue over a 3-node binary tree (`#bugDoubleFreeDrop`).

```zed
PortCaps = [];

import src.tla_model.heap_iter_drop.{
    verify_heap_atomic,
    verify_iter_drop,
};
import src.tla_model.pool_cancel.{
    verify_cancel_group,
    verify_heartbeat_pool,
};

example_protocol_verification() -> bool {
    // Intact protocols must certify 100% of reachable states with bound_hit == false
    pool_ok = match verify_heartbeat_pool(#none) {
        #counterexample(_) -> false,
        rep -> !rep.bound_hit && rep.states_explored > 0,
    };
    cancel_ok = match verify_cancel_group(#none) {
        #counterexample(_) -> false,
        rep -> !rep.bound_hit,
    };
    heap_ok = match verify_heap_atomic(#none) {
        #counterexample(_) -> false,
        rep -> !rep.bound_hit,
    };
    drop_ok = match verify_iter_drop(#none) {
        #counterexample(_) -> false,
        rep -> !rep.bound_hit,
    };

    // Negative ablation bug must produce a shortest-path counterexample trace
    ablation_caught = match verify_heap_atomic(#bugPrematureReclaim) {
        #counterexample(tr) -> tr.violation_kind == #invariantViolation && tr.depth > 0,
        _ -> false,
    };

    pool_ok && cancel_ok && heap_ok && drop_ok && ablation_caught
}
```

---

## 3. Public API Reference

### Generic Bounded BFS Checker (`src/tla_model/checker.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `ViolationKind` | `#invariantViolation \| #deadlock` |
| `Transition` / `BfsNode` | `{ action_id: int, next_state: int }` / `{ state, parent_idx, action_id, depth: int }` |
| `CounterexampleStep` / `CounterexampleTrace` | `{ action_id, state }` / `{ violation_kind, violated_state, depth, steps }` |
| `CheckReport` | `{ states_explored: int, transitions_checked: int, max_depth_reached: int, bound_hit: bool }` |
| `VisitedTable` | Open-addressed hash table `{ keys: [int], node_ids: [int], mask: int, count: int }` |
| `visited_new(expected_states)` | Allocates an empty `VisitedTable` sized for at least `expected_states` entries |
| `visited_lookup(tab, key)` | Returns `node_id` for `key`, or `-1` if absent |
| `visited_insert(tab, key, node_id)` | Inserts `(key, node_id)` if absent, auto-resizing at 50% load factor |
| `visited_batch_insert_lookup(cnt)` | `O(n)` batch insert-and-lookup harness using unique-owned flat arrays |
| `reconstruct_trace(nodes, fail_idx, kind)` | Reconstructs shortest-path `CounterexampleTrace` via in-place reversal |
| `check_invariant(init_state, max_states, max_depth, step_fn, inv_fn)` | Bounded BFS safety check -> `CheckReport \| #counterexample(CounterexampleTrace)` |
| `check_deadlock_free(init_state, max_states, max_depth, step_fn, is_terminal_fn)` | Bounded BFS deadlock check -> `CheckReport \| #counterexample(CounterexampleTrace)` |

### `heartbeat_pool` & `cancel_group` Models (`src/tla_model/pool_cancel.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `PoolBug` | `#none \| #bugSkipMemoryFence \| #bugDoubleSteal \| #bugOrphanChild` |
| `PoolAct` | `#ownerPush \| #ownerPop \| #thiefBegin \| #thiefFinish \| #heartbeatPromote \| #child0Win \| #child1Win \| #parentCancel \| #child0Cancel \| #child1Cancel \| #parentJoin` |
| `PoolState` / `CancelState` | Unpacked Chase-Lev deque + epoch struct / structured cancel-group struct |
| `pool_pack(s)` / `pool_unpack(code)` / `pool_init()` | Bijective bit-packing, unpacking, and initial state for `heartbeat_pool` |
| `pool_invariant(code)` / `pool_is_terminal(code)` / `pool_step(code, bug)` | Zero-alloc task-conservation invariant, terminal predicate, and atomic step relation |
| `verify_heartbeat_pool(bug)` / `verify_heartbeat_pool_deadlock_free()` | Full safety & deadlock-freedom verification entrypoints for `heartbeat_pool` |
| `cancel_pack(s)` / `cancel_unpack(code)` / `cancel_init()` | Bijective bit-packing, unpacking, and initial state for `cancel_group` |
| `cancel_invariant(code)` / `cancel_is_terminal(code)` / `cancel_step(code, bug)` | Zero-alloc zero-orphan/winner invariant, terminal predicate, and step relation |
| `verify_cancel_group(bug)` / `verify_cancel_group_deadlock_free()` | Full safety & deadlock-freedom verification entrypoints for `cancel_group` |

### `heap_atomic` & `iter_drop` Models (`src/tla_model/heap_iter_drop.zed`)

| Type / Function | Signature / Purpose |
|---|---|
| `HeapBug` | `#none \| #bugPrematureReclaim \| #bugSkipInactiveFlag \| #bugDoubleFreeDrop` |
| `HeapAct` | `#atomicInc \| #atomicDec \| #uniqueReuse \| #readerEnter \| #readerDeref \| #readerPark \| #epochAdvance \| #qsbrReclaim \| #dropStart \| #dropStep` |
| `HeapState` / `DropState` | Unpacked Perceus atomic RC + QSBR state / 3-node iterative drop stack state |
| `heap_pack(s)` / `heap_unpack(code)` / `heap_init()` | Bijective bit-packing, unpacking, and initial state for `heap_atomic` |
| `heap_invariant(code)` / `heap_is_terminal(code)` / `heap_step(code, bug)` | Zero-alloc UAF/QSBR safety invariant, terminal predicate, and atomic step relation |
| `verify_heap_atomic(bug)` / `verify_heap_atomic_deadlock_free()` | Full safety & deadlock-freedom verification entrypoints for `heap_atomic` |
| `drop_pack(s)` / `drop_unpack(code)` / `drop_init()` | Bijective bit-packing, unpacking, and initial state for `iter_drop` |
| `drop_invariant(code)` / `drop_is_terminal(code)` / `drop_step(code, bug)` | Zero-alloc node-conservation/no-double-free invariant, terminal predicate, and step relation |
| `verify_iter_drop(bug)` / `verify_iter_drop_deadlock_free()` | Full safety & deadlock-freedom verification entrypoints for `iter_drop` |

---

## 4. Submodule & Contents Map (`src/tla_model/`)

| File | Capabilities | Responsibilities |
|---|---|---|
| `checker.zed` | `PortCaps = []` | Open-addressed `VisitedTable`, bounded BFS `check_invariant` & `check_deadlock_free`, shortest-path trace reconstruction |
| `pool_cancel.zed` | `PortCaps = []` | `heartbeat_pool` (Chase-Lev deque + epoch promotion) and `cancel_group` (structured cancel/join) models + 3 ablation bugs |
| `heap_iter_drop.zed` | `PortCaps = []` | `heap_atomic` (Perceus atomic RC + QSBR epochs) and `iter_drop` (bounded-stack tree drop) models + 3 ablation bugs |
| `parity_driver.zed` | `PortCaps = []` | 4-way differential parity driver exercising all 4 intact models + all 6 ablation bugs (`main() -> 4`) |
| `bench_pmu.zed` | `PortCaps = []` | Hardware-PMU `1x -> 8x` `O(1)` (`ExpectZero`) and `O(n)` (`MustAllocate`) scaling benchmarks + negative controls |
| `tla_test.zed` | `PortCaps = []` | Exhaustive unit, 100% state-space certification, trace replay, and checker regression tests (10 test functions) |
| `tests/tla_negative_controls_tests.zed` | `PortCaps = []` | Fail-closed negative controls for `depth == 0` failures, `bound_hit`, deadlocks, and `VisitedTable` collisions (4 test functions) |

---

## 5. Running Tests & Parity Drivers

From the `libzed` repository root:

```bash
# Type-check all test and driver suites
zedc check src/tla_model/tla_test.zed
zedc check src/tla_model/tests/tla_negative_controls_tests.zed
zedc check src/tla_model/parity_driver.zed
zedc check src/tla_model/bench_pmu.zed

# Run unit, protocol certification, and negative-control test suites
zedc test --dot-assign src/tla_model/tla_test.zed
zedc test --dot-assign src/tla_model/tests/tla_negative_controls_tests.zed

# Run 4-way differential parity driver (returns 4 when all 4 protocol stages pass)
zedc run src/tla_model/parity_driver.zed
zedc run src/tla_model/bench_pmu.zed
```
