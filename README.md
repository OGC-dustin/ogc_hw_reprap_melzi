# OGC.Engineering
### ogc_hw_reprap_melzi - RepRap Melzi 3D Printer Controller
developer contact - dustin ( at ) ogc.engineering
---
## Features
* 4x Stepper Motor Drivers ( A4982 )
* 3x Digital Inputs for end stop detection
* 2x Analog inputs for temperature sensing
* 3x Power Drivers ( Fan, Hot Bed, Hot End )
* Expansion Header
	- Uart
	- I2C
	- 4x Analog Pins ( one of which has a debug LED attached to it )
* SD Card ( SPI Interface )

## Hardware
* Original 3D Printer Reference
    - https://reprap.org/wiki/RepRapPro_Huxley
* ATMEGA1284P 8-bit megaAVR Microcontroller
    - https://www.microchip.com/en-us/product/atmega1284p
* A4982 DMOS Microstepping Driver with Integrated Translator and Automatic Current Decay
	- https://www.allegromicro.com/en/products/motor-drivers/brush-dc-motor-drivers/a4982
* Pin Resources/Assignments
```
* AtMega1284P
[ 01 ] PB5/PCINT13/ICP3/MOSI - MOSI ( SD Card Communication )
[ 02 ] PB6/PCINT14/OC3A/MISO - MISO ( SD Card Communication )
[ 03 ] PB7/PCINT15/OC3B/SCK  - SCLK ( SD Card Communication )
[ 04 ] !RESET                - External pullup with Button to ground and programming header access
[ 05 ] VCC
[ 06 ] GND
[ 07 ] XTAL1 - 16MHz
[ 08 ] XTAL2 - 16MHz
[ 09 ] PD0/PCINT24/RXD0/T3   - AIFO ( USB Serial Conversion - Attach to PC )
[ 10 ] PD1/PCINT25/TXD0      - AOFI ( USB Serial Conversion - Attach to PC )
[ 11 ] PD2/PCINT26/RXD1/INT0 - EXT-RX1 ( JP16 PIN 7 ) ( Expansion Serial Communication )
[ 12 ] PD3/PCINT27/TXD1/INT1 - EXT-TX1 ( JP16 PIN 5 ) ( Expansion Serial Communication )
[ 13 ] PD4/PCINT28/XCK1/OC1B - Digital Output, !HOTBED
[ 14 ] PD5/PCINT29/OC1A      - Digital Output, !HOTEND
[ 15 ] PD6/PCINT30/OC2B/ICP  - Digital Output, !XYEENABLE
[ 16 ] PD7/PCINT31/OC2A      - Digital Output, X-STEP
[ 17 ] VCC
[ 18 ] GND
[ 19 ] PC0/PCINT16/SCL       - EXT-SCL ( JP16 PIN 3 ) ( Expansion I2C Communication )
[ 20 ] PC1/PCINT17/SDA       - EXT-SDA ( JP16 PIN 1 ) ( Expansion I2C Communication )
[ 21 ] PC2/PCINT18/TCK       - Digital Input, X-STOP ( Pullup Resistor and Debounce Capacitor )
[ 22 ] PC3/PCINT19/TMS       - Digital Input, Y-STOP ( Pullup Resistor and Debounce Capacitor )
[ 23 ] PC4/TDO/PCINT20       - Digital Input, Z-STOP ( Pullup Resistor and Debounce Capacitor )
[ 24 ] PC5/TDI/PCINT21       - Digital Output, X-DIR
[ 25 ] PC6/TOSC1/PCINT22     - Digital Output, Y-STEP
[ 26 ] PC7/TOSC2/PCINT23     - Digital Output, Y-DIR
[ 27 ] AVCC
[ 28 ] GND
[ 29 ] AREF
[ 30 ] PA7/ADC7/PCINT7       - Analog Input, FNDTEMP Temperature ( Stronger pullup than stops with same debounce cap )
[ 31 ] PA6/ADC6/PCINT6       - Analog Input, BEDTEMP Temperature ( Stronger pullup than stops with same debounce cap )
[ 32 ] PA5/ADC5/PCINT5       - Digital Output, !ZENABLE
[ 33 ] PA4/ADC4/PCINT4       - EXT-A4 ( JP16 PIN 8 ) ( Debug LED ) ( Analog Input )
[ 34 ] PA3/ADC3/PCINT3       - EXT-A3 ( JP16 PIN 6 ) ( Analog Input )
[ 35 ] PA2/ADC2/PCINT2       - EXT-A2 ( JP16 PIN 4 ) ( Analog Input )
[ 36 ] PA1/ADC1/PCINT1       - EXT-A1 ( JP16 PIN 2 ) ( Analog Input )
[ 37 ] PA0/ADC0/PCINT0       - Digital Output, SD-SS ( SD Card Chip Select )
[ 38 ] VCC
[ 39 ] GND
[ 40 ] PB0/XCK0/T0/PCINT8    - Digital Output, E-DIR
[ 41 ] PB1/T1/CLKO/PCINT9    - Digital Output, E-STEP
[ 42 ] PB2/AIN0/INT2/PCINT10 - Digital Output, Z-DIR
[ 43 ] PB3/AIN1/OC0A/PCINT11 - Digital Output, Z-STEP
[ 44 ] PB4/SS/OC0B/PCINT12   - Digital Output, !FAN

* JP16 ( Expansion Pins )
[ 01 ] EXT-SDA
[ 02 ] EXT-A1
[ 03 ] EXT-SCL
[ 04 ] EXT-A2
[ 05 ] EXT-TX1
[ 06 ] EXT-A3
[ 07 ] EXT-RX1
[ 08 ] EXT-A4
[ 09 ] VCC
[ 10 ] GND

* JP17 ( Programming via Arduin as ISP )
[ 01 ] MISO
[ 02 ] VCC ( 5V )
[ 03 ] SCLK
[ 04 ] MOSI
[ 05 ] !RESET
[ 06 ] GND
```
