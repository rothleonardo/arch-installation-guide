# 2. Keyboard, internet and clock

## Keyboard layout

The installer starts with the US layout. To use another one, for example Brazilian ABNT2:

```bash
loadkeys br-abnt2
```

To list all available layouts (press `q` to leave):

```bash
localectl list-keymaps
```

## Bigger font (optional)

```bash
setfont ter-120b
```

For an even bigger font, use `ter-132b`. The fonts live in `/usr/share/kbd/consolefonts/`.

## Internet

Test whether you are already connected:

```bash
ping -c 3 archlinux.org
```

`ping` sends 3 messages to the site. If you get replies, skip to the clock. A wired connection usually works by itself.

### Wi-Fi with iwctl

On the ISO, Wi-Fi is set up with `iwctl`. `nmcli` is not available in the installer, only on the installed system.

```bash
iwctl
```

Inside it (replace `wlan0` if your device has another name):

```text
device list
station wlan0 scan
station wlan0 get-networks
station wlan0 connect "NETWORK_NAME"
exit
```

- `device list` shows the name of your Wi-Fi card.
- `scan` looks for networks, and `get-networks` shows what was found.
- `connect` asks for the password and connects.

If the card shows as powered off, run `rfkill unblock wifi` outside `iwctl`.

Test again with `ping -c 3 archlinux.org`.

## Clock

The installer synchronizes the clock by itself once there is internet. Check it:

```bash
timedatectl
```

Look for `System clock synchronized: yes`. A wrong clock causes signature errors when downloading packages. If it says `no`, run `timedatectl set-ntp true`.

---

[← Previous](01-preparation.md) · [Index](README.md) · [Next →](03-partitioning.md)
