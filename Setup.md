This project uses Qt 5 (version 5.7.0) on a Raspberry Pi 2 and the development is made on an Ubuntu 16.04 x64 machine.

So, to get started, you need to install Qt5 on your Ubuntu 16.04 desktop computer and test that it works well on that, before you try anything on the RPi2.

# Installing Qt5 on Ubuntu

## Install Qt5 and its dependencies
Follow the directions of this tutorial : https://wiki.qt.io/Install_Qt_5_on_Ubuntu

Basically, you need to [download and install Qt 5](https://www.qt.io/download/) (Open Source version).  
In the setup program, select Qt 5.7.0 and make sure you have Qt Quick Controls 2 checked(QML) as well as the GCC x64 binaries.

To actually build Qt programs, you need g++ and other dependencies on your machine. Run the following commands in a terminal to install all of them.
```sh
sudo apt install build-essential
apt install libfontconfig1
apt install mesa-common-dev
apt install libglu1-mesa-dev -y
```

## Testing an example program
Now you should be able to open Qt Creator and build and test one of the QML examples on your development 
machine without any problem.

# Cross-compiling Qt5 projects for the Raspberry Pi 2

// TODO