The GUI has five tabs at the bottom (Clock, Sources, Publish, Metrics, Settings) and a menu at the top right. The dot next to the menu is green while the clock is synchronised and amber otherwise.

## Menu

- **WiFi:** opens the [WiFi page](#wifi) (only on boards with WiFi).
- **Sync now:** queries all sources at once.
- **Light theme / Dark theme**
- **Shut down:** switches off the display and puts the board into deep sleep (ESP32 example); press the reset button to start again.

## Clock

![Clock](https://github.com/pschatzmann/Arduino-TimeServices/blob/main/docs/clock.png?raw=true)

- The state of the synchronisation: "STRATUM 2 - REF NTP" (green) or "NOT SYNCHRONISED" (amber).
- The date and time with milliseconds in the selected scale: **Local** (the time zone of the Settings), **UTC**, **TAI** (UTC + 37 s) or **GPS** (UTC + 18 s).
- **Local time zone:** the IANA name, the UTC offset, whether summer time (DST) is active, the encoding of the zone in the BLE Current Time Service (Local Time Information 0x2A0F) and the next change between standard and summer time.
- **Synchronisation quality:**
  - **Offset vs local clock:** how far the clock of the device is from the estimated true time. Negative means the local clock is ahead.
  - **Drift:** how fast that offset changes, in ppb (1 ppb is 1 ns per second).
  - **Root dispersion:** the error bar of the estimate.
  - **Root delay:** the network round trip to the time source.
- Problems that persist (a source failing for a minute, a server that cannot start, publishing without synchronisation) are listed at the bottom.

## Sources

![Sources](https://github.com/pschatzmann/Arduino-TimeServices/blob/main/docs/sources.png?raw=true)

One card per time source (NTP servers, the GNSS receiver, a BLE Current Time Service peer):

- The switch turns the source on and off.
- The status: **locked** (used for the fused time), **candidate**, **outlier** (too far from the others, ignored), **standby** (switched off, or its radio is not available) or **error**.
- **Offset**, **delay** and **jitter** of the source.
- Tap a card for the details: reach (the last 8 polls as octal bit mask), stratum, poll interval, last sample, host or peer, the state of the GNSS receiver (satellites, PPS) or of the BLE client, and the **weight**: the share of the source in the fused offset.

## Publish

![Publish](https://github.com/pschatzmann/Arduino-TimeServices/blob/main/docs/publish.png?raw=true)

- **NTP server (RFC 5905):** switch it on to serve the time to the devices in your network. It shows the published source, the stratum, the number of answered and dropped requests and the last client. While the published clock is not synchronised, the answers have stratum 16, so the clients ignore them.
- **BLE Current Time Service:** switch it on to serve the time to phones, watches and other boards over Bluetooth. It shows the connected peers, the notification interval and a preview of the Current Time characteristic (0x2A2B).
- **Server settings** opens the Settings.

## Metrics

![Metrics](https://github.com/pschatzmann/Arduino-TimeServices/blob/main/docs/metrics.png?raw=true)

The last 1, 5 or 15 minutes, one point per second, the newest at the right:

- **Fused offset change:** how the offset of the local clock changes. The axis shows the change since the start of the window; the footer shows the offset at the start and now. Before the clock of a board is set the offset is huge (the board clock starts in 1970), so the absolute values would not be readable.
- **Drift** in ppb.
- **Offset per source type** (NTP, GNSS dashed, BLE CTS), as change to the value in the footer.
- **Transport delay** of NTP and BLE CTS.

## Settings

![Settings](https://github.com/pschatzmann/Arduino-TimeServices/blob/main/docs/settings.png?raw=true)

- **NTP time servers:** host or host:port per server, with a switch and a delete button. Invalid entries are marked. **Quick add** adds well known servers, **Add server** an empty row. A host is taken over when you leave the field.
- **Published time source:** the fused clock, the system clock or a single source.
- **NTP server:** UDP port, stratum, reference id, leap indicator, rate limit per client and the allowed subnets (comma separated CIDR, e.g. `192.168.1.0/24`).
- **BLE Current Time Service:** advertising interval, notifications and their interval.
- **Disciplining:** the algorithm (Kalman = weighted mean, Marzullo = median, PLL/FLL), the time constant of the loop, the FLL bandwidth, the maximum slew, the holdover timeout and whether stratum 1 sources count twice.
- **Time zone**
- **Device:** **Step system clock** sets the clock of the device to the fused time when they differ by more than 128 ms, so that `time()` and `gettimeofday()` are correct as well. **Dark theme**.
- **Reset to defaults**

The settings are stored about 2 seconds after the last change (in the ESP32 example: in the flash).

## WiFi

![WiFi](https://github.com/pschatzmann/Arduino-TimeServices/blob/main/docs/wifi.png?raw=true) ![Networks](https://github.com/pschatzmann/Arduino-TimeServices/blob/main/docs/wifi-networks.png?raw=true) ![Password](https://github.com/pschatzmann/Arduino-TimeServices/blob/main/docs/wifi-password.png?raw=true)

The WiFi page is shown on startup when no network is stored, or when the stored one does not connect within 15 seconds; later it is in the menu.

- The button next to the SSID field opens the networks of a scan, with the signal strength and a lock for secured networks. Tap a network: an open network connects at once, for a secured one the keyboard opens for the password.
- When you tap a field, the page scrolls it to the top so that it stays visible above the keyboard.
- **Connect** (**Disconnect** while connected); the page closes once the connection works. The credentials are stored in the flash.
- **Cancel** leaves the page without connecting.
