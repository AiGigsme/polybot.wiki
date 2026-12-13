# Polybot Wiki

**Polybot** is a standalone, hardware-agnostic robotics platform in Rust:
describe a robot in URDF, train a policy in simulation (Isaac Lab / Newton
on a rented GPU), then run it at a strict fixed rate in Rust — on a Jetson
Orin Nano, a laptop, or CI — through one driver trait, with a safety
watchdog between every policy and every motor.

Main repo: https://github.com/AiGigsme/polybot (public) — full blueprint in
`docs/BLUEPRINT.md` there. This wiki is the browsable summary.

## Quickstart

```bash
git clone https://github.com/AiGigsme/polybot.git && cd polybot
cargo build --release

./target/release/polybot inspect robots/biped_duck.urdf   # auto-derives obs/act dims (37/6)
./target/release/polybot sim --robot robots/biped_duck.urdf --policy heuristic --steps 500
./target/release/polybot world --goal blue --show          # basic world sim: arm pickup
./target/release/polybot chat                              # "pick up the blue object"
```

## Pages

- [[Architecture]] — the five layers, observation contract, safety model
- [[Jetson-Setup]] — deploying on Jetson Orin Nano 8GB (incl. the libstdc++ gotcha)
- [[Training-in-Isaac-Lab]] — cloud training runs, results, lessons learned
- [[Servo-Bench-JIMU]] — UBTECH JIMU servo protocol and the bench test plan
- [[Cloud-Training]] — renting a cloud GPU: runbook, costs, terminate-the-instance rule
- [[Troubleshooting]] — Jetson build/ONNX/servo issues by symptom

## Status snapshot

- ✅ 73 tests pass (Mac + Jetson Orin Nano), clippy clean
- ✅ Deployed and validated on Jetson (build, smokes, trained-policy load/run)
- ✅ Cloud-trained policies: Microduck flat (7.5% falls), Microduck rough v4 (learning, terrain ~0.4), Polybot `biped_duck` flat (4.9% falls in Isaac)
- 🔄 Next: servo bench (JIMU hardware), then real-hardware bring-up
