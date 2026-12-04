# Debian Home Server

I repurposed an HP laptop with 4 GB of RAM as a file server for my home network. FileBrowser Quantum gives me a browser interface for the SSD and bulk hard drive. When a service slows down, I can use Uptime Kuma to see when it stopped responding and Netdata to check what the host was doing at the time.

This repository contains the Docker Compose files and Debian settings behind that setup. Credentials, application databases, and recovery backups stay on private storage.

## Hardware and storage

| Component | My setup |
| --- | --- |
| Host | HP 15-da0xxx laptop, Intel Core i3-7100U, 4 GB RAM |
| Operating system | Debian 13 (Trixie) |
| 128 GB SSD | Debian, Docker, and application data |
| 500 GB HDD | Bulk files such as media, archives, and disk images, mounted at `/mnt/bulk` |

I use the dashboards over the LAN at home and Tailscale when I’m away.

## Services

Each service has its own Compose file, so you can run any one of them independently.

| Service | What it does | Host port |
| --- | --- | --- |
| [FileBrowser Quantum](docker/filebrowser/compose.yaml) | Browse, upload, and download files from either drive | `8080` |
| [Uptime Kuma](docker/uptime-kuma/compose.yaml) | Check whether services respond and review their uptime history | `3001` |
| [Netdata](docker/netdata/compose.yaml) | Inspect CPU usage, memory pressure, disk I/O, and network traffic | `19999` (host network) |

## Getting started

### Run Uptime Kuma

Uptime Kuma is the simplest service to try first. It stores its data in `./data` alongside its Compose file and needs no storage variables. On a Linux host with Git, Docker Engine, and the Compose plugin installed, run the following commands.

```bash
git clone https://github.com/Amritesh-Singh-okay/homeserver-config-public.git
cd homeserver-config-public/docker/uptime-kuma
docker compose up -d
docker compose ps
```

Open `http://<server-address>:3001`, finish the first-run setup, and add a monitor. If the dashboard doesn’t load, run `docker compose logs --tail=50` from the same directory.

### Connect both drives to FileBrowser

Create a local `.env` file in `docker/filebrowser/`. Set each variable to an absolute **host** path. The container paths on the right are already set in the Compose file.

| Variable | Host directory | Path inside FileBrowser |
| --- | --- | --- |
| `FILEBROWSER_DATA` | Persistent configuration and database directory | `/home/filebrowser/data` |
| `BULK_STORAGE` | Bulk drive mount, for example `/mnt/bulk` | `/files` |
| `SSD_STORAGE` | SSD directory you want to browse | `/ssd` |

Confirm that the bulk drive is mounted at the path you chose. The container runs as UID and GID `1000:1000`, so that account needs write access to its data directory and to any folders where you want uploads. Configure FileBrowser’s two storage sources to use `/files` and `/ssd`.

Start the service from `docker/filebrowser/`.

```bash
docker compose config --quiet && docker compose up -d
```

Open `http://<server-address>:8080`. Keep the populated `.env` file local.

### Monitor the host with Netdata

The Netdata configuration uses the host network and PID namespace, mounts the Docker socket and host metrics directories, and grants extra capabilities for hardware monitoring. It maps `/dev/sda` and `/dev/sdb` directly. Run `lsblk` on your host and adjust those device mappings to match your drives before starting it.

From `docker/netdata/`, run `docker compose up -d`, then open `http://<server-address>:19999`.

## Debian host settings

| Configuration | Behavior |
| --- | --- |
| [SSH](system/ssh/99-hardening.conf) | Allows key-based login for `SERVER_USER` and disables root and password login. Replace the placeholder with your Debian username and verify key login in a second session before applying it. |
| [Laptop lid](system/logind/lid.conf) | Keeps the server awake when the lid closes, including on external power or while docked. |
| [Local console](system/getty/override.conf) | Automatically signs `SERVER_USER` in on the configured TTY. I use this on a machine where I control physical access. |

## Reuse

Use these configurations for your own setup. They are provided without warranty.
