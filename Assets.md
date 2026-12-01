Everything the site loads lives in [`assets/`][assets/], sorted by type, and
the built site keeps the same layout. Trunk does the copying, as listed in
[`index.html`][index.html]:

| Folder | What's in it |
| --- | --- |
| [`assets/css/`][assets/css/] | [`main.css`][assets/css/main.css], the stylesheet |
| [`assets/fonts/`][assets/fonts/] | the fonts, with their licences |
| [`assets/img/`][assets/img/] | [`favicon.svg`][assets/img/favicon.svg], [`favicon.ico`][assets/img/favicon.ico], [`apple-touch-icon.png`][assets/img/apple-touch-icon.png], [`og-card.png`][assets/img/og-card.png], [`tales-card.png`][assets/img/tales-card.png], [`logo.svg`][assets/img/logo.svg], [`hero.svg`][assets/img/hero.svg] |
| [`assets/img/email/`][assets/img/email/] | the emails' pictures, for the order receipt and the contact page's messages: the emblem, the divider, the diamond and the frame's corners, as PNG because email programs don't show SVG |
| [`assets/js/`][assets/js/] | [`intro.js`][assets/js/intro.js] |

What each picture is for is on [Site design][]. The pictures are Aether &
Allure's artwork, all rights reserved, and the fonts keep their own licence:
neither is under the BSD licence that covers the code (see
[License and credits][]).

The tales' own pictures aren't kept here. They stay in Ghost, and the Tales
pages show them from `/tales/images/…`, through the tales service (see
[Tales][]).

The emails (see [Visitor orders][]) load their pictures and fonts from
the live site, at `/assets/img/email/…` and `/assets/fonts/…`, so keep them at
those addresses: emails that have already been sent still point there. nginx
lets other sites load the fonts for this.

## The built site

The shop's own script and WebAssembly are built into `assets/js` as well, and
the stylesheet into `assets/css`, with a fingerprint in their names so browsers
can keep them for a year. Two files go at the top level of the built site
instead: `favicon.ico` and `apple-touch-icon.png`, because browsers, Google and
iPhones ask for `/favicon.ico` and `/apple-touch-icon.png` by name. So the site
serves `index.html` and those two at the top, and everything else under
`/assets/`, such as `/assets/img/og-card.png` and `/assets/img/hero.svg`.
Every file is linked from the top of the site, so a tale's page, two levels
down at `/tales/<slug>`, loads them as well:

```text
index.html
favicon.ico
apple-touch-icon.png
assets/
  css/    the stylesheet, with a fingerprint in its name
  fonts/  the fonts, with their licences
  img/    favicon.svg, og-card.png, tales-card.png, logo.svg, hero.svg, and email/ with the emails' pictures
  js/     intro.js, and the shop's script and WebAssembly, with fingerprints in their names
```

`trunk build --release` puts the built site in `dist/` (see
[Developing in the dev container][day to day]). For each release, GitHub
builds it with the [`Dockerfile`][Dockerfile], and on the server nginx serves
it (see [Hosting on your server][the container]).

[Site design]: https://github.com/jaygtel/ffxivshop/wiki/Site-design
[License and credits]: https://github.com/jaygtel/ffxivshop/wiki/License-and-credits
[Visitor orders]: https://github.com/jaygtel/ffxivshop/wiki/Visitor-orders
[Tales]: https://github.com/jaygtel/ffxivshop/wiki/Tales
[day to day]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#day-to-day
[the container]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-container

[assets/]: https://github.com/jaygtel/ffxivshop/tree/main/assets
[assets/css/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/css
[assets/fonts/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/fonts
[assets/img/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/img
[assets/js/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/js
[assets/img/email/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/img/email
[assets/css/main.css]: https://github.com/jaygtel/ffxivshop/blob/main/assets/css/main.css
[assets/img/favicon.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/favicon.svg
[assets/img/favicon.ico]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/favicon.ico
[assets/img/apple-touch-icon.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/apple-touch-icon.png
[assets/img/og-card.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/og-card.png
[assets/img/tales-card.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/tales-card.png
[assets/img/logo.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/logo.svg
[assets/img/hero.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/hero.svg
[assets/js/intro.js]: https://github.com/jaygtel/ffxivshop/blob/main/assets/js/intro.js
[index.html]: https://github.com/jaygtel/ffxivshop/blob/main/index.html
[Dockerfile]: https://github.com/jaygtel/ffxivshop/blob/main/Dockerfile
