### Intro: bootloader
Zigbee_home supports multiple bootloaders, most notable are
* MCUBoot
* [Adafruit nRF52 bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader) used in Adafruit, Xiao and some other boards by default.
* nRF52840 Dongle bootloader
, but _at this time_ the guide will focus only on flashing created firmware that will completely overwrite bootloader & firmware on the board.

For our purposes we will think of bootloader only as a helper application that execute our firmware and may provide helpful features, such as firmware update functionality.

> In the future this guide will provide more details on flashing firmware that will preserve the existing bootloader on the board, but for simplicity reasons it will be omitted for now. 

## Installing build requirements
Please follow [this guide](https://github.com/ffenix113/zigbee_home/wiki/Installing-required-tools).

## Download zigbee_home executable
Go to [latest release](https://github.com/ffenix113/zigbee_home/releases/latest) and download executable for your operating system.
Rename the executable to `zigbee_home`.

For Linux/macOS also make sure that it is executable by executing `chmod +x zigbee_home_<os>_<arch>`.

Put the downloadded binary into your `PATH`, if you want it to be available from anywhere.

## Writing device configuration
Device configuration will define what sensors the device will have and supplemental features it will expose.

Configuration guide can be found here(link TBD).

## Flashing the firmware
TBD

## Adding to Zigbee2MQTT / ZHA
After flashing the firmware, the device can be added to your Zigbee infrastructure following [this](https://github.com/ffenix113/zigbee_home/wiki/Adding-device-to-Zigbee2MQTT---ZHA-&-Home-Assistant) guide.