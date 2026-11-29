# CTIS-Kopplung

Die CTIS-Kopplung lässt logiBUS-Geräte mit Reifendruck-Regelanlagen (CTIS, Tire Pressure Control) und einer Kompressor-Einheit (CompCon) Daten über den ISOBUS austauschen.

!!! warning "Stand: entwickelt, Firmware gebaut, nicht auf Hardware getestet"
    Die Angaben stammen von der Firmware-Entwicklung (LOGIBUS `1d4e89a5`, forte `c8a3cf953`, training1-Branch `feature/logibus-ctis-lib`, Konzept `docs/ctis_ble_konzept.md` Teil 1). Der Stand ist committet, die Firmware ist gebaut (`v0.27-alpha-b-276-ga607c6f4`), aber **nicht auf Hardware getestet**. Ich habe die Commits nicht selbst geprüft. Übungen gibt es noch keine.

## Einschalten

In der `functionalities.ini` (siehe [INI-Dateien](INI-Dateien.md)), Abschnitt `[ctis_link]`:

| Schlüssel | Vorgabe | Bedeutung |
| --- | --- | --- |
| `enabled` | `0` | `1` = CTIS-Kopplung an |
| `max_peers` | `2` | Partner, die empfangen werden, 1 bis 2 |

Solange `enabled = 0` gilt, ändert sich am Bus nichts.

## NAME des Geräts (`device.ini`)

Ein altes CTIS erkennt logiBUS nur dann als Partner, wenn der NAME passt. In der `device.ini` (Abschnitt `[ControlFunction01]`) gilt dafür:

| Schlüssel | Wert |
| --- | --- |
| `Function` | `38` (Tire Pressure Control) |
| `Manufacturer_code` | `1116` (Vorgabe) |
| `Function_instance` | `0` |

`Device_class` legt die Rolle fest:

| `Device_class` | Rolle |
| --- | --- |
| 1 | Traktor |
| 11 | Anhänger |
| 13 | CompCon (Kompressor-Einheit, Compressor Control) |

logiBUS wird zum CompCon allein mit `Device_class = 13`. Eine eigene Rolle gibt es nicht.

## Protokoll

- PGN `0xFFEB` „CTIS_Tx_Status1“, alle 200 ms an alle. Das Format ist bitgenau wie bei den CTIS-Geräten, logiBUS und CTIS laufen gemischt.
- Bis zu 2 Partner in festen Plätzen 1 und 2. Ein Partner behält seinen Platz über den NAME, auch nach einem Adresswechsel oder wenn er wiederkommt.
- 600 ms ohne Nachricht: Der Partner gilt als offline, alle seine Felder sind 0.
- Die Befehle **Straße** (1), **Feld** (2) und **Stopp** (3) sind Impulse in einer Nachricht. Sie werden auf die fallende Flanke angenommen, nur wenn beide Seiten `VtActivated` haben und die TAN-Prüfung passt. Die TAN-Prüfung (Sperre nach einem eigenen Befehl) läuft nach etwa 12,8 s ab. Die TAN selbst läuft nicht ab: Sie zählt mit jeder Nachricht weiter und springt von 255 auf 1.
- „Kompressor AUS“ eines Partners geht immer durch.
- Grenze des Formats: Das TAN-Echo gilt nur für Partner 1.
- Das echte CompCon (CTIS1-98) spricht `0xFFEB` wie jeder Knoten, erkennbar an `DevClass = 13`. Eine Nachricht `0xFFEA` gibt es nicht, sie war nur ein Plan.

## Bausteine

Die Bibliothek `logiBUS_ctis` 1.0.0 (Paket `logiBUS::ctis`) enthält `CTIS_LINK`, `CTIS_LINK_SPLIT` und den Adapter `ACTIS`. Mindest-Firmware: `b-276-ga607c6f4` (`v0.27-alpha-b-276-ga607c6f4`). Mit älterer Firmware lädt die ELF nicht, weil die Symbole `ctis_link_*` fehlen.
