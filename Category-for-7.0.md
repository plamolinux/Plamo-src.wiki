  * 00_base
  * 01_minimum
  * 02_devel
    * 01_minimum/devel.txz はここに移動
    * 05_ext/devel2.txz のうち、明らかに開発用途のコマンド、ライブラリはこちら
  * 03_libs
    * 05 以降で使いそうなライブラリ
  * 04_x11
    * 今の 02_x11
  * 05_xclassics
    * 変化なし
  * 06_ext
    * WM環境で汎用的に使いそうなソフトウェア
    * 01に入れるようでもない CUI ツール
  * 07_xapps
    * 特定の WM に依存しない GUI Apps
    * firefox, thunderbird
  * 08_multimedia
    * マルチメディア系コマンド (比較的汎用的なライブラリは 03_libs でいいと思う)
  * 09_daemons
    * 01_network, 05_ext/network2.txz にあるような通常のデスクトップで使わないサーバ、デーモン
  * 10_xfce
  * 11_kde
  * 12_mate
  * 13_tex
  * 14_lof
  * 15_kernel
    * カーネルソースパッケージ

## 00_base 改革案
### 00 に残す
* aaa_base
* btrfs_progs
* bzip2
* coreutils
* dcron
* dhcp
* efibootmgr
* efivar
* etc
* findutils
* glibc
* gptfdisk
* grub
* hdsetup
* kbd
* kernel
* libgcc
* linux_pam
* lsb_release
* lvm2
* lzo
* ncurses
* net_tools
* network_configs
* os_prober
* readline
* sed
* shadow
* sudo
* sysvinit
* timezone
* xz
* zlib
* acl
* attr
* bash
* cracklib
* e2fsprogs
* gawk
* grep
* groff
* gzip
* iproute2
* kmod
* libcap
* libestr
* libfastjson
* libtirpc
* procps_ng
* rsyslog
* tar
* util_linux
* popt
* eudev
* psmisc
* libdrm
* libxkbdcommon
* libtsm

### 他へ
* at
* dialog
* dosfstools
* dump
* ed
* eject
* file
* less
* lilo
* logrotate
* nvi
* openbsd_inetd (09 へ)
* openssl
* openssl10
* pciutils
* pm_utils
* syslinux
* tcsh
* iputils
* openssh
* berleley_db (何かで00で必要だったかも...)
* inetutils
* vim

### 必要?
* extipl
* fbset
* hibernate_script
* microcode_ctl
* mlocate
* reiserfsprogs
* tcp_wrappers

### 廃止
* unicon_tools
