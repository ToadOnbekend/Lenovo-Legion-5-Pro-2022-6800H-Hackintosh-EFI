# Lenovo Legion 5 Pro 2022 6800H Hackintosh EFI
<img src="HackintoshLegion.jpg" alt="MacOS 15 running on Lenovo Legion" width="600"/>

I have built an EFI allowing my Legion 5 Pro 2022 (6800H) to boot in MacOS Sequoia (15).

# Disclaimer
This EFI is only for the ```Lenovo Legion 5 Pro 2022 (6800H, with RTX 3070)``` also know as: ```Legion 5 Pro 16ARH7H```. I am __NOT__ responsible for any harm you cause to your device.

# Working
This list only lists working features, features not listed are either not working or not tested.
 - [x] Screen (165Hz and other lower options) + 1 HiDPI option
 - [x] Keyboard
 - [x] Touch pad
 - [x] USB ports + USB-C ports
 - [x] Ethernet
 - [x] Metal 3 acceleration (Radeon 680m only, requires: [Radeonized](https://github.com/FranciumOS-org/Radeonized))
 - [x] WiFi (Requires: [itlwm](https://github.com/OpenIntelWireless/itlwm))
 - [x] Integrated camera
 - [x] Bluetooth
 - [x] Sound on: Internal speakers + AUX
 - [x] Microphone, also on AUX
 - [x] Apple account
 - [X] Battery readings + use laptop on battery
 
 # Note
 - Use \'Hybrid Graphics\' option in bios, the dGPU will not work and is disabled using ```SSDT-NoHybGfx.aml```.
 - Install Radeonized after MacOS is installed. Disable ```RembrandtGPU.kext``` and enable ```SSDT-GPU-SPOOF.aml``` before installing. You must disable ```SSDT-GPU-SPOOF.aml``` after installing to let Radeonized work.
 - Install [HeliPort](https://openintelwireless.github.io/HeliPort/) inside MacOS to get WiFi working. 
 - Edit the ```config.plist``` with your own: Serial, ROM, etc. You could use: [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and replace the multiple \'X\'-es found under ```PlatformInfo```. 
 - Raise iGPU's video memory in bios to 4 GB or higher (use: [Smokeless UMAF](https://github.com/DavidS95/Smokeless_UMAF) to raise to 8GB).
 - To control the 6800H CPU, install: [AMD Power Gadget](https://github.com/trulyspinach/SMCAMDProcessor) after installing MacOS.


