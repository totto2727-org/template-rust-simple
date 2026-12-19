# username/project

Replace this line with a one-sentence summary of what the Rust CLI provides.

## Scope and commands

- Run commands from the repository root inside `nix develop` (`rustup` resolves `rust-toolchain.toml` separately).
- `just fix`: Format with `rustfmt` and apply safe Clippy fixes.
- `just check`: Verify formatting (`cargo fmt --check`) and Clippy (`-D warnings`).
- `just build`: Build with `--all-features`.
- `just test`: Run all tests with `--all-features`.
- `just run`: Run the command locally.
- `just ci`: Run `check`, `build`, and `test`.
- `nix build` / `nix run .` / `nix flake check --all-systems --no-build`: Validate the Nix package and flake outputs independently (keep outside `just ci`).

## Principles and constraints

- Keep requirements, state transitions, invariants, and protocol specifications in `specs/*.fsl` (FSL) or `docs/`, not in `AGENTS.md`.
- Keep `AGENTS.md` canonical; do not create `CLAUDE.md`.
- Keep recoverable failures explicit, preserve documented exit behavior, and keep `unsafe` forbidden unless a reviewed exception is necessary.
- Keep `Cargo.toml`, `package.nix`, and flake package/overlay names aligned while distributed as a CLI.
- Update `Cargo.lock` after dependency or toolchain changes, `rust-toolchain.toml` when channels/components change, and `flake.lock` when Nix inputs change.
- Keep CI and publication workflows unchanged unless explicitly requested; publication runs on pushes to `main`. Keep `flakehub-publish-rolling.yml.disabled` disabled until configured and third-party actions are pinned to audited commit SHAs.
