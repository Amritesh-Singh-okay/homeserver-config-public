# homeserver-config-public

Config files from my self-hosted Debian home server. Sharing these mostly
for my own reference and in case they're useful to anyone else running a
similar setup.

**These are config examples, not a backup.** No databases, credentials,
private keys, or app state in here — just the config.

## What's here

- Docker Compose files for FileBrowser, Uptime Kuma, and Netdata
- SSH hardening config
- systemd getty auto-login config
- logind lid-close config

## Before you use these

Swap out the placeholders:

| Placeholder | Replace with |
|---|---|
| `SERVER_USER` | your Linux username |
| `${FILEBROWSER_DATA}` | FileBrowser data dir |
| `${BULK_STORAGE}` | bulk storage dir |
| `${SSD_STORAGE}` | SSD / app storage dir |

Don't commit a filled-in `.env` — these are meant to stay generic.

## Notes on a few of the choices

**Netdata's compose file gives it a lot of host access** — host networking,
host PID namespace, `/proc`, `/sys`, raw disk devices, the Docker socket,
extra capabilities. That's intentional, it's how Netdata monitors the host,
but it means the container is not sandboxed. Only run it on a machine you
actually control.

**SSH config** disables root login, password auth, and empty passwords —
pubkey only, and only for `SERVER_USER`.

**Getty auto-login** (`system/getty/override.conf`) logs `SERVER_USER` in
automatically on the local TTY. This is fine for a headless box where only
I have physical access — think twice before reusing it somewhere that
isn't true.

## What's deliberately left out

No `.env` files, passwords, tokens, SSH/TLS private keys, databases, app
state, Tailscale state, or anything personal. The actual backup/recovery
data lives elsewhere, privately.

## License

Use these however you want for your own setup, no warranty implied.
