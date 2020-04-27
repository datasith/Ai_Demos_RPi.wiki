## Pre-install Requirements

    sudo apt-get update && sudo apt-get dist-upgrade
    sudo apt-get install automake libtool vim

* Expand the filesystem by selecting the `Advanced Options` menu entry, and select yes to rebooting:

    sudo raspi-config

* Increase swap to 2GB by changing the file below to `CONF_SWAPSIZE=2048`:

    sudo vim /etc/dphys-swapfile

* Apply the change: 

    sudo /etc/init.d/dphys-swapfile restart swapon -s

* Create a new `udev` rule:

    cd ~
    git clone https://github.com/IntelRealSense/librealsense.git
    cd librealsense
    sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/ 

* Apply the change (needs to be run by root):

    sudo su
    udevadm control --reload-rules && udevadm trigger
    exit

## Installation

Followed this procedure with the modifications below:
* [Intel's RealSense Repo](https://github.com/IntelRealSense/librealsense/blob/master/doc/installation_raspbian.md)

## Compiling on a Raspberry Pi 4

    $ uname -a
    Linux raspberrypi 4.19.75-v7l+ #1270 SMP Tue Sep 24 18:51:41 BST 2019 armv7l GNU/Linux
    $ gcc -v
    gcc version 8.3.0 (Raspbian 8.3.0-6+rpi1)
    $ cmake --version
    cmake version 3.13.4

Install packages
you will get an error message for example:Unable to locate package libdrm-amdgpu1-dbg.
ignore the error and continue the next install command.

install protobuf
change the protobuf version v3.5.1 to v3.10.0
so change git command for install the packages :
git clone --depth=1 -b v3.10.0 https://github.com/google/protobuf.git

install OpenCV
I didn't install opencv

change pi settings (enable OpenGL)
install pyopengl_accelerate will see an error ,change the command
$ sudo -H pip3 install pyopengl_accelerate
to $ sudo -H pip3 install pyopengl_accelerate==3.1.3rc1

Connected D415 to the pi and open terminal
$ realsense-viewer

