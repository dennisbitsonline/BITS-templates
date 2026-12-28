# BITS-templates

Shared templates for BITS repositories.

## Shared Renovate preset

`default.json` in this repository is the shared Renovate preset for
`dennisbitsonline` repositories. It provides:

- Patch-only automerge (`:automergePatch`), daily automerge schedule
- Dependency dashboard with approval
- Weekly schedule: before 5am on Monday (Europe/Amsterdam)
- Docker image grouping with digest pinning
- GitHub Actions grouping
- Semantic `chore` commits, `renovate` label, PR rate limits

Use it from a repository's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>dennisbitsonline/BITS-templates"]
}
```

Repo-specific overrides can be added alongside the `extends` entry.
