# systemd-boot instead of GRUB

A simple bootloader that already ships with the system. It needs the EFI partition mounted at `/boot`.

You can drop `grub` from `pacstrap`. Keep `efibootmgr`.

## Enter the system

Use the `-S` option. Without it, `bootctl` cannot create the UEFI entry:

```bash
arch-chroot -S /mnt
```

If you are already in a regular `arch-chroot`, leave with `exit` and enter again.

## Install

```bash
bootctl install
```

You may see a warning that the random seed file is world accessible. To fix it, change `fmask=0022,dmask=0022` to `fmask=0077,dmask=0077` on the `/boot` line of `/etc/fstab`.

## Configure the menu

```bash
cat > /boot/loader/loader.conf <<EOF
default arch.conf
timeout 5
EOF
```

`default` is the entry picked automatically after `timeout` seconds.

## Create the entries

```bash
cat > /boot/loader/entries/arch.conf <<EOF
title   Arch Linux
linux   /vmlinuz-linux
initrd  /initramfs-linux.img
options root=UUID=$(findmnt -no UUID /) rw
EOF

sed -e 's/Arch Linux/Arch Linux (LTS)/' -e 's/-linux/-linux-lts/' \
  /boot/loader/entries/arch.conf > /boot/loader/entries/arch-lts.conf
```

`$(findmnt -no UUID /)` fills in the root UUID. The second part builds the `linux-lts` entry from the first one. Without `linux-lts` installed, do not run the `sed`.

**btrfs only:**

```bash
sed -i 's/ rw$/ rw rootflags=subvol=@/' /boot/loader/entries/*.conf
```

## Check

```bash
cat /boot/loader/entries/*.conf
bootctl list
```

The UUID must be filled in. The microcode needs no line of its own, because the initramfs already includes it.

## Updates

```bash
systemctl enable systemd-boot-update.service
```

The service updates systemd-boot on the EFI partition when there is a new version.

Continue at [Leave and reboot](../07-bootloader.md#leave-and-reboot).
