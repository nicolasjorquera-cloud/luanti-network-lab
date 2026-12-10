# Optional exercise: verify the game-access boundary

## Status

This is guidance for a future controlled lab exercise, not a test report. No result is claimed by this document or by the documentation cleanup.

## Baseline

First use the [README checks](../../README.md) to inspect `luanti.service`, the `luanti` container, logs, port publication, and the effective firewall rules. From an authorized client, verify game login and world loading.

## Before any disruptive test

- Use an isolated lab and arrange local console or another verified recovery path.
- Record the exact rules and their ordering before making any change.
- Define an explicit rollback procedure. Do not run the firewall setup blindly over a remote session.
- Keep real addresses, device names, and player information out of screenshots or public reports.

## Possible observations to record later

Compare authorized game access with the behavior after a deliberately restricted game-access path, then verify rollback. Record service state, client behavior, relevant logs, and the effective rules. A UFW command succeeding alone does not prove that the game path was blocked.

This file provides no rule-changing command, verified negative-access test, or observed disconnection/reconnection result.
