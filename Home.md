Welcome to the MainsailOS wiki!

[Mile high overview]

Getting started with MainsailOS

0. Download latest mainsailos_x_y_z.img.zip
1. Flash microSD card with MainsailOS (BalenaEtcher is recommended)
2. [Optional] Configure mainsailos-wpa-supplicant.txt (this is in the boot partition of the SD card. You may need to reinsert the microSD card to see it)
3. Boot Pi with MainsailOS microSD card
4. Wire your MCU board(s) to the Raspberry Pi
5. SSH into mainsailos.local or find the IP address of the Raspberry Pi username: pi password: raspberry
6. Flash boards with Klipper (make menuconfig) https://www.klipper3d.org/Installation.html#building-and-flashing-the-micro-controller
7. Create/place printer.cfg in the ~/klipper_config directory. https://www.klipper3d.org/Installation.html#configuring-klipper
8. Add the following config options to your printer.cfg

[virtual_sdcard]

path: ~/gcode_files

[pause_resume]

[display_status]


9. Add mainsail specific macro to printer config https://github.com/meteyou/mainsail/blob/master/docs/macros.md
10. Reboot Raspberry Pi