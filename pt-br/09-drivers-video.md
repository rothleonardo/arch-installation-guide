# 9. Drivers de vídeo

Descubra a sua placa:

```bash
sudo pacman -S --needed pciutils
lspci | grep -E "VGA|3D"
```

O `--needed` pula o que já está instalado. Se aparecerem duas placas (comum em notebooks), instale os pacotes das duas. Os pacotes `lib32-` exigem o [multilib](08-primeiro-boot.md#ativar-o-multilib).

## Intel

```bash
sudo pacman -S --needed mesa lib32-mesa vulkan-intel lib32-vulkan-intel intel-media-driver
```

| Pacote | O que faz |
|---|---|
| `mesa` / `lib32-mesa` | gráficos OpenGL, em 64 e 32 bits |
| `vulkan-intel` / `lib32-vulkan-intel` | API Vulkan, usada por jogos |
| `intel-media-driver` | aceleração de vídeo por hardware (Broadwell ou mais novo) |

## AMD

```bash
sudo pacman -S --needed mesa lib32-mesa vulkan-radeon lib32-vulkan-radeon
```

`vulkan-radeon` é o Vulkan da AMD. A aceleração de vídeo já vem no `mesa`. O `xf86-video-amdgpu` só serve para Xorg e não é necessário.

## Nvidia

O pacote certo depende da geração da placa.

### GTX 16xx, RTX 20xx ou mais nova

```bash
sudo pacman -S --needed nvidia-open nvidia-open-lts nvidia-utils lib32-nvidia-utils libva-nvidia-driver
```

| Pacote | O que faz |
|---|---|
| `nvidia-open` | driver para o kernel `linux` |
| `nvidia-open-lts` | driver para o kernel `linux-lts` |
| `nvidia-utils` / `lib32-nvidia-utils` | bibliotecas gráficas, em 64 e 32 bits |
| `libva-nvidia-driver` | aceleração de vídeo por hardware |

Com outro kernel (por exemplo, `linux-zen`), use `nvidia-open-dkms` e o pacote de headers dele (`linux-zen-headers`).

### GTX 750, 900 e 10xx

Essas placas usam um driver antigo, que está no AUR. [Instale o yay](11-aur.md) primeiro.

```bash
sudo pacman -S --needed linux-headers linux-lts-headers
yay -S nvidia-580xx-dkms nvidia-580xx-utils lib32-nvidia-580xx-utils
```

### Placas mais antigas

Use o driver livre `nouveau`, que vem com o `mesa` (`vulkan-nouveau` para Vulkan).

Depois de instalar o driver, reinicie com `reboot`.

---

[← Anterior](08-primeiro-boot.md) · [Índice](README.md) · [Próximo →](10-pacotes-essenciais.md)
