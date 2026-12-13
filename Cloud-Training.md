# Cloud training runbook

The operational companion to [[Training-in-Isaac-Lab]] (which covers tasks and results). Full version: `docs/CLOUD_TRAINING.md` in the repo.

## What to rent

- **GPU:** RTX 4090 24 GB class (or L40S 48 GB for rough-terrain headroom at 4096 envs). Prices checked Dec 2026: RunPod RTX 4090 ≈ $0.34/hr Community / $0.89/hr Secure. **Provider actually used for our runs: Lambda `gpu_1x_rtx6000` (Quadro RTX 6000, 24 GB) at $0.69/hr.**
- **Image/OS:** Ubuntu 22.04/24.04, ≥100 GB disk. Note Lambda's plain Ubuntu image has **no NVIDIA driver preinstalled** — follow the fresh-instance checklist in `docs/CLOUD_TRAINING.md` (driver 570 install + live `modprobe`, no reboot) before anything Isaac-related.
- **Budget:** plan 2–5 hours including setup → roughly $1–5 at RunPod rates for a first experiment. Set a hard cap.
- Community/spot capacity is cheapest but can be reclaimed — export checkpoints/ONNX promptly and keep copies locally.

## On the instance

1. Toolchain per the official tutorial; confirm the Microduck tasks exist.
2. Train **flat first** (cheapest/fastest sanity run). If VRAM OOMs on a 24 GB card, retry with `--num_envs 2048`. Rough variant: `--task IsaacContrib-Velocity-Rough-MicroDuck`.
3. RSL-RL playback auto-exports `exported/policy.onnx` (plus external `.data` — download both).

## Get the artifacts home, then STOP the instance

```bash
scp <instance>:~/IsaacLab/exported/policy.onnx ~/polybot-policy.onnx
```

Then **terminate/delete the pod** in the provider console (stopping may still bill storage; deleting ends compute billing). Verify it's gone — an idle instance left running is the classic way a $2 experiment becomes $200.

## What the exported policy is (and isn't)

The tutorial `policy.onnx` takes Microduck's 61 observations → 14 joint targets and runs on a Microduck robot — it does **not** plug into Polybot's robots directly (our contract: `polybot spec robots/biped_duck.urdf` → 37→6). The point of the first run is proving the pipeline end-to-end; Polybot's own tasks reuse the same stack with our contract (see [[Training-in-Isaac-Lab]]). After the run, sanity-check that ort loads the ONNX (`--features onnx`) — dims mismatching our robots is expected for the tutorial policy — and note wall-clock time + steps/s to calibrate future runs.

Back to [[Home]].
