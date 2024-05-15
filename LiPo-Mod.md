# LiPo Mod
>* [Description](#description)
>* [What you need](#what-you-need)
>* [What does the mod do](#what-does-the-mod-do)
>* [Important configurations](#important-configurations)
>* [Examples](#examples)
>   * [On Wire](#on-wire)
>   * [On Battery](#on-battery)

<br><br>
## Description:
The LiPo Mod is designed for a "Pimoroni Pico Lipo". This makes the USBvalve always ready for use on the road. The advantage of the Pico LiPo is that the complete battery management is already on board (charger, full battery protection incl. overcharging and overdischarge). Simply connect the LiPo and charge it via the USB-C port.
Disadvantage of the Pico LiPo you need a 3.7V to 5V Stepup. 
<br><br>
## What you need:
- Pimoroni Pico Lipo.
- LiPo
- 3.7V to 5V StepUp (see BOM)
<br><br>
## What does the mod do?
- Operate USBvalve via battery.
- Show the charge status in the top line of the display.
<br><br>
## Important configurations:
To display the battery indicator correctly, the battery specifications in the firmware must be correct.<br>
The data can be obtained from the battery manufacturer.
```
float tbfa_full_battery = 4.2;  //<-- Voltage of the fully loaded Battery
float tbfa_empty_battery = 3.4; //<-- Secure Lowest Voltage of the Battery
```
<br><br>
## Examples:
### On Wire:
**When on USB-Wire the LiPo is chargin.**

Display output:
```
USBvalve         USB
--------------------
```
<br><br>
### On Battery:
**In use on LiPo.**

Display output:
```
USBvalve         55%
--------------------
```
