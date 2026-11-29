# Training installer

The training installer sets up the 4diac IDE, the training projects and the tools for class with a few clicks. It is the standard way for students. The way without the installer is described on the page [Installation Eclipse 4diac](Installation-4diac.md).

!!! note "Source of the statements"
    The statements come from the maintainer of the installer (repository `Meisterschulen-am-Ostbahnhof-Munchen/TrainingsInstaller`: `README.md`, `KONZEPT.md`, `LIESMICH.txt`). I have not tried the installer myself. I have not tested the firmware function (USB, OTA) on hardware.

## Installation for students

1. Open the fixed link: <https://github.com/Meisterschulen-am-Ostbahnhof-Munchen/TrainingsInstaller/releases/latest/download/TrainingsInstaller.zip>
2. Right-click the ZIP file, **Properties**, tick **Unblock**.
3. Extract the ZIP file.
4. Run `install.cmd`.
5. Click the green button **Install / Repair** (about 0.5 GB download).

Everything ends up under `C:\ms\sl`, no administrator rights are needed.

## What is on the desktop afterwards

- Training shortcuts
- 4diac IDE
- 4diac projects
- Task cards
- logiBUS ELF management (see [ELF management](../hw/logiBUS/ELF-Verwaltung.md))
- **4diac training installer** (new)

The downloads folder may be deleted afterwards.

## The buttons

| Button | Effect |
| --- | --- |
| Install / Repair | First installation and repair |
| Update trainings | Fetches new training data. Your own changes are kept, the installer creates a backup branch. |
| New project | Creates a new project |
| Document | Creates a PDF in `C:\ms\sl\dokumentation` |
| Flash firmware | Flashes the firmware via USB (see below) |
| Clean up | Cleans up |
| Check | Checks the installation |
| Uninstall | Removes the installation |

## Flashing firmware via USB

1. Connect the device with a USB **data cable**.
2. Choose the target. The installer selects the port automatically.
3. **ESP32-P4:** The target with `_V3` only applies to chip revision v3 or newer, otherwise use the target without `_V3`. The installer checks this and names the right one.
4. If the connection fails: hold **BOOT**, tap **RESET**, release **BOOT**.
5. Boards with a USB-UART bridge may need a driver: NodeISO20 with CH343, Trainer20 with CP210x.

Later updates work without a cable via OTA, see [Firmware update via OTA](../hw/logiBUS/Firmware-Update-OTA.md).

## Task cards

The task cards are in `C:\ms\sl\karten`. There are collection sheets. Single cards for `test_AX/single` and `test_B/single` come with the next release of the cards.

## Launch favorites

From 4diac-ide-autoimport v1.1.0 on, **Deploy** (Run/Debug) as well as **RunSkript_ElfManager** and **PreloadELF** (External Tools) appear in the dropdown menus automatically. A manual "Organize Favorites" is no longer needed. Background on the scripts: [Deploy scripts and launches](../hw/logiBUS/Deploy-Skripte-und-Launches.md).

## Troubleshooting

- The log is in `C:\ms\sl\logs`. The path in the window is clickable, right-click copies the text or everything.
- **School network with HTTPS inspection:** From version 0.1.4 the installer checks certificates through Windows.
- The installer updates itself at startup (with a prompt). From version 0.1.5 this works without the GitHub API limit.

## Folder structure under `C:\ms\sl`

| Folder | Content |
| --- | --- |
| `prj` | Projects |
| `tools` | Tools |
| `firmware` | Firmware |
| `karten` | Task cards |
| `dokumentation` | Generated PDFs |
| `logs` | Logs |
| `installer` | The installer itself |
