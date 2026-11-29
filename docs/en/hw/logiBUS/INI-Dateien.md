# INI files on the logiBUS board

The firmware reads its configuration from INI files in the `/data` directory of the board. This page lists the keys with their default values.

!!! note "Source of the statements"
    The statements come from the firmware development (state LOGIBUS `41c832a8`, compiled from the firmware code). I have not checked the code myself. There are no hardware results for the individual keys, except for the files described as confirmed on other pages.

Default values are given in parentheses. If a key is missing, the default applies.

## wlan.ini

### Section `[general]`

| Key | Meaning and default |
| --- | --- |
| `mode` | `WIFI_MODE_AP` (default), `WIFI_MODE_STA`, `WIFI_MODE_APSTA` or `WIFI_MODE_NULL` |
| `ble` | `0` (default) or `1`. Switches BLE on, see [BLE and license check](BLE-und-Lizenz.md). **New.** |

### Section `[WIFI_STA]`

| Key | Default |
| --- | --- |
| `WIFI_REMOTE_AP_SSID` | `WLAN-SSID` |
| `WIFI_REMOTE_AP_PASSWORD` | `PASSWORD` |
| `SCAN_METHOD` | `WIFI_FAST_SCAN` |
| `MAXIMUM_RETRY` | `5` |
| `CNN_MAXIMUM_RETRY` | `5` |
| `WIFI_SCAN_AUTH_MODE_THRESHOLD` | `WIFI_AUTH_WPA2_PSK` |
| `RSSIThreshold` | `-127` |
| `SAE_PWE_H2E` | `WPA3_SAE_PWE_BOTH` |
| `SAE_H2E_IDENTIFIER` | empty |
| `IP_ADDR` | `192.168.4.16` |
| `GATEWAY` | `192.168.4.1` |
| `NETMASK` | `255.255.255.0` |
| `MAIN_DNS_SERVER` | `192.168.4.1` |
| `BACKUP_DNS_SERVER` | `0.0.0.0` |
| `FALLBACK_DNS_SERVER` | `0.0.0.0` |
| `DHCP_CLIENT` | `true` |
| `hostname` | empty |
| `SNTP_SYNC` | `false` |
| `SNTP_SERVER_0` | `pool.ntp.org` |
| `TZ` | `CET-1CEST,M3.5.0,M10.5.0/3` |
| `STATIC_DNS_RESOLVE_TEST` | `false` |
| `RESOLVE_DOMAIN` | `www.google.com` |

!!! note "DHCP rule"
    `IP_ADDR`, `GATEWAY`, `NETMASK`, `MAIN_DNS_SERVER` and `BACKUP_DNS_SERVER` only apply with `DHCP_CLIENT = 0`. `FALLBACK_DNS_SERVER` is also set with DHCP. This applies to `ethernet.ini` and to `[WIFI_STA]` in `wlan.ini` (statement of the firmware development, not checked by me).

### Section `[WIFI_AP]`

| Key | Default |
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
| `hostname` | empty |

### Section `[ble]` (new)

| Key | Meaning and default |
| --- | --- |
| `scan_interval_ms` | Scan interval in ms (`100`) |
| `scan_window_ms` | Scan window in ms (`100`). Limited to the interval, step size 0.625 ms. |
| `scan_active` | `0` = passive (default). The Clover tire pressure sensors do not need an active scan. |

The blocks `WIFI_MODE`, `WIFI_STA` and `WIFI_AP` can write to this file with `Save`.

## ethernet.ini

Three sections, one per interface. The keys are the same in all of them, only the default IP addresses differ.

| Section | `IP_ADDR` | `GATEWAY` and `MAIN_DNS_SERVER` |
| --- | --- | --- |
| `[ETH_INT]` | `192.168.4.17` | `192.168.4.1` |
| `[ETH_SPI1]` | `192.168.5.17` | `192.168.5.1` |
| `[ETH_SPI2]` | `192.168.6.17` | `192.168.6.1` |

Further keys in each section: `NETMASK`, `DHCP_CLIENT` (`true`), `BACKUP_DNS_SERVER` and `FALLBACK_DNS_SERVER` (`0.0.0.0`), `hostname` (empty), `SNTP_SYNC` (`false`), `SNTP_SERVER_0` and `TZ`.

!!! note "DHCP rule"
    `IP_ADDR`, `GATEWAY`, `NETMASK`, `MAIN_DNS_SERVER` and `BACKUP_DNS_SERVER` only apply with `DHCP_CLIENT = 0`. `FALLBACK_DNS_SERVER` is also set with DHCP. This applies to `ethernet.ini` and to `[WIFI_STA]` in `wlan.ini` (statement of the firmware development, not checked by me).

## functionalities.ini

Section `[functionalities]`. For `PART_13_FS` and `PART_13_FSC` see the page on the Functionalities message.

| Key | Default | Meaning |
| --- | --- | --- |
| `PART_6` | `1` | |
| `PART_6_AUX_INPUT` | `0` | |
| `PART_10` | `0` | |
| `PART_10_TC_LOGIN_DELAY` | `0` | |
| `PART_13` | `0` | |
| `PART_13_FS` | `0` | File server (functionality 17) |
| `PART_13_FS_QUOTA_KB` | `1024` | File server quota in KB |
| `PART_13_FS_BUS_SHARE` | `50` | Bus share in percent, allowed 10 to 100 |
| `PART_13_FSC` | `0` | File server client (functionality 18) |
| `PART_14` | `0` | |

### Section `[ctis_link]` (new)

CTIS coupling, see [CTIS coupling](CTIS-Kopplung.md). State according to the firmware development: developed, firmware built (from b-276), not tested on hardware.

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `0` | `1` = CTIS coupling on. As long as `0`, nothing changes on the bus. |
| `max_peers` | `2` | Partners that are received, 1 to 2 |

## device.ini

Section `[ControlFunction01]`, the components of the ISOBUS NAME:

| Key | Default |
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

## settings.ini and settingsReadOnly.ini

Both files are general storage for the INI function blocks. Keys listed in `settingsReadOnly.ini` are locked: a `SET` then returns `Key is read-only`. The behavior is described in the firmware file `Application/components/SettingsIni/README.md`.

Fixed keys of the firmware:

- `[SSDP]` `FriendlyName`
- `[ObjectPool]` `file_de` (`pools/pool_de.iop`)
- `[mDNS]` `Hostname`
