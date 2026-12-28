# Changelog

## 1.2.1 - 2026-12-28

- Minor bug fix

## 1.2.0 - 2026-12-26

- New: ScanLabs Engineering references on the web pages (page titles and footer)
- New: option Name with "Rep-", off by default: the repeater is listed as Rep-<BMS name>, to tell it from the real BMS on Android
- New: the page and the serial log show the name, the address and the advertising packets as the apps see them
- Changed: the link to the BMS is closed only after 16 s without signal (it was 6 s)
- Changed: when the chosen BMS cannot be read, the board tries up to 3 times before reporting the error
- Changed: the BMS is disconnected before the restart that follows a firmware update

## 1.1.0 - 2026-12-23

- New: optional connection to an existing Wi-Fi network; from there the commands ask for the password
- New: every choice shows its progress step by step, with the reason when it does not succeed
- New: status, events and errors are always sent on the serial port (115200)
- Changed: choosing and forgetting a BMS no longer use the confirmation window of the browser

## 1.0.0 - 2026-12-23

- New: Bluetooth repeater for JK, DALY and JBD BMS on an ESP32 NodeMCU board without display
- New: search and choice of the BMS from a web page; the repeater starts by itself, also after a power cycle
- New: the link to the BMS stays silent while an app is connected
- New: firmware update from the web page
