# Nextcloud Installation

## Overview

This document describes the installation and initial configuration of Nextcloud on a dedicated Debian 13 virtual machine.

The virtual machine and additional data disk were prepared in the previous setup.

## Software Installation

The following components were installed:

- Apache2 web server
- PHP 8.4 and required extensions
- MariaDB database server
- curl, bzip2 and unzip

The Apache service and PHP version were verified using:

```bash
systemctl status apache2
php -v
```

## Database Configuration

A dedicated MariaDB database and user were created for Nextcloud.

The database user was granted access to the Nextcloud database.

The database connection was successfully tested:

```bash
mariadb -u nextcloud -p nextcloud
```

Database passwords are not stored in this repository.

## Nextcloud Installation

The latest Nextcloud release was downloaded and extracted.

The application files were moved to:

```text
/var/www/nextcloud
```

Ownership was assigned to the Apache web server user:

```bash
sudo chown -R www-data:www-data /var/www/nextcloud
```

## Apache Configuration

A dedicated Apache virtual host was configured for Nextcloud.

The required Apache modules were enabled:

```bash
sudo a2enmod rewrite headers env dir mime
```

The default Apache site was disabled and the Nextcloud site was enabled:

```bash
sudo a2dissite 000-default.conf
sudo a2ensite nextcloud.conf
```

The configuration was tested and activated:

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

The Nextcloud installation page was successfully opened in a web browser.

## Data Directory

Nextcloud user data is stored on the additional virtual disk, separate from the operating system.

Data directory:

```text
/mnt/nextcloud-data/data
```

The directory was created and permissions were configured:

```bash
sudo mkdir -p /mnt/nextcloud-data/data
sudo chown -R www-data:www-data /mnt/nextcloud-data/data
sudo chmod 750 /mnt/nextcloud-data/data
```

The mounted filesystem was verified:

```bash
findmnt /mnt/nextcloud-data
```

## Initial Setup

The Nextcloud installation was completed through the web interface.

The following settings were configured:

- Administrator account
- MariaDB database connection
- Dedicated data directory

The installation was verified using:

```bash
sudo -u www-data php /var/www/nextcloud/occ status
```

Nextcloud version 35.0.2.2 was successfully installed.

## PHP Memory Configuration

The Nextcloud administration overview reported an insufficient PHP memory limit.

The Apache PHP configuration was updated:

```text
/etc/php/8.4/apache2/php.ini
```

The memory limit was increased from 128 MB to 512 MB:

```ini
memory_limit = 512M
```

Apache was restarted:

```bash
sudo systemctl restart apache2
```

The warning disappeared from the Nextcloud administration overview.

## Verification

The following components were successfully verified:

- Apache web server running
- MariaDB connection working
- Nextcloud installation completed
- Additional data disk mounted
- Nextcloud data directory configured
- PHP memory warning resolved
- HTTPS connection to the Nextcloud App Store reachable

## Next Steps

- Investigate remaining administration warnings
- Review database configuration
- Configure background jobs and maintenance
- Configure HTTPS and security settings
- Set up a reliable backup strategy
- Create additional user accounts
- Configure mobile device synchronization

## What I Learned

During this installation, I gained practical experience with:

- Installing and configuring Apache, PHP and MariaDB
- Managing database users and permissions
- Configuring Apache virtual hosts
- Managing Linux filesystem permissions
- Using separate storage for application data
- Troubleshooting PHP configuration
- Checking services and application status
- Using the Nextcloud administration interface