[`.github/workflows/build.yml`][.github/workflows/build.yml] runs on GitHub for
every pull request into `main`. It builds the site, the prices service and the
orders service the same way the server does, from the `site`, `prices` and
`orders` stages of the [`Dockerfile`][Dockerfile], and keeps nothing. It never
deploys: the server only runs published releases (see [Releases][]), and the
Release workflow runs these same builds on the commit it's about to release.
Dependabot's pull requests are built the same way (see
[Keeping up to date][]). It doesn't run the tests; those are yours to run
before you open a pull request (see [Making changes][]).

Your real Discord name and email stay in the server's `.env` and never go to
GitHub, so the check builds with stand-ins. That way it still passes once you
set `demo = false` (see [Settings and secrets][]). The orders service's
settings and the Postmark token are only read when it runs on the server, so
the check doesn't need them.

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
