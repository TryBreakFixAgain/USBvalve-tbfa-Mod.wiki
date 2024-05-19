# ESP01-Server Mod
>* [Description](#description)
>* [What you need](#what-you-need)
>* [What does the mod do](#what-does-the-mod-do)
>* [Portal configurations](#portal-configurations)
>* [Customising the ESP01 firmware](#customising-the-esp01-firmware)
>* [ESP01 flashing](#esp01-flashing)
<br><br>
## Description:
The ESP01-Server Mod uses an ESP01 (ESP8266) to enable serial output via HTML.<br>
Unfortunately the RAM of the PicoW is not sufficient to run USBvalve incl. server on it.<br>
To use the mod you need an additional ESP01 and the firmware ESP01-Server.
<br><br>
## What you need:
- ESP01 (ESP8266), the mapping can be found in the "readme".
- Pushbutton
<br><br>
## What does the mod do?
**On Pico:**
- Enable serial communication on PIN 8/9.
- Output IP on Display when ESP01 is ready.

**On ESP01:**
- Provides a website with the output
- Provides a config portal for WiFi settings at push button.
- Supports AccessPoint and network integration.
- Default is AccessPoint at 192.168.42.1 SSID USBvalve.
<br><br>
## Portal configurations:
To open the configuration portal, press the button connected to GPIO0.<br>
After a short time you will find the WiFi SSID USBvalveConfig,<br>
onnect to it and go to http://192.168.42.1 in the browser.<br> 
<br><br>
**Connect to the existing network:**<br>
Enter the SSID and password of your WiFi network.<br>
The USBvalve will then obtain an IP via your DHCP.<br>
<br>
**If you want to assign a static IP to the USBvalve:**<br>
Select Static IP -> Type -> "Use static IP for existing Network"<br>
and enter the desired IP and gateway.<br>
Finally, click on Save. The ESP01 will then restart with the new settings.<br>
<br><br>
**Change the SSID and set a password for the AccesPoint mode:**<br>
Enter an SSID and password of your choice.  <br>
Select Static IP -> Type -> "Use static IP for AccessPoint"<br>
and enter the desired IP and gateway.<br>
Finally, click on Save. The ESP01 will then restart with the new settings.
<br><br>
## Customising the ESP01 firmware:
The ESP01 firmware for Arduino IDE can be found in the ESP01 server folder.<br>
At the moment it is not well documented due to lack of time.<br>
**Instructions on how to flash an ESP01 (ESP8266) with the Arduino IDE can be found much better on the net than I could describe.**<br><br>
I use a 3.3V optimised FTDI
<br><br>
## ESP01 flashing:
You can find a compiled version of the firmware in the folder firmware -> ESP01-Server.<br>
There are several ways to flash an ESP01.<br>
You can use an FTDI, an Arduino or a USB flasher.<br><br>
**Detailed instructions can be found on the Internet.**<br><br>
I use a 3.3V optimised FTDI and the "Flash Download Tools" from ESPRESSIF.
<br><br>
Please understand that I am not writing my own instructions for this, there are so many ways and so many instructions, I can't do any better.<br><br>