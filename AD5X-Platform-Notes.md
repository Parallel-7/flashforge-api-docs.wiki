# AD5X Platform Notes

Findings from extracting and analyzing the base rootfs (`rootfs.squashfs` from `kernel-1.1.4`). The same squashfs ships in both 1.1.7 and 1.2.1 firmware releases.

## SoC — Ingenic X2600

The AD5X runs an **Ingenic X2600 MIPS32** SoC — notably **not ARM**. Confirmed by:

- Kernel module names: `x2600_510_icodec_sound_card`, `soc_mac_driver`
- ADB manufacturer string: `"ingenic"`
- JACD debug tools (`jacd`, `jcat`, `jspy`, `jsr`) in `/usr/bin/`
- UDC name: `13500000.otg`
- LCD panel driver: `lcd_kx070` (X2600 reference board)

## Rootfs — Ingenic SDK Base

The rootfs is the Ingenic X2600 SDK reference OS shipped largely intact:
- `/etc/ota_info` points to `http://192.168.43.52/ota/board_test` (dev LAN IP)
- Every debug tool from the SDK is present and unstripped
- `strace` is installed
- CAN bus utilities present despite no CAN hardware
- Factory test config handles both BCM and Realtek Bluetooth at runtime

## Hardware (Factory Test Suite)

The `S99factory_test_shell` init script contains a factory QA suite confirming this hardware:

| Component | Test Function | Notes |
|-----------|---------------|-------|
| LCD / Framebuffer | `test_fb_func` | RGB fill + backlight ramp |
| Camera | `test_camera_func` | ISP via `mscaler`/`vic`, NV12 640×480 |
| WiFi | `test_wifi_func` | Connects to AP, pings `www.baidu.com` |
| **Ethernet** | `test_mac_func` | `eth0`, pings `14.215.177.39` (Baidu) |
| Analog mic | `test_amic_func` | `arecord`, S16LE 16 kHz |
| Digital mic | `test_dmic_func` | `arecord` dmic variant |
| Speaker | `test_speak_func` | `aplay` from test audio file |
| Bluetooth (BCM) | `test_bt_bcm_func` | Broadcom, via `bt_enable_bsa.sh` + BSA stack |
| Bluetooth (RTK) | `test_bt_realtek_func` | Realtek, via `hciconfig`/`hcitool scan` |
| PWM LED | `test_pwm_led_func` | `cmd_pwm` fade |
| GPIO keyboard | `test_keyboard_func` | `cmd_keyboard_test` |
| Touchscreen | loaded via `insmod tsc2007_touch.ko` | TSC2007 I2C, PC07 IRQ |

The **Ethernet port** (`eth0`) is notable — the AD5X has wired Ethernet in addition to WiFi.

## Display

| Property | Value |
|----------|-------|
| Resolution | 480 × 800 |
| Physical Size | 115 × 170 mm (~5.4") |
| Rotation | `rot0` (landscape) |
| Driver | LinuxFB (framebuffer) |
| Touchscreen | TSC2007 I2C controller, libts (tslib 1.12) |
| Backlight | PWM-controlled via `cmd_pwm` |

## Kernel Modules

From `driver_default_init_script.sh`:

| Module | Purpose |
|--------|---------|
| `rmem_manager` | Reserved memory manager |
| `soc_i2c` | I2C bus controller |
| `keyboard_gpio` | GPIO-based physical button input |
| `soc_gpio` | GPIO controller |
| `soc_pwm` | PWM (LED dimming, fan) |
| `soc_fb_layer_mixer` | Framebuffer layer compositor |
| `soc_fb` | Framebuffer device |
| `soc_aic` | Audio Interface Controller |
| `soc_icodec` | Internal audio codec |
| `soc_adc` | ADC (touch, sensors) |
| `gpio_regulator` | GPIO-controlled power regulators |
| `soc_dtrng` | Hardware True Random Number Generator |
| `lcd_kx070` | KX070 LCD panel |
| `soc_mac_driver` | Ethernet MAC |
| `soc_watchdog` | Hardware watchdog |
| `x2600_510_icodec_sound_card` | ALSA sound card for X2600 icodec |

Additional modules loaded by `app_startup.sh`:

| Module | Purpose |
|--------|---------|
| `tsc2007_touch.ko` | Touchscreen (I2C bus 0, addr 0x48, PC07 IRQ) |
| `8821cu.ko` | Realtek 8821CU USB WiFi (PB07 power pin) |

## USB Identity

When connected to a host PC, the AD5X presents as an Android ADB device (unchanged Ingenic BSP defaults):

| Property | Value |
|----------|-------|
| idVendor | 0x18D1 (Google / Android Open Source) |
| idProduct | 0xD002 (ADB composite) |
| iManufacturer | `"ingenic"` |
| iProduct | `"composite-adb"` |
| iSerial | `"ingenic_<last 4 chars of WiFi MAC>"` |
| bcdUSB | 0x0200 (USB 2.0) |

The FlashForge VID `0x2B71` is used only in firmware OTA API calls — it is not the USB descriptor VID.

## Services at Boot

| Service | Init Script | Port | Notes |
|---------|-------------|------|-------|
| mdev (hotplug) | S08mdev | — | Device node manager |
| eMMC mount | S09mount_mmc_prog | — | Mounts `/usr/prog` from `usershare` partition |
| Kernel modules | S11module_driver_default | — | Loads SoC drivers |
| D-Bus | S30dbus | — | IPC bus |
| Network | S40network | — | `ifconfig eth0` setup |
| dhcpcd | S41dhcpcd | — | DHCP client |
| **Dropbear SSH** | S50dropbear | **22** | Always running, auth via `/etc/shadow` |
| **ADB** | S90adb | USB | Killed by `app_startup.sh` before printer app |
| App startup | S99factory_test_shell | — | Runs `/usr/prog/app_startup.sh` |

## Notable Binaries

| Binary | Purpose |
|--------|---------|
| `adbd` | Android Debug Bridge daemon |
| `cmd_usb_device_state` | USB gadget state manager |
| `cmd_gpio` / `cmd_pwm` / `cmd_fb` | Ingenic hardware control utilities |
| `cmd_mcu` | MCU communication tool |
| `cmd_jpeg_display` | JPEG display to framebuffer |
| `strace` | System call tracer (unstripped) |
| `jacd` / `jcat` / `jspy` / `jsr` | Ingenic JACD debug tools |
| `memtester` | Memory stress tester |
| `bluetoothctl` + BlueZ suite | Complete Bluetooth stack |
| `can*` tools | SocketCAN utilities (unused by printer) |
| `hostapd_cli` | WiFi AP control |
| `dropbear` | SSH daemon (in `/usr/sbin/`) |

## Filesystem Layout

```
/                       ← squashfs (read-only base rootfs)
/usr/prog/              ← eMMC usershare partition (writable, persists reboots)
    app_startup.sh      ← application boot script (writable, patchable)
    PROGRAM/            ← installed firmware components
    etc/                ← writable copy of /etc (bind-mounted over squashfs /etc)
    MAC                 ← device MAC address
    modules/            ← 8821cu.ko WiFi driver
    firmwareExe         → printer application
/usr/data/              ← user data partition
    config/             ← printer.cfg (serial number, credentials)
    logs/               ← application logs
```

The bind-mount of `/usr/prog/etc` over `/etc` means changes to `/etc/shadow`, `/etc/init.d/`, etc. persist across reboots.
