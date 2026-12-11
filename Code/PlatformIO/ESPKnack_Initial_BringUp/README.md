# ESPKnack PlatformIO SDK bring-up

Use this example to exercise the main ESPKnack board on the bench. It provides a starting point for configuring serial ports, probing the I²C bus, using the GPIO expander and EEPROM, and driving basic outputs.

## Build and run

1. Open this directory in PlatformIO. The [configuration](platformio.ini) selects the Arduino framework and the `esp32-c6-devkitm-1` environment. It declares I2C_EEPROM, TCA6408A and Adafruit NeoPixel as dependencies.
2. Disconnect external loads before running the test. The firmware drives GPIO expander outputs and PWM, and **writes to EEPROM address 10**. Use a test board or back up any settings stored there.
3. Connect the USB programming port and run `pio run` to build, `pio run -t upload` to flash, and `pio device monitor` to view results. The project sets upload speed to 921600 and monitor speed to 115200. Select the correct port if auto-detection fails.

## Function guide

| Function in [main.cpp](src/main.cpp) | What it does |
| --- | --- |
| `setup()` | Opens the debug and RS-485 UARTs, sets the direction pin and status LED, starts I²C at 100 kHz, scans devices, initializes the TCA6408A and EEPROM, prints stored example values and timings, configures expander pins, and prints the Wi-Fi MAC and chip ID. |
| `ScanI2CBus()` | Probes addresses and prints responses with candidate part names. An address match alone cannot identify an attached device. |
| `RGB_Test()` | Cycles the addressable LED through red, green, blue and white. |
| `loop()` | Sends a test string on RS-485, exercises expander pins 4–7 in turn, ramps the PWM output, and cycles the addressable and red status LEDs. |

Look for the serial banner, I²C scan and EEPROM timings first. Then observe the expander, PWM and LED sequence. Use an appropriate RS-485 receiver to check the transmitted string. The temperature, humidity and pressure in the log are example values read from EEPROM, and Wi-Fi station mode is used to report the MAC address.

If the TCA6408A fails to initialize, setup stops. The EEPROM connection error says “stopped,” but the current code continues into the read/write checks. Check the bus and EEPROM before interpreting those results.

[All code examples](../../README.md) · [Arduino bring-up sketch](../../Arduino/ESPKnack_Initial_BringUp/) · [ESPKnack documentation](https://ditronix.github.io/projects/espknack/)
