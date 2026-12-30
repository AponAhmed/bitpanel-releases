# BitPanel releases

BitPanel is a self-hosted server management panel. This repository holds only its installer and signed release files.

**There is no release yet.** BitPanel is in development. Do not use it on a real server.

## Install

When the first release is out, run this on a fresh Ubuntu 26.04 server:

```bash
curl -fsSLO https://github.com/AponAhmed/bitpanel-releases/releases/latest/download/install.sh
sudo bash install.sh
```

The server needs at least 2 GB of memory, 20 GB of disk space, and a separate XFS disk or partition at `/srv` with user and project quotas. The installer checks this first and changes nothing if something is missing.

## Update or remove

```bash
sudo bitpanel-update
sudo bitpanel-uninstall
```

Removing the panel keeps your websites and databases.

## Signatures

Every release has a `SHA256SUMS` file with an Ed25519 signature. The installer and updater check both, and install nothing if a check fails.
