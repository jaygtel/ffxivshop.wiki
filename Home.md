The website for **Aether & Allure**, Sigrid Halvorsen's crafting shop in
FINAL FANTASY XIV, at [aetherandallure.com][aetherandallure.com], and for
**Tales From Eorzea**, her journal of her journey through Evercold, with its
livestreams on the Live page. It's written in Rust and compiled to
WebAssembly with [Leptos][Leptos], built with [Trunk][Trunk], and runs in
Docker containers on your own server. The tales are written in
[Ghost][Ghost], which runs beside it, and the livestreams are read from
YouTube. The code is kept on [GitHub][repository].

This wiki explains how to edit the shop, write tales, work on the site and run
it on your server. Every page is also listed in the sidebar.

## The shop

| Page | What it covers |
| --- | --- |
| [Editing the shop][] | Your shop folder: what's on sale, ready times and prices, the shop's settings, copying it to the server, and going live |
| [Adding items][] | Looking items up, building their files, pricing them from the market board and checking the shop folder, with shop-tools |
| [Settings and secrets][] | `.env`: your Discord name and email, whether the shop is open, the settings for orders by email and the contact page, the Postmark token, Ghost's Content API key, and the YouTube channel and key |
| [Item links and icons][] | Eorzea Database links, tooltips, icons and where the item data comes from |
| [Visitor orders][] | How a visitor's order is kept in their browser, how many of an item it can hold, how it's sent by email or copied for Discord, and how the contact page's messages reach you |

## Tales From Eorzea

| Page | What it covers |
| --- | --- |
| [Tales][] | Writing, previewing and publishing a tale in Ghost, spoilers, and link previews |
| [Live][] | The Live page: what it shows from your YouTube channel, going live, the channel and key it needs, and the sample content |

## Working on the site

| Page | What it covers |
| --- | --- |
| [Developing in the dev container][] | Working in Zed, with every tool inside a container |
| [Running it without the container][] | Installing Rust and Trunk on your own computer instead |
| [Making changes][] | Branches, pull requests and merging into `main` |
| [Build check][] | The check GitHub runs on every pull request into `main` |
| [Keeping up to date][] | Dependabot's pull requests, security alerts and the weekly versions check |
| [Your own main branch][] | The git hook that guards `main` on your computer |

## The server

| Page | What it covers |
| --- | --- |
| [Hosting on your server][] | What the server needs, the first deploy, the shop folder and its backups, Traefik, the site, prices, orders and tales containers, and Ghost |
| [Releases][] | Version numbers, making a release, Docker Hub, and what keeps it safe |
| [Updating the site][] | Putting a new release live, opening and closing the shop, going back to an earlier one, and the logs |

## Reference

| Page | What it covers |
| --- | --- |
| [Site design][] | The look, fonts, logo, icons, the welcome overlay and its intro, the homepage, buttons and fields, link preview images, the pages and the navigation |
| [Assets][] | Where the site's files live, and where the build puts them |
| [Project layout][] | What each file and folder in the repository is for |
| [License and credits][] | Which licence covers the code, the art and branding, the tales, the livestreams, the fonts and the game material |

[Editing the shop]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop
[Adding items]: https://github.com/jaygtel/ffxivshop/wiki/Adding-items
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[Item links and icons]: https://github.com/jaygtel/ffxivshop/wiki/Item-links-and-icons
[Visitor orders]: https://github.com/jaygtel/ffxivshop/wiki/Visitor-orders
[Tales]: https://github.com/jaygtel/ffxivshop/wiki/Tales
[Live]: https://github.com/jaygtel/ffxivshop/wiki/Live
[Developing in the dev container]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container
[Running it without the container]: https://github.com/jaygtel/ffxivshop/wiki/Running-it-without-the-container
[Making changes]: https://github.com/jaygtel/ffxivshop/wiki/Making-changes
[Build check]: https://github.com/jaygtel/ffxivshop/wiki/Build-check
[Keeping up to date]: https://github.com/jaygtel/ffxivshop/wiki/Keeping-up-to-date
[Your own main branch]: https://github.com/jaygtel/ffxivshop/wiki/Your-own-main-branch
[Hosting on your server]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server
[Releases]: https://github.com/jaygtel/ffxivshop/wiki/Releases
[Updating the site]: https://github.com/jaygtel/ffxivshop/wiki/Updating-the-site
[Site design]: https://github.com/jaygtel/ffxivshop/wiki/Site-design
[Assets]: https://github.com/jaygtel/ffxivshop/wiki/Assets
[Project layout]: https://github.com/jaygtel/ffxivshop/wiki/Project-layout
[License and credits]: https://github.com/jaygtel/ffxivshop/wiki/License-and-credits

[repository]: https://github.com/jaygtel/ffxivshop

[aetherandallure.com]: https://aetherandallure.com
[Leptos]: https://leptos.dev
[Trunk]: https://trunkrs.dev
[Ghost]: https://ghost.org
