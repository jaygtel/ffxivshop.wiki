Everything needed to work on the site runs inside a container, so your
computer only needs two things:

- **Docker** (Docker Desktop on macOS and Windows, Docker Engine on Linux) or
  Podman. With Podman, set `"use_podman": true` in Zed's settings.
- **Zed**, recent enough to have dev container support.

The container also works in VS Code and other editors that support dev
containers. To work without it, see [Running it without the container][].

## First time

1. Open this folder in Zed. When Zed asks, choose **Open in Container**. (If
   you missed the prompt, run *Project: Open Remote* from the command palette
   and pick the dev container.)
2. Zed builds the image and starts the container. The first build takes a few
   minutes; after that it starts in seconds.
3. When it's ready, a terminal shows the installed tool versions. Zed's
   terminals, tasks and rust-analyzer now all run inside the container.
4. Make your `.env` and fill in your Discord name and email (see
   [Settings and secrets][]):

   ```sh
   cp .env.example .env
   ```

5. Make your shop folder, `shop-data/`, which git ignores (see
   [Editing the shop][]). To start from the sample shop:

   ```sh
   cp -r core/tests/sample-shop shop-data
   ```

   Its items are made up, so put your own in before you run shop-tools on it
   (see [Adding items][]).

The container's settings are in [`.devcontainer/devcontainer.json`][.devcontainer/devcontainer.json],
and [`.devcontainer/post-create.sh`][.devcontainer/post-create.sh] runs once
inside it after it's created.

## Day to day

Run tasks with *task: spawn* (`cmd-shift-r` on macOS, `alt-shift-t` on Linux
and Windows). They're set up in [`.zed/tasks.json`][.zed/tasks.json]:

| Task | What it does |
| --- | --- |
| `trunk serve` | Serves the site at http://localhost:8080, rebuilding on save |
| `trunk build --release` | Builds the finished site into `dist/` |
| `cargo test` | Runs the checks (`cargo test --workspace`) |
| `cargo clippy (site, wasm32)` | Lints the site for the target it ships to |
| `cargo clippy (shop-core, wasm32)` | Lints shop-core as the site uses it, for the same target |
| `shop-tools: update shop-data` | Builds the files of new items in `shop-data/`, then works out the market board's prices (see [Adding items][] and [Prices from the market board][prices from the market board]) |
| `shop-tools: check shop-data` | Says what needs fixing in `shop-data/` |
| `orders service: save emails to files` | Runs the orders service, which gives `trunk serve` the shop from `shop-data/`, and makes **Send by email** and the contact page work (see below) |
| `tales service` | Runs the tales service, so the Tales pages work in `trunk serve` (see below) |
| `shop-tools: find selected item` | Searches for the item name you've selected |
| `leptosfmt: format view! macros` | Formats Leptos `view!` blocks, then everything else |

Saving a Rust file formats it with rustfmt and shows compiler and clippy
warnings. `leptosfmt` isn't run on save because it removes the braces around
`view!` attribute values; write comparisons there as `n != 0` rather than
`n > 0`. Zed's settings for this project are in
[`.zed/settings.json`][.zed/settings.json], and rustfmt's in
[`rustfmt.toml`][rustfmt.toml].

## The shop in trunk serve

Nothing about the shop is built into the site: the page asks the orders
service for it each time it opens. So run the
`orders service: save emails to files` task next to `trunk serve`, and wait
for it to say "Answering the page with the shop on 127.0.0.1:8081/api/shop".
The first time, it builds the service first, which takes a few minutes.
`trunk serve` passes the page's request on to it (the `[[proxy]]` entries in
[`Trunk.toml`][Trunk.toml]).

- Without it, the page says the shop cannot be loaded.
- It reads `shop-data/`, and its log says how many items are on sale and
  anything in the folder that needs fixing.
- After you edit `stock.toml`, or shop-tools writes an item file, it has the
  change within a minute: reload the page to see it.
- It reads `shop.toml` and `.env` only when it starts, so after changing
  either, stop the task (ctrl-c) and run it again.

## Trying orders by email

**Send by email** goes to the same task, which says "Taking orders on
127.0.0.1:8081/api/order" when it starts. `trunk serve` passes the order
panel's orders on to it, like the page's request for the shop.

It doesn't send anything. It saves each order in `target/emails`, named by its
order number: the email itself (`.eml`), its HTML and its plain text. Open the
`.html` file in a browser to see the email as it would arrive. It needs
`ORDER_EMAIL_FROM` and `ORDER_EMAIL_TO` in `.env`, but no Postmark token (see
[Settings and secrets][orders by email]).

The contact page works the same way once `CONTACT_EMAIL_FROM` and
`CONTACT_EMAIL_TO` are in `.env` too (see
[Settings and secrets][messages from the contact page]): the task then also
says "Taking messages on 127.0.0.1:8081/api/contact", and saves each message
in `target/emails` as `message-` followed by the date, the time and eight
random characters, such as `message-20261124-1152-3fa9c1d2.html`.

- Until `ORDER_EMAIL_FROM` and `ORDER_EMAIL_TO` are set, the order panel says
  sending by email isn't ready.
- After changing the orders service's code, stop the task (ctrl-c) and run it
  again.
- `trunk serve` leaves `target/` alone, so saving an email doesn't reload the
  page.

## Trying the Tales pages

The Tales pages need the tales service. Put Ghost's Content API key in `.env`
as `GHOST_CONTENT_API_KEY` (see [Settings and secrets][tales from eorzea]).
Then run the `tales service` task next to `trunk serve`, and wait for it to
say "Answering the Tales pages on 127.0.0.1:8082". The first time, it builds
the service first, which takes a few minutes. `trunk serve` passes the cards,
tales and pictures the pages ask for on to it (the `[[proxy]]` entries in
[`Trunk.toml`][Trunk.toml]).

It reads the published tales from Ghost through
`https://cms.aetherandallure.com`, so `trunk serve` shows the same tales as
the live site.

- Without it, the Tales pages say the tales cannot be loaded.
- It reads the shop's name and the site's address from `shop-data/shop.toml`
  when it starts.
- `trunk serve` answers the Tales pages themselves, so there they have no
  link-preview tags of their own. Those only come on the server, where nginx
  passes the pages on to the tales service too.
- After changing the tales service's code, stop the task (ctrl-c) and run it
  again.

## Trying the Live page

The Live page needs the tales service too, so run the `tales service` task
next to `trunk serve`, as for the Tales pages. `trunk serve` passes
`/api/live` on to it.

- Without `YOUTUBE_CHANNEL` and `YOUTUBE_API_KEY` in `.env`, the page shows
  sample content, and the task says so when it starts. With both, it shows
  your channel (see [Live][]).
- The service reads `.env` only when it starts, so stop the task and run it
  again after changing either setting.
- If ctrl-c doesn't stop the task, stop the service from another terminal in
  the container with `pkill -x shop-tales`.
- Without the service, the page says the livestreams cannot be loaded.

## What's in the container

Defined by the `dev` stage of the [`Dockerfile`][Dockerfile], on Debian 13
(trixie):

- Rust, at the version set in [`rust-toolchain.toml`][rust-toolchain.toml],
  with rustfmt, clippy, rust-analyzer, rust-src and the
  `wasm32-unknown-unknown` target
- Trunk, wasm-bindgen (matching [`Cargo.lock`][Cargo.lock]), wasm-opt (from
  Binaryen) and dart-sass, so builds never download tools
- leptosfmt, git, a C compiler, curl, nano and sudo (no password)

The versions of Trunk, Binaryen, dart-sass and leptosfmt are set in the
`Dockerfile` (`TRUNK_VERSION`, `BINARYEN_VERSION`, `DART_SASS_VERSION` and
`LEPTOSFMT_VERSION`), and the weekly versions check says when there are newer
ones (see [Keeping up to date][]). [`Trunk.toml`][Trunk.toml] names the same
dart-sass version, so Trunk uses the container's rather than downloading its
own. wasm-bindgen is built from crates.io at whatever version `Cargo.lock` has.

Trunk's, Binaryen's and dart-sass's downloads are checked against their
SHA-256 checksums, and cargo checks every crate it downloads. Both Intel/AMD
(x86_64) and ARM (Apple Silicon) machines are supported.

Build output, downloaded crates and your git settings live in Docker volumes
named `aether-allure-*`, so rebuilding the container is quick and keeps them.
Build output goes to the volume rather than `target/` in this folder; the
finished site still goes to `dist/` here, and the orders service task saves its
emails to `target/emails` here.

## Git

Zed's git panel works inside the container. Set your name and email once from
its terminal (they're kept when the container is rebuilt):

```sh
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Your SSH keys stay on your computer, so if you push over SSH, push from a
terminal on your computer (the folder is the same).

How a change gets from a branch into `main` is on [Making changes][].

## Changing the container

Zed doesn't rebuild automatically. After editing [`.devcontainer/`][.devcontainer/]
or the `Dockerfile`, stop the container and reopen the project in the
container:

```sh
docker ps              # find the container's name
docker kill <name>
```

- **Port 8080 in use:** change `forwardPorts` and `TRUNK_SERVE_PORT` in
  `.devcontainer/devcontainer.json`.
- **New Rust version:** Dependabot's weekly rust-and-images pull request
  changes `channel` in `rust-toolchain.toml` and the Rust image in the
  Dockerfile together (see [Keeping up to date][]). To do it by hand, change
  both, with the new image's digest.
- **Updated wasm-bindgen:** nothing to do. The Dockerfile builds the
  wasm-bindgen tool at whatever version `Cargo.lock` has.
- **New dart-sass:** change `DART_SASS_VERSION` and its two checksums in the
  Dockerfile, and `sass` in `Trunk.toml`, together. The weekly versions check
  gives the lines, and the build stops if the two versions differ.
- **Start fresh:** with the container stopped, `docker volume rm` the
  `aether-allure-*` volumes:

  ```sh
  docker volume ls --filter name=aether-allure-
  docker volume rm <the names it lists>
  ```

[Running it without the container]: https://github.com/jaygtel/ffxivshop/wiki/Running-it-without-the-container
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[Editing the shop]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop
[Adding items]: https://github.com/jaygtel/ffxivshop/wiki/Adding-items
[Making changes]: https://github.com/jaygtel/ffxivshop/wiki/Making-changes
[Keeping up to date]: https://github.com/jaygtel/ffxivshop/wiki/Keeping-up-to-date
[prices from the market board]: https://github.com/jaygtel/ffxivshop/wiki/Adding-items#prices-from-the-market-board
[orders by email]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#orders-by-email
[messages from the contact page]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#messages-from-the-contact-page
[tales from eorzea]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#tales-from-eorzea
[Live]: https://github.com/jaygtel/ffxivshop/wiki/Live

[.devcontainer/]: https://github.com/jaygtel/ffxivshop/tree/main/.devcontainer
[.devcontainer/devcontainer.json]: https://github.com/jaygtel/ffxivshop/blob/main/.devcontainer/devcontainer.json
[.devcontainer/post-create.sh]: https://github.com/jaygtel/ffxivshop/blob/main/.devcontainer/post-create.sh
[.zed/tasks.json]: https://github.com/jaygtel/ffxivshop/blob/main/.zed/tasks.json
[.zed/settings.json]: https://github.com/jaygtel/ffxivshop/blob/main/.zed/settings.json
[rustfmt.toml]: https://github.com/jaygtel/ffxivshop/blob/main/rustfmt.toml
[Trunk.toml]: https://github.com/jaygtel/ffxivshop/blob/main/Trunk.toml
[Dockerfile]: https://github.com/jaygtel/ffxivshop/blob/main/Dockerfile
[rust-toolchain.toml]: https://github.com/jaygtel/ffxivshop/blob/main/rust-toolchain.toml
[Cargo.lock]: https://github.com/jaygtel/ffxivshop/blob/main/Cargo.lock

