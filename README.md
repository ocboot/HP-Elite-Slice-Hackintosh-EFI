# HP Elite Slice — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP Elite Slice** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP Elite Slice** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Elite-Slice-Hackintosh-EFI/releases/download/latest/HP-Elite-Slice-EFI.7z) · [Details](https://ocboot.com/hp-elite-slice-efi/) |
| **HP Elite Slice G2** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Elite-Slice-Hackintosh-EFI/releases/download/latest/HP-Elite-Slice-G2-EFI.7z) · [Details](https://ocboot.com/hp-elite-slice-g2-efi/) |

## Model Notes & BIOS Settings

### HP Elite Slice

Uses an Intel wireless card with drivers included in the EFI.

Tested with a direct HDMI cable; DP output is untested.

Set iGPU memory (DVMT Pre-Allocated) to 128MB in BIOS.

### HP Elite Slice G2

Compact NUC-style mini PC.

Installation may require some trial and error, though this EFI generally supports macOS Big Sur, Monterey, and newer. Tested with macOS installed on a SATA drive; NVMe is also supported.

The DP port may not work (it could not be tested due to lack of a DP monitor during setup), so use a direct HDMI cable without adapters.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-Elite-Slice-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
