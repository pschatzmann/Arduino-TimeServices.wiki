The library follows the Android app: the same sources, the same fusion, the same servers and the same five tabs. The differences come from the platform:

| | Android app | Arduino |
|---|---|---|
| System clock | cannot be set by an app: the time is the system clock plus the fused offset | can be set to the fused time (`stepSystemClock`) |
| GNSS | Location API, optionally the raw GNSS clock | NMEA receiver on a serial port, optionally PPS |
| Notifications | system notifications | alerts on the Clock page and a callback (`TimeEngine::onAlert`) |
| WiFi | the settings of the phone | WiFi page (scan, password, stored credentials) |
| Background | foreground service, wake lock | the board runs all the time |
| Languages | English, German, French, Spanish, Chinese | English |
| NTP server port | 12123 (an app cannot use ports below 1024) | 123, the NTP port |

Not ported:

- the NTP analyser (query any server and show the packet) and the self test of the NTP server,
- the keep-awake and battery settings,
- the click sound on each second.
