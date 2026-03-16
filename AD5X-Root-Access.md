# AD5X Root Access

## Overview

The FlashForge AD5X runs an Ingenic X2600 MIPS32 SoC with a nearly unmodified Ingenic BSP. SSH (Dropbear) is pre-installed and running at boot on port 22. Gaining persistent root SSH requires only setting a known password via the USB firmware update mechanism.

## USB Update Mechanism

`app_startup.sh` runs on every boot before the printer application. It checks for a FAT32 USB drive and looks for:

### Path A -- Firmware Archive

Place `AD5X-<anything>.tgz` at USB root. The archive is extracted to `/usr/data/update/`, then `flashforge_init.sh` is executed as root with args `AD5X 0026`. No signature verification is performed.

### Path B -- Bare Init Script (Simpler)

Place `flashforge_init.sh` at USB root. The script is executed directly as root. No archive needed.

### Machine Check

The init script validates `$1` = `AD5X` and `$2` = `0026`. This check is bypassed if both arguments are empty (older firmware) or if the `screwflag` file exists (factory mode).

## /etc Persistence Layer

| Layer | Path | Type | Notes |
|-------|------|------|-------|
| Base rootfs | `/etc` | squashfs | Read-only, part of the firmware image |
| Writable overlay | `/usr/prog/etc` | eMMC ext4 | Persists across reboots |
| Runtime mount | `/etc` | bind mount | Overlay mounted over squashfs |

On first boot, the base `/etc` from squashfs is copied to `/usr/prog/etc` on the writable eMMC partition. On subsequent boots, `/usr/prog/etc` is bind-mounted over `/etc`.

The init script runs **before** the bind-mount, so to persist changes (such as a password hash), the script must write directly to `/usr/prog/etc/shadow` rather than `/etc/shadow`.

## SSH Access

| Property | Value |
|----------|-------|
| Daemon | Dropbear |
| Binary Path | `/usr/sbin/dropbear` |
| Init Script | `S50dropbear` |
| Port | 22 |
| Status | Running at boot, never killed by `app_startup.sh` |

Stock root password hash (SHA-256 crypt, Ingenic default):
```
$5$KhwuLl6Kl87mS$LR7.nXCmkqp1sqjGhKQ0QDLxj94pWu6Vq1L0OPB0zKC
```

### Flashing Steps

1. Format a USB drive as FAT32
2. Create a `flashforge_init.sh` script on the USB root that writes a new password hash to `/usr/prog/etc/shadow`
3. Generate a password hash: `openssl passwd -5 -salt <salt> <password>`
4. Set the `ROOT_PASS_HASH` variable in the script to the generated hash
5. Power off the printer, insert the USB drive, power on
6. Wait approximately 30 seconds for the script to execute
7. Remove the USB drive, reboot the printer
8. Connect via SSH: `ssh root@<printer-ip>` on port 22

## ADB Access

| Property | Value |
|----------|-------|
| Binary | `adbd` |
| Init Script | `S90adb` |
| Runs As | root |
| USB VID | 0x18D1 (Google) |
| USB PID | 0xD002 |
| Manufacturer String | "ingenic" |

ADB is started by the `S90adb` init script and runs as root over USB. However, `app_startup.sh` kills the ADB daemon before launching the printer application. To make ADB persistent, patch `app_startup.sh` to remove the `killall adbd` line.

### USB Gadget Variants

Three ADB gadget configurations exist across different init scripts:

| Init Script | Method | Device Path |
|-------------|--------|-------------|
| S310adb | Legacy android_usb | `/sys/class/android_usb` |
| S440adb | configfs with ffs.adb | configfs FunctionFS |
| S510adb | configfs with adb.0 + UDC | `13500000.otg` UDC |

## Comparison with 5M / 5M Pro

| Feature | 5M / 5M Pro | AD5X |
|---------|-------------|------|
| Firmware archive glob | `Adventurer5MPro-*.tgz` | `AD5X-*.tgz` |
| SSH pre-installed | No (must provide Dropbear) | Yes |
| ADB pre-installed | No | Yes (killed at startup) |
| Root password algorithm | MD5-crypt (`$1$`) | SHA-256 crypt (`$5$`) |
| Architecture | ARM Cortex-A7 | MIPS32 (Ingenic X2600) |
| Signature verification | None | None |
| Init script args | Model-specific | `AD5X 0026` |
