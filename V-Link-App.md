This page should give an overview of the capabilities of the app so you can use it to it's full potential. In order to install it, please refer to the installation section of this wiki. Below you will find a list of the different features.

# Apple CarPlay / Android Auto

![Carplay](images/carplay.png?raw=true "Carplay")

V-Link uses node-carplay to feature Apple CarPlay / Android Auto through a third party "CarlinKit" Dongle. This dongle allows us to grab the stream of the device and display it in the app. There are several different types available. Below you can find a list of the ones that worked for us.

- CPC200-CCPA
- CPC200-Autokit
- CCPM Wired

It is possible to configure the dongle to some extent. You can do this by directly connecting your phone to the wifi of the dongle. The password is usually "12345678" or "8888888". You then have to open a browser and connect to the IP of the dongle. On the settings page you can change the Donglename, Car info, some video settings etc. Some of those settings will be made available in the app soon.

### Disclaimer:

*Apple, CarPlay, and the Apple logo are trademarks of Apple Inc., registered in the U.S. and other countries. Android, Android Auto, and the Android Auto logo are trademarks of Google LLC. This website/app is not affiliated with, endorsed by, or sponsored by Apple Inc. or Google LLC. All images of CarPlay and Android Auto are for illustrative purposes only.*

# Live ECU Data

By connecting the Raspberry to the car's interfaces we are able to display live ECU data on the screen. To do this you either need to connect to the CAN Bus or to an ADC interface (analog to digital). More information on that can be found in the individual sections of this wiki. Each value can be configured and changed to your liking. Currently there are 3 styles of Dashboards implemented:


![Classic Dash](images/classic.png?raw=true "Classic Dash")
`Classic Automotive with round Dials`

![Race Dash](images/race.png?raw=true "Race Dash")
`Racing inspired with more data`

![Chart Dash](images/charts.png?raw=true "Chart Dash")
`Charts for diagnostics and values over time`


# Data Recording

V-Link offers a feature that allows you to record your ECU data with timestamps and export it as as a .json. All values that are visible on the chart page will be recorded.

In order to look at your data after the drive, you can copy the json to a USB stick (it will be located in the Downloads folder of the Pi) and either use the Tool provided on the Website or plotter.py which is located in the /resources/tools folder of the repository. Using the standalone script is straight forward. Eventually you will need to install additional python packages.

![JSON Tool](images/json-tool.png?raw=true "JSON Tool")

`https://www.boostedmoose.de/json`

`python plotter.py /dir/to/record.json`

# Configurable Settings

The app features a rich user settings page. On here you can customize all values on the Dashboard, change the theme, restart, close and update the app and more

![Settings](images/settings.png?raw=true "Settings")

The configuration files inside the app folder are only templates. User settings are written to the folder below.

`~/.config/v-link`

# Extended Functionality

The app and the HAT are meant to be hacked, adapted and improved upon. It is easy to extend the functionality of the app at this point. The UI is structured in a way so pages can be easily added and configured. DTC functionality, OEM screen support etc. are already on the list. Please fork the project, make a pull request and share your awesome ideas with the community :)