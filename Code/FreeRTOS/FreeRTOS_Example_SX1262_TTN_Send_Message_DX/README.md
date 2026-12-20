# ESPKnack FreeRTOS LoRaWAN uplink example

This Arduino sketch shows how an ESPKnack can send an event to The Things Network (TTN) through its SX1262 radio. Three event sources share one radio task: the user button, incoming RS-485 activity, and a ten-minute software timer. Use it as a starting point for event-driven telemetry.

## Run the example

1. Open [the sketch](FreeRTOS_Example_SX1262_TTN_Send_Message_DX.ino) in Arduino IDE with ESP32-C6 board support and install RadioLib.
2. Fit an antenna for your hardware and region. The sketch ships configured for EU868 with ADR disabled and DR3 selected. Match the band and data rate to your device, gateway coverage, and TTN frequency plan before transmitting.
3. Register an OTAA end device in TTN. Set the sketch’s identifiers and keys to match that device in a private local copy. Keep keys out of commits and shared logs.
4. Upload and open the serial monitor at 115200 baud. Press the user button to trigger a send and check the device’s live data in TTN for an uplink on FPort 1.

## Function guide

| Function | What it does |
| --- | --- |
| `setup()` | Configures serial logging, the status LED, SPI, the SX1262 and OTAA parameters. Starts the binary semaphore, ten-minute timer and three tasks. If the radio fails to initialize, the LED flashes and setup stops. |
| `heartbeatCallback()` | Signals the radio task on each timer tick. |
| `buttonTask()` | Polls and debounces the active-low button, flashes the LED and signals the radio task. |
| `rs485Task()` | Listens on UART1 at 9600 baud, 8N1. Drains received bytes and treats activity as a trigger. |
| `loraTask()` | Waits for a trigger, joins via OTAA when needed, formats the configured latitude, longitude and altitude, and attempts an unconfirmed uplink on FPort 1. |
| `getRadioLibError()` | Maps selected RadioLib result codes to readable serial messages. |
| `loop()` | Yields while the FreeRTOS tasks handle events. |

The payload contains fixed example coordinates. The sketch neither reads a GNSS receiver nor forwards the RS-485 data. A binary semaphore can combine events that arrive before the radio task consumes them. An unconfirmed send result is local feedback. Check TTN to confirm gateway and network delivery.

[All code examples](../../README.md) · [ESPKnack documentation](https://ditronix.github.io/projects/espknack/) · [LoRa setup and examples](https://ditronix.github.io/projects/espknack/LoRa-Testing-and-Code-Examples.html)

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
