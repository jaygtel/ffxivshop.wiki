The project holds material under different terms. The code is © 2026 Jason
Telford, released under the [BSD 3-Clause License][LICENSE]. The logos,
artwork and branding are © 2026 Jason Telford too, but they are **not** under
that licence: all rights reserved. So are the tales on Tales From Eorzea, and
the livestreams on its Live page. The fonts, Discord's, X's and YouTube's
marks and the
FINAL FANTASY XIV material belong to others and keep their own terms, and the
Live page's player is YouTube's.

| Material | Terms |
| --- | --- |
| Rust application code | BSD 3-Clause License |
| JavaScript and development tools | BSD 3-Clause License |
| CSS implementation | BSD 3-Clause License |
| Original logos and artwork | All rights reserved |
| Original branding and visual identity | All rights reserved |
| Third-party fonts | Their own SIL Open Font License 1.1 |
| Third-party marks: Discord, X and YouTube | Their owners' trademarks |
| Third-party game data and assets | Their respective terms |

[`docs/NOTICE.md`][docs/NOTICE.md] in the repository lists what falls under each.

## The code

Everything in the repository is under the BSD 3-Clause License, apart from the
material in the sections below. That covers:

- the Rust application code: [`src/`][src/], the code the site and its
  services share in [`core/`][core/], the orders service in
  [`orders/`][orders/], the tales service in [`tales/`][tales/] and the Cargo
  files;
- the JavaScript and development tools:
  [`assets/js/intro.js`][assets/js/intro.js], shop-tools in [`tools/`][tools/],
  the [`Dockerfile`][Dockerfile], [`compose.yaml`][compose.yaml],
  [`deploy/`][deploy/], the build check, the git hook, and the dev container
  and editor settings;
- the CSS implementation, written in Sass: [`assets/scss/`][assets/scss/].

## Logos, artwork and branding

All rights reserved: no one may copy, change or reuse these without Jason
Telford's written permission.

- the crystal emblem and favicon: [`logo.svg`][assets/img/logo.svg],
  [`favicon.svg`][assets/img/favicon.svg],
  [`favicon.ico`][assets/img/favicon.ico] and
  [`apple-touch-icon.png`][assets/img/apple-touch-icon.png] in
  [`assets/img/`][assets/img/];
- the hero picture, [`hero.svg`][assets/img/hero.svg], and the link preview
  image, [`og-card.png`][assets/img/og-card.png], which is also the
  [README][docs/README.md]'s banner;
- the Tales card, [`tales-card.png`][assets/img/tales-card.png], the link
  preview image for Tales From Eorzea;
- the emblem, corner pieces and divider drawn inline in
  [`src/components/hero.rs`][src/components/hero.rs], and the windows' corner
  pieces in [`_window.scss`][assets/scss/components/_window.scss];
- the emails' pictures in [`assets/img/email/`][assets/img/email/], used in
  the order receipt and the contact page's messages: the emblem, the divider,
  the diamond and the frame's corner pieces, drawn from the pieces above;
- Sigrid's picture on the homepage, [`sigrid.webp`][assets/img/sigrid.webp],
  as Aether & Allure's picture of her. It's made from a screenshot of the
  game, which is Square Enix's (see [below][final fantasy xiv]);
- the screenshots of the site in [`docs/images/`][docs/images/], which show its
  design, such as the footer in [`docs/images/footer/`][docs/images/footer/].
  The picture of the newest tale in them is a screenshot of the game, which is
  Square Enix's (see [below][final fantasy xiv]);
- the Aether & Allure name, and the brand and visual identity made from it and
  the pieces above.

The code that draws or loads them is still under the BSD licence. If you reuse
it, put your own name, logo and artwork in their place, and don't present your
site as Aether & Allure. What each picture is for is on [Site design][].

The lettering in `hero.svg`, `og-card.png`, `tales-card.png` and the intro is
drawn from Cinzel and Cormorant Garamond. The fonts' licence covers the fonts,
not the artwork drawn with them.

## The tales

© Jason Telford. All rights reserved. The tales on Tales From Eorzea, and
Sigrid Halvorsen's profile shown with them, are written and kept in Ghost, not
in the repository (see [Tales][]). The BSD 3-Clause License doesn't cover them,
and no one may copy, change or reuse them without Jason Telford's written
permission. Screenshots of the game in them are Square Enix's (see
[below][final fantasy xiv]).

The same goes for Sigrid's introduction on the homepage, which is written in
her voice as the tales are. Its words are in the repository, in
[`src/pages/home.rs`][src/pages/home.rs]. If you reuse that file, write your
own in their place.

The tales service in [`tales/`][tales/] only reads the published tales from
Ghost and passes them on. Its code stays under the BSD licence.

## The livestreams

© Jason Telford. All rights reserved. The livestreams, videos and Shorts on
the Live page, Tales From Eorzea: Live, with their titles and pictures, are
kept on the shop's YouTube channel, not in the repository (see [Live][]). The
BSD 3-Clause License doesn't cover them, and no one may copy, change or reuse
them without Jason Telford's written permission. The game shown in them is
Square Enix's (see [below][final fantasy xiv]).

The page only shows the channel's own videos: a playlist with anyone else's
video in it is left out, so the site never plays other people's work.

The tales service only reads what the channel shows publicly, through
YouTube's Data API, and passes it on. The Live page plays each video in
YouTube's own player, which a visitor's browser loads from YouTube when they
press play, and shows each video's picture from YouTube's servers. The player
and YouTube's services are YouTube's, under
[YouTube's own terms][YouTube terms]. YouTube is a trademark of Google LLC.
The site names YouTube only to say where its videos are kept and to link to
them, shows none of YouTube's marks, and isn't affiliated with or endorsed by
YouTube or Google.

The code that reads the channel and shows the page stays under the BSD
licence. So does the sample content the service sends until a channel is set,
which is made up.

## Fonts

Cinzel, Cormorant Garamond and Alegreya Sans, under their own SIL Open Font
License 1.1 rather than the BSD licence (see [`assets/fonts`][assets/fonts/]):

| Font | Copyright | Licence |
| --- | --- | --- |
| Cinzel | 2020 The Cinzel Project Authors | [`OFL-Cinzel.txt`][OFL-Cinzel.txt] |
| Cormorant Garamond | 2015 the Cormorant Project Authors | [`OFL-Cormorant-Garamond.txt`][OFL-Cormorant-Garamond.txt] |
| Alegreya Sans | 2013 The Alegreya Sans Project Authors | [`OFL-Alegreya-Sans.txt`][OFL-Alegreya-Sans.txt] |

Where each font is used is on [Site design][the look].

## Discord's, X's and YouTube's marks

The footer links to the shop's profiles on Discord and X with each site's
mark, and the homepage links to Sigrid's X profile and the YouTube channel
with theirs. The marks are drawn inline in
[`src/components/glyphs.rs`][src/components/glyphs.rs] (`DiscordIcon`, `XIcon`
and `YouTubeIcon`). The drawings come from [Simple Icons][], which releases
them to the public domain under [CC0 1.0][]. The marks themselves are
trademarks of their owners: Discord's of Discord Inc., X's of X Corp., and
YouTube's of Google LLC. Neither the BSD licence nor Jason Telford's copyright
covers them. The site shows them only to link to the shop's own profiles and
channel, and the shop is not affiliated with or endorsed by any of these
companies. The footer screenshots in
[`docs/images/footer/`][docs/images/footer/] show both marks too, and the same
terms apply to them there.

The other icons, a profile card for the link to the Lodestone, an envelope
for the email and the arrow on the footer's Subscribe button, are drawn for
the shop in the same file. Like
the shop's other small icons, they're under the BSD licence.

## FINAL FANTASY XIV

FINAL FANTASY XIV © SQUARE ENIX CO., LTD. All Rights Reserved. FINAL FANTASY is
a registered trademark of Square Enix Holdings Co., Ltd. This is an unofficial
fan site and isn't affiliated with or endorsed by Square Enix.

The game's material belongs to Square Enix. Neither the BSD licence nor Jason
Telford's copyright covers:

- the item names, and the in-game IDs, Eorzea Database IDs, icon numbers,
  item levels, jobs, stack sizes and recipe yields that shop-tools writes
  into the shop folder's item files (`shop-data/stock/`, which isn't kept in
  the repository);
- the names of the crafting and gathering jobs, and other game terms;
- the item icons, which visitors' browsers load from [XIVAPI][XIVAPI] (they
  aren't kept in the repository);
- screenshots of the game in the tales, which the tales service passes on from
  Ghost (they aren't kept in the repository either);
- the game as it's shown in the livestreams, videos and Shorts on the Live
  page, which are kept on YouTube;
- the screenshot of the game shown as the newest tale's picture in the footer
  screenshots in [`docs/images/footer/`][docs/images/footer/];
- the [Eorzea Database][Eorzea Database] that item names link to, and its
  tooltips, which load from Square Enix's own servers.

The site uses it under Square Enix's FINAL FANTASY XIV Materials Usage Policy,
which Square Enix publishes for each region where accounts are registered,
such as [Europe][policy Europe] and [North America][policy North America].
How the links, tooltips and icons work is on [Item links and icons][].

## Data shop-tools downloads

shop-tools downloads its item data and recipes while it runs and keeps them in
Cargo's target folder, not in the repository (see [Adding items][]):

| Source | Terms |
| --- | --- |
| [FFXIV Teamcraft][FFXIV Teamcraft]'s game-data files | The project is under the MIT License; the game data in it is Square Enix's |
| [Asvel's Eorzea Database ID list][Asvel] | Public domain, apart from the FINAL FANTASY XIV content, which is Square Enix's |

shop-tools' `prices` command also reads current market board prices from
[Universalis][Universalis] each time it runs, and keeps none of them. Players
upload those prices from the game. Universalis's own software is under the MIT
License, and it states no terms for its price data. The gil prices the command
writes, into the shop folder's item files, are worked out from them and from
the recipes in FFXIV Teamcraft's game data.

The sample shop in [`core/tests/sample-shop/`][core/tests/sample-shop/],
which the tests read, is made up: its items aren't in the game, and its
prices are invented. It is under the BSD licence, like the code it tests.

## Other software

The Rust crates in [`Cargo.lock`][Cargo.lock], and the tools that build and
serve the site (such as Trunk, wasm-bindgen, Binaryen, Dart Sass, nginx and
Debian, set in the `Dockerfile`), keep their own licences. So do Ghost, where
the tales are written, and the MySQL database it keeps them in, both set in
[`deploy/ghost/compose.yaml`][deploy/ghost/compose.yaml].

[Site design]: https://github.com/jaygtel/ffxivshop/wiki/Site-design
[the look]: https://github.com/jaygtel/ffxivshop/wiki/Site-design#the-look
[Item links and icons]: https://github.com/jaygtel/ffxivshop/wiki/Item-links-and-icons
[Adding items]: https://github.com/jaygtel/ffxivshop/wiki/Adding-items
[Tales]: https://github.com/jaygtel/ffxivshop/wiki/Tales
[Live]: https://github.com/jaygtel/ffxivshop/wiki/Live
[final fantasy xiv]: https://github.com/jaygtel/ffxivshop/wiki/License-and-credits#final-fantasy-xiv

[LICENSE]: https://github.com/jaygtel/ffxivshop/blob/main/LICENSE
[docs/NOTICE.md]: https://github.com/jaygtel/ffxivshop/blob/main/docs/NOTICE.md
[docs/README.md]: https://github.com/jaygtel/ffxivshop/blob/main/docs/README.md
[docs/images/]: https://github.com/jaygtel/ffxivshop/tree/main/docs/images
[docs/images/footer/]: https://github.com/jaygtel/ffxivshop/tree/main/docs/images/footer
[src/]: https://github.com/jaygtel/ffxivshop/tree/main/src
[core/]: https://github.com/jaygtel/ffxivshop/tree/main/core
[assets/js/intro.js]: https://github.com/jaygtel/ffxivshop/blob/main/assets/js/intro.js
[tools/]: https://github.com/jaygtel/ffxivshop/tree/main/tools
[orders/]: https://github.com/jaygtel/ffxivshop/tree/main/orders
[tales/]: https://github.com/jaygtel/ffxivshop/tree/main/tales
[Dockerfile]: https://github.com/jaygtel/ffxivshop/blob/main/Dockerfile
[compose.yaml]: https://github.com/jaygtel/ffxivshop/blob/main/compose.yaml
[deploy/]: https://github.com/jaygtel/ffxivshop/tree/main/deploy
[deploy/ghost/compose.yaml]: https://github.com/jaygtel/ffxivshop/blob/main/deploy/ghost/compose.yaml
[assets/scss/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/scss
[assets/scss/components/_window.scss]: https://github.com/jaygtel/ffxivshop/blob/main/assets/scss/components/_window.scss
[assets/img/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/img
[assets/img/email/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/img/email
[assets/img/logo.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/logo.svg
[assets/img/favicon.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/favicon.svg
[assets/img/favicon.ico]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/favicon.ico
[assets/img/apple-touch-icon.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/apple-touch-icon.png
[assets/img/hero.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/hero.svg
[assets/img/sigrid.webp]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/sigrid.webp
[src/pages/home.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/pages/home.rs
[assets/img/og-card.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/og-card.png
[assets/img/tales-card.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/tales-card.png
[src/components/hero.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/components/hero.rs
[src/components/glyphs.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/components/glyphs.rs
[assets/fonts/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/fonts
[OFL-Cinzel.txt]: https://github.com/jaygtel/ffxivshop/blob/main/assets/fonts/OFL-Cinzel.txt
[OFL-Cormorant-Garamond.txt]: https://github.com/jaygtel/ffxivshop/blob/main/assets/fonts/OFL-Cormorant-Garamond.txt
[OFL-Alegreya-Sans.txt]: https://github.com/jaygtel/ffxivshop/blob/main/assets/fonts/OFL-Alegreya-Sans.txt
[core/tests/sample-shop/]: https://github.com/jaygtel/ffxivshop/tree/main/core/tests/sample-shop
[Cargo.lock]: https://github.com/jaygtel/ffxivshop/blob/main/Cargo.lock

[XIVAPI]: https://v2.xivapi.com
[Eorzea Database]: https://eu.finalfantasyxiv.com/lodestone/playguide/db/
[policy Europe]: https://support.eu.square-enix.com/rule.php?id=5383&la=2&tag=authc
[policy North America]: https://support.na.square-enix.com/rule.php?id=5382&la=1&tag=authc
[FFXIV Teamcraft]: https://github.com/ffxiv-teamcraft/ffxiv-teamcraft
[Asvel]: https://github.com/Asvel/ffxiv-lodestone-item-id
[Universalis]: https://universalis.app
[Simple Icons]: https://simpleicons.org
[YouTube terms]: https://www.youtube.com/t/terms
[CC0 1.0]: https://creativecommons.org/publicdomain/zero/1.0/
