# A52s 5G (SM-A528B / a52sxq) Stock 5.4.254 Kernel with KernelSU-Next + SuSFS

Custom stock-matching Linux `5.4.254` kernel for **Samsung Galaxy A52s 5G (`SM-A528B` / `a52sxq`)** running **Stock Android 14 (One UI 6.1, `A528BXXSBGYI3`)**, built with **KernelSU-Next (`v3.4.0-legacy`, UAPI 5, manual hooks)** and **SuSFS `v2.4.0`**.

## Target Firmware
- **Device:** Galaxy A52s 5G (`SM-A528B`, `a52sxq`, Qualcomm `SM7325` / `yupik`)
- **OS:** Android 14 / One UI 6.1 (`UP1A.231005.007.A528BXXSBGYI3`)
- **Kernel release string:** `5.4.254-qgki-28575149-abA528BXXSBGYI3`
- **Defconfig:** `vendor/a52sxq_eur_open_defconfig` (exact match for `SM-A528B` / `THL` / `EUR`)
- **Compiler:** AOSP Clang `r383902b1` (`11.0.2`) + AOSP GCC 4.9 (exact match to stock)
- **kABI preservation:** Keeps stock `vendor_boot.img`, stock `dtbo.img`, and stock `/vendor/lib/modules/*.ko` (including `camera.ko`) unmodified; verified in CI against the unmodified stock 5.4.254 `vmlinux` symbol CRC table.

## Integrated Features
- **KernelSU-Next (`v3.4.0-legacy`, UAPI 5):** `CONFIG_KSU_MANUAL_HOOK=y`, `CONFIG_KSU_ALLOWLIST_WORKAROUND=y`, `CONFIG_TMPFS_XATTR=y`
- **SuSFS `v2.4.0`:** `SUS_PATH`, `SUS_MOUNT`, `SUS_KSTAT`, `SPOOF_UNAME`, `ENABLE_LOG`, `HIDE_KSU_SUSFS_SYMBOLS`, `SPOOF_CMDLINE_OR_BOOTCONFIG`, `OPEN_REDIRECT`, `SUS_MAP`, `PRIORITY_UID_FILTER`

## Required Userspace Apps / Modules
1. **Manager APK:** [`KernelSU_Next_v3.4.2_33355-release.apk`](https://github.com/KernelSU-Next/KernelSU-Next/releases/tag/v3.4.2) (UAPI 5)
2. **SuSFS Module:** `susfs4ksu-module` v2.x compatible with SuSFS `v2.4.0`
3. **Metamodule (optional, for mounting modules):** `mountify` or `meta-overlayfs`

## Flashing
- **Via TWRP:** Flash `A52s_A528BXXSBGYI3-5.4.254-KSUN-v3.4.0-SuSFS-v2.4.0-AK3-*.zip` (AnyKernel3 replaces only the `Image` inside `/dev/block/by-name/boot`; stock `vendor_boot`, `dtbo`, and `camera.ko` remain untouched).
- **Via Odin (without TWRP):** Repack stock `A528BXXSBGYI3` `boot.img` replacing only `kernel` with `Image` via `magiskboot`, pack into `.tar` along with disabled `vbmeta.img` (Bit B), and flash via Odin `AP`.
