# ESPKnack PlatformIO SDK bring-up

## Project files

<!-- ditronix-project-tree -->
```text
ESPKnack_Initial_BringUp/
├── src/
│   └── main.cpp
├── platformio.ini
└── README.md
```
<!-- /ditronix-project-tree -->

**PlatformIO environment** · `esp32-c6-devkitm-1` (board `esp32-c6-devkitm-1`). Use this project’s `platformio.ini`. Build with `pio run -e esp32-c6-devkitm-1`, then add `-t upload` to upload.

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

[Project README](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN#readme)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/tree/main/Code) for firmware and sketches | [Discussions](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/discussions) for questions and feedback |
| [Datasheets and information](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/tree/main/Datasheets%20and%20Information) for hardware documentation | [Issues](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/issues) for bug reports and fixes |
| [Certification](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/tree/main/Certification) for project and component records | [Contact DitroniX](https://ditronix.net/pages/contact) |
| [Project documentation](https://ditronix.github.io/projects/espknack/) · [Product brochure](https://ditronix.github.io/projects/espknack/brochure/) | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

## Reference documents

- [Board devices and functions](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/Board-Devices-and-Functions)
