```
src/
  TimeServices.h                   everything except Bluetooth
  TimeServices/
    TimeServicesConfig.h           limits (number of sources, history)
    Models.h                       configuration and state structs
    LocalClock.h                   the clock of the device
    TimeZoneInfo.h                 time zones (TinyTimeZone)
    TimeEngine.h                   fusion, telemetry, alerts, published clock
    NtpSources.h                   NTP servers as sources (TinyNTPClient)
    NtpPublisher.h                 NTP server (TinyNTPServer)
    GnssSource.h                   GNSS receiver (TinyGPSTimeSource)
    BleCts.h                       BLE CTS source and server (TinyCTS)
    UI/
      Theme.h, Icons.h, Widgets.h  colors, icons, app specific widgets
      TimeServicesApp.h            the frame: app bar, menu, navigation
      Pages/                       one class per tab (ServicePage)
examples/
  desktop-simulator/               GUI in an SDL2 window (CMake)
  esp32-s3-hosyond/                ESP32-S3 2.8" display
tests/
  test_engine.cpp                  fusion, outliers, holdover, steps, time zones
docs/                              screenshots
```

The generic parts are in the libraries it uses:

- [TinyNTP](https://github.com/pschatzmann/TinyNTP): NTP client and server, time zones, GPS time source.
- [TinyCTS](https://github.com/pschatzmann/TinyCTS): Bluetooth Current Time Service client and server.
- [TinyMaterialDesign](https://github.com/pschatzmann/TinyMaterialDesign): the widgets, pages, the WiFi page and the WiFi of the ESP32.
