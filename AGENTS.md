# hk-base

Shared `hk` hygiene steps, published as a Pkl package (`Ribelio/hk-base`).
Every consumer `hk.pkl` amends `package://github.com/Ribelio/hk-base/releases/download/v<version>/hk-base@<version>#/base.pkl`.

## Changing the base

- Edit `base.pkl` only (plus `README.md` when a tool or profile changes).
  Consumers amend this package; never edit a consumer's `hk.pkl` to fix a
  shared step — fix it here and bump them.
- Adding a step that runs offline in pre-commit/check: plain `Builtins.*`
  entry. A step that needs the network (e.g. `osv_scanner`) goes behind
  `profiles = List("online")` and is documented in the README under
  "Online checks" — never a `pre-push` hook, which consumers assigning
  `hooks { ["pre-push"] { steps = ... } }` would replace.
- Tools the base needs are declared in `mise/conf.d/dev.toml` in the
  dotfiles repo (that comment lists them), not here.

## Releasing (exactly like the previous version)

1. Bump `version` in `PklProject` and the example URIs in `base.pkl` and
   `README.md`.
2. `mise x hk pkl -- pkl project package --output-path .out`
3. Commit, tag `v<version>`, push, then
   `gh release create v<version> .out/hk-base@<version>* --title v<version> --notes '…'`
   (four assets: the descriptor, its `.sha256`, the zip, its `.sha256`).
4. Bump every consumer's `hk.pkl` to `@<version>` (search `hk-base@` across
   `~/Villa` and the dotfiles repo), run `mise x hk -- hk check --all` in
   each, and commit per repo. A `hk check` failure caused by a newly added
   base step is a real finding in that repo's files, not a bump bug: fix the
   repo's files or leave it for its owner.
