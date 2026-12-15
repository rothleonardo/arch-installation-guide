# 11. AUR and yay

The AUR (Arch User Repository) is maintained by the community. It holds recipes (`PKGBUILD`) to build packages that are not in the official repositories. `yay` automates the process.

> AUR packages are not reviewed by Arch. Read the `PKGBUILD` before installing and be wary of unused or brand new packages.

## Install yay

Run as your user, **without** `sudo`:

```bash
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/yay.git
cd yay
less PKGBUILD
makepkg -si
cd ..
rm -rf yay
```

- `git clone` downloads the recipe.
- `less PKGBUILD` shows what it will do (`q` to leave).
- `makepkg -si` builds the package, installs its dependencies and installs it.
- The last two lines delete the folder used.

## Use it

```bash
yay -S PACKAGE_NAME   # install
yay                   # upgrade everything, AUR included
```

---

Done. You have a lean, working Arch.

---

[← Previous](10-essential-packages.md) · [Index](README.md)
