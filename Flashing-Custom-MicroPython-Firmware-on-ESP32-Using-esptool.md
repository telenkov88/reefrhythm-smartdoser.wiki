# Introduction

This guide will help you install custom MicroPython firmware on an ESP32 microcontroller. Follow each step carefully to ensure successful firmware installation and setup.

# Video
https://www.youtube.com/watch?v=FIvo3xRmVGg

### Requirements
* A computer with Python 3 installed.
* ESP32 microcontroller.
* A USB cable compatible with the ESP32.
* Internet connection to download necessary files.

# Installation and Setup Procedure
### 1. Install Python 3

Ensure Python 3 is installed on your computer. You can download it from [python.org](https://www.python.org/downloads/).

### 2. Install esptool

Open a terminal or command prompt and install esptool using pip:

Windows:
    pip install esptool

Linux/MacOS
    pip3 install esptool

### 3. Download the Latest Firmware

Download the latest firmware files from the GitHub repository:

Visit [ReefRhythm Smart Doser Releases](https://github.com/telenkov88/reefrhythm-smartdoser/releases/tag/latest)
Download the following files: bootloader.bin, micropython.bin, and partition-table.bin.

### 4. Prepare the Firmware Files

Navigate in the terminal to the directory where you downloaded the firmware files.

Windows:

    cd C:\Users\%USERNAME%\Downloads

Linux/MacOS:

    cd ~/Downloads

### 5. Connect the ESP32 in Boot Mode

Connect your ESP32 to the PC using a USB cable.
Ensure the ESP32 is in Boot mode. This may involve holding down the Boot button on your ESP32 while connecting it.

### 6. Flash the Firmware

Execute the following command in the terminal to flash the firmware:

Windows:

    python -m esptool -b 460800 --before default_reset --after hard_reset --chip esp32s3 write_flash --erase-all --flash_mode dio --flash_size 16MB --flash_freq 80m 0x0 bootloader.bin 0x8000 partition-table.bin 0x10000 micropython.bin

Linux/MacOS:

    python3 -m esptool -b 460800 --before default_reset --after hard_reset --chip esp32s3 write_flash --erase-all --flash_mode dio --flash_size 16MB --flash_freq 80m 0x0 bootloader.bin 0x8000 partition-table.bin 0x10000 micropython.bin

### 7. Restart the ESP32

After flashing, manually restart the ESP32 by pressing the Reset button or by power cycling the device.

### 8. Initial Boot

Allow 1-2 minutes for the ESP32 to boot up for the first time.
Connect to the WiFi AP of the ESP32, which appears as ReefRhythm-<random_number>.

### 9. Configure WiFi Settings

Open a web browser and navigate to 192.168.4.1 to access the microcontroller’s server.
Set up the WiFi network by entering the SSID and password for your local network.

### 10. Set Hostname

On the settings page, you can assign a hostname to your ESP32. This allows you to access it using <Hostname>.local in your local network. Examples of hostnames could be reefrhythm-controller or aquarium-doser.

### 11. Apply Settings
On the settings page press **Apply** button. ESP32 will automatically restart and connect to your local wifi network.

# Final Steps

After completing these steps, your ESP32 should be connected to your local network and accessible via the <hostname>.local you set.
Check connectivity and functionality to ensure the firmware is operating as expected.

# Troubleshooting

If you encounter issues during the flashing process or while setting up the microcontroller, refer to the esptool documentation or [reef2reef forum](https://www.reef2reef.com/threads/reefrhythm-advance-stepper-motor-controller-with-opensource.1042442/)