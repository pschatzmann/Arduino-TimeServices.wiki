The library, the unit tests and the desktop simulator build with CMake on Linux (SDL2 is needed for the simulator):

```
cmake -S . -B build
cmake --build build
ctest --test-dir build
./build/examples/desktop-simulator
```

The dependencies (TinyMaterialDesign, TinyGPU, TinyNTP and the Arduino emulator) are fetched from GitHub. To use local checkouts instead, pass `-DFETCHCONTENT_SOURCE_DIR_<NAME>=<path>`, e.g. `-DFETCHCONTENT_SOURCE_DIR_TINYNTP=../TinyNTP`. The emulator is built without HTTPS (no wolfSSL), which keeps the build fast.

## The simulator

- The GUI in a 240x320 SDL2 window; the mouse is the finger.
- The NTP servers are queried for real over the network of the computer, in their own thread.
- The NTP server listens on the NTP port 123. On Linux, ports below 1024 are privileged: give the program the right to use them with
  ```
  sudo setcap 'cap_net_bind_service=+ep' build/examples/desktop-simulator
  ```
  (again after each build), or lower the limit for all programs with `sudo sysctl net.ipv4.ip_unprivileged_port_start=123`. Without it the Publish tab shows that the port could not be opened. To use another port without privileges, set the environment variable `TS_NTP_PORT`, e.g. `TS_NTP_PORT=12123`.
- Query the server with the `tinyntp` tool of TinyNTP: `tinyntp localhost` (or `tinyntp -p 12123 localhost` for another port).
- The clock of the computer is only measured, never set.
- There is no GNSS receiver and no Bluetooth.
- The WiFi page works with a simulated WiFi (the password of the secured networks is "demo"). It starts connected; with the environment variable `TS_WIFI_STARTUP` set it starts without a network, so the WiFi page is shown on startup.
- With the environment variable `TS_SCREENSHOTS` set to a directory, the sources are queried for 20 seconds and then every page is saved there as BMP image.
