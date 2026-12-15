# 3. Disk partitioning

Partitioning splits the disk into parts with different jobs. We will create three:

| Partition | Size | Purpose |
|---|---|---|
| EFI | 1 GB | holds the bootloader and, in this guide, the kernel |
| swap | see the table below | extra memory on disk |
| root (`/`) | the rest | the system and your files |

## Identify the disk

```bash
lsblk
```

This lists disks and partitions. NVMe disks appear as `nvme0n1`, SATA disks as `sda`. The installer USB drive is listed too: recognize your disk by its size.

> **Warning:** from here on, everything on the chosen disk will be erased. Check the name twice.

## Open fdisk

```bash
fdisk /dev/DISK_NAME
```

For example, `fdisk /dev/nvme0n1`. Use the name of the whole disk, not of a partition (`nvme0n1p1`). Nothing is written until you type `w`. To give up, type `q`.

## Create a new partition table

Type:

```text
g
```

`g` creates an empty GPT table, the format used with UEFI, and discards the old partitions. There is no need to delete them one by one.

## EFI partition

```text
n                  new partition
(Enter)            number 1
(Enter)            default first sector
+1G                size
t                  change the type
uefi               "EFI System" type
```

If `fdisk` warns about an old signature (for example `vfat`) and asks whether to remove it, answer `y`.

## Swap partition

Swap receives data when the RAM fills up. It is also required for hibernation. Suggested sizes:

| RAM | Without hibernation | With hibernation |
|---|---|---|
| Up to 2 GB | 2x RAM | 3x RAM |
| 2 to 8 GB | same as RAM | 2x RAM |
| 8 to 64 GB | 4 to 8 GB | 1x to 1.5x RAM |
| Over 64 GB | 4 to 8 GB | hibernation not recommended |

To see how much RAM you have, leave with `q` before going on and run `free -h`.

```text
n
(Enter)            number 2
(Enter)            default first sector
+8G                replace with your size
t
2                  partition 2
swap               "Linux swap" type
```

## Root partition

```text
n
(Enter)            number 3
(Enter)            default first sector
(Enter)            use all the remaining space
t
3                  partition 3
23                 "Linux root (x86-64)" type
```

## Check and write

```text
p                  show the result
w                  write to disk and leave
```

---

[← Previous](02-keyboard-internet-clock.md) · [Index](README.md) · [Next →](04-format-mount.md)
