# BLE und Lizenzprüfung

Diese Seite beschreibt BLE neben dem WLAN, die Lizenzprüfung der Firmware und die Reifendrucksensoren (TPMS), die beides nutzen.

!!! warning "Stand: gebaut, nicht auf Hardware getestet"
    Die Angaben stammen von der Firmware-Entwicklung. Ich habe die Commits nicht selbst geprüft.

    - **BLE neben dem WLAN** (LOGIBUS `41c832a8`, `edbfec48`): gebaut, auf dem Board nicht getestet.
    - **Lizenzprüfung** (LOGIBUS `f0da1d24`): entwickelt, nicht auf Hardware getestet. Ausgenommen ist der Test mit einer Maschinendatei, siehe unten.
    - **TPMS-Bibliothek `logiBUS_tpms`**: entwickelt, ELFs gebaut, auf Hardware nicht getestet. Mindest-Firmware `b-266-g5494b8ae`, der erste Build mit den Host-Tabellen aus `c95b7662`.

## Mindest-Firmware je Bibliothek

| Bibliothek | Mindest-Firmware |
| --- | --- |
| `logiBUS_wifi` 1.0.0 | ab b-254 (`g995b6b3d`) |
| `logiBUS_tpms` 1.0.0 | ab b-266 (`b-266-g5494b8ae`), der erste Build mit den Host-Tabellen aus `c95b7662`. Mit `b-254` oder älter lädt die ELF nicht, weil 14 Symbole fehlen (`logibus_ble_*`, `logibus_tpms_*`, `CIEC_TIME::setFromMilliSeconds`). Sysgration-Sensoren (BSE-09T) erkennt die Firmware erst ab b-290 (`b-290-gb8d76719`). |
| `logiBUS_ctis` 1.0.0 | ab b-276 (`b-276-ga607c6f4`). Mit älterer Firmware lädt die ELF nicht, weil die Symbole `ctis_link_*` fehlen. |
| `logiBUS_io` (`logiBUS_PI_SLOW_ID`, `logiBUS_PI_SLOW_IDA`) | ab b-290 (`v0.27-alpha-b-290-gb8d76719`). Die neue `logiBUS_io`-ELF lädt nur auf dieser Firmware. |
| `logiBUS_io` (`logiBUS_PI_FREQ_ID`, `logiBUS_PI_FREQ_IDA`) | ab b-294 (`v0.27-alpha-b-294-gd40aa7d6`). Die ELF braucht die Symbole `elf_isr_gpio_period`, `elf_isr_gpio_period_init` und `elf_isr_gpio_period_read`, mit b-290 lädt sie nicht. Die Bibliothek bleibt bei 3.3.0, ab dem nächsten Release gilt das also auch für `logiBUS_io` 3.3.0. Nicht auf Hardware getestet (laut Firmware-Entwicklung sind die ELFs gebaut). |
| `logiBUS_onewire` (`DS18B20A`) | keine neue Firmware nötig |

Grenzen der Bausteine mit `IND`: höchstens 8 TPMS-Bausteine gleichzeitig (`TPMS_SENSOR` und `TPMS_LEARN` zusammen) und 8 Bausteine `WIFI_*` mit `BLE_MODE` zusammen. Darüber meldet `STATUS` „more than 8 TPMS FBs with IND“ bzw. „more than 8 WiFi/BLE FBs with IND“.

## BLE neben dem WLAN

BLE ist ein eigener Schalter neben dem WLAN-Modus. Die Firmware **scannt nur passiv** und verbindet sich nicht.

Die Koexistenz regelt Espressif über eine Tabelle (Quelle: [RF Coexistence](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-guides/coexist.html) im ESP-IDF-Programmierhandbuch; die Tabelle ist für ESP32-S3 und ESP32-S31 gleich). Eine Funkstrecke teilen sich WLAN und BLE im Zeitmultiplex.

| WLAN-Zustand | BLE Scan | BLE Advertising | BLE verbunden |
| --- | --- | --- | --- |
| STA: Scan, Verbinden, Verbunden | Y | Y | Y |
| SoftAP: nur Beacon senden | Y | Y | Y |
| SoftAP: Gerät verbindet sich oder ist verbunden | C1 | C1 | C1 |
| Sniffer (Empfang) | C1 | C1 | C1 |
| ESP-NOW: Senden | Y | Y | Y |
| ESP-NOW: Empfangen | S | S | S |

- **Y**: unterstützt, die Leistung ist stabil.
- **C1**: unterstützt, die Leistung ist **instabil**.
- **S**: nur im STA-Modus stabil, sonst nicht unterstützt.

Der Wortlaut „C1 = nie gleichzeitig“ stammt von der Firmware-Entwicklung: Die Firmware lässt Access Point (Modus 2 oder 3) und BLE bewusst **nicht zusammen** laufen, weil Espressif dafür nur instabile Leistung zusagt. Das ist eine Entscheidung der Firmware, nicht die Aussage der Tabelle.

Außerdem beschreibt Espressif für BLE-Scans neben WLAN: Das Scan-Fenster kann in die WLAN-Zeitscheibe fallen und unterbrochen werden. Espressif empfiehlt deshalb, Scan-Intervall und Scan-Fenster gleich zu setzen. In der `wlan.ini` ist das mit `scan_interval_ms` und `scan_window_ms` (beide Vorgabe 100) schon der Fall.

Was die Firmware daraus macht (Angaben der Firmware-Entwicklung, gebaut, auf Hardware nicht getestet):

| WLAN-Modus | BLE |
| --- | --- |
| aus (`WIFI_MODE_NULL`) | erlaubt |
| Station (`WIFI_MODE_STA`) | erlaubt |
| Access Point (`WIFI_MODE_AP`) | **abgelehnt** |
| AP + Station (`WIFI_MODE_APSTA`) | **abgelehnt** |

- Ein Access Point ohne verbundenes Gerät wäre laut Espressif stabil (Y), mit einem Gerät instabil (C1). Die Firmware kann Clients aber nicht fernhalten und lehnt deshalb den AP-Modus mit BLE immer ab.
- Geprüft wird gegen den **angeforderten** Modus, nicht gegen den aktuellen Zustand.
- `WIFI_SCAN` im Station-Modus mit eingeschaltetem BLE ist erlaubt.
- **Ethernet ist nicht betroffen.**

Die drei Meldungen:

| Wo | Text |
| --- | --- |
| Baustein `BLE_MODE` (AP-Modus aktiv) | `switch to WiFi mode 0 or 1 first` |
| Baustein `WIFI_MODE` (BLE ist an) | `AP + BLE unstable (Espressif C1), switch BLE off first`. Das zeigt erst die neue wifi-ELF, eine ältere meldet „unknown result“. |
| Boot, wenn die `wlan.ini` beides verlangt | im Log `BLE stays off`. Das WLAN gewinnt, BLE bleibt aus. |

BLE schaltet man mit `[general] ble = 1` in der [wlan.ini](INI-Dateien.md) oder mit dem Baustein `BLE_MODE` (siehe unten). Dazu darf der WLAN-Modus kein Access-Point-Modus sein, also `mode = WIFI_MODE_STA` oder `WIFI_MODE_NULL`. Steht in der `wlan.ini` ein AP-Modus, bleibt BLE beim Boot aus.

**Boards:** alle S3-Boards und der Trainer20 (S31), mit Bluedroid. Der P4 hat kein BLE.

**Speicher** (statisch, Build b-259): S3 dual_can 60 % DIRAM, Trainer20 38 %. Das Image belegt etwa 68 % (S3) bzw. 77 % (S31) der 4-MB-OTA-Partition.

## Lizenzprüfung

Die Firmware prüft Lizenzen über die C-API `logibus_license_has`, `logibus_license_loaded` und Listener. Eine später hochgeladene Lizenz wirkt ohne Neustart.

Änderungen ab Firmware-Stand `f0da1d24`:

- Die Lizenzseite zeigt eine neue Zeile „BLE TPMS“ (Entitlement `FEATURE_BLE_TPMS`).
- Im Log stehen weder Lizenzschlüssel noch License Key.
- Fehlerhafte Lizenzen erscheinen nicht mehr doppelt in der Dateiliste.

### Lizenzdateien auf dem Board

Zwei Dateien in `/data`, die Namen sind frei:

| Datei | Inhalt |
| --- | --- |
| `<name>.key` | Der License Key als reiner Text, **ohne Zeilenumbruch am Ende**. Mit Newline am Ende schlägt die Entschlüsselung fehl. |
| `<name>.lic` | Entweder eine **Lizenzdatei** (`BEGIN LICENSE FILE`, gilt für jedes Board mit diesem Key) oder eine **Maschinendatei** (`BEGIN MACHINE FILE`, gilt nur für ein Board). |

- Den Fingerabdruck des Boards schreibt die Firmware beim Boot ins Log („Fingerprint = …“).
- Beim Auschecken in Keygen muss „include entitlements“ gesetzt sein, sonst fehlen die Features.
- Das Ablaufdatum prüft die Firmware nicht.

**Hardware (laut Firmware-Entwicklung vom Nutzer bestätigt, von mir nicht geprüft):** Eine Maschinendatei „TEST Board BLE_TPMS (mit)“ mit `.key` wurde hochgeladen, verifiziert und entschlüsselt. Die Infoseite zeigte `FEATURE_BLE_TPMS`, `FEATURE_TC` und `FEATURE_UT`. Das war auf der älteren Firmware b-241, deshalb fehlte dort noch die Zeile „BLE TPMS“.

## Reifendrucksensoren (`logiBUS_tpms` 1.0.0)

Bibliothek für BLE-Reifendrucksensoren (Clover), Paket `logiBUS::tpms`. Voraussetzungen: Lizenz `FEATURE_BLE_TPMS` (sonst STATUS „no license (FEATURE_BLE_TPMS)“) und eingeschaltetes BLE (sonst „BLE is off …“). Auf dem P4: „no BLE on this board“.

### Bausteine

**`TPMS_SENSOR`**: ein Sensor. Eingänge `QI` und `ID` (6 Hex-Ziffern vom Aufkleber, z. B. `215338`). Ausgänge `QO`, `STATUS`, `Pressure` (UDINT, Pa relativ zur Umgebung, drucklos 0 oder 1000), `Temp` (REAL, °C), `Battery` (USINT, %), `Leak`, `RSSI` und `Age` (TIME seit dem letzten Paket).

- `IND` kommt bei jedem Paket des Sensors.
- Nach `INIT` bedeutet `QO` „angemeldet“, bei `CNF`/`IND` bedeutet `QO` „gültige Werte“.
- Die Zeitüberschreitung macht die Anwendung. Mindestens 60 s, weil Pausen von 40 bis 50 s beobachtet wurden.

**`TPMS_LEARN`**: `REQ` startet das Anlernen für `Seconds` (Vorgabe 60, höchstens 600, 0 = Stopp). Währenddessen läuft der Scan ohne Filter, danach setzt sich der Filter von selbst wieder. `IND` kommt bei jedem neuen unbekannten Sensor und am Ende. `GET` mit Index liefert `Count`, `ID`, `Pressure`, `Battery` und `RSSI`.

**`BLE_MODE`**: `Enable` (BOOL) schaltet BLE, `Save` schreibt `[general] ble` in die `wlan.ini`. Ausgänge `Scanning` und `Packets` (Werbepakete seit dem Boot). `IND` bei jeder Änderung des BLE-Zustands. Im AP-Modus lautet STATUS „switch to WiFi mode 0 or 1 first“. Der Eingang hieß zuerst `ON`, das ist ein reserviertes Schlüsselwort, deshalb heißt er jetzt `Enable`.

### Sensor-ID und MAC

Die MAC lautet `8x:EA:CA` plus Aufkleber, mit `x` = erste Ziffer minus 1. Die erste Ziffer ist die Radposition:

| Erste Ziffer | Rad |
| --- | --- |
| 1 | vorn links |
| 2 | vorn rechts |
| 3 | hinten links |
| 4 | hinten rechts |

Beispiel: `215338` ergibt `81:EA:CA:21:53:38`. Dadurch braucht es kein Anlernen, und die angemeldeten Sensoren kommen in die Filterliste des BLE-Controllers. Es sind bis zu 16 Sensoren möglich.

**Hardware (laut Firmware-Entwicklung vom Nutzer bestätigt, von mir nicht geprüft):** Das Paketformat wurde mit dem nRF-Sniffer an echten Clover-Sensoren bestätigt (Mitschnitte vom 29.11.2026, Druck bis 1 bar, Leck-Byte). Höhere Drücke (2 bis 4 bar) gegen ein Manometer sind noch offen.
