# Architecture

This diagram describes the default configuration in this branch, not a live connectivity or firewall test.

```text
Client permitted by the tailnet policy
                  |
          Tailscale overlay
                  |
Host Tailscale address, UDP 30000
                  |
Rootless Podman host-port publication
                  |
       Container: luanti
       Luanti + Mineclonia
                  |
       Volume: luanti-world

systemd user unit: luanti.service
  starts the container and restarts it on failure

Host firewall: UFW
  deny incoming / allow outgoing defaults
  game allowance based on Tailscale source range
```

## Configuration behind the diagram

- [deploy-luanti-service.sh](../scripts/deploy-luanti-service.sh) reads the host Tailscale address and installs the explicit user service.
- [luanti.service](../server/luanti/luanti.service) publishes UDP `30000` on that address, mounts the named world volume and read-only configuration, and uses `Restart=on-failure`.
- [Containerfile](../server/luanti/Containerfile) installs Luanti and Mineclonia, selects the non-root `luanti` user, and writes the game log to `/var/lib/luanti/world/debug.txt`.
- [minetest.conf](../server/luanti/minetest.conf) disables public server announcement and disallows empty game passwords. Listening inside the container and publishing a host port are different controls.
- [setup-ufw.sh](../firewall/setup-ufw.sh) sets default policies and adds a game-port rule by source range. That rule is not itself restricted to `tailscale0` and does not remove pre-existing rules.
- Tailnet membership and policy are external configuration; no custom tailnet ACL policy is committed here.

## Boundaries and operational visibility

The intended game access path is through Tailscale. Actual exposure depends on the effective host firewall, existing rules, container networking, and tailnet policy. The repository alone does not prove that other paths are blocked.

Current operational checks use systemd, Podman, and local game logs. Vector is planned, not installed or tested in this branch. Protecting collected data, transport, destinations, and retention must be designed before calling it a secure telemetry pipeline.

The existing Quadlet files are alternatives, not the default shown above. Historical bridge and cloud scaffolds are retained but are not running components in this diagram.

See [ADR-001](decisions/ADR-001-networking-zero-trust.md), the [current roadmap](ROADMAP.md), and the [README verification steps](../README.md).
