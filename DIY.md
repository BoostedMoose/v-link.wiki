The V-Link app is entirely open-source under the GPL-3.0 license and can be customized, shared, and non-commercially distributed. All you need is a Raspberry Pi. However, you cannot simply connect 12V, CAN, and all the other modules to the Raspberry Pi without using an "interface circuit." This is where the HAT comes into play. It contains all the necessary circuitry to make this system almost plug-and-play.

This project aims to be as approachable as possible, so in this section, you will find the information needed to build the circuit from scratch. Be advised, though, it's not the easiest task and requires tools for building and potentially debugging it. This guide will not teach you how to solder or wire components but will provide a general overview of the setup to get it working with the app. You can avoid all the hassle by using the HAT, but if you're feeling adventurous, keep reading!

### Disclaimer:

If you decide to go this route, please don't ask for troubleshooting in the Discord channels. Only proceed if you know what you're doing. The setup is tedious and involves a certain amount of tinkering, which is exactly why the HAT was created.

# Shopping List
Below you will find a List of items that you will need. Some are mandatory, some are optional, Depending on what you want to get out of it. The HAT includes all components that are listed.

- 1x Raspberry Pi PSU
- 1x 12V to 5V Step Down with USB
- 2x MCP 2515 CAN Bus Module
- 1x MCP 2004 LIN Bus IC
- 1x Logic Level converter 3V3 to 5V
- 1x Analog to Digital converter
- 1x 5V Optocoupler

# Raspberry PSU
The power supply needs to fulfill some critical demands and available solutions are quite bulky.

- Raspi needs to boots when igniton is turned ON
- Raspi needs to gracefully shut off when ignition is turned off
- Little to no power is consumed in the off state so the battery is not drained

Hours were spent on online research until a suitable solution was discovered in [this blog](https://dontpressthat.wordpress.com/2017/10/13/in-car-raspberry-pi-psu-controller/). However, after ordering the PCB and soldering the components it turned out that the circuit was not functioning as expected. Once the ignition was off the Raspberry would immediately turn back on again. You can now find a modified and working schematic in the [main repository](https://github.com/BoostedMoose/v-link/tree/master/resources/psu). The PCB and components need to be sourced and assembled by yourself. As stated in the original article, it is advisable to put a heatsink on the big transistor.

# CAN Implementation
CAN communication with the Raspberry Pi is pretty straightforward. The only thing you will need is an MCP2515 module and to adjust some settings. To connect your Raspberry Pi with the module, you can follow any online resource. At the end of this page, you will find a pinout of the V-Link HAT. For your modules to be recognized by the app, you will need to follow this pinout.

### Note

Make sure that you set up the automatic CAN channel activation on boot!

# LIN Implementation
V-Link currently uses the LIN network of P1 Volvos to recognize the steering wheel buttons for controlling functions in the app. LIN operates with 12V and 5V, so you will need to use a Logic Level converter to step the TX signal down to 3.3V. Follow the datasheet of the MCP2004 to wire it up, and connect the downshifted TX signal from the IC to the designated GPIO pin for V-Link.

# ADC Implementation
If you want to use third-party sensors, you can connect an Analog-to-Digital Converter (ADC) to the Raspberry Pi. In the case of V-Link, we are using the I2C interface on GPIO 2 and GPIO 3.

# RTI Implementation
Opening and closing the RTI is quite simple. You need to connect the serial line from the RTI through the optocoupler and the logic level shifter to GPIO 4 of the Raspberry Pi. Using an optocoupler is crucial to isolate the two circuits and ensure signal integrity.

# Pinout
Here is the GPIO pinout of the V-Link HAT. Use the same pinout to setup the DIY circuit to ensure that the app will work.

![HAT SCHEMATIC](images/layout.png?raw=true "HAT Schematic")