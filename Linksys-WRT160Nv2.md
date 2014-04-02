The Linksys WRT160Nv2 is a previously-unsupported RT2880-based router sandwiched between the Broadcom-based (and well-supported) v1 and v3 editions. It was apparently the subject of much heartache a few years ago, when it was newer, as none of the alternative firmwares supported it. The factory firmware is similarly bad to other RT2880 routers, and has known security problems.

### OpenWRT status

Fortunately, all of the hardware on the WRT160Nv2 is supported by OpenWRT 12.09. This fork supports the router, with the usual limitations for boards with only 16MB RAM. After some initial problems, it is now possible to flash OpenWRT-leitec from the factory firmware web interface.

### Tech Specs

- **CPU:** Ralink RT2880 SoC at 266MHz
- **RAM:** 16MB
- **Flash:** 4MB
- **Ethernet:** 100Mbit on a 5-port RTL8306 switch
- **Wireless:** Ralink RT2872, 802.11n 2.4GHz
- **Expansion:** None
- **JTAG:** Possible but unknown
- **Serial:** 115200bps (unlike most RT2880 boards), Linux sees as ttyS1

### Factory firmware flash map

The flash is apparently mapped at `0xBF000000`. It is mapped at other addresses, but u-Boot won't do erase or write unless the `0xBF000000` base is used. As with the other routers, make sure to not unprotect, erase or otherwise touch the u-Boot partition from `0xBF000000-0xBF040000` to avoid bricking the device.

```
0x000000 - 0x040000 Bootloader
    0x33990 u-Boot environment
    0x3EA00 ASCII defaults (WPS PIN, MAC address)
    0x3FE00 RT2872 EEPROM data

0x040000 - 0x3f0000 Kernel
    0xE2464 Rootfs
0x3f0000 - 0x400000 nvram
```

### Firmware notes

Compared with the Gemtek-based routers supported by this fork, the WRT160Nv2 has a smaller u-Boot partition but makes up for it with the 64k nvram partition at the end. u-Boot actually seems to reference it and verifies the checksum, so we can't erase it like on the WRT100/110 and AR725W. But again, since the u-Boot partition is 64k smaller, the total amount of usable space is the same.