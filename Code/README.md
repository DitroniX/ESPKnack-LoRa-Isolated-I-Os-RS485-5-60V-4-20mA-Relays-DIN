# ESPKnack SDK code examples

<!-- ditronix-code-introduction -->
Use this folder to explore the code and firmware for **ESPKnack**. The available folders include `Arduino`, `PlatformIO`. Choose an example for your hardware, read its README, and check its dependencies and configuration before building or uploading.
<!-- /ditronix-code-introduction -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/espknack/) · [Jumper settings](https://docs.ditronix.net/projects/espknack/Jumpers) · [Board devices](https://docs.ditronix.net/projects/espknack/Board-Devices-and-Functions) · [Schematics](https://docs.ditronix.net/projects/espknack/Schematic-Diagrams) · [Board updates](https://docs.ditronix.net/projects/espknack/Updates) · [Discussions](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/discussions)
<!-- /ditronix-guide-links -->

## Reference documents

- [Board devices and functions](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN/wiki/Board-Devices-and-Functions)

- [ESPKnack project documentation](https://ditronix.github.io/projects/espknack/)
- [ESPKnack brochure](https://ditronix.github.io/projects/espknack/brochure/)

## Example index

Start with board bring-up, then pick the smallest example for the interface you want to test. Check your board revision and disconnect external loads before running output tests. EEPROM and SD write tests modify stored data.

### Getting started

| SDK example | What it provides |
| --- | --- |
| [Arduino sketches](Arduino/) | Standalone Arduino examples for board bring-up, GPIO, ADC, I²C, storage, radio and RS-485 tests. |
| [FreeRTOS examples](FreeRTOS/) | FreeRTOS-based LoRa and communications examples. |
| [PlatformIO initial bring-up](PlatformIO/ESPKnack_Initial_BringUp/) | A complete PlatformIO project for board checks, EEPROM, expander outputs, PWM, LEDs and RS-485 transmission. |
| [FreeRTOS SX1262 TTN uplink](FreeRTOS/FreeRTOS_Example_SX1262_TTN_Send_Message_DX/) | Event-driven LoRaWAN telemetry using a button, RS-485 activity and a heartbeat timer. |

## Firmware tree

```text
Code/
├── Arduino/                         Peripheral and interface sketches
│   ├── ESPKnack_Initial_BringUp/    Board bring-up
│   ├── ADS1115_ADC_Test/             ADC
│   ├── DS3231_Test/                  RTC
│   ├── EEPROM_ReadOnly_Test/         EEPROM read
│   ├── EEPROM_WriteRead_Test/        EEPROM read/write
│   ├── I2C_Port_Scanner_Test/        I²C scanner
│   ├── LoRa_Point_to_point_Test/     LoRa point-to-point
│   ├── RS_485_Comms_RX_Test/         RS-485 receive
│   ├── RS_485_Comms_TX_Test/         RS-485 transmit
│   ├── TMP102_Test/                  Temperature sensor
│   └── WiFi_Scan_Test/               Wi-Fi scan
├── FreeRTOS/                         FreeRTOS LoRa examples
└── PlatformIO/                       PlatformIO projects
    └── ESPKnack_Initial_BringUp/     Initial board bring-up
```

## Arduino sketches

Open a sketch from its own folder in Arduino IDE. Select an ESP32-C6 board and install the libraries listed in the sketch includes. Check each sketch’s serial baud rate and hardware requirements before uploading.

### Initial checks

| Example | What to test |
| --- | --- |
| [ESPKnack Initial BringUp](Arduino/ESPKnack_Initial_BringUp/) | Exercise the main board from Arduino IDE. |
| [GetMAC Serial Test](Arduino/GetMAC_Serial_Test/) | Print the Wi-Fi MAC address and chip ID. |
| [I2C Port Scanner Test](Arduino/I2C_Port_Scanner_Test/) | List addresses that respond on the I²C bus. |
| [SPI Info](Arduino/SPI_Info/) | Report the SPI configuration. |
| [SPI Port Toggle Pins](Arduino/SPI_Port_Toggle_Pins/) | Exercise SPI pin outputs. |
| [User Button Test](Arduino/User_Button_Test/) | Check user-button input. |
| [RED LED Test](Arduino/RED_LED_Test/) | Exercise the red LED. |
| [RGB LED Test](Arduino/RGB_LED_Test/) | Cycle the addressable RGB LED. |

### Inputs, outputs and I²C peripherals

| Example | What to test |
| --- | --- |
| [ADS1115 ADC Test](Arduino/ADS1115_ADC_Test/) | Read the external ADC. |
| [DS3231 Test](Arduino/DS3231_Test/) | Exercise the real-time clock. |
| [TMP102 Test](Arduino/TMP102_Test/) | Read the temperature sensor. |
| [EEPROM ReadOnly Test](Arduino/EEPROM_ReadOnly_Test/) | Read the EEPROM. |
| [EEPROM WriteRead Test](Arduino/EEPROM_WriteRead_Test/) | Write and read test data in EEPROM. |
| [GP2 Mixed Mode GPIO Test](Arduino/GP2_Mixed_Mode_GPIO_Test/) | Exercise the mixed-mode GP2 pin. |
| [GPIO P5 Test](Arduino/GPIO_P5_Test/) | Exercise GPIO P5. |
| [OPTO Out Test](Arduino/OPTO_Out_Test/) | Exercise the opto output. |
| [PWM Test](Arduino/PWM_Test/) | Exercise the pulse-width modulation output. |
| [Relay 1 Test](Arduino/Relay_1_Test/) | Exercise relay 1. |
| [Relay 2 Test](Arduino/Relay_2_Test/) | Exercise relay 2. |
| [TCA6408A Inputs Test](Arduino/TCA6408A_Inputs_Test/) | Read GPIO expander inputs. |
| [TCA6408A Cycle Outputs](Arduino/TCA6408A_Cycle_Outputs/) | Cycle GPIO expander outputs. |
| [TCA6408A Test](Arduino/TCA6408A_Test/) | Exercise the GPIO expander. |

### Radio and serial

| Example | What to test |
| --- | --- |
| [WiFi Scan Test](Arduino/WiFi_Scan_Test/) | List nearby Wi-Fi networks. |
| [WiFi Advanced Scan Test](Arduino/WiFi_Advanced_Scan_Test/) | Run the detailed Wi-Fi scan. |
| [LoRa Module Carrier Test](Arduino/LoRa_Module_Carrier_Test/) | Generate a carrier for RF bench testing. |
| [LoRa Module TX Packet Test](Arduino/LoRa_Module_TX_Packet_Test/) | Send a LoRa test packet. |
| [LoRa Point to Point Test](Arduino/LoRa_Point_to_Point_Test/) | Exercise a direct LoRa link. |
| [RS-485 EN Toggle Test](Arduino/RS-485_EN_Toggle_Test/) | Toggle the transceiver direction pin. |
| [RS 485 Comms RX Test](Arduino/RS_485_Comms_RX_Test/) | Exercise RS-485 reception. |
| [RS 485 Comms TX Test](Arduino/RS_485_Comms_TX_Test/) | Exercise RS-485 transmission. |

### Display and storage

| Example | What to test |
| --- | --- |
| [OLED Test](Arduino/OLED_Test/) | Exercise an OLED display. |
| [Panel Test](Arduino/Panel_Test/) | Exercise the optional display panel. |
| [MicroSD Test](Arduino/MicroSD_Test/) | Exercise the microSD interface with the supplied example file. |
| [SD ReadWrite Test](Arduino/SD_ReadWrite_Test/) | Exercise SD card file operations. |

[Input states reference](Arduino/Input%20States.txt) · [Project documentation](https://ditronix.github.io/projects/espknack/) · [Brochure](https://ditronix.github.io/projects/espknack/brochure/) · [Repository license](../LICENSE)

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

<!-- codex-code-tree -->
## Code tree

```text
Code/
├── Arduino/
├── FreeRTOS/
├── PlatformIO/
```

This tree lists the firmware and example areas in this repository.
<!-- /codex-code-tree -->
