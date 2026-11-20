The **Protect main** ruleset protects `main` on GitHub (see
[Build check][protect main]). Your own copy of `main` is protected by
[`.githooks/reference-transaction`][.githooks/reference-transaction], a git
hook that only lets it move to match GitHub's `main`. Turn it on once, in this
folder on your computer (the dev container uses the same folder, so it's on
there too):

```sh
git config core.hooksPath .githooks
```

From then on, `git pull --ff-only origin main` works as usual, but a commit or
merge on `main` is stopped before `main` changes, with a message saying what
to do next.

## After a stopped commit

Your changes are still there, not committed yet. Make a branch and commit
again there:

```sh
git switch -c feature/<name>
```

## After a stopped merge

Git may already have changed your files. `git reset --merge` puts them back:

```sh
git reset --merge
```

## What it doesn't do

It only guards `main`. Other branches work as normal, and it doesn't build or
check anything. How changes do reach `main` is on [Making changes][].

[protect main]: https://github.com/jaygtel/ffxivshop/wiki/Build-check#when-a-pull-request-can-be-merged
[Making changes]: https://github.com/jaygtel/ffxivshop/wiki/Making-changes

[.githooks/reference-transaction]: https://github.com/jaygtel/ffxivshop/blob/main/.githooks/reference-transaction
