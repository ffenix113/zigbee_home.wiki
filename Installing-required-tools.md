## Required tools
Zigbee_home requires some external packages and configuration to be able to compile:
* nRF SDK with Zigbee Add-On
* nRF Toolchain

Versions of those should be:
* nRF SDK with Zigbee Add-On: `1.2.1` or later
* nRF Toolchain: `from 2.9.2 up to 3.1.1`

> Other versions may, or may not work. But, it should be generally okay to use higher versions than specified here.

## Optional tools
Optional tools may include tools required for flashing the board, but are skipped for now.

If you have J-Link-enabled device, for example different DK boards, you also want to download and install J-Link drivers. Link is available [here](https://docs.nordicsemi.com/bundle/ncs-latest/page/nrf/installation/install_ncs.html#install_prerequisites).

# Setup

## Short summary for installation via VSCode
For installation from VSCode the steps are quite simple:
* Install `nRF Connect`([link](https://marketplace.visualstudio.com/items?itemName=nordic-semiconductor.nrf-connect-extension-pack)) extension
* Open `nRF Connect` extension
* Install toolchain:
* * `Welcome` -> `Manage toolchains` -> `Install toolchain` -> select latest version, or the one specified at the top of the page.
* Install SDK:
* * `Welcome` -> `Manage SDKs` -> `Install SDK` -> `Third-party Git repository URL`
* * Put `https://github.com/nrfconnect/ncs-zigbee` as the URL
* * Select latest version, or the one specified at the top of the page.

Note: When selecting SDK version it may show that some (specifically latest) versions "are deprecated". Please ignore this message, it is not accurate.

<img width="613" height="362" alt="Screenshot 2025-10-24 at 17 36 29" src="https://github.com/user-attachments/assets/94bb7196-2510-4038-831d-434ba7181d93" />

## Guide on nRF Connect docs

For more extensive guide to install requirements, follow steps from [this document](https://docs.nordicsemi.com/bundle/ncs-latest/page/nrf/installation/install_ncs.html). It provides installations steps from VSCode or command line. Please prefer installation via VSCode, as `nrfutil` may have issues installing Zigbee Add-On.

On step #3: `Install the nRF Connect SDK code and toolchain` please install toolchain version mentioned on top of this document. For SDK - please use installation via Git url and follow steps from `Install SDK` [above](https://github.com/ffenix113/zigbee_home/wiki/_new#short-summary-for-installation-via-vscode)

> Follow only steps up until, and including, SDK and toolchain installation. It is not necessary to follow subsequent steps, i.e. `Set up the command-line build environment` and `Alternative method: System-wide installation`.

## `nrfutil`
It is also (strongly) suggested to install `nrfutil`([link](https://www.nordicsemi.com/Products/Development-tools/nRF-Util/Download)) for future features and easier automatic management of the SDK/toolchains by this project.
