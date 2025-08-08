# open-dyson-battery
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Open source implementation of Dyson cordless vacuum cleaner battery firmware.

## DISCLAIMER

This project is created for purely educational purposes.
Li-ion batteries are high energy devices that may catch fire or explode 
if mishandled.
Review the code and use it at your own risk.

## Features

Current status of firmware is 'proof of concept'.

Implemented features:
 * Basic button handling. Turn on/off.
 * Charging (without temperature monitoring)
 * Stop charging by voltage monitoring of each cell.
 * Stop operation if voltage of any of the cells is dropped below limit.
 * Basic LED indication (charging, operation)

## TODO

 * Temperature monitoring (external and internal thermistors)
 * Show charge state with LED
 * Show level of cells unbalance with LED

## Build

On arch linux the following packages are needed:
 * [microchip-mplabx-bin 6.20](https://aur.archlinux.org/packages/microchip-mplabx-bin)
 * [microchip-mplabxc8-bin 3.00](https://aur.archlinux.org/packages/microchip-mplabxc8-bin)

Please note that Microchip dropped support for PICkit3 in the latest mplab version. Version 6.20 still has the support.
Alternatively the original PICkit3 software with wine can be used for flashing: https://appdb.winehq.org/objectManager.php?sClass=version&iId=42333&iTestingId=115396

When everything is installed the build process is straight forward:
```
make
make flash
```

## Hardware
All older Dyson batteries are based on pic16lf1847 microcontroller with
ISL94208 battery controller.
Both ICs have excellent documentation from the manufacture.

### Dyson V6 battery
Reverse engineered schematic of v6 battery with marking 188002 on the board.
[![v6 schematic](hw/docs/original_bms_v6_188002.svg)](hw/docs/original_bms_v6_188002.svg)

### Dyson V8 battery
This is pretty much the same as v6 with some minor changes.
Reverse engineered schematic of v8 battery with marking 180207 on the board.
[![v8 schematic](hw/docs/original_bms_v8_180207.svg)](hw/docs/original_bms_v8_180207.svg)

## Contributing

Pull requests for new features, bug fixes, and suggestions are welcome!

## License
[MIT](LICENSE)


