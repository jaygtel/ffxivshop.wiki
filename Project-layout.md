What each file and folder in the [repository][repository] is for, and where
to read more about it.

| Path | What it's for | More |
| --- | --- | --- |
| [`shop.toml`][shop.toml] | the shop's details: edit this | [Editing the shop][] |
| [`Dockerfile`][Dockerfile] | the dev container and the server's four images (eleven stages), from base images pinned by digest | [Developing in the dev container][], [Hosting on your server][] |
| [`compose.yaml`][compose.yaml] | runs the site, the prices service, the orders service and the tales service on your server, from their images on Docker Hub; each release has a copy with its images pinned | [Hosting on your server][], [Updating the site][] |
| [`deploy/details.sh`][deploy/details.sh] | writes your Discord name and email, and whether the shop is open, from `.env` into `/details.json` each time the site's container starts | [The container][the container] |
| [`deploy/nginx.conf`][deploy/nginx.conf] | the web server's settings, inside the site's container | [The container][the container] |
| [`deploy/traefik/`][deploy/traefik/] | the Traefik routes for aetherandallure.com, and for Ghost at cms.aetherandallure.com | [The Traefik config][the traefik config], [Ghost][ghost] |
| [`deploy/ghost/`][deploy/ghost/] | Ghost and its MySQL database, where you write Tales From Eorzea: their own Compose file and `.env` template, apart from the shop's releases | [Ghost][ghost] |
| [`.env.example`][.env.example] | template for `.env` (your Discord name and email, the settings for orders and contact messages, the Postmark token and Ghost's Content API key) | [Settings and secrets][] |
| [`.gitignore`][.gitignore] | keeps `.env`, build output and a few other local files out of git | [Settings and secrets][] |
| [`.dockerignore`][.dockerignore] | keeps `.env`, the screenshots in `docs/images/` and other files out of Docker builds | [Settings and secrets][] |
| [`.devcontainer/`][.devcontainer/] | dev container settings and setup script | [Developing in the dev container][] |
| [`.zed/`][.zed/] | Zed project settings and tasks | [Day to day][day to day] |
| [`.github/workflows/`][.github/workflows/] | the build check GitHub runs on pull requests into `main`, the Release workflow, and the weekly versions check | [Build check][], [Releases][], [Keeping up to date][] |
| [`.github/scripts/`][.github/scripts/] | the versions check, and the Release workflow's check of the version and its copy of `compose.yaml` with the images pinned | [Keeping up to date][], [Releases][] |
| [`.github/dependabot.yml`][.github/dependabot.yml] | Dependabot's weekly updates to the crates, Rust, base images, actions, and Ghost's images | [Keeping up to date][] |
| [`.github/release.yml`][.github/release.yml] | how a release's notes are sorted | [Releases][] |
| [`.githooks/`][.githooks/] | the git hook that guards your own `main` branch | [Your own main branch][] |
| [`rust-toolchain.toml`][rust-toolchain.toml] | the Rust version and components | [What's in the container][whats in the container] |
| [`rustfmt.toml`][rustfmt.toml] | how rustfmt formats the code | [Day to day][day to day] |
| [`Cargo.toml`][Cargo.toml], [`Cargo.lock`][Cargo.lock] | the Rust packages (the site, shop-core, shop-tools, the orders service and the tales service), the version of each release, and the exact crate versions | [Releases][] |
| [`index.html`][index.html], [`Trunk.toml`][Trunk.toml] | page shell, and Trunk's build and `trunk serve` settings, with the dart-sass version | [Assets][], [Trying orders by email][trying orders by email], [Trying the Tales pages][trying the tales pages] |
| [`build.rs`][build.rs] | checks `shop.toml` at build time | [Editing the shop][] |
| [`src/main.rs`][src/main.rs] | starts the site | |
| [`src/app.rs`][src/app.rs] | puts the site together: the sky, the navigation bar and the page for the address | [Pages and navigation][pages and navigation] |
| [`src/details.rs`][src/details.rs] | reads your Discord name and email, and whether the shop is open (`details.json`), when the site opens | [Settings and secrets][] |
| [`src/order.rs`][src/order.rs] | the visitor's order, and the message they copy | [Visitor orders][] |
| [`src/browser.rs`][src/browser.rs] | small wrappers around the browser features the site uses, sending orders and messages and reading the tales included | |
| [`src/pages/`][src/pages/] | the pages: the homepage, the shop, the Tales pages and the contact page | [Pages and navigation][pages and navigation] |
| [`src/components/`][src/components/] | the parts of the pages, the navigation bar included | [Site design][] |
| [`assets/`][assets/] | the styles (in Sass), fonts, images (the emails' too) and the intro, by type | [Assets][] |
| [`core/`][core/] | shop-core: the code the site, `build.rs`, the orders service and the tales service share, so they read, price and check things the same way | |
| [`core/src/model.rs`][core/src/model.rs] | reads and checks `shop.toml` | [Editing the shop][] |
| [`core/src/prices.rs`][core/src/prices.rs] | reads this week's market prices (`prices.json`), for the site when it opens and for the orders service | [Prices from the market board][prices from the market board] |
| [`core/src/vars.rs`][core/src/vars.rs] | fills in `shop.toml`'s `${SHOP_…}` values | [Settings and secrets][] |
| [`core/src/basket.rs`][core/src/basket.rs] | the order's sums and checks, for the order panel and the orders service | [Visitor orders][] |
| [`core/src/message.rs`][core/src/message.rs] | a message from the contact page and its checks, for the page and the orders service | [Messages from the contact page][messages from the contact page] |
| [`core/src/tales.rs`][core/src/tales.rs] | a tale and its card, and the Tales pages' addresses and titles, for the pages and the tales service | [Tales][] |
| [`tools/`][tools/] | shop-tools: looks items up, and works out prices from the market board | [Adding items][] |
| [`orders/`][orders/] | the orders service, which emails the orders sent with **Send by email** and the contact page's messages | [The orders service][the orders service] |
| [`tales/`][tales/] | the tales service, which reads Tales From Eorzea from Ghost for the Tales pages | [The tales service][the tales service] |
| [`LICENSE`][LICENSE] | the BSD 3-Clause License, which covers the code | [License and credits][] |
| [`docs/`][docs/] | the [README][docs/README.md], and [`NOTICE.md`][docs/NOTICE.md], which lists what falls under each licence: the code, the artwork and branding, the tales, the fonts, Discord's and X's marks, and the game material; and screenshots of the site for the wiki in [`docs/images/`][docs/images/], such as the footer's in [`docs/images/footer/`][docs/images/footer/] | [License and credits][], [Documents][documents] |

[Editing the shop]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop
[Adding items]: https://github.com/jaygtel/ffxivshop/wiki/Adding-items
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[Visitor orders]: https://github.com/jaygtel/ffxivshop/wiki/Visitor-orders
[messages from the contact page]: https://github.com/jaygtel/ffxivshop/wiki/Visitor-orders#messages-from-the-contact-page
[Developing in the dev container]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container
[day to day]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#day-to-day
[whats in the container]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#whats-in-the-container
[Build check]: https://github.com/jaygtel/ffxivshop/wiki/Build-check
[Releases]: https://github.com/jaygtel/ffxivshop/wiki/Releases
[Keeping up to date]: https://github.com/jaygtel/ffxivshop/wiki/Keeping-up-to-date
[Updating the site]: https://github.com/jaygtel/ffxivshop/wiki/Updating-the-site
[Your own main branch]: https://github.com/jaygtel/ffxivshop/wiki/Your-own-main-branch
[Hosting on your server]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server
[the traefik config]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-traefik-config
[the container]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-container
[the orders service]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-orders-service
[the tales service]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-tales-service
[ghost]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#ghost
[prices from the market board]: https://github.com/jaygtel/ffxivshop/wiki/Adding-items#prices-from-the-market-board
[trying orders by email]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#trying-orders-by-email
[trying the tales pages]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#trying-the-tales-pages
[Tales]: https://github.com/jaygtel/ffxivshop/wiki/Tales
[Site design]: https://github.com/jaygtel/ffxivshop/wiki/Site-design
[Assets]: https://github.com/jaygtel/ffxivshop/wiki/Assets
[License and credits]: https://github.com/jaygtel/ffxivshop/wiki/License-and-credits
[documents]: https://github.com/jaygtel/ffxivshop/wiki/Making-changes#documents

[repository]: https://github.com/jaygtel/ffxivshop
[shop.toml]: https://github.com/jaygtel/ffxivshop/blob/main/shop.toml
[Dockerfile]: https://github.com/jaygtel/ffxivshop/blob/main/Dockerfile
[compose.yaml]: https://github.com/jaygtel/ffxivshop/blob/main/compose.yaml
[deploy/nginx.conf]: https://github.com/jaygtel/ffxivshop/blob/main/deploy/nginx.conf
[deploy/traefik/]: https://github.com/jaygtel/ffxivshop/tree/main/deploy/traefik
[deploy/ghost/]: https://github.com/jaygtel/ffxivshop/tree/main/deploy/ghost
[deploy/details.sh]: https://github.com/jaygtel/ffxivshop/blob/main/deploy/details.sh
[.env.example]: https://github.com/jaygtel/ffxivshop/blob/main/.env.example
[.gitignore]: https://github.com/jaygtel/ffxivshop/blob/main/.gitignore
[.dockerignore]: https://github.com/jaygtel/ffxivshop/blob/main/.dockerignore
[.devcontainer/]: https://github.com/jaygtel/ffxivshop/tree/main/.devcontainer
[.zed/]: https://github.com/jaygtel/ffxivshop/tree/main/.zed
[.github/workflows/]: https://github.com/jaygtel/ffxivshop/tree/main/.github/workflows
[.github/scripts/]: https://github.com/jaygtel/ffxivshop/tree/main/.github/scripts
[.github/dependabot.yml]: https://github.com/jaygtel/ffxivshop/blob/main/.github/dependabot.yml
[.github/release.yml]: https://github.com/jaygtel/ffxivshop/blob/main/.github/release.yml
[.githooks/]: https://github.com/jaygtel/ffxivshop/tree/main/.githooks
[rust-toolchain.toml]: https://github.com/jaygtel/ffxivshop/blob/main/rust-toolchain.toml
[rustfmt.toml]: https://github.com/jaygtel/ffxivshop/blob/main/rustfmt.toml
[Cargo.toml]: https://github.com/jaygtel/ffxivshop/blob/main/Cargo.toml
[Cargo.lock]: https://github.com/jaygtel/ffxivshop/blob/main/Cargo.lock
[index.html]: https://github.com/jaygtel/ffxivshop/blob/main/index.html
[Trunk.toml]: https://github.com/jaygtel/ffxivshop/blob/main/Trunk.toml
[build.rs]: https://github.com/jaygtel/ffxivshop/blob/main/build.rs
[src/main.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/main.rs
[src/app.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/app.rs
[src/details.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/details.rs
[src/order.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/order.rs
[src/browser.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/browser.rs
[src/pages/]: https://github.com/jaygtel/ffxivshop/tree/main/src/pages
[src/components/]: https://github.com/jaygtel/ffxivshop/tree/main/src/components
[pages and navigation]: https://github.com/jaygtel/ffxivshop/wiki/Site-design#pages-and-navigation
[assets/]: https://github.com/jaygtel/ffxivshop/tree/main/assets
[core/]: https://github.com/jaygtel/ffxivshop/tree/main/core
[core/src/model.rs]: https://github.com/jaygtel/ffxivshop/blob/main/core/src/model.rs
[core/src/prices.rs]: https://github.com/jaygtel/ffxivshop/blob/main/core/src/prices.rs
[core/src/vars.rs]: https://github.com/jaygtel/ffxivshop/blob/main/core/src/vars.rs
[core/src/basket.rs]: https://github.com/jaygtel/ffxivshop/blob/main/core/src/basket.rs
[core/src/message.rs]: https://github.com/jaygtel/ffxivshop/blob/main/core/src/message.rs
[core/src/tales.rs]: https://github.com/jaygtel/ffxivshop/blob/main/core/src/tales.rs
[tools/]: https://github.com/jaygtel/ffxivshop/tree/main/tools
[orders/]: https://github.com/jaygtel/ffxivshop/tree/main/orders
[tales/]: https://github.com/jaygtel/ffxivshop/tree/main/tales
[LICENSE]: https://github.com/jaygtel/ffxivshop/blob/main/LICENSE
[docs/]: https://github.com/jaygtel/ffxivshop/tree/main/docs
[docs/README.md]: https://github.com/jaygtel/ffxivshop/blob/main/docs/README.md
[docs/NOTICE.md]: https://github.com/jaygtel/ffxivshop/blob/main/docs/NOTICE.md
[docs/images/]: https://github.com/jaygtel/ffxivshop/tree/main/docs/images
[docs/images/footer/]: https://github.com/jaygtel/ffxivshop/tree/main/docs/images/footer
