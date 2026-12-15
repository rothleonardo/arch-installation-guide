# Printers and scanners

```bash
sudo pacman -S --needed cups cups-filters ghostscript system-config-printer avahi nss-mdns
sudo systemctl enable --now cups.socket avahi-daemon
```

- `cups`: the printing system.
- `cups-filters`: converts documents to the printer's format.
- `ghostscript`: processes PostScript and PDF.
- `system-config-printer`: window to add printers.
- `avahi` and `nss-mdns`: find printers on the network.

## Network printer

Edit `/etc/nsswitch.conf` and, on the `hosts:` line, put `mdns_minimal [NOTFOUND=return]` before `resolve` (or `dns`).

With `ufw` on, allow discovery:

```bash
sudo ufw allow mdns
```

Add the printer with `system-config-printer` or at `http://localhost:631`. Recent printers usually work without a driver.

## Only if needed

- `gutenprint`: drivers for many Canon, Epson and other older models.
- `hplip`: HP printers.
- `cups-pdf`: virtual printer that produces PDF.
- `sane` and `sane-airscan`: scanners on multifunction devices.
