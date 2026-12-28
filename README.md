# SmartBMS Extender – Bluetooth range extender for JK, DALY and JBD BMS

<!-- release:start -->
**Latest release: 1.2.1** (28 December 2026) - [release notes](CHANGELOG.md)

**[Install the firmware from your browser on www.ScanLabs.it](https://www.scanlabs.it/install/smartbms-extender/)**<br>
Connect the board with a USB data cable, choose its type and press **Install**: no flashing tool needed. Use Chrome or Edge on a computer.
It is a complete installation and erases the settings.

**All ScanLabs firmware and web installers:** [www.scanlabs.it/downloads](https://www.scanlabs.it/downloads/)<br>
**Web sites:** [www.ScanLabs.it](https://www.scanlabs.it) - [SmartBMS.it](https://www.smartbms.it)
<!-- release:end -->

Extends the Bluetooth Low Energy range of your BMS, so you can check the battery tens of meters farther away.
An ESP32 board connects to the BMS, and the usual app on your phone connects to the board. No wiring to the BMS.

> This repository contains only the public material: ready-to-flash firmware, release notes and
> documentation. The source code is not published. See [LICENSE.md](LICENSE.md) before use.

## Features

- One **JK**, **DALY** or **JBD** BMS and one app at a time
- Works with the original BMS app: the board presents itself with the name and the services of your BMS
- BMS search and choice from a web page, no display needed
- Starts by itself after a power cycle
- Optional connection to an existing Wi-Fi network
- Status and error log on the serial port

The distance you gain depends on walls, metal and the position of the board, which must be within range of the BMS.

## Supported hardware

| Firmware | Board |
|---|---|
| `node` | ESP32 NodeMCU-32 (ESP32-WROOM-32), no display |

## Install

- **Browser (recommended):** https://www.scanlabs.it/install/smartbms-extender/ with Chrome or Edge on a computer.
- **esptool / other flashers:** files in [firmware/](firmware/), see [firmware/README.md](firmware/README.md).

A complete installation erases the settings. To keep them, use the `/update` page of the board.

## After the installation

The board restarts and opens its own Wi-Fi access point, **SmartBMS-Ext-xxxx**.

- Close the BMS app on every phone: a connected BMS cannot be found.
- Connect to the access point and open **http://192.168.4.1**, then press **Search** and choose your BMS.
- The board restarts as a repeater. Open the BMS app and connect as usual.
- Optional: in **Wi-Fi network** connect the board to your own network. Change the default password (**admin**) in the `/update` page.
- The access point turns off after 5 minutes without use. Press **BOOT** on the board to turn it on again.
- A complete installation **erases the settings**. To keep them, use the `/update` page of the board.

## Disclaimer

SmartBMS Extender is a ScanLabs **DIY (Do It Yourself)** project, provided free of charge and **without any warranty**:
**use it entirely at your own risk**. Full terms in [LICENSE.md](LICENSE.md).

JK / Jikong, DALY and JBD are trademarks of their respective owners. This project is not affiliated with or endorsed by them.

© 2026 ScanLabs Eng. – www.ScanLabs.it – www.SmartBMS.it
