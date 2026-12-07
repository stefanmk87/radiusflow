# RadiusFlow Manager

Self-hosted RADIUS and billing for MikroTik ISPs. This repository holds the release packages only.

## Install

On a fresh Ubuntu 22.04, 24.04 or 26.04 LTS, or Debian 12 or 13 server:

```bash
sudo bash -c "$(wget -qO- https://github.com/stefanmk87/radiusflow/releases/latest/download/get.sh)"
```

The script downloads the newest release, checks its SHA-256 checksum and runs the installer.

When it is done, open the address it shows, for example `http://192.168.1.10`. The panel starts on plain HTTP, like the web page of a router. HTTPS is switched on in the panel: Settings, Panel access.

## Update

```bash
sudo radiusflow update
```

## Server commands

```bash
# Status and logs
sudo radiusflow status                # services, health and the panel address
sudo radiusflow logs [service]        # follow the logs: panel, freeradius, mariadb or caddy
sudo radiusflow restart [service]     # restart everything, or one service

# Backups (a backup is also made every night)
sudo radiusflow backup                # make a database backup now
sudo radiusflow backups               # list the backups
sudo radiusflow restore <file>        # restore a backup (asks first)

# Network and panel access
sudo radiusflow ip                    # give the server a new IP address (static or DHCP)
sudo radiusflow ip confirm            # keep the new IP address (or confirm in the panel)
sudo radiusflow access                # how the panel is opened (HTTP or HTTPS)
sudo radiusflow access http [port]    # back to plain HTTP if the panel does not open
sudo radiusflow certificate           # the local HTTPS certificate and where to download it

# Settings
sudo radiusflow admin-password [user] # set a forgotten panel password
sudo radiusflow timezone [zone]       # show or change the time zone

# Versions
sudo radiusflow update [version]      # install the newest version (or the given one)
sudo radiusflow version               # installed version and the newest release

# Remove
sudo radiusflow uninstall             # remove RadiusFlow (asks first, keeps a last backup)

sudo radiusflow help                  # all commands
```

## More

Documentation, pricing and the free 30-day trial: https://radiusflow.net

RadiusFlow is proprietary software. Use requires a license, see https://radiusflow.net/license.
