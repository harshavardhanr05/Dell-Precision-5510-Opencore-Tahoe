# Dell Precision 5510 — OpenCore EFI for macOS Tahoe 26

OpenCore 1.0.8 EFI for the **Dell Precision 5510** (i7-6820HQ, Skylake). It boots **macOS Tahoe 26.7.3** and also boots **macOS Sequoia 15** from the same EFI.

<p align="center">
  <img src="screenshots/about-this-mac.png" width="300" alt="About This Mac — macOS Tahoe 26.7.3 on Dell Precision 5510">
  &nbsp;&nbsp;
  <img src="screenshots/neofetch.png" width="560" alt="neofetch — macOS 26.7.3 25G342, MacBookPro16,1, i7-6820HQ, HD Graphics 630">
</p>

> [!WARNING]
> **This EFI contains my machine's SMBIOS identity** (serial number, MLB, UUID and ROM). If you use it on another machine, generate your own first. See [SMBIOS](#smbios).

---

## Hardware

| Component | Model | Status in macOS |
|---|---|---|
| CPU | Intel Core i7-6820HQ (Skylake, 4C/8T) | ✅ Native power management (CPUFriend + `SSDT-PLUG`), minimum clock 2.7 GHz, BD PROCHOT off, see [CPU performance](#cpu-performance) |
| iGPU | Intel HD Graphics 530 | ✅ Spoofed as Kaby Lake (`0x59160000`), full Metal acceleration, HDMI + USB-C DisplayPort |
| RAM | 32 GB DDR4 (2×16 GB, dual channel) | ✅ |
| dGPU | NVIDIA Quadro M1000M | ⛔ Disabled (`SSDT-DGPU`), not supported by macOS |
| Wi-Fi / Bluetooth | Intel Dual Band Wireless-AC 8260 | ✅ Wi-Fi (AirportItlwm) and Bluetooth (IntelBluetoothFirmware) |
| Audio | Realtek ALC3266 (ALC298) | ✅ Speakers and headphones (AppleALC layout 13 + SimpleHDA on Tahoe). ⚠️ Headset mic not working, see [Known issues](#known-issues) |
| Touchpad | I2C HID | ✅ VoodooI2C + VoodooI2CHID, including gestures |
| Touchscreen | USB HID (4K panel) | ⛔ Off by default: its driver panics macOS on every restart/shutdown. Can be switched back on, see [Touchscreen](#touchscreen) |
| Keyboard | PS/2 | ✅ VoodooPS2Controller |
| Card reader | Realtek RTS525A | ✅ Sinetek-rtsx |
| Storage | NVMe | ✅ NVMeFix |
| Display | Internal 4K UHD (3840×2160) | ✅ All scaled modes, including "More Space" |

## Software

| | |
|---|---|
| Bootloader | OpenCore **1.0.8** (RELEASE) |
| Tested macOS | **Tahoe 26.7.3 (25G342)**, Sequoia 15 (dual boot) |
| SMBIOS | `MacBookPro16,1` (supported by Tahoe) |
| SIP | `csr-active-config` = `03080000` (needed for Sequoia's OCLP Wi-Fi patch) |
| SecureBootModel | `Disabled` |

## Status

### Working on Tahoe
- **Boot:** boots Tahoe and Sequoia from the same EFI.
- **Graphics:** full acceleration, 2048 MB VRAM, Metal.
- **Scaled 4K modes:** "More Space" (*looks like* 2560×1440) works without flicker. It flickered with the previous RAM and stopped after upgrading to 32 GB (2×16 GB). The likely reason is more memory bandwidth for the iGPU (dual channel), which draws scaled modes at 5120×2880 in system RAM. If you see flicker, check that both RAM slots hold a matched pair.
- **External displays:** HDMI (up to 120 Hz) and USB-C → DisplayPort (up to 144 Hz). USB-C must be connected **at boot**; unplugging and replugging it doesn't bring it back. If HDMI stays black, the monitor is probably set above 120 Hz: lower the refresh rate in System Settings → Displays.
- **Wi-Fi:** native Tahoe AirportItlwm, **no OCLP root patch needed**.
- **Audio:** speakers and headphone jack.
- **Bluetooth:** Intel 8260 Bluetooth (lshbluesky IntelBluetoothFirmware fork).
- **USB:** all ports (USBToolBox map).
- **Touchpad:** multi-touch gestures (VoodooI2C).
- **Restart and shutdown:** clean, no hang and no panic report on the next boot.
- **Sleep / wake:** the display comes back after waking (tested: more than 30 minutes asleep on battery).
- **Card reader:** Realtek, via Sinetek-rtsx.
- **Boot experience:** clean, with no verbose text or OpenCore logging.

### Not working / not supported
- **NVIDIA Quadro M1000M:** disabled. macOS has no driver for it.
- **Touchscreen:** off by default, see [Touchscreen](#touchscreen).
- **AirDrop / AWDL:** the Dell can see other devices and send to them, but nothing can see it, so it can't receive. The 8260 can't fix this in software: Intel Bluetooth can't advertise over Bluetooth LE, and AirportItlwm has no AWDL. [ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) adds AirDrop only for Wi-Fi 6/6E cards. Swapping in an Intel AX210/AX200 (M.2 2230) would get two-way AirDrop with ForbiddenItlwm + BTLEAdvFixup.
- **WPA3-only Wi-Fi networks:** not supported by the Tahoe AirportItlwm alpha.

## Known issues

1. **Random kernel panics during boot**, on every macOS version since Monterey.
   - Likely cause found: the old `MmioWhitelist` entry `0xFF700020` was a fault address copied from a panic screen, not a region start, so OpenCore never applied it. Now `0xFF000000` (firmware flash, 0x1000 pages) is whitelisted instead. Not confirmed yet.
   - `keepsyms=1` is set so panic reports name the crashing kext.
2. **Combo jack (3.5 mm).** Three problems remain (layout 13):
   - **Plugging in isn't always detected.** Workaround: sleep and wake the machine.
   - **Headphone quality can drop after the codec idles.** Workaround: keep an input (mic) active in System Settings → Sound. Layout 28 avoided this.
   - **Headset mic doesn't work** on any layout. It needs an ALCPlugFix config with the right verbs for this codec; a codec dump from Linux (`cat /proc/asound/card*/codec#0`) is needed to write it.

## Touchscreen

The touchscreen is **off by default** because its driver crashes macOS on every restart and shutdown.

**Why.** macOS has no built-in touchscreen driver. The only thing that drives this panel's USB touchscreen is the touchscreen driver inside VoodooI2CHID. When macOS shuts down and removes that USB device, the driver makes it crash (`IOHIDDevice::didTerminate` in the panic report). The screen sticks at the wallpaper, you have to hold the power button, and the next boot shows "your computer restarted because of a problem". This is a known VoodooI2CHID bug with USB touchscreens ([VoodooI2C #507](https://github.com/VoodooI2C/VoodooI2C/issues/507)) and has no upstream fix yet.

**What this EFI does.** `EFI/OC/Kexts/VoodooI2CHID.kext` has an edited `Info.plist`: its four touch drivers (Multitouch, Precision Touchpad, Stylus, Touchscreen) only attach to I2C devices (`IOPropertyMatch` → `Transport` = `I2C`). The touchpad is I2C, so it works as before. The kext code itself is unchanged.

**Two versions of the kext:**

| Kext | Where | Touchscreen | Restart / shutdown / sleep |
|---|---|---|---|
| Patched (default) | `EFI/OC/Kexts/VoodooI2CHID.kext` | ❌ | ✅ clean, sleep/wake works |
| Original (VoodooI2C 2.9.1) | `extras/touchscreen/VoodooI2CHID.kext` | ✅ | ❌ panics every time, display stays black after wake |

Both have the same name and bundle path, so `config.plist` doesn't change when you switch.

### Turning the touchscreen on

1. Mount the EFI partition: `sudo diskutil mount disk0s1`. Check the disk with `diskutil list` if yours isn't `disk0s1`.
2. Back up the patched kext, then put the original in its place:
   ```bash
   mv /Volumes/EFI/EFI/OC/Kexts/VoodooI2CHID.kext ~/Desktop/VoodooI2CHID-patched.kext
   cp -R extras/touchscreen/VoodooI2CHID.kext /Volumes/EFI/EFI/OC/Kexts/
   ```
3. Reboot. Touch now works, but every restart and shutdown will panic, and the display stays black after sleep. To turn off without a panic, hold the power button once the screen sticks.

### Turning it off again

```bash
sudo diskutil mount disk0s1
rm -rf /Volumes/EFI/EFI/OC/Kexts/VoodooI2CHID.kext
cp -R EFI/OC/Kexts/VoodooI2CHID.kext /Volumes/EFI/EFI/OC/Kexts/
```

Run these from this repo's folder, or use the copy you saved on the Desktop. Reboot. If you're stuck in a panic loop, boot from a USB stick with this EFI and swap the kext from there.

## CPU performance

Tuned for responsiveness, like ThrottleStop on Windows:

| Setting | How | ThrottleStop equivalent |
|---|---|---|
| Energy Performance Preference 0 (maximum performance; stock MacBookPro16,1 is 0x80) | `CPUFriendDataProvider.kext` | Speed Shift EPP |
| Minimum clock 2700 MHz (stock 1300 MHz) | `CPUFriendDataProvider.kext` (LFM byte) | Raised minimum multiplier |
| BD PROCHOT off | `SimpleMSR.kext` | BD PROCHOT checkbox |

**SimpleMSR.** This is [arter97/SimpleMSR](https://github.com/arter97/SimpleMSR) 1.0 with one binary patch. The original writes `0` to the whole power-control register `0x1FC`, which also turns off C1E and other settings. The patched kext clears only bit 0 (BD PROCHOT): `mov ecx,0x1FC; rdmsr; and al,0xFE; wrmsr`. It does this at boot and after every wake. Check with VoltageShift: `voltageshift read 0x1FC` should end in `...01011110`.

**Not possible on this machine.** Undervolting: the Dell BIOS locks it (VoltageShift reports `OC_Locked`). Higher power limits: PL1 45 W / PL2 56 W are already Intel's maximum for the i7-6820HQ. Under sustained full load the cooling is the limit (about 28–30 W at 98 °C), and macOS pulls back by idling the cores. A repaste, the BIOS "Ultra Performance" thermal mode, and raising the back of the laptop help more than any software setting.

**A different minimum clock.** Replace `EFI/OC/Kexts/CPUFriendDataProvider.kext` with one from `extras/cpu/`, renamed to `CPUFriendDataProvider.kext`. Nothing in `config.plist` changes.

| Kext | Minimum clock |
|---|---|
| `EFI/OC/Kexts/CPUFriendDataProvider.kext` (default) | 2700 MHz |
| `extras/cpu/CPUFriendDataProvider-LFM2000.kext` | 2000 MHz (less heat at idle) |
| `extras/cpu/CPUFriendDataProvider-LFM1300.kext` | 1300 MHz (previous default, best battery) |

All three use EPP 0. To turn BD PROCHOT back on, disable `SimpleMSR.kext` in `config.plist` (Kernel → Add).

## Audio layouts

The codec is a Realtek ALC3266, which AppleALC treats as an **ALC298**. The layout is set with `alcid=` in `boot-args`. It overrides `layout-id` in DeviceProperties, so only change `alcid`.

**To try another layout:** in OpenCore Configurator open NVRAM → Add → `7C436110-AB2A-4BBB-A880-FE41995C9F82` → `boot-args`, change the number after `alcid=`, save and reboot. No NVRAM reset is needed. Check it applied with `nvram 7C436110-AB2A-4BBB-A880-FE41995C9F82:boot-args`.

**What to test on each layout:** speakers, headphones (detected on plug-in *and* on re-plug, without sleeping), headphone quality after 5–10 min with no mic open, headset mic, internal mic.

### Tested on this machine

| `alcid` | AppleALC layout | Result |
|---|---|---|
| **13** | InsanelyDeepak, generic ALC298 | **Current.** Audio works. No headset mic. |
| 28 | vusun123, Dell XPS 9x50 (same board) | Best so far: headphones detected on first plug-in, quality stays good with no mic open. Re-plug not detected, no headset mic. Later stopped producing audio (a cold boot wasn't tried, so worth retesting). |
| 16 | Ping, Dell Precision 5520 | Original layout. Plug-in only detected after sleep/wake, headphone quality drops unless a mic input is kept active, no headset mic. |
| 72 | KNNSpeed, Dell XPS 9560 | No headset mic. |
| 3 | Mirone, generic ALC298 | No headset mic. |

### Not tested yet (other ALC298 layouts in AppleALC)

Most worth trying first, as they're Dell laptops with the same codec:

| `alcid` | AppleALC layout |
|---|---|
| 15 | Piscean, Dell Precision 5540 |
| 32 | smallssnow, Dell XPS 9570 |

The rest:

| `alcid` | AppleALC layout |
|---|---|
| 11 | Rockjesus.cn, Alienware 17 R4 2.1ch |
| 17 | skyfever, Samsung NT950SBE |
| 21 | Andres ZeroCross, Lenovo 720S-15IKB |
| 22 | Andres ZeroCross, Razer Blade 14 2017 |
| 29 | vusun123, Lenovo X270 |
| 30 | Constanta, Xiaomi Mi Notebook Air 13.3 Fingerprint 2018 |
| 33 | RockJesus.cn, Surface Laptop 1st gen |
| 47 | Daliansky, ThinkPad T470p |
| 66 | lgs3137, MECHREVO S1 |
| 69 | mbarbierato, Surface Go 2 |
| 94 | idalin, Lenovo Yoga C940 |
| 98 | sunbo, Lenovo Yoga 9 15IMH5 |
| 99 | Daliansky, Xiaomi Pro |

List taken from AppleALC's `Resources/ALC298/Info.plist`. The headset mic probably won't work on any layout by itself: on this board it also needs a userspace helper (ALCPlugFix) sending the right verbs, see [Known issues](#known-issues).

**If audio goes silent on a layout that used to work,** try a cold boot first: shut down (not restart), unplug the charger, wait 30 seconds, power on.

## Before you use it

1. On another machine, generate your own SMBIOS (see below).
2. Use the usual Dortania Skylake laptop BIOS settings. See the [Dortania Skylake laptop guide](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/skylake.html).
3. Test from a USB stick first: copy `EFI/` to the root of the USB's EFI partition.

### SMBIOS

`config.plist` includes the full `MacBookPro16,1` SMBIOS identity for my machine, kept here for quick access.

To use this EFI on another machine, generate a new `MacBookPro16,1` serial with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) or OCAT. Then replace these keys under `PlatformInfo → Generic`:

- `SystemSerialNumber`
- `MLB`
- `SystemUUID`
- `ROM`: use that machine's NIC MAC address.

Check the new serial on [Apple's coverage page](https://checkcoverage.apple.com). It should come back as **invalid**, so it can't clash with a real Mac.

## Installing Tahoe

1. Boot your existing macOS (Sequoia) with this EFI. Confirm everything still works.
2. Create a new APFS volume, at least ~40 GB plus room for your apps.
3. Run *Install macOS Tahoe* and target the new volume. A bootable installer USB works too.
4. Boot Tahoe through this EFI.

### Post-install on Tahoe

- **Audio (required for headphones):** install [`SimpleHDA-HAL-1.0.2.pkg`](SimpleHDA-HAL-1.0.2.pkg) inside Tahoe, then reboot.
  - It places Apple's signed `AppleHDAHALPlugIn.bundle` in `/Library/Audio/Plug-Ins/SimpleHDA/`. That gives CoreAudio the AppleHDA-specific controls, including headphone switching. Speakers work without it, but the headphone jack doesn't.
  - It doesn't modify the system volume.
  - To uninstall: `sudo zsh Tools/uninstall_hal.zsh` from the [SimpleHDA release](https://github.com/laobamac/SimpleHDA/releases).
- **Do not run the OCLP root patch on Tahoe.** Wi-Fi on Tahoe uses the native AirportItlwm build and needs no patch. Applying OCLP's *Modern Wireless* patch on Tahoe with `amfi=0x80` left the system stuck at boot in testing.
  - **Recovery:** boot Recovery and run `bless --mount "/Volumes/<Tahoe>" --bootefi --last-sealed-snapshot`.

## How Wi-Fi works across Sequoia and Tahoe

Kexts are limited to the macOS versions they suit, so one EFI serves both systems:

| Kext / entry | Sequoia (Darwin 24) | Tahoe (Darwin 25) |
|---|---|---|
| `AirportItlwm.kext` 2.3.0 (Ventura build) | ✅ | ⛔ |
| `IOSkywalkFamily.kext` + `IO80211FamilyLegacy.kext` | ✅ | ⛔ |
| Block `com.apple.iokit.IOSkywalkFamily` | ✅ | ⛔ |
| `AirportItlwm-Tahoe.kext` 2.4.0-alpha ([laobamac fork](https://github.com/laobamac/itlwm)) | ⛔ | ✅ |

- **Sequoia:** needs the OCLP *Modern Wireless* root patch, applied once inside Sequoia. Sequoia also needs the patch re-applied after each Sequoia update.
  - OCLP only offers that patch when it sees a Broadcom card. This config no longer spoofs the card, so before re-patching, temporarily add the spoof back:
    ```
    DeviceProperties → Add → PciRoot(0x0)/Pci(0x1C,0x0)/Pci(0x0,0x0)
        IOName  (String)  pci14e4,43a0
    ```
  - Remove it again afterwards. Otherwise OCLP will offer the Wi-Fi patch on Tahoe too.
- **Tahoe:** works with no patch.

## Graphics notes

- **Kaby Lake spoof:** the HD 530 is spoofed as a Kaby Lake HD 620 with `device-id 16590000` and `AAPL,ig-platform-id 00001659` (as in the [dnsdk](https://github.com/dnsdk/Dell-Precision-5510-macOS) and [xyx208](https://github.com/xyx208/xps9550-macos-Sequoia) configs). The HD 630 spoof (`0x591B0000`) gave acceleration but never drove an external display. Apple removed the Skylake driver in Ventura, and Tahoe still ships the Kaby Lake driver.
- **Native Skylake doesn't work on Tahoe.** Native Skylake IDs plus OCLP's Skylake root patch were tested. An unpatched Tahoe never reaches a GUI on this machine without a working iGPU driver, even with `-igfxvesa`, so the OCLP patch can't be applied.
- **The memory patch breaks the 4K panel.** `framebuffer-stolenmem 00003001` / `framebuffer-fbmem 00009000` (19 MB / 9 MB) **breaks boot** on the 4K panel, which needs about 33 MB for its framebuffer. Don't add them.
- **External display tweaks:** `dpcd-max-link-rate 0x14` for the 4K eDP panel; HDMI connector patch on con1 ([krim404 #174](https://github.com/krim404/DellXPS15-9550-OSX/pull/174)), plus HDMI 2.0 (`enable-hdmi20` / `-cdfon`), and `agdpmod=vit9696` so the MacBookPro16,1 graphics policy doesn't disable external outputs. Hackintool shows both HDMI and USB-C DisplayPort on con1 (bus 5, pipe 0x12). Keep `force-online` and `igfxonln=1`: removing them (and the pipe patches) makes USB-C hot-plug work, but both screens lag while an external display is connected.

## Contents

```
EFI/
├── BOOT/BOOTx64.efi
└── OC/
    ├── OpenCore.efi
    ├── ACPI/        SSDT-DGPU, -FixShutdown, -GPRW, -PCI0, -PLUG, -PNLF, -PS2K, -TPDX, -TYPC, -USBX
    ├── Drivers/     OpenRuntime, OpenCanopy, OpenHfsPlus, ToggleSipEntry, ResetNvramEntry
    ├── Kexts/
    ├── Resources/   OpenCanopy theme (blackosx BsxM1)
    └── config.plist
SimpleHDA-HAL-1.0.2.pkg   CoreAudio HAL component for SimpleHDA (install inside Tahoe)
extras/touchscreen/VoodooI2CHID.kext   original VoodooI2CHID: touchscreen works, but restart/shutdown panic (see Touchscreen)
extras/cpu/                            CPUFriendDataProvider with 2000 / 1300 MHz minimum clock (see CPU performance)
screenshots/
```

### Kexts

| Kext | Version | Loads on |
|---|---|---|
| Lilu | 1.7.2 | all |
| VirtualSMC + SMCBatteryManager, SMCProcessor, SMCDellSensors | 1.3.8 | all |
| WhateverGreen | 1.7.1 | all |
| AppleALC | 1.9.8 | all |
| SimpleHDA ([laobamac](https://github.com/laobamac/SimpleHDA)) | 1.0.2 | Tahoe only |
| VerbStub | 1.0.3 | all |
| CPUFriend + CPUFriendDataProvider (EPP 0, minimum clock 2700 MHz) | 1.3.0 / 1.0.1 | all |
| SimpleMSR ([arter97](https://github.com/arter97/SimpleMSR), patched: BD PROCHOT bit only) | 1.0 | all |
| NVMeFix | 1.1.3 | all |
| VoodooI2C + VoodooI2CHID (I2C-only matching, see [Touchscreen](#touchscreen)) | 2.9.1 / 1.0 | all |
| VoodooPS2Controller + VoodooInput | 2.3.7 / 1.1.6 | all |
| BrightnessKeys | 1.0.3 | all |
| Sinetek-rtsx ([cholonam](https://github.com/cholonam/Sinetek-rtsx)) | 9.0 | all |
| USBToolBox + UTBMap | 1.2.0 / 1.1 | all |
| IntelBluetoothFirmware + IntelBTPatcher ([lshbluesky fork](https://github.com/lshbluesky/IntelBluetoothFirmware)) | 2.5.3 | all |
| BlueToolFixup | 2.7.2 | all |
| AirportItlwm (Ventura build) + IOSkywalkFamily + IO80211FamilyLegacy | 2.3.0 | Sequoia only |
| AirportItlwm-Tahoe ([laobamac fork](https://github.com/laobamac/itlwm)) | 2.4.0-alpha | Tahoe only |

`UTBMap.kext` carries the Tahoe-style USB port keys (`usb-port-type`, `usb-port-number`) alongside the older ones.

### Boot-args

```
keepsyms=1 darkwake=1 igfxonln=1 -cdfon alcid=13 shda-lang=en -lilubetaall amfi=0x80 unfairgva=7
```

| Arg | Purpose |
|---|---|
| `keepsyms=1` | Panic reports show symbol names (to find the kext behind the boot panics) |
| `alcid=13` | Audio layout 13 (generic ALC298). It overrides `layout-id 72` in DeviceProperties. Layout 28 (Dell XPS 9x50) kept headphone quality from degrading when the codec idles, but later stopped producing audio, so 13 is used. If audio goes silent on any layout, try a cold boot (shut down, unplug the charger, wait 30 s) before changing layouts. |
| `shda-lang=en` | English audio device names. Without it SimpleHDA falls back to Chinese (内建输出 etc.) because this config doesn't set `prev-lang:kbd` ([SimpleHDA #10](https://github.com/laobamac/SimpleHDA/issues/10)). |
| `igfxonln=1` | Forces all displays online (fixes wake and hot-plug issues). |
| `-cdfon` | HDMI 2.0 |
| `unfairgva=7` | DRM / hardware video decoding fix for iGPU-only SMBIOS (Apple Music / Apple TV playback) |
| `amfi=0x80` | AMFI relaxed. Needed for Sequoia's OCLP-patched Wi-Fi. |
| `-lilubetaall` | Allows Lilu plugins on newer macOS than they declare |

Add `-v` for verbose boot when troubleshooting.

## Changes from the original Sequoia EFI

- **OpenCore:** updated to **1.0.8**. Binaries and drivers were updated and `HideVerbose` was added to the driver entries. The unused `CleanNvram.efi` was removed.
- **Kexts:** all Acidanthera kexts updated to their latest releases. USBToolBox updated to 1.2.0 (Tahoe support).
- **Bluetooth:** IntelBluetoothFirmware / IntelBTPatcher switched to the **lshbluesky** 2.5.3 fork. Upstream stops at Sequoia.
- **Audio:** **SimpleHDA** added, because Tahoe removed AppleHDA.
- **Wi-Fi:** split by macOS version (see above). The Broadcom IOName spoof was removed.
- **Logging and verbose:** OpenCore logging is disabled (`Target 0`) and `-v` was removed.

## Credits

- [Acidanthera](https://github.com/acidanthera): OpenCore, Lilu, WhateverGreen, AppleALC, VirtualSMC, NVMeFix, CPUFriend, BrcmPatchRAM, VoodooPS2
- [OpenIntelWireless](https://github.com/OpenIntelWireless): itlwm / AirportItlwm, IntelBluetoothFirmware
- [laobamac](https://github.com/laobamac): SimpleHDA and the Tahoe AirportItlwm fork
- [lshbluesky](https://github.com/lshbluesky): IntelBluetoothFirmware fork for Tahoe
- [USBToolBox](https://github.com/USBToolBox), [VoodooI2C](https://github.com/VoodooI2C), Sinetek-rtsx, BrightnessKeys
- [Dortania](https://dortania.github.io) guides and the [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher) team
- [5T33Z0's OCLP4Hackintosh](https://github.com/5T33Z0/OCLP4Hackintosh) notes

## Disclaimer

Provided as-is for educational use. Back up your data and test from a USB stick before replacing your internal EFI. No warranty: you use this at your own risk.

## Changes on 2026-11-30

- **CPU performance:** minimum clock raised from 1300 to 2700 MHz (CPUFriendDataProvider), and BD PROCHOT turned off with a patched SimpleMSR. The other minimum clocks are in `extras/cpu/`. See [CPU performance](#cpu-performance).
- **Restart / shutdown fixed.** The hang at the wallpaper, and the panic report on the next boot, came from VoodooI2CHID's touchscreen driver crashing (`IOHIDDevice::didTerminate`) while macOS removed the USB touchscreen. VoodooI2CHID's touch drivers now attach only to I2C devices. The touchpad is unaffected. The touchscreen is off as a result.
- **Scaled 4K flicker gone** after the RAM upgrade to 32 GB (2×16 GB). Removed from Known issues.
- **Sleep / wake fixed** by the same change: the display used to stay black after waking. Tested with more than 30 minutes asleep on battery. The original kext is in `extras/touchscreen/`; see [Touchscreen](#touchscreen) for how to switch.

## Changes on 2026-11-28

- **Shutdown:** removed `SSDT-ZPTS`. It defined `\_PTS` a second time, so `SSDT-FixShutdown` never loaded.
- **Boot panics:** `MmioWhitelist` now whitelists `0xFF000000`. The old `0xFF700020` entry never matched a region and is disabled.
- **External displays:** added `agdpmod=vit9696` to the iGPU and switched the spoof to `0x59160000` / device-id `0x5916`. HDMI (≤120 Hz) and USB-C DisplayPort (≤144 Hz, connected at boot) now work.
- **Picker:** the stray "EFI" entry is hidden with `.contentVisibility`. Added `ResetNvramEntry.efi` (press Space in the picker).
- **Kexts:** SimpleHDA 1.0.2 (and HAL pkg 1.0.2), Sinetek-rtsx 9.0. Removed the unused Broadcom kexts (AirportBrcmFixup, BrcmPatchRAM3, BrcmFirmwareData, BrcmBluetoothInjector) and the unused Acidanthera picker images.
- **Audio:** layout `alcid=13` instead of 16 (28 was tried first and later stopped producing audio).
- **Boot-args:** added `keepsyms=1` and `shda-lang=en` (English audio device names), removed `-no_compat_check` (Tahoe and Sequoia support MacBookPro16,1).
