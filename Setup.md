This project uses Qt 5 (version 5.7.0) on a Raspberry Pi 2 and the development is made on an Ubuntu 16.04 x64 machine.

So, to get started, you need to install Qt5 on your desktop computer and test that it works well on that.

# Installing Qt5 on Ubuntu

Follow the directions of this tutorial : https://wiki.qt.io/Install_Qt_5_on_Ubuntu

Basically, you need to [download and install Qt 5](https://www.qt.io/download/).
In the setup, select Qt 5.7.0 and make sure you have Qt Quick Controls 2 installed (QML) as well as the GCC x64 binaries.

To actually build programs, you need g++ and other dependencies on your machine. Run the following commands in a terminal to install all of this.
```sh
sudo apt-get install build-essential
sudo apt-get install libfontconfig1
sudo apt-get install mesa-common-dev
sudo apt-get install libglu1-mesa-dev -y
```

Now you should be able to open Qt Creator and build and test one of the QML examples on your development 
machine without any problem.

# Cross-compiling Qt5 projects for the Raspberry Pi 2

// TODO