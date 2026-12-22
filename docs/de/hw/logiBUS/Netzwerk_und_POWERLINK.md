# logiBUS: Netzwerk-Namen und POWERLINK

Diese Seite beschreibt zwei Verhalten der logiBUS-Firmware (Stand: Firmware-Entwicklung, Dezember 2026).

!!! note "Hinweis"
    Die Angaben stammen laut Firmware-Entwicklung aus der Firmware (ab Build `v0.27-alpha-b-335`).
    Sie wurden von der Dokumentation nicht auf Hardware geprüft.

## mDNS-Namen und der Alias `logibus.local`

Jedes Gerät meldet sich per mDNS als `<gerätename>.local`, zum Beispiel `logibus-d05530.local`. Der Gerätename wird aus der MAC-Adresse gebildet.

Zusätzlich übernimmt höchstens **ein** Gerät im Netz den Alias `logibus.local`.

Der Alias meldet die SoftAP-Adresse `192.168.4.1` nur dann, wenn der SoftAP die einzige Schnittstelle mit IP-Adresse ist. Hat das Gerät zusätzlich Ethernet, WLAN (Station) oder USB-NCM mit einer IP-Adresse, liefert `logibus.local` nur die dort gültige Adresse.

| Zugriff | Name |
| --- | --- |
| Über Ethernet oder WLAN (Station) | `logibus.local` oder `<gerätename>.local` |
| Aus dem SoftAP-WLAN des logiBUS | `<gerätename>.local` oder direkt `192.168.4.1` |

Hintergrund: Die mDNS-Komponente beantwortet einen Alias auf jeder Schnittstelle mit allen Adressen. Ein PC am Ethernet bekam sonst auch `192.168.4.1`, die er nicht erreichen kann, und wartete beim Verbinden bis zum Timeout (etwa 20 s).

### Namensauflösung unter Windows

Unter Windows gibt es kein `avahi-resolve`. Stattdessen:

```powershell
Resolve-DnsName logibus.local -Type A
ping -4 logibus.local
```

Alte Einträge im Zwischenspeicher löscht `ipconfig /flushdns`.

## POWERLINK per `ethernet.ini`

Jede Firmware für ESP32-P4 und ESP32-S31 enthält den POWERLINK-Managing-Node. Er startet nur, wenn in der Datei `/data/ethernet.ini` steht:

```ini
[ETH_INT]
POWERLINK = true
```

Die Einstellung wirkt nach einem Neustart.

- Ohne Eintrag oder mit `POWERLINK = false` arbeitet das interne Ethernet wie bisher mit IP-Adresse. Der Baustein `POWERLINK_MN` meldet dann „nicht verfügbar".
- Mit `POWERLINK = true` hat das interne Ethernet **keine IP-Adresse** mehr. Die Verbindung zur IDE läuft dann über WLAN oder eine andere Schnittstelle.
- Laut Firmware-Entwicklung ist die Echtzeit-Optimierung für Flash-Schreibzugriffe nur in einem POWERLINK-Sonderbuild enthalten. In den normalen Firmwares kann POWERLINK während Flash-Schreibvorgängen Zyklen verpassen. Das ist nicht gemessen.
