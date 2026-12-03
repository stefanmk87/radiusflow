# RadiusFlow Manager

Self-hosted RADIUS and billing for MikroTik ISPs. This repository holds the release packages only.

## Install

On a fresh Ubuntu 22.04 / 24.04 LTS or Debian 12 server:

```bash
wget -qO- https://github.com/stefanmk87/radiusflow/releases/latest/download/get.sh | sudo bash
```

The script downloads the newest release, checks its SHA-256 checksum and runs the installer.

## Update

```bash
sudo radiusflow update
```

## More

Documentation, pricing and the free 30-day trial: https://radiusflow.net

RadiusFlow is proprietary software. Use requires a license, see https://radiusflow.net/license.
