`.env` holds your shop details that shouldn't live in the code, and anything
secret the project ever needs. Make it from the template,
[`.env.example`][.env.example], on your computer and on the server, then fill
in the values:

```sh
cp .env.example .env
```

It is:

- ignored by git (see [`.gitignore`][.gitignore]), so it never reaches GitHub,
  and
- ignored by Docker (see [`.dockerignore`][.dockerignore]), so it's never
  copied into an image.

## Shop details

`SHOP_DISCORD` and `SHOP_EMAIL` hold your Discord username and email. In
`.env` they look like this (with your own details):

```dotenv
SHOP_DISCORD=your.discord.name
SHOP_EMAIL=commissions@example.com
```

[`shop.toml`][shop.toml] reads them as `${SHOP_DISCORD:-your.discord.name}`
and `${SHOP_EMAIL:-commissions@example.com}`: the value from `.env`, or the
example after `:-` when it isn't set.

```toml
discord = "${SHOP_DISCORD:-your.discord.name}"
email = "${SHOP_EMAIL:-commissions@example.com}"
```

When an example is used, the build says so with a warning. Once the site is
live (`demo = false`), it stops instead and lists what to set, so visitors
never see the examples. Any double-quoted value in `shop.toml` can work the
same way, with a name of its own that starts with `SHOP_`.

- These aren't secrets: every visitor sees them on the contact card. Keeping
  them in `.env` keeps them out of the code and GitHub.
- Only names that start with `SHOP_` are read, and whatever they hold is
  published on the page. So never give a real secret a `SHOP_` name.
- The values are built into the site:
  - on your computer, the build reads `.env` directly, and `trunk serve`
    rebuilds by itself when you save it;
  - on the server, Docker Compose reads `.env` and passes the values to the
    build (`args:` in [`compose.yaml`][compose.yaml]), so run
    `docker compose up -d --build` after changing it (see
    [Updating the site][]). If that build stops, the site that's already
    running carries on as it was.
- Keep a `.env` on your computer even if you leave the values empty. Without
  one, every build has to recompile the shop.

The `${SHOP_…}` values are filled in when the site is built, by
[`build.rs`][build.rs] using [`src/vars.rs`][src/vars.rs].

## Secrets

The site itself has no secrets: it's static. Never put passwords, tokens or
keys in `shop.toml` or the code. If you add something secret later, put it in
`.env` under a name that doesn't start with `SHOP_`, add its name (without the
value) to `.env.example`, and pass it to the container under `environment:` in
`compose.yaml`. `git status` should never list `.env`.

Your Cloudflare Origin certificate and its private key belong with Traefik's
own config. Never copy them into this repository.

[Updating the site]: https://github.com/jaygtel/ffxivshop/wiki/Updating-the-site

[.env.example]: https://github.com/jaygtel/ffxivshop/blob/main/.env.example
[.gitignore]: https://github.com/jaygtel/ffxivshop/blob/main/.gitignore
[.dockerignore]: https://github.com/jaygtel/ffxivshop/blob/main/.dockerignore
[shop.toml]: https://github.com/jaygtel/ffxivshop/blob/main/shop.toml
[compose.yaml]: https://github.com/jaygtel/ffxivshop/blob/main/compose.yaml
[src/vars.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/vars.rs
[build.rs]: https://github.com/jaygtel/ffxivshop/blob/main/build.rs
