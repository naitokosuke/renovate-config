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
    "github>naitokosuke/renovate-config:groupVitePlus",
    "github>naitokosuke/renovate-config:automergeNonMajor"
  ]
}
```

## Presets

### default

* `config:recommended`, plus config migration PRs and warnings for abandoned packages
* Every minor and patch update in one PR (`group:allNonMajor`), and the GitHub Actions in another
* Weekly lock file maintenance
* Bumps the ranges in `package.json` and pnpm catalogs instead of only the lockfile (`rangeStrategy: bump`)
* Waits until a release is 3 days old
* `chore(deps):` commit messages
* Runs on the `schedule` preset

### schedule

Saturday before 4am, Asia/Tokyo, for both updates and lock file maintenance. Included in `default`.

### automergeNonMajor (opt-in)

Automerges minor and patch updates once CI passes. Use it only in repositories whose CI runs on pull requests.

### groupVitePlus (opt-in)

Moves `vite-plus`, `vite` (aliased to `@voidzero-dev/vite-plus-core`), `@voidzero-dev/*`, `vitest`, and `@vitest/*` in one PR, majors included.

### groupVize (opt-in)

Moves `vize`, `@vizejs/*`, and `oxlint-plugin-vize` in one PR.
