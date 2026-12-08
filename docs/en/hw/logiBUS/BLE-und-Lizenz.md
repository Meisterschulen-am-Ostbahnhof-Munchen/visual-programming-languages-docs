# BLE and license check

This page describes BLE next to WiFi, the license check of the firmware and the tire pressure sensors (TPMS) that use both.

!!! warning "State: built, not tested on hardware"
    The statements come from the firmware development. I have not checked the commits myself.

    - **BLE next to WiFi** (LOGIBUS `41c832a8`, `edbfec48`): built, not tested on the board.
    - **License check** (LOGIBUS `f0da1d24`): developed, not tested on hardware. The exception is the test with a machine file, see below.
    - **TPMS library `logiBUS_tpms`**: developed, ELFs built, not tested on hardware. Minimum firmware `b-266-g5494b8ae`, the first build with the host tables from `c95b7662`.

## Minimum firmware per library

| Library | Minimum firmware |
| --- | --- |
| `logiBUS_wifi` 1.0.0 | from b-254 (`g995b6b3d`) |
| `logiBUS_tpms` 1.0.0 | from b-266 (`b-266-g5494b8ae`), the first build with the host tables from `c95b7662`. With `b-254` or older the ELF does not load because 14 symbols are missing (`logibus_ble_*`, `logibus_tpms_*`, `CIEC_TIME::setFromMilliSeconds`). The firmware recognizes Sysgration sensors (BSE-09T) only from b-290 (`b-290-gb8d76719`). |
| `logiBUS_ctis` 1.0.0 | from b-276 (`b-276-ga607c6f4`). With older firmware the ELF does not load because the symbols `ctis_link_*` are missing. |
| `logiBUS_io` (`logiBUS_PI_SLOW_ID`, `logiBUS_PI_SLOW_IDA`) | from b-290 (`v0.27-alpha-b-290-gb8d76719`). The new `logiBUS_io` ELF only loads on this firmware. |
| `logiBUS_io` (`logiBUS_PI_FREQ_ID`, `logiBUS_PI_FREQ_IDA`) | from b-294 (`v0.27-alpha-b-294-gd40aa7d6`). The ELF needs the symbols `elf_isr_gpio_period`, `elf_isr_gpio_period_init` and `elf_isr_gpio_period_read`, it does not load on b-290. The library stays at 3.3.0, so from the next release this also applies to `logiBUS_io` 3.3.0. Not tested on hardware (according to the firmware development the ELFs are built). |
| `logiBUS_onewire` (`DS18B20A`) | no new firmware needed |

Limits of the blocks with `IND`: at most 8 TPMS blocks at the same time (`TPMS_SENSOR` and `TPMS_LEARN` together) and 8 `WIFI_*` blocks together with `BLE_MODE`. Beyond that `STATUS` reports "more than 8 TPMS FBs with IND" or "more than 8 WiFi/BLE FBs with IND".

## BLE next to WiFi

BLE is a separate switch next to the WiFi mode. The firmware **only scans passively** and does not connect.

Espressif regulates the coexistence with a table (source: [RF Coexistence](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-guides/coexist.html) in the ESP-IDF programming guide; the table is the same for ESP32-S3 and ESP32-S31). WiFi and BLE share one RF path by time-division multiplexing.

| WiFi state | BLE scan | BLE advertising | BLE connected |
| --- | --- | --- | --- |
| STA: scan, connecting, connected | Y | Y | Y |
| SoftAP: sending beacons only | Y | Y | Y |
| SoftAP: a device is connecting or connected | C1 | C1 | C1 |
| Sniffer (receive) | C1 | C1 | C1 |
| ESP-NOW: send | Y | Y | Y |
| ESP-NOW: receive | S | S | S |

- **Y**: supported, the performance is stable.
- **C1**: supported, the performance is **unstable**.
- **S**: stable only in STA mode, otherwise not supported.

The wording "C1 = never together" comes from the firmware development: the firmware deliberately does **not** let the access point (mode 2 or 3) and BLE run together, because Espressif only promises unstable performance for it. That is a decision of the firmware, not a statement of the table.

Espressif also describes for BLE scans next to WiFi: the scan window can fall into the WiFi time slice and be interrupted. Espressif therefore recommends setting scan interval and scan window to the same value. In `wlan.ini` this is already the case with `scan_interval_ms` and `scan_window_ms` (both default 100).

What the firmware makes of it (statements of the firmware development, built, not tested on hardware):

| WiFi mode | BLE |
| --- | --- |
| off (`WIFI_MODE_NULL`) | allowed |
| Station (`WIFI_MODE_STA`) | allowed |
| Access point (`WIFI_MODE_AP`) | **rejected** |
| AP + station (`WIFI_MODE_APSTA`) | **rejected** |

- An access point without a connected device would be stable according to Espressif (Y), with a device it is unstable (C1). The firmware cannot keep clients away, so it always rejects the AP mode together with BLE.
- The check is made against the **requested** mode, not against the current state.
- `WIFI_SCAN` in station mode with BLE on is allowed.
- **Ethernet is not affected.**

The three messages:

| Where | Text |
| --- | --- |
| Block `BLE_MODE` (AP mode active) | `switch to WiFi mode 0 or 1 first` |
| Block `WIFI_MODE` (BLE is on) | `AP + BLE unstable (Espressif C1), switch BLE off first`. Only the new wifi ELF shows this, an older one reports "unknown result". |
| Boot, when `wlan.ini` asks for both | `BLE stays off` in the log. WiFi wins, BLE stays off. |

BLE is switched on with `[general] ble = 1` in [wlan.ini](INI-Dateien.md) or with the block `BLE_MODE` (see below). For this the WiFi mode must not be an access point mode, so `mode = WIFI_MODE_STA` or `WIFI_MODE_NULL`. If `wlan.ini` selects an AP mode, BLE stays off at boot.

**Boards:** all S3 boards and the Trainer20 (S31), with Bluedroid. The P4 has no BLE.

**Memory** (static, build b-259): S3 dual_can 60 % DIRAM, Trainer20 38 %. The image uses about 68 % (S3) and 77 % (S31) of the 4 MB OTA partition.

## License check

The firmware checks licenses through the C API `logibus_license_has`, `logibus_license_loaded` and listeners. A license uploaded later takes effect without a restart.

Changes from firmware state `f0da1d24`:

- The license page shows a new row "BLE TPMS" (entitlement `FEATURE_BLE_TPMS`).
- The log contains neither license key nor License Key.
- Faulty licenses no longer appear twice in the file list.

### License files on the board

Two files in `/data`, the names are free:

| File | Content |
| --- | --- |
| `<name>.key` | The License Key as plain text, **without a line break at the end**. With a newline at the end the decryption fails. |
| `<name>.lic` | Either a **license file** (`BEGIN LICENSE FILE`, valid for any board with this key) or a **machine file** (`BEGIN MACHINE FILE`, valid for one board only). |

- The firmware writes the fingerprint of the board to the log at boot ("Fingerprint = …").
- When checking out in Keygen, "include entitlements" must be set, otherwise the features are missing.
- The firmware does not check the expiry date.

**Hardware (confirmed by the user according to the firmware development, not checked by me):** A machine file "TEST Board BLE_TPMS (mit)" with `.key` was uploaded, verified and decrypted. The info page showed `FEATURE_BLE_TPMS`, `FEATURE_TC` and `FEATURE_UT`. That was on the older firmware b-241, so the row "BLE TPMS" was still missing.

## Tire pressure sensors (`logiBUS_tpms` 1.0.0)

Library for BLE tire pressure sensors (Clover), package `logiBUS::tpms`. Prerequisites: license `FEATURE_BLE_TPMS` (otherwise STATUS "no license (FEATURE_BLE_TPMS)") and BLE switched on (otherwise "BLE is off …"). On the P4: "no BLE on this board".

### Blocks

**`TPMS_SENSOR`**: one sensor. Inputs `QI` and `ID` (6 hex digits from the sticker, e.g. `215338`). Outputs `QO`, `STATUS`, `Pressure` (UDINT, Pa relative to ambient, unpressurized 0 or 1000), `Temp` (REAL, °C), `Battery` (USINT, %), `Leak`, `RSSI` and `Age` (TIME since the last packet).

- `IND` comes with every packet of the sensor.
- After `INIT`, `QO` means "registered", with `CNF`/`IND` it means "valid values".
- The timeout is up to the application. At least 60 s, because pauses of 40 to 50 s were observed.

**`TPMS_LEARN`**: `REQ` starts learning for `Seconds` (default 60, at most 600, 0 = stop). During that time the scan runs without a filter, afterwards the filter is set again automatically. `IND` comes for every new unknown sensor and at the end. `GET` with an index returns `Count`, `ID`, `Pressure`, `Battery` and `RSSI`.

**`BLE_MODE`**: `Enable` (BOOL) switches BLE, `Save` writes `[general] ble` to `wlan.ini`. Outputs `Scanning` and `Packets` (advertising packets since boot). `IND` on every change of the BLE state. In AP mode STATUS reads "switch to WiFi mode 0 or 1 first". The input was first called `ON`, which is a reserved keyword, so it is now called `Enable`.

### Sensor ID and MAC

The MAC is `8x:EA:CA` plus the sticker, with `x` = first digit minus 1. The first digit is the wheel position:

| First digit | Wheel |
| --- | --- |
| 1 | front left |
| 2 | front right |
| 3 | rear left |
| 4 | rear right |

Example: `215338` gives `81:EA:CA:21:53:38`. This means no learning is needed, and the registered sensors go into the filter list of the BLE controller. Up to 16 sensors are possible.

**Hardware (confirmed by the user according to the firmware development, not checked by me):** The packet format was confirmed with the nRF sniffer on real Clover sensors (captures of 29.11.2026, pressure up to 1 bar, leak byte). Higher pressures (2 to 4 bar) against a pressure gauge are still open.
