# Project status and scope

This page describes the current game-server scope. Repository configuration and historical notes are not evidence of a fresh deployment or connectivity test.

## Current foundation

- Private Luanti/Mineclonia server, recorded as implemented in the existing project notes.
- Rootless Podman container `luanti`, managed by the explicit systemd user service `luanti.service`.
- Game-port publication on the host Tailscale address and a source-range UFW allowance.
- Named world volume `luanti-world` and read-only game configuration.
- Local service/container status and game logs.

Actual access restrictions and a clean rebuild still need operator verification. Follow the [README checks](../README.md); do not treat their presence as a passed test.

## Next step: Vector — planned

No Vector deployment or tested telemetry pipeline is claimed. Before implementation, define:

1. Which service and game events are necessary for troubleshooting.
2. Which addresses, device identifiers, player data, and chat content must be excluded or redacted.
3. The destination, access restrictions, transport protection, and retention policy.
4. How to verify collection and redaction without publishing real player data.

## Later, not committed milestones

Incident-response exercises and a separate Roblox project are possible future work. They are not implemented features of this lab. Extra proxies, service-identity infrastructure, cloud services, and chatbot integrations are outside the current scope. Existing scaffolds are retained, not represented as deployed components.

## Recorded troubleshooting

These are historical project notes, not new test results:

- A Podman installation URL failed; the installer was made idempotent and skips an existing installation.
- The base image changed to `debian:trixie-slim` to provide the expected server package.
- The entrypoint was corrected to `/usr/games/luantiserver` and selects Mineclonia with `--gameid`.
- World-directory permissions led to the named volume `luanti-world`; game files are baked into the image.
- Quadlet/user-manager problems led to the explicit systemd user service. Earlier pod-specific port notes do not describe the current `podman run` service.
- Client installation and version mismatches were encountered; check client/server compatibility.

## Documentation status

The dated design and implementation-plan documents are historical, not an active delivery schedule. [ADR-001](decisions/ADR-001-networking-zero-trust.md) preserves the networking decision. See the [current architecture](architecture.md) for the implemented configuration. No code, scaffold, or deployment configuration is deleted by this documentation cleanup.
