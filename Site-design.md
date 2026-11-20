## The look

The site is styled like the Aether & Allure coming-soon page: a night sky of
deep indigo glows with a slow aurora, twinkling stars and motes of aether
(drawn by [`src/components/sky.rs`][src/components/sky.rs]), and dark glass
windows framed in gold with gold corner pieces. Headings and labels are set in
**Cinzel** and the hero's lines in **Cormorant Garamond** italic, the same
fonts as the coming-soon page. Everything else, the text in the windows
included, is set in **Alegreya Sans**, which reads easily at small sizes. The
colours are listed at the top of [`assets/css/main.css`][assets/css/main.css].

## Logo and icons

[`assets/img/logo.svg`][assets/img/logo.svg] is the emblem: an aether crystal
on a night-blue disc in gold rings, on a transparent background. The disc
carries its own contrast, so it works on any background; its outer ring turns
a deeper gold on light backgrounds (following the viewer's light or dark mode).
A page that inlines it can choose that gold with the `--aa-accent` CSS custom
property.

[`assets/img/favicon.svg`][assets/img/favicon.svg] and
[`assets/img/apple-touch-icon.png`][assets/img/apple-touch-icon.png] are the
coming-soon page's own: the crystal, outlined in gold, with light and dark
versions in the SVG.

[`assets/img/favicon.ico`][assets/img/favicon.ico] is a fallback copy of the
favicon (16, 32 and 48 pixels, in its light-background colours) for places
that can't show SVG, such as Google Search results, older Safari and tools that
only ever ask for `/favicon.ico`. Browsers that can show the SVG (Chrome, Edge,
Firefox) still use it: the `sizes="32x32"` on the ICO's link in
[`index.html`][index.html] is what stops Chrome from choosing the ICO instead.
If the favicon's design changes, remake the ICO too.

```html
<link rel="icon" href="favicon.ico" sizes="32x32">
<link rel="icon" href="assets/img/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="apple-touch-icon.png">
```

## The hero

The site opens with a full-screen hero built like the coming-soon page: the
emblem floating over a panel of dark glass framed in gold, holding «Master
Artisan», the shop's name in shimmering gold, the divider, whether orders are
open (where the coming-soon page says "Coming soon"), the tagline and status
note, and an **Order Now** button that scrolls down to the shop. Its words
come from [`shop.toml`][shop.toml] (`title`, `name`, `status`, `tagline`,
`status_note`). On shorter screens (most laptops, small phones, phones on
their side) it gets more compact, so it always fits on one screen. The crafting
jobs and their levels (`[shop.crafters]`) sit just above the wares window.

The hero is built in [`src/components/hero.rs`][src/components/hero.rs].

## The intro

When the page opens, [`assets/js/intro.js`][assets/js/intro.js] plays the
coming-soon page's intro, about six seconds: the name is written in aether
fire, glides up into its place while the words around it fade in, then the
crystal appears and the gold border draws itself. Any click, tap, key or
scroll skips straight to the finished hero. It doesn't play for visitors who
prefer reduced motion, or when the page opens at a link such as `#housing`, and
if the script can't load the hero simply shows finished. Its letter outlines
are drawn for the name "Aether & Allure"; with another name the hero shows
without the intro. The emblem's rings turn, its crystal floats and the name
shimmers, as on the coming-soon page (none of it moves with reduced motion).

## Hero picture and link preview

[`assets/img/hero.svg`][assets/img/hero.svg] is the same lockup as a
standalone picture (the emblem, «Master Artisan», the name and the tagline, on
a transparent background), published as `/assets/img/hero.svg` for use
elsewhere; the page itself doesn't use it. It arranges itself for the space it
has (emblem beside the text in landscape, stacked when narrower than 5:4), and
draws in gold and night blue on dark backgrounds or deeper golds and slate on
light ones. As an image it has no fixed size: give it a width and the aspect
ratio listed at the top of the file. Its lettering is drawn as shapes, so its
words are fixed, as on the preview card: different wording means redrawing
both.

[`assets/img/og-card.png`][assets/img/og-card.png] is the preview image shown
when the link is shared on Discord and elsewhere: the coming-soon page's
preview card, with the shop's name, «Master Artisan», the tagline and the web
address.

## Back to top button

Once the hero has scrolled away, a **Back to top** button fades into the
bottom-right corner. On wide windows (about 1376px and up) the margin beside
the page has room for it, so it shows straight away. On narrower windows it
would cover the page as it scrolls past, so it waits until you reach the very
bottom, where it sits in the empty space below the footer. It's always hidden
while the hero is on screen and whenever the page is stacked (960px wide and
under).

The button is built in [`src/components/back_to_top.rs`][src/components/back_to_top.rs].

## Lettering and licences

The letterforms in `hero.svg`, `og-card.png` and the intro are drawn from
Cinzel and Cormorant Garamond. The fonts keep their own SIL Open Font License,
which covers the fonts, not the artwork drawn with them.

The emblem, favicons, hero picture, link preview image, corner pieces and
divider are © 2026 Jason Telford, all rights reserved: unlike the code that
draws them, they aren't under the BSD licence. See [License and credits][].

Where all these files live, and where the build puts them, is on [Assets][].

[License and credits]: https://github.com/jaygtel/ffxivshop/wiki/License-and-credits
[Assets]: https://github.com/jaygtel/ffxivshop/wiki/Assets

[src/components/sky.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/components/sky.rs
[src/components/hero.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/components/hero.rs
[src/components/back_to_top.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/components/back_to_top.rs
[assets/css/main.css]: https://github.com/jaygtel/ffxivshop/blob/main/assets/css/main.css
[assets/img/logo.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/logo.svg
[assets/img/favicon.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/favicon.svg
[assets/img/apple-touch-icon.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/apple-touch-icon.png
[assets/img/favicon.ico]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/favicon.ico
[assets/img/hero.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/hero.svg
[assets/img/og-card.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/og-card.png
[assets/js/intro.js]: https://github.com/jaygtel/ffxivshop/blob/main/assets/js/intro.js
[index.html]: https://github.com/jaygtel/ffxivshop/blob/main/index.html
[shop.toml]: https://github.com/jaygtel/ffxivshop/blob/main/shop.toml
