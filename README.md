# renovate-config

[Renovate](https://docs.renovatebot.com/) presets shared across naitokosuke's repositories.

The layout follows [hatena/renovate-config](https://github.com/hatena/renovate-config): one small preset per concern, and a `default.json` that pulls the common ones in. The contents follow [unjs/renovate-config](https://github.com/unjs/renovate-config).

## Usage

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>naitokosuke/renovate-config"]
}
```

Add opt-in presets after the default one:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>naitokosuke/renovate-config",
    "github>naitokosuke/renovate-config:automergeNonMajor"
  ]
}
```

## Presets

### default

* `config:recommended`, plus config migration PRs and warnings for abandoned packages
* Every minor and patch update in one PR (`group:allNonMajor`), and the GitHub Actions in another
* Weekly lock file maintenance
* Updates `flake.lock` through the nix manager, which Renovate disables by default
* Bumps the ranges in `package.json` and pnpm catalogs instead of only the lockfile (`rangeStrategy: bump`)
* Waits until a release is 2 days old, and passes the same wait to pnpm and Cargo so that lock file maintenance follows it too
* `chore(deps):` commit messages
* Runs on the `schedule` preset
* Keeps Vite+ and Vize in one PR each (`group/vite-plus`, `group/vize`)

### schedule

Every weekend (Saturday and Sunday), Asia/Tokyo, for both updates and lock file maintenance. The Mend-hosted app runs a repository only daily until one of its Renovate PRs is merged, so a narrower window can go without a job. Included in `default`.

### automergeNonMajor (opt-in)

Automerges minor and patch updates once CI passes. Use it only in repositories whose CI runs on pull requests.

### group/vite-plus

Moves `vite-plus`, `vite` (aliased to `@voidzero-dev/vite-plus-core`), `@voidzero-dev/*`, `vitest`, and `@vitest/*` in one PR, majors included. Included in `default`.

### group/vize

Moves `vize`, `@vizejs/*`, and `oxlint-plugin-vize` in one PR. Included in `default`.
