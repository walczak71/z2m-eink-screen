# z2m-eink-screen (Hanshow Nebular Pro 437Q-N → Zigbee2MQTT)

Osobiste, gotowe do ponownego użycia repozytorium z instrukcją krok po kroku do przerabiania cenówek **Hanshow Nebular Pro 437Q-N** (4.37", `516x368`, 4-kolorowy e-paper BWRY, `TLSR8258`) na natywny **Zigbee 3.0** dla **Zigbee2MQTT / Home Assistant**.

---

## Pochodzenie projektu (fork / źródła)

To repozytorium bazuje na dwóch projektach upstream:

1. **Firmware, flasher, konwerter Z2M i blueprinty HA:**  
   [`steanlab/ZBEE437`](https://github.com/steanlab/ZBEE437) — bazowy commit: `f88d6abe1593c0c1988507cbf6795116d6cac8b9`  
   Oryginalny README został zachowany jako [`README_UPSTREAM.md`](README_UPSTREAM.md).  
   Dołączona binarka [`ZBee437.bin`](ZBee437.bin) to wydanie **v0.9.5** (`187444` B, SHA-256: `2f07da8d8fc225188de073e2662cd83af6f5166d4ab9c2ee9dd96fad16ce5487`).
2. **Firmware programatora RP2040 (PIO SWire bridge):**  
   [`gerard780/hanshow-rp2040-programmer`](https://github.com/gerard780/hanshow-rp2040-programmer) — bazowy commit: `ef7935e33a41d4600b972e2c2ac56644bbcb8dd7` (wersja mostka `v1.6`).

---

## Co było zepsute w oryginale i co zostało zmienione

W stosunku do oryginału wprowadzono poniższe poprawki — **dzięki nim całość działa bez błędów**:

### 1. Błędny hash SHA-256 w `tools/nebular_debug_437.py` (naprawione)
Oryginalny skrypt z `steanlab/ZBEE437` weryfikuje pobierany plik `tools/speed/flash_backend.py` z commita `6a044d631763308db7dfca55a9e2ec87ba63513b` repozytorium `gerard780/hanshow-rp2040-programmer`.

* **Hash wpisany w oryginale (nie zgadzał się):** `14e9eebbbc2191449bedf57b338fc44344d2fe06af1b2699457a7eed5c062101`
* **Faktyczny hash tego pliku (poprawiony tutaj):** `b1be13ef8c37d944f6ee4acc7fc62ceff63ac804a23ccffe110f26bf9712b5cf`

Przez tę niezgodność oryginalny skrypt kończył się błędem:
`RuntimeError: Download hash mismatch: flash_backend.py` / `Cached dependency hash mismatch: flash_backend.py`.  
W tym repozytorium linia w [`tools/nebular_debug_437.py`](tools/nebular_debug_437.py) jest już poprawiona.

### 2. Zmienione piny programatora pod płytkę **Adafruit QT Py RP2040**
Oryginalny firmware `gerard780/hanshow-rp2040-programmer` jest przygotowany pod **Waveshare RP2040-Zero / Raspberry Pi Pico** (`GP0`, `GP1`, `GP2`). Dla płytki **Adafruit QT Py RP2040** zostały zmienione piny w `src/main.c` i skompilowany gotowy obraz z włączonym resetem (`ENABLE_TAG_RESET=ON`).

Gotowe pliki znajdziesz w [`rp2040-qtpy/`](rp2040-qtpy/):
* [`rp2040-qtpy/hanshow_pio_bridge_qtpy.uf2`](rp2040-qtpy/hanshow_pio_bridge_qtpy.uf2) — gotowy firmware do wgrania na QT Py RP2040 (SHA-256: `e321a6fb3d44cea0b41cfa038fcf0926ff6a0df7b65caacc195adaa8d175b304`)
* [`rp2040-qtpy/qtpy-pins.patch`](rp2040-qtpy/qtpy-pins.patch) — dokładnie ta zmiana w `src/main.c`

| Sygnał | Oryginał (RP2040-Zero / Pico) | Nasza wersja (Adafruit QT Py RP2040) | Oznaczenie padu na QT Py |
| :--- | :--- | :--- | :--- |
| `SWS_TX` (przez rezystor **`1 kΩ`**) | `GPIO0` (`GP0`) | **`GPIO24`** | **`SDA`** |
| `SWS_RX` (bezpośrednio) | `GPIO1` (`GP1`) | **`GPIO25`** | **`SCL`** |
| `TAG_RESET` (`NRST`, bezpośrednio) | `GPIO2` (`GP2`) | **`GPIO20`** | **`TX`** |
| `TAG_TX` *(opcjonalnie, UART)* | `GPIO4` (`GP4`) | `GPIO4` | `MI` (`MISO`) |
| `TAG_RX` *(opcjonalnie, UART)* | `GPIO5` (`GP5`) | `GPIO5` | `RX` |

Zmieniona linia w `src/main.c`:
```c
// Oryginał:
enum { SWS_TX = 0, SWS_RX = 1, TAG_RESET = 2, TAG_TX = 4, TAG_RX = 5 };

// Adafruit QT Py RP2040 (w tym repo):
enum { SWS_TX = 24, SWS_RX = 25, TAG_RESET = 20, TAG_TX = 4, TAG_RX = 5 };
```

### 3. Drobne różnice i pułapki wykryte podczas testów
* **Nazwa konwertera Z2M:** oryginalne `README.md` wspomina o `z2m/zbee437.js`, ale rzeczywisty plik w repozytorium to **[`z2m/zbee437.mjs`](z2m/zbee437.mjs)** (rozszerzenie `.mjs`).
* **Porty na macOS:** oba porty CDC programatora (`if00` i `if02`) raportują `"role": "unknown"`. Z tego powodu zawsze podajemy jawnie `--flash-port` i `--uart-port` (patrz Krok 5).
* **Sprawdzenie CRC-16 pod `0x78000` z `docs/FLASHING.md`:** na przetestowanym egzemplarzu 437Q-N zwraca `stored=0xFFFF`, ponieważ bajty `0x78000..0x78187` to `0xFF`, a dane zaczynają się dopiero od `0x78188..0x7993F`. Flasher blokuje **wszelkie** zapisy/kasowania w zakresie `>= 0x78000`, więc ta strefa pozostaje nienaruszona.

---

## Zawartość repozytorium

| Ścieżka | Opis |
| :--- | :--- |
| [`tools/nebular_debug_437.py`](tools/nebular_debug_437.py) | CLI flasher z poprawionym hashem `flash_backend.py`, podwójnym backupem `512 KiB`, ochroną `>= 0x78000`, czyszczeniem NV i weryfikacją całego flasha |
| [`tools/probe_437.py`](tools/probe_437.py) | Diagnostyka SWire tylko do odczytu |
| [`rp2040-qtpy/hanshow_pio_bridge_qtpy.uf2`](rp2040-qtpy/hanshow_pio_bridge_qtpy.uf2) | **(Główny)** Gotowy firmware programatora pod **Adafruit QT Py RP2040** (bridge v1.6, `ENABLE_TAG_RESET=ON`) |
| [`rp2040-qtpy/qtpy-pins.patch`](rp2040-qtpy/qtpy-pins.patch) | Patch pinów dla `gerard780/hanshow-rp2040-programmer` (wersja QT Py RP2040) |
| [`rp2040-original/hanshow_pio_bridge.uf2`](rp2040-original/hanshow_pio_bridge.uf2) | *(Opcjonalny)* Oryginalny firmware programatora pod **Waveshare RP2040-Zero / Raspberry Pi Pico** (bridge v1.6, `ENABLE_TAG_RESET=ON`) |
| [`rp2040-original/manifest.json`](rp2040-original/manifest.json) | Metadane i sumy kontrolne oryginalnego pliku `hanshow_pio_bridge.uf2` |
| [`ZBee437.bin`](ZBee437.bin) | Firmware Zigbee 3.0 `v0.9.5` dla 437Q-N (`187444` B) |
| [`z2m/zbee437.mjs`](z2m/zbee437.mjs) | Konwerter zewnętrzny dla **Zigbee2MQTT** |
| [`ha/`](ha/) | Gotowe blueprinty do Home Assistanta (`dashboard`, `sensor`, `alert`, `nfc_tap`) |
| [`docs/FLASHING.md`](docs/FLASHING.md) | Oryginalna dokumentacja techniczna (ang.) |
| [`docs/QUICK_START.md`](docs/QUICK_START.md) | Skrócona instrukcja użycia (ang.) |
| [`docs/ota/index.json`](docs/ota/index.json) | Indeks OTA |
| [`RELIABILITY.md`](RELIABILITY.md) | Opis niezawodności i czemu nie używać Web Flashera do zapisu |
| [`README_UPSTREAM.md`](README_UPSTREAM.md) | Kopia oryginalnego `README.md` ze `steanlab/ZBEE437` |

> **Ważne:** Katalogi `nebular-debug-*/` (indywidualne backupy `before-1.bin`, `before-2.bin`, `after.bin`, `report.json`) oraz `nebular-debug-cache/` są dodane do `.gitignore`, żeby **nie wrzucać prywatnych zrzutów flash / UID konkretnych cenówek** do gita. Trzymaj je bezpiecznie lokalnie na dysku!

---

## Instrukcja krok po kroku (kolejne cenówki 437Q-N)

### Krok 0: Bezpieczeństwo (obowiązkowe!)
* **Odłącz lub odlutuj baterię `CF332544`** zanim podłączysz cokolwiek z programatora! To jest **jednorazowa bateria `3.0 V` Li-CFx** — nie wolno jej ładować ani podawać napięcia `3.3 V` równolegle z baterią.
* Zasilaj cenówkę wyłącznie z pinu **`3V`** (`3.3 V`) programatora — **nigdy z `5 V`**.
* Lutuj tylko do padów debugowania po stronie MCU (`NRST`, `SWS`, `VCC`, `GND`). Nie dotykaj padów wysokiego napięcia przy taśmie ekranu (`VGH`, `VGL`, `VSH1`, `VSH2`, `VSL`, `VCOM`).

---

### Krok 1: Przygotowanie programatora (jednorazowo)

#### Opcja główna: **Adafruit QT Py RP2040** *(zmienione piny)*
**Najprościej (gotowy plik `.uf2`):**
1. Przytrzymaj przycisk **BOOT** na QT Py RP2040 i podłącz go do komputera po USB (zamontuje się dysk `RPI-RP2`).
2. Skopiuj plik [`rp2040-qtpy/hanshow_pio_bridge_qtpy.uf2`](rp2040-qtpy/hanshow_pio_bridge_qtpy.uf2) na ten dysk.
3. Płytka zrestartuje się sama i zgłosi jako `Hanshow PIO Readback + UART` (`VID:PID = CAFE:4012`, 2 porty szeregowe CDC).

**Gdybyś kiedyś chciał skompilować od zera:**
```bash
git clone https://github.com/gerard780/hanshow-rp2040-programmer.git
cd hanshow-rp2040-programmer
git apply /ścieżka/do/z2m-eink-screen/rp2040-qtpy/qtpy-pins.patch
cmake -S . -B build-qtpy -G Ninja \
  -DPICO_SDK_PATH=/ścieżka/do/pico-sdk \
  -DPICO_BOARD=adafruit_qtpy_rp2040 \
  -DENABLE_TAG_RESET=ON \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build-qtpy
# wynik: build-qtpy/hanshow_pio_bridge.uf2
```

#### Opcja dodatkowa: **Oryginalny Waveshare RP2040-Zero / Raspberry Pi Pico** *(standardowe piny)*
Jeśli masz oryginalną płytkę RP2040-Zero (lub Pico) i chcesz użyć standardowego układu pinów (`GP0`, `GP1`, `GP2`):
1. Przytrzymaj **BOOT** (lub **BOOTSEL**) na płytce i podłącz ją po USB (zamontuje się dysk `RPI-RP2`).
2. Skopiuj gotowy oryginalny plik [`rp2040-original/hanshow_pio_bridge.uf2`](rp2040-original/hanshow_pio_bridge.uf2) (bridge `v1.6`, `reset_enabled: true`, SHA-256: `55a226a09190eaf8bae327b0671f9c1d1d261f7001a51e233e2f23a95c454a51`).
3. Płytka zrestartuje się sama i zgłosi identycznie jako `Hanshow PIO Readback + UART` (`VID:PID = CAFE:4012`).

---

### Krok 2: Podłączenie programatora do cenówki 437Q-N

#### Opcja główna: **Adafruit QT Py RP2040** *(zmienione piny)*

| QT Py RP2040 (pad / GPIO) | Połączenie | Pad na cenówce 437Q-N |
| :--- | :--- | :--- |
| **`SDA` (`GPIO24`)** | przez **rezystor `1 kΩ`** | **`SWS`** |
| **`SCL` (`GPIO25`)** | bezpośredni przewód | **`SWS`** (po stronie cenówki, za rezystorem) |
| **`TX` (`GPIO20`)** | bezpośredni przewód | **`NRST`** |
| **`3V`** (`3.3 V`) | bezpośredni przewód (nie `5 V`!) | **`VCC`** *(bateria odłączona!)* |
| **`GND`** | bezpośredni przewód | **`GND`** |

*(UART `TAG_TX`=`GPIO4`/`MI` oraz `TAG_RX`=`GPIO5`/`RX` są opcjonalne — nie musisz ich lutować, ale oba porty USB CDC muszą być widoczne w systemie.)*

```text
QT Py RP2040                      Hanshow 437Q-N
SDA (GPIO24) ---[ 1 kΩ ]---+----  SWS
SCL (GPIO25) --------------+
TX  (GPIO20) -------------------  NRST
3V           -------------------  VCC  (bateria odłączona!)
GND          -------------------  GND
```

#### Opcja dodatkowa: **Oryginalny Waveshare RP2040-Zero / Raspberry Pi Pico** *(standardowe piny)*

| RP2040-Zero / Pico | Połączenie | Pad na cenówce 437Q-N |
| :--- | :--- | :--- |
| **`GP0` (`GPIO0`)** | przez **rezystor `1 kΩ`** | **`SWS`** |
| **`GP1` (`GPIO1`)** | bezpośredni przewód | **`SWS`** (po stronie cenówki, za rezystorem) |
| **`GP2` (`GPIO2`)** | bezpośredni przewód | **`NRST`** |
| **`3V3`** (`3.3 V`) | bezpośredni przewód (nie `5 V`!) | **`VCC`** *(bateria odłączona!)* |
| **`GND`** | bezpośredni przewód | **`GND`** |

*(Opcjonalny UART: `GP4` = `TX` programatora → `RX` taga, `GP5` = `RX` programatora ← `TX` taga.)*

```text
RP2040-Zero / Pico                Hanshow 437Q-N
GP0 (GPIO0)  ---[ 1 kΩ ]---+----  SWS
GP1 (GPIO1)  --------------+
GP2 (GPIO2)  -------------------  NRST
3V3          -------------------  VCC  (bateria odłączona!)
GND          -------------------  GND
```

> **Dalsze kroki (Krok 3–7) są identyczne dla obu płytek** — Python, `--list-ports`, backup i `--apply` działają dokładnie tak samo.

---

### Krok 3: Środowisko Python (na macOS / Linux)

```bash
git clone https://github.com/walczak71/z2m-eink-screen.git
cd z2m-eink-screen
python3 -m venv venv
source venv/bin/activate
python3 -m pip install pyserial pyusb libusb-package
```

*(Na Linuxie dodaj regułę udev, żeby nie używać `sudo`:)*
```text
ATTRS{idVendor}=="cafe", ATTRS{idProduct}=="4012", MODE="0666"
```

---

### Krok 4: Znajdź porty programatora

```bash
python3 tools/nebular_debug_437.py --list-ports
```

Szukaj **dwóch** wpisów z opisem `"Hanshow PIO Readback + UART"` (`vid: 51966`, `pid: 16402`, czyli `CAFE:4012`).  
Na macOS przykładowo wyglądają tak:
* **`/dev/cu.usbmodem101`** — mniejszy numer = interfejs 0 (**`--flash-port`** / SWS)
* **`/dev/cu.usbmodem103`** — większy numer = interfejs 2 (**`--uart-port`** / UART)

*(Na kolejnym podłączeniu numery mogą się zmienić, np. `1101` i `1103` — zawsze sprawdź przez `--list-ports`!)*

---

### Krok 5: Backup fabryczny (tylko odczyt, bezpieczne)

```bash
python3 tools/nebular_debug_437.py \
  --flash-port /dev/cu.usbmodem101 \
  --uart-port /dev/cu.usbmodem103 \
  --custom-firmware ZBee437.bin --seconds 5
```

Czego szukać w logu:
* `device_verified` z `chip_id: "026255"`, `jedec: "eb6013"` (lub `"681013"`), `protection_original: "0x2c"` (lub `"0x382c"`)
* Dwa identyczne `snapshot_saved` (`before-1.bin` i `before-2.bin` mają ten sam `sha256` i `md5`)
* `plan_verified` (`sectors: 58`, `preserve_start: "0x2e000"`)
* `backup_only_no_flash_writes`
* `cpu_reset_verified`

> **Zachowaj wygenerowany katalog `nebular-debug-<timestamp>/` (szczególnie `before-1.bin`) poza gitem!** To jedyna kopia fabrycznej kalibracji i firmware'u tej konkretnej cenówki.

*(Uwaga: `ok: false` w linii `device_verified` to tylko wartość początkowa sprzed zakończenia odczytu — liczy się końcowy `report.json`, gdzie powinno być `"ok": true`. Natomiast `uart_finished: bytes: 0` jest normalne, jeśli nie podłączasz UART.)*

---

### Krok 6: Wgranie `ZBee437.bin` (`--apply`)

```bash
python3 tools/nebular_debug_437.py \
  --apply \
  --flash-port /dev/cu.usbmodem101 \
  --uart-port /dev/cu.usbmodem103 \
  --custom-firmware ZBee437.bin --seconds 15
```

Wgrywanie 58 sektorów w bezpiecznym trybie `conservative` (64 B, `921600` baud) trwa około **6–7 minut** (razem z pełną weryfikacją `after.bin`).

Na końcu musisz zobaczyć:
* `whole_flash_verified` z **`"factory_and_upper_flash_equal": true`**
* `protection_restored` (`"0x2c"` lub `"0x382c"`)
* `cpu_reset_verified`

Po zakończeniu (w ciągu ~1 s) zielona dioda mignie **2 razy**, a w ciągu **~28 sekund** ekran odświeży się do napisu: **`ZBee437 / Waiting...`**.

---

### Krok 7: Odłączenie programatora i bateria
1. **Najpierw odłącz QT Py RP2040 od USB.**
2. Odlutuj wszystkie przewody programatora (`3V`, `GND`, `SWS`, `NRST`).  
   *(Zostawienie `SWS` na padzie `PA7` zakłóca rozruch i może powodować mruganie niebieskiej diody.)*
3. **Nie lutuj baterii, dopóki nie odłączysz programatora!** Przylutuj baterię `CF332544` (sprawdź polaryzację `+` / `-`) dopiero w momencie, gdy chcesz sparować cenówkę w Zigbee2MQTT.

---

## Konfiguracja Zigbee2MQTT (Docker + koordynator PoE + Mosquitto)

> **Ważne:** ZBee437 działa **wyłącznie z Zigbee2MQTT** (nie działa z integracją ZHA w Home Assistant).  
> Przy rozdzieleniu piętra od garażu najlepiej użyć sieciowego koordynatora PoE (np. **SMLIGHT SLZB-06** / **SLZB-06M**) postawionego na piętrze oraz osobnego kanału Zigbee (np. `25`), żeby nie kolidował z istniejącą siecią ZHA.

### 1. Katalog i `docker-compose.yml` (obok `~/mosquitto`)

```bash
mkdir -p ~/zigbee2mqtt/data/external_converters
```

Przykładowy `~/zigbee2mqtt/docker-compose.yml` (uzupełnij sieć / adres Mosquitto):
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
      - TZ=Europe/Warsaw
```

### 2. Przykładowy `~/zigbee2mqtt/data/configuration.yaml`

```yaml
homeassistant:
  enabled: true

mqtt:
  base_topic: zigbee2mqtt
  server: mqtt://IP_SERWERA:1883
  # user: TWOJ_USER        # odkomentuj jeśli Mosquitto wymaga hasła
  # password: TWOJE_HASLO

serial:
  # Adres z panelu WWW koordynatora PoE (np. SLZB-06):
  port: tcp://IP_SLZB06:6638
  adapter: zstack   # zstack dla SLZB-06 (CC2652P) lub ember dla SLZB-06M (EFR32MG21)

frontend:
  enabled: true
  port: 8080

advanced:
  channel: 25       # wybierz inny kanał niż Twoje ZHA (np. 25, jeśli ZHA jest na 11/15/20)
  network_key: GENERATE
  pan_id: GENERATE
  ext_pan_id: GENERATE

# Automatyczne aktualizacje bezprzewodowe OTA dla ZBee437 (nie trzeba już lutować!):
ota:
  zigbee_ota_override_index_location: https://steanlab.github.io/ZBEE437/ota/index.json
```

### 3. Wrzuć konwerter `zbee437.mjs`

Z Maca na serwer:
```bash
scp z2m/zbee437.mjs serwer@IP_SERWERA:~/zigbee2mqtt/data/external_converters/zbee437.mjs
```

*(W Zigbee2MQTT 2.x pliki z `data/external_converters/` ładują się automatycznie po starcie/restarcie. Gdybyś używał starszego Z2M 1.x, dopisz w `configuration.yaml`:)*
```yaml
external_converters:
  - external_converters/zbee437.mjs
```

### 4. Uruchomienie i parowanie
```bash
cd ~/zigbee2mqtt
docker compose up -d
docker logs --tail 50 zigbee2mqtt
```
1. Otwórz panel Zigbee2MQTT (`http://IP_SERWERA:8080`).
2. Kliknij **Permit join**.
3. Podłącz / przylutuj baterię do cenówki (lub przyłóż telefon z NFC, jeśli już ma zasilanie).
4. Poczekaj **20–30 s** — ekran pojawi się w Z2M oraz automatycznie w Home Assistant (**Ustawienia → Urządzenia oraz usługi → MQTT**).

### 5. Blueprinty do Home Assistanta
Gotowe automatyzacje znajdziesz w katalogu [`ha/`](ha/):
* `zbee437_dashboard.yaml`
* `zbee437_sensor.yaml`
* `zbee437_alert.yaml`
* `zbee437_nfc_tap.yaml`

---

## Przydatne komendy na później

### Ponowne wgranie po kablu bez usuwania parowania Zigbee
```bash
python3 tools/nebular_debug_437.py \
  --apply --no-wipe-nv \
  --flash-port /dev/cu.usbmodem101 \
  --uart-port /dev/cu.usbmodem103 \
  --custom-firmware ZBee437.bin --seconds 15
```

### Przywrócenie fabrycznego firmware'u z backupu `before-1.bin`
```bash
python3 - <<'EOF'
from pathlib import Path
Path("factory_app.bin").write_bytes(Path("nebular-debug-XXXX/before-1.bin").read_bytes()[:0x2E000])
EOF
python3 tools/nebular_debug_437.py \
  --apply --no-wipe-nv --allow-non-zbee \
  --flash-port /dev/cu.usbmodem101 \
  --uart-port /dev/cu.usbmodem103 \
  --custom-firmware factory_app.bin --seconds 10
```

### Aktualizacja do nowszego wydania `ZBee437`
Po pierwszym wgraniu po kablu **wszystkie kolejne aktualizacje robisz bezprzewodowo przez OTA** bezpośrednio w Zigbee2MQTT (zakładka OTA).

---

## Rozwiązywanie problemów

* **`RuntimeError: SWS calibration failed` lub zawieszenie na `Activate (3000 ms)...`:**  
  TLSR8258 bardzo szybko wchodzi w deep sleep. Odłącz na chwilę `3V` od cenówki, podłącz z powrotem i od razu uruchom komendę. Sprawdź też luty, rezystor `1 kΩ` na `SDA`/`GPIO24` oraz czy `SCL`/`GPIO25` jest podpięte po stronie cenówki za rezystorem.
* **`Download hash mismatch` / `Cached dependency hash mismatch: flash_backend.py`:**  
  Stary błąd z upstream `steanlab/ZBEE437` (naprawiony w tym repo w `tools/nebular_debug_437.py`). Jeśli wcześniej pobrałeś złą wersję, usuń folder `nebular-debug-cache/` i uruchom ponownie.
* **`Cannot identify sws port`:**  
  Na macOS oba porty mają `role: "unknown"`. Uruchom `--list-ports` i podaj jawnie `--flash-port` oraz `--uart-port`.
* **Czy można używać Web Flashera (`steanlab.github.io/ZBEE437/`) do wgrywania?**  
  **Nie.** Zgodnie z [`RELIABILITY.md`](RELIABILITY.md) służy wyłącznie do odczytu/backupu — zapisy rób tylko przez `tools/nebular_debug_437.py`.
* **Błąd `status_code=low_battery_skip` lub krótkie życie baterii:**  
  Poniżej `2.55 V` cenówka pomija odświeżanie ekranu. Nie odświeżaj ekranu częściej niż co 5–15 minut (do szybkich alertów używaj `notify_led`).
* **Nie mogę sparować w ZHA:**  
  To normalne — ZBee437 wymaga **Zigbee2MQTT** i konwertera [`z2m/zbee437.mjs`](z2m/zbee437.mjs).
