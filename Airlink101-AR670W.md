The Airlink101 AR670W is a 802.11n router.

### OpenWrt status

This fork is stable and fully functional on the AR670W. The hardware components are well-supported in Attitude Adjustment.

Support in the trunk and Barrier Breaker releases is possible, but due to some odd design choices it is not so easy to integrate cleanly. I have thus not yet contributed any patches for it.

### Tech Specs

* **CPU:** Ralink RT2880 SoC (MIPS 4KEc) at 266MHz
* **RAM:** 32MB
* **Flash:** 4MB
* **Ethernet:** 100Mbit on a 5-port IP175C switch
* **Wireless:** Ralink RT2872
* **Expansion:** mini-PCI header, unpopulated
* **JTAG:** yes, unpopulated
* **Serial:** 57600bps, populated, Linux sees as ttyS1

### Factory firmware flash map

### Firmware info

For some reason, the designers decided to make u-Boot load the kernel image directly rather than using an uImage. It actually looks like there is a static uImage compiled in, and it just fudges it while booting. The main problem with this is that we don't have a very good way to make sure `sysupgrade` is dealing with a good image. I made it just check for an LZMA header, which is better than nothing.

This, by the way, is also why support in trunk is tricky, because the `mtd` split code used to determine the `rootfs` partition boundaries fails without a way to determine where the compressed kernel image ends. We thus have to use static partitions as in this version of OpenWrt.

### u-Boot

Another annoying quirk is that u-Boot is further limited and doesn't have a way to drop into a command prompt (or none that I have found). It does, however, feature a HTTP recovery mechanism triggered by the reset button or a key at the serial console that was very helpful while testing.