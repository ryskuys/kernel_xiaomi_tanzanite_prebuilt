# Prebuilt Kernel for Xiaomi Tanzanite

This repo provides prebuilt kernel images for building LineageOS/AOSP.

Contents:
- `Image.gz-dtb` (kernel + dtb)
- `dtbo.img` (device tree overlay)
- `dtb` (optional dump)

## Usage
In device tree `BoardConfig.mk`:

```makefile
TARGET_PREBUILT_KERNEL := $(LOCAL_PATH)/../kernel_xiaomi_tanzanite_prebuilt/prebuilt/Image.gz-dtb
BOARD_PREBUILT_DTBOIMAGE := $(LOCAL_PATH)/../kernel_xiaomi_tanzanite_prebuilt/prebuilt/dtbo.img
BOARD_KERNEL_SEPARATED_DTBO := true

