# Griswold LED Controller

Version 3. ESP8266 controller for a string of WS2811 or WS2812B lights, with a web interface and MQTT. It is a fork of [Russell's FASTLEDs](https://github.com/russp81/LEDLAMP_FASTLEDs), which is a fork of [McLighting](https://github.com/toblum/McLighting). The name is Clark Griswold's.

Version 2 was the async rewrite of the original sketch. This line is the PlatformIO firmware in `src/`, and it targets a Wemos D1 mini.

## Hardware

- Board: Wemos D1 mini (ESP8266), 160 MHz, 4 MB flash (`env:d1_mini`)
- **The deployed unit, `griswold.local`, is an ESP8266 with 1 MB flash** (`env:esp8266_1m`, same pin map). It replaced a failed 4 MB module. See [Deploying to the 1 MB unit](#deploying-to-the-1-mb-unit).
- Data: GPIO14
- Relay: GPIO12, the pinout of an original Sonoff
- Default build: WS2811, color order RGB
- Garage install: uncomment `#define GARAGE` in `src/globals.h` for WS2812B, color order GRB

Interrupts stay off for a whole WS2811 frame. A WiFi interrupt between pixels makes the string latch a partial frame. After each frame, `loop()` leaves an unlocked window so the radio can run.

## Build

Clone with the library submodules, then build with PlatformIO:

```
git clone --recursive https://github.com/jake-b/Griswold-LED-Controller.git
cd Griswold-LED-Controller
pio run -e d1_mini
```

If the `lib/` directories are empty, run `git submodule update --init`.

Each build writes `src/build_version.h` with the short git hash and the local time. That file is not committed. The web footer shows `3.x`, the git hash, and the build time. A `-dirty` suffix means the tree had uncommitted changes when it was compiled.

On a 4 MB board, upload firmware over Arduino OTA. This does not touch the filesystem. **Do not use this for the 1 MB unit.**

```
pio run -e d1_mini -t upload --upload-port <device-ip>
```

`upload_flags` in `platformio.ini` pins the OTA callback port. Change it if that port is already in use.

## Deploying to the 1 MB unit

A bad image means opening the installation and reconnecting a serial cable. Follow this exactly, and get the owner's go-ahead before uploading.

**Rules**

- Build with `-e esp8266_1m`. **Never send a `d1_mini` image to this unit.** The updater checks the flash size of a plain image but skips that check for a gzipped one, so a gzipped 4 MB build would be accepted.
- OTA must be gzipped. Two plain images do not fit in 1 MB, so `pio run -t upload` over OTA does not work here. The compressed file must be under about 400 KB (409,600 bytes); it was 340 KB in December 2026.
- Never run `uploadfs` against it. That erases `config.json` and the palettes.
- Do not change the flash layout (`eagle.flash.1m128.ld`), `flash_mode = dout`, the platform version, or remove `ArduinoOTA` from the sketch. Any of these can cost you OTA or the saved files.
- Keep power on during the upload and for a minute afterwards. The bootloader unpacks the image after the reboot, and losing power then leaves no working firmware.
- A crash early in `setup()` or `loop()` also means serial recovery. There is no rollback. Try risky changes on a spare board first.

**Steps**

```
pio run -e esp8266_1m
BIN=.pio/build/esp8266_1m/firmware.bin
# Byte 4 of the header must be 20 (1 MB). Stop if it is anything else.
xxd -s 3 -l 1 -p $BIN
gzip -9 -c $BIN > $BIN.gz
wc -c $BIN.gz
# The unit should answer, with a healthy link, before you start.
curl http://griswold.local/wifi
python3 ~/.platformio/packages/framework-arduinoespressif8266/tools/espota.py \
  -i griswold.local -p 8266 -P 55910 -f $BIN.gz -r
```

Afterwards, check that the web footer shows the new build time and that your settings are still there. A failed transfer leaves the old firmware running.

**Serial recovery** (also how to set up a new 1 MB board)

With only TX, RX, 3V3 and GND wired there is no auto-reset. Power up with GPIO0 held low before each command, then power up with it released to boot. Use a 3.3V supply that can deliver 500 mA; a USB serial adapter's 3.3V pin may not.

```
pio run -e esp8266_1m -t upload   --upload-port /dev/cu.usbserial-XXXX
pio run -e esp8266_1m -t uploadfs --upload-port /dev/cu.usbserial-XXXX   # new or wiped boards only
```

## Web interface and settings

On first boot the device opens a WiFi setup portal. Settings are saved in `/config.json` on SPIFFS and loaded again on boot. Choosing a pattern or Off writes `mode` and `last_mode` only. `mode` is what is running, including Off. `last_mode` is the pattern used the next time the lights turn on. Brightness, color, and the other settings still wait for Save. A reboot restores `mode` and drives the relay from it.

The factory web username and password are `admin` and `admin`. Change them in the configuration. The filesystem editor is at `http://<device>/edit` and uses HTTP digest with those credentials.

The page and the palette files live in `data/`. Put individual files on the device through `/edit`. Do not run `pio run -t uploadfs` on a device you have already configured. That command replaces the whole SPIFFS image, including `config.json` and the palettes.

`/config.json` on the device holds the HTTP and MQTT passwords, and SPIFFS files are served from the web root. Do not commit a copy of that file, and do not expose the device to the public internet.

Each boot appends the reset reason to `/reset.log` and keeps the last eight lines. The Console page shows that file. It is the record of a crash when nothing is attached to serial. Clear reset log replaces the file with a `Log reset` line so later entries are new.

MQTT topics follow the configured topic prefix so Home Assistant can turn the string on and off.

## Palettes

PaletteKnife sources are the `.c3g` files in `palettes/`. The files the device loads are the `.bin` files in `data/palettes/`. Convert a source with:

```
python3 palette_convert/palette_convert.py palettes/christmas-candy.c3g
```

That writes `palettes/christmas-candy.bin`. Copy the binaries you want into `data/palettes/` and upload those files.

The saved palette is a number: its position among the filenames in sorted order. Adding or removing a palette file can shift it, so choose the palette again and press Save.

## Libraries

`lib/` contains pinned git submodules, except `ESPAsyncWebServer`, which is copied into this repo:

- [FastLED](https://github.com/FastLED/FastLED) 3.4.0
- [ArduinoJson](https://github.com/bblanchon/ArduinoJson) 5
- [ESPAsyncTCP](https://github.com/me-no-dev/ESPAsyncTCP)
- [ESPAsyncWebServer](https://github.com/arjenhiemstra/ESPAsyncWebServer), from upstream `43381ab` plus a local fix that bounds the websocket control queue
- [ESPAsyncWiFiManager](https://github.com/alanswx/ESPAsyncWiFiManager)
- [AsyncMqttClient](https://github.com/marvinroger/async-mqtt-client)

## License

Griswold is released under the GNU Lesser General Public License v3.0, the same license as McLighting. See [LICENSE](LICENSE).
