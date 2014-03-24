**CPU:** Ralink RT2880 SoC (MIPS 4KEc) at 266MHz

**RAM:** 32MB

**Flash:** 4MB, factory mapped:
    0x000000 - 0x050000 uBoot (MAC address and RT2872 firmware at 0x40000)
    0x050000 - 0x130000 Linux Kernel
    0x130000 - 0x390000 RootFS
    0x390000 - 0x3e0000 LANGUAGE_PACK
    0x3e0000 - 0x3f0000 NVRAM
    0x3f0000 - 0x400000 NVRAM_FACTORY
    Note: the base address in u-Boot is 0xBC400000.
**Ethernet:** 100Mbit on a 5-port IP175E switch
**Wireless:** Ralink RT2872 with 2.4 and 5.8GHz N support, but only one radio
Expansion: None
**JTAG:** No idea
**Serial:** 57600bps, J6 on the board (unpopulated)

        (   ) (RXD) (   ) (   ) (TXD) <
              (   ) (GND) (   ) (VCC)