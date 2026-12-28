# hk-base

Shared [hk](https://hk.jdx.dev/) hygiene configuration published as a [Pkl package](https://pkl-lang.org/main/current/language-reference/index.html#projects).

## Usage

In a repository's `hk.pkl`:

```pkl
amends "package://github.com/Ribelio/hk-base/releases/download/v1.2.0/hk-base@1.2.0#/base.pkl"
import "hk:/Builtins.pkl"

steps {
  // Repo-specific steps here.
}
```

Because this is consumed via a `package://` URI, `hk` caches the archive locally under `$XDG_CACHE_HOME/pklr/packages/` (and the `pkl` CLI caches under `$XDG_CACHE_HOME/pkl/`), so hooks work offline after the first fetch.

## Host requirements

`base.pkl` amends `hk:/Config.pkl` (requires `hk` > 2.14.0) and runs the following external tools when matching files exist in a repo (typically provided via `mise`):

- `hk` (> 2.14.0)
- `gitleaks`
- `shellcheck`
- `tombi`
- `rumdl` (non-fixable rules are disabled inline via `--extend-disable`, no host config needed)
- `typos`
- `arbitre` (`github:jdx/arbitre`, runs only when `.github/workflows` or actions exist)
- `zizmor` (runs only on `.github/workflows/*`, `.github/dependabot.yml` and `action.yml` files)
- `osv-scanner` (lockfiles only; gated behind the `online` profile — see below)
- `git`, `grep`, `sed` and `awk`, for `agents-paths`

## Paths in `AGENTS.md`

`agents-paths` fails when an `AGENTS.md` names a path under `~` that does not
exist, so agents are not sent to folders that moved. Every commit checks every
`AGENTS.md` in the repo, and the one at its root even when git ignores it.

- A path on another machine: write `host:~/path`.
- A placeholder (`<name>`, `{a,b}`, `*`, `$name`) is checked up to its folder.
- Only paths that start with `~/` or the home folder count, not relative ones.
- It does nothing in GitHub Actions, where none of these paths exist.

## Online checks

`osv_scanner` queries the OSV database, so it is offline-unsafe and is
disabled by default: it only runs when the `online` profile is enabled.
Enable it for CI and pre-push with `HK_PROFILE=online` or
`hk --profile online` (e.g. `HK_PROFILE=online hk check --all`).

The base deliberately does not declare a `pre-push` hook: a consumer that
sets `hooks { ["pre-push"] { steps = ... } }` would replace a base hook,
so the profile keeps `osv_scanner` opt-in without clobbering consumer hooks.

## Releasing

1. Bump `version` in `PklProject` (and the example URI in `base.pkl` and `README.md`).

2. Package artifacts:

   ```sh
   mise x hk pkl -- pkl project package --output-path .out
   ```

3. Tag `v<version>` and upload `.out/hk-base@<version>*` to the GitHub release.
