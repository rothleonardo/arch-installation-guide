# 6. Configure the system

All commands in this chapter run inside `arch-chroot`.

## Time zone

```bash
ln -sf /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime
hwclock --systohc
```

The first line sets the time zone. Replace it with your region and city (press Tab to see the options). The second one writes the time to the motherboard clock.

## Language and formats

The locale sets the language and the format of dates, numbers and currency.

```bash
nano /etc/locale.gen
```

Remove the `#` from the start of the lines you want:

```text
en_US.UTF-8 UTF-8
pt_BR.UTF-8 UTF-8
```

In `nano`, `Ctrl+W` searches, `Ctrl+S` saves and `Ctrl+X` leaves.

Generate the locales and choose the default one:

```bash
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
```

For a system in Brazilian Portuguese, use `LANG=pt_BR.UTF-8`.

## Keyboard

To keep your layout after rebooting:

```bash
echo "KEYMAP=us" > /etc/vconsole.conf
mkinitcpio -P
```

Use the layout you loaded in chapter 2, for example `br-abnt2`. `mkinitcpio -P` rebuilds the initramfs, the small system that loads before the main one, with your keyboard in it.

## Computer name

```bash
echo "PC_NAME" > /etc/hostname
nano /etc/hosts
```

Add to the `hosts` file:

```text
127.0.0.1   localhost
::1         localhost
127.0.1.1   PC_NAME
```

## Passwords and user

Administrator (root) password:

```bash
passwd
```

Create your user and its password. Replace `USERNAME` with any name in lowercase:

```bash
useradd -m -G wheel -s /bin/bash USERNAME
passwd USERNAME
```

- `-m` creates the home folder.
- `-G wheel` puts the user in the group that will be able to use `sudo`.
- `-s /bin/bash` sets its shell.

Nothing appears on screen while you type a password. That is normal. Use different passwords for root and for the user.

## Allow sudo

```bash
EDITOR=nano visudo
```

Search for `wheel` and remove the `#` from this line:

```text
%wheel ALL=(ALL:ALL) ALL
```

Save and leave. Always use `visudo` for this file: it checks for errors before saving.

## Enable the network

```bash
systemctl enable NetworkManager
```

Capital letters matter. `enable` makes the service start on every boot.

---

[← Previous](05-install-base.md) · [Index](README.md) · [Next →](07-bootloader.md)
