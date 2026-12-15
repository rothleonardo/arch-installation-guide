# 8. First boot

Log in with the user you created. From now on, administrator commands use `sudo`.

## Internet

A wired connection should already work. For Wi-Fi:

```bash
nmcli device wifi list
nmcli --ask device wifi connect "NETWORK_NAME"
```

`--ask` prompts for the password, so it does not end up in your command history. If you prefer a screen with menus, use `nmtui`.

Test with `ping -c 3 archlinux.org`.

## Synchronize the clock

```bash
sudo timedatectl set-ntp true
```

## Enable multilib

The `multilib` repository provides 32-bit programs and libraries, used by games and Steam.

```bash
sudo nano /etc/pacman.conf
```

Remove the `#` from **both** lines:

```text
[multilib]
Include = /etc/pacman.d/mirrorlist
```

## Update the system

```bash
sudo pacman -Syu
```

`-S` installs, `y` refreshes the package list and `u` upgrades what is installed.

On Arch, always upgrade the whole system. Installing a package after only `pacman -Sy` can break it. Before upgrading, it is worth reading the [Arch news](https://archlinux.org/news/).

---

[← Previous](07-bootloader.md) · [Index](README.md) · [Next →](09-video-drivers.md)
