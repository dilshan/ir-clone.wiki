The IR Cloner board uses both surface-mounted and through-hole type components. To minimize soldering difficulties, we recommended soldering all the SMD components at the beginning.

The most recommended soldering order lists in below:

1. Solder the STM8S003F3 microcontroller.
2. Solder all SMD capacitors.
3. Solder all the SMD resistors except _RN201_ (22K × 4 resistor network).
4. Connect ST-Link/V2 programmer to the PCB and [flash the microcontroller](Firmware)
5. Solder _RN201_ (22K × 4 resistor network).
6. Solder the _U101_ (AMS1117-3.3) voltage regulator and MMBT3904 transistors.
7. Solder the 2.54mm, 8-pin IC base to _U302_. 
8. Solder all through-hole-type resistors and capacitors.
9. Solder _U301_ (TSOP1838) IR sensor, _D302_ 3mm status LED and _D301_ IR LED.
10. Solder 6mm tactile switch.
11. Solder the _J102_, _J202_, _JP101_, and _JP202_ - 2.54mm pin headers and the _J101_ screw terminal.

All the above soldering steps are clearly shown in the [video available here](https://youtu.be/PBt0_21yzKo).