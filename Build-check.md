[`.github/workflows/build.yml`][.github/workflows/build.yml] runs on GitHub for
every pull request into `main`. It builds the site, the prices service, the
orders service and the tales service the same way the Release workflow does,
from the `site`, `prices`, `orders` and `tales` stages of the
[`Dockerfile`][Dockerfile], and keeps nothing. It never pushes or deploys
anything: only the Release workflow pushes images, for each release (see
[Releases][]). Dependabot's pull requests are built the same way (see
[Keeping up to date][]). It doesn't run the tests; those are yours to run
before you open a pull request (see [Making changes][]).

Nothing from `.env` is needed to build. Your Discord name and email, the
orders service's settings, the Postmark token and Ghost's Content API key are
only read when the containers start on the server (see
[Settings and secrets][]), so the check has no secrets and needs none.

Every run is listed on the [Actions tab][build runs].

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

[.github/workflows/build.yml]: https://github.com/jaygtel/ffxivshop/blob/main/.github/workflows/build.yml
[Dockerfile]: https://github.com/jaygtel/ffxivshop/blob/main/Dockerfile

[build runs]: https://github.com/jaygtel/ffxivshop/actions/workflows/build.yml
