This page should give an overview of the capabilities of the HAT so you can use it to it's full potential.

# Features

The V-Link HAT was developed out of necessity because similar products were not available or simply lacking features. Onboard are all functions that are relevant to communicate with your car.

- **Smart Ignition Logic** for safe shutdown which draws virtually no current in the OFF state
- **Dual CAN Interface** for High- and Low-Speed CAN
- **LIN Bus Interface**, usually used for comfort ECUs
- **ADC Interface** to connect analog sensors
- **Serial Interface** to communicate with serial devices like the Volvo RTI display

# Setup

Connecting V-Link to the car is straight forward. The terminals provide all connections you need to make. The connector is of the type **Molex MiniFit Jr**.

## Overview

Here you can see how the setup would be implemented into a Volvo P1 (C30 / S40 / V50).

![INSTALLATION](images/installation.png?raw=true "Installation")  

## Pinout

Below you can see the pinout.

![HAT SCHEMATIC](images/layout.png?raw=true "HAT Schematic")

## Connections

In the case of P1 Volvos you can connect the HAT to the CEM pins for power and CAN.

![EWD SCHEMATIC](resources/schematics/cem.png?raw=true "EWD Schematic")
(Borrowed from the original Volvo Electronic Wiring Diagrams)


The connections below are the bare minimum for the app to function properly:

```
| Connection  | CEM Connector | Pin | HAT     |
| ----------- | ------------- | --- | ------- |
| CAN-H HS    | B             | 11  | CAN 1 H |
| CAN-L HS    | B             | 12  | CAN 1 L |
| GND         | A             | 28  | GND     |
| IGN         | A             | 17  | IGN     |
| 12V         | E             | 21  | VBAT    |
```

### Note for Raspberry Pi 3 users:

The Raspberry Pi 3 comes with only two UART ports. In order to use the RTI functionality you will need to place a jumper between GPIO4 and GPIO14 and short them together. Your GPIO pins won't be damaged through this and the signal arrives at the terminal of the HAT.

# Overlays

The HAT requires the custom Devicetree Overlays which are located [here](https://github.com/BoostedMoose/v-link/tree/master/resources/dtoverlays). When using the installer, these files will be downloaded automatically. If setting up everything manually, copy them over to this location:

`/boot/firmware/overlays`