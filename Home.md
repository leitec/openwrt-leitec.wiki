Please see "Pages" for the index.

Binaries are available under ["releases."](https://github.com/leitec/openwrt-leitec/releases)

**Important:** This is not an official part of the OpenWRT project. Please submit bug reports to this project's issue tracker, not OpenWRT's. Thanks.

If you are wondering, "why fork instead of contributing?," it boils down to the fact that this is based on Attitude Adjustment, the stable release, and not the current development tree. This is mostly because I could not initially get the trunk to work on RT2880. I have contributed: trunk is now compatible, and the AR725W is now supported upstream.

The situation is a bit different for the other routers supported here, the three Linksys models. While trunk can technically now run on all of them (i.e. boots, has driver support), they run out of RAM doing even basic routing and wireless. Therefore, it makes sense to continue to provide this fork of 12.09, which can still manage basic functionality out of 16MB RAM.