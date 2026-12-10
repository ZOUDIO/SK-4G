# Smeerkees SK4G

![SK4G PCB](./docs/SK4G-top-v0.1.0.png)

The SK4G is a controller designed for the Smeerkees autonomous sunscreen dispenser. 
<br>It integrates cellular connectivity, GNSS positioning, solar charging, sensor interfaces and protected pump control into a single PCB.

## Microcontroller
The central processor of the system is the Nordic NRF9151.
<br>It controls all in/outputs and provides NB-IOT / LTE-M / GNSS connectivity
<br>Board is designed to handle a combo LTE/GNSS antenna via SMA connectors with a 3V3 bias supply present for GNSS.
<br>The board accepts nano-SIM cards and has 4MB onboard flash for OTA updates.
<br>Programming/debugging can be done done via the SWD/UART header

## Charging
The battery management and charging is handled by a TI BQ25798
<br>The system is designed for use with a 12V 7Ah lead acid battery and a 18V nominal solar panel.
<br>The battery input has undervoltage protection and reverse polarity protection.
<br>Reverse polarity will blow a fuse and require fuse replacement.

## Status indication
The board has LEDs to indicate the status of the following items:
- Charger
- Battery
- Proximity sensor 
- Pump output
- Network

It also has a configurable buzzer, mainly intended as audible feedback to signal an active timelock

## Loadcell interfaces
The board has a HX711 loadcell interface meant for use with a 10kg loadcell for feedback about the remaining sunscreen weight

## Proximity sensor
The board has an input for an external VL53L1X time-of-flight sensor for user hand detection
<br>The sensitivity can be adjusted using the onboard buttons

## Pump output
The board has an output for a 12V 2A nominal pump
<br>It has a 5.5A active current limit with auto latch-off.
<br>Fault feedback and current monitoring is also available.

## Temperature sensor
The board has an onboard temperature sensor for feedback about its operating environment

## Expansion header
A general purpose expansion header is present for possible future upgrades.

# Light sensor
Ambient light can be detected via a lightpipe to detect possibly open dispenser door

# Accelerometer
Detects if dispenser is abnormal position, mainly for vandalism prevention

## Fabrication details
Export package can be generated using outjob.
<br>Board is 4 layer, designed for standard 4-layer JLC stackup (JLC04161H-7628)
<br>RF traces are 50R single-ended, coplanar, 0.3mm wide, 0.2mm clearance
<br>Vias need to be plugged and capped
<br>Plating is ENIG



