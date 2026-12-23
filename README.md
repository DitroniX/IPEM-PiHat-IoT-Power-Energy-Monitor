# IPEM PiHat and IPEM PiHat Lite | ATM90E36 IoT Mains Power Energy Monitors

<!-- ditronix-project-overview -->
IPEM PiHat and PiHat Lite add mains power and energy monitoring to a Raspberry Pi or another compatible external controller.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/ipem-pihat/) · [Switch settings](https://docs.ditronix.net/projects/ipem-pihat/DIP-Switch-Configuration) · [FAQ](https://docs.ditronix.net/projects/ipem-pihat/FAQ) · [Board devices](https://docs.ditronix.net/projects/ipem-pihat/Board-Devices-and-Functions) · [Board updates](https://docs.ditronix.net/projects/ipem-pihat/Updates) · [Discussions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Host | Uses an external controller rather than an onboard ESP32 application MCU. |
| Metering | ATM90E36 measurements for voltage, current, power and energy. |
| Inputs | AC voltage references and CT or Rogowski current sensing. |
| Variants | PiHat and PiHat Lite have different fitted peripherals; check the matching schematic. |
| Integration | Host-side examples, pinouts and setup guidance. |
<!-- /ditronix-project-at-a-glance -->

## Reference documents

- [ATM90E36A register reference](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-Registers)

[CT Clamps](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values)

**Supporting STEM Electronic Internet of Things & Home Automation Technology for Smart Energy Monitoring**



## Welcome to IPEM PiHat

The **IPEM PiHat** and **IPEM PiHat Lite,** are Mains AC Power Energy Monitor boards, which are designed to be used alongside Raspberry Pi, and similar single board computers.

![IPEM PiHat](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Images/IPEM%20PiHat%20-%20Overview.png)

![IPEM PiHat board](Images/IPEM%20PiHat.png)

### What is a Power Energy Monitor?

A power energy monitor is a device that safely samples the [AC Voltage, and Current flow](https://docs.ditronix.net/projects/ipem-plus/What-is-a-Power-Energy-Monitor.html), from one, or more, electrical phases, and from this, derives a range of accurate mains power measurements which can then be used for smart metering, or energy monitoring purposes.

These individual measurements can then be extrapolated into a range of useful real-time data such as total RMS Power, Active, Re-Active Power, Harmonic Power, Power Factor, Phase Angles, Frequency, etc.

This real-time data can then be sent via Wi-Fi or Ethernet, through to IoT Home and Industrial Energy Monitoring systems like [Home Assistant](https://www.home-assistant.io/docs/energy/).

## Variants

Two variants of IPEM PiHat are available.

 - IPEM PiHat 
	 - Full board with ATM90E36, DS3231SN RTC, Relays, 
 - IPEM PiHat Lite
	 - ATM90E36, Stackable

[Full Comparison Table.](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Comparison-Table)

The **IPEM PiHat** and **IPEM PiHat Lite** provide ATM90E36-based mains power and energy monitoring for Raspberry Pi and other compatible controllers. See the [comparison table](https://docs.ditronix.net/projects/ipem-pihat/Comparison-Table) for the differences between the two variants.
IPEM PiHat 

#### IPEM Plus

The **IPEM PiHat** also has a new big brother called [IPEM Plus](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor).  This is an ESP32-C5 and LoRa based IoT Mains Power Energy Monitor, for Standalone or Integrated Remote Projects.

## Board Views


![IPEM PiHat (April 2026)](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Images/IPEM%20PiHat%20(April%202026).png)

![IPEM PiHat ](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Images/IPEM%20PiHat%20Top.jpg)

IPEM PiHat Lite

![IPEM PiHat Lite](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Images/IPEM%20PiHat%20Lite%20Top.jpg)

## ATM90E36 Mains Energy Metering and Monitoring 

### What is the ATM90E36 device?

The heart of the IPEM boards is the Microchip  ATM90E36. These are high-performance and accurate AC mains energy metering devices for:

-   Single phase
-   Two phase
-   Dual phase
-   Split phase
-   Three-phase four-wire (3P4W, Y0)
-   Three-phase three-wire (3P3W, Y or Δ), systems.

The ATM90 device is used in a range of premises and applications including:

-   Smart Meters
-   EV Charging
-   Homes
-   Education
-   Offices
-   Commercial
-   Factories6
-   Farms
-   Greenhouses
-   Factories
-   Industry
-   Solar Farms
-   Wind Farms
-   Off Grid Systems

The IPEM PiHat core is the [ATM90E36A](https://www.microchip.com/en-us/product/atm90e36a) which is used around the world in power monitoring instruments that also need to measure voltage, current, THD, DFT and mean power.

The IPEM boards requires little, to no, calibration and is easy to setup. You can use the ATM90E32 code for the standard functionality, with updated register values.

As the IPEM boards only safely sample the AC via a low voltage transformer, you are able to monitor varying AC (RMS) voltage mains around the World, such as:

-   USA and Canada which typically is 120 V or 230 V @ 60 Hz
    -   With ranges around 114 V to 126 V
-   Europe and UK which typically is 230 V @ 50 Hz
    -   With ranges around 216 V to 253 V
-   Japan which typically is 100 V @ 50 Hz or 60 Hz
    -   Eastern Japan is 50 Hz, and western Japan is 60 Hz
-   Should you wish to know more, see this [Wiki](https://en.wikipedia.org/wiki/Mains_electricity_by_country)

-------------------------------------------------------------------

**Board Addressing**
   
The IPEM PiHat boards uses SPI as a means of data communication, with an I2C expander to provide individual GPIO functionality to each ATM90E36.

Following design thoughts prior to finalising the production board, the following improvements have been added.

Change from OneWire to using a two wire I2C Expander. This provides 64 individual addresses, so essentially 64 stacked IPEM's (although this is theoretical).

The design improvement is a much more sensible route as you now assign a fixed address to each board using a DIP switch. This also makes it so much easier is field and with software support and configuration.

The unique design will allow up to a max of:

* 1 x IPEM PiHat + 63 x IPEM PiHat Lite's

or

* 64 x IPEM PiHat Lite's
   
 **CT Clamps and Rogowski Current Transformer**
 
The original IPEM design provided for using the  YHDC SCT-013 100A-50mA.

The updated IPEM PiHat and IPEM PiHat Lite production design, now allows for either use of CT Clamps, and/or Rogowski Current Transformers.  This allows for a wider spectrum of current ranges and cable sizes to be monitored.

 - CT Clamps are the main stream safe and easy method to monitor currents from the mains tails or consumer unit circuits.
   
 - Rogowski Current Transformers are typically for very high currents, or specialised current monitoring.

IPEM Raspberry Pi PiHat ATM90E36 Energy Monitor 

![IPEM PiHat - Beta Preview](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Images/DitroniX.net%20Raspberry%20Pi%205%20-IPEM%20Power%20Energy%20Monitor%20-%20Side%20View.jpg)
IPEM Raspberry Pi PiHat ATM90E36 Energy Monitor 

The IPEM Raspberry Pi PiHat ATM90E36 IoT Power Energy Monitor SDK contains all of the IPEM (ESP32) functionality and includes the ATM90E36.  It then adds the ADC and DAC functionality of IPEC and IPEX (ESP32) boards.

The ATM90E36 contains all of the ATM90E32 functions plus additional functionality.

![IPEM PiHat - Beta Overview](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Images/DitroniX.net%20IPEM%20Raspberry%20Pi%20PiHat%20Power%20Energy%20Monitor%20Board%20SDK%20Interfaces.jpg)

**Overview**
![IPEM PiHat - Beta Overview](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Images/DitroniX.net%20IPEM%20Raspberry%20Pi%20PiHat%20Power%20Energy%20Monitor%20Board%20SDK%20Overview.png)

**Example Stack-up**
![PiHats Stacked](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Images/Stacking%20Headers%20with%20Standoff%20Fixings.jpg)


[3D Files](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/tree/main/Documents/Mechanical/Enclosure)

Example Stacked Render
![Example IPEM PiHat Enclosure Render](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Documents/Mechanical/Enclosure/IPEM_PiHat_Assembly_Fan_Ope%2BEnd_screws_Hexnuts%20v30.png)

**Mains Monitoring Options**

All my boards are designed to be safe and easy to use - with NO live parts or dangerous exposed voltages.

Both the **IPEM PiHat** and **IPEM PiHat Lite** are capable of monitoring a number of variations in energy monitoring systems.

 - Single phase (Home, Office etc.) 
 - Multiple Single Phases.  (Different circuits or home/office rings, Inverters etc.) 
 - Dual Phase (2 x Live -Typically for USA.  i.e. 2 x 110V) 
 - Three Phase Star (3 x Live and 1 x Neutral) 
 - Three Phase Delta (3 x Live)

## Top Level Features:

IPEM PiHat is available in two variants:

* IPEM PiHat
* IPEM PiHat Lite

A comparison table is available [Comparison Table](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Comparison-Table)

-   **Compact**  and  **Flexible Design**  SDK Board
    -   All connections are  **low voltage**, for  **safe operation**
    -   **Easy to interface**
    -   Designed to fit on a Raspberry Pi
    -   Designed to easily Interface other MCUs
-    **ATM90E36**  Energy Monitor
        - Measures Currents
            -   Single phase
            -   Two phase
            -   Dual phase
            -   Split phase
            -   Three-phase four-wire (3P4W, Y0)
            -   Three-phase three-wire (3P3W, Y or Δ), systems.
        - 3 x Phases Line CT Clamp Input
            -   Example YHDC SCT013000
        - 1 x Phase Neutral CT Clamp
            -   Example YHDC SCT013000
            -   Only Required for Three-phase four-wire (3P4W)
        - 3 x Voltage Inputs (AC RMS)
            - Single Phases use same AC Input on all three
            - Three Phase use separate AC Input on each
        - DMA Mode (Logging via SPI)
            - Power Modes Settings
            - Auto DMA selection option via GPIO
            - SPI Interface
-   **PCA9671**  GPIO Expander
    -   I2C GPIO Expander
    -   Up to 64 Addresses
    -   Allows Stacking of IPEM PiHat Lite
    -   Controls the ATM90E36 /CS and GPIO
    -   I2C Interface
-   **DS3231**  RTC
    -   Accurate Real Time Clock
    -   Battery Back Up Option
    -   I2C Interface
-   **24C64**  EEPROM
    -   Parameter Settings
    -   Logging
    -   I2C Interface
 - **MCP4728** DAC
	 - 12bit I2C DAC
	 - Four Independent Buffered Output Channels
	 - Configured for Default DAC Out, or Modulated (Example MPPT)
		 - Configurable Solder Pads
	 - On-Board DAC EEPROM (For DAC Codes and Addressing)
	 - Can be configured to drive DAC based on CT Clamp Current / Power
    -   I2C Interface
 - **ADS1115** ADC
	 - 16bit I2C DAC 
	 - Independent Analogue Inputs
		 - 4 x Single Ended
		 - 2 x Differential Pairs
    -   I2C Interface
-   **OLED I2C**
    -   I2C Interface
    -   OLED I2C Connector
        -   Configurable Power Pins
-   **AC Low Voltage**  Input (for Safety)
    -   Power safely derived from a SELV / Wall AC/AC Power Supply
        -   8 to 12V AC RMS
        -   Examples GreenBrook DAT01A or TLC TC TR7
-   **TMP102** Temperature 
    -   Digital Ambient Temperature Monitor
    -   I2C Interface
-   **Isolated Outputs**
    -   Two Relays for Isolated NC or NO outputs
    -   Max 2A 30V DC
    -   Interfaces to GPIO Expander
-   **Programmable Button** User  
    -   User General Use
    -   Interfaces to GPIO Expander
-   **Solder Pads** User  
    -   User Configuration General Use
    -   2 x Solder Pads
    -   Interfaces to GPIO Expander
-   **RGB Status LED** User  
    -   User Configurable
    -   Interfaces to GPIO Expander
-   **Power LED**
    -   On 3V3
-   **ATM CT LEDs**
    -   CF1 - Active
    -   CF2 - ReActive
    -   CF3 - Fundamental
    -   CF4 - Harmonic
-   **IPEM PiHat Power**
    -   Designed to take 5V power from Raspberry Pi Header
    -   Internal 5V to 3V3 LDO Power Supply
-   **IPEM PiHat Lite Power**
    -   Designed to take 5V power from Raspberry Pi Header
    -   Internal 5V to 3V3 LDO Power Supply
    -   Can be powered via Type C UCB
	    - This also feeds 5V to Pi Header (Raspberry Pi), and other stacked PiHat boards.
-   **PCB** designed the same size as a Raspberry Pi.
    -   Also allows for the optional OLED display to be included, or not.
    -   Size**  85 mm x 55 mm
------------

**In The Box - [Ship Kit](https://docs.ditronix.net/projects/ipem-pihat/IPEM-PiHat-Ship-Kit.html)**

In the Box for IPEM PiHat

 - 1 x IPEM PiHat 	
	 - SMD (Surface Mounted Components) Populated / Tested.
	 - 1 x Terminal Blocks (4 Pin Not Soldered) 
	 - 1 x 40 Pin 2x20 Header (Not Soldered) 
	 - 4 x Sets of M2.5 x 18 Pillar, Pan Heads and Nuts 
	 - 2 x 6 pin JST Pigtail (Open Ended for ADC/DAC) 
	 - 1 x Strip of straight pin header (Not Soldered) 
	 - 1 x 4 pin header socket (Not Soldered) 
	 - 1 x Complimentary screwdriver

In the Box for IPEM PiHat Lite

 - 1 x IPEM PiHat Lite	
	 - SMD (Surface Mounted Components) Populated / Tested.
	 - 1 x Terminal Blocks (4 Pin Not Soldered) 
	 - 1 x 40 Pin 2x20 Header (Not Soldered) 
	 - 4 x Sets of M2.5 x 15 Pillar, Pan Heads and Nuts 
	 - 1 x Strip of straight pin header (Not Soldered) 
	 - 1 x 4 pin header socket (Not Soldered) 
	 - 1 x Complimentary screwdriver

Example Ship Kit

![IPEM PiHat Lite	](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Images/IPEM%20PiHat%20Lite%20Ship%20Kit.jpg)

## Current Clamps

You will need to provide a CT Current Clamp. Ideally a YHDC SCT-013-000.  

A Rogowski Current Transformer may be used for very high currents or specialist measurements.

## Code

All test code is OPEN SOURCE and although is is not intended for real world use, it may be freely used, or modified as needed. It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

## **Purchase**

Shop for IPEM PiHat and PiHat Lite boards directly from DitroniX. See the ship kit details above for what comes with the board, and check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

## Updates:

 - 26-05-03 - More IPEM PiHat Lite boards in production.  Estimated later this month.
 - 26-04-22 - Boards back in Stock.  IPEM PiHat for Single Phase, [two jumpers have been included](https://docs.ditronix.net/projects/ipem-pihat/Single-Phase-Configuration.html) in the April 2026 release of the board.
 - 26-04-01 - IPEM PiHat Updated to include Jumpers for Single Phase. New production run in progress.  Stock due mid April.
 - 25-06-15 - [FLiX PiHat](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware) Development Code Firmware Beta released
 - 25-04-24 - 3D Render and STL files released to build a stackable enclosure. [ThingiVerse](https://www.thingiverse.com/thing:7019134)
 - 25-04-15 - 3D Render and STL files released to build a stackable enclosure.  [3D Files](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/tree/main/Documents/Mechanical/Enclosure)
 - 25-04-14 - Kickstarter fulfillment complete. Both version of the boards are now available for purcase on eBay.
 - 25-04-08 - Boards Tested and pleased to share, that they are now being shipped to all Kickstarter backers.  Many thanks to all the support on this project.
 - 25-04-02 - Production boards (Both Variants), in Production QA.  Delivery to me by early next week.  Final Check on Production boards upon arrival and then shipping to KickStarter Backers! Then added to eBay. Excellent.
 - 25-03-26 - Preproduction testing complete and Production boards (Both Variants), ordered.
 - 25-03-21 - Excellent news in that testing is almost complete.  This is a range of comprehensive testing of the both boards, various electrical testing and safety compliance.  Taken a few days longer than planned but all is good.  Production still planned for this month.
 - 25-03-14 - Testing the Preproduction boards. See this [YouTube Update](https://www.youtube.com/watch?v=YpOppCA2oIU&ab_channel=DitroniX)
 - 25-03-11 - Preproduction boards have arrived and now going through testing, with updates to Wiki on-route.
 - 25-03-05 - Prep6roduction boards being finalised in SMT manufacture.  Once these arrive, they can be fully tested in preparation for the production boards to be ordered.
 - 25-02-28 - All components are now available. Preproduction boards ordered and currently in Data Preparation.
 - 25-02-27 - Final BOM components are expected to arrive today and then the Preproduction boards will be immediately ordered.
 - 25-02-17 - Awaiting full BOM STK following Chinese NY Holiday.
   Preproduction boards can then be ordered/tested.
 - 25-02-14 - Preproduction IPEM PiHat and IPEM PiHat Lite boards are
   being ordered.
 - 25-02-05 - Example 3D renders of pre-production boards. Comparison
   Chart. 
 - 25-02-02 - Work now continues in supporting documentation, Wiki and
   software examples code.
 - 25-01-23 - Pre-production schematics have been finalised and the
   boards routed.
 - 25-01-17 - Collated feedback. Finalise Pre-production design of both IPEM
   PiHat and IPEM PiHat Lite.

As we steam ahead to production, just wanted to share some photos of the final pre-production version of the two great looking boards.

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/discussions) for questions and feedback |
| [Datasheets and information](Documents/) for hardware documentation | [Issues](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/issues) for bug reports and fixes |
| [Certification](Documents/Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://docs.ditronix.net/projects/ipem-pihat/) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

[DitroniX Home Assistant and ESPHome documentation](https://docs.ditronix.net/projects/home-assistant/)

## Repository folders

- [Code](Code/) — firmware and examples.
- [Documents](Documents/) — schematic PDFs, datasheets, guides, diagrams, certification and enclosure models.
- [Images](Images/) — product photographs, branding and retained image sources.

The Wiki and documentation website use these main-repository files.

<p align="center">DitroniX Ltd · <a href="https://ditronix.net">ditronix.net</a></p>
