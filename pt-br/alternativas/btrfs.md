# btrfs no lugar do ext4

O btrfs permite criar snapshots (fotos do sistema que podem ser restauradas) e comprimir arquivos. Ele usa **subvolumes**, que funcionam como partições flexíveis dentro de uma só.

O particionamento é o mesmo do [capítulo 3](../03-particionamento.md). A partição EFI e o swap são formatados como no [capítulo 4](../04-formatar-montar.md).

## Formatar a raiz

```bash
mkfs.btrfs -f /dev/PARTICAO_RAIZ
```

O `-f` sobrescreve um sistema de arquivos antigo.

## Criar os subvolumes

```bash
mount /dev/PARTICAO_RAIZ /mnt
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
btrfs subvolume create /mnt/@log
btrfs subvolume create /mnt/@pkg
umount /mnt
```

| Subvolume | Onde é montado | Por que separado |
|---|---|---|
| `@` | `/` | o sistema |
| `@home` | `/home` | seus arquivos não voltam no tempo junto com o sistema |
| `@log` | `/var/log` | os logs sobrevivem a uma restauração |
| `@pkg` | `/var/cache/pacman/pkg` | o cache não ocupa os snapshots |

## Montar

```bash
mount -o noatime,compress=zstd,subvol=@ /dev/PARTICAO_RAIZ /mnt
mount --mkdir -o noatime,compress=zstd,subvol=@home /dev/PARTICAO_RAIZ /mnt/home
mount --mkdir -o noatime,compress=zstd,subvol=@log /dev/PARTICAO_RAIZ /mnt/var/log
mount --mkdir -o noatime,compress=zstd,subvol=@pkg /dev/PARTICAO_RAIZ /mnt/var/cache/pacman/pkg
swapon /dev/PARTICAO_SWAP
```

`compress=zstd` comprime os arquivos, e `noatime` evita gravações a cada leitura.

Depois monte a EFI. O lugar depende do bootloader:

**systemd-boot ou Limine**, em `/boot`:

```bash
mount --mkdir /dev/PARTICAO_EFI /mnt/boot
```

**GRUB**, em `/efi`. Assim os kernels ficam na raiz e voltam junto com o snapshot:

```bash
mount --mkdir /dev/PARTICAO_EFI /mnt/efi
```

## Pacotes

Acrescente ao `pacstrap` do [capítulo 5](../05-instalar-base.md):

- `btrfs-progs`: ferramentas do btrfs (obrigatório).
- `grub-btrfs` e `inotify-tools`: opcionais, para o GRUB listar snapshots.

## fstab

Depois do `genfstab`, remova os `subvolid`, para que uma restauração de snapshot continue funcionando:

```bash
sed -i 's/subvolid=[0-9]*,//' /mnt/etc/fstab
cat /mnt/etc/fstab
```

## Bootloader

**GRUB** com a EFI em `/efi`:

```bash
grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

O `grub-mkconfig` já indica o subvolume `@` sozinho.

**systemd-boot** e **Limine** precisam de `rootflags=subvol=@`. As páginas deles mostram o comando.

## Snapshots

O btrfs sozinho não cria snapshots automáticos. Para isso existem o [Timeshift](https://wiki.archlinux.org/title/Timeshift) e o [Snapper](https://wiki.archlinux.org/title/Snapper). Um snapshot não substitui backup: ele fica no mesmo disco.
