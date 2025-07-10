# Overview
This page shows how to install V-Link in a Volvo C30 (P1). The steps shown in this guide are specific to this vehicle, but some steps are also applicable for other vehicles. This guide is meant as inspiration, and it doesn't necessarily mean this is the only way to install V-Link.

For this build guide, we will be performing the following:
1. Replace factory RTI screen with an aftermarket one that supports HDMI
2. Removal of factory RTI DVD unit from glovebox
3. Install Raspberry Pi in glovebox
4. Setup LIN steering wheel controls
5. Setup CAN connection for engine data visualization

## Prerequisites / BOM
- Raspberry Pi 3 | 4 | 5 with Raspbian Bookworm (+SD card)
- V-Link HAT
- Carlinkit adapter (CCPM/CCPA)
- Volvo P1 RTI unit (+cutout in dashboard)
- LCD Display
- LCD Driver
- HDMI FFC cable + adapters
- MOST female loop adapter
- Some Wires (<1.5mm2)

If connecting to CAN through the OBD port (which is the easiest method to connect to OBD), it is recommended to also buy a male OBD adapter to which you can solder wires.

If you do not use a V-Link HAT, you will need some additional components:
- Some way to power the Raspberry Pi in the car
- MCP2004 transceiver if you want to use LIN
- 2x MCP2515 transceivers if you want to use CAN
- 5v to 3.3v logic level converters
- ADC (optional)

## 1. Factory screen replacement
First, remove the RTI unit from the car. You can drive around without the RTI plugged in.

With the RTI unit out of the car, remove 2 screws holding the plastic sides in. Then, remove 8 screws to get to the RTI PCB. You can now disconnect the black ribbon cable that goes up to the screen.  

After that, use some plastic spatulas/wedges to open the screen, this allows the top-cover to be removed. Removing the screen and the front facade is easier if you open the screen. Do NOT just pull it open as this will break the fragile gears in the screen opening mechanism.

You can either connect a battery to the 2-pin motor cable, or make the below connections and instructing the RTI unit to open the screen.

- Red: 12V
- Orange: 12V
- Black 2x: Ground
- Grey: Serial 

Then, run this Python script which will open the screen.

```
import serial
import time

ser = serial.Serial('/dev/ttyAMA0', baudrate=2400, timeout=1)

def rti_write(byte):
    ser.write(byte.to_bytes(1, 'big'))
    time.sleep(0.1)

try:
    while True:
        rti_write(0x40) // 0x46 to close
        rti_write(0x20) // 0x2F for max brightness
        rti_write(0x83)

except KeyboardInterrupt:
    print("Exiting...")

finally:
    ser.close()
```

When the screen is open, it's easier to remove the plastic front. Ultimately your RTI unit should look like this:

![RTI_OPEN](images/rti_open.png "RTI open")

Remove the screws which hold the screen in and it should be possible to remove the factory screen. You can then install the new screen.

## 2. Remove factory RTI navigation unit (MMM)

Remove the glove box, disconnect the MMM unit (not shown) and install the orange MOST female loop adapter to the MOST cable as shown. If you remove the MMM unit and do not connect a MOST adapter, your radio will not function anymore.

![NO_GLOVEBOX](images/no_glovebox.png "No glovebox")

While the glovebox is out, it is easy to run all the cables to the RTI unit
- Serial cable to Pin 4 of the RTI unit
- HDMI cable
- 5V for screen

## 3. Install Raspberry Pi

Where you mount the RTI unit exactly is up to you, in this example it's mounted to the side of the glovebox. The back of the glovebox is not installed to make cable routing easier, however you could install the back of the glovebox without issues.

![INSTALLED_PI](images/installed_pi.png "Pi installed")

## 4. Setup LIN steering wheel controls

If you want to have the steering wheel controls control the Raspberry Pi/CarPlay, you can tap into the LIN bus that runs from the SWM (steering wheel module) to the ICM. Remove the ICM and connect/solder a wire to the LIN pin as shown below. On P1 Volvo's, this LIN bus contains all key presses and is easy to configure/tap into. On other cars, the keypresses could be on another bus, like the Low Speed CAN bus for example. 

![LIN_CONNECTION](images/lin_connection.png "Connection to the LIN bus")

Connect this newly soldered wire to the LIN connector on the V-Link HAT.
If you do not use a HAT connect it to a MCP2004 transceiver. You can then connect the transceiver to either an Arduino (see https://github.com/laurynas/volvo) or connect it to the Raspberry Pi through a 5v to 3.3v logic level converter.

## 5. Setup CAN engine data

Setting up CAN engine parameters can be a daunting task, especially if the CAN codes for your vehicle aren't known yet. However, it's not impossible.

If you have VIDA and no DICE/Mongoose cable to connect to the car, use the `Get-ParametersForAllECUs.ps1` script in https://github.com/Tigo2000/Volvo-Vida to get a list of all CAN messages for your vehicle. Make sure to modify the profile in the script to match your car.

If you have VIDA and a Mongoose cable, connect the car to VIDA and click on `Vehicle Communication`. Click on `ECM`, and select a parameter like `Boost Pressure`. In the file `C:\VIDA\System\Log`, the actual CAN message request is shown. This message can be entered in V-Link's can.json and is then used to fetch the boost pressure.

If you use a regular DICE (clone) cable, the actual CAN message request is not shown in the log. Instead, it shows the EcuID and the hex parameter value as described [here](https://github.com/Tigo2000/Volvo-Vida?tab=readme-ov-file#selecting-parameter-on-vehicle-communication-page). With this information, you can still construct an entire CAN message which can then be entered in V-Link's can.json.
  