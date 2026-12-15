# 9. Video drivers

Find out which card you have:

```bash
sudo pacman -S --needed pciutils
lspci | grep -E "VGA|3D"
```

`--needed` skips what is already installed. If two cards show up (common on laptops), install the packages for both. The `lib32-` packages require [multilib](08-first-boot.md#enable-multilib).

## Intel

```bash
sudo pacman -S --needed mesa lib32-mesa vulkan-intel lib32-vulkan-intel intel-media-driver
```

| Package | What it does |
|---|---|
| `mesa` / `lib32-mesa` | OpenGL graphics, 64 and 32-bit |
| `vulkan-intel` / `lib32-vulkan-intel` | Vulkan API, used by games |
| `intel-media-driver` | hardware video acceleration (Broadwell or newer) |

## AMD

```bash
sudo pacman -S --needed mesa lib32-mesa vulkan-radeon lib32-vulkan-radeon
```

`vulkan-radeon` is Vulkan for AMD. Video acceleration already comes with `mesa`. `xf86-video-amdgpu` is only for Xorg and is not needed.

## Nvidia

The right package depends on the generation of the card.

### GTX 16xx, RTX 20xx or newer

```bash
sudo pacman -S --needed nvidia-open nvidia-open-lts nvidia-utils lib32-nvidia-utils libva-nvidia-driver
```

| Package | What it does |
|---|---|
| `nvidia-open` | driver for the `linux` kernel |
| `nvidia-open-lts` | driver for the `linux-lts` kernel |
| `nvidia-utils` / `lib32-nvidia-utils` | graphics libraries, 64 and 32-bit |
| `libva-nvidia-driver` | hardware video acceleration |

With another kernel (for example `linux-zen`), use `nvidia-open-dkms` and its headers package (`linux-zen-headers`).

### GTX 750, 900 and 10xx

These cards use an older driver, available in the AUR. [Install yay](11-aur.md) first.

```bash
sudo pacman -S --needed linux-headers linux-lts-headers
yay -S nvidia-580xx-dkms nvidia-580xx-utils lib32-nvidia-580xx-utils
```

### Older cards

Use the free `nouveau` driver, which comes with `mesa` (`vulkan-nouveau` for Vulkan).

After installing the driver, restart with `reboot`.

---

[← Previous](08-first-boot.md) · [Index](README.md) · [Next →](10-essential-packages.md)
