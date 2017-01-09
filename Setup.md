This project uses Qt 5 (version 5.7.0) on a Raspberry Pi 2.
The source code is developed on an Ubuntu16.04-based distribution on an x64 machine.

This tutorial assumes you are running a x64 Ubuntu16.04-based machine.

To get started, you need to install Qt5 on your Ubuntu 16.04 desktop computer and test that it works well on that, before you try anything on the RPi2.

# Installing Qt5 on Ubuntu

## Install Qt5 and its dependencies
Follow the directions of this tutorial : https://wiki.qt.io/Install_Qt_5_on_Ubuntu

You need to [download and install Qt 5](https://www.qt.io/download/) (Open Source version).  
In the setup program, select Qt 5.7.0 and make sure you have the **Qt Quick Controls 2** option checked as well as the **GCC x64 binaries**.

To build Qt programs, you need g++ and other dependencies on your machine.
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

1. Run QtCreator. QtCreator can be found in your Qt5 installation path (chosen in setup program) or can be found by typing QtCreator in the Ubuntu dash menu. When you launch QtCreator, you should have this screen: [[images/setup/qt_home.png]]
2. Click on one of the example projects and close the window that popped up. For this example, I opened the **Clocks QML example**.
[[images/setup/example_clock.png]]
You can configure the application for different **Kits**. A **kit** identifies a **target device and architecture**. Right now you should have **Desktop Qt 5.7.0 GCC 64bit** which identifies your desktop computer architecture. Later we will add a new Kit for our RaspberryPi 2. Click on the **Configure Project** button.

3. Now, you are presented a text editor with a project tree on the left panel. On the bottom of that panel there is a **Run** button. You can also press **Ctrl+R** to run the project. If you have all the libraries on your computer, the program should just compile and run. If it doesn't, either you missed a step or there are new required dependencies by Qt. Just resolve them. Usually the error is self explaining like "missing GL.h" which indicates a missing OpenGL library on the computer.
[[images/setup/clock_run.png]]

Now that Qt works on the development machine, let's configure the RaspberryPi 2.

# Cross-compiling Qt5 projects for the Raspberry Pi 2

https://wiki.qt.io/RaspberryPi2EGLFS
http://www.ics.com/blog/configuring-qt-creator-raspberry-pi

# Setting up the RaspberryPi 2

First, you obviously need a RaspberryPi 2, and an SD card.

1. Get the latest Raspbian Jessie with GUI (Raspbian Jessie with PIXEL) image from https://downloads.raspberrypi.org/raspbian_latest

2. Extract the .img from the .zip and do a raw copy to your SD card.
On Linux (change the filename and device accordingly) : 
`sudo dd if=2015-09-24-raspbian-jessie.img of=/dev/sdcard... bs=4M`

On Windows : 
Use Win32DiskImage : https://sourceforge.net/projects/win32diskimager/

3. Put the SD in the RaspberryPi 2 and boot it up. Run raspi-config (`sudo raspi-config`), change it to boot to the console instead of X, change the GPU memory to 256 MB.

4. Install a bunch of development files (for simplicity we use build-dep, not everything is really needed, but it is easier this way), and prepare our target directory:

```bash
sudo nano /etc/apt/sources.list
sudo apt-get update
sudo apt-get build-dep qt4-x11
sudo apt-get build-dep libqt5gui5
sudo apt-get install libudev-dev libinput-dev libts-dev libxcb-xinerama0-dev libxcb-xinerama0
sudo mkdir /usr/local/qt5pi
sudo chown pi:pi /usr/local/qt5pi
```
If you get errors during this, install the recommended replacement packages and all the missing packages.

5. Go back on the development machine, create our working directory and get a toolchain:  : 

```bash
mkdir ~/raspi
cd ~/raspi
git clone https://github.com/raspberrypi/tools
```

6. We'll now get the header files and static libraries from the RPi2, to cross-compile on the developement machine. To do that you need to have the RPi2 powered up and to have followed the previous steps. Create a sysroot. Using rsync we can properly keep things synchronized in the future as well. This might take a while. Replace IP with the address of the Pi.

```bash
mkdir sysroot sysroot/usr sysroot/opt
rsync -avz pi@IP:/lib sysroot
rsync -avz pi@IP:/usr/include sysroot/usr
rsync -avz pi@IP:/usr/lib sysroot/usr
rsync -avz pi@IP:/opt/vc sysroot/opt
```

7. Adjust symlinks to be relative. Instead of the old fixQualifiedLibraryPaths get a script that works:

```bash
wget https://raw.githubusercontent.com/riscv/riscv-poky/master/scripts/sysroot-relativelinks.py
chmod +x sysroot-relativelinks.py
./sysroot-relativelinks.py sysroot
```

8. Now let's build Qt5 for the Raspberry Pi from the source. You have two options, use the last version from git or use the one that has been tested.

```bash
wget http://download.qt.io/official_releases/qt/5.7/5.7.0/single/qt-everywhere-opensource-src-5.7.0.tar.gz
tar xzf qt-everywhere-opensource-src-5.7.0.tar.gz
cd qt-everywhere-opensource-src-5.7.0
```

```bash
git clone git://code.qt.io/qt/qt5.git
cd qt5
```

Then that we have the source, let's build it (this may take a while):

```bash
./configure -release -opengl es2 -device linux-rasp-pi2-g++ -device-option CROSS_COMPILE=~/raspi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf- -sysroot ~/raspi/sysroot -opensource -confirm-license -prefix /usr/local/qt5pi -extprefix ~/raspi/qt5pi -hostprefix ~/raspi/qt5 -v
make # use -j4 if you have a multicore machine
make install
```

9. Deploy to the device. We simply sync everything from `~/raspi/qt5pi` to the prefix we configured above. 
```bash
rsync -avz ~/raspi/qt5pi pi@IP:/usr/local
```

10. Build and test an example :
```bash
cd qtbase/examples/opengl/qopenglwidget
~/raspi/qt5/bin/qmake
make
scp qopenglwidget pi@IP:/home/pi
```

11. On the RaspberryPi 2, fix some things :
```bash
echo /usr/local/qt5pi/lib | sudo tee /etc/ld.so.conf.d/qt5pi.conf
sudo ldconfig
sudo rm /usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0 /usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0
sudo ln -s /opt/vc/lib/libEGL.so /usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0
sudo ln -s /opt/vc/lib/libGLESv2.so /usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0
sudo ln -s /opt/vc/lib/libEGL.so /opt/vc/lib/libEGL.so.1
sudo ln -s /opt/vc/lib/libGLESv2.so /opt/vc/lib/libGLESv2.so.2
```

12. Run the example from the RaspberryPi console : 
```bash
./qopenglwidget
```

