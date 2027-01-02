# BitPanel releases

BitPanel is a self-hosted server management panel. This repository holds only its installer and signed release files.

> **This is an early test version. Do not use it for important websites yet.**

## What works

- PHP, Node, Python and static websites, each with its own Linux user and its own limits for CPU, memory, processes and disk space
- WordPress and Laravel with one click. WordPress also with updates, copies, a security check and repair
- Code from Git, with Composer, npm and pip, and a way back to an older version
- Up to 20 domains for each site: more names, redirects to the main domain, and changing the main domain
- Free HTTPS certificates from Let's Encrypt for each domain, renewed automatically, or your own certificates
- MariaDB and PostgreSQL databases, with export, import, several users and a tool to look into them. A deleted database can be restored for 7 days
- A page cache, and Redis or Memcached for each site
- A file manager: upload, edit, copy, zip, unpack and search, and restore deleted files for 7 days
- PHP for each site: version 8.2 to 8.6, extensions, memory, upload and time limits, and the error log. Apache for sites with `.htaccess`
- Scheduled jobs, and programs that always run, such as the worker of a queue
- SFTP and a command line over SSH for each site, with SSH keys only
- Folder passwords, blocked addresses, redirects, own error pages and hotlink protection
- Disk space of accounts, sites and folders, and the load and services of the server
- Sign-in with an authenticator app, an audit log, and an interface in English and Bangla

## What is missing

Email, a firewall page, DNS, and moving from cPanel.

Ubuntu 26.04 has only PHP 8.5. When you install another version in the panel, it comes from [packages.sury.org](https://packages.sury.org/php/).

Backups to S3 storage are included but switched off, because they have not been tested on a real server yet. **Make your own backups and do not rely on these.**

## What you need

- A fresh server with Ubuntu 26.04 and nothing else on it
- 2 GB of memory and 20 GB of disk space or more
- A separate XFS disk or partition at `/srv`, with user and project quotas

### Prepare /srv

**Formatting erases the disk.** Use a new, empty disk and check its name twice. This example uses `/dev/vdb`.

```bash
lsblk -f                        # find the empty disk
sudo wipefs --no-act /dev/vdb   # prints nothing when the disk is empty
sudo apt-get install -y xfsprogs
sudo mkfs.xfs -L srv /dev/vdb
echo 'LABEL=srv /srv xfs defaults,uquota,pquota 0 2' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount /srv
```

If the server has only one disk, choose "Custom storage layout" while you install Ubuntu. Make one ext4 partition for `/` and one XFS partition for `/srv`, then add `uquota,pquota` to the options of `/srv` in `/etc/fstab` and restart.

## Install

```bash
curl -fsSLO https://github.com/AponAhmed/bitpanel-releases/releases/latest/download/install.sh
sudo bash install.sh
```

It takes about 6 minutes, depending on your connection. The installer checks the server first and changes nothing if something is missing. At the end it prints the address of the panel and a setup token that is valid for 30 minutes.

If Ubuntu's firewall (ufw) is on, the installer opens ports 80 and 443 for websites. It does not open the panel's port 8443, and prints the command that opens it for your own address only. SFTP uses port 2222, which is not opened either:

```bash
sudo ufw allow from YOUR-IP to any port 2222 proto tcp
```

If your provider has its own firewall, open the ports there too.

## Update or remove

```bash
sudo bitpanel-update
sudo bitpanel-uninstall
```

An update goes back to the old version if the new one does not start. Removing the panel keeps your websites and databases.

If you lose your password or authenticator app, run `sudo bitpanel-reset-login EMAIL`.

## Signatures

Every release has a `SHA256SUMS` file with an Ed25519 signature. The installer and updater check both, and install nothing if a check fails. The public key is:

```
MCowBQYDK2VwAyEA6czFopGhDULbfJk5T/TWusj1VYQjnoDw1VZLN/3qWIw=
```
