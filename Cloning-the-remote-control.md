To clone or record IR signals, follow the steps given in below:

1. Connect 24C32/24LC32 EEPROM, 4×4 matrix keypad, and power source to the IR Clone module.
2. [Based on the power source change _JP101_ jumper](Wiring-layouts).
3. Close _JP202_ jumper.

![JP202 Jumper](images/jp202-jumper.jpg)

4. Turn on the power supply unit.
5. Press one of the switches on the 4×4 matrix keypad. The status LED (_D302_) activates to indicate the capturing progress.
6. Now press the appropriate button of the remote control, which needs to copy into the cloning module.
7. Wait until the status LED turns off.
8. Repeat the same procedure from steps 4 to 6 to capture the rest of the remote control buttons. 
9. After completing the capturing process open the _JP202_ jumper to switch the system into the playback mode.

**Note:** To stop any ongoing capturing process, press the _SW201_ (Cancel) button in the IR Clone module.
