Everything the site loads lives in [`assets/`][assets/], sorted by type, and
the built site keeps the same layout, apart from the styles. Trunk does the
copying, and compiles the styles, as listed in [`index.html`][index.html]:

| Folder | What's in it |
| --- | --- |
| [`assets/fonts/`][assets/fonts/] | the fonts, with their licences |
| [`assets/img/`][assets/img/] | [`favicon.svg`][assets/img/favicon.svg], [`favicon.ico`][assets/img/favicon.ico], [`apple-touch-icon.png`][assets/img/apple-touch-icon.png], [`og-card.png`][assets/img/og-card.png], [`tales-card.png`][assets/img/tales-card.png], [`logo.svg`][assets/img/logo.svg], [`hero.svg`][assets/img/hero.svg], [`sigrid.webp`][assets/img/sigrid.webp] |
| [`assets/img/email/`][assets/img/email/] | the emails' pictures, for the order receipt and the contact page's messages: the emblem, the divider, the diamond and the frame's corners, as PNG because email programs don't show SVG |
| [`assets/js/`][assets/js/] | [`intro.js`][assets/js/intro.js] |
| [`assets/scss/`][assets/scss/] | the styles, written in Sass, which Trunk compiles into the stylesheet (see [The styles][the styles]) |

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

## The styles

The styles are written in Sass, in [`assets/scss/`][assets/scss/], and Trunk
compiles them into the one stylesheet the site serves. Change the Sass, never
the built stylesheet. [`main.scss`][assets/scss/main.scss] loads four folders
in this order, and each folder's `_index.scss` loads its partials in order:

| Folder | What's in it |
| --- | --- |
| [`base/`][assets/scss/base/] | the fonts, the colours and sizes (custom properties), the page itself, text, the form fields' one look and accessibility |
| [`layout/`][assets/scss/layout/] | the night sky behind every page, and the page's column |
| [`components/`][assets/scss/components/] | one partial for each part of the site, such as the welcome overlay, the navigation bar, the windows, the buttons, the wares, the order slip, the footer and Back to top |
| [`pages/`][assets/scss/pages/] | what belongs to one page: the homepage, the shop, contact, Tales and Live pages |

Where two rules set the same property at the same specificity, the later one
wins, so the order matters. The buttons' partial loads after the overlay's and
the footer's, for one, so a rule there that places a button names it with
`.btn` as well (`.btn.footer-login`) to win.

[`abstracts/`][assets/scss/abstracts/] holds what the partials share, and adds
no CSS of its own: the screen sizes the layout changes at, each written once as
a named breakpoint in [`_media.scss`][assets/scss/abstracts/_media.scss], the
sizes buttons and fields share in
[`_controls.scss`][assets/scss/abstracts/_controls.scss] (see
[Buttons, fields and icons][buttons, fields and icons]), and the check for
browsers that can fill text with a gradient. A partial loads
them by name:

```scss
@use '../abstracts/media';

.about-page {
  max-width: 840px;
}

@include media.phone {
  .about-page {
    padding: 0;
  }
}
```

The breakpoints are `wide` (961px and wider), `stacked` (960px and narrower),
`panels` (641px to 960px), `phone` (640px and narrower), `small-phone`
(480px), `narrowest-phone` (narrower than 360px), `short-screen` (800px tall or
less), `short-phone` (480px wide and 700px tall), `phone-on-side` (500px tall),
`stacked-on-side` (960px wide and 500px tall) and `reduced-motion`. Only Sass's
current module system is used: `@use`, never `@import`.

Comments are Sass comments (`//`), which stay out of the built stylesheet. The
copyright notices are the exception: the fonts' and the window corner pieces'
are written `/*! … */`, so they stay in it. Under `trunk serve` the stylesheet
carries a source map, so the browser's developer tools show which partial each
rule comes from.

dart-sass, which compiles the Sass, is pinned in two places that must match:
`DART_SASS_VERSION` in the [`Dockerfile`][Dockerfile] and `sass` under
`[tools]` in [`Trunk.toml`][Trunk.toml]. The build stops if they differ, and
the weekly versions check says when there's a newer one (see
[Keeping up to date][]).

## The built site

The shop's own script and WebAssembly are built into `assets/js` as well, and
the stylesheet, compiled from the Sass, into `assets/css`, with a fingerprint
in their names so browsers can keep them for a year. Two files go at the top level of the built site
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
  css/    the stylesheet compiled from assets/scss, with a fingerprint in its name
  fonts/  the fonts, with their licences
  img/    favicon.svg, og-card.png, tales-card.png, logo.svg, hero.svg, sigrid.webp, and email/ with the emails' pictures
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
[the styles]: https://github.com/jaygtel/ffxivshop/wiki/Assets#the-styles
[Keeping up to date]: https://github.com/jaygtel/ffxivshop/wiki/Keeping-up-to-date

[assets/]: https://github.com/jaygtel/ffxivshop/tree/main/assets
[assets/fonts/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/fonts
[assets/img/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/img
[assets/js/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/js
[assets/scss/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/scss
[assets/scss/base/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/scss/base
[assets/scss/layout/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/scss/layout
[assets/scss/components/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/scss/components
[assets/scss/pages/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/scss/pages
[assets/scss/abstracts/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/scss/abstracts
[assets/img/email/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/img/email
[assets/scss/main.scss]: https://github.com/jaygtel/ffxivshop/blob/main/assets/scss/main.scss
[assets/scss/abstracts/_media.scss]: https://github.com/jaygtel/ffxivshop/blob/main/assets/scss/abstracts/_media.scss
[assets/scss/abstracts/_controls.scss]: https://github.com/jaygtel/ffxivshop/blob/main/assets/scss/abstracts/_controls.scss
[buttons, fields and icons]: https://github.com/jaygtel/ffxivshop/wiki/Site-design#buttons-fields-and-icons
[assets/img/favicon.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/favicon.svg
[assets/img/favicon.ico]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/favicon.ico
[assets/img/apple-touch-icon.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/apple-touch-icon.png
[assets/img/og-card.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/og-card.png
[assets/img/tales-card.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/tales-card.png
[assets/img/logo.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/logo.svg
[assets/img/hero.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/hero.svg
[assets/img/sigrid.webp]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/sigrid.webp
[assets/js/intro.js]: https://github.com/jaygtel/ffxivshop/blob/main/assets/js/intro.js
[index.html]: https://github.com/jaygtel/ffxivshop/blob/main/index.html
[Dockerfile]: https://github.com/jaygtel/ffxivshop/blob/main/Dockerfile
[Trunk.toml]: https://github.com/jaygtel/ffxivshop/blob/main/Trunk.toml
