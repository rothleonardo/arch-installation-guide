# 1. Preparation: ISO, USB drive and BIOS

## Download the ISO

The ISO is the installer image. Download it only from the [official page](https://archlinux.org/download/).

## Check the file

The download page shows the SHA256 code of the ISO. Compare it with the one of your file, to make sure it was not corrupted or tampered with.

On Linux:

```bash
sha256sum archlinux-*.iso
```

On Windows (PowerShell), with the name of the file you downloaded:

```powershell
Get-FileHash .\FILE_NAME.iso -Algorithm SHA256
```

Both codes must be identical.

## Create the bootable USB drive

Use one of these tools. The USB drive will be erased.

- [Rufus](https://rufus.ie) (Windows): if it asks for the writing mode, choose **DD**.
- [balenaEtcher](https://etcher.balena.io) (Windows, Linux and macOS): pick the ISO, the drive, and flash.
- [Ventoy](https://www.ventoy.net): install Ventoy on the drive, then just copy the ISO into it.

## Set up the BIOS

1. Enter the BIOS (also called UEFI). The key depends on the manufacturer, usually `F2`, `Del`, `F10` or `F12`. Search for your computer or motherboard model.
2. **Disable Secure Boot.** The Arch installer is not signed for it.
3. Make sure the boot mode is **UEFI**, not Legacy or CSM.
4. Boot from the USB drive and choose the Arch Linux option.

When it finishes loading, you get a terminal showing `root@archiso`. The installation happens there.

## Check UEFI mode

```bash
cat /sys/firmware/efi/fw_platform_size
```

The expected result is `64`. If you get an error saying the file does not exist, the computer booted in legacy BIOS mode and this guide does not apply. Go back to the BIOS and enable UEFI mode.

---

[Index](README.md) · [Next →](02-keyboard-internet-clock.md)
