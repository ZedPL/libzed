# `libzed::embedded_synth` — Zero-FPU Fixed-Point CORDIC, SDF Pipelines & RTL Synthesis

`libzed::embedded_synth` (`src/embedded_synth/`) is a pure-Zed embedded numeric synthesis and
hardware-description toolkit with **zero ambient capabilities (`PortCaps = []`)** and **zero
floating-point hardware dependencies** in its core numeric kernels.

It combines three hardware-oriented subsystems:

1. **Zero-FPU Fixed-Point Arithmetic & Shift-Add CORDIC (`fixed_cordic`)**:
   Signed Q16.16 (`FixedQ16`) and 64-bit-backed Q2.30 (`FixedQ30`) saturating/checked arithmetic,
   28-step circular CORDIC (`cordic_sincos`, `cordic_atan2`, `cordic_hypot`), 24-step hyperbolic
   CORDIC (`cordic_exp`, `cordic_ln`, `cordic_sqrt` with repeat iterations at `i = 4, 13`), static
   worst-case ULP error bounds (`cordic_error_bound_q30`), and FPU-less MCU SRAM budget enforcement
   (`verify_mcu_budget` for `#cortexM0`, `#cortexM4`, `#rv32imac`, `#avrAtmega`).
2. **Synchronous Dataflow (`SDF`) Pipeline Validator & Bit-Width Inference (`sdf_graph`)**:
   Topologically orders static-shape hardware dataflow graphs (`SdfPipeline`), solves balance-equation
   firing vectors (`sdf_solve_schedule`), enforces bounded FIFO capacities (`#fifoUnderSized`) and
   rate consistency (`#rateMismatch`), and infers exact signed/unsigned bit-widths (`infer_bitwidths`).
3. **Synthesizable SystemVerilog, FIRRTL 3.0 & Cycle-Accurate Simulation (`rtl_emit`)**:
   Lowers validated `(SdfPipeline, [BitWidthSpec])` specifications directly into synthesizable
   SystemVerilog (`emit_systemverilog`), FIRRTL 3.0 (`emit_firrtl`), and executes bit-exact
   cycle-accurate RTL simulation (`sim_sdf_cycles`) in pure Zed.

## 1. Quick Start — Zero-FPU Q2.30 CORDIC & MCU SRAM Budget Check

```zed
import src.embedded_synth.fixed_cordic.{
    CORDIC_CONST,
    FX_CONST,
    FixedQ30,
    McuBudget,
    cordic_error_bound_q30,
    cordic_exp,
    cordic_ln,
    cordic_sincos,
    cordic_sqrt,
    q16_from_int,
    q16_mul_sat,
    q30_from_int,
    verify_mcu_budget,
};

example_cordic_and_budget() -> bool {
    // 45 degrees (pi / 4) in Q2.30
    angle = FixedQ30(raw: CORDIC_CONST[#halfPiQ30] / 2);
    (s, c) = cordic_sincos(angle);
    // sin(pi/4) and cos(pi/4) are within worst-case circular ULP bound
    trig_ok = s.raw > 0 && c.raw > 0 && cordic_error_bound_q30(#circular) == 64;

    e0 = cordic_exp(q30_from_int(0));
    ln_ok = match cordic_ln(q30_from_int(1)) {
        #domainError -> false,
        v -> v.raw >= -128 && v.raw <= 128,
    };
    sq_ok = match cordic_sqrt(q30_from_int(1)) {
        #domainError -> false,
        v -> v.raw > 0,
    };

    budget_ok = match verify_mcu_budget(McuBudget(
        target: #cortexM0,
        static_buf_bytes: 2048,
        stack_frame_bytes: 1024,
        reserve_bytes: 512,
    )) {
        #sramExceeded -> false,
        rep -> rep.total_bytes == 3584 && rep.headroom_bytes == 12800,
    };

    p = q16_mul_sat(q16_from_int(6), q16_from_int(7));
    trig_ok && e0.raw > 0 && ln_ok && sq_ok && budget_ok && p.raw == 42 * FX_CONST[#q16One]
}
```

## 2. SDF Pipeline Validation, Bit-Width Inference & SystemVerilog / FIRRTL Emission

```zed
import src.embedded_synth.rtl_emit.{
    emit_firrtl,
    emit_systemverilog,
    sim_sdf_cycles,
};
import src.embedded_synth.sdf_graph.{
    SdfEdge,
    SdfNode,
    SdfPipeline,
    infer_bitwidths,
    sdf_solve_schedule,
};

example_sdf_to_rtl() -> bool {
    pipe = SdfPipeline(
        name: "mac_unit",
        nodes: [
            SdfNode(id: 0, name: "x", op: #input, min_val: -128, max_val: 127),
            SdfNode(id: 1, name: "k", op: #constVal(3), min_val: 3, max_val: 3),
            SdfNode(id: 2, name: "prod", op: #mul, min_val: 0, max_val: 0),
        ],
        edges: [
            SdfEdge(src: 0, dst: 2, prod_rate: 1, cons_rate: 1, fifo_cap: 2, init_tokens: 0),
            SdfEdge(src: 1, dst: 2, prod_rate: 1, cons_rate: 1, fifo_cap: 2, init_tokens: 0),
        ],
    );

    sched_ok = match sdf_solve_schedule(pipe) {
        (#emptyPipeline | #invalidNode | #invalidRate | #cycleDetected | #rateMismatch | #fifoUnderSized) -> false,
        firings -> firings.len == 3,
    };

    match infer_bitwidths(pipe) {
        (#emptyPipeline | #invalidNode | #invalidRate | #cycleDetected | #rateMismatch | #fifoUnderSized) -> false,
        widths -> {
            sv = emit_systemverilog(pipe, widths);
            fir = emit_firrtl(pipe, widths);
            trace = sim_sdf_cycles(pipe, widths, [[10], [-4]], 2);
            sched_ok && sv.len > 0 && fir.len > 0 && trace.len == 2
        },
    }
}
```

## 3. Public API Reference

### Zero-FPU Fixed-Point & CORDIC (`src/embedded_synth/fixed_cordic.zed`)

| Symbol / Function | Signature / Purpose |
|---|---|
| `FixedQ16` / `FixedQ30` | Signed Q16.16 (`raw / 2^16`) and Q2.30 (`raw / 2^30`) fixed-point scalars |
| `McuTarget` | `#cortexM0 \| #cortexM4 \| #rv32imac \| #avrAtmega` (`MCU_SRAM_LIMIT`: 16K / 64K / 32K / 2K B) |
| `CordicMode` | `#circular \| #hyperbolic` |
| `McuBudget` / `McuBudgetReport` / `verify_mcu_budget(budget)` | Static SRAM + stack + reserve verifier -> `McuBudgetReport \| #sramExceeded` |
| `q16_{from_int,to_int,add_sat,sub_sat,mul_sat,div_checked}` | Saturating Q16.16 arithmetic and checked division (`#divByZero`) |
| `q30_{from_int,from_q16,to_q16,add_sat,sub_sat,mul}` | Q2.30 conversions and saturating arithmetic |
| `cordic_atan_q30(i)` / `cordic_atanh_q30(i)` | Zero-allocation Q2.30 `atan(2^-i)` / `atanh(2^-i)` lookup tables |
| `cordic_sincos(angle)` / `cordic_sincos_scalar(angle_q30, want_sin)` | 28-step circular CORDIC `(sin, cos)` and zero-alloc scalar kernel |
| `cordic_atan2(y, x)` / `cordic_hypot(x, y)` | Vectoring-mode circular CORDIC phase angle and Euclidean norm |
| `cordic_exp(x)` / `cordic_ln(x)` / `cordic_sqrt(x)` | 24-step hyperbolic CORDIC (`#domainError` for `ln(x <= 0)` or `sqrt(x < 0)`) |
| `cordic_error_bound_q30(mode)` | Static worst-case Q2.30 ULP error bound (`64` circular, `128` hyperbolic) |

### SDF Dataflow & RTL Synthesis (`src/embedded_synth/sdf_graph.zed`, `rtl_emit.zed`)

| Symbol / Function | Signature / Purpose |
|---|---|
| `SdfOp` | `#input \| #constVal(int) \| #add \| #sub \| #mul \| #shlConst(int) \| #shrConst(int) \| #mux` |
| `SdfError` | `#emptyPipeline \| #invalidNode \| #invalidRate \| #cycleDetected \| #rateMismatch \| #fifoUnderSized` |
| `SdfNode` / `SdfEdge` / `SdfPipeline` / `BitWidthSpec` | Hardware dataflow graph nodes, rated FIFO edges, pipeline spec, and inferred bit-widths |
| `sdf_topo_order(pipe)` | Topological node ordering with cycle and rate validation |
| `sdf_solve_schedule(pipe)` | Solves SDF balance equations for steady-state firing vector and checks FIFO capacities |
| `bits_needed_for_range(lo, hi, is_signed)` | Minimal two's-complement or unsigned bit width for `[lo..hi]` |
| `infer_bitwidths(pipe)` | Forward/backward interval propagation yielding `[BitWidthSpec] \| SdfError` |
| `emit_systemverilog(pipe, widths)` | Emits synthesizable SystemVerilog module source (`Utf8String`) |
| `emit_firrtl(pipe, widths)` | Emits FIRRTL 3.0 circuit source (`Utf8String`) |
| `sim_sdf_cycles(pipe, widths, inputs, cycles)` | Bit-exact cycle-accurate pure-Zed RTL simulation returning per-cycle node outputs |

## 4. Submodule & Contents Map (`src/embedded_synth/`)

| File | LOC | Role & Contents |
|---|---:|---|
| `src/embedded_synth/fixed_cordic.zed` | 460 | Q16.16 / Q2.30 fixed-point arithmetic, circular/hyperbolic CORDIC, and MCU SRAM budget verifier |
| `src/embedded_synth/sdf_graph.zed` | 391 | SDF pipeline validator, balance-equation schedule solver, and bit-width inference |
| `src/embedded_synth/rtl_emit.zed` | 253 | SystemVerilog + FIRRTL 3.0 RTL emitters and cycle-accurate pure-Zed simulator |
| `src/embedded_synth/parity_driver.zed` | 181 | 4-way differential parity driver (`main() -> 11111`) |
| `src/embedded_synth/bench_pmu.zed` | 171 | Hardware-PMU `1x -> 8x` scaling benchmarks and fail-closed negative controls |
| `src/embedded_synth/synth_test.zed` | 299 | Differential `f64` oracle, saturation, negative-control, and RTL simulation tests |
| `src/embedded_synth/tests/embedded_synth_tests.zed` | 288 | Strict-coverage unit tests across `fixed_cordic`, `sdf_graph`, `rtl_emit`, `bench_pmu`, and `parity_driver` |

## 5. Running Tests

From the `libzed` repository root:

```bash
# Type-check test suites and drivers
zedc check src/embedded_synth/synth_test.zed
zedc check src/embedded_synth/parity_driver.zed
zedc check src/embedded_synth/bench_pmu.zed
zedc check src/embedded_synth/tests/embedded_synth_tests.zed

# Run the 4-way parity driver (returns 11111 on full pass)
zedc run src/embedded_synth/parity_driver.zed
```
