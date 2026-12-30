# Xiaomi POCO X3 Pro (`xiaomi-vayu`)

Qualcomm SM8150-AC (Snapdragon 860), 6/8 GB LPDDR4X RAM, Samsung UFS 3.1, Adreno 640 GPU, 6.67" 1080x2400 IPS LCD (`tianma` `dsi_j20s_36_02_0a_video_display` or `huaxing` `dsi_j20s_42_02_0b_video_display`), Novatek `nvt-ts-spi` touchscreen, WCN3990 Wi-Fi/BT, TAS256x speaker amp, 64-bit (`aarch64`).

This port builds on postmarketOS's `testing/device-xiaomi-vayu` package (`linux-postmarketos-qcom-sm8150` mainline kernel, `firmware-xiaomi-vayu`, `firmware-qcom-adreno-a640`, and upstream `HiFi.conf` UCM).

> **Port status:** `port` — awaiting first GitHub Actions build and on-device boot verification.
>
> **Known mainline gaps on `vayu`:** Camera and cellular modem (calls/SMS/mobile data) do not work on mainline; audio is partial.

## Display Panel Check

Picking the wrong DTB causes a blank screen. Confirm your panel before flashing:
- **`tianma`:** `dsi_j20s_36_02_0a_video_display` (`sm8150-xiaomi-vayu-tianma.dtb`) — default in the workflow
- **`huaxing`:** `dsi_j20s_42_02_0b_video_display` (`sm8150-xiaomi-vayu-huaxing.dtb`)

On Android (root) or recovery: `adb shell "cat /proc/cmdline" | grep -o 'msm_drm[^ ]*'` (or check `LCM` in **Device Info HW**).

## Building (GitHub Actions in your fork)

1. Copy `devices/xiaomi-vayu/` and `.github/workflows/build-xiaomi-vayu.yml` into your fork (e.g. `aj750390/cheip-os`, synced with `v0.6.48+`).
2. Go to **Actions → Build Xiaomi POCO X3 Pro → Run workflow**.
3. Pick your `panel` (`tianma` or `huaxing`) and download the `xiaomi-vayu-images` artifact (`retention-days: 14`).

Artifacts produced:
- `xiaomi-vayu-<panel>-boot.img` (flash to `boot`)
- `xiaomi-vayu-<panel>.img.xz` (decompress and flash to `userdata`)
- `xiaomi-vayu-<panel>.sha256`

## Install (fastboot)

Cheip OS **erases `userdata`**. Back up all personal files plus `boot`, `dtbo`, `persist`, and `efs` in recovery first. Never flash `modem`, `persist`, or bootloader partitions.

1. Power off → hold **Volume Down + Power** to enter `FASTBOOT`.
2. Decompress `xiaomi-vayu-tianma.img.xz` (with `unxz` or 7-Zip) so you have `xiaomi-vayu-tianma.img`.
3. Verify checksums, then flash:
   ```bat
   fastboot devices
   fastboot flash boot xiaomi-vayu-tianma-boot.img
   fastboot flash userdata xiaomi-vayu-tianma.img
   fastboot reboot
   ```
4. Wait 1–2 minutes for first boot. If the screen stays blank, connect USB and check `ssh cheip@172.16.42.1` (default password `147147`).

> **Note:** On **Windows**, `fastboot` requires the **Android Bootloader Interface** driver (Device Manager), and disconnect other phones / set `ADB_MDNS_AUTO_CONNECT=0` if using `adb`.

## Reverting to Android

Boot to `FASTBOOT` (**Volume Down + Power**), restore your backed-up `boot.img` (and `dtbo.img` if needed), wipe/format data in recovery, and re-flash your Android ROM or official MIUI fastboot ROM.
