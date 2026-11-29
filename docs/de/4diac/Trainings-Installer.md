# Trainings-Installer

Der Trainings-Installer richtet die 4diac IDE, die Trainingsprojekte und die Werkzeuge für den Unterricht mit wenigen Klicks ein. Er ist der Standardweg für Schüler. Der Weg ohne Installer steht auf der Seite [Installation Eclipse 4diac](Installation-4diac.md).

!!! note "Herkunft der Angaben"
    Die Angaben stammen vom Betreuer des Installers (Repository `Meisterschulen-am-Ostbahnhof-Munchen/TrainingsInstaller`: `README.md`, `KONZEPT.md`, `LIESMICH.txt`). Ich habe den Installer nicht selbst ausprobiert. Die Firmware-Funktion (USB, OTA) habe ich nicht auf Hardware geprüft.

## Installation für Schüler

1. Den festen Link öffnen: <https://github.com/Meisterschulen-am-Ostbahnhof-Munchen/TrainingsInstaller/releases/latest/download/TrainingsInstaller.zip>
2. Rechtsklick auf die ZIP-Datei, **Eigenschaften**, Häkchen bei **Zulassen**.
3. Die ZIP-Datei entpacken.
4. `install.cmd` ausführen.
5. Auf den grünen Knopf **Installieren / Reparieren** klicken (etwa 0,5 GB Download).

Alles landet unter `C:\ms\sl`, es sind keine Administratorrechte nötig.

## Was danach auf dem Desktop liegt

- Training-Verknüpfungen
- 4diac IDE
- 4diac Projekte
- Aufgabenkarten
- logiBUS ELF-Verwaltung (siehe [ELF-Verwaltung](../hw/logiBUS/ELF-Verwaltung.md))
- **4diac Trainings-Installer** (neu)

Der Downloads-Ordner darf danach gelöscht werden.

## Die Knöpfe

| Knopf | Wirkung |
| --- | --- |
| Installieren / Reparieren | Erstinstallation und Reparatur |
| Trainings aktualisieren | Holt neue Trainingsdaten. Eigene Änderungen bleiben erhalten, der Installer legt einen Sicherungs-Branch an. |
| Neues Projekt | Legt ein neues Projekt an |
| Dokumentieren | Erzeugt ein PDF nach `C:\ms\sl\dokumentation` |
| Firmware aufspielen | Spielt die Firmware per USB auf (siehe unten) |
| Aufräumen | Räumt auf |
| Prüfen | Prüft die Installation |
| Deinstallieren | Entfernt die Installation |

## Firmware per USB aufspielen

1. Das Gerät mit einem USB-**Datenkabel** anschließen.
2. Das Target wählen. Den Port wählt der Installer automatisch.
3. **ESP32-P4:** Das Target mit `_V3` gilt nur für Chip-Revision v3 oder neuer, sonst nimmt man das Target ohne `_V3`. Der Installer prüft das und nennt das richtige.
4. Bei Verbindungsproblemen: Taste **BOOT** halten, **RESET** tippen, **BOOT** loslassen.
5. Boards mit USB-UART-Brücke brauchen bei Bedarf einen Treiber: NodeISO20 mit CH343, Trainer20 mit CP210x.

Spätere Updates gehen ohne Kabel per OTA, siehe [Firmware-Update per OTA](../hw/logiBUS/Firmware-Update-OTA.md).

## Aufgabenkarten

Die Aufgabenkarten liegen in `C:\ms\sl\karten`. Es gibt Sammelbögen. Einzelkarten für `test_AX/single` und `test_B/single` kommen mit dem nächsten Release der Karten.

## Launch-Favoriten

Ab 4diac-ide-autoimport v1.1.0 stehen **Deploy** (Run/Debug) sowie **RunSkript_ElfManager** und **PreloadELF** (External Tools) automatisch in den Dropdown-Menüs. Ein manuelles „Organize Favorites“ ist nicht mehr nötig. Hintergrund zu den Skripten: [Deploy-Skripte und Launches](../hw/logiBUS/Deploy-Skripte-und-Launches.md).

## Fehlersuche

- Das Protokoll liegt in `C:\ms\sl\logs`. Der Pfad ist im Fenster anklickbar, per Rechtsklick lässt sich der Text oder alles kopieren.
- **Schulnetz mit HTTPS-Prüfung:** Ab Version 0.1.4 prüft der Installer Zertifikate über Windows.
- Der Installer aktualisiert sich beim Start selbst (mit Nachfrage). Ab Version 0.1.5 geht das ohne GitHub-API-Limit.

## Ordnerstruktur unter `C:\ms\sl`

| Ordner | Inhalt |
| --- | --- |
| `prj` | Projekte |
| `tools` | Werkzeuge |
| `firmware` | Firmware |
| `karten` | Aufgabenkarten |
| `dokumentation` | erzeugte PDFs |
| `logs` | Protokolle |
| `installer` | der Installer selbst |
