# Threat model and limitations

## Purpose

This learning lab explores controlled access to a private Luanti/Mineclonia server. It does not claim complete protection for children or a finished Zero Trust architecture.

## Assets and trust assumptions

- The game world and its configuration.
- Host and game credentials, permitted tailnet identities, and administrative access.
- Player information and logs, which must not be published unredacted.
- The deploying user and explicitly permitted clients; effective tailnet policy is external configuration.

Public networks, local LAN/Wi-Fi membership alone, unknown traffic, and unapproved clients are not reasons to grant game access.

## Controls present in the repository

- Rootless Podman and a non-root user inside the image reduce host-privilege requirements.
- The explicit user service publishes the game port on the host Tailscale address.
- UFW setup sets deny-incoming defaults and allows game traffic by Tailscale source range.
- Game configuration is mounted read-only; empty passwords and public server announcement are disabled.
- Local systemd, container, and game logs support basic troubleshooting.

## What those controls do not establish

- The UFW source-range rule is not an identity policy or an interface-specific game rule. Existing firewall rules are retained.
- Tailnet membership alone does not demonstrate least-privilege authorization; no custom tailnet ACL policy is committed.
- A compromised permitted client or account may still have a path to the game.
- Rootless execution does not prove that the game or host has no vulnerabilities.
- Logs existing locally do not demonstrate secure collection, redaction, protected transport, or appropriate retention.
- Access restrictions do not replace player moderation, content safety, backups, updates, or an incident-response process.

## Planned observability work

Vector is a future option, not a deployed pipeline in this branch. Collection, redaction, transport, destination access, and retention must be defined before collecting data. Avoid unnecessary player identifiers or chat content and do not use real player data in public examples.

## Verification status

The [README](../README.md) provides manual checks. This documentation update does not claim that authorized-client access, unauthorized-client rejection, firewall behavior, or recovery was tested.
