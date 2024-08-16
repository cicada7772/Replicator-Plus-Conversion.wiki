# Firmware
This guide uses klipper firmware.

BigTreeTech provides pre compiled images for the skr mini here:

https://github.com/bigtreetech/BIGTREETECH-SKR-mini-E3/raw/master/firmware/V3.0/Klipper/firmware-USB.bin

## Firmware Installation

1. Rename the `firmware-USB.bin` to `firmware.bin`<br/>
**Important:** If the file is not renamed, the bootloader will not be updated properly.
2. Copy the `firmware.bin` to the root directory of SD card (make sure SD card is in FAT32 format)
3. power off the SKR-mini-E3-V3.0
4. insert the microSD card
5. power on the SKR-mini-E3-V3.0
6. Wait at least 10 seconds, if the red led does not blink by then the SKR-mini-E3-V3.0 should be flashed

If you have any trouble try a different MicroSD card.

you can remove the SD card after or you can leave it in.

# Software setup
Install klipper however you want, I used KIAUH. Once klipper is installed place the `printer.cfg` file from this repo into your klipper install. Make sure to look it over and follow the klipper configuration reference where needed.