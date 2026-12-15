# systemd-boot no lugar do GRUB

Um bootloader simples, que já vem com o sistema. Ele precisa da partição EFI montada em `/boot`.

No `pacstrap`, você pode tirar o `grub`. Mantenha o `efibootmgr`.

## Entrar no sistema

Use a opção `-S`. Sem ela, o `bootctl` não consegue criar a entrada na UEFI:

```bash
arch-chroot -S /mnt
```

Se você já está no `arch-chroot` comum, saia com `exit` e entre de novo.

## Instalar

```bash
bootctl install
```

Um aviso de que o arquivo de semente aleatória está acessível a todos pode aparecer. Para resolver, troque `fmask=0022,dmask=0022` por `fmask=0077,dmask=0077` na linha da partição `/boot` em `/etc/fstab`.

## Configurar o menu

```bash
cat > /boot/loader/loader.conf <<EOF
default arch.conf
timeout 5
EOF
```

`default` é a entrada escolhida sozinha, após `timeout` segundos.

## Criar as entradas

```bash
cat > /boot/loader/entries/arch.conf <<EOF
title   Arch Linux
linux   /vmlinuz-linux
initrd  /initramfs-linux.img
options root=UUID=$(findmnt -no UUID /) rw
EOF

sed -e 's/Arch Linux/Arch Linux (LTS)/' -e 's/-linux/-linux-lts/' \
  /boot/loader/entries/arch.conf > /boot/loader/entries/arch-lts.conf
```

O `$(findmnt -no UUID /)` preenche o UUID da raiz. A segunda parte cria a entrada do `linux-lts` a partir da primeira. Sem o `linux-lts` instalado, não rode o `sed`.

**Só para btrfs:**

```bash
sed -i 's/ rw$/ rw rootflags=subvol=@/' /boot/loader/entries/*.conf
```

## Conferir

```bash
cat /boot/loader/entries/*.conf
bootctl list
```

O UUID precisa estar preenchido. O microcode não precisa de linha própria, porque o initramfs já o inclui.

## Atualizações

```bash
systemctl enable systemd-boot-update.service
```

O serviço atualiza o systemd-boot na partição EFI quando há versão nova.

Continue em [Sair e reiniciar](../07-bootloader.md#sair-e-reiniciar).
