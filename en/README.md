# Arch Linux installation guide

A step-by-step guide for people who have never installed Arch. Every command and package is explained. At the end you will have a working base system, in text mode, with the essentials installed.

**Main path:** a UEFI computer, the whole disk dedicated to Arch (no dual boot), the ext4 file system and the GRUB bootloader.

> **Warning:** this guide erases everything on the chosen disk. Back up your data before you start.

## Chapters

1. [Preparation: ISO, USB drive and BIOS](01-preparation.md)
2. [Keyboard, internet and clock](02-keyboard-internet-clock.md)
3. [Disk partitioning](03-partitioning.md)
4. [Format and mount the partitions](04-format-mount.md)
5. [Install the base system](05-install-base.md)
6. [Configure the system](06-configure-system.md)
7. [Bootloader (GRUB)](07-bootloader.md)
8. [First boot](08-first-boot.md)
9. [Video drivers](09-video-drivers.md)
10. [Essential packages](10-essential-packages.md)
11. [AUR and yay](11-aur.md)

## Alternatives

These replace parts of the main path. Read them before you start if you want to use one.

- [btrfs instead of ext4](alternatives/btrfs.md)
- [systemd-boot instead of GRUB](alternatives/systemd-boot.md)
- [Limine instead of GRUB](alternatives/limine.md)

## Extras

- [Hibernation](extras/hibernation.md)
- [Printers and scanners](extras/printers.md)
- [Something went wrong](extras/troubleshooting.md)

## How to read the commands

- Type each line and press Enter.
- Text in CAPITALS, such as `/dev/ROOT_PARTITION` or `NETWORK_NAME`, must be replaced with your own.
- `sudo` runs a command as administrator. During installation you already are the administrator (root), so it only shows up after the first boot.

The [ArchWiki](https://wiki.archlinux.org/title/Installation_guide) is the official reference. If anything here differs from it, the wiki is more up to date.
