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

## After a game patch

After a game patch, add `--refresh` to download fresh item data:

```sh
cargo run -p shop-tools -- fill --refresh
```

## In the dev container

The `shop-tools: fill shop.toml` and `shop-tools: find selected item` tasks
run these for you (see [Day to day][day to day]).

shop-tools lives in [`tools/`][tools/]. Where its item data comes from is on
[Item links and icons][].

[Editing the shop]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop
[Item links and icons]: https://github.com/jaygtel/ffxivshop/wiki/Item-links-and-icons
[day to day]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#day-to-day

[shop.toml]: https://github.com/jaygtel/ffxivshop/blob/main/shop.toml
[tools/]: https://github.com/jaygtel/ffxivshop/tree/main/tools
