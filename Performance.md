One important difference between OpenWrt and the factory firmware (and DD-WRT, in the case of the AR670W) is that OpenWrt does not use hardware drivers provided by Ralink. This is partly because Ralink's own code would never meet the Linux kernel's quality standards and are written for old kernel versions. There's also the fact that it is either murkily "GPL" (i.e. found in a "GPL" tarball, but with no or conflicting licenses in the source files) or not at all (binaries), which means it can't legally be used in a third-party product like OpenWrt.

OpenWrt long ago moved away from using factory drivers to using in-tree Linux implementations and/or in-house drivers. The latter are often merged into the Linux kernel, a testament to the quality of the work. Having these open drivers is very important to development and allows unencumbered firmware distribution.

There is a very important caveat from the user's perspective, though. Router chipset manufacturers build in special accelerators into their chips and drivers. These are almost always proprietary and not documented, and so OpenWrt's drivers can't take advantage of them. So, while the factory firmware may use hardware NAT or some sort of accelerated software NAT, OpenWrt is using the Linux kernel's NAT implementation directly. This translates to slower _peak_ routing performance.

**This will only affect users whose Internet connections are fairly fast relative to the 100mbit Ethernet found in these models.** If your connection speed is below the benchmark numbers here you will have no slowdown switching to OpenWrt-leitec or mainline OpenWrt.

An iperf/jperf benchmark (see the [OpenWrt wiki](http://wiki.openwrt.org/inbox/benchmark.nat)) revealed some fairly large differences:

Factory firmware | OpenWrt-leitec AA r42647 | OpenWrt BB r42625 | CC r43586  | CC r43591
---------------- | ------------------------ | ------------------| -----------| ----------
90Mbit/sec       | 64Mbit/sec               | 45Mbit/sec        | 40Mbit/sec | 46Mbit/sec
