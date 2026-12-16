# Oxygen Shark PCB Documenation
16 channel RS232 Raspberry Pi 'Hat'
with 24v power input support and
switched 24v & 5v power outputs.
Designed as part of the SMORES project for ocean oxygen gradient monitoring.

Note: RS232 Hardware flow control is NOT supported!

## Features:
- Optional 6-24v power input with the following hardware changes:
    - Solder the DC-DC module https://www.dfrobot.com/product-2907.html to the rear of the board
    - Short the two solder jumpers labeled "PWR" "JMPR" on the front of the board
- Optional switched high voltage (Supply up to 24V), high load (3A) output with the following hardware changes:
    - Solder a suitable 3 pin mosfet such as the IRLB8748PBF oriented with the tab as printed on the markings or according to the printed Gate, Drain, and source.
    - Remove the 0Ohm resistor R3 on the front to enable control via Raspberry Pi physical pin 35 ([Pinout](https://pinout.xyz))

- Optional combined switched 5v output to all 16 "5V_OUT" connectors
    - Remove the 0Ohm resistor R1 on the front to enable control via Raspberry Pi physical pin 37 ([Pinout](https://pinout.xyz)).

- Optional semi-parallel serial mode for communicating up to 4 RS232 devices in parallel on supported Raspberry Pi's (4b and newer)
    - Enable UARTS 0, 2, 3, 4 in the Raspberry Pi's boot config:
    in /boot/firmware/config.txt add the following and reboot.
     ```
     dtoverlay=uart0        # without flow control pins
     dtoverlay=uart2        # without flow control pins
     dtoverlay=uart3        # without flow control pins
     dtoverlay=uart4        # without flow control pins
     ```



## PCB Change Log
V1
 - Initial version
