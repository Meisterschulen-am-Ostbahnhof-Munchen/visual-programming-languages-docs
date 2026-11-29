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

## From build b-276

From `b-276-ga607c6f4` on there is additionally (state: built, not tested on hardware; **packed images via `/ota/` are untested**):

- `GET /deviceinfo/` reports the board name under `"app"` as `{"board": "<name>"}`, that is the name from `Application_<name>.bin`, for example `ESP32S31_Trainer20` or `HutschienenmopedXL`. The default build reports `default`. `"ota"` also reports `{"stream": true, "max_size": …}`.
- `POST /ota/`: The image is written as a raw body with `Content-Length` directly into the free OTA partition, without an intermediate copy in `/data`. That would otherwise be too small on boards with many ELFs.
- Checked beforehand are the size, the chip in the image header, for a packed image the matching bootloader, and optionally `?board=<name>` against the own board.
- On an error 4xx or 5xx comes with a text, the running firmware stays active. On success 200 comes with "OTA Update done, Rebooting...".
- The image itself does not carry the board name. The name is only checked through `?board`.
