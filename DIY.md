The V-Link app is entirely open-source under the GPL-3.0 license and can be customized, shared and non-commercially distributed. The onyl thing you need is a Raspberry Pi. However, you cannot simply connect 12V, CAN and all the other modules to the Raspberry without using an "interface circuit". This is where the HAT comes into play. It contains all the necessary circuitry to make this system almost plug and play.

This project should be as approachable as possible so in this section you will find the necessary information to build the circuit from scratch. Be advised though, it's not the easiest thing and involves tools for building and eventually debugging it. This guid will not tell you how to solder or wire components but rather give you a general overview of the setup to get it to work with the app. You can avoid all the hassle by using the HAT but if you feel adventurous, keep reading!

### Disclaimer:

If you decide to go this way, please don't ask for troubleshooting in the Discord Channels. Only go this route if you know what you are doing. The setup is tedious and involves a certain amount of tinkering and this is the exact reason the HAT was created.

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

Hours were sunken into online research until a suitable solution was discovered in [this blog](https://dontpressthat.wordpress.com/2017/10/13/in-car-raspberry-pi-psu-controller/). However, after ordering the PCB and soldering the components it turned out that the circuit was not functioning as expected. Once the ignition was off the Raspberry would immediately turn back on again. You can now find a modified and working schematic in the [main repository](https://github.com/BoostedMoose/v-link/tree/master/resources/psu). The PCB and components need to be sourced and assembled by yourself. As stated in the original article, it is advisable to put a heatsink on the big transistor.

# CAN Implementation
CAN communication with the Raspberry Pi is pretty straightforward. The only thing you will need for this is a MCP2515 module and adjust some settings. To connect your Raspi with the module you can follow any online resource. At the end of this page you will find a pinout of the V-Link HAT. In order for your modules to be recognized by the app, you will need to stick to this pinout.

### Note

Make sure that you set up the automatic CAN channel activation on boot!

# LIN Implementation
V-Link currently uses the LIN network of P1 Volvos to recognize the steering wheel buttons to control functions in the app. LIN works with 12 and 5V so you will need to use the Logic Level converter to get the TX signal down to 3V3. Stick to the datasheet of the MCP2004 to wire it up and connect the downshifted TX signal from the IC to the designated GPIO pin for V-Link.

# ADC Implementation
If you want to use 3rd party sensors you can connect a Analog to Digital convert to the Raspberry Pi. In the case of V-Link we are using the I2C interface on GPIO 2 & 3.

# RTI Implementation
To open and close the RTI it's really simple. You need to connect the Serial line from the RTI through the optocoupler and the logic level shiter to GPIO 4 of the Pi. Using an optocoupler is crucial to isolate the two circuits and ensure signal integrity.

# Pinout
Here is the GPIO pinout of the V-Link HAT. Use the same pinout to setup the DIY circuit to ensure that the app will work.

![HAT SCHEMATIC](images/layout.png?raw=true "HAT Schematic")