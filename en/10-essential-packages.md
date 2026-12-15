# 10. Essential packages

The groups below cover everyday use. Install the ones that make sense for you.

## Development

```bash
sudo pacman -S --needed git base-devel cmake python
```

- `git`: version control.
- `base-devel`: C compiler (`gcc`) and tools to build packages.
- `cmake`: generates build files for C and C++ projects.
- `python`: Python interpreter.

## Terminal

```bash
sudo pacman -S --needed bash-completion nano vim neovim less man-db man-pages kitty
```

- `bash-completion`: completes commands and options with Tab.
- `nano`: simple text editor.
- `vim` and `neovim`: keyboard-driven text and code editors.
- `less`: reads long text page by page.
- `man-db`: the `man` command, which opens manuals.
- `man-pages`: manuals for Linux and C functions.
- `kitty`: graphical terminal. It only opens after you install a graphical environment.

## Network and transfers

```bash
sudo pacman -S --needed networkmanager wget curl openssh reflector
```

- `networkmanager`: manages Wi-Fi and wired connections.
- `wget`: downloads files from the terminal.
- `curl`: makes requests and downloads.
- `openssh`: remote access between computers over SSH.
- `reflector`: picks the fastest mirrors.

## Files and disks

```bash
sudo pacman -S --needed zip unzip 7zip unrar fuse2 ntfs-3g exfatprogs dosfstools xdg-user-dirs
xdg-user-dirs-update
```

- `zip` and `unzip`: create and extract `.zip` files.
- `7zip`: opens and creates `.7z` and other formats.
- `unrar`: extracts `.rar` files.
- `fuse2`: needed to run AppImages.
- `ntfs-3g`: tools for Windows NTFS disks.
- `exfatprogs`: formats and repairs exFAT, common on USB drives and SD cards.
- `dosfstools`: formats and repairs FAT32.
- `xdg-user-dirs`: creates the Downloads, Documents, Pictures folders and so on.

## System and security

```bash
sudo pacman -S --needed btop pacman-contrib ufw
```

- `btop`: CPU, memory, disk and process monitor.
- `pacman-contrib`: extra tools such as `paccache` (cleans the cache) and `checkupdates`.
- `ufw`: simple firewall.

## Bluetooth

```bash
sudo pacman -S --needed bluez bluez-utils
```

- `bluez`: Bluetooth support.
- `bluez-utils`: `bluetoothctl`, to pair from the terminal.

## Audio

```bash
sudo pacman -S --needed pipewire pipewire-pulse pipewire-alsa wireplumber
```

- `pipewire`: audio and video server.
- `pipewire-pulse`: makes programs written for PulseAudio work.
- `pipewire-alsa`: does the same for programs that use ALSA.
- `wireplumber`: decides which device each sound goes to.

## Fonts

```bash
sudo pacman -S --needed noto-fonts noto-fonts-cjk noto-fonts-emoji ttf-liberation otf-font-awesome ttf-jetbrains-mono ttf-jetbrains-mono-nerd
```

- `noto-fonts`: most alphabets.
- `noto-fonts-cjk`: Chinese, Japanese and Korean.
- `noto-fonts-emoji`: emojis.
- `ttf-liberation`: replacements for Arial, Times New Roman and Courier New.
- `otf-font-awesome`: icons.
- `ttf-jetbrains-mono`: coding font.
- `ttf-jetbrains-mono-nerd`: the same font, with terminal icons.

## Laptop: brightness and power

```bash
sudo pacman -S --needed brightnessctl power-profiles-daemon python-gobject upower
```

- `brightnessctl`: adjusts screen brightness.
- `power-profiles-daemon`: switches between power saver, balanced and performance (performance only on supported hardware).
- `python-gobject`: required by the `powerprofilesctl` command.
- `upower`: reports battery level and state.

Optional: `ddcutil` adjusts the brightness of external monitors.

## Enable the services

Run only the lines for what you installed.

```bash
sudo systemctl enable --now bluetooth             # Bluetooth
sudo systemctl enable --now power-profiles-daemon # power profiles
sudo systemctl enable --now paccache.timer        # weekly package cache cleanup
sudo systemctl enable --now fstrim.timer          # SSD maintenance
sudo systemctl enable --now reflector.timer       # weekly mirror refresh
```

To make the automatic `reflector` use your country, add `--country Brazil` (with your country) to `/etc/xdg/reflector/reflector.conf`.

Firewall:

```bash
sudo ufw default deny incoming
sudo systemctl enable --now ufw
sudo ufw enable
```

The first line blocks incoming connections. The others turn the firewall on now and on every boot.

Audio (PipeWire) starts by itself on the next login. `sshd` stays off: enable it only if you will access this computer from another one, with `sudo ufw allow ssh` and `sudo systemctl enable --now sshd`.

---

[← Previous](09-video-drivers.md) · [Index](README.md) · [Next →](11-aur.md)
