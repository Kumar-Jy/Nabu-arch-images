# Changelog

All notable changes to **Arch Linux ARM for Xiaomi Pad 5 (nabu)** are documented here.

---

## [Build 2026-12-31]

### ⚙️ Kernel & Firmware
- **Kernel 7.4.0-1:** Updated installer default from `7.3.10-0` to `7.4.0-1` (`linux-nabu-rc` from `[nabu]`), bringing Linux 7.4 final, `nt36523` HyperOS startup sequence, `qcom-spmi-sdam` nvmem range fix (`rtc-pm8xxx` & `qcom-fg`), `xiaomi_keyboard` lid-reopen pinctrl fix, `qcom_smb5` `3.0 A` FCC / `5 s` APSD, and FastRPC error-unwind fixes.
- **Wi-Fi (`nabu-wifi-mfp`):** Added temporary `WCN3990` `firmware-5.bin` `mfp` bit override in `nabu-pkgs` for full 5 GHz throughput on WPA3 / PMF networks.

---

## [Build 2026-12-20]

### ⚙️ Kernel & Boot
- **Kernel 7.3.10-0:** Updated installer default from `7.3.6-1` to `7.3.10-0` (latest in `[nabu]` from `nabu-pkgs`), bringing Linux 7.3.10 stable updates and BMS/SMB5 battery charge threshold (`charge_control_start_threshold` / `charge_control_end_threshold`) & charging status settle fixes.
- **Boot / Sleep:** Preserve any existing `mem_sleep_default=` kernel parameter in `/etc/cmdline.d/root.conf` during `uki-regenerate`.

### 🧩 Installer
- Added rEFInd touchscreen support (`NvtTouch`) with auto panel detection.
- Repacked `uefi.img` with updated `SM8150_EFI.fd` and added a single-boot ESP image (`esp-single.img`).
- Added single- and multi-boot kernel/UKI update support in `nabu-arch-rEFInd.zip`, replacing stale DBKP firmware on re-patch and preserving user `refind.conf`.

### 🖥️ Desktop & Apps
- **camera-bridge:** Installed in GNOME, KDE, and Hyprland images.
- **VLC / mpv:** Added default `vlcrc` and `mpv.conf` in skel for PipeWire/VA-API seek stability.

### 🖥️ Hyprland
- Added touch-friendly app drawer, screenshot scripts, Catppuccin-themed/blurred `wvkbd`, `nabu_wallpaper.jpg` default wallpaper, and patched `gtklock` virtual keyboard for v5 ABI.

---

## [Build 2026-11-28]

### ⚙️ Kernel & Boot
- **Kernel 7.3.6-1:** Updated installer default from 7.3.5-4 to the latest `[nabu]` kernel package.

### 🧩 Installer
- Replaced `SM8150_EFI.fd` and moved the UEFI boot image to `DBKP/uefi.img`.
- Secure Boot temporarily flashes `uefi.img`; Windows keeps stock boot as failure fallback, then flashes patched boot after setup.
- Normalized `efi` and boot-image staging through single source directories.

### 🖥️ Hyprland
- Build `gtklock-virtkb-module` from source; no package exists in configured repos.

---

## [Build 2026-11-22]

### ⚙️ Kernel & Boot
- **Kernel 7.3.5-4:** Cumulative **7.3.4 → 7.3.5** update.
  - **7.3.4-0 / 7.3.4-1:** Linux 7.3.4 base with PDC s2idle wake, camera clock/regulator fixes, Iris VPU power/IOVA locking, touch, audio, and Type-C resume fixes.
  - **7.3.5-0:** Linux 7.3.5 base with TPIDR2_EL0 suspend handling, WCN3990 Bluetooth NVM fixes, DSP probe guards, F2FS/CMA/GUP hardening, and 24-bit mic support.
  - **7.3.5-1:** Added IDTP9418 wireless stylus charger `.poll()` support and corrected packaging/docs.
  - **7.3.5-2:** Restored H.264/HEVC hardware decode on legacy VPU5 by skipping restricted IOVA, fixed BMS charger disconnect reporting, and improved CI resolver/install handling.
  - **7.3.5-3:** Defaulted suspend to `s2idle` to avoid `deep` auto-wake.
  - **7.3.5-4:** Added Iris VP9 extradata DMA and Gen1 format/buffer fixes for stable VP9 1080p/2K/4K decode up to 135fps.

### 🖥️ Desktop & Apps
- **nabu-tablet-mode 1.0.0-13:** Pogo keyboard cover is now enabled by default.
- **pipewire-libcamera 1:1.6.11-3 / gst-plugin-libcamera 0.7.2-5:** Added OS-level camera rotation for third-party apps via PipeWire `VideoTransform` metadata and GStreamer `GST_TAG_IMAGE_ORIENTATION`; follows Camera Studio's nabu screen/sensor mapping with no separate rotation app or config.

---

## [Build 2026-11-20]

### ⚙️ Kernel & Boot
- **Sleep:** Defaulted suspend mode to `s2idle` via `mem_sleep_default=s2idle`, avoiding auto-wake on `deep`.

---

## [Build 2026-11-19]

### ⚙️ Kernel & Boot
- **Kernel 7.3.5-2:** Upgraded installer default kernel to 7.3.5-2 with hardware video decoding & charging disconnect fixes.
  - **Media & Iris:** Skip restricted 0-600MB IOVA reservation on legacy VPU5 (SM8150) to restore hardware video decoding (H.264 & HEVC).
  - **Power & Charging:** BMS evaluate direct charge before status update and gate 5s CC sticky window on active direct charge delivery (>500mA) so charger disconnect immediately reflects in sysfs and desktop status bars.
  - **Stylus Charger:** Implement `.poll` file operation for wait queue in IDTP9418 wireless charger.
  - **Packaging:** Synchronized `linux-nabu` and `linux-nabu-headers` 7.3.5-2 packages from the `[nabu]` repository.

### 🖥️ Desktop & Apps
- **Rofi (Wayland):** Integrated native Wayland support into `rofi` with layer-shell protocol support.
- **Waybar Launcher:** Refined launcher on-click action to toggle Rofi cleanly on Wayland.

---

## [Build 2026-11-18]

### ⚙️ Kernel & Boot
- **Kernel 7.3.5-0:** Upgraded installer default kernel to 7.3.5-0 with upstream Linux 7.3.5 merge.
  - **Suspend & Idle:** Save and restore TPIDR2_EL0 across CPU suspend to stabilize PSCI deep sleep and idle.
  - **Bluetooth & WiFi:** Sync Qualcomm WCN3990 NVM baud rate offset and restore legacy advertising on resume.
  - **Audio DSP:** Guard Qualcomm DSP (q6apm/q6prm) callbacks against early uninitialized access during probe.
  - **Storage:** Hardened F2FS atomic writeback and checkpoint SIT/NAT bounds.
  - **Packaging:** Synchronized `linux-nabu` and `linux-nabu-headers` 7.3.5-0 packages from the `[nabu]` repository.

---

## [Build 2026-11-08]

### ⚙️ Kernel & Boot
- **Kernel 7.3.3-0:** Upgraded installer default kernel to 7.3.3-0 with upstream Linux 7.3.3 merge.
  - **Display (120Hz ↔ 60Hz):** Novatek NT36523 panel pen-sync sequencing & vertical front porch (VFP) timing tuned, eliminating gray screen and loss of sync on 60Hz mode switches.
  - **Power & Charging:** PM8150B BMS driver logic corrected to accurately report `Charging` (instead of falsely showing `Discharging`) while plugged in. Enabled LN8000 33W direct fast charge support with 5s CC stickiness.
  - **Audio & Headset:** Added wired 3.5mm headphone playback DAI link in DTS with dedicated PCM channel, and DSP AFE port recovery across suspend.
  - **Stylus (Smart Pen):** Clean suspend/resume handling and bad packet filtering.

### 🖥️ Desktop & Apps
- **system-monitor (v1.3.0):** Added live charging power draw telemetry (W / V / A) with fallback handling for LN8000 idle vs PM8150B buck charging, per-app GPU% usage tracking, IIO SensorProxy live orientation & ambient light sensor, and compact 720×480 layout for 200% GNOME UI scaling.

---

## [Build 2026-11-01]

### ⚙️ Kernel & Boot
- **Kernel 7.3.1-1:** Installer default moved to the 7.3 kernel series (`linux-nabu` / `linux-nabu-headers` from the `[nabu]` repo).
  - **Sleep Stability:** Restored 300ms hardware timer s2idle grace window (`pm_s2idle_set_wake_irq` on PM8941 power key) to eliminate immediate auto-wakeups on power button release.
  - **Keyboard Cover:** Preserved active pin control across display blanking in `xiaomi_keyboard` to prevent I2C bus lockups.
  - **Device Tree:** Cleaned up board model property to display clean `"Xiaomi Pad 5"`.

### 🖥️ Desktop & Apps
- **Plasma:** The full-size Plasma Keyboard add-on (`plasma-keyboard-full-layout`) is installed and enabled by default for the `user` account, with English and both Hindi layouts (`en_US`, `hi_IN`, `hi_IN_inscript`) available via the globe key.
- **Plasma:** Removed `oskb` so the full-size Plasma Keyboard is the only on-screen keyboard.
- **GNOME:** Added `evolution-data-server` to fix repeated `gnome-shell-calendar-server` crashes from missing `libecal`/`libedataserver` sonames.

---

## [Build 2026-10-16]

### ⚙️ Kernel & Boot
- **Kernel 7.2.10-1:** Upgraded to the Linux 7.2 branch with SM8150 platform enablement.
  - **GPU Interconnect Bandwidth Voting:** Enabled memory bus bandwidth voting for Adreno 640 GPU (`dts: qcom: sm8150: wire GPU DDR bandwidth votes`), eliminating compositor stuttering and rendering stalls.
  - **PMIC & Battery Handover:** Fixed PM8150B fuel gauge current and charging status reporting natively in `qcom_bms`.

---

## [Build 2026-10-08]

### ⚙️ Kernel & Boot
- **Kernel 6.18.55-1:** Updated to new 6.18 LTS branch.
  - **Display Fixes:** Resolved DSI PLL lock failures and restored PM runtime resume for more stable boot and UEFI handover.
  - **Storage:** Added Samsung UFS compatibility via DT frequency tables and reset quirks.
  - **Hardware Support:** Full support for OV13B10/OV8856 cameras, SM8150 audio (24-bit mic), and PM8150B SMB5 charger with USB-PD sink.

### 🖥️ Desktop & Apps
- **stylus-popup:** Added "Dynamic Island" style status pill for the stylus.
  - Displays pen battery/charging state via `wlr-layer-shell`.
  - Supports Gen 1/Gen 2 detection and customizable side-button shell commands.
- **iio-sensor-proxy (3.9-5):** Added proximity sensor support by decoding the Xiaomi `sar_algo_1` sensor data.

---

## [Build 2026-09-30]

### ⚙️ Kernel & Boot
- **Kernel 6.14.11-10.1:** Backlight reliably turns back on after wake from sleep (KTZ8866 PM resume hook).
- **Suspend/Sleep:** Faster and cleaner sleep entry (grace period reduced to 300ms).
- **Sensors & Subsystems:** Stable FastRPC/SLPI sensor communication over QRTR.

### 🖥️ Desktop & Apps
- **Auto-Rotation Fixed:** Accelerometer orientation, ambient light, and compass now work reliably in KDE Plasma and GNOME without crashing (`iio-sensor-proxy` 3.9-4).
- **Tablet Mode CPU Fix:** Reduced daemon idle CPU usage from ~10% down to **0.0%**; unprivileged mode toggle via `/run/nabu-tablet-mode/mode` (`nabu-tablet-mode` 1.0.0-11).
- **Auto-Brightness:** Daemon automatically reconnects to sensors after sleep/wake (`nabu-autobrightness` 1.0.0-3).
- **Camera Studio:** Added tap-to-focus autofocus, manual focus slider, video recording, and tablet rotation tracking (`camera-studio` 1.0.6-1).
- **Repository Setup:** `[nabu]` repo now prioritizes over upstream mirrors to prevent version conflict warnings.
- **Package Changelogs:** Terminal highlights during `pacman -Syu` and native query support (`pacman -Qc`).
- **Kernel Backup Cleaner:** Added `nabu-kclean` tool to safely clean up old backup UKIs and module trees (*.old) created during kernel updates.

### ⚠️ Known Issues
- **Audio:** Minor crackling at maximum volume.
- **Camera:** Image processing not on par with Android; Qualcomm ISP tuning is WIP.

---

## [Build 2026-09-24]

### ⚙️ Kernel & Boot
- **Kernel 6.14.11-10:** Merged `6.14` branch with MIDI, suspend/wake, VPU, NTFS3 & Bluetooth audio fixes.
- **Headers & DKMS:** Pre-installed for on-device module builds (e.g. DisplayLink).
- **Safe UKI Boot:** Auto-regenerates the UKI on kernel install/upgrade, keeping the previous known-good copy (`uki-regenerate`).
- **Default Kernel:** Installer default updated to `6.14.11-10`.

### 🖥️ Desktop & Apps
- **DisplayLink:** Out-of-the-box USB monitor support (`evdi` + service enabled).
- **nabu-torch:** Flashlight app with brightness slider on GNOME & Plasma.
- **Lighter Base:** Trimmed redundant packages to improve performance.

### ⚠️ Known Issues
- **Rotation:** Sensor may pause after sleep (recovery fix in progress).
- **Audio:** Minor crackling at maximum volume.
- **Camera:** Image processing not on par with Android; Qualcomm ISP tuning is WIP.

---

## [Build 2026-09-18]

### 🚀 Initial Release
- **Desktops:** Separate disk images for KDE Plasma and GNOME.
- **HW Video Decode:** Iris/Venus accelerated playback via `iris-vaapi`.
- **Audio & BT:** Quad CS35L41 speakers with ALSA/PipeWire; Bluetooth 5.0.
- **Brightness:** Ambient light sensor support on Plasma & GNOME.
- **Touch & Pen:** 10-point multi-touch and Xiaomi Smart Pen stylus.
- **Cameras:** Front & rear camera support via `camera-studio`.
- **Multi-Boot:** Bundled DBKP + rEFInd bootloader for Windows/Android/Linux.
