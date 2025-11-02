## Board support
Any board that is supported by Zephyr and has nRF52840 or nRF5340 MCUs are supported. The list can be found [here](https://docs.zephyrproject.org/latest/boards/index.html#show-shields=false&soc=nrf52840%2Cnrf5340).

The only real difference is how boards will be flashed. There are two ways:
* With programmer via SWD/J-Tag
* With bootloader DFU (this can be via USB, serial interface, Bluetooth or Zigbee OTA, for example)

Example of supported boards:
* Adafruit Feather nRF52840 Express/Sense
* Adafruit ItsyBitsy nRF52840 Express
* Seeed Xiao BLE
* Arduino Nano 33 BLE
* nice!nano and ProMicro nRF52840 clones (in board configuration it will be specified as another board: ProMicro is not supported by Zephyr version that must be used in this project). Great [wiki article](https://github.com/joric/nrfmicro/wiki/Alternatives) about clones.
* [nRF52840 USB Key](https://www.adafruit.com/product/5199)
* [nRF52840 Dongle](https://www.digikey.nl/en/products/detail/nordic-semiconductor-asa/NRF52840-DONGLE/9491124)

### Good starting boards
There are no specific boards that are recommended. Choose what you have access to, or would be acceptable for you.

* **nRF52840 Dongle** is good, low-cost, way to enter Zigbee/Matter(spoilers) world. It is simple, has built-in USB-A, user button, LEDs and rather cheap. Also has SWD pins on the castelated edges, which is convinient and means that it does not require awkward soldering for SWD.

* **Arduino Nano 33 BLE Rev 2** is a European-built board, that is geared towards Arduino developmet, but can be used with other projects as well, for example Zephyr and MicroPython. Has reset button and RGB LED.

* **Adafruit Feather nRF52840** and **Seeed Xiao BLE** are reasonable boards to start with as they are _very_ popular, use Adafruit nRF52 bootloader and have battery connectors & chargers.

* ProMicro nRF52840 clones are by far the cheapest, but may be less reliable and they don't have any buttons, which means entering bootloader will require additional tools (like some tweezers or piece of wire), but otherwise should be okay.

But note the antena on the board, it will impact reliability of the signal and possible distance to router/coordinator. Though for home use, pretty much any solution should be good enough.

From best reception to worst:
| Antena | Sample image |
| - | - |
| U.FL connector with external antena | <img width="256" height="256" alt="image" src="https://github.com/user-attachments/assets/e03446b8-1250-49ba-8bb2-fd35165f3c19" /> |
| Ceramic antena | <img width="200" height="256" alt="image" src="https://github.com/user-attachments/assets/409ca390-324e-418c-a51b-4e54a909c85e" /> <br/>(notice blue chip at the bottom) |
| Trace antena | <img width="384" height="180" alt="image" src="https://github.com/user-attachments/assets/f6f3131e-6717-4ee9-b2bc-f9b448b8e189" /> |


## Bootloader support

| Bootloader | Supported | Wired / wireless update without programmer |
|------------|--------|-|
| Adafruit UF2 | ✅ | ✅ / ❌ |
| BOSSA | ✅ | ✅ / ❌ |
| MCUBoot | ✅ | ✅ / ✅ |
| No bootloader | ✅ | ❌ / ❌ |

## Details
### Adafruit UF2
Very common bootloader from [Adafruit](https://www.adafruit.com/) that is pre-installed on Adafruit nRF52840 boards, Seeed's Xiao boards and [many more](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases/latest). Another notable boards that use Adafruit's bootloader are [ProMicro nRF52840](https://docs.zephyrproject.org/latest/boards/others/promicro_nrf52840/doc/index.html) board like [nice!nano](https://nicekeyboards.com/nice-nano/) (and their clones, which can be rather cheaply found on Aliexpress, for example). Though ProMicro boards lacking reset and user buttons, which means entering bootloader may be tricky.

### BOSSA
Bootloader for Arduino nRF52840 boards ([Nano 33 BLE Rev 2](https://store.arduino.cc/products/nano-33-ble-rev2-with-headers)). Functionality similar to Adafruit UF2 bootloader, which actually can be flashed to Nano 33 BLE Rev 2 board, if needed.

### MCUBOOT
[Open bootloader](https://docs.mcuboot.com/) that, as far as I know, is not flashed by default to any boards. But it does provide some advanced features like configurability, over-the-air updates, signed/encrypted firmware, downgrade protection, etc. It is also supported by a host of RTOS'es for microcontrollers.

For zigbee_home this bootloader is the most useful, as it can be used to do firmware updates over-the-air, which includes Zigbee OTA, or via Bluetooth. In the future it will be required (meaning previous bootloader must be overwritten) if user wants to have OTA updates on their devices.

### No bootloader

This is the "simplest" case. If the board does not have the bootloader, this means that user must use some additional hardware(i.e. programmer) to flash firmware on the board. This is because there is no code/application on the board that can talk to PC/smartphone to fetch new firmware and write it to its memory.

On the other hand, this also provides the most freedom, as there is no limitations about what and how can be flashed to the board.