Adding a device with firmware from this project is as easy as powering up your device and allowing pairing in your preferred Zigbee solution. Current versions of both [Zigbee2MQTT](https://www.zigbee2mqtt.io/) and [ZHA](https://www.home-assistant.io/integrations/zha/) allow connecting devices that are not known beforehand and configure device based on clusters that it provides.

The device will enter pairing mode by default when powered on. If the device is already paired to some network - it will re-connect to it, without entering pairing mode.

After connecting your device to Zigbee2MQTT / ZHA it will be immediately available in Home Assistant. Give your device a descriptive name to easier find it Home Assistant.

## Enter pairing mode
No factory reset procedure is needed on first pairing, unless the device is currently paired to another network.

Factory reset can be initiated at any time by pressing and holding the first user button on your device for at least 5 seconds. Separate page for factory reset will be added soon.

## ZHA

Just add device as you normally would. There is a guide in ZHA documentation on [how to add a device](https://www.home-assistant.io/integrations/zha/#adding-devices).

## Zigbee2MQTT

I added support for generating device definitions in version [v1.35.0](https://github.com/Koenkk/zigbee2mqtt/releases/tag/1.35.0) of Zigbee2MQTT, and since that version it is as easy to add new device as it is with ZHA.

If necessary - configure Zigbee2MQTT to [enable Home Assistant integration](https://www.zigbee2mqtt.io/guide/usage/integrations/home_assistant.html).

Zigbee2MQTT also provides [a document](https://www.zigbee2mqtt.io/guide/usage/pairing_devices.html) about connecting new devices to the network. After the device is paired and interviewed, it can be used normally.

In current Zigbee2MQTT [frontend](https://www.zigbee2mqtt.io/guide/configuration/frontend.html#advanced-configuration) a text `Not supported: generated` and a yellow triangle will be displayed near the icon of your device:
<img width="1355" height="267" alt="image" src="https://github.com/user-attachments/assets/47ce113c-47e0-485b-9709-3165db47d4e5" />
<img width="1355" height="620" alt="image" src="https://github.com/user-attachments/assets/f72c6ab9-484c-4975-be1f-cded93362966" />
This is normal and just means that Zigbee2MQTT does not have definition for your device, rather it was generated from clusters that are present on your device.

## Feature support
Be aware that not all functionality and/or sensors may be equally supported by Zigbee2MQTT and ZHA.