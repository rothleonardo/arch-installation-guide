# Limine no lugar do GRUB

Um bootloader moderno, configurado por um único arquivo. Aqui a partição EFI fica montada em `/boot`.

No `pacstrap`, troque `grub` por `limine`. Os comandos abaixo rodam dentro do `arch-chroot`.

## Copiar o Limine para a partição EFI

```bash
mkdir -p /boot/EFI/BOOT
cp /usr/share/limine/BOOTX64.EFI /boot/EFI/BOOT/
```

`EFI/BOOT/BOOTX64.EFI` é o caminho padrão, que a UEFI procura sem precisar de registro.

## Criar a configuração

```bash
cat > /boot/limine.conf <<EOF
timeout: 5

/Arch Linux
    protocol: linux
    path: boot():/vmlinuz-linux
    cmdline: root=UUID=$(findmnt -no UUID /) rw
    module_path: boot():/initramfs-linux.img

/Arch Linux (LTS)
    protocol: linux
    path: boot():/vmlinuz-linux-lts
    cmdline: root=UUID=$(findmnt -no UUID /) rw
    module_path: boot():/initramfs-linux-lts.img
EOF
```

`path` é o kernel, `cmdline` são os parâmetros dele e `module_path` é o initramfs. Sem o `linux-lts`, apague o segundo bloco. O microcode não precisa de linha própria.

**Só para btrfs:**

```bash
sed -i 's/ rw$/ rw rootflags=subvol=@/' /boot/limine.conf
```

Confira com `cat /boot/limine.conf`: o UUID precisa estar preenchido.

## Atualizar o Limine automaticamente

A cópia na partição EFI não se atualiza sozinha. Este gancho do `pacman` refaz a cópia:

```bash
mkdir -p /etc/pacman.d/hooks
cat > /etc/pacman.d/hooks/99-limine.hook <<EOF
[Trigger]
Operation = Install
Operation = Upgrade
Type = Package
Target = limine

[Action]
Description = Copiando o Limine para a partição EFI...
When = PostTransaction
Exec = /usr/bin/cp /usr/share/limine/BOOTX64.EFI /boot/EFI/BOOT/
EOF
```

Continue em [Sair e reiniciar](../07-bootloader.md#sair-e-reiniciar).
