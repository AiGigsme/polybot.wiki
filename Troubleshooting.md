# Troubleshooting

## On the Jetson (from `docs/JETSON.md` in the repo)

| symptom | likely fix |
|---|---|
| `libudev` pkg-config error building `serial` | `sudo apt install libudev-dev` (setup script does this) |
| link error: undefined `std::__cxx11::basic_string..._M_replace_cold` | ort's prebuilt binaries need GLIBCXX ≥3.4.31 (GCC 13); JetPack 6 ships 3.4.30. The setup script installs Microsoft's official ORT 1.31.0 aarch64 build (needs ≤3.4.22) to `/usr/local/lib` and builds with `ORT_LIB_LOCATION=… ORT_PREFER_DYNAMIC_LINK=1` — see [[Jetson-Setup]] |
| permission denied on `/dev/ttyUSB0` | re-login after `usermod -aG dialout`, or check the udev rule applied |
| `can0` missing | carrier doesn't expose CAN — use USB-CAN; code path unchanged |
| `cargo build` killed (OOM) | 8 GB RAM: build with `--jobs 2`, or add swap on the SSD |
| ONNX load error | check model input name/shape: `[1, obs_dim]` in, `[1, act_dim]` out (see `training/README.md`) |

## Training/export

- PD actuators without armature explode under exploration (see Lessons in [[Training-in-Isaac-Lab]]).
- Export writes `policy.onnx` **plus an external `.data` file** — download both.
- A policy trained for one robot doesn't plug into another: Microduck's tutorial policy is 61 obs → 14 targets; Polybot's `biped_duck` contract is 37 obs → 6 targets. See [[Cloud-Training]].

Back to [[Home]].
