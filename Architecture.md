# Architecture

Five layers separate the robot's body from its AI "brain":

| Layer | Role | Implementation |
|---|---|---|
| 1. Blueprint | Robot description → policy dims | URDF parser (+ MJCF subset), `RobotSpec`, `polybot inspect/spec/validate` |
| 2. Training | Learn walking/balance offline | Isaac Lab 3.0 + Newton on a GPU (see [[Training-in-Isaac-Lab]]) |
| 3. HAL | Talk to motors/sensors | `Hal` trait; Mock/Sim drivers; Feetech STS3215/Dynamixel wire protocols; ODrive CAN encoders; JIMU bench next |
| 4. Runtime | Run policy at fixed rate | Deadline-scheduled control loop, Madgwick estimator, latching safety watchdog, heuristic/MLP/ONNX policies |
| 5. Middleware | Telemetry/comms | JSONL flight recorder; `TelemetrySink` trait is the future Zenoh seam |

## Observation contract v1 (training ⇄ runtime)

Joint order = URDF document order (controllable joints only):

```
[q(n) | qd(n) | q_norm(n) | accel(3) | gyro(3) | quat_wxyz(4) | prev_action(n) | cmd_vx,vy,yaw(3)]
obs_dim = 4n + 13     act_dim = n   (absolute joint-position targets, rad)
```

Bundled robots: `biped_duck` (6 joints → 37 obs), `quadruped` (8 → 45),
`wheeled` (2 → 21), `mobile_manipulator` (5 → 33, wheels + arm).

Policies encode **deviations from neutral**; both the pure-Rust MLP and
the ONNX Runtime paths add neutral back (verified numerically identical
to <3×10⁻⁹, ONNX inference ~0.2–0.3 ms).

## Safety watchdog

Every command is sanitized before reaching a driver: clamped to URDF
limits, per-tick step-limited, and latched to a hold-position command on
excessive tilt, over-speed, over-temperature, stale sensors, NaN output,
or e-stop. A trip clears only via explicit reset.

## Basic world simulator

`polybot world` / `chat` / `train` — a 2D side-view sandbox: rolling and
walking mobility modes, a 2-link arm with gripper that grasps coloured
blocks, camera-style detections, natural-language chat control
("pick up the blue object", optional local-LLM intent via Ollama), and a
training mode that records manual moves and replays them (kNN imitation).
