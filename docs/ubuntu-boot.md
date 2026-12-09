# Booting Canonical's Ubuntu image on ECU-150v2

## What this branch is

- `walnascar-ubuntu-boot` builds only the boot files ECU-150v2 needs to run
  Canonical's Ubuntu 24.04 Server image for the i.MX 8M Plus EVK.
- It does not build a Yocto image. Ubuntu brings its own kernel, rootfs and
  updates.

## Build

```
bitbake imx-boot
```

| Deploy file | What it is | Where it goes |
|---|---|---|
| `imx-boot-ecu150v2-sd.bin-flash_evk` | SPL, DDR firmware, TF-A, OP-TEE, U-Boot | SD card or eMMC, at 32 KiB |
| `boot.scr` | Boot script, built from `boot.cmd` | Partition 1 (`system-boot`) of the Ubuntu image |

## Install

- imx-boot and Ubuntu go on the same device. Set the boot mode to that device.
- SD card, on the build host (`/dev/sdX` is the card):

  ```
  sudo dd if=imx-boot-ecu150v2-sd.bin-flash_evk of=/dev/sdX bs=1k seek=32 conv=fsync
  ```

- `boot.scr`: copy it to partition 1 of the Ubuntu image.

## Boot flow

1. The Boot ROM loads imx-boot from 32 KiB of the boot device.
2. U-Boot `board_late_init()` (patch 0003):
   - pulses the MSP430 WDI input, so the board is not reset 60 s later
   - sets `bootcmd=ecu150v2_ubuntu_boot` and `fdtfile=imx8mp-ecu150v2.dtb`
3. `ecu150v2_ubuntu_boot` loads `boot.scr` from partition 1 of the boot
   device and runs it. With no `boot.scr`, U-Boot stays at its prompt.
4. `boot.scr` loads `/boot/vmlinuz`, `/boot/initrd.img` and
   `/boot/imx8mp-ecu150v2.dtb` from partition 2 and runs `booti`.

## Variables U-Boot sets for boot.scr

| Variable | Value | Set by |
|---|---|---|
| `mmcdev` | U-Boot mmc number of the boot device: 1 = SD card, 0 = eMMC | `ecu150v2_ubuntu_boot` |
| `opteeoverlay` | `yes` | `ecu150v2_ubuntu_boot`; `boot.scr` sets it again |
| `fdtfile` | `imx8mp-ecu150v2.dtb` | `board_late_init()` |

## Not built here

- The ECU dtb, `/boot/imx8mp-ecu150v2.dtb` in the Ubuntu image
- The ECU-150v2 entry in `/etc/flash-kernel/db`
- The Ubuntu image itself
