# Linux kernel for the Meizu U10

Linux 3.18 for the Meizu U10 (MediaTek MT6750), based on the MediaTek MT675x source.
It is the source of the kernel in the [LineageOS 16 test build](https://github.com/ReMeizu/remeizu-releases/releases/tag/u10-lineage-16.0-20261005)
of 2026-10-05.

The kernel builds, but it has not been tested on a phone.

## Hardware

| Part | Driver |
| --- | --- |
| Power | MT6353 |
| Display | MediaTek display drivers with the U10 panels |
| Touch | Goodix |
| Cameras | IMX258, S5K5E8YX, S5K3L8, OV13853, HI553 |
| Modem | ECCCI |
| Notification light | PMIC ISINK0 (`mx-led`) |
| FM radio | MediaTek FM |
| Trusted execution | Trustonic 302c |

The touch driver loads its firmware from `/lib/firmware/goodix/u10.bin` in the
ramdisk. The file is not included here. The S5K5E8YX camera driver comes from the
[Meizu M681 source release](https://github.com/meizuosc/m681).

## Building

Use the AOSP GCC 4.9 toolchain (`aarch64-linux-android-4.9`).

```sh
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-android- u10_defconfig
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-android- -j8
```

## License

GPL version 2, see [COPYING](COPYING). Original authorship and copyright
notices are kept. Firmware and vendor libraries are not included.
