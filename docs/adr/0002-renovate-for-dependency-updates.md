---
status: accepted
---

# Renovate for dependency updates (replacing Dependabot)

Dependabot's npm ecosystem does not refresh `aube-lock.yaml`, and its weekly PRs relied on a hand-rolled auto-merge workflow. We want the fleet pattern: hosted Renovate, seven-day cooling, automerge when every check is green (including majors), and lock regeneration without a custom GitHub App.

## Decision

1. **Mend Renovate (hosted)** owns npm and GitHub Actions updates via [johnsyweb/renovate-config](https://github.com/johnsyweb/renovate-config).
2. **aube-lock workflow** on `renovate/**` regenerates `aube-lock.yaml`, runs `./script/cibuild`, and publishes the `renovate-verify` Check Run on the final HEAD. After a lockfile commit it approves the pull request runs waiting on that commit, so the real required checks run there. A `workflow_dispatch` run isn't linked to the pull request, so it can't satisfy them. It never publishes copies of those checks: a copy can pass before the real CI has finished.
3. **Merge gate** — the `require-ci-clean-build` ruleset, managed in [johnsyweb/github-infra](https://github.com/johnsyweb/github-infra), requires `renovate-verify`, `check` and `build`. aube-lock publishes `renovate-verify` on Renovate pushes; the `renovate-verify` job in `deploy.yml` publishes the same name for every other pull request once `check` and `build` pass, so human PRs are not blocked.
4. **Renovate membership** is declared in github-infra.
5. **Atomic cutover** — `.github/dependabot.yml` and `dependabot-auto-merge.yml` are removed in the same change as Renovate lands.
6. **Cooling** — Renovate `minimumReleaseAge: 7 days`; aube `minimumReleaseAge: 10080` (minutes). Temporary `minimumReleaseAgeExclude` entries and security overrides carry a removal marker, and glyptodont (`./script/todos`) fails CI once that marker is older than the cooling window.
7. **Commits** — Conventional Commits `chore(deps): …`.
8. **Local** — `mise run update-deps` runs `aube outdated` then `aube update` (within ranges).
9. **allowBuilds** — fail closed; human review when a new lifecycle script appears.
10. **TypeScript** — block major bumps until typescript-eslint supports 7+.

## Considered options

**Keep Dependabot + companion lock regeneration (rejected)** — less aligned with the fleet; Dependabot still does not understand aube.

**Self-hosted Renovate for postUpgradeTasks (rejected)** — more moving parts; hosted Renovate plus aube-lock Check Runs matches the rest of the fleet.

## Consequences

- Add this repository to github-infra `renovate/repos.yaml` and `renovate/rulesets.yaml`.
- Open Dependabot PRs are closed after cutover; Renovate becomes the sole updater.
