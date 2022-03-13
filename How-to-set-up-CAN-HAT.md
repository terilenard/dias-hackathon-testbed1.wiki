# Introduction

The current install script for CAN HAT is not running properly. This guide describes a quick fix to help you install and configure the CAN HAT.
The steps bellow were tested on a Raspberry Pi 3 Model B, running RasperryPi OS with kernel `5.10.92+`.
# Requirements

* Raspberry Pi 3/4
* Rasperry Pi armhf OS image ([Imaged used in tests](https://downloads.raspberrypi.org/raspios_lite_armhf/images/))

# Steps

1. Clone the repository containing the drivers:

`git clone https://github.com/Seeed-Studio/seeed-linux-dtoverlays.git`

2. Install the latest version of your kernel headers:

`sudo apt-get -y --force-yes install raspberrypi-kernel-headers raspberrypi-kernel`

3. Create symlinks between your actual kernel and the newest headers installed:

`ln -s /usr/src/linux-headers-5.10.103+  /lib/modules/5.10.92+/build`

`ln -s /usr/src/linux-headers-5.10.103-v7+  /lib/modules/5.10.92-v7+/build`

`ln -s /usr/src/linux-headers-5.10.103-v7l+  /lib/modules/5.10.92-v7l+/build`

4. Install drivers:

`sudo ./seed-linux-dtoverlays/modules/CAN-HAT/install.sh`

5. Edit `/boot/config `:
  * Add: `dtoverlay=seeed-can-fd-hat-v2`
  * Commented: `dtoverlay=2xMCP2518FD-spi0`

6. Reboot

7. Make the interface available at boot:``


