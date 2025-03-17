# Overview
On this page you find the instructions on how to install the App. Both for End-Users and Developers.

## Prerequisites
- Raspberry Pi 3 | 4 | 5 with Raspbian Bookworm

# Normal Installation

Installing V-Link is straight forward. All you need to do is to download the Install.sh from the current release and execute it. Simply run the following commands in a terminal:

```
wget "https://github.com/LRYMND/v-link/releases/download/v2.2.1/Install.sh"
sudo chmod +x Install.sh
sudo ./Install.sh
```

## What is being installed?

The installer does multiple things in order to set up your Raspberry and save you from the struggle of doing it manually.
In detail it does the following things:

- Download V-Link and unzip it to ~/v-link
- Create virtual environment and install necessary python packages
- Download and install custom DTOverlay for the V-Link HAT
- Write config to /boot/firmware/config.txt
- Create a service for autostarting the app
- Set up permissions

Once you ran the installer and the Raspberry Pi was configured, it is not needed to run the Installer again!
If you experience any issues with the app it can only be related to the files in the ~/v-link folder or your settings files.

In case you want to reinstall the app simply remove the existing files by running these commands:

```
sudo rm -rf ~/v-link
sudo rm -rf ~/.config/v-link

mkdir ~/v-link
```

Afterwards you just need to download the .zip from the latest release again and unzip it to the ~/v-link folder that you created again with the last command.
The only thing you are missing now are the python packages:

```
cd ~/v-link
python -m venv venv
source venv/bin/activate

pip install -r requirements.txt
```

Afterwards you can launch the app again. It will created the configuration folder automatically.

```
python ~/v-link/V-Link.py --h (This flag shows all available options)
```

# Dev Installation

When you want to install V-Link in the development environment, it's just as simple. I recommend first using the installer mentioned above to setup the Pi. Afterwards you can run the following commands:

```
git clone https://github.com/lrymnd/v-link.git
cd v-link
python -m venv venv
source /home/$USER/v-link/venv/bin/activate
pip install -r requirements.txt
cd frontend
npm i & npm run build

cd /home/$USER/v-link/frontend
npm run vite

cd /home/$USER/v-link
python V-Link.py --vite
```

```
Node v18.12.1
NPM 8.19.2
```

## Further setup

When installing everything manually you need to set up certain features. Below you can find a list of commands to enable all necessary ports and access rights:

Enabling CAN:

```
sudo ip link set can1 type can bitrate 500000
sudo ip link set up can1

sudo ip link set can2 type can bitrate 125000
sudo ip link set up can2
```

Enabling uiinput & vcan:

```
sudo modprobe uinput
sudo modprobe vcan
```

Rules for /etc/udev/rules.d/42-v-link.rules:

```
SUBSYSTEM=="usb", ATTR{idVendor}=="1314", ATTR{idProduct}=="152*", MODE="0660", GROUP="plugdev"
KERNEL=="ttyS0", MODE="0660", GROUP="plugdev"
KERNEL=="uinput", MODE="0660", GROUP="plugdev"
```

## Entries for boot/firmware/config.txt

These are the entries for /boot/firmware/config.txt:

```
[V-LINK RPi3]

#Enable GPIO 0&1
disable_poe_fan=1
force_eeprom_read=0

#Enable devicetree overlays
dtoverlay=disable-bt
enable_uart=1

dtparam=i2c_arm=on
dtoverlay=v-link
dtoverlay=mcp2515-can1,oscillator=16000000,interrupt=24
dtoverlay=mcp2515-can2,oscillator=16000000,interrupt=22

#Configure IGN logic
dtoverlay=pi3-disable-bt
dtoverlay=gpio-poweroff,gpiopin=0

#No Splash on boot
disable_splash=1
```

```
[V-LINK RPi4]

#Enable GPIO 0&1
disable_poe_fan=1
force_eeprom_read=0

#Enable devicetree overlays
dtparam=spi=on
enable_uart=1
dtparam=i2c_arm=on

dtoverlay=v-link
dtoverlay=uart3
dtoverlay=mcp2515-can1,oscillator=16000000,interrupt=24
dtoverlay=mcp2515-can2,oscillator=16000000,interrupt=22

#Configure IGN logic
dtoverlay=pi3-disable-bt
dtoverlay=gpio-poweroff,gpiopin=0

#No Splash on boot
disable_splash=1
```

```
[V-LINK RPi5]

#Enable GPIO 0&1
disable_poe_fan=1
force_eeprom_read=0

#Enable devicetree overlays
dtparam=spi=on
enable_uart=1
dtparam=i2c_arm=on

dtoverlay=v-link
dtparam=uart0=on
dtoverlay=uart2-pi5
dtoverlay=mcp2515-can1,oscillator=16000000,interrupt=24
dtoverlay=mcp2515-can2,oscillator=16000000,interrupt=22

#Configure IGN logic
dtoverlay=pi3-disable-bt
dtoverlay=gpio-poweroff,gpiopin=0

#No Splash on boot
disable_splash=1
```

## Custom Overlays

The app uses custom Devicetree Overlays. You can find them [here](https://github.com/BoostedMoose/v-link/tree/master/resources/dtoverlays). The overlays need to be copied to /boot/firmware/overlays.


# Making changes

Generally the app is divided into two parts: Frontend and Backend.

The Frontend is the interface that you see when you launch the app. It's a web-app running in a frameless chromium window. Files related to the frontend can be found in the according folder. The frontend is developed with React.JS.

The Backend is serving the frontend and does the low level communication with the Raspberry like talking to the HAT and the different modules. This is where all the data is being processes and passed around. The backend is written in python.

The communication between backend and frontend is done through Socket.IO.

If you made any changes to the frontend you will be able to seem them directly when you run the app with the --vite flag. However, testing your app in production environment requires you to bundle it. For that you can find a handy script in the .dev folder of the repository. Using it will bundle your files in v-link/dist inside a .zip. You can then take the .zip to overwrite the files of the installed app in ~/v-link as described above.

# Uninstalling

```
cd ~/v-link/
sudo chmod +x Uninstall.sh
./Uninstall.sh
```

The Uninstall.sh script removes entries from the following location. This is only supported from 2.2.0 onwards. Earlier installations need to be removed manually.

```
/etc/udev/rules.d/
/etc/xdg/autostart/
/etc/network/interfaces
/home/$USER/.config
/boot/firmware/config.txt
/etc/systemd/system/
/etc/sudoers.d/
```

