# z2m-eink-screen

Ready-to-use flashing tools, RP2040 programmer binaries, Zigbee2MQTT converter, Home Assistant blueprints, and step-by-step instructions for converting **Hanshow Nebular Pro 437Q-N** shelf labels (4.37", `516x368`, 4-color BWRY e-paper, Telink `TLSR8258`) to native **Zigbee 3.0**.

> **Note:** This firmware requires **Zigbee2MQTT**. Home Assistant's built-in **ZHA** integration is not supported.

---

## Upstream Projects & Credits

This repository builds directly on two open-source projects:

* **Firmware, flasher, Zigbee2MQTT converter & Home Assistant blueprints:**  
  [`steanlab/ZBEE437`](https://github.com/steanlab/ZBEE437) (base commit `f88d6abe1593c0c1988507cbf6795116d6cac8b9`).  
  The original README is preserved as [`README_UPSTREAM.md`](README_UPSTREAM.md).  
  Bundled [`ZBee437.bin`](ZBee437.bin) is release **v0.9.5** (`187,444` bytes, SHA-256: `2f07da8d8fc225188de073e2662cd83af6f5166d4ab9c2ee9dd96fad16ce5487`).
* **RP2040 PIO SWire bridge firmware:**  
  [`gerard780/hanshow-rp2040-programmer`](https://github.com/gerard780/hanshow-rp2040-programmer) (base commit `ef7935e33a41d4600b972e2c2ac56644bbcb8dd7`, bridge version `1.6`).

---

## What Was Fixed & Changed vs. Upstream

### 1. Fixed mismatched `flash_backend.py` SHA-256 hash in `tools/nebular_debug_437.py`
The upstream `tools/nebular_debug_437.py` downloads and verifies `tools/speed/flash_backend.py` from `gerard780/hanshow-rp2040-programmer` at commit `6a044d631763308db7dfca55a9e2ec87ba63513b`, but pins a mismatched SHA-256 hash:

* **Upstream pinned hash (fails verification):** `14e9eebbbc2191449bedf57b338fc44344d2fe06af1b2699457a7eed5c062101`
* **Actual file hash (fixed in this repo):** `b1be13ef8c37d944f6ee4acc7fc62ceff63ac804a23ccffe110f26bf9712b5cf`

Without this fix, the upstream script aborts with `Download hash mismatch: flash_backend.py` or `Cached dependency hash mismatch: flash_backend.py`. This is already corrected in [`tools/nebular_debug_437.py`](tools/nebular_debug_437.py).

### 2. Prebuilt firmware for **Adafruit QT Py RP2040** (remapped pins)
Upstream `hanshow-rp2040-programmer` targets the Waveshare RP2040-Zero / Raspberry Pi Pico (`GP0`, `GP1`, `GP2`). This repository adds a prebuilt **Adafruit QT Py RP2040** bridge image (`ENABLE_TAG_RESET=ON`) with remapped pins, while keeping the original RP2040-Zero / Pico UF2 available as an alternative.

| Signal | **Primary: Adafruit QT Py RP2040** | Alternative: RP2040-Zero / Pico |
| :--- | :--- | :--- |
| `SWS_TX` (via **`1 kΩ`** resistor) | **`GPIO24`** (`SDA` pad) | `GPIO0` (`GP0`) |
| `SWS_RX` (direct) | **`GPIO25`** (`SCL` pad) | `GPIO1` (`GP1`) |
| `TAG_RESET` (`NRST`, direct) | **`GPIO20`** (`TX` pad) | `GPIO2` (`GP2`) |
| `TAG_TX` *(optional UART)* | `GPIO4` (`MI` / `MISO` pad) | `GPIO4` (`GP4`) |
| `TAG_RX` *(optional UART)* | `GPIO5` (`RX` pad) | `GPIO5` (`GP5`) |

Pin change applied in [`rp2040-qtpy/qtpy-pins.patch`](rp2040-qtpy/qtpy-pins.patch):
```c
// Original (RP2040-Zero / Pico):
enum { SWS_TX = 0, SWS_RX = 1, TAG_RESET = 2, TAG_TX = 4, TAG_RX = 5 };

// Adafruit QT Py RP2040:
enum { SWS_TX = 24, SWS_RX = 25, TAG_RESET = 20, TAG_TX = 4, TAG_RX = 5 };
```

### 3. Additional notes from hardware testing
* **Converter filename:** Upstream documentation mentions `z2m/zbee437.js` in some places, but the actual file is **[`z2m/zbee437.mjs`](z2m/zbee437.mjs)**.
* **macOS serial port detection:** Both USB CDC interfaces (`if00` and `if02`) report `"role": "unknown"` on macOS, so always pass `--flash-port` and `--uart-port` explicitly after running `--list-ports`.
* **Waveform CRC-16 check at `0x78000`:** On some 437Q-N revisions, the CRC-16 snippet in [`docs/FLASHING.md`](docs/FLASHING.md) reports `stored=0xFFFF` because bytes `0x78000..0x78187` are `0xFF` and data begins at `0x78188..0x7993F`. This is safe — the flasher strictly refuses any write or erase command targeting `>= 0x78000`.

---

## Repository Contents

| Path | Description |
| :--- | :--- |
| [`tools/nebular_debug_437.py`](tools/nebular_debug_437.py) | CLI flasher with fixed `flash_backend.py` hash, dual 512 KiB backup verification, upper-flash `>= 0x78000` write guard, NV cleanup, and full readback verification |
| [`tools/probe_437.py`](tools/probe_437.py) | Read-only SWire runtime diagnostics |
| [`rp2040-qtpy/hanshow_pio_bridge_qtpy.uf2`](rp2040-qtpy/hanshow_pio_bridge_qtpy.uf2) | **(Primary)** Prebuilt bridge v1.6 UF2 for **Adafruit QT Py RP2040** (`ENABLE_TAG_RESET=ON`, SHA-256: `e321a6fb3d44cea0b41cfa038fcf0926ff6a0df7b65caacc195adaa8d175b304`) |
| [`rp2040-qtpy/qtpy-pins.patch`](rp2040-qtpy/qtpy-pins.patch) | Pin-remapping patch against `gerard780/hanshow-rp2040-programmer` |
| [`rp2040-original/hanshow_pio_bridge.uf2`](rp2040-original/hanshow_pio_bridge.uf2) | *(Alternative)* Original bridge v1.6 UF2 for **Waveshare RP2040-Zero / Raspberry Pi Pico** (`reset_enabled: true`, SHA-256: `55a226a09190eaf8bae327b0671f9c1d1d261f7001a51e233e2f23a95c454a51`) |
| [`rp2040-original/manifest.json`](rp2040-original/manifest.json) | Upstream build metadata and checksums for `hanshow_pio_bridge.uf2` |
| [`ZBee437.bin`](ZBee437.bin) | Prebuilt ZBee437 v0.9.5 Zigbee 3.0 firmware image for 437Q-N |
| [`z2m/zbee437.mjs`](z2m/zbee437.mjs) | External converter for **Zigbee2MQTT** |
| [`ha/`](ha/) | Home Assistant automation blueprints (`dashboard`, `sensor`, `alert`, `nfc_tap`) |
| [`docs/FLASHING.md`](docs/FLASHING.md) | Upstream technical flashing & recovery reference |
| [`docs/QUICK_START.md`](docs/QUICK_START.md) | Quick reference for pairing and everyday use |
| [`docs/ota/index.json`](docs/ota/index.json) | Zigbee2MQTT OTA metadata |
| [`RELIABILITY.md`](RELIABILITY.md) | Why wired writes must use the Python CLI instead of WebSerial |
| [`README_UPSTREAM.md`](README_UPSTREAM.md) | Original `steanlab/ZBEE437` README |

---

## Hardware Safety Rules

Read before soldering anything:

* **Disconnect or desolder the `CF332544` battery first.** It is a **primary (non-rechargeable) `3.0 V` Li-CFx cell**. Never apply external `3.3 V` while the battery is connected.
* Power the tag exclusively from the programmer's **`3V` / `3V3` (`3.3 V`)** pin — **never `5 V`**.
* Connect only to the MCU-side debug pads (`NRST`, `SWS`, `VCC`, `GND`). Avoid the high-voltage e-paper charge-pump test pads near the FPC (`VGH`, `VGL`, `VSH1`, `VSH2`, `VSL`, `VCOM`).

---

## Step-by-Step Flashing Guide

### Step 1: Flash the RP2040 Programmer (One-Time)

#### Primary option: **Adafruit QT Py RP2040** *(remapped pins)*
1. Hold **BOOT** on the QT Py RP2040 and plug it into USB (`RPI-RP2` mass-storage drive mounts).
2. Copy [`rp2040-qtpy/hanshow_pio_bridge_qtpy.uf2`](rp2040-qtpy/hanshow_pio_bridge_qtpy.uf2) to `RPI-RP2`.
3. The board reboots and enumerates as `Hanshow PIO Readback + UART` (`VID:PID = CAFE:4012`, two USB CDC ports).

<details>
<summary>Building from source (optional)</summary>

```bash
git clone https://github.com/gerard780/hanshow-rp2040-programmer.git
cd hanshow-rp2040-programmer
git apply /path/to/z2m-eink-screen/rp2040-qtpy/qtpy-pins.patch
cmake -S . -B build-qtpy -G Ninja \
  -DPICO_SDK_PATH=/path/to/pico-sdk \
  -DPICO_BOARD=adafruit_qtpy_rp2040 \
  -DENABLE_TAG_RESET=ON \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build-qtpy
# Output: build-qtpy/hanshow_pio_bridge.uf2
```
</details>

#### Alternative option: **Waveshare RP2040-Zero / Raspberry Pi Pico** *(original pinout)*
1. Hold **BOOT** (or **BOOTSEL**) and plug the board into USB (`RPI-RP2` drive mounts).
2. Copy [`rp2040-original/hanshow_pio_bridge.uf2`](rp2040-original/hanshow_pio_bridge.uf2) to `RPI-RP2`.
3. The board reboots and enumerates identically as `Hanshow PIO Readback + UART` (`VID:PID = CAFE:4012`).

---

### Step 2: Wire the Programmer to the 437Q-N Tag

#### Primary option: **Adafruit QT Py RP2040**

| QT Py RP2040 Pad / GPIO | Wiring | 437Q-N Tag Pad |
| :--- | :--- | :--- |
| **`SDA` (`GPIO24`)** | Through **`1 kΩ`** resistor | **`SWS`** |
| **`SCL` (`GPIO25`)** | Direct wire | **`SWS`** (tag side of resistor) |
| **`TX` (`GPIO20`)** | Direct wire | **`NRST`** |
| **`3V`** (`3.3 V`) | Direct wire (never `5 V`) | **`VCC`** *(battery removed)* |
| **`GND`** | Direct wire | **`GND`** |

```text
QT Py RP2040                      Hanshow 437Q-N
SDA (GPIO24) ---[ 1 kΩ ]---+----  SWS
SCL (GPIO25) --------------+
TX  (GPIO20) -------------------  NRST
3V           -------------------  VCC  (battery disconnected)
GND          -------------------  GND
```

#### Alternative option: **Waveshare RP2040-Zero / Raspberry Pi Pico**

| RP2040-Zero / Pico Pin | Wiring | 437Q-N Tag Pad |
| :--- | :--- | :--- |
| **`GP0` (`GPIO0`)** | Through **`1 kΩ`** resistor | **`SWS`** |
| **`GP1` (`GPIO1`)** | Direct wire | **`SWS`** (tag side of resistor) |
| **`GP2` (`GPIO2`)** | Direct wire | **`NRST`** |
| **`3V3`** (`3.3 V`) | Direct wire (never `5 V`) | **`VCC`** *(battery removed)* |
| **`GND`** | Direct wire | **`GND`** |

```text
RP2040-Zero / Pico                Hanshow 437Q-N
GP0 (GPIO0)  ---[ 1 kΩ ]---+----  SWS
GP1 (GPIO1)  --------------+
GP2 (GPIO2)  -------------------  NRST
3V3          -------------------  VCC  (battery disconnected)
GND          -------------------  GND
```

> Tag UART pads (`TAG_TX` = `GPIO4`, `TAG_RX` = `GPIO5`) are optional — both USB CDC interfaces simply need to enumerate on the host.  
> **Steps 3–7 are identical for both programmer boards.**

---

### Step 3: Set Up Python Environment

```bash
git clone https://github.com/walczak71/z2m-eink-screen.git
cd z2m-eink-screen
python3 -m venv venv
source venv/bin/activate
python3 -m pip install pyserial pyusb libusb-package
```

On **Linux**, add a `udev` rule to avoid running with `sudo`:
```text
ATTRS{idVendor}=="cafe", ATTRS{idProduct}=="4012", MODE="0666"
```

---

### Step 4: Identify the Serial Ports

```bash
python3 tools/nebular_debug_437.py --list-ports
```

Look for the **two** entries with `"description": "Hanshow PIO Readback + UART"` (`vid: 51966`, `pid: 16402` / `CAFE:4012`):
* **Lower port number** (interface 0, e.g. `/dev/cu.usbmodem101` on macOS or `/dev/ttyACM0` on Linux) → **`--flash-port`** (SWS)
* **Higher port number** (interface 2, e.g. `/dev/cu.usbmodem103` on macOS or `/dev/ttyACM1` on Linux) → **`--uart-port`** (UART)

Always re-check with `--list-ports` if you replug the board, as port numbers can change.

---

### Step 5: Capture a Read-Only Factory Backup

```bash
python3 tools/nebular_debug_437.py \
  --flash-port <FLASH_PORT> \
  --uart-port <UART_PORT> \
  --custom-firmware ZBee437.bin --seconds 5
```

Verify in the output:
* `device_verified`: `chip_id: "026255"`, `jedec: "eb6013"` (or `"681013"`), `protection_original: "0x2c"` (or `"0x382c"`)
* Two identical `snapshot_saved` events (`before-1.bin` and `before-2.bin` share the exact same `sha256` and `md5`)
* `plan_verified`: `sectors: 58`, `preserve_start: "0x2e000"`
* `backup_only_no_flash_writes` and `cpu_reset_verified`

> **Keep `nebular-debug-<timestamp>/before-1.bin` somewhere safe.** Backups contain per-unit factory data and are excluded from Git via `.gitignore`.

*(Note: `"ok": false` inside the initial `device_verified` log line is just the default value before the read finishes; check the final `report.json` for `"ok": true`. `"bytes": 0` in `uart_finished` is expected when tag UART pads are not wired.)*

---

### Step 6: Flash `ZBee437.bin`

```bash
python3 tools/nebular_debug_437.py \
  --apply \
  --flash-port <FLASH_PORT> \
  --uart-port <UART_PORT> \
  --custom-firmware ZBee437.bin --seconds 15
```

Flashing runs in safe `conservative` mode (`64`-byte chunks at `921600` baud) and takes roughly **6–7 minutes** including full 512 KiB readback verification.

Look for these events at the end:
* `whole_flash_verified` with **`"factory_and_upper_flash_equal": true`**
* `protection_restored` (`"0x2c"` or `"0x382c"`)
* `cpu_reset_verified`

Within ~1 second after reset, the green LED blinks **twice**, and within **~28 seconds** the screen refreshes to **`ZBee437 / Waiting...`**.

---

### Step 7: Disconnect Programmer & Reattach Battery

1. **Unplug the RP2040 board from USB first.**
2. Desolder all programmer leads (`3V`/`3V3`, `GND`, `SWS`, `NRST`). Leaving `SWS` attached interferes with shared pin `PA7` (blue LED) on boot.
3. Reattach the `CF332544` battery (double-check polarity) once Zigbee2MQTT is ready to pair.

---

## Zigbee2MQTT Setup (Docker + Mosquitto)

ZBee437 requires **Zigbee2MQTT** (not ZHA).

> **Tip for multi-floor setups:** A single Zigbee coordinator cannot run in both ZHA and Zigbee2MQTT simultaneously, and separate USB dongles create separate meshes. If you already run ZHA elsewhere (e.g., in a garage/basement), consider either migrating to a single Z2M mesh **or** placing a networked PoE/LAN coordinator (such as an **SMLIGHT SLZB-06** / **SLZB-06M**) near the displays on a non-overlapping Zigbee channel (e.g., channel `25`).

### 1. Create directories and `docker-compose.yml`

```bash
mkdir -p ~/zigbee2mqtt/data/external_converters
```

Example `~/zigbee2mqtt/docker-compose.yml`:
```yaml
services:
  zigbee2mqtt:
    container_name: zigbee2mqtt
    image: ghcr.io/koenkk/zigbee2mqtt:latest
    restart: unless-stopped
    volumes:
      - ./data:/app/data
      - /run/udev:/run/udev:ro
    ports:
      - "8080:8080"
    environment:
      - TZ=UTC
```

### 2. Example `~/zigbee2mqtt/data/configuration.yaml`

```yaml
homeassistant:
  enabled: true

mqtt:
  base_topic: zigbee2mqtt
  server: mqtt://<MQTT_BROKER_IP>:1883
  # user: <MQTT_USER>          # uncomment if broker requires auth
  # password: <MQTT_PASSWORD>

serial:
  # Networked PoE/LAN coordinator (e.g. SLZB-06):
  port: tcp://<COORDINATOR_IP>:6638
  adapter: zstack   # use 'zstack' for CC2652P (SLZB-06) or 'ember' for EFR32MG21 (SLZB-06M)
  # Or for a local USB coordinator:
  # port: /dev/serial/by-id/<YOUR_DONGLE>

frontend:
  enabled: true
  port: 8080

advanced:
  channel: 25       # pick a channel that does not overlap any existing Zigbee network
  network_key: GENERATE
  pan_id: GENERATE
  ext_pan_id: GENERATE

# Optional: wireless OTA updates for ZBee437
ota:
  zigbee_ota_override_index_location: https://steanlab.github.io/ZBEE437/ota/index.json
```

### 3. Install the external converter

Copy [`z2m/zbee437.mjs`](z2m/zbee437.mjs) into `data/external_converters/`:
```bash
scp z2m/zbee437.mjs <USER>@<SERVER_IP>:~/zigbee2mqtt/data/external_converters/zbee437.mjs
```

> Zigbee2MQTT 2.x loads `.mjs` files inside `data/external_converters/` automatically on startup. On Zigbee2MQTT 1.x, also add:
> ```yaml
> external_converters:
>   - external_converters/zbee437.mjs
> ```

### 4. Start, Pair & Add to Home Assistant

```bash
cd ~/zigbee2mqtt
docker compose up -d
docker logs --tail 50 zigbee2mqtt
```

1. Open the Zigbee2MQTT web UI (`http://<SERVER_IP>:8080`).
2. Enable **Permit join**.
3. Power the tag (connect battery, or tap with an NFC-enabled phone if already powered).
4. Wait **20–30 seconds** for pairing and interview to finish. The display automatically appears in Home Assistant under **Settings → Devices & Services → MQTT**.

Ready-made Home Assistant blueprints are located in [`ha/`](ha/):
* `zbee437_dashboard.yaml`
* `zbee437_sensor.yaml`
* `zbee437_alert.yaml`
* `zbee437_nfc_tap.yaml`

---

## Re-Flashing, Recovery & OTA

### Wired re-flash while preserving Zigbee pairing (`--no-wipe-nv`)
```bash
python3 tools/nebular_debug_437.py \
  --apply --no-wipe-nv \
  --flash-port <FLASH_PORT> \
  --uart-port <UART_PORT> \
  --custom-firmware ZBee437.bin --seconds 15
```

### Restoring stock firmware from a saved backup
```bash
python3 - <<'EOF'
from pathlib import Path
Path("factory_app.bin").write_bytes(Path("nebular-debug-<TIMESTAMP>/before-1.bin").read_bytes()[:0x2E000])
EOF
python3 tools/nebular_debug_437.py \
  --apply --no-wipe-nv --allow-non-zbee \
  --flash-port <FLASH_PORT> \
  --uart-port <UART_PORT> \
  --custom-firmware factory_app.bin --seconds 10
```

### Future firmware updates
After the initial wired flash, update wirelessly over Zigbee **OTA** in Zigbee2MQTT (no re-soldering required).

---

## Troubleshooting

* **`RuntimeError: SWS calibration failed` or stalls at `Activate (3000 ms)...`:**  
  The TLSR8258 enters deep sleep quickly. Briefly disconnect and reconnect `3V`/`3V3` on the tag and immediately re-run the command. Double-check solder joints, the `1 kΩ` resistor on `SWS_TX`, and that `SWS_RX` connects to the **tag side** of the resistor.
* **`Download hash mismatch` / `Cached dependency hash mismatch: flash_backend.py`:**  
  Delete `nebular-debug-cache/` and ensure you are running this repository's patched [`tools/nebular_debug_437.py`](tools/nebular_debug_437.py).
* **`Cannot identify sws port`:**  
  Run `--list-ports` and pass `--flash-port` and `--uart-port` explicitly.
* **Web Flasher fails to write:**  
  Browser WebSerial writes are unsupported on 437Q-N — use it only for read-only backups (see [`RELIABILITY.md`](RELIABILITY.md)).
* **`low_battery_skip` status:**  
  Below `2.55 V` screen refreshes are skipped safely. Avoid refreshing more often than every 5–15 minutes; use `notify_led` for frequent alerts.
* **Tag does not pair in ZHA:**  
  Expected — ZBee437 is only supported in **Zigbee2MQTT** with [`z2m/zbee437.mjs`](z2m/zbee437.mjs).
