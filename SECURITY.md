# Security notes

This is a personal learning lab, not a certified security platform or a guarantee of child safety.

## Reporting concerns

Do not publish credentials, addresses, device identifiers, player information, or unredacted logs in issues. An ordinary public GitHub issue is not private, even if it has a security label.

For a sensitive report, use a private reporting option only if GitHub offers one for this repository, or an established private contact channel with the maintainer. If neither is available, share only a non-sensitive description asking for a private contact route.

## Controls documented in this branch

- Rootless Podman and a non-root user inside the game image.
- An explicit systemd user service, not a root-run game service.
- Game-port publication on the host Tailscale address.
- UFW deny-incoming defaults with a source-range allowance for game traffic; pre-existing rules remain.
- Read-only game configuration, empty passwords disallowed, and public server announcement disabled.

Effective firewall behavior and tailnet access policy need local review. No custom tailnet ACL policy or tested centralized telemetry pipeline is supplied. Cloud scaffolds do not demonstrate deployed cloud resources or managed secrets.

## Data and operating limits

Keep player and network data out of the public repository. Local logs may contain sensitive identifiers or game activity. Vector is a future collection option, not an implemented privacy or telemetry control.

Access controls do not replace moderation, content safety, backups, updates, or operational incident handling. Those capabilities must be designed and verified separately.

See the [threat model](docs/threat-model.md) and [manual verification steps](README.md).
