## Getting started

Open an example from this folder, read its local README and source configuration, select the matching board and port, install the required libraries, and upload using the documented serial settings.

# ESPKnack Arduino examples

Arduino sketches for this repository.

## Example index

**Arduino IDE board** · Select **ESP32C6 Dev Module** under **Tools → Board → ESP32 Arduino**. Open the example sketch and select the connected port.

### Getting started

| Example or folder | What it provides |
| --- | --- |
| [ESPKnack Initial BringUp](ESPKnack_Initial_BringUp/) | Check basic board initialization, pin assignments and serial output before testing individual peripherals. |
| [GetMAC Serial Test](GetMAC_Serial_Test/) | Print the Wi-Fi MAC address and ESP chip identifier on the serial console. |

### Inputs, outputs and I²C peripherals

| Example or folder | What it provides |
| --- | --- |
| [ADS1115 ADC Test](ADS1115_ADC_Test/) | Read and report measurements from the external ADS1115 ADC. |
| [DS3231 Test](DS3231_Test/) | Exercise the DS3231 real-time clock. |
| [EEPROM ReadOnly Test](EEPROM_ReadOnly_Test/) | Read stored EEPROM data and write to address 10 for timing, despite the ReadOnly name. |
| [EEPROM WriteRead Test](EEPROM_WriteRead_Test/) | Exercise EEPROM access. Check the sketch for writes before running on a board with saved settings. |
| [GP2 Mixed Mode GPIO Test](GP2_Mixed_Mode_GPIO_Test/) | Exercise a GPIO as both an input and an output. |
| [GPIO P5 Test](GPIO_P5_Test/) | Exercise the GPIO named in the sketch. |
| [I2C Port Scanner Test](I2C_Port_Scanner_Test/) | List addresses that acknowledge on the I²C bus. |
| [OPTO Out Test](OPTO_Out_Test/) | Exercise the opto-isolated output. |
| [PWM Test](PWM_Test/) | Drive the configured PWM output and observe its response. |
| [RED LED Test](RED_LED_Test/) | Exercise the named onboard indicator LED. |
| [Relay 1 Test](Relay_1_Test/) | Switch the named relay output. Disconnect external loads before running the test. |
| [Relay 2 Test](Relay_2_Test/) | Switch the named relay output. Disconnect external loads before running the test. |
| [RGB LED Test](RGB_LED_Test/) | Exercise the addressable RGB LED output. |
| [TCA6408A Cycle Outputs](TCA6408A_Cycle_Outputs/) | Cycle GPIO expander outputs and observe the expected states. |
| [TCA6408A Inputs Test](TCA6408A_Inputs_Test/) | Read and report GPIO expander input states. |
| [TCA6408A Test](TCA6408A_Test/) | Exercise GPIO through the I²C expander. |
| [TMP102 Test](TMP102_Test/) | Read temperature from the TMP102 sensor. |
| [User Button Test](User_Button_Test/) | Observe the user-button input and its reported state. |

### Communications

| Example or folder | What it provides |
| --- | --- |
| [LoRa Module Carrier Test](LoRa_Module_Carrier_Test/) | Generate an RF carrier for bench testing at the configured frequency. |
| [LoRa Module TX Packet Test](LoRa_Module_TX_Packet_Test/) | Transmit a LoRa test packet and verify it on a compatible receiver. |
| [LoRa Point to Point Test](LoRa_Point_to_Point_Test/) | Test a direct LoRa link between compatible radios. |
| [RS-485 EN Toggle Test](RS-485_EN_Toggle_Test/) | Toggle the RS-485 transceiver direction pin for a bench check. |
| [RS 485 Comms RX Test](RS_485_Comms_RX_Test/) | Receive RS-485 traffic and report incoming data on the serial console. |
| [RS 485 Comms TX Test](RS_485_Comms_TX_Test/) | Send a test message over RS-485 and check it at a receiving device. |
| [SPI Info](SPI_Info/) | Print details of the SPI configuration. |
| [SPI Port Toggle Pins](SPI_Port_Toggle_Pins/) | Toggle SPI pins so their signals can be checked on the bench. |
| [WiFi Advanced Scan Test](WiFi_Advanced_Scan_Test/) | Run the expanded Wi-Fi scan and report nearby networks. |
| [WiFi Scan Test](WiFi_Scan_Test/) | Scan for nearby Wi-Fi networks and report them to serial. |

### Display and storage

| Example or folder | What it provides |
| --- | --- |
| [MicroSD Test](MicroSD_Test/) | Exercise microSD file operations. Use a test card for write tests. |
| [OLED Test](OLED_Test/) | Exercise the OLED display and verify the output shown. |
| [Panel Test](Panel_Test/) | Check the display panel and its controls. |
| [SD ReadWrite Test](SD_ReadWrite_Test/) | Exercise microSD file operations. Use a test card for write tests. |

### Files in this folder

- [Input States.txt](Input%20States.txt)

[All code examples](../)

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
