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
dtoverlay=ads7846,cs=1,penirq=25,penirq_pull=2,speed=50000,keep_vref_on=0,swapxy=0,pmax=255,xohms=150,xmin=200,xmax=3900,ymin=200,ymax=3900
gpu_mem=256
```
Modify the lines above of that:
```
dtparam=i2c_arm=on
#dtparam=i2s=on
dtparam=spi=on
enable_uart=1
```
Now insert the card into the RaspberryPi and verify that it boots up properly and that the screen displays correctly.

## Testing the touch screen

We'll test the raw events from the device files in /dev/ directory.

```bash
# Go to the device files
cd /dev/input/

# Display touch events (use event1 if a keyboard is connected, 2 if 2 USB devices, and so on)
cat event0
```
Now touch the screen, you should see a lot of weird characters showing up on the terminal. This indicates that you're getting events from the touchscreen.