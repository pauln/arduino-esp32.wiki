# Building libraries for single-core ESP32

If you'd rather build your own versions of the relevant libraries (rather than use this repo or [lbernstone/arduino-esp32-solo](https://github.com/lbernstone/arduino-esp32-solo)), the following is a rough description of the process I used.  It may not be the ideal approach (especially step 3), but it worked for me.

1. Clone the [esp32-arduino-lib-builder](https://github.com/espressif/esp32-arduino-lib-builder) repo and install its dependencies, per its README
2. Run `build.sh` to download and initialise everything; this will also run an initial build
3. Compare the `/out/tools/sdk/include/config/sdkconfig.h` file with the `tools/sdk/include/config/sdkconfig.h` from `arduino-esp32-solo`, applying the differences to the `sdkconfig` file in the root of the lib-builder repo
4. Apply any other modifications, such as disabling the `abort()` in the MAC address verification routine if you want to run on an ESP32 with an incorrect MAC CRC in its EFUSE
5. Run `build.sh` again
6. Take the freshly-compiled versions of the relevant files from the `out/tools/sdk` directory

The files in question, per the `arduino-esp32-solo` repository, are:
```
tools/sdk/include/config/sdkconfig.h
tools/sdk/lib/libesp32.a
tools/sdk/lib/libfreertos.a
tools/sdk/lib/libsoc.a
tools/sdk/lib/libspi_flash.a
```