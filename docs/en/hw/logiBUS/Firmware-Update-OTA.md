# Firmware update via OTA over the file server

The firmware can be updated without a serial cable: you upload the application firmware through the web interface of the board and trigger the update.

!!! warning "State: not tested on hardware"
    The procedure comes from the firmware development (ELFMASTER). It has not been tested on hardware there, and I have not followed it myself.

## Procedure

1. Upload the file `Application_<Board>.bin`. **Not** the `merged-flash` file, which is only meant for flashing via USB.
2. In the file list the **Chip** column must be green, otherwise the file does not match the board.
3. Click **Update**.
4. The firmware restarts by itself afterwards.

Flashing via USB cable (first flashing, new boards) is a different route and is not covered on this page.
