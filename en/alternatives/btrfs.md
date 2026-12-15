# btrfs instead of ext4

btrfs can take snapshots (pictures of the system that can be restored) and compress files. It uses **subvolumes**, which work like flexible partitions inside a single one.

Partitioning is the same as in [chapter 3](../03-partitioning.md). The EFI and swap partitions are formatted as in [chapter 4](../04-format-mount.md).

## Format root

```bash
mkfs.btrfs -f /dev/ROOT_PARTITION
```

`-f` overwrites an old file system.

## Create the subvolumes

```bash
mount /dev/ROOT_PARTITION /mnt
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
btrfs subvolume create /mnt/@log
btrfs subvolume create /mnt/@pkg
umount /mnt
```

| Subvolume | Mounted at | Why separate |
|---|---|---|
| `@` | `/` | the system |
| `@home` | `/home` | your files do not go back in time with the system |
| `@log` | `/var/log` | logs survive a restore |
| `@pkg` | `/var/cache/pacman/pkg` | the cache does not bloat snapshots |

## Mount

```bash
mount -o noatime,compress=zstd,subvol=@ /dev/ROOT_PARTITION /mnt
mount --mkdir -o noatime,compress=zstd,subvol=@home /dev/ROOT_PARTITION /mnt/home
mount --mkdir -o noatime,compress=zstd,subvol=@log /dev/ROOT_PARTITION /mnt/var/log
mount --mkdir -o noatime,compress=zstd,subvol=@pkg /dev/ROOT_PARTITION /mnt/var/cache/pacman/pkg
swapon /dev/SWAP_PARTITION
```

`compress=zstd` compresses files, and `noatime` avoids a write on every read.

Then mount the EFI partition. Where depends on the bootloader:

**systemd-boot or Limine**, at `/boot`:

```bash
mount --mkdir /dev/EFI_PARTITION /mnt/boot
```

**GRUB**, at `/efi`. This keeps the kernels in root, so they are restored together with the snapshot:

```bash
mount --mkdir /dev/EFI_PARTITION /mnt/efi
```

## Packages

Add to the `pacstrap` of [chapter 5](../05-install-base.md):

- `btrfs-progs`: btrfs tools (required).
- `grub-btrfs` and `inotify-tools`: optional, so GRUB can list snapshots.

## fstab

After `genfstab`, remove the `subvolid` entries, so that restoring a snapshot keeps working:

```bash
sed -i 's/subvolid=[0-9]*,//' /mnt/etc/fstab
cat /mnt/etc/fstab
```

## Bootloader

**GRUB** with the EFI partition at `/efi`:

```bash
grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

`grub-mkconfig` points to the `@` subvolume by itself.

**systemd-boot** and **Limine** need `rootflags=subvol=@`. Their pages show the command.

## Snapshots

btrfs alone does not create automatic snapshots. [Timeshift](https://wiki.archlinux.org/title/Timeshift) and [Snapper](https://wiki.archlinux.org/title/Snapper) do. A snapshot is not a backup: it lives on the same disk.
