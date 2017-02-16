This project uses Qt 5 (version 5.7.1) on a Raspberry Pi 2, and Qt 5 (version 5.8) on the host.
The source code is developed on an Ubuntu16.04-based distribution on an x64 machine.

This tutorial assumes you are running a x64 Ubuntu16.04-based machine.

To get started, you need to install Qt5 on your Ubuntu 16.04 desktop computer and test that it works well on that, before you try anything on the RPi2.

# Installing Qt5 on Ubuntu

## Install Qt5 and its dependencies
Follow the directions of this tutorial : https://wiki.qt.io/Install_Qt_5_on_Ubuntu

You need to [download and install Qt 5](https://www.qt.io/download/) (Open Source version).  
In the setup program, select Qt 5.8 and make sure you have the **GCC x64 binaries** option checked.
Finish the setup wizard. The download should be of ~ 1 GB.

To build Qt programs on the host machine, you need g++ and other dependencies on your machine.
Run the following commands in a terminal to install all of them.
```bash
sudo apt install build-essential
sudo apt install libfontconfig1
sudo apt install mesa-common-dev
sudo apt install libglu1-mesa-dev -y
```
## Testing an example program
Now you should be able to open Qt Creator and build and test one of the QML examples on your development 
machine without any problem.

Run QtCreator. QtCreator can be found in your Qt5 installation path (chosen in setup program) or can be found by typing QtCreator in the Ubuntu dash menu. When you launch QtCreator, you should have this screen: [[images/setup/qt_home.png]]
Click on one of the example projects and close the window that popped up. For this example, I opened the **Clocks QML example**.
[[images/setup/example_clock.png]]
You can configure the application for different **Kits**. A **kit** identifies a **target device and architecture**. Right now you should have **Desktop Qt 5.8 GCC 64bit** which identifies your desktop computer architecture. Later we will add a new Kit for our RaspberryPi 2. Click on the **Configure Project** button.

Now, you are presented a text editor with a project tree on the left panel. On the bottom of that panel there is a **Run** button. You can also press **Ctrl+R** to run the project. If you have all the libraries on your computer, the program should just compile and run. If it doesn't, either you missed a step or there are new required dependencies by Qt. Just resolve them. Usually the error is self explaining like "missing GL.h" which indicates a missing OpenGL library on the computer.
[[images/setup/clock_run.png]]

Now that Qt works on the development machine, let's configure the RaspberryPi 2.

# Cross-compiling Qt5 projects for the Raspberry Pi 2

In this section, we will prepare a RaspberryPi 2 for Qt5 installation and build a cross compiled Qt5 that allows to compile programs on the development machine and transfer and debug them using a single click from QtCreator!

Original sources used for this part:  
https://wiki.qt.io/RaspberryPi2EGLFS  
http://www.ics.com/blog/configuring-qt-creator-raspberry-pi  

## Setting up the RaspberryPi 2

First, you obviously need a RaspberryPi 2, and an SD card.

### Installing a distro
We will use the **Raspbian Jessie Lite** distro as a starting base:  
https://www.raspberrypi.org/downloads/raspbian/  

Get the ZIP version and unzip it somewhere on your computer.
Write the .img file on an SD card, using [Win32DiskImager](https://sourceforge.net/projects/win32diskimager) on Windows, or using the **dd** tool on Linux :
```bash
sudo dd if=201x-xx-xx-raspbian-jessie.img of=/dev/<sdcardDevice> bs=4M
```
### Preparing the touchscreen config
Append the following lines to the <sdCardDevice>/boot/config.txt file:
```
max_usb_current=1
hdmi_group=2
hdmi_mode=87
hdmi_cvt 800 480 60 6 0 0 0
dtoverlay=ads7846,cs=1,penirq=25,penirq_pull=2,speed=50000,keep_vref_on=0,swapxy=0,pmax=255,xohms=150,xmin=200,xmax=3900,ymin=200,ymax=3900
gpu_mem=256
```
Modify the lines slightly above of the end of the file (uncomment some of the lines):
```
dtparam=i2c_arm=on
#dtparam=i2s=on
dtparam=spi=on
enable_uart=1
```
Now insert the card into the RaspberryPi and verify that it boots up properly and that the screen displays correctly.

Now run raspi-config to **enable SSH**. You can also change the keyboard layout to whatever pleases you.
```bash
sudo raspi-config
```


### Testing the touch screen

We'll test the raw events from the device files in /dev/ directory.

```bash
# Go to the device files
cd /dev/input/

# Display touch events (use event1 if a keyboard is connected, 2 if 2 USB devices, and so on)
cat event0
```
Now touch the screen, you should see a lot of weird characters showing up on the terminal. This indicates that you're getting events from the touchscreen. Press **CTRL+C** to get out of **cat** command.

### Installing wiringPi
Follow the [official guide](http://wiringpi.com/download-and-install/).

Too lazy? Here are the raw instructions:
```bash
# Do all of this on the Pi

# Get the source
sudo apt-get install git-core
cd
git clone git://git.drogon.net/wiringPi

# Build the source
cd wiringPi
./build

# Test that it worked
gpio -v
gpio readall
``` 

## Build Qt5 for the Pi

Still on the Pi, install a bunch of development files (for simplicity we use build-dep, not everything is really needed, but it is easier this way), and prepare our target directory:

```bash
sudo nano /etc/apt/sources.list
```
Uncomment the line starting with deb-src. Save the file.

```bash
sudo apt-get update
sudo apt-get install apt-transport-https
sudo apt-get build-dep qt5-default
sudo apt-get install libudev-dev libinput-dev libts-dev libxcb-xinerama0-dev libxcb-xinerama0
sudo mkdir /usr/local/qt5pi
sudo chown pi:pi /usr/local/qt5pi
```
If you get errors during this, install the recommended replacement packages and all the missing packages.

Go back on the development machine, create our working directory and get a toolchain: 

```bash
mkdir ~/raspi
cd ~/raspi
git clone https://github.com/raspberrypi/tools
```

We'll now get the header files and static libraries from the RPi2, to cross-compile on the developement machine. To do that you need to have the RPi2 powered up and to have followed the previous steps.
We'll create a directory called sysroot which will hold all includes and libs from the RaspberryPi, needed for the cross-compiler to work. Using rsync we can properly keep things synchronized in the future as well. This might take a little while. Replace IP with the address or hostname of the Pi.

```bash
mkdir sysroot sysroot/usr sysroot/opt
rsync -avz pi@IP:/lib sysroot
rsync -avz pi@IP:/usr/include sysroot/usr
rsync -avz pi@IP:/usr/lib sysroot/usr
rsync -avz pi@IP:/usr/local/include sysroot/usr
rsync -avz pi@IP:/usr/local/lib sysroot/usr
rsync -avz pi@IP:/opt/vc sysroot/opt
```
Adjust all the symlinks from the copied directories to be relative.
```bash
wget https://raw.githubusercontent.com/riscv/riscv-poky/master/scripts/sysroot-relativelinks.py
chmod +x sysroot-relativelinks.py
./sysroot-relativelinks.py sysroot
```
Now let's build Qt5 for the Raspberry Pi from the source. You have two options, use the last version from git or use a release from the archives.

```bash
wget http://download.qt.io/official_releases/qt/5.7/5.7.1/single/qt-everywhere-opensource-src-5.7.1.tar.gz
tar xzf qt-everywhere-opensource-src-5.7.1.tar.gz
```
  
OR  

**(NOT TESTED)**
```bash
git clone git://code.qt.io/qt/qt5.git
cd qt5
# Can skip modules using parameters, see -help for details.
perl init-repository
```

Now that we have the source, let's build it (this will take a while):

```bash
# Create a shadow build directory (don't pollute src folder with makefiles and build files)
mkdir ~/raspi/qt5_build
cd ~/raspi/qt5_build

# Run configure tool (skip webengine and examples to speed up compile time)
../qt-everywhere-opensource-src-5.7.1/configure \
    -release \
    -opengl es2 \
    -device linux-rasp-pi2-g++ \
    -device-option CROSS_COMPILE=~/raspi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf- \
    -sysroot ~/raspi/sysroot \
    -opensource -confirm-license \
    -make libs -nomake examples -nomake tests -nomake tools \
    -prefix /usr/local/qt5pi \
    -extprefix ~/raspi/qt5pi \
    -hostprefix ~/raspi/qt5 \
    -skip qtwebengine \
    -v

# Start the proper build of Qt
make # use -j4 or more to speed up build time on a multicore machine

# Copy build output to target directory
make install
```
Qt is now built for the cross compiler and the device, we still need to deploy the device-targeted libs to the device. We simply sync everything from `~/raspi/qt5pi` to the prefix we configured above. 

```bash
rsync -avz ~/raspi/qt5pi pi@IP:/usr/local
```

On the RaspberryPi 2, add some missing symlinks related to openGL :
```bash
echo /usr/local/qt5pi/lib | sudo tee /etc/ld.so.conf.d/qt5pi.conf
sudo ldconfig
sudo rm /usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0 /usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0
sudo ln -s /opt/vc/lib/libEGL.so /usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0
sudo ln -s /opt/vc/lib/libGLESv2.so /usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0

# If using QtWebEngine
sudo ln -s /opt/vc/lib/libEGL.so /opt/vc/lib/libEGL.so.1
sudo ln -s /opt/vc/lib/libGLESv2.so /opt/vc/lib/libGLESv2.so.2
# End If using QtWebEngine
```

## Create a kit in QtCreator and deploy turntableService and turntableClient to the device

### Create a kit
Follow the step 5 (and only!) of this guide:  
https://www.ics.com/blog/configuring-qt-creator-raspberry-pi

For the lazyest (again), here are the copied steps:

Launch Qt Creator and select **Tools / Options...** and then click on the **Devices** tab near the bottom left of the dialog.  

[[images/setup/kit/01.png]]  

Click on **Add...** to open the Device Configuration Wizard. Select "Generic Linux Device" and then **Start Wizard**.
  
[[images/setup/kit/02.png]]  

In the **Connection** screen, enter the appropriate parameters. The screen shot below shows typical values. You will need to enter the appropriate host name or IP address for the Raspberry Pi on your network.  

[[images/setup/kit/03.png]]  

Click **Next** > and then **Finish**.

[[images/setup/kit/04.png]]  

The subsequent Device Test screen should confirm that Qt Creator can communicate with and log in to the Raspberry Pi. If not, go back and correct the settings.
  
[[images/setup/kit/05.png]]  

After clicking on **Close** you should see the board show up as a device, similar to the screen shot below:  

[[images/setup/kit/06.png]]  

Next, add the cross-compiler. From the **Tools / Options...** screen click on the **Build & Run** left tab and select **Compilers**. Click on **Add / GCC / C++** and enter a new compiler with the name "G++ (PiCedric)" and the Compiler path set to **~/raspi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian/bin/arm-linux-gnueabihf-g++** (you can click on **Browse** and navigate to the file). You should then see the new compiler listed, as in the following screen shot.

[[images/setup/kit/07a.png]]  

Repeat the operation for GCC, using **Add / GCC / C**.  

[[images/setup/kit/07b.png]] 

Next, select the **Debuggers** tab and add a new debugger. Click on **Add**, enter a suitable name, like "gdb (PiCedric)", and the path **~/raspi/tools/arm-bcm2708/arm-rpi-4.9.3-linux-gnueabihf/bin/arm-linux-gnueabihf-gdb**. The debugger entry should look similar to this:

[[images/setup/kit/07c.png]]  

Now we can go to the Qt Versions tab of the **Options** screen. Check if an entry shows up with the qmake location set to **~/raspi/qt5/bin/qmake**. If not, click on **Add...**, navigate to qmake, and give it a suitable version name. I used "Qt 5.7.1 (PiCedric)" as shown below.

[[images/setup/kit/08.png]]  

Finally, we are ready to combine these tools into what Qt Creator calls a kit. Click on the **Options** screen **Kits** tab, select **Add**, and create a kit using a suitable name, and the device, compiler, debugger, and Qt version we just created. The value of sysroot should be **~/raspi/sysroot** and the other fields can be left empty. The kit I created is shown below.

[[images/setup/kit/09.png]]  

### Deploy and debug programs to the Pi

Open the two projects (turntableService and turntableClient) in QtCreator. When asked for which kits to use, make sure to check both kits.

[[images/setup/build-pi/01.png]]  

Now you can just chose the Pi kit in the run options (bottom left corner of window) and press the **Run** button (Ctrl+R). Then the program will be deployed and launched on the Raspberry Pi, with remote standard output. You can even use the debugger using the **Debug** button (F5).


[[images/setup/build-pi/02.png]]  

