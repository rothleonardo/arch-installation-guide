# Limine instead of GRUB

A modern bootloader, configured by a single file. Here the EFI partition is mounted at `/boot`.

In `pacstrap`, replace `grub` with `limine`. The commands below run inside `arch-chroot`.

## Copy Limine to the EFI partition

```bash
mkdir -p /boot/EFI/BOOT
cp /usr/share/limine/BOOTX64.EFI /boot/EFI/BOOT/
```

`EFI/BOOT/BOOTX64.EFI` is the default path, which the UEFI finds without any registration.

## Create the configuration

```bash
cat > /boot/limine.conf <<EOF
timeout: 5

/Arch Linux
    protocol: linux
    path: boot():/vmlinuz-linux
    cmdline: root=UUID=$(findmnt -no UUID /) rw
    module_path: boot():/initramfs-linux.img

/Arch Linux (LTS)
    protocol: linux
    path: boot():/vmlinuz-linux-lts
    cmdline: root=UUID=$(findmnt -no UUID /) rw
    module_path: boot():/initramfs-linux-lts.img
EOF
```

`path` is the kernel, `cmdline` its parameters and `module_path` the initramfs. Without `linux-lts`, delete the second block. The microcode needs no line of its own.

**btrfs only:**

```bash
sed -i 's/ rw$/ rw rootflags=subvol=@/' /boot/limine.conf
```

Check with `cat /boot/limine.conf`: the UUID must be filled in.

## Update Limine automatically

The copy on the EFI partition does not update itself. This `pacman` hook redoes the copy:

```bash
mkdir -p /etc/pacman.d/hooks
cat > /etc/pacman.d/hooks/99-limine.hook <<EOF
[Trigger]
Operation = Install
Operation = Upgrade
Type = Package
Target = limine

[Action]
Description = Copying Limine to the EFI partition...
When = PostTransaction
Exec = /usr/bin/cp /usr/share/limine/BOOTX64.EFI /boot/EFI/BOOT/
EOF
```

Continue at [Leave and reboot](../07-bootloader.md#leave-and-reboot).
