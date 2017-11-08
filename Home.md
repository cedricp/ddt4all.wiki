Welcome to the ddt4all wiki!

# Introduction

DDT4all is a DDT2000 clone able to parse DDT2000's database, create/modify your own ECU parameters screens and connect to your vehicle with a cheap ELM327 cable.

# Recommended Hardware


* OBDLink SX (STN1110 chip)
* ELM327 USB (with original PIC18F25K80 chip)
* ELM327 Bluetooth (with original PIC18F25K80 chip)
* KW902 Bluetooth

# Connexion issues

* Linux : Check user rights to access serial port [Ubuntu](https://askubuntu.com/questions/58119/changing-permissions-on-serial-port)
* Windows :
  * Check serial drivers installation
  * Try to disable antivirus software

# How to access multimedia (CAN) bus

For connection to CAN2, connect your ELM CAN-L with OBD pin 13 and ELM CAN-H with OBD pin 12.
These ECUs are connected via CAN2: radio, navigation and multimedia interface.
Here is a extensive Russian blog on this topic:  https://www.drive2.ru/l/468057702971474426/

# Tutorials on youtube

[Scenic/Megane 2 Key programming](https://www.youtube.com/watch?v=Dxvs3uBBwFk)

[ddt4all key learning & Zedbull + EFfI Virginize](https://www.youtube.com/watch?v=rQrLJenjVHM)
