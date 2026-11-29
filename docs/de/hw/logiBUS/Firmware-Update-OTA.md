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
