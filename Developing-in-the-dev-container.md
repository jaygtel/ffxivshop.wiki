Everything needed to work on the site runs inside a container, so your
computer only needs two things:

- **Docker** (Docker Desktop on macOS and Windows, Docker Engine on Linux) or
  Podman. With Podman, set `"use_podman": true` in Zed's settings.
- **Zed**, recent enough to have dev container support.

The container also works in VS Code and other editors that support dev
containers. To work without it, see [Running it without the container][].

## First time

1. Open this folder in Zed. When Zed asks, choose **Open in Container**. (If
   you missed the prompt, run *Project: Open Remote* from the command palette
   and pick the dev container.)
2. Zed builds the image and starts the container. The first build takes a few
   minutes; after that it starts in seconds.
3. When it's ready, a terminal shows the installed tool versions. Zed's
   terminals, tasks and rust-analyzer now all run inside the container.
4. Make your `.env` and fill in your Discord name and email (see
   [Settings and secrets][]):

   ```sh
   cp .env.example .env
   ```

The container's settings are in [`.devcontainer/devcontainer.json`][.devcontainer/devcontainer.json],
and [`.devcontainer/post-create.sh`][.devcontainer/post-create.sh] runs once
inside it after it's created.

## Day to day

Run tasks with *task: spawn* (`cmd-shift-r` on macOS, `alt-shift-t` on Linux
and Windows). They're set up in [`.zed/tasks.json`][.zed/tasks.json]:

| Task | What it does |
| --- | --- |
| `trunk serve` | Serves the site at http://localhost:8080, rebuilding on save |
| `trunk build --release` | Builds the finished site into `dist/` |
| `cargo test` | Runs the checks (`cargo test --workspace`) |
| `cargo clippy (site, wasm32)` | Lints the site for the target it ships to |
| `shop-tools: fill shop.toml` | Looks up IDs, icons and stats for new items (see [Adding items][]) |
| `shop-tools: find selected item` | Searches for the item name you've selected |
| `leptosfmt: format view! macros` | Formats Leptos `view!` blocks, then everything else |

Saving a Rust file formats it with rustfmt and shows compiler and clippy
warnings. `leptosfmt` isn't run on save because it removes the braces around
`view!` attribute values; write comparisons there as `n != 0` rather than
`n > 0`. Zed's settings for this project are in
[`.zed/settings.json`][.zed/settings.json], and rustfmt's in
[`rustfmt.toml`][rustfmt.toml].

## What's in the container

Defined by the `dev` stage of the [`Dockerfile`][Dockerfile], on Debian 13
(trixie):

- Rust, at the version set in [`rust-toolchain.toml`][rust-toolchain.toml],
  with rustfmt, clippy, rust-analyzer, rust-src and the
  `wasm32-unknown-unknown` target
- Trunk, wasm-bindgen (matching [`Cargo.lock`][Cargo.lock]) and wasm-opt (from
  Binaryen), so builds never download tools
- leptosfmt, git, a C compiler, curl, nano and sudo (no password)

The versions of Trunk, wasm-bindgen, Binaryen and leptosfmt are set in the
`Dockerfile` (`TRUNK_VERSION`, `WASM_BINDGEN_VERSION`, `BINARYEN_VERSION` and
`LEPTOSFMT_VERSION`).

Downloads are checked against the publishers' SHA-256 checksums. Both Intel/AMD
(x86_64) and ARM (Apple Silicon) machines are supported.

Build output, downloaded crates and your git settings live in Docker volumes
named `aether-allure-*`, so rebuilding the container is quick and keeps them.
Build output goes to the volume rather than `target/` in this folder; the
finished site still goes to `dist/` here.

## Git

Zed's git panel works inside the container. Set your name and email once from
its terminal (they're kept when the container is rebuilt):

```sh
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Your SSH keys stay on your computer, so if you push over SSH, push from a
terminal on your computer (the folder is the same).

How a change gets from a branch into `main` is on [Making changes][].

## Changing the container

Zed doesn't rebuild automatically. After editing [`.devcontainer/`][.devcontainer/]
or the `Dockerfile`, stop the container and reopen the project in the
container:

```sh
docker ps              # find the container's name
docker kill <name>
```

- **Port 8080 in use:** change `forwardPorts` and `TRUNK_SERVE_PORT` in
  `.devcontainer/devcontainer.json`.
- **New Rust version:** change `channel` in `rust-toolchain.toml` and
  `RUST_VERSION` in the Dockerfile to match.
- **Updated wasm-bindgen:** if `cargo update` changes its version in
  `Cargo.lock`, update `WASM_BINDGEN_VERSION` and its two checksums in the
  Dockerfile (from the `.sha256sum` files on its
  [GitHub release][wasm-bindgen releases]). Otherwise Trunk downloads the
  matching version itself, which still works.
- **Start fresh:** with the container stopped, `docker volume rm` the
  `aether-allure-*` volumes:

  ```sh
  docker volume ls --filter name=aether-allure-
  docker volume rm <the names it lists>
  ```

[Running it without the container]: https://github.com/jaygtel/ffxivshop/wiki/Running-it-without-the-container
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[Adding items]: https://github.com/jaygtel/ffxivshop/wiki/Adding-items
[Making changes]: https://github.com/jaygtel/ffxivshop/wiki/Making-changes

[.devcontainer/]: https://github.com/jaygtel/ffxivshop/tree/main/.devcontainer
[.devcontainer/devcontainer.json]: https://github.com/jaygtel/ffxivshop/blob/main/.devcontainer/devcontainer.json
[.devcontainer/post-create.sh]: https://github.com/jaygtel/ffxivshop/blob/main/.devcontainer/post-create.sh
[.zed/tasks.json]: https://github.com/jaygtel/ffxivshop/blob/main/.zed/tasks.json
[.zed/settings.json]: https://github.com/jaygtel/ffxivshop/blob/main/.zed/settings.json
[rustfmt.toml]: https://github.com/jaygtel/ffxivshop/blob/main/rustfmt.toml
[Dockerfile]: https://github.com/jaygtel/ffxivshop/blob/main/Dockerfile
[rust-toolchain.toml]: https://github.com/jaygtel/ffxivshop/blob/main/rust-toolchain.toml
[Cargo.lock]: https://github.com/jaygtel/ffxivshop/blob/main/Cargo.lock

[wasm-bindgen releases]: https://github.com/wasm-bindgen/wasm-bindgen/releases
