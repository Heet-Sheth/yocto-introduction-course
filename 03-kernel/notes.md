# Homework 03 — The Linux Kernel

## Build Environment & Hardware Note
- **Hardware:** No physical Raspberry Pi 4 on hand; built the Pi 4 kernel (`bcm2711_defconfig`) and booted it on `qemu-system-aarch64 -M virt` per the assignment's QEMU instructions.
- **Kernel Tree:** Raspberry Pi downstream/vendor Linux tree (`raspberrypi/linux`) — chosen over mainline because Pi 4 support (VideoCore GPU firmware interfaces, BCM2711 peripherals, DTBs/overlays) lives in the downstream tree.
- **Branch & Commit:** `rpi-6.18.y` — `0ee8ea687` (`configs: Enable the OSA Electronics DACBerry ONE driver`)
- **Config:** `bcm2711_defconfig` with `CONFIG_LOCALVERSION` set to preserve `-v8` and append `-DarkPro` (`uname -r`: `6.18.68-v8-DarkPro+`).
- **Cross-compile:** `ARCH=arm64`, `CROSS_COMPILE=aarch64-linux-` (Bootlin toolchain `2026.08-1`, GCC `15.3.0`, GNU ld `2.45.1`).
- **Artifacts produced:** `arch/arm64/boot/Image`, `arch/arm64/boot/dts/broadcom/bcm2711-rpi-4-b.dtb`, and `arch/arm64/boot/dts/overlays/disable-bt.dtbo`.

## Evidence Summary
- **`sha256sum Image`:** `d4b0859e7bb7b676aa0364167e67d6a6cc2ab68fe40f50d332625fb8dae5006a  Image`
- **`uname -a`:** `Linux (none) 6.18.68-v8-DarkPro+ #1 SMP PREEMPT Sat Dec 19 20:23:21 IST 2026 aarch64 GNU/Linux`
- **`cat /proc/version`:** `Linux version 6.18.68-v8-DarkPro+ (heet@heet-HP-ProBook-445-G8-Notebook-PC) (aarch64-linux-gcc.br_real (toolchains.bootlin.com 2026.08-1) 15.3.0, GNU ld (GNU Binutils) 2.45.1) #1 SMP PREEMPT Sat Dec 19 20:23:21 IST 2026`
- **`cat /proc/cmdline`:** `console=ttyAMA0 rdinit=/init`
- **Full boot log:** See [`boot.log`](./boot.log).

## QEMU `virt` Minimal Rootfs & Boot Command
Built a standalone RAM-based `initramfs.cpio.gz` in `03-kernel/Output/`:
1. Downloaded `busybox-static_1.37.0-7ubuntu1_arm64.deb` (909.9 KB) from Ubuntu archives and extracted `rootfs/bin/busybox` (verified statically linked `ELF 64-bit LSB executable, ARM aarch64`).
2. Created `rootfs/{bin,sbin,etc,proc,sys,dev,tmp,root}`, symlinked core applets into `bin/` and `poweroff`, `reboot`, `halt` into `sbin/`.
3. Added minimal `etc/passwd`, `etc/group`, and an executable `/init` mounting `proc`, `sysfs`, `devtmpfs`, and `tmpfs` before `exec /bin/sh`.
4. Packed with:
   ```bash
   (cd rootfs && find . -print0 | cpio --null -ov --format=newc | gzip -9 > ../initramfs.cpio.gz)

    Booted directly on QEMU virt:
    Bash

    qemu-system-aarch64 \
      -M virt \
      -cpu cortex-a72 \
      -m 1G \
      -nographic \
      -kernel Image \
      -initrd initramfs.cpio.gz \
      -append "console=ttyAMA0 rdinit=/init"

Pi 4 Deployment Layout (rpi4-boot/)

For real hardware (FAT32 boot partition + ext4 rootfs on /dev/mmcblk0p2), the required files come from:

    raspberrypi/firmware (boot/): start4.elf, fixup4.dat (shallow sparse clone)

    U-Boot (rpi_arm64_defconfig): u-boot.bin, tools/mkimage (boot.txt → boot.scr)

    Linux kernel (bcm2711_defconfig): Image, bcm2711-rpi-4-b.dtb, overlays/disable-bt.dtbo

    Manual: config.txt (arm_64bit=1, kernel=u-boot.bin, enable_uart=1, dtoverlay=disable-bt)

Problems Faced & Fixes

    Blank UART terminal on QEMU: Passing Pi 4 u-boot.bin to -M virt produced no output because Pi 4 U-Boot hardcodes BCM2711 peripheral addresses instead of QEMU virt's memory map. Fixed by booting Image directly on -M virt without Pi u-boot.bin or bcm2711-rpi-4-b.dtb.

    Hang at Waiting for root device /dev/mmcblk0p2...: Running without -append fell back to bcm2711_defconfig's built-in CONFIG_CMDLINE. Fixed by passing -initrd initramfs.cpio.gz and -append "console=ttyAMA0 rdinit=/init".

    Wrong BusyBox architecture: The host's busybox-static is x86-64. Fixed by fetching the arm64 .deb package instead.

    HTML saved instead of .deb: Initial curl calls hit the ubuntu.com homepage (191.7 KB HTML), causing dpkg-deb to fail. Fixed by downloading the direct .deb URL (909.9 KB).

    No poweroff in guest shell: Omitted from the initial symlink loop. Added poweroff to sbin/; without SysV init as PID 1, poweroff -f is needed to call the kernel reboot syscall directly.

Stretch Goal (Hardware-Only Reasoning)

QEMU does not emulate UART baud timing, so 9600 and 115200 boot in the same time here. On real hardware, the synchronous serial console blocks while shifting out every character: at 10 bits/byte (8N1), 115200 baud outputs ~11,520 chars/s whereas 9600 baud outputs ~960 chars/s (~12× slower for console output). In production, you can keep logs without stalling boot by adding quiet / lowering loglevel, buffering logs in memory (dmesg/journald), or keeping the debug UART off outside service mode.
