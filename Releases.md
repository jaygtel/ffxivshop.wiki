The server only ever builds a published release, never a copy of the
repository. A release is a numbered version of `main`, with notes and a bundle
of its source that the server builds from. Once it's published, it can't
change: GitHub locks its files and its tag.

## Version numbers

Releases are numbered like `v1.2.3`. Raise the last number for fixes, the
middle one for anything new, and the first only for big changes, such as going
live. Numbers to the right of the one you raise go back to 0: after `v1.2.3`
come `v1.2.4`, `v1.3.0` and `v2.0.0`.

Until the site goes live, releases are `v0.…`, starting with `v0.1.0`. Going
live is `v1.0.0`, the first release with `demo = false` (see
[Editing the shop][going live]).

A version with a hyphen, like `v1.3.0-rc.1`, is a pre-release, for trying
something out on GitHub. `deploy.sh` never deploys one.

## Making a release

1. In a pull request (see [Making changes][]), set the version in
   [`Cargo.toml`][Cargo.toml], under `[workspace.package]`. It's the version
   of the site, shop-tools and the orders service alike. Then bring
   `Cargo.lock` into line with it, and merge as usual:

   ```sh
   cargo update --workspace
   ```

2. On GitHub, open **Actions → Release → Run workflow**, leave **main**
   selected, and run it. The [Release workflow][release.yml]:
   - checks the version: a version number, matched by `Cargo.lock`, not
     released yet, and newer than the latest release;
   - builds that commit the same way as the [Build check][];
   - makes a draft release with its notes and three files.

3. Open the draft on the [Releases page][releases page]. Its notes list the
   pull requests merged since the last release, sorted by their labels (see
   [`.github/release.yml`][release notes]); edit them if you like. Its files
   are:
   - `aether-allure-v1.2.3.tar.gz`: the source the server builds;
   - `deploy.sh`: the script that deploys it;
   - `SHA256SUMS`: the checksums of both.

4. Publish it. Leave **Set as the latest release** ticked. GitHub creates the
   release's tag then, and from that moment the release, its tag and its files
   can't be changed or deleted. A mistake is put right in the next release.

5. Deploy it on the server (see [Updating the site][]).

If the workflow stops, its run on the [Actions tab][release runs] says why,
for example that the version has been released already. It makes nothing
until every check has passed.

## What keeps a release safe

- **Protect release tags**, a ruleset on the repository: tags that start with
  `v` can't be moved or deleted, by anyone.
- **Release immutability** (Settings → General → Releases): once a release is
  published, its files and its tag are locked.
- `SHA256SUMS`: `deploy.sh` checks the bundle against it before unpacking
  anything.
- An attestation: the Release workflow records on GitHub that it made the
  bundle and `deploy.sh`, from which commit. If GitHub's CLI is installed and
  signed in on the server, `deploy.sh` checks that record too. Anyone can
  check a download themselves:

  ```sh
  gh attestation verify aether-allure-v1.2.3.tar.gz --repo jaygtel/ffxivshop
  ```

[going live]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop#mistakes-and-going-live
[Making changes]: https://github.com/jaygtel/ffxivshop/wiki/Making-changes
[Build check]: https://github.com/jaygtel/ffxivshop/wiki/Build-check
[Updating the site]: https://github.com/jaygtel/ffxivshop/wiki/Updating-the-site

[Cargo.toml]: https://github.com/jaygtel/ffxivshop/blob/main/Cargo.toml
[release.yml]: https://github.com/jaygtel/ffxivshop/blob/main/.github/workflows/release.yml
[release notes]: https://github.com/jaygtel/ffxivshop/blob/main/.github/release.yml

[releases page]: https://github.com/jaygtel/ffxivshop/releases
[release runs]: https://github.com/jaygtel/ffxivshop/actions/workflows/release.yml
