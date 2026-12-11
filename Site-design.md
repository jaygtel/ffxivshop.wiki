## The look

The site is styled like the Aether & Allure coming-soon page: a night sky of
deep indigo glows with a slow aurora, twinkling stars and motes of aether
(drawn by [`src/components/sky.rs`][src/components/sky.rs]), and dark glass
windows framed in gold with gold corner pieces. Headings and labels are set in
**Cinzel**, buttons included, and the tagline's lines in **Cormorant Garamond**
italic, the same fonts as the coming-soon page. Everything else, the text in
the windows included, is set in **Alegreya Sans**, which reads easily at small
sizes. The colours are listed in
[`assets/scss/base/_custom-properties.scss`][assets/scss/base/_custom-properties.scss],
and the rest of the styles are in [`assets/scss/`][assets/scss/] (see
[The styles][the styles]).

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
<link rel="icon" href="/favicon.ico" sizes="32x32">
<link rel="icon" href="/assets/img/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
```

## The welcome overlay

When someone opens the site's own address, aetherandallure.com, a welcome
covers the page until they press **Enter**. It's built like the coming-soon
page: the emblem floating over a panel of dark glass framed in gold, holding
«Master Artisan», the shop's name in shimmering gold, the divider, the tagline
and the Enter button, with nothing else to press. The site loads behind it,
out of sight and out of reach, and keyboard focus starts on Enter.

It shows once in each browser tab: not again on another page, after a reload,
or on coming back to the homepage. Someone who opens any other address, such
as aetherandallure.com/shop, has asked for that page, so they get it with no
overlay, and don't see one later in that tab either. On a short screen the
overlay gets more compact, so it fits on one screen from 400px tall; shorter
than that, it scrolls inside itself.

The overlay is written in [`index.html`][index.html], so it's there before
the site's code has loaded. That means its words are written there too, and
not read from `shop.toml`: with a name or tagline of your own, change them in
`index.html` as well. A test keeps its artwork the same as the navigation's
and the footer's, which is drawn in
[`src/components/hero.rs`][src/components/hero.rs].

## The intro

While the overlay is up, [`assets/js/intro.js`][assets/js/intro.js] plays the
coming-soon page's intro, about six seconds: the name is written in aether
fire, glides up into its place while the words around it fade in, then the
crystal appears and the gold border draws itself. Any click, tap, key or
scroll skips straight to the finished overlay, without pressing Enter for the
visitor. It doesn't play for visitors who prefer reduced motion, and if the
script can't load, the overlay simply shows finished. Its letter outlines are
drawn for the name "Aether & Allure". The emblem's rings turn, its crystal
floats and the name shimmers, as on the coming-soon page (none of it moves
with reduced motion).

## Pages and navigation

The site has five pages: the homepage, aetherandallure.com (see
[The homepage][the homepage]); the shop, aetherandallure.com/shop, with the wares, the order, Request a
craft and Collection; Tales From Eorzea, aetherandallure.com/tales, Sigrid's
journal, with each tale on a page of its own (see [Tales][]); Tales From
Eorzea: Live, aetherandallure.com/live, her livestreams (see [Live][]); and
the contact page, aetherandallure.com/contact, with a form for sending you a
message (see [Messages from the contact page][messages from the contact page]).

The navigation and the footer list four of them: Home, Shop, Tales and Live.
The contact page isn't listed for now. It's still a page at its own address,
and the order slip's "send me a message" link leads to it.

Every page, the homepage included, has the navigation bar at the very top,
scrolling away with the page: dark glass with a very slight shadow, and a gold
line along its foot that runs into the emblem's gold ring on each side. The
overlay's emblem, with all its animation, hangs from the middle of the bar.
From 961px wide, the shop's name, set like the overlay's, sits on the left and
the page links on the right, and the link under the pointer glows very
slightly. The name and the emblem both lead to the homepage.

Narrower than that, the bar holds only the emblem, which opens the menu: a
panel framed exactly like the overlay's, filling the screen below the bar and
holding the name, the divider and the page links. While it's open, the top of
its frame takes the place of the bar's gold line. On short screens, such as
phones on their side, it lists the pages side by side, so all four fit.
Tapping the emblem again, choosing a page or pressing Escape closes it, and
the page behind it doesn't scroll while it's open.

### The homepage

Under the navigation bar, the homepage is a column of sections, and the
footer follows them, so nothing the footer holds is repeated:

- **The welcome**: «Master Artisan», the shop's name and the tagline, from
  `shop.toml` in your shop folder (`title`, `name` and `tagline`, as in the
  sample shop's [`shop.toml`][shop.toml]), and an **Order Now** button that
  opens the shop (**Browse the Shop** while the shop is closed).
- **What I craft**: the crafting jobs and their levels (`[shop.crafters]`),
  which also sit just above the wares window on the shop page, then a card
  for each kind of ware that has something on sale. A card opens the shop on
  that kind's tab.
- **Featured wares**: up to four wares. For now they are the dearest: the
  dearest ware of each kind, then the dearest four of those. A ware priced
  "Ask" is left out. A card opens the shop with a search for that ware.
- **How to order**: the steps Request a craft lists on the shop page.
- **Meet Sigrid**: her introduction, in her own words, beside her picture.
  The picture is the one on her Ghost profile (see [Tales][]); until it
  arrives, or if it can't be loaded, the site's own
  [`sigrid.webp`][assets/img/sigrid.webp] shows. Under it are round icons to
  her Lodestone profile, the YouTube channel and her X profile, each where
  one is set (see [Settings and secrets][shop details]; the channel is the
  Live page's), and a button to her tales.
- **Next stream** or **Live now**: the stream's title and time, with a button
  to the Live page. It's left out when no stream is live or coming, and
  until a channel is set.
- **A closing line**, with Order Now once more.

Sigrid's introduction is written in
[`src/pages/home.rs`][src/pages/home.rs] (`MEET_SIGRID`), not in `shop.toml`.
With a shop of your own, write your own there (see [License and credits][]).

The contact page is one window, "Send me a message", in a narrower column
than the shop's, with the footer under it. The name and email sit side by
side where the form is wide enough, and one above the other on phones.

The Live page has its line under its title, then the stream in a window of
its own: the one that's live, or else the next one scheduled, or else the
newest one that has ended. Its player sits beside its title and time from
961px wide, and above them when narrower, and a red-edged "Live" mark shows
in the window's title while a stream is on air. Beneath it are the playlists,
as cards set like the tales', and the Shorts, upright, which sit in one row
that swipes sideways on phones. Each video is its picture and a play button
until play is pressed, then YouTube's own player. Until a channel is set, the
page shows sample content under a notice.

The Tales page has Sigrid's line under its title, then a card for each tale,
newest first, 12 at a time, with an **Older tales** button for the rest. Each
card is a small gold-framed window with the tale's picture, its title, date,
reading time and summary, and the whole card opens the tale. The cards sit one
to a row on phones, two on tablets and three on wide screens. A tale's page is
one window, with its text in a column about 70 characters wide. From 961px
wide, its title and byline are centred over the text, with the title's diamond
just before its first word. Narrower than that, both stay at the left, as in
every other window. Its pictures are framed in gold, and its galleries, quotes,
callouts and dividers are drawn in the site's own colours. Sigrid's profile and
the tales either side of it come at its foot. A tale with spoilers opens behind
a note, "This tale has spoilers.", until **Show the tale** is chosen.

Everything the pages show about the shop comes from the orders service when
the site opens (see [The orders service][the orders service]). If it can't
be reached, the whole site is one window, "The shop cannot be loaded", with
a **Try again** button that loads the page again.

A link can open the shop at a tab or a search:
aetherandallure.com/shop#housing opens the Housing tab, and
aetherandallure.com/shop?search=rapier fills the search box with "rapier".
The homepage's cards use both.

Moving between pages doesn't reload the site, so the order, the search, the
sort and a message being written stay as they were, and Back and Forward work
as usual. The pages are in [`src/pages/`][src/pages/], and the bar and the
menu in [`src/components/site_nav.rs`][src/components/site_nav.rs].

### Adding a page

1. Add the page's file to `src/pages/`. In `src/pages/mod.rs`, add a `mod`
   and a `pub use` line for it, and add its name and address to `PAGES`,
   which gives it its name and its browser tab's title. `PAGES` has its
   length in its type (`[(&str, &str); 5]`), so raise that number by one.

   `MENU`, beside it, is the pages the navigation and the footer list. Only
   add the page there in place of another: the footer's panels are set out
   for exactly four pages, so a fifth means setting the footer out again
   (see `--pages-drop` in
   [`assets/scss/components/_footer.scss`][assets/scss/components/_footer.scss]).
2. Add its route to `src/app.rs`, beside the others:

   ```rust
   <Route path=path!("/about") view=move || view! { <AboutPage shop /> } />
   ```

3. Add its address to [`deploy/nginx.conf`][deploy/nginx.conf], like `/shop`'s,
   or the server won't find it. `cargo test --workspace` fails until every
   page is there.
4. If the page needs styles of its own, add a partial for them to
   [`assets/scss/pages/`][assets/scss/pages/], such as `_about.scss`, and load
   it in that folder's `_index.scss` with `@use 'about';` (see
   [The styles][the styles]).

## Buttons, fields and icons

Buttons and form fields each have one look across the site, set in one place,
so they match wherever they are. A part of the site places and sizes them,
and never restyles them.

- **Buttons** come in two styles. The dark one, gold letters on a faint gold
  wash, is for the lesser things to do, such as **Add** and **Copy**. The
  bright one, dark letters on gold in a dark gap and a faint gold ring, is
  for the main thing to do, such as **Order Now**, **Send by email** and
  **Member Login**. Either can be large, for a button that stands alone, or
  round, for an icon in a circle. Every button's letters are Cinzel. A link
  set as a button has no underline.
- **Profile icons**, the links to Discord, X, the Lodestone, YouTube and your
  email, are a third style: a round night disc in a gold ring, with an aether
  glow under the pointer. They look the same in the footer and on the
  homepage.
- **Fields**, every box to type in or choose from, are 42px tall and fully
  rounded, with the buttons' gold border and a lighter inside than the page
  behind them. A box for several lines has the same border and inside, with
  gentler corners.

The buttons and icons are in
[`assets/scss/components/_buttons.scss`][assets/scss/components/_buttons.scss]
and the fields in [`assets/scss/base/_forms.scss`][assets/scss/base/_forms.scss].
The sizes they share are named once, in
[`assets/scss/abstracts/_controls.scss`][assets/scss/abstracts/_controls.scss].
To add a button, give it `btn` (and `btn-primary` for the bright style), with
`btn-large` or `btn-round` if it needs one, and a class of its own only to
place it. The shop's tabs, the order's quantity steppers and Back to top are
not buttons in this sense, and keep looks of their own.

## The footer

Every page ends with the footer, across the whole width of the window, in two
bands. The upper band is the bar's dark glass, with the bar's gold line along
its top and the emblem sitting on that line. The lower band, deeper night,
holds the notices, word for word: the site design's copyright, the shop in
game, and Square Enix's notice.

From 961px wide the upper band has three columns, their first lines level:

- on the left, the pages, the shop's profiles and a **Member Login** button;
- in the middle, under the emblem, «Master Artisan», the shop's name and
  divider, the tagline, whether orders are open and the note;
- on the right, pictures of the four newest tales, each opening its tale,
  with a box to subscribe to the mailing list under them, level with Member
  Login: the email box, with a round **Subscribe** button, an arrow, beside
  it.

From 641px to 960px wide, phones on their side included, the columns become
two panels in one place, with a diamond for each under them. The footer opens
on the first: the pages, under a **Navigation** heading, and the tales side
by side, with a fading gold line between them, the profiles beside the email
box and Member Login beside **Subscribe**, here a large button with its word
under the email box. The second panel has the middle
column. Swiping either way, with a finger or the mouse, or choosing a diamond
slides one panel out and the other in, and moving keyboard focus into the
pages brings the first panel back.

On phones held upright (640px wide and under), the columns become three
panels, one column each, with three diamonds. The footer opens on the pages,
under the **Navigation** heading, with the profiles and Member Login. Next
come the newest tale's picture (or the journal's line, before the first tale),
the email box and **Subscribe**, then the middle column. Swiping left shows
the next panel and swiping right the one before, going round from the middle
column back to the pages, and moving keyboard focus into a panel brings it
into view.

At both sizes the footer keeps the tallest panel's height, so the page does
not jump when the panels switch, and with reduced motion they switch without
sliding.

The email box is the same rounded field at every width. The profiles are
icons in gold rings: Discord, X, your character on the Lodestone and your
email. The links come from `.env` (see
[Settings and secrets][shop details]), and a profile left empty has no icon
on the live site. The Discord and X marks are drawn from Simple Icons (see
[License and credits][]). Member Login and the subscribe box do nothing yet:
they're in place for when members can log in and the mailing list is ready.

The footer is built in [`src/components/footer.rs`][src/components/footer.rs],
and its icons in [`src/components/glyphs.rs`][src/components/glyphs.rs].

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

[`assets/img/tales-card.png`][assets/img/tales-card.png] is the Tales card,
made the same way, with "Tales From Eorzea", Sigrid's line and the Tales
page's address. It's the preview image for the Tales page, and for any tale
without a picture of its own (see [Link previews][link previews]).

## Back to top button

On the shop page and each tale's page, once the first screen has scrolled
away, a **Back to top** button fades into the bottom-right corner. On windows
about 1376px wide and up, the margin beside the page and the footer's columns
has room for it, so it shows straight away. On narrower windows it would cover
the page or the footer's right-hand column as it scrolls past, so it waits
until you reach the very bottom, where it sits over the footer's lower band,
beside the notices. It's always hidden on the first screen, on the homepage,
and whenever the page is stacked (960px wide and under), so it never meets the
footer's panels.

The button is built in [`src/components/back_to_top.rs`][src/components/back_to_top.rs].

## Lettering and licences

The letterforms in `hero.svg`, `og-card.png`, `tales-card.png` and the intro
are drawn from Cinzel and Cormorant Garamond. The fonts keep their own SIL Open
Font License, which covers the fonts, not the artwork drawn with them.

The emblem, favicons, hero picture, link preview images, corner pieces and
divider are © 2026 Jason Telford, all rights reserved: unlike the code that
draws them, they aren't under the BSD licence. See [License and credits][].

Where all these files live, and where the build puts them, is on [Assets][].

[License and credits]: https://github.com/jaygtel/ffxivshop/wiki/License-and-credits
[Assets]: https://github.com/jaygtel/ffxivshop/wiki/Assets
[Tales]: https://github.com/jaygtel/ffxivshop/wiki/Tales
[Live]: https://github.com/jaygtel/ffxivshop/wiki/Live
[link previews]: https://github.com/jaygtel/ffxivshop/wiki/Tales#link-previews

[src/components/sky.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/components/sky.rs
[src/components/hero.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/components/hero.rs
[src/components/back_to_top.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/components/back_to_top.rs
[src/components/footer.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/components/footer.rs
[src/components/glyphs.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/components/glyphs.rs
[src/components/site_nav.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/components/site_nav.rs
[src/pages/]: https://github.com/jaygtel/ffxivshop/tree/main/src/pages
[src/pages/home.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/pages/home.rs
[the homepage]: https://github.com/jaygtel/ffxivshop/wiki/Site-design#the-homepage
[messages from the contact page]: https://github.com/jaygtel/ffxivshop/wiki/Visitor-orders#messages-from-the-contact-page
[shop details]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#shop-details
[the orders service]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-orders-service
[deploy/nginx.conf]: https://github.com/jaygtel/ffxivshop/blob/main/deploy/nginx.conf
[assets/scss/base/_custom-properties.scss]: https://github.com/jaygtel/ffxivshop/blob/main/assets/scss/base/_custom-properties.scss
[assets/scss/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/scss
[assets/scss/pages/]: https://github.com/jaygtel/ffxivshop/tree/main/assets/scss/pages
[assets/scss/components/_buttons.scss]: https://github.com/jaygtel/ffxivshop/blob/main/assets/scss/components/_buttons.scss
[assets/scss/base/_forms.scss]: https://github.com/jaygtel/ffxivshop/blob/main/assets/scss/base/_forms.scss
[assets/scss/abstracts/_controls.scss]: https://github.com/jaygtel/ffxivshop/blob/main/assets/scss/abstracts/_controls.scss
[assets/scss/components/_footer.scss]: https://github.com/jaygtel/ffxivshop/blob/main/assets/scss/components/_footer.scss
[the styles]: https://github.com/jaygtel/ffxivshop/wiki/Assets#the-styles
[assets/img/logo.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/logo.svg
[assets/img/favicon.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/favicon.svg
[assets/img/apple-touch-icon.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/apple-touch-icon.png
[assets/img/favicon.ico]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/favicon.ico
[assets/img/hero.svg]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/hero.svg
[assets/img/sigrid.webp]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/sigrid.webp
[assets/img/og-card.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/og-card.png
[assets/img/tales-card.png]: https://github.com/jaygtel/ffxivshop/blob/main/assets/img/tales-card.png
[assets/js/intro.js]: https://github.com/jaygtel/ffxivshop/blob/main/assets/js/intro.js
[index.html]: https://github.com/jaygtel/ffxivshop/blob/main/index.html
[shop.toml]: https://github.com/jaygtel/ffxivshop/blob/main/core/tests/sample-shop/shop.toml
