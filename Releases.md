A release is a numbered version of `main`. GitHub builds its four images (the
site, the prices service, the orders service and the tales service) and pushes
them to Docker Hub, and the server runs them. The server never builds anything,
and never runs a copy of the repository. Each release has notes and one file, a
[`compose.yaml`][compose.yaml] with its images pinned, which is all the server
needs beside its `.env` and your shop folder. Once a release is published, it
can't change: GitHub locks its file and its tag.

A release carries the code, never the shop. What's on sale and its prices
are in your shop folder on the server, and change without one (see
[Editing the shop][]).

## Version numbers

Releases are numbered like `v1.2.3`. Raise the last number for fixes, the
middle one for anything new, and the first only for big changes, such as going
live. Numbers to the right of the one you raise go back to 0: after `v1.2.3`
come `v1.2.4`, `v1.3.0` and `v2.0.0`.

Until the site goes live, releases are `v0.…`, starting with `v0.1.0`. Going
live is `v1.0.0`: the release you run with your real listings in the shop
folder, after which you open the shop (see [Editing the shop][going live]).

A version with a hyphen, like `v1.3.0-rc.1`, is a pre-release: a release
candidate, meant for development, which doesn't go live on the server. It gets
images and a `compose.yaml` like any other release, but it isn't marked as the
latest one, and its notes say what it is instead of how to put it live.

## Making a release

1. In a pull request (see [Making changes][]), set the version in
   [`Cargo.toml`][Cargo.toml], under `[workspace.package]`. It's the version
   of the site, shop-core, shop-tools, the orders service and the tales
   service alike.
   Then bring `Cargo.lock` into line with it, and merge as usual:

   ```sh
   cargo update --workspace
   ```

2. On GitHub, open **Actions → Release → Run workflow**, leave **main**
   selected, and run it. The [Release workflow][release.yml]:
   - checks the version: a version number, matched by `Cargo.lock`, not
     released yet, and newer than the latest release;
   - builds the four images from that commit, the same way as the
     [Build check][];
   - once all four have built, pushes them to Docker Hub, tagged with the
     version;
   - makes a draft release with its notes and one file, `compose.yaml`, with
     each image pinned by its version and its digest (made by
     [`release_compose.sh`][release_compose.sh]);
   - for a full release, sends each image's overview from
     [`docs/dockerhub/`][docs/dockerhub/] to its repository on Docker Hub
     (with [`release_overviews.sh`][release_overviews.sh]). A release
     candidate leaves the overviews as they are.

3. Open the draft on the [Releases page][releases page]. Its notes start with
   the two commands that put it live, then list the pull requests merged since
   the last release, sorted by their labels (see
   [`.github/release.yml`][release notes]). A release candidate's notes start
   with a **Release candidate** section instead, which says it doesn't go live
   on the server. Edit them if you like.

4. Publish it. Under **Release label**, choose **Latest**. For a release
   candidate, the workflow has already chosen **Pre-release**: leave it.
   GitHub creates the release's tag when it's published, and from that moment
   the release, its tag and its file can't be changed or deleted. A mistake is
   put right in the next release.

5. Put it live on the server (see [Updating the site][]). A release candidate
   stays off the server.

If the workflow stops, its run on the [Actions tab][release runs] says why,
for example that the version has been released already, or that the Docker
Hub settings below are missing. It pushes nothing until all four images have
built, and makes no draft until they're pushed.

If a run stops before pushing anything, for example when a download fails
while it builds, run it again as it is: open the run and choose **Re-run
failed jobs**. Each version's images can only be pushed once (see below), so
if a run stops after pushing them, or you delete a draft, raise the version
before you run it again. The overviews go last, so if that step alone
fails, the images and the draft are already made: put right what the run
says, then choose **Re-run failed jobs**, which runs only that step again.

## Docker Hub

The images are in four public repositories on Docker Hub:
`jgtel/aether-allure-site`, `jgtel/aether-allure-prices`,
`jgtel/aether-allure-orders` and `jgtel/aether-allure-tales`. They hold
nothing secret, and nothing about your shop. Your Discord name and email, the
settings for orders, the Postmark token and Ghost's Content API key stay in
the server's `.env`, and reach the containers when they start (see
[Settings and secrets][]). As the repositories are public, the server pulls
the images without signing in.

Each repository's overview on Docker Hub is its file in `docs/dockerhub/`:
`site.md`, `prices.md`, `orders.md` and `tales.md`. Edit the file, not the
page on Docker Hub, as every full release replaces the page with the file.

A new image needs its repository made on Docker Hub by hand, public and with
immutable tags (see below), before the first release that pushes it.

The Release workflow signs in to Docker Hub with three settings, under
**Settings → Secrets and variables → Actions** on GitHub:

- the variable `DOCKERHUB_USERNAME`: your Docker Hub username;
- the secret `DOCKERHUB_TOKEN`: a Docker Hub personal access token with
  **Repo Read & Write** access, so it can push images but not delete them;
- the secret `DOCKERHUB_OVERVIEWS_TOKEN`: a second token, with
  **Read, Write, Delete** access, which Docker Hub asks for before it lets a
  token change a repository's overview. Only the step that sends the
  overviews is given it.

Only the Release workflow uses them; the [Build check][] needs no secrets. To
replace a token, make a new one on Docker Hub (your avatar → **Account
settings → Personal access tokens**), give it to GitHub, then delete the old
one on Docker Hub. If a token has an expiry date, do this before it runs
out.

```sh
gh secret set DOCKERHUB_TOKEN --repo jaygtel/ffxivshop
gh secret set DOCKERHUB_OVERVIEWS_TOKEN --repo jaygtel/ffxivshop
```

`gh` asks you to paste each token, so it isn't shown or kept in your shell's
history.

## What keeps a release safe

- **Protect release tags**, a ruleset on the repository: tags that start with
  `v` can't be moved or deleted, by anyone.
- **Release immutability** (Settings → General → Releases): once a release is
  published, its file and its tag are locked.
- **Digests**: the release's `compose.yaml` names each image by its digest as
  well as its version, so the server runs exactly the images the Release
  workflow built.
- **Immutable tags** on Docker Hub (each repository's **Settings → General →
  Tag mutability settings**, set to **All tags are immutable**): once a
  version is pushed, it can't be replaced or deleted.
- The token that pushes the images can't delete anything, and only the
  Release workflow, run by hand from `main`, is given it. The overviews'
  token can, so only the one step that sends the overviews is given it, after
  the images are pushed, and only for a full release.

[Editing the shop]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop
[going live]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop#mistakes-and-going-live
[Making changes]: https://github.com/jaygtel/ffxivshop/wiki/Making-changes
[Build check]: https://github.com/jaygtel/ffxivshop/wiki/Build-check
[Updating the site]: https://github.com/jaygtel/ffxivshop/wiki/Updating-the-site
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets

[compose.yaml]: https://github.com/jaygtel/ffxivshop/blob/main/compose.yaml
[Cargo.toml]: https://github.com/jaygtel/ffxivshop/blob/main/Cargo.toml
[release.yml]: https://github.com/jaygtel/ffxivshop/blob/main/.github/workflows/release.yml
[release_compose.sh]: https://github.com/jaygtel/ffxivshop/blob/main/.github/scripts/release_compose.sh
[release_overviews.sh]: https://github.com/jaygtel/ffxivshop/blob/main/.github/scripts/release_overviews.sh
[docs/dockerhub/]: https://github.com/jaygtel/ffxivshop/tree/main/docs/dockerhub
[release notes]: https://github.com/jaygtel/ffxivshop/blob/main/.github/release.yml

[releases page]: https://github.com/jaygtel/ffxivshop/releases
[release runs]: https://github.com/jaygtel/ffxivshop/actions/workflows/release.yml
