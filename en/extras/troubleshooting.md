# Something went wrong

## The system does not boot

No need to reinstall. Boot from the USB drive again, mount the partitions and enter the system:

```bash
mount /dev/ROOT_PARTITION /mnt
mount /dev/EFI_PARTITION /mnt/boot
arch-chroot /mnt
```

With btrfs, mount as on the [btrfs page](../alternatives/btrfs.md#mount). Inside the chroot, redo the step that failed. The most common ones:

- no boot menu: [install the bootloader](../07-bootloader.md) again;
- error loading the kernel: `mkinitcpio -P` and check `cat /etc/fstab`;
- wrong UUID: check with `lsblk -f`.

When done: `exit`, `umount -R /mnt` and `reboot`.

## No internet after installing

```bash
systemctl status NetworkManager
sudo systemctl enable --now NetworkManager
```

If Wi-Fi does not show up, check with `rfkill list` whether it is blocked.

## sudo: the user is not in the sudoers file

Log in as `root` and run `gpasswd -a USERNAME wheel`. Also check the [visudo step](../06-configure-system.md#allow-sudo).

## Signature error when installing packages

Check the clock with `timedatectl`. In the installer, update the keys with `pacman -Sy archlinux-keyring`.
