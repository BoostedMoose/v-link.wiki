# Overview
On this page you find the instructions on how to install the App. Both for End-Users and Developers.

## Prerequisites
- Raspberry Pi 3 | 4 | 5 with Raspbian Bookworm

# Normal Installation

Installing V-Link is straightforward. All you need to do is download the Install.sh from the current release and execute it. Simply run the following commands in a terminal:

```
LATEST_RELEASE_URL=$(curl -s https://api.github.com/repos/BoostedMoose/v-link/releases/latest | grep "browser_download_url" | grep "Install.sh" | cut -d '"' -f 4)
wget "$LATEST_RELEASE_URL" -O Install.sh
sudo chmod +x Install.sh
sudo ./Install.sh
```

## What is being installed?

The installer performs several tasks to set up your Raspberry Pi and save you from the hassle of doing it manually. In detail, it does the following:

- Downloads V-Link and unzips it to ~/v-link
- Creates a virtual environment and installs the necessary Python packages
- Downloads and installs the custom DTOverlay for the V-Link HAT
- Writes the config to /boot/firmware/config.txt
- Creates a service to autostart the app
- Sets up permissions

Once you've run the installer and the Raspberry Pi has been configured, there is no need to run the installer again! If you experience any issues with the app, they can only be related to the files in the ~/v-link folder or your settings files.

If you wish to reinstall the app, simply remove the existing files by running these commands:

```
sudo rm -rf ~/v-link
sudo rm -rf ~/.config/v-link

mkdir ~/v-link
```

Afterwards, you just need to download the .zip from the latest release again and unzip it into the ~/v-link folder that you created with the last command.

The only thing you are missing now are the Python packages:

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
npm i && npm run build

cd /home/$USER/v-link/frontend
npm run vite

cd /home/$USER/v-link
python V-Link.py --vite
```

```
Node v22.17.1
NPM 10.9.2
```

## Local Frontend Preview

Additionally, you can see a frontend-only preview when running the following command from the `frontend` directory:

```bash
npm run vite -- --host 127.0.0.1
```

Then open the following in the browser:

```text
http://127.0.0.1:5173/vlink-preview.html
```

The preview seeds the Zustand store from `backend/config/app.json` and does not start the Python backend. Therefore:

- The settings UI and guideline rendering can be inspected.
- Browser camera access may still work through `getUserMedia()`.
- Backend reverse events and real GPIO power control are unavailable.
- Socket connection errors are expected when no backend is running.

## Developing on another computer while running the app on the Raspberry Pi

You can keep the source checkout and Vite development server on a separate development computer while the Raspberry Pi runs the Python backend and Chromium. Keep the Carlinkit dongle, V-Link HAT, and other hardware connected to the Pi. View and interact with its browser using VNC or a directly connected display.

| Machine | Runs |
| --- | --- |
| Development computer | Source checkout, Node.js/npm, Vite, SSH client, optional VNC viewer |
| Raspberry Pi | Python backend, Chromium, CarPlay USB connection, vehicle hardware, optional VNC server |

Frontend edits on the development computer appear in the Pi browser through Vite's live updates. Editing and frontend builds run on the development computer; the Pi still decodes and renders CarPlay.

### 1. Prepare the development checkout

Set up the Pi using the installation instructions above and enable SSH access. Enable VNC as well if you want to access its desktop remotely.

Install Git, Node.js with npm, an SSH client, and your preferred editor on the development computer using the installation method for its operating system. Adjust paths to suit your environment.

Clone the repository, or use an existing checkout:

```bash
mkdir -p ~/Development
git clone https://github.com/BoostedMoose/v-link.git ~/Development/v-link
cd ~/Development/v-link/frontend
npm ci
```

Use your preferred editor to work on this checkout.

> You can also use VS Code Remote SSH to develop directly on the Pi. In that setup, Vite and development commands run on the Pi, so the reverse SSH tunnel below is not needed.

Keep the frontend and Pi backend on compatible branches or revisions. After starting V-Link on the Pi (step 4), run the manual sync helper from the development checkout to test Python changes. If the app is stopped, add `--no-restart` to sync the sources, then start it manually in a Pi desktop terminal:

```bash
python3 development/sync-backend.py pi-user@pi-host --dry-run
python3 development/sync-backend.py pi-user@pi-host
```

The helper uses SSH and rsync to mirror `backend/` and `updater/`, copy the backend launcher and version metadata, validate Python syntax, and request a V-Link restart. Removed source files are also removed from the mirrored directories on the Pi. Install rsync on both machines. Use `--remote-dir /path/to/v-link` for another installation, or `--no-restart` to restart manually afterward. Restarting also restarts Chromium and CarPlay. If `requirements.txt` changed, the helper prints the dependency installation command and skips the restart. See [development tools](https://github.com/BoostedMoose/v-link/blob/master/development/README.md) for details.

#### Git dependencies with npm 12 or newer

npm 12 blocks Git dependencies by default. V-Link currently uses Git sources for `node-carplay` and `pcm-ringbuf-player`, and `node-carplay` also depends on the Git-hosted `node-microphone` fork.

The `allow-git` setting accepts only `none`, `root`, or `all`; it does not support an allowlist of repositories. `root` allows only Git dependencies declared directly by this frontend project, so it is not sufficient for the current transitive dependency.

If installation fails with `EALLOWGIT`, review the Git sources and commit hashes in `frontend/package-lock.json`. For a checkout whose dependencies you trust, allow Git fetching for this installation only:

```bash
npm ci --allow-git=all
```

### 2. Start Vite on the development computer

In a terminal on the development computer, run:

```bash
cd ~/Development/v-link/frontend
npm run vite -- --host 127.0.0.1 --port 5173 --strictPort
```

Leave this terminal running. `--strictPort` ensures Vite uses port 5173 instead of silently choosing another port.

### 3. Open a reverse SSH tunnel to the Pi

Stop any Vite server running on the Pi so its port 5173 is available. In a second terminal on the development computer, run:

```bash
ssh -N -o ExitOnForwardFailure=yes -R 127.0.0.1:5173:127.0.0.1:5173 pi-user@pi-host
```

Replace `pi-user` with your Pi username and `pi-host` with its hostname or IP address.

The `-R` option makes the Pi's loopback port 5173 forward to the development computer's Vite server. The tunnel also carries Vite's live-update connection.

**After authentication, SSH normally stays silent.** The `-N` option keeps the tunnel open without starting a remote shell. Leave this terminal running; press Ctrl+C to close the tunnel. Add `-v` to the SSH command if you need connection diagnostics.

### 4. Run V-Link on the Pi

Stop any existing V-Link instance before starting another. On the Pi, run:

```bash
cd ~/v-link
python3 V-Link.py --vite
```

This starts the Pi backend on port 4001 and opens Chromium at `http://localhost:5173`. That page is served by Vite on the development computer through the reverse tunnel. Its backend connections to `localhost:4001` reach the Pi, and WebUSB accesses the dongle attached to the Pi. Authorize the dongle in Chromium if prompted.

Use the normal app URL, `http://localhost:5173`, rather than `/vlink-preview.html`, for this setup. The standalone preview is intended for interface work without the normal backend connection.

### Checking the connection

On the **development computer**, check that Vite is responding:

```bash
curl -I http://127.0.0.1:5173
```

On the **Pi**, run the same command to check the forwarded connection:

```bash
curl -I http://127.0.0.1:5173
```

Both should return an HTTP response from Vite. If only the development computer check works, inspect the SSH terminal for forwarding errors and confirm no other server occupies port 5173 on the Pi. If the page loads but backend data is missing, confirm V-Link is running on the Pi and inspect its terminal output.

Frontend file changes are served directly from the development checkout; no production build is needed during development. Closing either Vite or the SSH tunnel interrupts this development connection.

## Further setup

When installing everything manually you need to set up certain features. Below you can find a list of commands to enable all necessary ports and access rights:

Enabling CAN:

```
sudo ip link set can1 type can bitrate 500000
sudo ip link set up can1

sudo ip link set can2 type can bitrate 125000
sudo ip link set up can2
```

Enabling uinput & vcan:

```
sudo modprobe uinput
sudo modprobe vcan
```

Rules for /etc/udev/rules.d/42-v-link.rules:

```
SUBSYSTEM=="usb", ATTR{idVendor}=="1314", ATTR{idProduct}=="152*", MODE="0660", GROUP="plugdev"
SUBSYSTEM=="net", ACTION=="add", KERNELS=="spi0.1", NAME="can1"
SUBSYSTEM=="net", ACTION=="add", KERNELS=="spi0.2", NAME="can2"
KERNEL=="ttyS0", MODE="0660", GROUP="plugdev"
KERNEL=="uinput", MODE="0660", GROUP="plugdev"
```

## Entries for boot/firmware/config.txt

These are the entries for /boot/firmware/config.txt:

```
[V-LINK RPi5]

#Enable GPIO 0&1
disable_poe_fan=1
force_eeprom_read=0

#Enable devicetree overlays
dtparam=spi=on
dtparam=i2c_arm=on

dtoverlay=v-link
dtparam=uart0=on
dtoverlay=uart2-pi5
dtoverlay=mcp2515-can1,oscillator=16000000,interrupt=24
dtoverlay=mcp2515-can2,oscillator=16000000,interrupt=22

#Configure IGN logic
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
dtoverlay=gpio-poweroff,gpiopin=0

#No Splash on boot
disable_splash=1
```

```
[V-LINK RPi3]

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

## Custom Overlays

The app uses custom Devicetree Overlays. You can find them [here](https://github.com/BoostedMoose/v-link/tree/master/resources/dtoverlays). The overlays need to be copied to /boot/firmware/overlays.


# Making changes

The app is generally divided into two parts: the Frontend and the Backend.

The Frontend is the interface you see when you launch the app. It's a web app running in a frameless Chromium window. Files related to the frontend can be found in the corresponding folder. The frontend is developed with React.js.

The Backend serves the frontend and handles low-level communication with the Raspberry Pi, such as talking to the HAT and various modules. This is where all the data is processed and passed around. The backend is written in Python.

Communication between the backend and frontend is done through Socket.IO.

If you make any changes to the frontend, you will see them directly when you run the app with the --vite flag. However, running your modified app in a production environment requires bundling it. You can find a handy script in the .dev folder of the repository. Using it will bundle your files into a .zip located in v-link/dist. You can then use this .zip to overwrite the files of the installed app in ~/v-link, as described above.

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

