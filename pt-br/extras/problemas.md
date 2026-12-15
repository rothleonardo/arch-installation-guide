# Algo deu errado

## O sistema não inicia

Não é preciso reinstalar. Inicie de novo pelo pendrive, monte as partições e entre no sistema:

```bash
loadkeys br-abnt2
mount /dev/PARTICAO_RAIZ /mnt
mount /dev/PARTICAO_EFI /mnt/boot
arch-chroot /mnt
```

Com btrfs, monte como na [página do btrfs](../alternativas/btrfs.md#montar). Dentro do chroot, refaça o passo que falhou. Os mais comuns:

- menu de boot ausente: [instale o bootloader](../07-bootloader.md) de novo;
- erro ao carregar o kernel: `mkinitcpio -P` e confira `cat /etc/fstab`;
- UUID errado: confira com `lsblk -f`.

Ao terminar: `exit`, `umount -R /mnt` e `reboot`.

## Sem internet depois de instalar

```bash
systemctl status NetworkManager
sudo systemctl enable --now NetworkManager
```

Se o Wi-Fi não aparecer, confira com `rfkill list` se está bloqueado.

## sudo: o usuário não está no arquivo sudoers

Entre como `root` e rode `gpasswd -a USUARIO wheel`. Confira também o passo do [visudo](../06-configurar-sistema.md#liberar-o-sudo).

## Erro de assinatura ao instalar pacotes

Confira o relógio com `timedatectl`. No instalador, atualize as chaves com `pacman -Sy archlinux-keyring`.
