# Nextcloud Backup and Restore

## Overview

A full Proxmox VM backup was created before expanding the Nextcloud data disk.

The backup was copied to an independent device and its integrity was verified.

## Backup Verification

The compressed backup archive was tested using Zstandard.

SHA256 checksums were compared to verify the integrity of the transferred backup.

## Restore Test

The backup was restored into a separate virtual machine.

- Original VM: 102
- Restore VM: 103
- System disk: 64 GiB
- Data disk: 32 GiB
- Storage backend: local-lvm

Automatic startup was disabled and the virtual network interface was disconnected to prevent network conflicts.

The restored VM was started successfully.

## Storage Verification

```bash
lsblk -f
df -h /mnt/nextcloud-data
```

Both virtual disks were restored and the data filesystem was mounted correctly.

## Application Verification

The Nextcloud installation and database access were verified:

```bash
sudo -u www-data php /var/www/nextcloud/occ status
sudo -u www-data php /var/www/nextcloud/occ user:list
```

The restored user files were inspected:

```bash
sudo ls -lh /mnt/nextcloud-data/data/admin/files
```

The Apache service and local HTTP response were checked:

```bash
systemctl status apache2
curl -i http://127.0.0.1/status.php
```

Nextcloud returned HTTP 200 OK.

## Result

The basic recoverability of the backup was successfully verified.

The restore VM was shut down while the original VM remained running.

A complete application-level restore test remains pending.

## Next Steps

- Create a backup of the expanded VM
- Configure automated backups
- Implement independent backup storage

## What I Learned

- Verifying backup integrity using checksums
- Restoring virtual machines in Proxmox
- Isolating restored systems from the network
- Validating application and database functionality
- Understanding the importance of restore testing