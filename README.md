# Luanti Network Lab

[![CI](https://github.com/nicolasjorquera-cloud/luanti-network-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/nicolasjorquera-cloud/luanti-network-lab/actions/workflows/ci.yml)
[![gitleaks](https://github.com/nicolasjorquera-cloud/luanti-network-lab/actions/workflows/gitleaks.yml/badge.svg)](https://github.com/nicolasjorquera-cloud/luanti-network-lab/actions/workflows/gitleaks.yml)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](http://www.apache.org/licenses/LICENSE-2.0)

A personal Linux lab for running a private **Luanti/Mineclonia game server** with controlled access for children. The focus is understanding a small setup, documenting its limits, and learning basic Linux troubleshooting.

## Current setup

| Component | What the repository configures |
|---|---|
| Rootless Podman | The `luanti` container runs under the deploying host user; the image also uses a non-root user. |
| systemd | The user service `luanti.service` starts the container and restarts it on failure. |
| Tailscale | The deployment script publishes UDP `30000` on the host Tailscale address. Tailnet access policy is configured outside this repo. |
| UFW | Deny-incoming/allow-outgoing defaults and a game-port allowance for the Tailscale source range. Existing rules are not removed. |
| Storage | The `luanti-world` named volume holds world data; the game configuration is mounted read-only. |

The explicit systemd user service is the default. The Quadlet files are an alternative, not the deployment described here.

## Security boundaries

- Restrict the published game port, run without host root privileges, and require game passwords.
- The game configuration disables public server announcement and empty passwords.
- Tailscale membership is not a substitute for a reviewed access policy. No custom tailnet ACL policy is committed here.
- The UFW game rule matches a source range, not the `tailscale0` interface. Check all effective rules on the actual host.
- These are concrete access controls, not a claim of a complete Zero Trust architecture or guaranteed isolation.
- Network controls do not replace player moderation, content safety, or protection of children's personal information.

## How to verify

Run these checks locally as the same user that deployed the service. They are instructions, not results of a test performed for this documentation update.

```bash
systemctl --user status luanti.service --no-pager
podman ps --filter name=luanti
podman port luanti
journalctl --user -u luanti.service -n 50 --no-pager
podman logs --tail 50 luanti
podman exec luanti tail -n 50 /var/lib/luanti/world/debug.txt
```

Check that the service and container are running. Inspect both service output and the game log; the last command requires a running container.

```bash
tailscale status
tailscale ip -4
sudo ufw status verbose
```

Check that the published UDP port uses the intended Tailscale address. From a client permitted by the tailnet policy, connect a compatible Luanti client to `<server-tailscale-address>` on port `30000`, complete game login, and confirm the world loads. A successful ping alone does not verify the game.

Review output locally. Do not publish unredacted addresses, device identifiers, player information, or logs. [scripts/status.sh](scripts/status.sh) provides a combined local overview.

## Next step — not implemented

Evaluate **Vector** for log collection, starting with what to collect, what to exclude or redact, where to send it, and how long to retain it. There is no Vector configuration or verified telemetry pipeline in this branch.

Cloud and chatbot scaffolds remain in the repository but are outside the current game-server scope. They are not working integrations. Roblox and incident-response exercises are future learning directions, not current capabilities.

## Documentation

- [Architecture diagram and configuration](docs/architecture.md)
- [Networking decision: ADR-001](docs/decisions/ADR-001-networking-zero-trust.md)
- [Threat model and limitations](docs/threat-model.md)
- [Current status and recorded troubleshooting](docs/ROADMAP.md)
- [Server build and service notes](server/luanti/README.md)

[Apache-2.0 license](LICENSE)
