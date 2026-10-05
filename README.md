# Linux kernel for the Meizu U20

Linux 3.18 for the Meizu U20 (MediaTek MT6755), based on the MediaTek MT675x source.
It is the source of the kernel in the [LineageOS 16 test build](https://github.com/ReMeizu/remeizu-releases/releases/tag/u20-lineage-16.0-20261005)
of 2026-10-05.

The kernel builds, but it has not been tested on a phone.

## Hardware

| Part | Driver |
| --- | --- |
| Power | MT6351 |
| Display | MediaTek display drivers with the U20 panels |
| Touch | Goodix |
| Cameras | OV13853 and HI553 |
| Modem | ECCCI |
| Notification light | PMIC ISINK0 (`mx-led`) |
| FM radio | MediaTek FM |
| Trusted execution | Trustonic 302c |

The U10 and M3s are different phones, their firmware does not fit the U20.

## Building

Use the AOSP GCC 4.9 toolchain (`aarch64-linux-android-4.9`).

```sh
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-android- u20_defconfig
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-android- -j8
```

## License

GPL version 2, see [COPYING](COPYING). Original authorship and copyright
notices are kept. Firmware and vendor libraries are not included.
