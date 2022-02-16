To transfer captured recordings to the  PC, the user needs to get a memory dump of the EEPROM as a binary file. The most convenient way to get this done is using a USB EEPROM programmer. To accomplish this, we use the commonly available [CH341A based USB programmer](https://s.click.aliexpress.com/e/_As688x) to read and write EEPROM. 

The steps which we carried out in our testing environment are listed below. These steps can apply to most Linux terminals and CH341A based programmers.

1. Remove EEPROM from the IR Clone PCB and plug it into the CH341A programmer.
2. Connect the programmer to the host terminal.
3. Issue `ch341eeprom -v -s 24c32 -r ./irclone-eeprom.bin`
4. Open `irclone-eeprom.bin` from the _IR Cloner_ software or use the [sample Python script](https://github.com/dilshan/ir-clone/blob/main/python-test/ir-remote-eeprom-map.py) available in this repository.

The above example uses the _ch341eeprom_ application to read and write the EEPROM via the CH341A programmer. This application was available to download at the https://github.com/command-tab/ch341eeprom. A _ch341eeprom_ is an open-source application. All the build instructions are provided in the [ch341eeprom repository](https://github.com/command-tab/ch341eeprom). 