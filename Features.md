## Time sources

- **NTP servers:** a configurable list (host or host:port), each queried with a TinyNTPClient in its own poll interval; a failed poll is retried after 5 s. Kiss-o'-death and unsynchronised servers are rejected. Each source reports offset, delay, stratum and reference id.
- **GNSS receiver:** NMEA (RMC, ZDA, GGA, GSV) over a serial port and, optionally, the pulse per second (PPS) on a pin (TinyNTP's `TinyGPSTimeSource`).
- **BLE Current Time Service peer:** a phone, a watch or another board that offers the Current Time Service (TinyCTS client), with the round trip of the read as delay.

## Fusion (disciplining)

- Outlier rejection against the median (from 3 sources on).
- Weighted mean ("Kalman"), median ("Marzullo") or PLL/FLL; stratum 1 sources can count twice.
- Loop filter with time constant and maximum slew; large errors (> 128 ms) are taken over in one step.
- Holdover when all sources are lost, up to a timeout (then stratum 16).
- Per source: reach, jitter, status (locked, candidate, outlier, standby, error).
- Drift (ppb), root delay and root dispersion of the fused clock.
- Optionally the clock of the device is set to the fused time (`settimeofday()`).
- Alerts for problems that persist (source failing, server error, publishing without synchronisation), reported to a callback.

## Publishing

- **NTP server** (TinyNTPServer): port, stratum, reference id, leap indicator, root delay and dispersion of the published clock, allowed IPv4 subnets, rate limit per client; statistics of answered and dropped requests.
- **BLE Current Time Service** (TinyCTSServer): Current Time with notifications, Local Time Information from the time zone, Reference Time Information (source, accuracy, time since the last update), advertising interval.
- The published clock: the fused clock, the system clock or a single source. While it is not synchronised, the clients get stratum 16.

## Time zones

- Any IANA zone (TinyNTP's zone table), local time with summer time, the next transition.
- TAI and GPS time.

## GUI

- TinyMaterialDesign touch GUI with five tabs (Clock, Sources, Publish, Metrics, Settings), a menu, light and dark theme.
- WiFi page: scan, network selection, password, stored credentials (TinyMaterialDesign's `WifiLoginPage`).
- Charts of the last 1, 5 or 15 minutes.

## Platforms

- ESP32 (WiFi, NimBLE); the engine and the NTP parts work with any board that has an Arduino UDP class.
- Desktop (Linux) with CMake: the GUI in an SDL2 window with real NTP queries, and the unit tests.
