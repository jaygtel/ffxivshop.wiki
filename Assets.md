Everything the site loads lives in [`assets/`][assets/], sorted by type, and
the built site keeps the same layout. Trunk does the copying, as listed in
[`index.html`][index.html]:

| Folder | What's in it |
| --- | --- |
| [`assets/css/`][assets/css/] | [`main.css`][assets/css/main.css], the stylesheet |
| [`assets/fonts/`][assets/fonts/] | the fonts, with their licences |
| [`assets/img/`][assets/img/] | [`favicon.svg`][assets/img/favicon.svg], [`favicon.ico`][assets/img/favicon.ico], [`apple-touch-icon.png`][assets/img/apple-touch-icon.png], [`og-card.png`][assets/img/og-card.png], [`logo.svg`][assets/img/logo.svg], [`hero.svg`][assets/img/hero.svg] |
| [`assets/js/`][assets/js/] | [`intro.js`][assets/js/intro.js] |

What each picture is for is on [Site design][]. The pictures are Aether &
Allure's artwork, all rights reserved, and the fonts keep their own licence:
neither is under the BSD licence that covers the code (see
[License and credits][]).

## The built site

The shop's own script and WebAssembly are built into `assets/js` as well, and
the stylesheet into `assets/css`, with a fingerprint in their names so browsers
can keep them for a year. Two files go at the top level of the built site
instead: `favicon.ico` and `apple-touch-icon.png`, because browsers, Google and
iPhones ask for `/favicon.ico` and `/apple-touch-icon.png` by name. So the site
serves `index.html` and those two at the top, and everything else under
`/assets/`, such as `/assets/img/og-card.png` and `/assets/img/hero.svg`:

```text
index.html
favicon.ico
apple-touch-icon.png
assets/
  css/    the stylesheet, with a fingerprint in its name
  fonts/  the fonts, with their licences
  img/    favicon.svg, og-card.png, logo.svg, hero.svg
  js/     intro.js, and the shop's script and WebAssembly, with fingerprints in their names
```

`trunk build --release` puts the built site in `dist/` (see
[Developing in the dev container][day to day]). On the server, the
[`Dockerfile`][Dockerfile] builds it and nginx serves it (see
[Hosting on your server][the container]).

[Site design]: https://github.com/jaygtel/ffxivshop/wiki/Site-design
[License and credits]: https://github.com/jaygtel/ffxivshop/wiki/License-and-credits
[day to day]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#day-to-day
[the container]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-container

[assets/]: https://github.com/jaygtel/ffxivshop/tree/main/assets
[assets/css/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/css
[assets/fonts/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/fonts
[assets/img/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/img
[assets/js/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/js
[assets/css/main.css]: https://github.com/jaygtel/ffxivshop/blob/main/assets/css/main.css
[assets/img/favicon.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/favicon.svg
[assets/img/favicon.ico]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/favicon.ico
[assets/img/apple-touch-icon.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/apple-touch-icon.png
[assets/img/og-card.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/og-card.png
[assets/img/logo.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/logo.svg
[assets/img/hero.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/hero.svg
[assets/js/intro.js]: https://github.com/jaygtel/ffxivshop/blob/main/assets/js/intro.js
[index.html]: https://github.com/jaygtel/ffxivshop/blob/main/index.html
[Dockerfile]: https://github.com/jaygtel/ffxivshop/blob/main/Dockerfile
