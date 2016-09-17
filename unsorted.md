This file contains unsorted information and ideas.


# Components

## 12 Aug 16

![img/ehajo_board_and_3x_gps_module.jpg](img/ehajo_board_and_3x_gps_module.jpg)

Today I received several components, which might or might not be used.

From left to right:

 - eHaJo Board LPC11U35: [Pinout Description](http://dokuwiki.ehajo.de/_detail/bausaetze:lpc11u35_breakout.png?id=bausaetze%3Alpc11u35-breakoutboard) [Schematic](http://dokuwiki.ehajo.de/_media/bausaetze:lpc-breakout_002-standard.pdf)
 - Mini GPS Module w/ Antenna PA6H/Ladybird-1 (MTK3339 Chipset):  [Datasheet](https://cdn-shop.adafruit.com/datasheets/GlobalTop-FGPMMOPA6H-Datasheet-V0A.pdf), [Command Set](http://www.adafruit.com/datasheets/PMTK_A11.pdf)
 - UBlox PAM-7Q-0 GPS-Modul: [Datasheet](https://www.u-blox.com/sites/default/files/PAM-7Q_DataSheet_%28UBX-13002455%29.pdf), [u-blox-7 protocol specification](https://www.u-blox.com/sites/default/files/products/documents/u-blox7-V14_ReceiverDescrProtSpec_%28GPS.G7-SW-12001%29_Public.pdf)
 - VK2828U7G5LF GPS Module: [Datasheet](https://github.com/CainZ/V.KEL-GPS/blob/master/VK2828U7G5LF%20Data%20Sheet%2020150902.pdf)

All GPS modules include the antenna. VK2828U7G5LF comes with a fitting cable .

# 15 Aug 16

Received another GPS receiver with external antenna and backup battery: Ublox NEO-6M GPS Module
[Datasheet](https://www.u-blox.com/sites/default/files/products/documents/NEO-6_DataSheet_%28GPS.G6-HW-09005%29.pdf)

# GPX file format

[http://www.topografix.com/gpx/1/1/](http://www.topografix.com/gpx/1/1/)
[https://en.wikipedia.org/wiki/GPSBabel](https://en.wikipedia.org/wiki/GPSBabel)

# Format SD Card under Ubuntu

```
sudo parted /dev/sdc mklabel msdos
sudo parted /dev/sdc 'mkpart primary fat32 1MB -1MB'
lsblk  # to find /dev/sdc1
sudo mkfs -t vfat -n MSDOS -F 32 /dev/sdb1
```
