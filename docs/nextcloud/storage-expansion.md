# Nextcloud Storage Expansion

## Overview

The dedicated Nextcloud data disk was expanded from 32 GiB to 200 GiB to provide additional storage for user files and mobile device synchronization.

A backup and a snapshot were created before the expansion.

## Virtual Disk Expansion

The additional virtual disk was expanded in Proxmox.

The new disk size was verified inside Debian:

```bash
lsblk
```

## Partition Expansion

The existing partition was expanded using growpart:

```bash
sudo growpart /dev/sdb 1
```

## Filesystem Expansion

The ext4 filesystem was expanded using resize2fs:

```bash
sudo resize2fs /dev/sdb1
```

The available storage was verified:

```bash
df -h /mnt/nextcloud-data
```

The expanded filesystem provides approximately 189 GiB of available storage.

## Verification

The following checks were successful:

- Persistent mounting after reboot
- Filesystem UUID and fstab configuration
- Nextcloud application status
- File upload and download
- File storage on the dedicated data disk

## Thin Provisioning

The Proxmox LVM thin pool usage was checked:

```bash
lvs -o lv_name,lv_size,pool_lv,data_percent,metadata_percent
```

Data usage increased from 15.35% to 16.20%.

The additional virtual capacity is allocated physically as data is written.

## What I Learned

- Expanding virtual disks, partitions and filesystems
- Verifying persistent filesystem mounting
- Understanding thin provisioning and overprovisioning
- Validating application functionality after storage changes