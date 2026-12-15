# 7. Bootloader (GRUB)

O bootloader é o programa que a UEFI executa para iniciar o Linux. Continue dentro do `arch-chroot`.

> Prefere outro? Siga [systemd-boot](alternativas/systemd-boot.md) ou [Limine](alternativas/limine.md) no lugar desta página. Instale só um.

## Instalar

```bash
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
```

- `--target` indica um computador UEFI de 64 bits.
- `--efi-directory` é onde a partição EFI está montada.
- `--bootloader-id` é o nome que aparece no menu de boot da UEFI.

## Gerar o menu

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

Ele encontra os kernels e o microcode instalados. O `linux-lts` fica no submenu de opções avançadas.

## Se o computador não mostrar o GRUB

Algumas placas-mãe ignoram a entrada criada. Instale também no caminho padrão, que toda UEFI procura:

```bash
grub-install --target=x86_64-efi --efi-directory=/boot --removable
```

## Sair e reiniciar

```bash
exit
umount -R /mnt
poweroff
```

- `exit` sai do chroot.
- `umount -R` desmonta as partições.
- `poweroff` desliga.

Retire o pendrive e ligue o computador.

---

[← Anterior](06-configurar-sistema.md) · [Índice](README.md) · [Próximo →](08-primeiro-boot.md)
