<h1 align="center">Arch Linux ARM Installer for Xiaomi Pad 5 (nabu)</h1>

<p align="center">
  <img src="nabu_alarm.png" alt="Arch Linux ARM on the Xiaomi Pad 5 (nabu)" width="600">
</p>

<p align="center">Plasma · GNOME · Hyprland Touch Edition</p>

## Requirements

- Xiaomi Pad 5 (nabu)
- Unlocked bootloader
- Android Platform Tools (`fastboot`) for single boot, or [Hybrid TWRP](https://github.com/Kumar-Jy/twrp_device_xiaomi_nabu/releases/tag/mod-hybrid) for dual/triple boot
- Installer zip from [Releases](https://github.com/Kumar-Jy/Nabu-arch-images/releases/tag/arch-nabu):
  - `arch-nabu-installer-hyprland.zip`
  - `arch-nabu-installer-plasma.zip`
  - `arch-nabu-installer-gnome.zip`
- Optional: kernel packages from [nabu-pkgs](https://github.com/Kumar-Jy/nabu-pkgs/releases/tag/repo)

## Hardware Status

| Feature | Status | Notes |
| :--- | :---: | :--- |
| Display | ✅ | 2.5K 120Hz |
| Touch | ✅ | 10-point |
| GPU | ✅ | Turnip |
| Video decode | ✅ | Iris |
| Audio | ✅ | Quad speakers |
| Mics | ✅ | Built-in |
| Rear camera | ✅ | OV13B10 |
| Front camera | ✅ | OV8856 |
| Torch | ✅ | Dual LED |
| Wi-Fi | ✅ | WCN3990 |
| Bluetooth | ✅ | WCN3990 |
| Sensors | ✅ | Accel/gyro |
| Rotation | ✅ | Auto |
| Auto-brightness | ✅ | ALS |
| Stylus | ✅ | Pressure/tilt |
| Pen charging | ✅ | Magnetic |
| Keyboard | ✅ | Pogo cover |
| Battery | ✅ | Fast charge |
| USB OTG | ✅ | Drives/hubs |
| DisplayLink | ✅ | Dock output |
| DP Alt-Mode | ❌ | No DP routing |
| Widevine L1 | ❌ | L3 only |

## Installation

**Use the Fastboot installer only if you want Arch Linux as your only OS.**
To keep Android or Windows, follow [Dual / triple boot (TWRP)](#dual--triple-boot-twrp).
Do not run `flash-linux.sh` or `flash-linux.bat` on a multi-boot setup.

### Single boot (Fastboot)

This method replaces both Android boot slots with the standalone `DBKP/uefi.img`
and overwrites `userdata` and `cust` on the stock partition layout. Back up your data first.

1. Extract the full `arch-nabu-installer-*.zip` for your desktop edition.
2. Boot fastboot: Power + Volume Down.
3. Run `bash flash-linux.sh` on Linux or `flash-linux.bat` on Windows.

Alternatively, from the extracted folder on a stock partition layout:

```bash
fastboot flash boot_ab DBKP/uefi.img
fastboot flash cust images/esp-single.img
fastboot flash userdata images/rootfs.img
fastboot reboot
```

Single boot uses `userdata` for rootfs and `cust` for ESP.

### Dual / triple boot (TWRP)

For dual boot with Android, or triple boot with Windows + Android + Linux.
The `fastboot boot` command below starts recovery temporarily. Do not manually
flash `uefi.img` to either boot slot for this setup.

1. Boot [hybrid TWRP](https://github.com/Kumar-Jy/twrp_device_xiaomi_nabu/releases/tag/mod-hybrid):

   ```bash
   fastboot boot hybrid-twrp.img
   ```

2. Partitioning:
   - In TWRP: Advanced > Terminal, run `partition`.
   - Create `linux` and `esp`, then Reboot > Recovery.
   - Skip this if Windows is already installed.

3. Triple boot only: install Windows first, then return to TWRP.
   See the [Windows guide](https://github.com/Kumar-Jy/Windows-in-NABU-Without-PC/blob/main/guide/Installation.md).

4. Flash `arch-nabu-installer-*.zip` in TWRP: Install, select the zip, swipe.

5. Reboot > System. rEFInd shows Linux and Android; Windows appears if installed.

Installer actions:

- Format `linux` as ext4 and extract rootfs.
- Patch `boot` with DBKP + UEFI payload.
- Set up ESP with rEFInd and the UKI.
- If Windows setup requires WinPE, the installer temporarily flashes `DBKP/uefi.img` automatically.
- Keep stock boot as failure fallback, then flash patched boot.

Dual/triple boot uses `linux` for rootfs and `esp` for ESP.

## Login

- User: `user`
- Password / sudo: `123456`
- Auto-login is enabled.

## Kernel updates

### TWRP: kernel and rEFInd

Flash `nabu-arch-rEFInd.zip` in TWRP to update the kernel, headers, UKI and rEFInd on an existing Arch install.

### Repo update (`[nabu]`, recommended)
- run this command for official update

```bash
sudo pacman -Syu linux-nabu linux-nabu-headers
```
- after successfully booted into new kernel run this to cleanup older kernel

```bash
sudo kclean
```

### Custom / offline package

Use a package from [nabu-pkgs releases](https://github.com/Kumar-Jy/nabu-pkgs/releases/tag/repo)
or your own build.

```bash
sudo pacman -U linux-nabu-<version>-aarch64.pkg.tar.xz
```

Preview cleanup with `sudo kclean`.

If the tablet will not boot after an update, see [Troubleshooting](TROUBLESHOOTING.md).

## Credits

[Kumar-Jy](https://github.com/Kumar-Jy), [rodriguezst](https://github.com/rodriguezst),
[remtrik](https://github.com/remtrik), [map220v](https://github.com/map220v),
[Project Aloha](https://github.com/Project-Aloha),
[TwinbornPlate75](https://github.com/TwinbornPlate75), [timoxa0](https://github.com/timoxa0).
