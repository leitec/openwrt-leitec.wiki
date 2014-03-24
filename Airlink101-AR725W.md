The Airlink101 AR725W is a 802.11n router from about 2008. It notably supports the 5.8GHz band on channels that do not require DFS.

### OpenWRT status

This fork is stable and almost fully functional on the AR725W. The hardware components are well-supported in Attitude Adjustment.

### Tech Specs

* **CPU:** Ralink RT2880 SoC (MIPS 4KEc) at 266MHz
* **RAM:** 32MB
* **Flash:** 4MB
* **Ethernet:** 100Mbit on a 5-port IP175E switch
* **Wireless:** Ralink RT2872, supports 2.4GHz and 5.8GHz
* **Expansion:** None
* **JTAG:** No idea
* **Serial:** 57600bps, Linux sees as ttyS1

### Factory firmware flash map

The flash is mapped at `0xBC400000`.

```
0x000000 - 0x050000 uBoot
    0x30000 uBoot environment variables
    0x40000 RT2872 EEPROM data
    0x40004 MAC address

0x050000 - 0x130000 Linux Kernel
0x130000 - 0x390000 RootFS
0x390000 - 0x3e0000 LANGUAGE_PACK
0x3e0000 - 0x3f0000 NVRAM
0x3f0000 - 0x400000 NVRAM_FACTORY
```

### Firmware info

The bootloader expects a uImage kernel at `0xBC450000`. Alternatively, it can load an image via its TFTP _client_ (i.e. a PC is the server). It understands both gzip and LZMA compressed kernels. Anything beyond that is specific to the firmware installed.

**Factory firmware:** The Linux 2.4 kernel loads a squashfs v3 filesystem. Settings are kept via the `NVRAM` partition. Some settings are always overwritten at boot. Notably, even with the setting committed, the router re-enables WPS after a reboot.

The `NVRAM_FACTORY` partition is a bit of a mystery. There is little there and it is seemingly not related to the factory defaults. I have erased both the `NVRAM` and `NVRAM_FACTORY` partitions without problems. The firmware recreates `NVRAM` at boot time or with `nvram restore`. The `LANGUAGE_PACK` partition is a bit of a mystery as well. It is erased when flashing a new image via the firmware's web or TFTP interfaces. I have so far not seen any data in there. This is thus an upper limit on size when flashing new images via the web or TFTP interfaces.

Both the web and TFTP interfaces require an image with the Gemtek header.

**OpenWRT:** The OpenWRT port uses only the `kernel` and `rootfs` partitions to allow for more room. The kernel fits into the same sized partition (896k), although this should be easily changed. The system automatically creates a subpartition `rootfs_data` as is standard with OpenWRT. This contains the JFFS2 read-write overlay. This stretches from the first aligned block after the squashfs v4 `rootfs` to the end of the flash. There is an additional defined partition `firmware` that is the entire space from `kernel` to the end, for easy firmware upgrades via `sysupgrade`.

The current trunk version does away with the distinction between ``kernel`` and ``rootfs`` entirely and uses a single `firmware` partition. The system automatically find the squashfs root.

### Serial port connection

The serial port is connected at J6 on the board.
```
    (   ) (RXD) (   ) (   ) (TXD) <
          (   ) (GND) (   ) (VCC)
```