# Xiaomi Mi A1 (`xiaomi-tissot`)

Qualcomm MSM8953 (Snapdragon 625), 4 GB LPDDR3 RAM, 32 or 64 GB eMMC 5.1, Adreno 506 GPU, 5.5" 1080x1920 IPS LCD, A/B boot slots, microSD slot, 64-bit (`aarch64`).

This port builds directly on postmarketOS / Nura's **Community** generic `qcom-msm8953` support (`linux-postmarketos-qcom-msm8953` close-to-mainline kernel + `lk2nd-msm8953` secondary bootloader + `firmware-qcom-msm8953` + `soc-qcom-msm8953`).

> **Port status:** `port` — packaged against Nura `qcom-msm8953` and verified with `tools/device_check.py`, awaiting first flash and live boot verification on hardware.

## What's here

- [`device.json`](device.json): device metadata (`pmos_device: "qcom-msm8953"`, `arch: "aarch64"`).
- [`install.json`](install.json): fastboot installation steps for `lk2nd` + `userdata`.
- [`pkg/`](pkg): the `cheip-device-xiaomi-tissot` package, installed alongside `postmarketos-ui-cheip`:
  - `shell.env`: sets `FD_MESA_DEBUG=inorder` (avoids freedreno Adreno 5xx glyph corruption), `GSK_RENDERER=cairo` (matches `soc-qcom-msm8953` Adreno 506 quirk for GTK4/WebKit), `SLINT_SCALE_FACTOR=3` (`1080x1920` at 3x = 360 logical points wide), and DRM/KMS backend fallback (`linuxkms-femtovg` / `linuxkms-skia-opengl` / `linuxkms-software`).
  - `50-tissot.conf` + `tissot-audio.start`: sets ALSA default playback to `plughw:0,2` (speaker, `QUIN_MI2S_RX`) and capture to `plughw:0,1` (mic, `TERT_MI2S_TX`), and enables the `HiFi` UCM verb (`Speaker` + `Mic1`). Bluetooth overrides `/etc/asound.conf` dynamically when connected.
  - `91-cheip-tissot.rules`: ensures the `video` group can write `brightness` and `bl_power`.
  - `cheip-device-xiaomi-tissot.post-install` + `tissot-setup`: enables Cheip OS and networking/Bluetooth/modem OpenRC services (`dbus`, `networkmanager`, `modemmanager`, `bluetooth`, `bluealsa`, `rmtfs`, `tqftpserv`, `msm-modem-uim-selection`, `cheip-shell`, `cheip-bootcheck`, `cheip-usb`, `local`) after `openrc` is installed, disables Lumia `cheip-firmware`, removes `unudhcpd.usb0`, sets `Theme=cheip` for Plymouth, and skips the Lumia `cheip-bootfix` reboot.

## Building

### Option A: GitHub Actions in your fork (recommended)

Note that `.github/workflows/port-images.yml` upstream looks for `$EXP/boot.img`, whereas `qcom-msm8953` exports `lk2nd.img` (no Android `boot.img`). Use the fork workflow `.github/workflows/build-xiaomi-tissot.yml` (if present in your fork) via **Actions -> Build Xiaomi Mi A1 -> Run workflow** to build and download `xiaomi-tissot-lk2nd.img` and `xiaomi-tissot.img.xz` directly from workflow artifacts.

*(If you open a pull request back to `cheipstudio-cmyk/cheip-os`, keep only `devices/xiaomi-tissot/` in the PR so `Device check` passes.)*

### Option B: Linux PC with `pmbootstrap`

```sh
pmbootstrap init                              # vendor: qcom, codename: msm8953, ui: cheip
sh scripts/pmaports-cheip.sh                  # from the cheip-os checkout
APORTS=$(pmbootstrap config aports)
cp -r devices/xiaomi-tissot/pkg "$APORTS/cheip/cheip-device-xiaomi-tissot"
pmbootstrap checksum cheip-device-xiaomi-tissot
pmbootstrap build --arch aarch64 cheip-device-xiaomi-tissot
pmbootstrap -y install --zap --add cheip-device-xiaomi-tissot
mkdir -p out && pmbootstrap export out
```

`out/lk2nd.img` and `out/qcom-msm8953.img` are your flashable images.

## Install (fastboot)

Cheip OS replaces Android and erases internal user data. Back up your data and keep a copy of the stock Mi A1 fastboot ROM before flashing. Never flash `modem`, `persist`, or bootloader partitions (`aboot`, `xbl`, `rpm`, `tz`).

1. Unlock the bootloader (Android One — no Mi Account wait timer):
   - Enable **OEM unlocking** and **USB debugging** in Developer options.
   - Boot to fastboot (**Volume Down + Power** while turning on) and run `fastboot oem unlock`.
2. Flash `lk2nd` to both boot slots (`boot_a` and `boot_b`) and the rootfs image to `userdata`:
   ```sh
   unxz xiaomi-tissot.img.xz
   fastboot flash boot_a xiaomi-tissot-lk2nd.img
   fastboot flash boot_b xiaomi-tissot-lk2nd.img
   fastboot flash userdata xiaomi-tissot.img
   fastboot set_active a
   fastboot reboot
   ```
3. Wait for `lk2nd` to boot `extlinux` from `userdata`. If the screen stays dark, connect USB and check `ssh cheip@172.16.42.1` (default password `147147`) or hold a volume key during boot for the postmarketOS debug telnet shell (`telnet 172.16.42.1`).

Back to Android: boot into fastboot (**Volume Down + Power**) and flash the official Xiaomi Mi A1 (`tissot`) fastboot ROM.
