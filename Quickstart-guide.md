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

For Linux/macOS also make sure that it is executable by executing `chmod +x zigbee_home`.

Put the downloadded binary into your `PATH`, if you want it to be available from anywhere.

## Writing device configuration
Device configuration will define what sensors the device will have and supplemental features it will expose.

Configuration guide can be found here(link TBD).

## Flashing the firmware
The flashing can be dependent on the bootloader that the board has. Probably most common bootloaders could be:
* Adafruit UF2 nRF52
* Bossac (Arduino series)
* No bootloader
* MCUBoot (do not know any boards that ship with MCUBoot)

### Suggested flashing hardware
If bootloader on the board is Adafruit UF2, Bossac or MCUBoot - you don't need any special hardware/programmer to flash the boards.
Just build the firmware and flash it. It still may be necessary to put the board into bootloader mode.

### Supporting OTA(over-the-air) updates
While this project does not provide direct way of OTA updates - it is essential to have MCUBoot bootloader. 

To install MCUBoot bootloader (which will be requirement in the future) you would require some programmer that can flash the board via SWD/J-TAG.

Suggested low-cost programmers include:
* ST-Link v2 / v3 - can be easily searched for and probably the cheapest.
* [Raspberry Pi Debug probe](https://www.raspberrypi.com/products/debug-probe/) or [run debugprobe on Pi Pico / Pico 2](https://github.com/raspberrypi/debugprobe/releases/latest)
* Blue pill [converted](https://black-magic.org/hardware.html#blue-pill-black-pill-development-boards-with-stm32f1) to Black Magic Debug (but this also needs separate programmer)
* Any other that supports CMIS-DAP interface.

## Adding to Zigbee2MQTT / ZHA
After flashing the firmware, the device can be added to your Zigbee infrastructure following [this](https://github.com/ffenix113/zigbee_home/wiki/Adding-device-to-Zigbee2MQTT---ZHA-&-Home-Assistant) guide.