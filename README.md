# ThinkPad E — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-6-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ThinkPad E** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ThinkPad E14 E15 R14** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-E-Hackintosh-EFI/releases/download/latest/ThinkPad-E14-E15-R14-EFI.7z) · [Details](https://ocboot.com/thinkpad-e14-e15-r14-efi/) |
| **ThinkPad E450** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-E-Hackintosh-EFI/releases/download/latest/ThinkPad-E450-EFI.7z) · [Details](https://ocboot.com/thinkpad-e450-efi/) |
| **ThinkPad E470 - E470c - E570 - E570c** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-E-Hackintosh-EFI/releases/download/latest/ThinkPad-E470-E470c-E570-E570c-EFI.7z) · [Details](https://ocboot.com/thinkpad-e470-e470c-e570-e570c-efi/) |
| **ThinkPad E480 - E580 - R480** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-E-Hackintosh-EFI/releases/download/latest/ThinkPad-E480-E580-R480-EFI.7z) · [Details](https://ocboot.com/thinkpad-e480-e580-r480-efi/) |
| **ThinkPad Edge E431** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-E-Hackintosh-EFI/releases/download/latest/ThinkPad-Edge-E431-EFI.7z) · [Details](https://ocboot.com/thinkpad-edge-e431-efi/) |
| **ThinkPad Edge E440** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-E-Hackintosh-EFI/releases/download/latest/ThinkPad-Edge-E440-EFI.7z) · [Details](https://ocboot.com/thinkpad-edge-e440-efi/) |

## Model Notes & BIOS Settings

### ThinkPad E14 E15 R14

ThinkPad E15 (i5-10210U, 10th Gen Comet Lake-U) Hackintosh, supports Sonoma 14.6.

Notes: Wi-Fi scanning and turning Wi-Fi on can be slow; on Ventura you may need to open Wi-Fi Settings before networks appear—this seems to be a quirk of this model.

ThinkPad E14 (i5-10210U, 10th Gen Comet Lake-U) Hackintosh, Sonoma 14.7.1.

Swapped in a native/OOB Broadcom Wi-Fi card with native AirDrop and Handoff support; however, Sonoma requires OCLP patches for Wi-Fi (follow the instructions in the EFI package). If you don't want to deal with OCLP, Ventura 13 offers native support. A separate config for Intel Wi-Fi cards is also included—choose according to your card.

Compatible across ThinkPad E14 Gen 1, E15, and R14.

All default configs are configured for Intel Wi-Fi cards.

If the system fails to boot while plugged into AC power, try unplugging the charger before booting—reportedly related to a battery driver quirk.

### ThinkPad E470 - E470c - E570 - E570c

ThinkPad E570 (i5-7200U, 7th Gen classic ThinkPad) Hackintosh on Ventura 13.7.1—runs Ventura very well.

Notes: Added an EFI/config for the 6th Gen CPU variant of E570c supporting Monterey 12.

ThinkPad E470c (i3-6006U, 6th Gen Skylake-U) Hackintosh on Monterey 12.1. Full support for iGPU, audio, USB, Ethernet, battery, keyboard, trackpad, and webcam.

Compatible: E470 / E470c / E570 / E570c.

Shared across 6th and 7th Gen models; for 6th Gen CPUs, use `config-6th.plist`.

### ThinkPad E480 - E580 - R480

The RX 550 dGPU in this laptop is supported in macOS, allowing dual-GPU (dGPU + iGPU) operation—whether macOS actively utilizes the dGPU is unclear, though it is initialized. The default `config.plist` enables dual-GPU support, with the sole side effect that screen brightness cannot be adjusted.

If you prefer iGPU-only operation (which restores brightness control), use `config-igpu.plist`.

The stock Wi-Fi card is reportedly Broadcom and supported, though Ventura 13+ requires OCLP patches (Ventura 13 is recommended). Note that Bluetooth on this Broadcom card does not work on Sonoma 14—only Wi-Fi works.

Compatible models: ThinkPad E480, E580, and R480.

### ThinkPad Edge E440

Supports up to Monterey 12.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ThinkPad-E-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
