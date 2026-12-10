To put an item on sale, add an entry for it to `stock.toml` in your shop
folder (see [Editing the shop][]). shop-tools, in [`tools/`][tools/], writes
the entry for you, then builds the item's file from the game's data and
prices it from the market board:

1. Search for the item, and paste the entry it prints into `stock.toml`.
2. Build the item's file and price it.
3. Check the folder.
4. Copy `stock.toml` to your server (see
   [Copying it to the server][copying it to the server]).

The commands below use `shop-data/` in the project folder, unless you name
another folder at the end.

## Searching for an item

```sh
cargo run -p shop-tools -- find "courtly lover's"
```

Each match is printed as an entry to paste into `stock.toml`, under a line
saying what it is:

```toml
# Courtly Lover's Rapier (Rapier Arm, HQ, i770, Lv. 100, RDM)
[[stock.items]]
id = 49263               # Courtly Lover's Rapier
category = "arms"
ready = "1d"
enabled = true
```

The category is the one of your tabs that fits the item; where none does,
the entry lists your tabs' keys to choose from. An item that's in
`stock.toml` already says so, as no game item is listed twice. Change the
ready time to suit, and add a note if you want one: what each setting means
is on [Editing the shop][whats on sale].

## Item files

```sh
cargo run -p shop-tools -- fill
```

`fill` builds the file of every item in `stock.toml` that has none. It looks
the item up in the game's data and writes its name, whether it comes in HQ,
its Eorzea Database ID, its icon and, for gear, its item level, level and
jobs. For an item that stacks, it also writes how far it stacks and how many
one craft makes. The file goes in its category's folder, named after the
item, such as `stock/arms/courtly-lovers-rapier.toml`:

```toml
[item]
id = 49263
name = "Courtly Lover's Rapier"
hq = true
lodestone = "6246afd2ba5"
icon = 36880
ilvl = 770
level = 100
jobs = "RDM"
```

You never edit these files. `fill` keeps them in step as well: after a game
patch it rewrites what the game has changed, and when you change an item's
category in `stock.toml` it moves the file to the new folder. It covers
hidden items too (`enabled = false`), so one is ready when you put it back.
Nothing is ever deleted: the file of an item you've taken out of
`stock.toml` stays where it is, and `check` lists it.

## Prices from the market board

```sh
cargo run -p shop-tools -- prices
```

`prices` works out the prices of every item that's on sale and not hand-set,
from the market board on your world (`world` under `[location]` in
`shop.toml`), and writes them into the item's file:

```toml
[pricing]
standard = 129_350
own_mats = 53_433
min_price = 91_482

[market]
world = "Cerberus"
updated = "2026-11-23T10:26:49Z"
source = "universalis"
```

Every price is for one item. Here the cheapest listing was 130,000 gil, and
the materials came to 76,235 gil, 318 of it for crystals:

- `min_price` is the item's floor: what all its materials cost on the market
  board, crystals included, plus the `margin` percent under `[prices]` in
  `shop.toml`, rounded up to a whole gil. The page never shows it.
- `standard` is the cheapest listing (HQ listings for an item sold in HQ),
  less the `undercut` percent under `[prices]`, rounded up, and never below
  the floor.
- `own_mats`, the price when the buyer brings the materials, is the standard
  price less what the materials cost, apart from the crystals, which you
  supply.

Each material counts at its cheapest listing of any quality. A recipe that
makes 3 at once counts a third of its materials for each one.

When there's nothing to work a price out from, the last one stays:

- when a material has no listings, the floor from the last run that had
  every material stays, and so does the price with the buyer's materials. An
  item that has never had a floor shows "Ask" until a run has them all;
- when the item itself has no listings, its standard price stays, lifted to
  the floor if the floor has passed it;
- an item with no recipe can't be priced from the market, so it's hand-set:
  `find` writes `auto_price = false` in its entry for you.

Hand-set items always keep the prices written in `stock.toml` (see
[Editing the shop][ready times and prices]). Items that stack are priced for
one and ordered a whole craft at a time (see [Visitor orders][]). The market
prices come from [Universalis][Universalis], and the recipes from FFXIV
Teamcraft (see [License and credits][data shop-tools downloads]).

On your server, the prices service does all of this itself. It prices
everything when it starts and then every 7 days, and in between it looks at
`stock.toml` every minute, builds the file of any new item and prices it
straight away (see [The prices service][the prices service]). The orders
service reads the item files again within a minute, so the page's prices
change without a restart or a release.

### Trying it on your computer

To see what a run would change, without writing anything:

```sh
cargo run -p shop-tools -- prices --dry-run
```

It lists each item's cheapest listing and floor, and its prices now beside
what they would become.

With the `trunk serve` and `orders service: save emails to files` tasks
running, the page shows the shop folder on your computer. After `fill` or
`prices` has written to it, the orders service has the change within a
minute: reload the page to see it.

## Checking the folder

```sh
cargo run -p shop-tools -- check
```

`check` puts the folder together exactly as the orders service does, so it
reports the problems the service would log, and names each file. It adds
what only shop-tools can tell: an item file whose `hq`, `stack` or `yields`
disagrees with the game, files no entry in `stock.toml` uses, files that
aren't where they belong, items with no file yet, and items whose market
price is over a week old. Run it before copying `stock.toml` up.

## After a game patch

After a game patch, add `--refresh` to download fresh item data and recipes:

```sh
cargo run -p shop-tools -- fill --refresh
```

The prices service always downloads fresh ones.

## A shop.toml from before the shop folder

Before the shop folder, one `shop.toml` in the repository held the settings,
the tabs and every item. `migrate` turns such a file into a shop folder:

```sh
cargo run -p shop-tools -- migrate old-shop.toml shop-data
```

It writes the settings to the new `shop.toml`, the tabs and each item's
entry to `stock.toml`, and a file for each item, and carries over the prices
the old file had. It only writes into a new, empty folder and never replaces
a file, so look the result over, then run `check`. It's needed once.

## In the dev container

These tasks run the commands above for you (see [Day to day][day to day]):

- `shop-tools: find selected item`
- `shop-tools: update shop-data` (`fill`, then `prices`)
- `shop-tools: check shop-data`

Where shop-tools' item data comes from is on [Item links and icons][].

[Editing the shop]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop
[whats on sale]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop#whats-on-sale
[ready times and prices]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop#ready-times-and-prices
[copying it to the server]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop#copying-it-to-the-server
[Visitor orders]: https://github.com/jaygtel/ffxivshop/wiki/Visitor-orders
[Item links and icons]: https://github.com/jaygtel/ffxivshop/wiki/Item-links-and-icons
[day to day]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#day-to-day
[the prices service]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-prices-service
[data shop-tools downloads]: https://github.com/jaygtel/ffxivshop/wiki/License-and-credits#data-shop-tools-downloads

[tools/]: https://github.com/jaygtel/ffxivshop/tree/main/tools

[Universalis]: https://universalis.app
