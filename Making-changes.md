`main` is the only long-lived branch. It only changes through pull requests on
GitHub, and a pull request can only be merged once GitHub has checked that the
site builds (the [Build check][]).

## Each change

1. Make a branch for the feature or fix from an up-to-date `main`. Name it
   `feature/…` or `fix/…`:

   ```sh
   git switch main
   git pull --ff-only origin main
   git switch -c feature/real-listings
   ```

2. Make the change and commit it on that branch. Before you open a pull
   request, check it yourself: try it with `trunk serve`, run
   `cargo test --workspace`, and make sure `trunk build --release` works.

3. Push the branch and open a pull request into `main`:

   ```sh
   git push -u origin feature/real-listings
   gh pr create --base main --head feature/real-listings
   ```

   If it finishes an [issue][issues], put `Closes #3` (with the issue's
   number) in the description. When the pull request is merged, the issue
   closes and its card moves to Done.

4. GitHub builds the site for the pull request: this is the **Build** check
   (see [Build check][]). Once it has passed, merge:

   ```sh
   gh pr checks --watch
   gh pr merge --merge
   ```

   GitHub then deletes the branch. To add to a pull request that's still
   open, commit on its branch and push again: the pull request takes the new
   commits, and the Build check runs again before it can be merged.

5. Bring your `main` up to date and delete your copy of the branch:

   ```sh
   git switch main
   git pull --ff-only origin main
   git branch -d feature/real-listings
   git fetch --prune origin
   ```

To put the merged change live on the server, see [Updating the site][].

## A branch inside a branch

If a branch that's still open needs another fix or feature as part of its work,
make that one from the open branch, and open its pull request back into it:

```sh
git switch -c fix/price-format feature/real-listings
gh pr create --base feature/real-listings --head fix/price-format
```

The open branch has to be on GitHub before a pull request can go into it, so
push it first. The Build check only runs on pull requests into `main`, so
there's nothing to wait for here: merge it, then bring your copy of the open
branch up to date and delete the fix's branch:

```sh
gh pr merge fix/price-format --merge
git switch feature/real-listings
git pull --ff-only origin feature/real-listings
git branch -d fix/price-format
git fetch --prune origin
```

Every branch merges back into the branch it was made from, so only finished
work reaches `main`. GitHub only acts on `Closes #…` in pull requests into
`main`, so put those lines in the pull request that goes into `main`.

## See also

- [Build check][]: what GitHub checks before a pull request can be merged
- [Your own main branch][]: the git hook that stops commits on your own `main`

[Build check]: https://github.com/jaygtel/ffxivshop/wiki/Build-check
[Updating the site]: https://github.com/jaygtel/ffxivshop/wiki/Updating-the-site
[Your own main branch]: https://github.com/jaygtel/ffxivshop/wiki/Your-own-main-branch

[issues]: https://github.com/jaygtel/ffxivshop/issues
