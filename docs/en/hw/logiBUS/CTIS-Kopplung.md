# CTIS coupling

The CTIS coupling lets logiBUS devices exchange data over the ISOBUS with tire pressure control systems (CTIS, tire pressure control) and a compressor unit (CompCon).

!!! warning "State: developed, firmware built, not tested on hardware"
    The statements come from the firmware development (LOGIBUS `1d4e89a5`, forte `c8a3cf953`, training1 branch `feature/logibus-ctis-lib`, concept `docs/ctis_ble_konzept.md` part 1). The state is committed, the firmware is built (`v0.27-alpha-b-276-ga607c6f4`), but **not tested on hardware**. I have not checked the commits myself. There are no exercises yet.

## Switching it on

In `functionalities.ini` (see [INI files](INI-Dateien.md)), section `[ctis_link]`:

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `0` | `1` = CTIS coupling on |
| `max_peers` | `2` | Partners that are received, 1 to 2 |

As long as `enabled = 0`, nothing changes on the bus.

## NAME of the device (`device.ini`)

An old CTIS only recognizes logiBUS as a partner if the NAME matches. In `device.ini` (section `[ControlFunction01]`):

| Key | Value |
| --- | --- |
| `Function` | `38` (tire pressure control) |
| `Manufacturer_code` | `1116` (default) |
| `Function_instance` | `0` |

`Device_class` sets the role:

| `Device_class` | Role |
| --- | --- |
| 1 | Tractor |
| 11 | Trailer |
| 13 | CompCon (compressor unit, compressor control) |

logiBUS becomes the CompCon with `Device_class = 13` alone. There is no separate role.

## Protocol

- PGN `0xFFEB` "CTIS_Tx_Status1", every 200 ms to all. The format is bit-exact like the CTIS devices, logiBUS and CTIS run mixed.
- Up to 2 partners in fixed slots 1 and 2. A partner keeps its slot through the NAME, also after an address change or when it comes back.
- 600 ms without a message: the partner counts as offline, all its fields are 0.
- The commands **road** (1), **field** (2) and **stop** (3) are pulses in one message. They are accepted on the falling edge, only if both sides have `VtActivated` and the TAN check passes. The TAN check (lock after an own command) expires after about 12.8 s. The TAN itself does not expire: it keeps counting with every message and wraps from 255 to 1.
- "Compressor OFF" of a partner always goes through.
- Limit of the format: the TAN echo only applies to partner 1.
- The real CompCon (CTIS1-98) speaks `0xFFEB` like any node, recognizable by `DevClass = 13`. A message `0xFFEA` does not exist, it was only a plan.

## Blocks

The library `logiBUS_ctis` 1.0.0 (package `logiBUS::ctis`) contains `CTIS_LINK`, `CTIS_LINK_SPLIT` and the adapter `ACTIS`. Minimum firmware: `b-276-ga607c6f4` (`v0.27-alpha-b-276-ga607c6f4`). With older firmware the ELF does not load because the symbols `ctis_link_*` are missing.
