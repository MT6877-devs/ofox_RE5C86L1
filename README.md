# OrangeFox for realme P1 5G & Narzo 70 5G (`RE5C86L1`)

Experimental OrangeFox `fox_14.1` (`vendor_boot` v4, MT6877, virtual A/B, GKI `6.6.82`) recovery device tree for **RMX3870** (realme P1 5G) and **RMX3869** (Narzo 70 5G) on stock Android 15 `15.0.0.940(EX01)`.

Both models share the exact same stock `.940` `vendor_boot.img` SHA-256:
`d8cae282d4425621f29b6d3c0d132db17d7bc675ad9e6f1f1e4a7349ef830c9d`.

> **Safety Warning:** Always keep a stock `vendor_boot.img` backup and a tested restore route before flashing. This tree never builds or modifies `boot`, `init_boot`, `dtbo`, `lk`, `preloader`, or `super`.

## What's fixed on `fox_14.1`
- **Kept future-SPL decryption override (`PLATFORM_VERSION := 99` / `2099-12-31`)** requested for decryption testing, and updated `tools/verify.py` to accept it (while `tools/trustonic.patch` still verifies the real installed `.940` `/vendor/build.prop` `2025-10-01` patch level on device).
- **Removable storage (`twrp.flags` + `p1-media`):** Added `/external_sd` (`/dev/block/mmcblk0p1`) and `/usb_otg` (`/dev/block/sdd1`) with `ignoreblkid` (no `wipeingui`, no `sda`/`sdb` preloaders — enforced by `tools/verify.py`). Ported `/system/bin/p1-media` from [@ritam48's P1 5G TWRP](https://github.com/MT6877-devs/twrp_for_android_device_realme_P1-RMX3870IN-) to safely toggle `/sys/class/oplus_chg/usb/otg_switch` for USB-OTG (`p1-media usb enable` / `p1-media usb open` / `p1-media sd open`).
- **Touchscreen wake fix (`tools/touch.patch`):** Ported from [@ritam48's P1 5G TWRP](https://github.com/MT6877-devs/twrp_for_android_device_realme_P1-RMX3870IN-) (rebased cleanly for `fox_14.1` `gui/gui.cpp`, verified in `tools/verify.py`). Applied automatically by `tools/build.sh`.
- **FBE / Trustonic startup:** Set stock Trustonic/crypto props (`ro.hardware.gatekeeper=trustonic`, `ro.hardware.kmsetkey=trustonic`, `ro.vendor.mtk_trustonic_tee_support=1`, `ro.vendor.mtk_tee_gp_support=1`, `ro.crypto.volume.filenames_mode=aes-256-cts`) and `wait /dev/mobicore 5` before `chown`/`chmod` in `init.recovery.mt6877.rc`.
- **GitHub Actions OOM fix:** Raised runner swap ceiling to 12 GiB (when disk allows) and added `GOMEMLIMIT=10GiB` / `GOGC=50` to prevent `soong_build` from hitting OOM on 16 GiB runners (run `51359715155`).

## Build
Run from a clean OrangeFox `fox_14.1` checkout (or trigger the manual **OrangeFox RE5C86L1** workflow under Actions):

```sh
git clone -b fox_14.1 https://github.com/MT6877-devs/ofox_RE5C86L1.git device/realme/RE5C86L1
bash device/realme/RE5C86L1/tools/build.sh
```

`tools/pack.py` repacks only the named `recovery` fragment onto `prebuilt/vendor_boot.template` (preserving stock DTB, cmdline, 211 recovery modules, and 92 touch firmware files) and appends a verified AVB hash footer. Run `python3 tools/verify.py` for offline reference verification, or pass a built `vendor_boot.img` to validate everything before testing.

## Diagnostics
While booted into OrangeFox, collect read-only Trustonic/linker/FBE diagnostics over ADB without modifying storage:

```sh
adb shell sh < tools/narzo-report.sh
```

See [MT6877-devs](https://github.com/MT6877-devs) for the unified LineageOS 22.2 device, kernel, and vendor trees.
