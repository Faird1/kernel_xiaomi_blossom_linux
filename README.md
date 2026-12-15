# Experimental mainline 7.3.9 kernel for MT6765 / Xiaomi Redmi 9A / 9C

Branch `mainline-7.3` is an experimental **Linux 7.3.9** branch
(kernel.org stable from 2026-12-14) for MediaTek MT6765 and Xiaomi Redmi 9A / 9C
(`dandelion` / `blossom` / `angelican`).

> For a stable server kernel, use the `main` branch: `4.19.325-cip137-st8-linux-unified`.
> This branch has not been booted on real hardware and is not compatible with the
> current `debian-blossom` boot flow via LK + Android `boot.img` — it is expected
> to boot via **uniLoader** (as in Alpican mainline).

## How it is built

The `.github/workflows/build-mainline.yml` workflow downloads the `linux-7.3.9.tar.xz`
tarball from kernel.org (SHA-256 pinned), applies
`patches/mainline-7.3.9-mt6765-xiaomi.patch.gz`, and builds
`Image.gz` + `mt6762g-xiaomi-dandelion.dtb` using `blossom_defconfig`.

The patch set is a diff from vanilla Linux 7.3.9 to a tree assembled from:

- [haretic/android-kernel-mt6765-rabbitr1](https://github.com/haretic/android-kernel-mt6765-rabbitr1)
  (mainline 7.3.8 + MT6765 / Rabbit R1 support) with the incremental 7.3.8 → 7.3.9
  stable patch applied (conflicts in `mtk_crtc.c`, `mtk_dsi.c`, and
  `fs/fs_struct.c` resolved manually);
- [SachaTending/linux-mt6765](https://github.com/SachaTending/linux-mt6765):
  `arch/arm64/boot/dts/mediatek/mt6762g-xiaomi-dandelion.dts`, `mt6765.dtsi`,
  `arch/arm64/configs/blossom_defconfig`, BOE FT8006S display panel,
  FT8006S/NT36xxx SPI touchscreens, `drivers/misc/{stp,wifi-fwdl,ccci-mini,consys-init}`,
  and `include/linux/stp.h`.

## Artifacts

A successful build publishes a GitHub Release tagged
`mainline-7.3.9-YYYYMMDD-HHMMSS-<sha>` containing:

- `Image.gz`
- `mt6762g-xiaomi-dandelion.dtb`
- `kernel.config`
- `SHA256SUMS`

## Limitations

- Verified: `blossom_defconfig`, DTS, and CI build only; not tested on hardware.
- Hardware bring-up (Wi-Fi, display, audio, charging/battery, modem) is not guaranteed.
- Booting requires a mainline-compatible bootloader (`uniLoader`) and a separate
  rootfs; see Alpican's `Docs/mainline.md` for mainline instructions.
