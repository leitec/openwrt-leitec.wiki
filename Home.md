Please see "Pages" for the index.

Binaries are available under ["releases."](https://github.com/leitec/openwrt-leitec/releases)

**Important:** This is not an official part of the OpenWRT project. Please submit bug reports to this project's issue tracker, not OpenWRT's. Thanks.

If you are wondering, "why fork instead of contributing?," it boils down to the fact that this is based on Attitude Adjustment, the stable release, and not the current development tree. This is mostly because I could not initially get the trunk to work in RT2880. Trunk is now compatible, but I have not yet submitted support for any of the supported routers. In the meantime, since there is no alternative firmware for these boards it makes sense to provide this fork of a stable release.

Additionally, the models with only 16MB RAM are even trickier to work with in the trunk release, probably due to the newer kernel and utilities. They run out of RAM even faster. AA 12.09.1 provides a good-enough base for these routers, and is worlds better than the factory firmware.