---
status: accepted
---

# aube with paranoid mode for package management

This site builds from live open data and runs Lighthouse in CI, so it installs a non-trivial npm tree and headless browsers. It already used aube commands and a paranoid workspace, but `pnpm-lock.yaml` was still the lockfile and `mise.toml` tracked `aube = "latest"`, so installs were not reproducible or pinned.

## Decision

1. **aube as the sole package manager** — `aube-lock.yaml` replaces `pnpm-lock.yaml`.
2. **`paranoid: true`** in `aube-workspace.yaml` — jailed builds, strict store integrity, and a seven-day minimum release age (aligned with Renovate; see ADR 0002).
3. **Explicit build approval** — lifecycle scripts run only when listed in `allowBuilds` (`sharp`, `esbuild`, `playwright`).
4. **Version pinning** — `node` and `aube` in `.mise.toml`, matching `packageManager` in `package.json`, with `packageManagerStrictVersion: true`.
5. **CVE audit in CI** — `aube audit --audit-level moderate --ignore-unfixable` via `./script/audit`, in the `check` job and in `./script/cibuild`.
6. **Frozen installs in CI** — `aube ci` via `./script/ci-install`, with the aube store cached on `aube-lock.yaml`.
7. **Trust-policy exception** — `why-is-node-running@3.2.2` stays on `trustPolicyExclude` (provenance is on 3.2.0 but not 3.2.2).

## Considered options

**Keep `pnpm-lock.yaml` (rejected)** — Renovate would regenerate a lockfile the project no longer uses.

**Track `aube@latest` (rejected)** — an unpinned toolchain makes installs and Renovate verification non-reproducible.

## Consequences

- New dependencies with lifecycle scripts need an explicit `allowBuilds` entry before CI passes.
- Toolchain bumps arrive as Renovate PRs that change `.mise.toml` and `packageManager` together.
