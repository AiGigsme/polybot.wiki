# Training in Isaac Lab (cloud GPU)

The workflow behind the Microduck demo Jensen Huang showed is public:

- **Isaac Lab 3.0** — open-source training framework (BSD-3), thousands of parallel envs on GPU
- **Newton 1.0** — open-source GPU physics (Apache-2.0, Linux Foundation), incl. BAM servo actuator models + backlash
- **Isaac Sim** — source Apache-2.0, but the full runtime needs Omniverse Kit under separate NVIDIA terms. The kit-less Newton path in Isaac Lab 3.0 needs **no Isaac Sim at all** — that's the route Polybot uses.
- **Official tutorial**: https://huggingface.co/blog/nvidia/microduck-isaac-lab-sim-to-real (train → export ONNX → deploy on the real robot)

Training needs a Linux + NVIDIA GPU box (rented by the hour is fine —
our runs used Lambda's `gpu_1x_rtx6000` at $0.69/hr and Brev's A6000 at
$2.34/hr). The Jetson is the **deployment** target, not the trainer.

## Our tasks

`scaffolding in repo: training/isaaclab_polybot/` — installs into
`isaaclab_tasks.contrib.polybot`, registers
`Polybot-Velocity-Flat-BipedDuck` and `Polybot-Velocity-Rough-BipedDuck`,
emitting Polybot contract v1 (37 obs → 6 absolute joint targets).
Converted USD assets are committed, so a fresh instance goes straight
to training. Validated on a real GPU (registration + tiny-train smokes).

## Results so far

| Policy | Training | Falls | Notes |
|---|---|---|---|
| Microduck flat | 1000 iters, 4096 envs | 7.5% | `policy.onnx` [1,61]→[1,14] |
| Microduck rough v4 | ~6700 cumulative iters (flat→rough curriculum) | ~27% | terrain mean ~0.4, still climbing slowly |
| Polybot biped flat | ~1500 iters | 4.9% | [1,37]→[1,6], runs on Jetson via Polybot runtime |

## Lessons (measured, not guessed)

- **Armature matters**: PD actuators without reflected rotor inertia
  explode under exploration (episode length 3 steps → ~970 with armature 0.03).
- **Stop/resume resets the terrain curriculum**: checkpoints don't store
  terrain levels; every restart demotes all envs to level 0 and costs
  ~1,000 iterations re-climbing. Long continuous runs beat stop/start cycles.
- **Rough terrain is compute-hungry**: at ~70k steps/s (single older GPU)
  the curriculum plateaus around terrain level ~0.4; the tutorial's
  headline throughput is a 16-GPU cluster.
- **Export is automatic**: RSL-RL playback writes `policy.onnx`
  (+ external `.data` file — download both).
