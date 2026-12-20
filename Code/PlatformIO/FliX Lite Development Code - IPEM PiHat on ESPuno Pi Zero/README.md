## Project files

<!-- ditronix-project-tree -->
```text
FliX Lite Development Code - IPEM PiHat on ESPuno Pi Zero/
├── include/
│   ├── 24C64_EEPROM.h
│   ├── ADS1115_ADC.h
│   ├── ATM90E36.h
│   ├── DS3231_RTC.h
│   ├── Hardware.h
│   ├── PCA9671_GPIO.h
│   ├── Reboot.h
│   └── TMP102.h
├── src/
│   ├── ATM90E36.cpp
│   ├── Config.h
│   └── main.cpp
├── Configuration Header Examples.md
├── ESPuno Pi Zero - Header.png
├── ESPuno Pi Zero - Pin Mapping Matrix.png
├── Firmware Configuration and Flashing.md
├── IPEM PiHat and IPEM PiHat Lite Mapping.jpg
├── platformio.ini
├── README.md
└── Transformer Info.md
```
<!-- /ditronix-project-tree -->

**PlatformIO environment** · `esp32-c6-devkitm-1` (board `esp32-c6-devkitm-1`). Use this project’s `platformio.ini`. Build with `pio run -e esp32-c6-devkitm-1`, then add `-t upload` to upload.


## Reference documents

- [Board devices and functions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [CT clamps](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps)
- [Rogowski coils](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils)
- [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values)

- [ATM90E36A register reference](https://ditronix.github.io/projects/ipem-s3-ai/ATM90E36A-Registers)

Dave Williams, DitroniX 2019-2026 (ditronix.net)

**Development Code - WORK-IN-PROGRESS - NOT FINALASED!!!**

Initial Draft Release: 15th June 2025
Updated 30th May 2026

### **Purpose of Code**

The purpose of this firmware code is to drive an IPEM PiHat, or IPEM PiHat Lite, Energy Monitoring Board from an ESP based MCU, rather than from a Raspberry Pi.

The code was developed essentially as an internal testing 'tool', which exercises the IPEM PiHat boards during R&D, bring up and testing.

## Test Jig Using ESPuno Pi Zero
![IPEM PiHat - Test Jig using Espuno Pi Zero.](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20-%20Test%20Jig%20using%20Espuno%20Pi%20Zero..jpg)

![IPEM PiHat with ESPUno Pi Zero - Being Tested](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20with%20ESPUno%20Pi%20Zero%20-%20Being%20Tested.jpg)

## Remember to Solder the Pi Header!
![IPEM PiHat - Remember to SOLDER the Pi Header!](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20-%20Remember%20to%20SOLDER%20the%20Pi%20Header!.png)

**Development**

This code was developed and tested on the below hardware:

 - [IPEM PiHat](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor), or [IPEM PiHat Lite](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor)
 - [ESPuno Pi Zero](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V)

### **Top Level Overview**

This firmware is a work-in-progress stripped down and updated version of the original FLiX code that resides in https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware

The purpose of this test code is to cycle through the various main functions of the boards, as part of board bring up testing.

This code has expanded way past it's original IPEM bring-up task and is now quite comprehensive. It can now be, as is, used for both bring-up, final use and publishing.

A number of software switches are used, throughout. The defaults variables and switches are contained in config.h

**Energy Monitoring Board**

The FLiX firmware core driver is for the [Atmel  ATM90E36](https://www.microchip.com/en-us/product/atm90e36a), which is a High Performance and Accurate Mains Energy Monitoring device, as used on the IPEM Series of IoT Power Energy Monitor SDK boards.

Communications to the ATM90E36 is via SPI.   This firmware allows SPI Chip Select via either GPIO from the ESP32-C6, or software control via the GPIO Expander.  The [IPEM PiHat configuration](https://ditronix.github.io/projects/ipem-pihat/DIP-Switch-Configuration.html) being used to control this.

**Modules**

The firmware currently incorporates the following 'modules'

 - Main
	 - Hardware
 - [Devices](https://ditronix.github.io/projects/ipem-pihat/Devices.html)
	 - ATM90E36 (Energy Monitoring)
	 - [PCA9671](https://ditronix.github.io/projects/ipem-pihat/GPIO-Configuration-%E2%80%90-IPEM-PiHat.html) (I2C GPIO Expander)
	 - OLED (Driver for SSD1306 I2C Display - Default 0.96")
	 - TMP102 (I2C Temperature Sensor)
	 - DS3231 (I2C RTC)
	 - ADS1115 (I2C ADC)
	 - 24C64 (EEPROM)
 - Publishing
	 - Wi-Fi
		 - MQTT
		 - Domoticz

### **Compiling and Flashing**
This code has been developed within the Microsoft VS Code and [Platform IO](https://ditronix.github.io/projects/espuno-pi-zero/PlatformIO-Configuration.html) environment IDE.

**Files**

The *platformio.ini* contains the configuration for the ESP32-C6 based ESPuno Pi Zero board, along with the prerequisite third party library dependencies.

The *config.h* contains the main user variables, software switches and configuration parameters

**Logging**
A comprehensive serial log output is included in the firmware.  Examples are included in the root of the code folder.


  ### **Configuration**

This version of firmware code has the setups for bring-up testing of the board:  

- AUTO Configuration of IPEM PiHat ATM90E36 variant:
	- IPEM PiHat
	- IPEM PiHat Lite
- Connected to an ESPuno Pi Zero ESP32-C6 MCU

- DIP Switches configured as per [Defaults](https://ditronix.github.io/projects/ipem-pihat/DIP-Switch-Configuration.html#dip-switch-defaults-for-local)

- Multi-Voltage Input (ATM_SINGLEVOLTAGE true)

- Split-Phase USA - Disabled (ATM_SPLITPHASE false)

- Display of Board Configuration (EnableDisplayBoardConfiguration true)

- Loop Refreshing Terminal Output (EnableBasicLoop false) - Display Info ONCE uppon Reset.

- Value Outputs are filtered through a Software Noise Filter / Comparator / Squelch (EnableNoiseFilterSquelch true)

- OLED 0.96" Display SSD1306 128x32. (EnableOLEDLoop true)

- Board Location and Firmware Version to OLED and Serial Monitor

- Wi-Fi (DisableWiFi false) Requires SSID/PWD to auto enable

- MQTT Publishing - Disabled (EnableMQTT false)

- Domoticz Publishing - Disabled (EnableDomoticz false)

- IP Address Defaults to DHCP. Static IP Address Configuration in WiFi-OTA.h

### **Calibration**

This version of firmware has been designed to reduce to a minimum calibration of the ATM90E36.

**[Mains Sense Input](https://ditronix.github.io/projects/ipem-pihat/AC-Mains-Voltage-Sense-Input.html)**

A 50Hz or 60Hz sense signal is required in order to synchronise with the signals from the CT Clamps.  This signal is fed into the IPEM boards via a low voltage AC signal (8 to 12V AC RMS), which is typically provided, for safety reasons, via SELV mains transformer.

Most users use a Bell Transformer, such as a GreenBrook DAT01A. or TLC TC TR7. You could use a 'wall wart' type power supply but this MUST be an AC _transformer _type and NOT a switched mode.

Voltages default calculation settings are based on Single/Three Phase Voltage Inputs from a Greenbrook DAT01A (TC TR7) Transformer, set to 12V AC.

**[Current Clamps](https://ditronix.github.io/projects/ipem-pihat/Current-Clamps.html)**

Current measurements are taken from sensors called Current Clamps.  These can be either Current Transformer (CT), Clamps, and/or Rogowski Current Transformers.

- Current Clamp default example settings are based on SCT-013-000 100A/50mA.

- Current Clamps CT1, CT2 and CT3 are connected to the ATM90E36. Calibration requirements should be minimal and board ready to use.

- AC Voltage Inputs V1, V2 and V3 are connected to the ATM90E36. Calibration requirements should be minimal and board ready to use.

- Current Clamp CT4 is only needed when measuring Three-phase four-wire (3P4W, Y0), installations.
  

**WiFi and OTA Updates**

- Setup WiFi

- Configure Multi-WiFi SSID/PWD

- Setup Optional Static IP address and Gateway (DHCP or Static)

- Setup Preferred Hostname

- Setup Serial Device over IP (Used for OTA)

- Display WiFI Signal Meter

**MQTT**

- Setup connection to MQTT Broker / Home Automation

- Configure Required Values to Publish to MQTT Broker
  

**DOMOTICZ**

- Setup connection to Domoticz Home Automation

- Configure Required Values to Publish to Domoticz Hardware Device Indexes

- When Publishing to Domoticz - Mute Detailed Output to Serial (Loop)

  


  

Enjoy! Dave Williams, DitroniX.net

  

**Remember!**

  

- Set the BOARD to ESP32, 'WEMOS D1 MINI ESP32' DEV Module (or similar).

- You may set the BAUD rate to 921600 to speed up flashing.

- The SDK board does NOT need external power to flash. It will take Power from the USB 5V.

- You can safely connect both USB Power and PSU AC In, at the sme time (Makes development much easier).

  

**Other Notes**

  

In the default state, upon first power up and during reset, the Green LED may be partially lit. Once programmed and the GPIO defined, the Green LED will go off after power up.

  

This test code is OPEN SOURCE and formatted for easier viewing. Although is is not intended for real world use, it may be freely used, or modified as needed.

  

It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

  

**Wiki and Code Examples**

  

Further information, details and code examples can be found on our wiki pages on github.com/DitroniX

  

- https://github.com/DitroniX
- https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor
- https://ditronix.github.io/projects/ipem-pihat/
- https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V
- https://ditronix.github.io/projects/espuno-pi-zero/
- https://ditronix.github.io/projects/pgez/

 
### **Acknowledgements**


Base 90E32/36 register formulation is based on the original excellent ground work from Tisham Dhar, whatnick \| ATM90E36 Energy Monitor Core. This then being adapted over time where needed.
 

FLiX main VSCode / Platform IO base, E36 Registers/Code Merged, Adapted, Updated, Software Logic/Routines, Bring Up Firmware, Comprehensive Functions and Wi-Fi integration such as OTA, Domoticz Integration etc. by Date Williams
