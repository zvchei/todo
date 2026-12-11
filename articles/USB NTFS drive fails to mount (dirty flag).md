A USB HDD/SSD with an NTFS partition is detected by the kernel (shows up in `lsusb`/`lsblk`/`udisksctl status`) but refuses to mount, both via the file manager and via `udisksctl mount`/`mount`.

## Symptoms

* `lsusb` / `lsblk` / `udisksctl status` all see the drive and partition fine (correct label, UUID, size).
* Mounting fails with a generic error, not a permissions error:
  ```
  Error mounting /dev/sda1: GDBus.Error:org.freedesktop.UDisks2.Error.Failed:
  Error mounting /dev/sda1 at /media/<user>/<label>: wrong fs type, bad option,
  bad superblock on /dev/sda1, missing codepage or helper program, or other error
  ```
* `sudo dmesg | tail` shows the real reason:
  ```
  ntfs3(sda1): It is recommended to use chkdsk.
  ntfs3(sda1): volume is dirty and "force" flag is not set!
  ```

## Cause

Windows left the NTFS "dirty" bit set on the volume — typically from **Fast Startup** (hybrid shutdown/hibernation) or an unclean removal/power loss while the drive was in use. Linux's NTFS drivers (both the in-kernel `ntfs3` and the FUSE-based `ntfs-3g`) refuse to mount dirty volumes read-write by default, since they are not a full NTFS repair tool (no `chkdsk` equivalent).

## Fix

```bash
sudo ntfsfix -d /dev/sda1      # -d / --clear-dirty is required
udisksctl mount -b /dev/sda1   # or just use the file manager
```

Replace `/dev/sda1` with the actual partition (find it with `lsblk -f`).

### Important gotcha

Running plain `ntfsfix /dev/sda1` **without `-d`** does the opposite of what you want: it *sets* the dirty flag (to force a `chkdsk` on the next Windows boot) instead of clearing it. Only `ntfsfix -d` / `ntfsfix --clear-dirty` actually clears the flag so Linux will mount the volume. This is documented in `man ntfsfix` but easy to miss:

> `-d, --clear-dirty`: Clear the volume dirty flag if the volume can be fixed and mounted. If the option is not present ... the dirty volume flag is set to request a volume checking at next mount.

If `ntfsfix -d` reports real errors (not just the dirty flag) — e.g. problems with `$MFT`/`$MFTMirr`/boot sector — a one-off `ntfsfix` can't fix those. Mount it on a Windows machine (or boot into Windows) with Fast Startup disabled and run `chkdsk /f`.

## Preventing recurrence

Disable Windows Fast Startup for drives shared with Linux: Control Panel → Power Options → "Choose what the power buttons do" → uncheck "Turn on fast startup", or always "Safely Remove" the drive on Windows before unplugging.

## Tools / versions used (reference environment)

* OS: Ubuntu 24.04.5 LTS (noble), kernel `7.0.0-44-generic`
* `ntfs-3g` / `libntfs-3g89t64`: `1:2022.10.3-1.2ubuntu3.2`
* In-kernel driver: `ntfs3` (module present, used by default for `mount`/`udisksctl` over `ntfs-3g`)
* `udisks2` (`udisksctl`) for mount/status, `lsusb`/`lsblk`/`blkid` for detection/diagnosis

## Diagnostic commands used

```bash
lsusb                         # confirm the USB drive enumerates
lsblk -f                      # confirm partition + fs type, check MOUNTPOINTS column
udisksctl status              # list drives known to udisks2
udisksctl info -b /dev/sda1   # detailed partition/fs metadata (works without root)
udisksctl mount -b /dev/sda1  # attempt mount, get the (generic) error
sudo dmesg | tail -30         # get the real kernel-level reason (needs root)
sudo ntfsfix -d /dev/sda1     # clear the dirty flag
```
