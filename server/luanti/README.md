# Luanti server container

The image installs Luanti and the Mineclonia game. The [Containerfile](Containerfile) selects the non-root `luanti` user and starts `/usr/games/luantiserver` with `--gameid mineclonia`.

## Build

From the repository root:

```bash
podman build -t localhost/luanti-network-lab/luanti:latest server/luanti
```

This is a build instruction, not a result from a build run during this documentation update.

## Runtime layout

- `/var/lib/luanti/world`: world data stored in the named Podman volume `luanti-world`.
- `/etc/luanti/minetest.conf`: configuration mounted read-only from the deploying user's configuration directory.
- `/usr/share/luanti/games/mineclonia`: game files included in the image.
- `/var/lib/luanti/world/debug.txt`: game log selected by the image entrypoint.

World persistence is not a backup or a demonstrated recovery procedure.

## Default service

[luanti.service](luanti.service) is the explicit systemd user service installed by [deploy-luanti-service.sh](../../scripts/deploy-luanti-service.sh). The script substitutes the host Tailscale address and configuration directory into the template.

The service runs the rootless container `luanti` and publishes UDP `30000` on that host Tailscale address. The Quadlet files `luanti.pod` and `luanti.container` are alternatives, not the default procedure.

## Local checks

Run as the same user that deployed the service:

```bash
systemctl --user status luanti.service --no-pager
journalctl --user -u luanti.service -n 50 --no-pager
podman logs --tail 50 luanti
podman exec luanti tail -n 50 /var/lib/luanti/world/debug.txt
```

The last command requires a running container. Review outputs locally and redact identifiers before sharing. See the [main README](../../README.md) for network and authorized-client checks.
