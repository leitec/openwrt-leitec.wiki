Building on OS X requires installing several packages via MacPorts (or Homebrew, coming later), and creating a disk image to contain the source tree. The latter is required due to the fact that the default OS X filesystem is not case-sensitive.

These instructions are based on [http://www.doodle3d.com/help/building-open-wrt-os-x](http://www.doodle3d.com/help/building-open-wrt-os-x) and [http://www.acme-dot.com/building-openwrt-14-07-barrier-breaker-on-ubuntu-and-os-x/](http://www.acme-dot.com/building-openwrt-14-07-barrier-breaker-on-ubuntu-and-os-x/) and were tested on Mountain Lion and Yosemite.

Step zero, if you will, is installing XCode and its command-line tools, if you haven't yet. Then, [install MacPorts](https://www.macports.org/install.php).

Step one is to create and mount the disk image:

```
$ hdiutil create -size 20g -fs "Case-sensitive HFS+" -volname OpenWrt ~/OpenWrt.sparsebundle
$ open ~/OpenWrt.sparsebundle
```

Then, install the required packages via MacPorts:

```
$ sudo port install coreutils e2fsprogs ossp-uuid asciidoc bzip2 fastjar flex getopt gtk2 intltool jikes zlib openssl p5-extutils-makemaker python26 rsync ruby sdcc unzip gettext libxslt bison gawk autoconf wget gmake ncurses findutils
````

This may take a while. When done, you can clone the Git repository:

```
$ cd /Volumes/OpenWrt
$ git clone git://github.com/leitec/openwrt-leitec leitec
$ cd leitec
```

and proceed as with any other OpenWrt build:

```
$ make menuconfig
$ make -j2
```

Change `-j2` to `-j4` or whatever matches how many cores your machine has. The initial build will take a long time due to building `gcc` and the like. Subsequent builds (say, if you change configuration) will be much faster.