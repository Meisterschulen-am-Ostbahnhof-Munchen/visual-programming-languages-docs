# logiBUS: Network Names and POWERLINK

This page describes two behaviours of the logiBUS firmware (status as reported by firmware development, December 2026).

!!! note "Note"
    According to firmware development these statements describe the firmware (from build `v0.27-alpha-b-335`).
    They have not been verified on hardware by the documentation.

## mDNS names and the alias `logibus.local`

Every device announces itself via mDNS as `<device name>.local`, for example `logibus-d05530.local`. The device name is derived from the MAC address.

In addition, at most **one** device on the network takes over the alias `logibus.local`.

The alias reports the SoftAP address `192.168.4.1` only if the SoftAP is the only interface with an IP address. If the device also has Ethernet, WLAN (station) or USB-NCM with an IP address, `logibus.local` returns only the address valid there.

| Access | Name |
| --- | --- |
| Via Ethernet or WLAN (station) | `logibus.local` or `<device name>.local` |
| From the logiBUS SoftAP WLAN | `<device name>.local` or directly `192.168.4.1` |

Background: the mDNS component answers an alias on every interface with all addresses. A PC on Ethernet would otherwise also receive `192.168.4.1`, which it cannot reach, and would wait until the timeout (about 20 s) when connecting.

### Name resolution on Windows

Windows has no `avahi-resolve`. Use instead:

```powershell
Resolve-DnsName logibus.local -Type A
ping -4 logibus.local
```

Old cache entries are cleared with `ipconfig /flushdns`.

## POWERLINK via `ethernet.ini`

Every firmware for ESP32-P4 and ESP32-S31 contains the POWERLINK managing node. It starts only if the file `/data/ethernet.ini` contains:

```ini
[ETH_INT]
POWERLINK = true
```

The setting takes effect after a restart.

- Without the entry or with `POWERLINK = false`, the internal Ethernet works as before with an IP address. The `POWERLINK_MN` block then reports "not available".
- With `POWERLINK = true`, the internal Ethernet has **no IP address** any more. The connection to the IDE then runs over WLAN or another interface.
- According to firmware development, the real-time optimisation for flash write accesses is only part of a special POWERLINK build. In the normal firmwares POWERLINK can miss cycles during flash writes. This is not measured.
