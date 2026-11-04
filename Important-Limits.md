## Status

The library is a working prototype. The engine, the NTP parts and the GUI are tested on the desktop (unit tests, a simulator with real NTP queries, scripted GUI tests). The ESP32 example compiles and runs on the ESP32-S3 2.8" display, but WiFi, Bluetooth and GNSS have not been tested on real hardware yet.

## Accuracy

- **NTP:** the time of TinyNTPClient has a resolution of 1 ms, and the delay is the round trip minus the processing time of the server. Over WiFi expect a few ms; asymmetric routes add an error that no NTP client can see.
- **GNSS without PPS:** the time of a sentence is taken when its first character arrives. Receivers send the sentences 50-500 ms after the start of the second: set the latency of your receiver (`GnssSource::setLatencyMs()`), or the GNSS source is off by that much. With PPS the time is precise to a few µs.
- **BLE CTS:** the Current Time has a resolution of 1/256 s and the client scans and connects for each reading (several seconds), so the BLE source is poll-limited (default every 60 s) and accurate to tens of ms.
- The clock of the device is only stepped (large offsets), not slewed; between the readings it runs on its own oscillator.

## Publishing

- The NTP server has no authentication. Limit it to your network with the allowed subnets and do not make it reachable from the internet.
- While the published clock is not synchronised, the NTP answers have stratum 16 and leap indicator 3, so the clients ignore them; the BLE Current Time reports an unknown time.
- The server uses the NTP port 123 (configurable in the Settings). On a Linux desktop the simulator needs the right to use this privileged port (see [Desktop build](Desktop-Build)).

## Platforms

- The Bluetooth classes need a Bluetooth stack that TinyCTS supports (NimBLE-Arduino on the ESP32). The macOS and Windows backends of TinyCTS are experimental.
- The GUI needs a display supported by TinyGPU with touch; it is designed for 240x320.

## License

The library itself is MIT licensed, but it needs TinyNTP, and for Bluetooth TinyCTS, which are GPL v3: a program built with them is covered by the GPL.
