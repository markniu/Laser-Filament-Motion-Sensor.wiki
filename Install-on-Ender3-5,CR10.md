
## Install software for filament sensor on control board

## Burn Bootloader
 
![](https://gitee.com/markyue/pandapi_wiki/raw/master/imges/filament/brun_boot.jpg)

Install USBasp driver [Zadig](https://zadig.akeo.ie/)

 We need to add board info for the Sanguino board used in the Ender-3 to the Arduino software. Navigate to the Arduino preferences from the menu bar and paste the following URL into the "Additional Boards Manager URLs" section https://raw.githubusercontent.com/Lauszus/Sanguino/master/package_lauszus_sanguino_index.json  Board URL Location

## Flash firmware

1. download the stock firmware. for example ender3 https://github.com/Creality3DPrinting/Ender-3

2. Enable filament runout sensor in Configuration.h

`#define FILAMENT_RUNOUT_SENSOR`

3. Define filament runout sensor pin in pins_MELZI_CREALITY.h

`#define FIL_RUNOUT_PIN  5`

4. Connect your printer to your PC with usb line.

5. Click the forward arrow in the top left of the Arduino IDE. This will compile and upload the firmware

about more you can refer to [Firmware Flash Guide](https://github.com/Jonathan-F-Bell/Ender-3-Ultimate/blob/master/Guides/Firmware-Flash-Guide.md)

6. Check if the filament pin works by send gcode command `M119`
```c
Reporting endstop status
x_min: TRIGGERED
y_min: TRIGGERED
z_min: TRIGGERED
filament: TRIGGERED
ok
```

## not finish