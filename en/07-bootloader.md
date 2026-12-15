# 7. Bootloader (GRUB)

The bootloader is the program the UEFI runs to start Linux. Stay inside `arch-chroot`.

> Prefer another one? Follow [systemd-boot](alternatives/systemd-boot.md) or [Limine](alternatives/limine.md) instead of this page. Install only one.

## Install

```bash
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
```

- `--target` means a 64-bit UEFI computer.
- `--efi-directory` is where the EFI partition is mounted.
- `--bootloader-id` is the name shown in the UEFI boot menu.

## Generate the menu

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

It finds the installed kernels and microcode. `linux-lts` sits in the advanced options submenu.

## If the computer does not show GRUB

Some motherboards ignore the new entry. Also install to the default path, which every UEFI looks for:

```bash
grub-install --target=x86_64-efi --efi-directory=/boot --removable
```

## Leave and reboot

```bash
exit
umount -R /mnt
poweroff
```

- `exit` leaves the chroot.
- `umount -R` unmounts the partitions.
- `poweroff` shuts down.

Remove the USB drive and turn the computer on.

---

[← Previous](06-configure-system.md) · [Index](README.md) · [Next →](08-first-boot.md)
