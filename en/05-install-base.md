# 5. Install the base system

## Choose the mirrors

Mirrors are the servers packages are downloaded from. `reflector` picks the fastest ones.

```bash
reflector --country Brazil --protocol https --latest 5 --sort rate --verbose --save /etc/pacman.d/mirrorlist
```

Replace `Brazil` with your country. The list is copied to the installed system.

## Install the packages

`pacstrap` installs packages into `/mnt`.

```bash
pacstrap -K /mnt base linux linux-lts linux-firmware base-devel nano networkmanager sudo grub efibootmgr dosfstools intel-ucode
```

**AMD processor?** Replace `intel-ucode` with `amd-ucode`. To find out which one you have, run `lscpu | grep "Model name"`.

| Package | What it does |
|---|---|
| `base` | the minimum Arch system |
| `linux` | the kernel, the core of the system |
| `linux-lts` | a long-term support kernel, a fallback if the main one breaks |
| `linux-firmware` | firmware for Wi-Fi, video and other components |
| `base-devel` | build tools, needed for the AUR |
| `nano` | simple text editor |
| `networkmanager` | manages the network on the installed system |
| `sudo` | lets your user run commands as administrator |
| `grub` | the bootloader, which starts the system |
| `efibootmgr` | registers the bootloader in the UEFI |
| `dosfstools` | tools for the EFI partition (FAT32) |
| `intel-ucode` / `amd-ucode` | processor fixes |

A warning about a missing `/etc/vconsole.conf` may appear during installation. The next chapter solves it.

For btrfs, systemd-boot or Limine, see the packages under [Alternatives](README.md#alternatives).

## Generate the fstab

`fstab` is the file that says which partitions to mount, and where, on every boot.

```bash
genfstab -U /mnt >> /mnt/etc/fstab
cat /mnt/etc/fstab
```

`-U` identifies partitions by UUID, a code that does not change. Check that root, EFI (`/boot`) and swap are all there. Run `genfstab` only once, because `>>` appends to the file and running it again duplicates the lines.

## Enter the new system

```bash
arch-chroot /mnt
```

`chroot` changes the root to the freshly installed system. The prompt changes, and from here on commands act on it.

> Going to use systemd-boot? Enter with `arch-chroot -S /mnt`.

---

[← Previous](04-format-mount.md) · [Index](README.md) · [Next →](06-configure-system.md)
