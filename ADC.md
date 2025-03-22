Besides using CAN or LIN, V-Link is capable of showing analog data from 3rd party sensors.

## Introduction
Using an ADC interface with V-Link is straightforward, especially when you have the V-Link HAT. If you don’t have the HAT, you will need to connect an analog-to-digital converter to the I2C bus on GPIO 2 and 3. V-Link can support up to 4 different sensors. The HAT has a dedicated jumper that lets you convert one of the inputs to an input for an NTC thermistor.

# JSON File Configuration
You can configure the ADC integration in V-Link using the file `/v-link/backend/adc.json`. This JSON file is made up out of 2 parts: sensors and temperature. (WIP)

## Sensors
Here, you can define the engine parameters you want the app to retrieve/intercept from the CAN bus. As mentioned in the introduction, there are two ways to get the value for a given engine parameter. You can either set the sensor to "type": "diagnostic" or to "type": "internal".

If you set it to "type": "diagnostic", V-Link will send a request to the associated CAN bus and update the value in V-Link using the response. For "type": "internal", V-Link simply listens on the CAN bus and updates the app values accordingly.

You can add up to 4 sensors in the sensor information using the given format.

```json
"sensors": {
        "pressure": {
            "app_id": "oilp",
            "label": "Oil Pressure",
            "unit": "kPa",
            "min_value": 0,
            "max_value": 1000,
            "limit_start": 3000,
            "ntc": false,
            "channel": "P1",
            "characteristic": {
                "0.5": 0,
                "4.5": 1000
            }
        },
}
```

`min_value / max_value`<br> 
* Define the minimum / maximum value to be displayed in the app.

`limit_start`<br> 
* Define the start of the redline.

`ntc`<br> 
* Is it an ntc thermistor?

`characteristics`<br> 
* Provided through the sensor datasheet. In this example, 0.5V refers to 0 psi and 4.5V refers to 1000 psi.

## Temperature
As described above, it is possible to connect a temperature sensor. On the HAT, the input for this sensor is A0, and the corresponding I2C channel is P0. In the .json file, you need to configure the characteristics for your sensor according to the datasheet. The example shows the characteristics for a Bosch 0261230482 combined NTC sensor. You can use the template below to set up other NTC thermistors:

```json
"temperature": {
            "app_id": "oilt",
            "label": "Oil Temperature",
            "unit": "°C",
            "min_value": 0,
            "max_value": 140,
            "limit_start": 120,
            "ntc": true,
            "channel": "P0",
            "characteristic": {
                "44864": -40,
                "33676": -35,
                "25524": -30,
                "19525": -25,
                "15067": -20,
                "11724": -15,
                "9195": -10,
                "7266": -5,
                "5784": 0,
                "4636": 5,
                "3740": 10,
                "3037": 15,
                "2480": 20,
                "2038": 25,
                "1683": 30,
                "1398": 35,
                "1167": 40,
                "978.9": 45,
                "825": 50,
                "698.5": 55,
                "594": 60,
                "5072": 65,
                "434.9": 70,
                "374.3": 75,
                "323.4": 80,
                "280.4": 85,
                "244": 90,
                "213": 95,
                "186.6": 100,
                "164": 105,
                "144.5": 110,
                "127.8": 115,
                "113.3": 120,
                "100.7": 125,
                "89.8": 130,
                "80.2": 135,
                "71.9": 140
            }
}
```