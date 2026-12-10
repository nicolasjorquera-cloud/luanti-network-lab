# ADR-001: Networking and firewall strategy

**Status:** Accepted (2026-08-22); scope clarified for the current lab.
**Decision-maker:** nicolasjorquera-cloud
**Scope:** Host input rules and private game access.

## Context

The original host context included UFW, Docker/libvirt, and Tailscale managing firewall state. A standalone ruleset flush could conflict with those managers. The project needed a private game-access path and a firewall setup understandable from the repository.

## Decision retained

1. Use Tailscale for the private network path. Membership and effective access policy are managed outside this repository.
2. Use UFW for the lab host-input policy instead of installing a separate firewall table that flushes the ruleset.
3. Configure deny-incoming/allow-outgoing defaults and an allowance for UDP `30000` from the Tailscale source range.
4. Publish the game port on the host Tailscale address through the explicit systemd user service.

## Consequences and limits

- The UFW game allowance is source-range based; it does not enumerate individual identities or itself restrict the incoming interface.
- The setup script does not remove pre-existing UFW rules. Other network components and the effective host rules still need review.
- No custom tailnet ACL policy is versioned here. A compromised permitted identity remains a relevant risk.
- Restricting a published host port is distinct from the game process listening inside the container.
- This ADR records a network/firewall choice, not proof of a complete Zero Trust architecture, runtime isolation, or child-safety guarantees.

## Current scope

Additional proxies and service-identity infrastructure are not current project commitments. Vector is a planned next step for log collection, not an implemented security control. See the [roadmap](../ROADMAP.md) for the active scope.

## Related

- [Current architecture](../architecture.md)
- [Threat model](../threat-model.md)
- [Manual verification](../../README.md)
