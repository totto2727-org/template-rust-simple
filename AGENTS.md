# template-rust-simple initialization

## CI and publication policy

Keep `.github/workflows/ci.yml` and `flakehub-publish-rolling.yml.disabled` unchanged by default. Preserve existing triggers (do not replace `main`-push publication with tag triggers). Change workflows only for an explicit user request or demonstrated project requirement, keep `totto2727-org/monorepo` actions on `@main`, and retain this policy in the generated `AGENTS.md`.

## 1. Establish the project and environment

- Confirm repository name, crate/command name, purpose, license, and publication targets (crates.io / FlakeHub) with the user.
- Enter `nix develop` from the copied repository root before running Cargo or Just tasks. Review `.envrc` before running `direnv allow`.

## 2. Replace metadata and starter files

- Replace `project` and `username/project` in `Cargo.toml`, `package.nix`, `flake.nix` (package/overlay attributes and description), `tests/cli.rs`, and `LICENSE`.
- Adjust `rust-toolchain.toml` and `rust-version` in `Cargo.toml` if required, and replace `src/main.rs` and `tests/cli.rs` with the actual project.
- Retain Nix package/overlay outputs for a distributable CLI (remove them together with Nix install paths if not a CLI). Do not create `CLAUDE.md`.

## 3. Promote project documentation

- Customize `README_TEMPLATE.md` for end-user usage, supported installation alternatives (`nix run`, `cargo install`, `nix profile add`, declarative `flake.nix` overlay), and public command surface.
- Customize `AGENTS_TEMPLATE.md` keeping it slim (overview, non-obvious constraints, commands, and `specs/*.fsl` / `docs/` pointer for specifications).
- Replace the template docs and remove the `*_TEMPLATE.md` files:

```bash
rm README.md AGENTS.md
mv README_TEMPLATE.md README.md
mv AGENTS_TEMPLATE.md AGENTS.md
```

## 4. Configure optional publication

- **crates.io**: No automated workflow is included. Confirm crate ownership, validate `cargo package --list` and `cargo publish --dry-run` inside `nix develop`, or set `publish = false` in `Cargo.toml` and omit crates.io install instructions if unwanted.
- **FlakeHub (`flakehub-publish-rolling.yml.disabled`)**: Keep disabled until explicitly requested (delete if unwanted). Verify public visibility and trusted org binding via [flakehub.com/new](https://flakehub.com/new), pin third-party actions to audited commit SHAs, protect `main`, run `just ci` and `nix flake check --all-systems --no-build`, then rename to `flakehub-publish-rolling.yml`.

## 5. Validate and hand off

- Update `Cargo.lock` after manifest/dependency changes and `flake.lock` after Nix input changes.
- Run `just ci` inside `nix develop` and `nix flake check --all-systems --no-build`. Keep Nix package builds outside normal CI.
- Review final docs for leftover placeholders and broken links before committing.
