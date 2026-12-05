# RadiusFlow Manager

Self-hosted RADIUS and billing for MikroTik ISPs. This repository holds the release packages only.

## Install

On a fresh Ubuntu 22.04, 24.04 or 26.04 LTS, or Debian 12 server:

```bash
sudo bash -c "$(wget -qO- https://github.com/stefanmk87/radiusflow/releases/latest/download/get.sh)"
```

The script downloads the newest release, checks its SHA-256 checksum and runs the installer.

When it is done, open the address it shows, for example `http://192.168.1.10`. The panel starts on plain HTTP, like the web page of a router. HTTPS is switched on in the panel: Settings, Panel access.

## Update

```bash
sudo radiusflow update
```

## Useful commands

```bash
sudo radiusflow status          # services and the panel address
sudo radiusflow ip              # give the server a new IP address
sudo radiusflow access http     # back to plain HTTP if the panel does not open
sudo radiusflow admin-password  # set a forgotten panel password
sudo radiusflow help            # all commands
```

## More

Documentation, pricing and the free 30-day trial: https://radiusflow.net

RadiusFlow is proprietary software. Use requires a license, see https://radiusflow.net/license.
