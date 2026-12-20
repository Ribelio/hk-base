# hk-base

Shared [hk](https://hk.jdx.dev/) hygiene configuration published as a [Pkl package](https://pkl-lang.org/main/current/language-reference/index.html#projects).

## Usage

In a repository's `hk.pkl`:

```pkl
amends "package://github.com/Ribelio/hk-base/releases/download/v1.0.0/hk-base@1.0.0#/base.pkl"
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

## Releasing

1. Bump `version` in `PklProject` (and the example URI in `base.pkl` and `README.md`).

2. Package artifacts:

   ```sh
   mise x hk pkl -- pkl project package --output-path .out
   ```

3. Tag `v<version>` and upload `.out/hk-base@<version>*` to the GitHub release.
