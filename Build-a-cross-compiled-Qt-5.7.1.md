```bash
# Configure Qt for cross compilation
<path_from_shadow_build_to_qt5_src_folder>/configure \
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
```