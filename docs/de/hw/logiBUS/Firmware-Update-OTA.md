# Firmware-Update per OTA über den Datei-Server

Die Firmware lässt sich ohne serielles Kabel aktualisieren: Man lädt die Anwendungs-Firmware über die Weboberfläche des Boards hoch und löst das Update aus.

!!! warning "Stand: nicht auf Hardware geprüft"
    Der Ablauf stammt von der Firmware-Entwicklung (ELFMASTER). Auf der Hardware ist er von dort nicht geprüft, und ich habe ihn nicht selbst nachvollzogen.

## Ablauf

1. Die Datei `Application_<Board>.bin` hochladen. **Nicht** die Datei `merged-flash`, die ist nur für das Aufspielen per USB gedacht.
2. In der Dateiliste muss die Spalte **Chip** grün sein, sonst passt die Datei nicht zum Board.
3. Auf **Update** klicken.
4. Die Firmware startet danach von selbst neu.

Das Aufspielen per USB-Kabel (erstes Aufspielen, neue Boards) ist ein anderer Weg und steht nicht auf dieser Seite.

## Ab Build b-276

Ab `b-276-ga607c6f4` gibt es zusätzlich (Stand: gebaut, nicht auf Hardware getestet; **gepackte Images über `/ota/` sind ungeprüft**):

- `GET /deviceinfo/` meldet unter `"app"` den Namen des Boards als `{"board": "<Name>"}`, also den Namen aus `Application_<Name>.bin`, zum Beispiel `ESP32S31_Trainer20` oder `HutschienenmopedXL`. Der Default-Build meldet `default`. Außerdem meldet `"ota"` den Wert `{"stream": true, "max_size": …}`.
- `POST /ota/`: Das Image wird als roher Body mit `Content-Length` direkt in die freie OTA-Partition geschrieben, ohne Zwischenablage in `/data`. Das ist auf Boards mit vielen ELFs sonst zu klein.
- Vorher geprüft werden die Größe, der Chip im Image-Header, bei einem gepackten Image der passende Bootloader und optional `?board=<Name>` gegen das eigene Board.
- Bei einem Fehler kommt 4xx oder 5xx mit Text, die laufende Firmware bleibt aktiv. Bei Erfolg kommt 200 mit „OTA Update done, Rebooting...“.
- Das Image selbst trägt den Board-Namen nicht. Der Name wird nur über `?board` geprüft.
