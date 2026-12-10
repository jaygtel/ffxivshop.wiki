[`.github/workflows/build.yml`][.github/workflows/build.yml] runs on GitHub for
every pull request into `main`. It checks the Rust code first, then builds
the site, the prices service, the orders service and the tales service the
same way the Release workflow does, from the `site`, `prices`, `orders` and
`tales` stages of the [`Dockerfile`][Dockerfile], and keeps nothing. It never
pushes or deploys anything: only the Release workflow pushes images, for each
release (see [Releases][]). Dependabot's pull requests are checked the same
way (see [Keeping up to date][]).

Nothing from `.env` is needed to build. Your Discord name and email, the
orders service's settings, the Postmark token and Ghost's Content API key are
only read when the containers start on the server (see
[Settings and secrets][]), so the check has no secrets and needs none. Nor
is your shop: nothing about it is built into the site or the images, and the
tests read the sample shop in
[`core/tests/sample-shop/`][core/tests/sample-shop/].

Every run is listed on the [Actions tab][build runs].

## What it checks

The **Build** check looks at the Rust code before it builds anything, as that
fails sooner:

- the formatting, with rustfmt;
- clippy, with every warning treated as an error: once for everything that
  runs natively (shop-core, the site's tests, shop-tools, and the orders and
  tales services), and once for the site as browsers run it, in WebAssembly;
- every test in the workspace, the same tests you run before you open a pull
  request (see [Making changes][]);
- the four Docker Hub overviews in [`docs/dockerhub/`][docs/dockerhub/]: each
  has to be there, with something in it, and under the size Docker Hub
  takes, as the Release workflow sends them with a full release. Nothing is
  sent here.

Clippy and the tests use exactly the crates in `Cargo.lock`, like the image
builds. To run the same checks yourself:

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo clippy -p ffxiv-shop --target wasm32-unknown-unknown --locked -- -D warnings
cargo test --workspace --locked
bash .github/scripts/release_overviews.sh --check
```

## Audit

A second job, **Audit**, checks the crates in `Cargo.lock` against the RustSec
advisory database, with cargo-audit. It fails if any of them has a known
security problem, and only warns about lesser ones, such as a crate that's no
longer maintained or a version that's been yanked. The ruleset doesn't require
it, so it doesn't stop a merge: an advisory can appear on any day, whatever the
pull request changes, and some need a decision rather than an update. When it
fails, its **Details** link names the crate and the advisory. Fix it on a
branch of its own, like any security alert (see
[Keeping up to date][security alerts]). To check on your computer (the first
line installs cargo-audit, and is only needed once):

```sh
cargo install --locked cargo-audit
cargo audit
```

## When a pull request can be merged

On GitHub, the **Protect main** ruleset only lets a pull request be merged
when:

- the **Build** check has passed, and
- the branch is up to date with `main`, so the check has built exactly what
  `main` will become.

## Out of date or failing

If GitHub says the branch is out of date (for example because another pull
request was merged first), bring it up to date and the check runs again:

```sh
gh pr update-branch
```

That adds a commit to the branch on GitHub, so run `git pull` on the branch
before you carry on with it. If the check fails, the pull request's
**Details** link shows where. Fix it on the branch and push, and the check
runs again.

[Releases]: https://github.com/jaygtel/ffxivshop/wiki/Releases
[Keeping up to date]: https://github.com/jaygtel/ffxivshop/wiki/Keeping-up-to-date
[Making changes]: https://github.com/jaygtel/ffxivshop/wiki/Making-changes
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[security alerts]: https://github.com/jaygtel/ffxivshop/wiki/Keeping-up-to-date#security-alerts

[.github/workflows/build.yml]: https://github.com/jaygtel/ffxivshop/blob/main/.github/workflows/build.yml
[Dockerfile]: https://github.com/jaygtel/ffxivshop/blob/main/Dockerfile
[core/tests/sample-shop/]: https://github.com/jaygtel/ffxivshop/tree/main/core/tests/sample-shop
[docs/dockerhub/]: https://github.com/jaygtel/ffxivshop/tree/main/docs/dockerhub

[build runs]: https://github.com/jaygtel/ffxivshop/actions/workflows/build.yml
