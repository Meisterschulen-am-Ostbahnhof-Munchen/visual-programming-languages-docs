# INI-Dateien auf dem logiBUS-Board

Die Firmware liest ihre Konfiguration aus INI-Dateien im Verzeichnis `/data` des Boards. Diese Seite listet die Schlüssel mit ihren Vorgabewerten.

!!! note "Herkunft der Angaben"
    Die Angaben stammen von der Firmware-Entwicklung (Stand LOGIBUS `41c832a8`, aus dem Firmware-Code zusammengestellt). Ich habe den Code nicht selbst geprüft. Hardware-Ergebnisse zu den einzelnen Schlüsseln liegen nicht vor, ausgenommen die Dateien, die auf anderen Seiten als bestätigt beschrieben sind.

Vorgabewerte stehen in Klammern. Fehlt ein Schlüssel, gilt der Vorgabewert.

## wlan.ini

### Abschnitt `[general]`

| Schlüssel | Bedeutung und Vorgabe |
| --- | --- |
| `mode` | `WIFI_MODE_AP` (Vorgabe), `WIFI_MODE_STA`, `WIFI_MODE_APSTA` oder `WIFI_MODE_NULL` |
| `ble` | `0` (Vorgabe) oder `1`. Schaltet BLE ein, siehe [BLE und Lizenzprüfung](BLE-und-Lizenz.md). **Neu.** |

### Abschnitt `[WIFI_STA]`

| Schlüssel | Vorgabe |
| --- | --- |
| `WIFI_REMOTE_AP_SSID` | `WLAN-SSID` |
| `WIFI_REMOTE_AP_PASSWORD` | `PASSWORD` |
| `SCAN_METHOD` | `WIFI_FAST_SCAN` |
| `MAXIMUM_RETRY` | `5` |
| `CNN_MAXIMUM_RETRY` | `5` |
| `WIFI_SCAN_AUTH_MODE_THRESHOLD` | `WIFI_AUTH_WPA2_PSK` |
| `RSSIThreshold` | `-127` |
| `SAE_PWE_H2E` | `WPA3_SAE_PWE_BOTH` |
| `SAE_H2E_IDENTIFIER` | leer |
| `IP_ADDR` | `192.168.4.16` |
| `GATEWAY` | `192.168.4.1` |
| `NETMASK` | `255.255.255.0` |
| `MAIN_DNS_SERVER` | `192.168.4.1` |
| `BACKUP_DNS_SERVER` | `0.0.0.0` |
| `FALLBACK_DNS_SERVER` | `0.0.0.0` |
| `DHCP_CLIENT` | `true` |
| `hostname` | leer |
| `SNTP_SYNC` | `false` |
| `SNTP_SERVER_0` | `pool.ntp.org` |
| `TZ` | `CET-1CEST,M3.5.0,M10.5.0/3` |
| `STATIC_DNS_RESOLVE_TEST` | `false` |
| `RESOLVE_DOMAIN` | `www.google.com` |

!!! note "DHCP-Regel"
    `IP_ADDR`, `GATEWAY`, `NETMASK`, `MAIN_DNS_SERVER` und `BACKUP_DNS_SERVER` gelten nur bei `DHCP_CLIENT = 0`. `FALLBACK_DNS_SERVER` wird auch bei DHCP gesetzt. Das gilt für `ethernet.ini` und für `[WIFI_STA]` in der `wlan.ini` (Angabe der Firmware-Entwicklung, nicht selbst geprüft).

### Abschnitt `[WIFI_AP]`

| Schlüssel | Vorgabe |
| --- | --- |
| `WIFI_AP_SSID` | `xx` |
| `WIFI_AP_PASSWORD` | `esp32_pwd` |
| `WIFI_AP_CHANNEL` | `1` |
| `MAX_STA_CONN_AP` | `4` |
| `WIFI_AUTH_MODE` | `WIFI_AUTH_WPA2_PSK` |
| `SAE_PWE_H2E` | `WPA3_SAE_PWE_BOTH` |
| `PMF_CFG` | `false` |
| `IP_ADDR` | `192.168.4.1` |
| `GATEWAY` | `192.168.4.1` |
| `NETMASK` | `255.255.255.0` |
| `MAIN_DNS_SERVER` | `192.168.4.1` |
| `DHCP_SERVER` | `1` |
| `hostname` | leer |

### Abschnitt `[ble]` (neu)

| Schlüssel | Bedeutung und Vorgabe |
| --- | --- |
| `scan_interval_ms` | Scan-Intervall in ms (`100`) |
| `scan_window_ms` | Scan-Fenster in ms (`100`). Wird auf das Intervall begrenzt, Schrittweite 0,625 ms. |
| `scan_active` | `0` = passiv (Vorgabe). Die Clover-Reifendrucksensoren brauchen keinen aktiven Scan. |

Die Bausteine `WIFI_MODE`, `WIFI_STA` und `WIFI_AP` können mit `Save` in diese Datei schreiben.

## ethernet.ini

Drei Abschnitte, je einer pro Schnittstelle. Die Schlüssel sind in allen gleich, nur die Vorgabe-IP-Adressen unterscheiden sich.

| Abschnitt | `IP_ADDR` | `GATEWAY` und `MAIN_DNS_SERVER` |
| --- | --- | --- |
| `[ETH_INT]` | `192.168.4.17` | `192.168.4.1` |
| `[ETH_SPI1]` | `192.168.5.17` | `192.168.5.1` |
| `[ETH_SPI2]` | `192.168.6.17` | `192.168.6.1` |

Weitere Schlüssel in jedem Abschnitt: `NETMASK`, `DHCP_CLIENT` (`true`), `BACKUP_DNS_SERVER` und `FALLBACK_DNS_SERVER` (`0.0.0.0`), `hostname` (leer), `SNTP_SYNC` (`false`), `SNTP_SERVER_0` und `TZ`.

!!! note "DHCP-Regel"
    `IP_ADDR`, `GATEWAY`, `NETMASK`, `MAIN_DNS_SERVER` und `BACKUP_DNS_SERVER` gelten nur bei `DHCP_CLIENT = 0`. `FALLBACK_DNS_SERVER` wird auch bei DHCP gesetzt. Das gilt für `ethernet.ini` und für `[WIFI_STA]` in der `wlan.ini` (Angabe der Firmware-Entwicklung, nicht selbst geprüft).

## functionalities.ini

Abschnitt `[functionalities]`. Zu `PART_13_FS` und `PART_13_FSC` siehe die Seite zur Functionalities-Nachricht.

| Schlüssel | Vorgabe | Bedeutung |
| --- | --- | --- |
| `PART_6` | `1` | |
| `PART_6_AUX_INPUT` | `0` | |
| `PART_10` | `0` | |
| `PART_10_TC_LOGIN_DELAY` | `0` | |
| `PART_13` | `0` | |
| `PART_13_FS` | `0` | File Server (Functionality 17) |
| `PART_13_FS_QUOTA_KB` | `1024` | Kontingent des File Servers in KB |
| `PART_13_FS_BUS_SHARE` | `50` | Busanteil in Prozent, erlaubt 10 bis 100 |
| `PART_13_FSC` | `0` | File Server Client (Functionality 18) |
| `PART_14` | `0` | |

### Abschnitt `[ctis_link]` (neu)

CTIS-Kopplung, siehe [CTIS-Kopplung](CTIS-Kopplung.md). Stand laut Firmware-Entwicklung: entwickelt, Firmware gebaut (ab b-276), nicht auf Hardware getestet.

| Schlüssel | Vorgabe | Bedeutung |
| --- | --- | --- |
| `enabled` | `0` | `1` = CTIS-Kopplung an. Solange `0`, ändert sich am Bus nichts. |
| `max_peers` | `2` | Partner, die empfangen werden, 1 bis 2 |

## device.ini

Abschnitt `[ControlFunction01]`, die Bestandteile des ISOBUS-NAME:

| Schlüssel | Vorgabe |
| --- | --- |
| `Selfconfigurable` | `1` |
| `Industry_group` | `2` |
| `Device_class` | `5` |
| `Device_class_instance` | `0` |
| `Function` | `128` |
| `Manufacturer_code` | `1116` |
| `Identity_number` | `0` |
| `Function_instance` | `0` |
| `ECU_instance` | `0` |

## settings.ini und settingsReadOnly.ini

Beide Dateien sind allgemeiner Speicher für die INI-Funktionsbausteine. Schlüssel, die in `settingsReadOnly.ini` stehen, sind gesperrt: Ein `SET` liefert dann `Key is read-only`. Das Verhalten beschreibt die Datei `Application/components/SettingsIni/README.md` der Firmware.

Feste Schlüssel der Firmware:

- `[SSDP]` `FriendlyName`
- `[ObjectPool]` `file_de` (`pools/pool_de.iop`)
- `[mDNS]` `Hostname`
