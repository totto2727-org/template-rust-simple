# username/project

Replace this paragraph with a concise description of what the command-line application does, who it serves, and why a user would run it.

## Usage

Show one representative command invocation and its expected output or observable effect.

```console
$ project
Replace this output.
```

## Key features

- Replace this item with a user-visible capability.
- Replace this item with another user-visible capability.
- Replace this item with another user-visible capability.

## Prerequisites

- **Nix with flakes enabled**
- **Rust and Cargo** when using a `cargo install` path

## Setup

Choose one method. Remove unsupported paths before publishing.

### Run without installing

```bash
nix run github:username/project
```

### Install

Choose one supported installation command. Remove unsupported commands before publishing the README.

```bash
# crates.io
cargo install project
# Git
cargo install --git https://github.com/username/project.git
# Nix
nix profile add github:username/project
```

### Nix flake

Add the project's overlay and package to `flake.nix`.

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    project.url = "github:username/project";
  };

  outputs = { nixpkgs, project, ... }:
    let
      system = "aarch64-darwin"; # Replace with a supported host system.
      pkgs = import nixpkgs {
        inherit system;
        overlays = [ project.overlays.default ];
      };
    in
    {
      devShells.${system}.default = pkgs.mkShell {
        packages = [ pkgs.project ];
      };
    };
}
```

## API

### `project`

Replace this text with the command's caller-visible inputs, outputs, exit behavior, and constraints. Show one representative discovery command or API example; do not repeat it for each setup path.

```console
$ project --help
Replace this output.
```

## Development

For project structure and development commands, see [AGENTS.md](./AGENTS.md).

## License

[MIT](./LICENSE)
