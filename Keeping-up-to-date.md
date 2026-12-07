Everything this project pins is kept up to date: the crates, the Rust version,
the base images, the actions and the build tools. Updates are merged into
`main` like any other change, and nothing on the server changes until you
publish and deploy a release (see [Releases][]).

## Dependabot's pull requests

Every Monday morning [Dependabot][dependabot.yml] opens a pull request for
each of these that has something newer, assigned to you and labelled
`area: tooling`:

| Pull request | What it updates |
| --- | --- |
| crates | every crate in `Cargo.lock`, within what `Cargo.toml` allows, like `cargo update` |
| rust-and-images | the Rust version in `rust-toolchain.toml`, and the rust, nginx and Debian images the `Dockerfile` starts from, with their digests |
| actions | the actions in `.github/workflows` |
| ghost | the Ghost and MySQL images in `deploy/ghost/compose.yaml`, with their digests |

Crates and actions are only offered once they've been out for a week, which
keeps out most hijacked releases, and the nginx and Debian images three days
after they're pushed. The Rust image and `rust-toolchain.toml` don't wait, so
they always match. nginx stays on its stable branch, the even versions such as
1.30 and 1.32: Dependabot skips the odd ones, which are nginx's mainline
branch.

Ghost and MySQL wait three days as well. MySQL stays on 8.4 and Ghost on 6: a
new major version of either is planned work, as Ghost only supports MySQL 8,
and a new Ghost can change what the tales service relies on. Ghost isn't part
of the releases, so merging its pull request changes nothing on the server
until you update Ghost there (see
[Keeping Ghost running][keeping ghost running]).

The [Build check][] checks, tests and builds each pull request. If it passes,
look over the changes and merge it as usual (see [Making changes][]). Merging
one leaves the others out of date with `main`: comment `@dependabot rebase` on
each, and Dependabot brings it up to date and the Build check runs again. If a
check fails, its **Details** link shows where: fix `main` and comment
`@dependabot recreate` on the pull request, or close it, and Dependabot tries
again the next Monday.

## Security alerts

Dependabot alerts are on. When a crate in `Cargo.lock`, or an action, has a
known security problem, GitHub lists it under
**Security and quality → Dependabot** and emails you. If a fixed version
exists, Dependabot opens a pull request for it straight away, without
waiting for Monday. Link each alert to the issue that fixes it: on the issue,
**Relationships → Add security alert**.

## The versions check

A few pins are out of Dependabot's reach: Trunk, wasm-opt, dart-sass and
leptosfmt in the `Dockerfile` (dart-sass's version is in `Trunk.toml` too), and
crates whose newer versions need `Cargo.toml` changing, usually along with the
code. The [Versions check][versions.yml] looks for these every Monday. If it
finds any, it opens the issue **Newer versions to update by hand**, with the
lines to change in the `Dockerfile` (and, for dart-sass, in `Trunk.toml`) and
the new checksums, worked out from the downloads and compared with any the
project publishes. It updates that issue each week, and closes it once
everything is up to date. It can also be run by hand from the
[Actions tab][versions runs].

## wasm-bindgen

The wasm-bindgen tool has to match the wasm-bindgen crate in `Cargo.lock`. The
`Dockerfile` builds the tool from crates.io at whatever version `Cargo.lock`
has, so it follows Dependabot's crate updates by itself.

[Releases]: https://github.com/jaygtel/ffxivshop/wiki/Releases
[Build check]: https://github.com/jaygtel/ffxivshop/wiki/Build-check
[Making changes]: https://github.com/jaygtel/ffxivshop/wiki/Making-changes
[keeping ghost running]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#keeping-ghost-running

[dependabot.yml]: https://github.com/jaygtel/ffxivshop/blob/main/.github/dependabot.yml
[versions.yml]: https://github.com/jaygtel/ffxivshop/blob/main/.github/workflows/versions.yml
[versions runs]: https://github.com/jaygtel/ffxivshop/actions/workflows/versions.yml
