This guide will help you setting up a RaspberryPi 2 with the required libraries for this project.

# Installing a linux distribution on the target

We will use the **Raspbian Jessie Lite** distro as a starting base : 
https://www.raspberrypi.org/downloads/raspbian/

Get the ZIP version and unzip it somewhere on your computer.
Write the .img file on an SD card, using Win32DiskImager on Windows, or using the **dd** tool on Linux :
```bash
sudo dd if=201x-xx-xx-raspbian-jessie.img of=/dev/<sdcardDevice> bs=4M
```
Append the following lines to the boot/config.txt file:
```
max_usb_current=1
hdmi_group=2
hdmi_mode=87
hdmi_cvt 800 480 60 6 0 0 0
```

Now insert the card into the RaspberryPi and verify that it boots up properly and that the screen displays correctly.

## Installing the screen driver

On the RPi:
```bash
wget http://www.waveshare.com/w/upload/4/4b/LCD-show-161112.tar.gz
tar xzvf LCD-show-161112.tar.gz
cd LCD-show/
./LCD5-show
```
The Pi will reboot. We'll test this functionnality later.

# Install a desktop environment

This shouldn't have to be necessary, but there are some Qt Libs which require an X11 server. So let's install Raspbian's pixel desktop environement, without all the junk from the full distro.

```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get dist-upgrade
sudo apt-get clean
sudo apt-get install --no-install-recommends xserver-xorg
sudo apt-get install --no-install-recommends xinit
sudo apt-get install raspberrypi-ui-mods
```
Check that the desktop works with `startx`.

# Build the Qt libraries

// TODO
