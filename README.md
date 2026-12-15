# Linux 4.19.325-cip137-st8-linux-unified for Xiaomi Redmi 9A / 9C (MT6765)

Linux kernel tree for the Xiaomi Redmi 9A / 9C family (`blossom`, `dandelion`,
`angelican`, MT6762 / MT6765), based on
[99-blossom/kernel_xiaomi_blossom_linux](https://github.com/99-blossom/kernel_xiaomi_blossom_linux).
The tree is aimed at running a full Debian / systemd userland on the phone and
is used by [Faird1/debian-blossom](https://github.com/Faird1/debian-blossom) as its kernel.

The kernel version stays at **4.19.325** (the final 4.19.y point release) with
the `-cip137-st8` suffix and selected security / bug fixes from CIP v4.19.325-cip137
plus fixes from the active Redmi 9A Linux port. A mainline 7.x port exists for this SoC, but it does not
yet cover the hardware needed by a headless server (full connectivity, charger
and power management, sensors, etc.).

## Features

- **Server / containers**: systemd support, TUN, veth, bridge, macvlan, ipvlan,
  vxlan, cgroups v2 (memory, pids, devices, freezer, CPU, cpuset, blkio),
  namespaces, seccomp, BINFMT_MISC, PSI, overlayfs, FUSE, keys and BPF.
- **Battery / power**: SGM41513 and BQ2560X charger support, never-disable
  charge current control, hardware watchdog, device-tree CCI OPP frequency fix,
  suspend / display / PMIC key fixes, and guarded RTC capacity writes.
- **Networking**: full iptables / ip6tables / nftables / ebtables matching and
  target sets, NFLOG / LOG targets, ipset, conntrack helpers, BBR, CAKE,
  fq_codel, HTB/TBF traffic shaping, IPv6 tunnels, PPP/PPPoE, diag sockets.
- **Filesystems**: ext4, F2FS, exFAT, VFAT, NTFS, Btrfs, XFS, NFS client and
  server, CIFS/SMB, 9P, ISO9660 (Joliet), UDF, SquashFS, FUSE, overlayfs.
- **USB / wireless**: USB gadget configfs, ACM, USB serial adapters
  (CH341, CP210x, FTDI, PL2303, option), USB Ethernet, ath9k_htc, mt7601u,
  rt2800usb, Bluetooth USB / UART / RFCOMM / BNEP / HIDP / LE.
- **Security / hardening**: hardened usercopy, strong stack protector, strict
  kernel/module RWX, BPF JIT, unprivileged BPF disabled by default, Yama LSM
  (in addition to the base security framework), SysRq and debugfs.
  FORTIFY_SOURCE is not enabled because this 4.19 Kconfig disables it for
  clang builds.
- **Crypto**: XTS/CBC/CTS, GCM/CCM, ChaCha20/Poly1305, Serpent, Twofish,
  Camellia, Blowfish, CAST5/6, SHA-3, ECDH/DH and AF_ALG userspace APIs.

The expected options are tracked in [`.github/required-configs.txt`](.github/required-configs.txt)
and checked after every GitHub Actions build, so a dependency change cannot
silently drop an enabled feature.

## Releases and CI

Every push and pull request is built in GitHub Actions with clang; pushes to
`main` publish a GitHub Release containing:

- `Image`, `Image.gz`, `Image.gz-dtb`
- `mt6765.dtb`
- `kernel.config`
- `SHA256SUMS`

The release tag has the form `build-YYYYMMDD-HHMMSS-<sha>`.
[Faird1/debian-blossom](https://github.com/Faird1/debian-blossom) repacks this kernel into `boot.img` and combines it with the
Alpican boot base and its Debian rootfs.

## Building locally

```sh
make ARCH=arm64 blossom_linux_defconfig
make ARCH=arm64 -j"$(nproc)" \
  CC=clang CLANG_TRIPLE=aarch64-linux-gnu- CROSS_COMPILE=aarch64-linux-gnu-
```

Outputs land in `arch/arm64/boot/` (`Image`, `Image.gz`, `Image.gz-dtb`) and
`arch/arm64/boot/dts/mediatek/mt6765.dtb`.

## Flashing notes

- Back up the `boot`, `dtbo`, `lk`, `logo`, `vbmeta` and `nvdata` partitions
  before flashing anything.
- The kernel is normally flashed as part of a `debian-blossom` release; do not flash
  `boot.img` built for a different device or boot base.
- Keep a stock firmware / `mtkclient` recovery path available.

## Credits

- Base tree and hardware support: [99-blossom](https://github.com/99-blossom)
  and contributors (`knukima`, `Noctyde`, `xewvvi`, and others).
- Selected fixes and optimizations: [xiaomi-redmi-9a-linux](https://github.com/xiaomi-redmi-9a-linux/kernel_xiaomi_blossom_linux).
- Server defconfig and CI by Faird1.

Licensed under GPL-2.0 as inherited from the Linux kernel and vendor tree.
