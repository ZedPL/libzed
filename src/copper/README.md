# `libzed::copper` — Deterministic Robotics Runtime, Lie Groups & AD Control

`libzed::copper` (`src/copper/`) is a pure-Zed robotics runtime, spatial kinematics library, and
real-time control / estimation toolkit with **zero ambient capabilities (`PortCaps = []`)** and
**zero C dependencies**.

It combines four tightly integrated subsystems:

1. **Static Acyclic DDG Scheduler & Preallocated `CopperList` (`copperlist`, `dag_schedule`, `facade`)**:
   Compiles `#src -> #task -> #sink` robotics task graphs into topologically sorted, level-stratified
   schedules (`CopperPlan` / `DagSchedule`), rejects cycles, role violations, slot mismatches, and
   duplicate edges at compile time, guarantees `1-core == N-core` parallel branch-order invariance,
   and records cycles into bounded ring buffers with monotonic timestamp enforcement (`#nonMonotonicTime`).
2. **CRC32-Verified Binary Flight Recorder & Bit-Exact Offline Replay (`flight_recorder`, `flight_log`)**:
   Encodes `CopperList` cycle streams into self-describing little-endian binary frames (v2 `FlightLogBundle`
   with `plan_digest` binding and IEEE CRC-32, plus legacy `ZCU1` v1 codec) and verifies both wire-exact
   round-trips and deterministic offline resimulation (`FlightReplayReport`).
3. **Lie Groups `SO(3)` / `SE(3)` & Physical-Unit Kinematics (`lie_groups`, `lie_se3`)**:
   Unit quaternion and Hurwitz `QuatF64` algebra, `exp`/`log` maps, SLERP, `SE(3)` composition,
   inverses, adjoints, dimensional-unit spatial integration (`m`, `rad`, `s`, `m/s`, `rad/s`),
   planar 2-link/3-DoF forward and inverse kinematics, and exact analytical Jacobians via built-in
   compiler AD (`jvp`).
4. **AD-Powered Estimation, Control & Trajectory Optimization (`control_ekf`, `ekf_control`, `traj_opt`)**:
   Anti-windup PID, discrete algebraic Riccati equation (DARE) LQR, Joseph-form EKF (preserving
   covariance symmetry and positive semi-definiteness), Unscented Kalman Filter (UKF), 2-step
   Gauss-Newton MPC with physical torque units (`N*m`), and smooth trajectory cost gradients (`grad`)
   and Hessian-vector products (`hvp`) using Zed's built-in compiler AD with zero finite-difference drift.

## 1. Quick Start — Static DAG Mission & Verified Flight Replay

Use `src.copper.facade` for the highest-level entrypoint: `copper_run_demo_mission` compiles the
canonical 5-node `#src -> #task -> #sink` robotics DAG, runs every sensor sample through the
preallocated `DagWorkspace` and `CopperList` ring buffer, seals a CRC-32 binary flight log, and
verifies both wire-exact decode and deterministic offline resimulation.

```zed
import src.copper.copperlist.{CopperGraph};
import src.copper.dag_schedule.{DagCompileError};
import src.copper.facade.{
    COPPER_VERSION,
    copper_default_runtime,
    copper_run_demo_mission,
    copper_verify_parallel_determinism,
};
import src.copper.flight_recorder.{
    CopperRunSummary,
    FlightDecodeError,
    copper_demo_graph,
};

example_copper_mission() -> bool {
    sensors = [100, 120, 115, 140, 130];
    det_ok = copper_verify_parallel_determinism(copper_demo_graph(), 120);
    match copper_run_demo_mission(sensors, 16, 1000, 1000) {
        (#invalidEdge | #invalidRoleEdge | #slotMismatch | #duplicateEdge | #cycleDetected) -> false,
        #nonMonotonicTime -> false,
        (#badMagic | #badVersion | #truncated | #badChecksum | #planDigestMismatch | #nonMonotonicReplay) -> false,
        summary -> det_ok
            && summary.ticks_executed == 5
            && summary.within_budget
            && summary.replay_wire_exact
            && summary.replay_resim_exact
            && COPPER_VERSION == "0.1.0",
    }
}
```

## 2. `SE(3)` Rigid-Body Kinematics & Dimensional Units

`src.copper.lie_se3` provides Hurwitz-quaternion `SO(3)`/`SE(3)` Lie-group operations, unit-checked
spatial pose integration (`SpatialPoseUnits`, `SpatialTwistUnits`), and exact compiler-AD manipulator
Jacobians (`fk_2link_jacobian_ad`).

```zed
import src.copper.lie_se3.{
    SpatialPoseUnits,
    SpatialTwistUnits,
    Twist6,
    Vec3,
    fk_2link_jacobian_ad,
    quat_identity,
    se3_compose,
    se3_exp,
    se3_integrate_units,
    se3_inv,
    se3_log,
};

example_se3_kinematics() -> (SpatialPoseUnits, (f64, f64, f64, f64)) {
    xi = Twist6(wx: 0.0, wy: 0.0, wz: 0.25, vx: 1.0, vy: 0.0, vz: 0.0);
    t = se3_exp(xi);
    _ = se3_compose(t, se3_inv(t));
    _ = se3_log(t);

    p0 = SpatialPoseUnits(
        x: 0.0 with units("m"),
        y: 0.0 with units("m"),
        z: 0.0 with units("m"),
        rot: quat_identity(),
    );
    tw = SpatialTwistUnits(
        wx: 0.0 with units("rad/s"),
        wy: 0.0 with units("rad/s"),
        wz: 0.5 with units("rad/s"),
        vx: 1.2 with units("m/s"),
        vy: 0.0 with units("m/s"),
        vz: 0.0 with units("m/s"),
    );
    p1 = se3_integrate_units(p0, tw, 0.01 with units("s"));
    jac = fk_2link_jacobian_ad(0.4, 0.3, 1.0, 0.8);
    (p1, jac)
}
```

## 3. Joseph-Form EKF, DARE LQR & Compiler-AD Trajectory Cost

`src.copper.control_ekf` and `src.copper.traj_opt` compute exact dynamics Jacobians (`jvp`),
measurement gradients/pullbacks (`grad`, `vjp`), and trajectory Hessian-vector products (`hvp`)
directly via Zed's built-in automatic differentiation.

```zed
import src.copper.control_ekf.{
    EkfState2,
    Mat2,
    PidConfig,
    PidState,
    ekf_predict,
    ekf_update,
    lqr_solve_dare_2x2,
    pid_step,
};
import src.copper.traj_opt.{traj_cost_grad, traj_cost_hvp};

example_control_and_ekf() -> (EkfState2, (f64, f64, f64)) {
    a = Mat2(m00: 1.0, m01: 0.02, m10: 0.0, m11: 0.98);
    q = Mat2(m00: 2.0, m01: 0.0, m10: 0.0, m11: 0.5);
    lqr = lqr_solve_dare_2x2(a, 0.0, 0.02, q, 0.1);

    st0 = EkfState2(x0: 0.2, x1: 0.05, p: Mat2(m00: 0.1, m01: 0.0, m10: 0.0, m11: 0.1));
    u = -(lqr.k0 * st0.x0 + lqr.k1 * st0.x1);
    (u_pid, _) = pid_step(PidConfig(), PidState(), -st0.x0, 0.02);
    q_proc = Mat2(m00: 0.001, m01: 0.0, m10: 0.0, m11: 0.001);
    st1 = ekf_predict(st0, u + 0.1 * u_pid, 0.02, q_proc);
    st2 = ekf_update(st1, 0.25, 0.05);

    (g0, g1, gu) = traj_cost_grad(st2.x0, st2.x1, u);
    hv = traj_cost_hvp(st2.x0, st2.x1, u, g0, g1, gu);
    (st2, hv)
}
```

## 4. Public API Reference

### Static DAG, `CopperList` & Flight Recorder (`facade`, `copperlist`, `dag_schedule`, `flight_recorder`, `flight_log`)

| Symbol / Type | Signature / Purpose |
|---|---|
| `CopperNodeKind` | `#src \| #task \| #sink` |
| `SlotKind` | `#imu \| #pose \| #twist \| #control \| #telemetry` |
| `CopperNode` / `CopperEdge` / `CopperGraph` | Static robotics task-graph topology (`id`, `kind`, `slot`, `budget_us`, `gain_u`) |
| `CopperPlan` / `CopperCycleRecord` / `CopperList` | Compiled execution order, per-cycle telemetry record, and bounded monotonic ring buffer |
| `DagCompileError` | `#invalidEdge \| #invalidRoleEdge \| #slotMismatch \| #duplicateEdge \| #cycleDetected` |
| `DagSchedule` / `DagWorkspace` | Level-stratified DDG schedule (`critical_path_us`, `plan_digest`) and zero-alloc workspace |
| `FlightDecodeError` | `#badMagic \| #badVersion \| #truncated \| #badChecksum \| #planDigestMismatch \| #nonMonotonicReplay` |
| `FlightHeader` / `FlightLogBundle` / `FlightRecorder` / `FlightReplayReport` | Self-describing v2 binary flight-recorder frame, live ring recorder, and replay verification report |
| `CopperRuntime` / `CopperRunSummary` | Bundled schedule + workspace + recorder runtime and verified end-to-end mission summary |
| `copper_plan_compile(g)` / `copper_plan_step(...)` | Basic Kahn topological compiler and single-cycle evaluator (`copperlist.zed`) |
| `copperlist_{new,len,push,get,is_full,latest,digest,snapshot}` | Bounded `CopperList` ring-buffer operations (`#nonMonotonicTime`, `#outOfBounds`, `#empty`) |
| `copper_run_cycles(plan, cl, ...)` | Runs a sensor batch through a compiled `CopperPlan` into a `CopperList` |
| `dag_schedule_compile(g)` | Compiles `CopperGraph` -> `DagSchedule \| DagCompileError` with full static validation |
| `dag_within_budget(sched, deadline_us)` / `dag_critical_path_within(...)` | Checks total sequential budget and parallel critical-path deadline |
| `dag_workspace_new(sched)` / `dag_workspace_step(...)` | Allocates and steps a fixed-size `DagWorkspace` |
| `dag_step_parallel_invariant(sched, cycle_id, ts_us, sensor_u)` | Verifies `1-core == N-core` level-order evaluation invariance |
| `flight_recorder_{encode,encode_copperlist,decode}` | v2 binary flight-log codec with `plan_digest` binding and CRC-32 |
| `flight_recorder_{new,record,seal,replay_copperlist,replay_verify}` | Live recording, sealing, and bit-exact offline replay verification |
| `flight_log_{crc32,encode,decode,replay_matches}` | Legacy `ZCU1` v1 binary flight-log codec (`flight_log.zed`) |
| `copper_runtime_{init,step}` / `copper_execute_and_verify(...)` | Full compile -> execute -> seal -> replay-verify orchestration |
| `copper_default_runtime` / `copper_run_demo_mission` / `copper_verify_parallel_determinism` | Facade entrypoints in `src.copper.facade` (`COPPER_VERSION = "0.1.0"`) |

### Lie Groups & Spatial Kinematics (`lie_groups`, `lie_se3`)

| Symbol / Type | Signature / Purpose |
|---|---|
| `Vec3`, `Mat3`, `Quat`, `Se3`, `Twist6` (`lie_groups`) | 3D vectors, rotation matrices, unit quaternions, rigid transforms, and 6D twists |
| `Pose2DUnits`, `JointAngles3Units`, `ArmVelocityUnits` (`lie_groups`) | Unit-checked planar pose (`m`, `rad`), 3-DoF joint angles (`rad`), and tip velocity (`m/s`, `rad/s`) |
| `quat_{identity,norm,normalize,conj,mul,rotate_vec3,slerp,exp,log,to_mat3}` | `SO(3)` unit-quaternion algebra and Lie maps (`lie_groups.zed`) |
| `se3_{identity,compose,inverse,transform_point,exp,log,adjoint_apply}` | `SE(3)` rigid-body group, exact left-Jacobian `exp`/`log`, and adjoint map (`lie_groups.zed`) |
| `fk_arm_3dof` / `ik_arm_2dof` / `arm_tip_velocity` | Unit-checked 3-DoF FK, 2-DoF analytical IK (`#unreachable \| #invalidLink`), and tip velocity |
| `QuatF64`, `Se3Pose`, `SpatialPoseUnits`, `SpatialTwistUnits` (`lie_se3`) | Hurwitz quaternion `SO(3)`/`SE(3)` pose and dimensional-unit spatial kinematics |
| `so3_{compose,inv,rotate,exp,log,slerp,to_mat3,step_zero_alloc}` | Hurwitz `SO(3)` operations and zero-allocation scalar step (`lie_se3.zed`) |
| `se3_{identity,compose,inv,transform_point,exp,log,adjoint,integrate_units}` | Hurwitz `SE(3)` operations and dimensional-unit twist integration (`lie_se3.zed`) |
| `fk_2link_{x,y,jacobian_ad,vel_units}` | Differentiable 2-link planar FK, exact `jvp` Jacobian, and unit-checked velocity |

### Control, Estimation & Trajectory Optimization (`control_ekf`, `ekf_control`, `traj_opt`)

| Symbol / Type | Signature / Purpose |
|---|---|
| `PidConfig`, `PidState`, `Mat2`, `LqrSolution2`, `EkfState2` (`control_ekf`) | Anti-windup PID, 2x2 matrix, DARE LQR solution, and Joseph-form EKF state |
| `pid_step` / `pid_step_o1_scalar` (`control_ekf`) | Clamped anti-windup PID with filtered derivative and zero-alloc `O(1)` scalar step |
| `lqr_solve_dare_2x2(a, b0, b1, q, r)` (`control_ekf`) | Solves 2-state discrete algebraic Riccati equation -> `LqrSolution2` |
| `ekf_{dynamics_jacobian,meas_jacobian,meas_vjp,predict,update}` (`control_ekf`) | Built-in AD (`jvp`/`grad`/`vjp`) Jacobians and Joseph-form PSD-preserving EKF predict/update |
| `EkfState`, `UkfState`, `PidGains`, `LqrGain`, `MpcResult` (`ekf_control`) | EKF/UKF state structs, physical-unit PID/LQR gains, and 2-step MPC torque output (`N*m`) |
| `ekf_{jacobian_f_ad,jacobian_h_ad,meas_pullback_ad,predict,update}` (`ekf_control`) | AD-backed EKF with symmetrized covariance updates |
| `ukf_predict` / `ukf_update` / `chol2_lower` (`ekf_control`) | Sigma-point Unscented Kalman Filter with 2x2 Cholesky factor |
| `pid_control_units` / `lqr_solve_dare` / `lqr_control_units` (`ekf_control`) | Dimensional-unit (`rad`, `m`, `m/s`, `s` -> `N*m`) PID and LQR controllers |
| `mpc_{horizon_cost,grad_ad,gn_hessian_ad,solve_step}` (`ekf_control`) | 2-step Gauss-Newton MPC with exact compiler-AD gradients and Hessians |
| `traj_stage_cost` / `traj_cost_grad` / `traj_cost_hvp` (`traj_opt`) | Smooth stage cost, `grad`, and exact `hvp` Hessian-vector product |

## 5. Submodule & Contents Map (`src/copper/`)

| File | LOC | Role & Contents |
|---|---:|---|
| `src/copper/facade.zed` | 50 | Public facade (`COPPER_VERSION`, `copper_default_runtime`, `copper_run_demo_mission`, `copper_verify_parallel_determinism`) |
| `src/copper/copperlist.zed` | 347 | Core `CopperGraph` / `CopperPlan` Kahn compiler and bounded monotonic `CopperList` ring buffer |
| `src/copper/dag_schedule.zed` | 450 | Level-stratified static DDG compiler (`DagSchedule`), `DagWorkspace`, and `1-core == N-core` parallel-invariance checker |
| `src/copper/flight_recorder.zed` | 496 | v2 CRC-32 `FlightLogBundle` codec, `FlightRecorder`, `CopperRuntime`, `copper_execute_and_verify`, and `copper_demo_graph` |
| `src/copper/flight_log.zed` | 216 | Legacy `ZCU1` v1 binary flight-log encoder/decoder and IEEE CRC-32 helper |
| `src/copper/lie_groups.zed` | 360 | Unit-quaternion `SO(3)` / `SE(3)` Lie groups and physical-unit 2-DoF/3-DoF planar kinematics |
| `src/copper/lie_se3.zed` | 440 | Hurwitz `QuatF64` `SO(3)` / `SE(3)` Lie groups, spatial unit integration, and compiler-AD 2-link FK Jacobian |
| `src/copper/control_ekf.zed` | 227 | Anti-windup PID, 2x2 DARE LQR, and Joseph-form EKF using compiler AD (`jvp`, `grad`, `vjp`) |
| `src/copper/ekf_control.zed` | 447 | Nonlinear EKF + sigma-point UKF and dimensional-unit PID / LQR / Gauss-Newton MPC controllers |
| `src/copper/traj_opt.zed` | 36 | Smooth trajectory stage cost with exact `grad` and `hvp` Hessian-vector products |
| `src/copper/parity_driver.zed` | 240 | 4-way differential parity driver (`main() -> 1111` across `--interp`, `--opt off`, `--opt release`, AOT ELF) |
| `src/copper/bench_pmu.zed` | 284 | Hardware-PMU `1x -> 8x` scaling benchmarks and fail-closed negative controls |
| `src/copper/test_fixtures.zed` | 107 | Shared numeric test fixture maps (`TI`, `TF`) and smoke check |
| `src/copper/copper_test.zed` | 441 | Core unit, property, AD-vs-FD oracle, and corruption tests |
| `src/copper/tests.zed` | 495 | Combined `lie_se3` + `ekf_control` invariant, parity, and PMU test runner (`main()`) |
| `src/copper/tests/mod_facade_tests.zed` | 226 | Unit tests for `src.copper.facade` |
| `src/copper/tests/dag_schedule_tests.zed` | 132 | Unit tests for `src.copper.dag_schedule` error & execution paths |
| `src/copper/tests/flight_recorder_tests.zed` | 498 | Full coverage tests for `copperlist`, `flight_log`, and `flight_recorder` |
| `src/copper/tests/lie_groups_tests.zed` | 152 | Full coverage tests for `src.copper.lie_groups` |
| `src/copper/tests/lie_se3_tests.zed` | 55 | Branch coverage tests for `src.copper.lie_se3` |
| `src/copper/tests/control_ekf_tests.zed` | 61 | Branch coverage tests for `src.copper.control_ekf` |
| `src/copper/tests/ekf_control_tests.zed` | 53 | Branch coverage tests for `src.copper.ekf_control` |
| `src/copper/tests/bench_parity_tests.zed` | 77 | Coverage tests for `bench_pmu` and `parity_driver` |

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check primary suites and package test modules
zedc check src/copper/copper_test.zed
zedc check src/copper/tests.zed
zedc check src/copper/parity_driver.zed
zedc check src/copper/tests/mod_facade_tests.zed
zedc check src/copper/tests/dag_schedule_tests.zed
zedc check src/copper/tests/flight_recorder_tests.zed
zedc check src/copper/tests/lie_groups_tests.zed
zedc check src/copper/tests/lie_se3_tests.zed
zedc check src/copper/tests/control_ekf_tests.zed
zedc check src/copper/tests/ekf_control_tests.zed
zedc check src/copper/tests/bench_parity_tests.zed

# Run executable test & parity drivers
zedc run src/copper/tests.zed
zedc run src/copper/parity_driver.zed
```
