`main` is the only long-lived branch. It only changes through pull requests on
GitHub, and a pull request can only be merged once GitHub has checked the
code, run the tests and built the site (the [Build check][]).

## Each change

1. Make a branch from an up-to-date `main`, and push it to GitHub straight
   away, so it's there and tracked from the start. Name it `feature/…`,
   `fix/…` or `docs/…`, after the thing you're doing:

   ```sh
   git switch main
   git pull --ff-only origin main
   git switch -c feature/real-listings
   git push -u origin feature/real-listings
   ```

2. Work on one file at a time. Commit each file on its own, with a message
   that says what changed and why, and push it. If the change helps with an
   [issue][issues], say so in the message, such as `Helps with #3`. Leave
   `Closes #3` and the like out of commit messages: closing issues is the job
   of the pull request into `main` (step 5).

   ```sh
   git add shop.toml
   git commit
   git push
   ```

3. If the work turns out to need another fix or feature along the way, make a
   branch for it from yours, and merge it back in before you carry on (see
   [A branch inside a branch][]).

4. If the docs need updating or adding to, do that last, on a `docs/…` branch
   made from yours, and merge it back in the same way. The repository's
   documents live in [`docs/`][docs/] (see [Documents][]).

5. Check the work yourself: try it with `trunk serve`, run
   `cargo test --workspace`, and make sure `trunk build --release` works.
   Then open a pull request into `main`, with a `Closes #3` line (with the
   issue's number) in its description for every issue the work settles,
   including anything done on the branches you merged in along the way:

   ```sh
   gh pr create --base main --head feature/real-listings
   ```

   When the pull request is merged, those issues close and their cards move
   to Done.

6. GitHub checks the code, runs the tests and builds the site for the pull
   request: this is the **Build** check (see [Build check][]). Once it has
   passed, merge. `--required` makes the first command wait for the Build
   check alone, not for [Audit][], which doesn't stop a merge:

   ```sh
   gh pr checks feature/real-listings --watch --required
   gh pr merge feature/real-listings --merge
   ```

   GitHub then deletes the branch. To add to a pull request that's still
   open, commit on its branch and push again: the pull request takes the new
   commits, and the Build check runs again before it can be merged.

7. Bring your `main` up to date and delete your copies of the branches, so
   only `main` is left:

   ```sh
   git switch main
   git pull --ff-only origin main
   git branch -d feature/real-listings
   git fetch --prune origin
   git branch -a
   ```

   `git branch -a` should list only `main`, and GitHub's copy of it.

Merged changes reach the server with the next release: see [Releases][] and
[Updating the site][].

## A branch inside a branch

If a branch that's still open needs another fix or feature as part of its work,
make that one from the open branch, push it, and open its pull request back
into it:

```sh
git switch -c fix/price-format feature/real-listings
git push -u origin fix/price-format
gh pr create --base feature/real-listings --head fix/price-format
```

A pull request can only go into a branch that's on GitHub, which the open
branch is if you pushed it when you made it. The Build check only runs on pull
requests into `main`, so there's nothing to wait for here: merge it, then bring
your copy of the open branch up to date and delete the fix's branch:

```sh
gh pr merge fix/price-format --merge
git switch feature/real-listings
git pull --ff-only origin feature/real-listings
git branch -d fix/price-format
git fetch --prune origin
```

A `docs/…` branch for the docs goes back in the same way.

Every branch merges back into the branch it was made from, so only finished
work reaches `main`. GitHub only acts on `Closes #…` in pull requests into
`main`, so put those lines in the pull request that goes into `main`.

## Styles

The site's styles are written in Sass, in [`assets/scss/`][assets/scss/].
Change the partials there, never a CSS file: Trunk compiles them into the
stylesheet the site serves. Which partial holds what, and how to use the named
breakpoints, is on [Assets][the styles].

## Documents

The repository's documents live in [`docs/`][docs/]: the
[README][docs/README.md] and [`NOTICE.md`][docs/NOTICE.md]. GitHub shows the
README on the repository's front page from there, and works out its links
from `docs/`, so links in it to files outside `docs/` start with `../`.

Screenshots of the site for this wiki go in [`docs/images/`][docs/images/],
one folder for each part of the site, such as `docs/images/footer/`. A wiki
page shows one from `main` with its address on GitHub, ending in `?raw=true`,
so add it to `main` before the page that shows it. `.dockerignore` keeps
`docs/images/` out of Docker builds, and `NOTICE.md` lists the screenshots as
the site's design, all rights reserved.

[`LICENSE`][LICENSE] stays at the top level, because that's the only place
GitHub looks for a licence. Guides go in this wiki rather than in the
repository.

## See also

- [Build check][]: what GitHub checks before a pull request can be merged
- [Your own main branch][]: the git hook that stops commits on your own `main`
- [Project layout][]: what each file and folder in the repository is for

[Build check]: https://github.com/jaygtel/ffxivshop/wiki/Build-check
[Audit]: https://github.com/jaygtel/ffxivshop/wiki/Build-check#audit
[Releases]: https://github.com/jaygtel/ffxivshop/wiki/Releases
[Updating the site]: https://github.com/jaygtel/ffxivshop/wiki/Updating-the-site
[Your own main branch]: https://github.com/jaygtel/ffxivshop/wiki/Your-own-main-branch
[Project layout]: https://github.com/jaygtel/ffxivshop/wiki/Project-layout
[A branch inside a branch]: https://github.com/jaygtel/ffxivshop/wiki/Making-changes#a-branch-inside-a-branch
[Documents]: https://github.com/jaygtel/ffxivshop/wiki/Making-changes#documents

[issues]: https://github.com/jaygtel/ffxivshop/issues
[the styles]: https://github.com/jaygtel/ffxivshop/wiki/Assets#the-styles
[assets/scss/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/scss
[docs/]: https://github.com/jaygtel/ffxivshop/tree/main/docs
[docs/README.md]: https://github.com/jaygtel/ffxivshop/blob/main/docs/README.md
[docs/NOTICE.md]: https://github.com/jaygtel/ffxivshop/blob/main/docs/NOTICE.md
[docs/images/]: https://github.com/jaygtel/ffxivshop/tree/main/docs/images
[LICENSE]: https://github.com/jaygtel/ffxivshop/blob/main/LICENSE
