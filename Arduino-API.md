Include `TimeServices.h`; the Bluetooth classes are in `TimeServices/BleCts.h` (include it after `TinyCTS.h`) and the WiFi of the ESP32 is in `TinyMaterialDesign/Wifi/WifiEsp32.h`. All classes are in the namespace `time_services`, which `TimeServices.h` uses on Arduino.

## Layers

| Layer | Classes |
|---|---|
| Engine | `TimeEngine` (fusion, telemetry, alerts, `published()`), `LocalClock` / `SystemClock`, `TimeZoneInfo` |
| Sources | `NtpSources<UDP>` (TinyNTPClient), `GnssSource` (TinyGPSTimeSource), `CtsSource` (TinyCTSClient) |
| Publishers | `NtpPublisher<UDP>` (TinyNTPServer), `CtsPublisher` (TinyCTSServer) |
| GUI | `TimeServicesApp` (frame, menu, `tinymd::PageNavigator`), `ClockPage`, `SourcesPage`, `PublishPage`, `MetricsPage`, `SettingsPage` (each a `ServicePage`, i.e. a `tinymd::Page`), the WiFi page `tinymd::WifiLoginPage` |

You can use the engine with the sources and publishers alone (no display), or add the GUI.

## Minimal program without display

```cpp
#include <WiFi.h>
#include <WiFiUdp.h>
#include "TimeServices.h"

TimeEngine engine;
NtpSources<WiFiUDP> ntpSources(engine);
NtpPublisher<WiFiUDP> ntpServer(engine);

void setup() {
  WiFi.begin("ssid", "password");
  SystemConfig cfg = defaultConfig();
  cfg.ntpServer.enabled = true;
  engine.begin(cfg);
}

void loop() {
  engine.setNetworkAvailable(WiFi.status() == WL_CONNECTED);
  ntpSources.update();  // blocks while waiting for an answer
  engine.tick();        // the fusion, once per second
  ntpServer.process();
}
```

In a real program `ntpSources.update()` runs in its own task, because it blocks for up to the timeout (2.5 s) of each server.

## The engine

- `begin(config)`, `config()`, `setConfig(config)`: the `SystemConfig` (sources, disciplining, servers, time zone). It only has fixed size fields, so it can be stored as bytes (`Preferences::putBytes()`).
- `tick()`: call it often; the fusion runs once per second.
- `nowMs()`: the estimated true UTC time (local clock + fused offset).
- `status()`, `telemetry(id)`, `history(points, n)`, `alerts()`: the state for the GUI.
- `published()`: the clock that the servers publish.
- `setNetworkAvailable()`, `setBluetoothAvailable()`: the sources of a radio that is off are put on standby.
- `onAlert`: called when an alert is raised or cleared.
- Own sources report with `isDue(id)`, `recordSample(id, offsetMs, delayMs, detail)` and `recordError(id, text)`.

All public methods are thread safe.

## The GUI

```cpp
TimeServicesApp<RGB565> gui(board, engine);

void setup() {
  engine.begin(defaultConfig());
  gui.setWifi(wifi);                 // optional: WiFi page
  gui.onSettingsChanged = saveConfig;  // 2 s after the last change
  gui.onShutdown = shutdown;           // optional: "Shut down" in the menu
  gui.begin();
}

void loop() {
  engine.tick();
  gui.update();
}
```

Further pages can be added with `addPage()` (derive from `ServicePage`).
