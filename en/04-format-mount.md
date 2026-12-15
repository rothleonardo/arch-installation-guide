# 4. Format and mount the partitions

## Identify the partitions

```bash
lsblk
```

On an NVMe disk they are called `nvme0n1p1`, `nvme0n1p2` and `nvme0n1p3`. On SATA, `sda1`, `sda2` and `sda3`. In this guide:

| Name used here | Partition |
|---|---|
| `/dev/EFI_PARTITION` | the first one, 1 GB |
| `/dev/SWAP_PARTITION` | the second one |
| `/dev/ROOT_PARTITION` | the third one |

## Format

Formatting creates the file system inside a partition.

EFI, as FAT32 (the `-F` is uppercase):

```bash
mkfs.fat -F 32 /dev/EFI_PARTITION
```

Swap:

```bash
mkswap /dev/SWAP_PARTITION
```

Root, as ext4:

```bash
mkfs.ext4 /dev/ROOT_PARTITION
```

> Want btrfs? Follow [btrfs instead of ext4](alternatives/btrfs.md) for the root partition and mounting.

## Mount

Mounting attaches a partition to a folder so it can be used. The new system is mounted at `/mnt`.

**Order matters: root comes first.** If the EFI partition is mounted before it, the root partition hides that folder and the installation ends up incomplete.

```bash
mount /dev/ROOT_PARTITION /mnt
mount --mkdir /dev/EFI_PARTITION /mnt/boot
swapon /dev/SWAP_PARTITION
```

- The first line mounts root.
- The second creates `/mnt/boot` and mounts the EFI partition there.
- The third enables swap.

Check with `lsblk`: the `MOUNTPOINTS` column should show `/mnt`, `/mnt/boot` and `[SWAP]`.

---

[← Previous](03-partitioning.md) · [Index](README.md) · [Next →](05-install-base.md)
