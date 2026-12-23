# Valeton GP-5 English Patch

Translates the Chinese text inside the **Valeton GP-5** guitar processor firmware into English.

![GP-5 running the patched firmware](GP-5Modded.jpg)

> **This project targets the GP-5, not the GP-50.**
> It is a fork of [kosmo-sys/valeton-english-patch](https://github.com/kosmo-sys/valeton-english-patch), which was originally written for the GP-50. If you own a GP-50, see [GP-50 users](#gp-50-users).

## Overview

`GP-5-PatchToEnglish-v6.ps1` is a PowerShell script that finds the Chinese strings in a GP-5 firmware file and replaces them with English. Each translation is written within the space of the original string, so nothing else in the firmware moves. Your original file is left unchanged, and the result is saved as a new file.

| | |
|---|---|
| Device | Valeton GP-5 |
| Firmware version | V1.0.6 |
| Script | `GP-5-PatchToEnglish-v6.ps1` |
| String region | `0x162348` to `0x1624AC` |

## Before You Start

- Modifying firmware can **permanently damage (brick) your device** and may void its warranty. You do this at your own risk.
- This repository does not include any firmware. You must get the original file from Valeton.
- Installing another official firmware update will remove the translation. This script only supports V1.0.6, so a newer version may need an updated script.

## Requirements

- The original **GP-5 firmware V1.0.6** (`.bin`), from the [Valeton download page](https://www.valeton.net/pages/download)
- Windows PowerShell 5.1+ or PowerShell 7+

## Usage

### 1. Patch the firmware

1. Download this repository and put the firmware file in the same folder as the script.
2. Open PowerShell in that folder.
3. Run the following, changing the file name to match yours:

```powershell
powershell -ExecutionPolicy Bypass -File ".\GP-5-PatchToEnglish-v6.ps1" -input "GP-5 Firmware V1.0.6.bin"
```

The patched file is saved next to the original as `GP-5 Firmware V1.0.6-PatchedToEnglish-v5.bin`. The `v5` in the output name is expected.

### 2. Flash the patched firmware

1. Install the GP-5 software from the [Valeton download page](https://www.valeton.net/pages/download).
2. Connect the GP-5 to your computer via USB and power it on.
3. Open the software and go to the firmware update section.
4. Select the **patched** `.bin` file.
5. Wait for the update to finish. Do not disconnect the device while it is running.

Valeton's [GP-200 series update tutorial](https://www.youtube.com/watch?v=BXEqpVEbuQk) shows a similar process.

## Options

| Option | Description |
|---|---|
| `-input <file>` | Original firmware file (required) |
| `-output <file>` | Output file (default: `<input>-PatchedToEnglish-v5.bin`) |
| `-r <start> <end>` | Hex region to patch (default: `0x162348 0x1624AC`) |
| `--force-patch` | Skip the firmware version check (risky) |
| `--help` | Show brief help |
| `--man` | Show the detailed manual |

## How It Works

1. Checks for the version string `V106` at offset `0x90`.
2. Scans the string region for null-terminated UTF-8 strings.
3. Replaces each Chinese string that has a known translation and fills the leftover space with null bytes. Translations that do not fit are skipped and reported.
4. Writes the result to a new file.

## Troubleshooting

**"This firmware is not V1.0.6"**
The file is for a different version or device. Download the GP-5 V1.0.6 firmware. `--force-patch` skips this check, but string locations can differ between versions, so it may produce broken firmware.

**"File not found"**
Put the firmware in the same folder as the script or give its full path. Keep the quotes if the name contains spaces.

**"Running scripts is disabled on this system"**
Use the full command shown in [Usage](#1-patch-the-firmware), including `-ExecutionPolicy Bypass`.

## Other Scripts in This Repository

These come from the upstream project. For the GP-5, use `GP-5-PatchToEnglish-v6.ps1` as described above.

| Script | Device | Status |
|---|---|---|
| `GP-5-PatchToEnglish-v1_0_6.ps1` | GP-5 V1.0.6 | Upstream's separate version, marked untested on hardware |
| `GP-100-PatchToEnglish-v2.ps1` | GP-100 V2.0 | Marked untested on hardware by upstream |
| `GP-50-PatchToEnglish-v1_0_5.ps1` | GP-50 V1.0.5 | See below |

## GP-50 Users

The original GP-50 script, `GP-50-PatchToEnglish-v1_0_5.ps1`, is kept here for reference. It is for **GP-50 firmware V1.0.5** only. For GP-50 documentation and updates, go to the [upstream project](https://github.com/kosmo-sys/valeton-english-patch).

Never flash firmware made for one model to another.

## Contact

**Nate Park** (GP-5 version): [youlsa@gmail.com](mailto:youlsa@gmail.com)

Bug reports and translation fixes are welcome by email or as a [pull request](https://github.com/youlsaion/valeton-gp5-english-patch/pulls).

## Credits

Based on the GP-50 patch by [kosmo-sys](https://github.com/kosmo-sys).

## License and Disclaimer

Licensed under the [GNU General Public License v3](LICENSE.md).

This is an unofficial project, not affiliated with or endorsed by Valeton. It is provided for educational and right-to-repair purposes, without warranty. The authors and contributors are not liable for any damage, bricked devices, or loss of functionality resulting from its use.
