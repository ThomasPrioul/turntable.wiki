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



// TODO