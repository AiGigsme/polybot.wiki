# Servo Bench: UBTECH JIMU servos

Our kits include UBTECH JIMU smart servos (photo-identified: square-horn
module, QR + serial `SV0402UBT…`, UBT-H04 family), two DC motor modules,
and sensor modules (IR/ultrasonic "eyes"). These are **bus servos**, not
hobby PWM — good news: the Jetson can drive them directly.

## JIMU servo facts (from teardowns / protocol captures)

| | |
|---|---|
| Bus | Single DATA wire, half-duplex serial @ 115200 baud, **3.3 V logic** |
| Power | 6.5–9.6 V (JIMU battery pack intended), stall ~1.7 A, torque ~4 kg·cm |
| Connector | 3-pin Molex MicroLatch — same shell as Dynamixel XL-320 but **DATA/GND swapped**: Pin1=DATA, Pin2=VCC, Pin3=GND ⚠️ |
| Range | ±120° position mode (0–240), 360° wheel mode; ~0.1 s/60° |
| Packet | `FA AF` · ID · CMD `0x01` (go-to) · pos byte (= 120 + degrees) · duration byte (ms÷20) · `0x00` · `0x01` · checksum = sum(bytes 3–8) mod 256 · `0xED` — servo replies 1 status byte |

Reference captures (Alex Sonea's JIMU reverse-engineering) give byte-exact
test vectors, e.g. ID 1 → 0°/200 ms:
`FA AF 01 01 78 0A 00 01 85 ED` (reply `0xAB`).

## Bench test plan (what we're looking for)

1. **Pinout verification first** — confirm wire order vs. the JIMU
   controller cable before applying power (the DATA/GND swap vs.
   Dynamixel is the classic way to smoke a servo)
2. **Power** from the JIMU battery or a current-limited 7.4 V supply,
   common ground with the Jetson; never servo power from the Jetson rails
3. **Sweep** −90° → 0° → +90°: measure actual travel vs. commanded
   (direction sense, end stops, speed vs. duration byte), capture the
   1-byte replies
4. **Calibration numbers** (delay/lag/backlash) feed Polybot's
   `ActuatorModel` — the same numbers our sim + training use

## Wiring options to the Jetson

- **Jetson UART direct**: Jetson UART is 3.3 V logic (native match).
  TX+RX joined to the DATA line with a ~10 kΩ pull-up; servo power
  separate. Half-duplex handling is the only fiddly part.
- **Arduino bridge**: any Arduino-class board + bidirectional level
  shifter + the public `Arduino-UBTECH` library; Jetson ↔ USB-serial ↔ Arduino ↔ JIMU bus.

## Not yet done (needs kit details)

Wire colors/order, mainboard model text, battery pack presence, motor
and vision-module labels. Once confirmed, a bench script (Python first
on the Jetson, then a Rust `jimu` HAL driver beside the Feetech one,
packet encoder unit-tested against the captured vectors) makes this a
plug-and-run test. The USB camera from the kit plugs straight into the
Jetson for real vision/object-recognition work later.
