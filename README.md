# Experimental mainline 7.3.9 kernel for MT6765 / Xiaomi Redmi 9A / 9C

Branch `mainline-7.3` — экспериментальная ветка **Linux 7.3.9**
(kernel.org stable от 2026-12-14) для MediaTek MT6765 и Xiaomi Redmi 9A/9C
(`dandelion` / `blossom` / `angelican`).

> Для стабильного сервера используй ветку `main`: `4.19.325-cip137-st8-linux-unified`.
> Эта ветка не запускалась на реальном телефоне и несовместима с текущей
> загрузкой `debiani`/`debian-blossom` через LK + Android boot.img — ожидается
> загрузка через **uniLoader** (как в Alpican mainline).

## Как собрано

Workflow `.github/workflows/build-mainline.yml` скачивает с kernel.org тарбол
`linux-7.3.9.tar.xz` (SHA-256 закреплён), применяет
`patches/mainline-7.3.9-mt6765-xiaomi.patch.gz` и собирает
`Image.gz` + `mt6762g-xiaomi-dandelion.dtb` с `blossom_defconfig`.

Патч-сет представляет собой diff от чистого Linux 7.3.9 до дерева, собранного из:

- [haretic/android-kernel-mt6765-rabbitr1](https://github.com/haretic/android-kernel-mt6765-rabbitr1)
  (mainline 7.3.8 + поддержка MT6765 / Rabbit R1) с применённым
  инкрементальным stable-патчем 7.3.8 → 7.3.9 (конфликты в `mtk_crtc.c`,
  `mtk_dsi.c`, `fs/fs_struct.c` разрешены вручную);
- [SachaTending/linux-mt6765](https://github.com/SachaTending/linux-mt6765):
  `arch/arm64/boot/dts/mediatek/mt6762g-xiaomi-dandelion.dts`, `mt6765.dtsi`,
  `arch/arm64/configs/blossom_defconfig`, панель BOE FT8006S, SPI-тачскрины
  FT8006S/NT36xxx, драйверы `drivers/misc/{stp,wifi-fwdl,ccci-mini,consys-init}`
  и `include/linux/stp.h`.

## Артефакты

Успешная сборка публикует GitHub Release с тегом
`mainline-7.3.9-YYYYMMDD-HHMMSS-<sha>`:

- `Image.gz`
- `mt6762g-xiaomi-dandelion.dtb`
- `kernel.config`
- `SHA256SUMS`

## Ограничения

- Проверено: `blossom_defconfig`, DTS и сборка в CI; на железе не тестировалось.
- Hardware bring-up (Wi-Fi, дисплей, звук, зарядка/батарея, модем) не гарантируется.
- Для загрузки нужен mainline-совместимый загрузчик (uniLoader) и отдельный
  rootfs; инструкции по mainline есть в Alpican `Docs/mainline.md`.
