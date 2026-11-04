[examples/esp32-s3-hosyond](https://github.com/pschatzmann/Arduino-TimeServices/blob/main/examples/esp32-s3-hosyond/esp32-s3-hosyond.ino) runs on the [ESP32-S3 2.8" Display (FBBA0125-002 / ESP32-S3 Hosyond Display)](https://github.com/pschatzmann/TinyGPU/wiki/Predefined-Boards#esp32-s3-28-display-fbba0125-002--esp32-s3-hosyond-display): an ILI9341 240x320 touch display.

Arduino IDE settings: board "ESP32S3 Dev Module", PSRAM "OPI PSRAM", Flash Size "16MB", Partition Scheme "Huge APP".

With arduino-cli:

```
arduino-cli compile --upload -p /dev/ttyACM0 \
  --fqbn "esp32:esp32:esp32s3:PSRAM=opi,FlashSize=16M,PartitionScheme=huge_app" \
  examples/esp32-s3-hosyond
```

Libraries: Arduino-TimeServices, TinyMaterialDesign, TinyGPU, TinyNTP, TinyCTS and NimBLE-Arduino.

## First start

The [WiFi page](User-Manual#wifi) opens: select your network with the button next to the SSID field, enter the password and tap **Connect**. The credentials are stored in the flash, and the page closes once the connection works. From then on the board connects at the start; if that fails, the WiFi page opens again after 15 seconds.

After the first answers of the NTP servers the clock is synchronised (green dot), and the clock of the ESP32 is set to the fused time.

## How the sketch works

- **WiFi:** `Esp32Wifi` (TinyMaterialDesign) connects with the stored credentials; `gui.setWifi(wifi)` adds the WiFi page.
- **NTP:** the NTP servers are queried in their own task on core 0 (`NtpSources::update()` blocks while it waits for an answer). The task also reports the state of the WiFi to the engine. The NTP server (`NtpPublisher`) runs in `loop()` on port 123.
- **Bluetooth:** `CtsSource` scans for a Current Time Service peer in its own task; `CtsPublisher` offers the service as "TimeServices". Both are off in the default settings: switch them on in the Sources and Publish tabs.
- **GNSS:** set `kGnssRx`, `kGnssTx` and `kGnssPps` to the pins of your receiver (NMEA on `Serial1`, PPS optional); `-1` = not connected.
- **System clock:** `stepSystemClock` is on, so `time()` and `gettimeofday()` are correct as well.
- **Settings:** stored in the flash with `Preferences` (namespace `timeservices`). `kConfigVersion` invalidates the stored settings when the layout of `SystemConfig` changes.
- **Shut down** in the menu switches off the backlight and puts the ESP32 into deep sleep; press the reset button to start again.
