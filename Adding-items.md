Write the in-game name, category, price and ready time in
[`shop.toml`][shop.toml], then run:

```sh
cargo run -p shop-tools -- fill
```

It looks up each item's Eorzea Database link, icon, item level, level and jobs,
and writes them into `shop.toml` without touching anything you've already set
(comments and layout are kept).

For example, you write:

```toml
[[item]]
name = "Courtly Lover's Rapier"
category = "arms"
price = 380_000
price_own_mats = 90_000
ready = "2d"
hq = true
```

and `fill` adds the rest underneath:

```toml
id = 49263
lodestone = "6246afd2ba5"
icon = 36880
ilvl = 770
level = 100
jobs = "RDM"
```

What each field means is on [Editing the shop][].

## Searching for an item

To search for an item first:

```sh
cargo run -p shop-tools -- find "courtly lover's"
```

## Prices from the market board

On your server, the prices on the site come from the market board on your
world (`world` under `[location]` in `shop.toml`), and update themselves. The
prices service works them out when the site starts or is updated, then every
7 days (see [The prices service][the prices service]), and the site reads
them when it opens, so they change without a rebuild. For each item:

- `price` is the cheapest listing (HQ listings for items with `hq = true`),
  less the `undercut` percent under `[prices]`, rounded up to a whole gil, and
  never under the item's `min_price`.
- `price_own_mats` is that price less what the item's materials cost on the
  market board, crystals included, and never under the item's
  `min_price_own_mats`. A recipe that makes 3 at once takes a third of its
  materials off each one. When the materials cost as much as the price or
  more, and the item has no `min_price_own_mats`, the page shows "Ask" for it.

To work out an item's `min_price`, see what its materials cost: the
**Materials** column when you run
`cargo run -p shop-tools -- prices --json /tmp/prices.json`, which leaves
`shop.toml` as it is. Add your margin, and round up. The floors in
`shop.toml` now are the materials plus 20%, and `min_price_own_mats` is the
20% on its own.

The prices in `shop.toml` are used wherever the market has none: for an item
nobody is selling, or for the price with your own materials when one of the
materials isn't listed. Items with `auto_price = false` always use the prices
in `shop.toml` (see [Editing the shop][ready times and prices]). The market
prices come from [Universalis][Universalis], and the recipes from FFXIV
Teamcraft (see [License and credits][data shop-tools downloads]).

### Trying it on your computer

With `trunk serve` running, write today's market prices for the page it
shows, then reload the page:

```sh
cargo run -p shop-tools -- prices --json dist/prices.json
```

Trunk empties `dist/` whenever it rebuilds, so run it again after changing
anything. To write the market prices into `shop.toml` itself instead:

```sh
cargo run -p shop-tools -- prices
```

## After a game patch

After a game patch, add `--refresh` to download fresh item data:

```sh
cargo run -p shop-tools -- fill --refresh
```

`prices --refresh` does the same for the recipes. The prices service always
downloads fresh ones.

## In the dev container

These tasks run the commands above for you (see [Day to day][day to day]):

- `shop-tools: fill shop.toml`
- `shop-tools: find selected item`
- `shop-tools: show market prices in trunk serve`
- `shop-tools: write market prices into shop.toml`

shop-tools lives in [`tools/`][tools/]. Where its item data comes from is on
[Item links and icons][].

[Editing the shop]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop
[Item links and icons]: https://github.com/jaygtel/ffxivshop/wiki/Item-links-and-icons
[day to day]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#day-to-day
[ready times and prices]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop#ready-times-and-prices
[the prices service]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-prices-service
[data shop-tools downloads]: https://github.com/jaygtel/ffxivshop/wiki/License-and-credits#data-shop-tools-downloads

[shop.toml]: https://github.com/jaygtel/ffxivshop/blob/main/shop.toml
[tools/]: https://github.com/jaygtel/ffxivshop/tree/main/tools

[Universalis]: https://universalis.app
