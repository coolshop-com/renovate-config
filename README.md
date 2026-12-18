# renovate-config

Coolshop's shared [Renovate](https://docs.renovatebot.com/) presets. One policy for every repository:

- **Non-major updates** (minor, patch, digests, lock files) are grouped into one branch a week, built on Monday
  morning. Once CI passes on that branch, Renovate pushes it straight to the default branch without opening a PR,
  between 08:00 and 15:00 on weekdays (a merge may deploy).
- **Majors** get one PR each, with no schedule, as soon as the release is 2 days old. They are labelled `major`
  and go to the front of the queue. Runtime feature releases (Go 1.x, Python 3.x, Django 6.x) count as majors.
- **Security fixes** skip the schedule and the 2-day wait, and are labelled `security`. Renovate looks them up in
  OSV.
- **Every release waits 2 days** before Renovate proposes it.
- **GitHub Actions** are pinned by commit SHA, with the version as a comment.

## Usage

`renovate.json` in the repository: the base preset plus one per ecosystem the repository uses.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>coolshop-com/renovate-config",
    "github>coolshop-com/renovate-config:go"
  ]
}
```

| Preset | For |
| --- | --- |
| `github>coolshop-com/renovate-config` | Every repository (Docker, GitHub Actions, the policy above) |
| `…:go` | Go modules: indirect modules too, `go mod tidy`, `/vN` import paths on majors, Go toolchain |
| `…:python` | uv / `pyproject.toml`: exact pins (`requires-python` stays a range), pre-commit hooks, Python and Django feature releases and 0.x minors reviewed, OpenTelemetry as one group |
| `…:javascript` | npm, pnpm, yarn: ranges bumped with the lock file, Node runtime as one PR |
| `…:dotnet` | NuGet, `global.json`, dotnet images: a .NET major as one PR |

A version that isn't in a file Renovate understands (a version built from source, a tool version passed to an
action) needs a `customManagers` entry in the repository's own `renovate.json`; see coolscale-go for an example.

## Onboarding a repository

1. **Install the app.** Add the repository to the Renovate GitHub App installation (organisation settings → GitHub
   Apps → Renovate → Configure).
2. **Allow it to bypass review.** In the default branch's ruleset, add the Renovate app as a bypass actor
   ("Always"), so the weekly branch can land without a PR. Majors still arrive as PRs because the presets say so,
   not because GitHub enforces it.
3. **Run CI on Renovate's branches.** CI must run on pushes to `renovate/**` as well as on PRs; Renovate only
   merges a branch whose checks are green.
4. **Add `renovate.json`.** Renovate then starts with its next run and opens the Dependency Dashboard issue.

A repository that must keep review on everything sets `"automergeType": "pr"` and enables "Allow auto-merge" in its
settings instead of step 2: it then gets one weekly PR that merges itself once approved and green.

## Private registries

Mend's hosted app can't reach registries behind short-lived Google credentials (the `cool` package on Artifact
Registry). Repositories that need them should be run by a self-hosted Renovate (`renovatebot/github-action` on a
schedule, authenticated through Workload Identity Federation). The presets don't change.

## Checking a change

```bash
npx --yes --package renovate -- renovate-config-validator --strict default.json go.json python.json javascript.json dotnet.json
```
