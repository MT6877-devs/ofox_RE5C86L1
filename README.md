# OrangeFox for realme P1 5G & Narzo 70 5G (`RE5C86L1`)

Experimental OrangeFox `fox_14.1` (`vendor_boot` v4, MT6877, virtual A/B, GKI `6.6.82`) recovery device tree for **RMX3870** (realme P1 5G) and **RMX3869** (Narzo 70 5G) on stock Android 15 `15.0.0.940(EX01)`.

Both models share the exact same stock `.940` `vendor_boot.img` SHA-256:
`d8cae282d4425621f29b6d3c0d132db17d7bc675ad9e6f1f1e4a7349ef830c9d`.

> **Safety Warning:** Always keep a stock `vendor_boot.img` backup and a tested restore route before flashing. This tree never builds or modifies `boot`, `init_boot`, `dtbo`, `lk`, `preloader`, or `super`.

## What's fixed on `fox_14.1`
- **Matched stock `.940` Android 15 / `2025-10-01` SPL & `ro.board.api_level=30`:** Switched from `99`/`2099-12-31` to exact stock `.940` values (`PLATFORM_VERSION := 15`, `2025-10-01`) and set `BOARD_SHIPPING_API_LEVEL := 30` / `BOARD_API_LEVEL := 30` so `keymint@3.0-service.trustonic_norkp` does not try to register `IRemotelyProvisionedComponent/default` and SIGABRT (enforced by `tools/verify.py`).
- **Removable storage (`twrp.flags` + `p1-media`):** Added `/external_sd` (`/dev/block/mmcblk0p1`) and `/usb_otg` (`/dev/block/sdd1`) **without** `ignoreblkid` (combining `auto` + `ignoreblkid` skips `Check_FS_Type()` in `fox_14.1` and causes `mount(..., "auto", ...)` -> `ENODEV`; guarded in `tools/verify.py`). Fixed `p1-media` to stop requiring the missing `ro.twrp.boot=1` prop on OrangeFox `fox_14.1` (checks `ro.twrp.fastbootd != 1`, `RE5C86L1`, `mt6877`).
- **FBE / Trustonic startup:** Set stock Trustonic/crypto props, `wait /dev/mobicore 5`, and added missing stock `.drbin`s (`05120000...0000.drbin`, `05160000...0000.drbin`) to `init.recovery.mt6877.rc`. Fixed `tools/trustonic.patch` to accept stock `ossi`/`k6877v1_64`, mount `/odm` alongside `/vendor` (fixes `manifest_dsds.xml` `ELOOP -40` crash in `servicemanager`), and verify `/odm/etc/vintf/manifest_dsds.xml` is readable. Fixed `fox_14.1` `KeyStorage.cpp:363` null deref (`tools/keystorage.patch`) and bundled `task_profiles.json` in `tools/build.sh` so `logd` stops SIGABRT-looping.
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
