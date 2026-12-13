# Jetson Setup (Orin Nano 8GB dev kit)

Validated on JetPack R36.7 (Ubuntu 22.04), booting from a 128 GB SSD.
Full version: `docs/JETSON.md` in the repo.

```bash
git clone https://github.com/AiGigsme/polybot.git ~/polybot   # public repo — no credentials needed
cd ~/polybot && ./scripts/jetson_setup.sh
```

The script (idempotent) installs apt deps, rustup, serial udev rules,
brings up `can0` if the carrier exposes it, builds with
`--features onnx,serial,can`, and runs smoke tests.

## The one gotcha: libstdc++ vs ort's prebuilt binaries

ort rc15's prebuilt aarch64 binaries need GLIBCXX ≥ 3.4.31 (GCC 13);
JetPack 6 ships 3.4.30 → link error
`undefined reference to std::__cxx11::basic_string..._M_replace_cold`.
The setup script handles this permanently: it installs Microsoft's
official ONNX Runtime 1.31.0 aarch64 build (needs only ≤3.4.22) to
`/usr/local/lib` and builds with dynamic linking:

```bash
export ORT_LIB_LOCATION=$HOME/onnxruntime-linux-aarch64-1.31.0/lib
export ORT_PREFER_DYNAMIC_LINK=1
export CARGO_BUILD_JOBS=2    # 8 GB RAM: gentler link parallelism
cargo build --release --features onnx,serial,can
```

## Smoke tests

```bash
./target/release/polybot --version
./target/release/polybot world --goal blue            # expect SUCCESS pickup
printf 'pick up the blue object\n' | ./target/release/polybot chat
cargo test --features onnx,serial,can                 # 73 tests on-device
```

## SSH access from your workstation

Add a public key to `~/.ssh/authorized_keys` on the Jetson, then connect
with the matching private key. Verified working with
`jetson@<jetson-ip>` over the home LAN. If the two machines are on
different subnets, put them on the same Wi-Fi first, or use Tailscale.

## Realtime hints (once a HAL is wired)

```bash
sudo nvpmodel -m 0        # max performance mode
sudo jetson_clocks        # lock clocks (watch thermals)
taskset -c 2 chrt -f 80 ./target/release/polybot <cmd>   # SCHED_FIFO pin
```
