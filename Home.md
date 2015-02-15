Please see "Pages" for the index.

**Important:** This is not an official part of the OpenWrt project. Please submit bug reports to this project's issue tracker, not OpenWrt's. Thanks.

**Very important:** Please be aware that many of these routers don't have good recovery mechanisms without using the serial console, which requires soldering on everything but the AR670W. The provided binaries should work, but I make no guarantees.

This fork currently exists because Attitude Adjustment is the last release that can provide basic routing functions on RT2880 boards with only 16MB. Those would be the WRT100, WRT110 and WRT160N v2. For the AR670W and AR725W I recommend going with the upstream trunk release or Barrier Breaker (in the case of the AR725W).

Basic build instructions can be found in the wiki index. Please see also the [First Login](http://wiki.openwrt.org/doc/howto/firstlogin) page on the OpenWrt wiki. A user has also created a guide for newbies at [his blog, jakko.me](https://jakko.me/setting-up-openwrt-on-a-wrt110-and-other-ralink-based-routers/).

There is also the OpenWrt [buildroot usage guide](http://wiki.openwrt.org/doc/howto/build).

**New:** experimental binaries (including a few packages) are available: [http://staticky.com/dl/openwrt-leitec/12.09.1/ramips/rt288x/](http://staticky.com/dl/openwrt-leitec/12.09.1/ramips/rt288x/)