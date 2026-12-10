# Contributing

This is a small Linux learning lab. Keep changes focused, understandable, and backed by configuration or a reproducible check.

## Conventions

- Use English for documentation, comments, and commit messages.
- Prefer small commits using Conventional Commits, such as `docs:`, `fix:`, or `ci:`.
- Separate implemented behavior from plans and test instructions from test results.
- Do not turn a tool mentioned in a document into a claimed capability.

## Existing checks

The [CI definition](.github/workflows/ci.yml) runs on pushes to `main` and on pull requests. The [secret-scan workflow](.github/workflows/gitleaks.yml) also runs on pushes. Do not assume that every check runs for a documentation-branch push.

The existing CI includes these checks:

```bash
shellcheck scripts/*.sh firewall/*.sh
ruff check server/bridge
pytest server/bridge/tests
```

It also validates the retained Terraform scaffold and builds the game image. Scaffold checks do not demonstrate a running integration. Review actual workflow results before claiming a pass.

## Security and privacy

Never commit credentials, private addresses, device names, player data, or unredacted logs. Use placeholders in documentation and review the diff before committing. Do not assume a secrets-management service is deployed because it was mentioned in an older plan.

See [SECURITY.md](SECURITY.md) for reporting limits.
