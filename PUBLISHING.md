# Publishing to the Zed extensions registry

Not published yet. The owner opens the registry PR from their own fork. Rules: <https://zed.dev/docs/extensions/publishing/overview>.

## Before the PR

- [x] Licence: `MIT OR Apache-2.0` (`LICENSE-MIT`, `LICENSE-APACHE`).
- [ ] Re-test in Zed at the commit you submit: command palette, `zed: install dev extension`, pick this folder, then `icon theme selector: toggle` and check `.pel` and `pelago.yaml` in both variants.
- [ ] The id `pelago-icons` has no `zed` or `extension` in it; check the registry (`https://api.zed.dev/extensions?filter=pelago`) for a clash.
- [ ] The repository must be public and the submodule commit must be on a branch (for example `main`).
- [ ] `version` in `extension.toml` equals the one you put in the registry.
- [ ] The repository uses the SHA-256 git object format. Check that the registry's submodule flow (and GitHub) accept it; if not, recreate the repository with SHA-1 before submitting.

## The registry PR

Fork `zed-industries/extensions` to your own account, then:

```
git clone https://github.com/<you>/extensions
cd extensions
git submodule init
git submodule update
git submodule add https://github.com/<owner>/zed-pelago-icons.git extensions/pelago-icons
git add extensions/pelago-icons
```

Add to the top-level `extensions.toml`:

```toml
[pelago-icons]
submodule = "extensions/pelago-icons"
version = "0.1.0"
```

Then `pnpm sort-extensions` and open the PR. One extension per PR.

## Updating later

Bump `version` here, push, then in your registry fork run `git submodule update --remote extensions/pelago-icons`, set the new `version` in `extensions.toml`, and open a PR.
