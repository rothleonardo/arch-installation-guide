# 5. Instalar o sistema base

## Escolher os espelhos

Espelhos (mirrors) são os servidores de onde os pacotes são baixados. O `reflector` escolhe os mais rápidos.

```bash
reflector --country Brazil --protocol https --latest 5 --sort rate --verbose --save /etc/pacman.d/mirrorlist
```

Troque `Brazil` pelo seu país. A lista é copiada para o sistema instalado.

## Instalar os pacotes

O `pacstrap` instala pacotes dentro de `/mnt`.

```bash
pacstrap -K /mnt base linux linux-lts linux-firmware base-devel nano networkmanager sudo grub efibootmgr dosfstools intel-ucode
```

**Processador AMD?** Troque `intel-ucode` por `amd-ucode`. Para descobrir o seu, rode `lscpu | grep "Model name"`.

| Pacote | O que faz |
|---|---|
| `base` | o mínimo de um sistema Arch |
| `linux` | o kernel, o núcleo do sistema |
| `linux-lts` | um kernel de suporte longo, reserva caso o principal dê problema |
| `linux-firmware` | firmware para Wi-Fi, vídeo e outros componentes |
| `base-devel` | ferramentas de compilação, necessárias para o AUR |
| `nano` | editor de texto simples |
| `networkmanager` | gerencia a internet no sistema instalado |
| `sudo` | permite ao seu usuário executar comandos como administrador |
| `grub` | o bootloader, que inicia o sistema |
| `efibootmgr` | registra o bootloader na UEFI |
| `dosfstools` | ferramentas para a partição EFI (FAT32) |
| `intel-ucode` / `amd-ucode` | correções do processador |

Um aviso sobre `/etc/vconsole.conf` ausente pode aparecer durante a instalação. Ele é resolvido no próximo capítulo.

Para btrfs, systemd-boot ou Limine, veja os pacotes em [Alternativas](README.md#alternativas).

## Gerar o fstab

O `fstab` é o arquivo que diz quais partições montar, e onde, a cada boot.

```bash
genfstab -U /mnt >> /mnt/etc/fstab
cat /mnt/etc/fstab
```

O `-U` identifica as partições por UUID, um código que não muda. Confira se aparecem a raiz, a EFI (`/boot`) e o swap. Rode o `genfstab` uma única vez, porque o `>>` acrescenta ao arquivo e repetir duplica as linhas.

## Entrar no sistema novo

```bash
arch-chroot /mnt
```

O `chroot` muda a raiz para o sistema recém-instalado. O prompt muda, e a partir daqui os comandos agem nele.

> Vai usar systemd-boot? Entre com `arch-chroot -S /mnt`.

---

[← Anterior](04-formatar-montar.md) · [Índice](README.md) · [Próximo →](06-configurar-sistema.md)
