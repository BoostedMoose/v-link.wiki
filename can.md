# CAN Bus integration

The V-Link application displays information from your car like boost pressure, intake temp etc by requesting or intercepting data from the CAN bus. This page will give a short overview of the CAN message and how to configure v-link to request and display the CAN information in the app.

## Introduction
There are two ways to get the v-link app to display CAN information. The first and easiest method is using diagnostic CAN messages. We can send a diagnostic CAN message, and the car will reply with the requested information. 

The second method is by using internal CAN messages. These are CAN messages that the car uses internally to make the car function. For example, to display the engine RPM in the gauge cluster, the ECM (Engine Control Module) sends out the current RPM value, and the gauge cluster will display the RPM needle accordingly. V-link can listen in on the CAN-bus and intercept the RPM CAN-message. We simply look at the value, and display the value in v-link. This method is arguably faster than by requesting the information using a diagnostic message, but it's more difficult to retrieve the internal CAN IDs and match them to their intended function.

# JSON File Configuration
You can configure the CAN-bus integration in v-link using the file `/v-link/backend/can.json`. This JSON file is made up out of 3 parts: interfaces, sensors and controls. 

## Interfaces
Here you define the interfaces that are connected to the Raspberry Pi.

The configuration file follows a structured JSON format. Below is an example:

```json
"interfaces": [
    {
        "enabled": true,
        "bustype": "socketcan",
        "channel": "can0",
        "bitrate": 500000
    },
    {
        "enabled": false,
        "bustype": "socketcan",
        "channel": "can1",
        "bitrate": 125000
    }
],
```

#### `enabled`<br> 
* Enable/disable the CAN bus interface. If you disable an interface, any associated sensors are not requested/intercepted.

#### `bustype`<br> 
* Type of the CAN bus. 

#### `channel`<br> 
* The name of the CAM channel, can0, can1, etc.

#### `bitrate`<br> 
* The speed of the CAN bus. 


## Sensors
Here you can define the engine parameters you want the app to retrieve/intercept from the CAN bus. As mentioned in the introduction, there are two ways to get the value for a given engine parameter. You can either set the sensor to `"type": "diagnostic"` or to `"type": "internal"`. If you set it to diagnostic. V-Link will send a request to the associated CAN-bus and update the value in v-link using the response. For internal messages, v-link only listens on the CAN bus and updates app-values accordingly.

You can add as many sensors as you like by filling in the sensor information using the message format shown at the top of this page.

The configuration file follows a structured JSON format. Below is an example:

```json
"sensors": {
    "rpm": {
        "interface": "can0",
        "enabled": false,
        "type": "diagnostic",
        "parameter": [
            "0x10",
            "0x1D"
        ],
        "app_id": "rpm",
        "req_id": "0x000FFFFE",
        "rep_id": "0x00400021",
        "action": "0xA6",
        "target": "0x7A",
        "is_16bit": false,
        "refresh_rate": 0.02,
        "scale": "(value * 40)",
        "label": "RPM",
        "unit": "rpm",
        "min_value": 0,
        "max_value": 8000,
        "limit_start":7000
    },
}
```

## Controls
If you want to control v-link using the steering wheel buttons, you can configure the steering wheel controls integration here. <br>
You will need to find the CAN reply ID of the module responsible for the steering wheel controls (usually the SWM) and sniff the CAN-messages to find which buttons correspond to what CAN ID.

The configuration file follows a structured JSON format. Below is an example:

```json
"controls": {
    "enabled": true,
    "interface": "can0",
    "rep_id": "0x0131726C",
    "zero_message": ["0x00", "0x00", "0x3F"],
    "control_byte_count": 2,
    "button": {
        "BTN_BACK": [
            ["0x10", "0x3F"],
            ["0x80", "0x3F"],
        ],
        "BTN_ENTER": ["0x20", "0x3F"],
    },
    "joystick": {
        "BTN_UP": ["0x08", "0x3F"],
    },
    "click_timeout": 300,
    "long_press_duration": 1500
}
```

#### `rep_id`<br>
* The Reply ID of the CAN module. 

#### `zero_message`<br> 
* The (partial) message that's used to indicate no buttons are currently being pressed.

#### `control_byte_count`<br> 
* The amount of significant bytes that need to be matched to associate a CAN bus message with a given message. This needs to be the same as the amount of bytes in the button and joystick.
* Example `BTN_ENTER`: Internal CAN message `0131726C#808C37D26000**203F**, bold is matched.

#### `button`<br> 
* Key-value pairs of button names and associated CAN IDs. You can either enter a single CAN message (see `BTN_UP`) or multiple CAN messages (`BTN_BACK`) if multiple CAN IDs match to the same button.

#### `joystick`<br> 
* Same as buttons 

#### `click_timeout`<br> 
* The amount of time (in milliseconds) before a click is registered 

#### `long_press_duration`<br> 
* The amount of time (in milliseconds) before a second action is performed.
