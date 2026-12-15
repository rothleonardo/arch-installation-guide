# Hibernation

Suspend wakes up in seconds but keeps using battery. Hibernation writes the RAM to swap and powers the computer off: it uses nothing, but takes longer to come back. It is optional.

## Is it worth it?

It is on a laptop that stays unplugged for hours. Better not to use it when:

- the computer is a desktop or is always plugged in;
- Secure Boot is on (the kernel usually blocks hibernation);
- the disk is encrypted and swap is not (the RAM, passwords included, would be readable);
- you dual boot (touching the partitions while Linux is hibernated can corrupt data).

## Enable

You need a swap partition of the size given in the [table](../03-partitioning.md#swap-partition). With this guide (UEFI and the default Arch initramfs) there is nothing else to configure.

Check the line used by the initramfs:

```bash
grep ^HOOKS /etc/mkinitcpio.conf
```

- If it contains `systemd`, you are done.
- If it contains `udev`, add `resume` before `fsck` (or at the end) and run `sudo mkinitcpio -P`. Then reboot.

## Test

Save your work first:

```bash
systemctl hibernate
```

Turn the computer on again: your programs should be back as they were. On some hardware, Wi-Fi, video or audio may fail after resuming.

Once it works, there is also `systemctl suspend-then-hibernate`, which suspends and, after a while, hibernates.
