Everything on the page comes from your **shop folder**, `shop-data/`. It
isn't in the repository. One copy sits in the project folder on your
computer, where git ignores it, and the live one sits on your server beside
[`compose.yaml`][compose.yaml] and `.env`. The repository has a sample to
start from, [`core/tests/sample-shop/`][sample shop], with every part
commented; the links below open its files.

| In the folder | What it holds | Who writes it | When a change shows |
| --- | --- | --- | --- |
| [`stock.toml`][stock.toml] | What's on sale: the tabs above the item list, and each item's category, ready time and note | You, by hand | Within a minute or two, with no restart |
| `stock/` | A file for each item: its details from the game and its prices from the market board | shop-tools, never by hand (see [Adding items][]) | Within a minute |
| [`shop.toml`][shop.toml] | The shop's own settings, which rarely change | You, by hand | When the services restart |

## What's on sale

`stock.toml` is the file you'll edit most. It lists the tabs above the item
list, then the items, each in the order the page shows them:

```toml
[[stock.categories]]
key = "arms"
label = "Arms"
glyph = "sword"

[[stock.items]]
id = 49263               # Courtly Lover's Rapier
category = "arms"
ready = "2d"
enabled = true
```

| Setting | What it does |
| --- | --- |
| `key`, `label`, `glyph` | A tab: the key its items use (also the name of its folder under `stock/`), the words on the tab, and the picture for an item with no icon (`sword`, `shield`, `armor`, `ring`, `tool`, `potion`, `food`, `house`, `gem` or `crate`) |
| `id` | The item's ID in the game. To have the whole entry written for you, see [Adding items][] |
| `category` | One of your tabs' keys |
| `ready` | How long until it's ready. Left out, the item takes `default_ready` from `shop.toml` |
| `note` | An optional short note |
| `enabled` | `false` takes the item off the page and keeps its file, for when you sell it again |
| `auto_price`, `standard`, `own_mats` | For setting an item's prices by hand (see below) |

An item's name, quality, icon, item level and prices aren't written here.
They're in the item's own file under `stock/`, which shop-tools builds from
the game's data and prices from the market board. Each game item is listed
once, in HQ whenever the game makes it in HQ.

## Ready times and prices

Ready times are written like `"now"`, `"45m"`, `"6h"`, `"2d"`, `"1d 12h"` or
`"1w"`.

Prices come from the market board. shop-tools works them out and writes them
into each item's file, and on your server the prices service does that every
week (see [Prices from the market board][prices from the market board]).
Every price is for one item:

- the standard price is the cheapest listing on your world, less the
  `undercut` in `shop.toml`;
- it never goes below the item's floor, which is what all its materials cost
  on the market board, plus the `margin` in `shop.toml`;
- the price with the buyer's own materials is the standard price less what
  the materials cost, apart from the crystals, which you supply.

To set an item's prices yourself, write `auto_price = false` in its entry,
with the prices beside it:

```toml
[[stock.items]]
id = 51256               # Everkeep Sofa
category = "housing"
auto_price = false
standard = 60_000
own_mats = "ask"

[[stock.items]]
id = 51271               # Semicircular Outdoor Stage
category = "housing"
ready = "1w"
note = "Price depends on materials; ask me."
auto_price = false
```

shop-tools never changes a hand-set item's prices. `own_mats` is a number or
`"ask"`; left out, the item costs its standard price with the buyer's
materials too. The second item has no `standard`, so the page shows "Ask"
for it. The order total then shows "Ask" too (or, for example,
"12,000 + Ask"), so an order never looks free.

## The shop's settings

`shop.toml` holds what rarely changes. Each part is commented:

| Section | What it controls |
| --- | --- |
| `[site]` | The site address and the copyright notice in the footer |
| `[shop]` | Name, owner, crafter levels, ordering steps, the ready time for items without their own, and whether it's the live shop (whether you're taking orders comes from `.env`) |
| `[location]` | The house where buyers collect orders: world, district, ward and plot. Prices come from this world's market board |
| `[contact]` | `/tell`, friend request, message book, Discord, email, other links (your Discord name and email come from `.env`), the reply-time note (shown on the contact page too), and whether the order panel offers **Send by email** |
| `[social]` | The footer's links to your Discord, X and Lodestone profiles (they come from `.env` too) |
| `[prices]` | `undercut`, how far under the market board's cheapest listing the prices go, and `margin`, how much is added to the materials' cost for an item's floor |
| `[catalogue]` | Where `stock.toml` is |

The services read `shop.toml` when they start, so after changing it on your
server, restart them:

```sh
docker compose restart orders tales prices
```

## Copying it to the server

The whole folder goes up once, when you first set the server up (see
[Hosting on your server][]). After that only two files travel.

`stock.toml` is edited on your computer and copied up, here to a shop kept
in `/srv/aether-allure`:

```sh
scp shop-data/stock.toml you@your-server:/srv/aether-allure/shop-data/stock.toml
```

Nothing needs restarting. The orders service reads the new file within a
minute. For an item that's new, the prices service builds its file and
prices it first, so it's on the page a minute or so later.

`shop.toml` is edited on the server, as it's read there, then copied down so
the folder on your computer matches:

```sh
scp you@your-server:/srv/aether-allure/shop-data/shop.toml shop-data/shop.toml
```

The item files under `stock/` are never copied. The prices service writes
the server's, and shop-tools writes your computer's when you run it there.

## Mistakes and going live

Before copying `stock.toml` up, have the folder checked:

```sh
cargo run -p shop-tools -- check
```

It puts the folder together exactly as the orders service does and says what
needs fixing, file by file (see [Adding items][]). On the server, a mistake
in what's on sale never takes the shop down:

- if `stock.toml` is wrong, the shop stays as it was, and the orders
  service's log says what to fix. Once it's put right, the log says the
  folder can be used again;
- if one item's file is broken, that item keeps the details it had and shows
  "Ask" until its file is fixed, and every other item is unaffected.

`shop.toml` is different. The services read it only when they start, and a
mistake in it stops the orders and tales services there, with a message in
their logs saying what to fix (see
[Logs and stopping][logs and stopping]). Until it's fixed, the page says the
shop cannot be loaded. So after restarting them, look at the orders
service's log.

`demo = false` under `[shop]` makes it the live shop: there's no "sample
shop" notice, and the page never shows an example in place of your Discord
name or email. With `demo = true`, the page says it's a sample shop, for
trying the site out before your own details are in.

```toml
[shop]
# …
demo = false
```

Whether you're taking orders isn't in `shop.toml`. You open and close the
shop with `SHOP_STATUS` in `.env`, without a new release (see
[Settings and secrets][open, busy or closed]). Going live means putting your
real listings in the shop folder, running the `v1.0.0` release (see
[Releases][]), then opening the shop.

## Your Discord name and email

Your Discord name and email aren't written in `shop.toml`. They come from
`.env` (`SHOP_DISCORD` and `SHOP_EMAIL`), so they stay out of the shop's
files and GitHub; see [Settings and secrets][]. The page still shows them on
its contact card, as it has to. If one isn't set, a sample shop shows an
example in its place. With `demo = false`, the page leaves it out instead,
so the live shop never shows the examples.

The footer's links to your profiles work the same way. `[social]` reads them
from `.env` (`SHOP_DISCORD_PROFILE`, `SHOP_X_PROFILE` and
`SHOP_LODESTONE_PROFILE`), a sample shop links to its examples where one isn't
set, and the live shop leaves that icon out.

[Adding items]: https://github.com/jaygtel/ffxivshop/wiki/Adding-items
[prices from the market board]: https://github.com/jaygtel/ffxivshop/wiki/Adding-items#prices-from-the-market-board
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[open, busy or closed]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#open-busy-or-closed
[Hosting on your server]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server
[Releases]: https://github.com/jaygtel/ffxivshop/wiki/Releases
[logs and stopping]: https://github.com/jaygtel/ffxivshop/wiki/Updating-the-site#logs-and-stopping

[compose.yaml]: https://github.com/jaygtel/ffxivshop/blob/main/compose.yaml
[sample shop]: https://github.com/jaygtel/ffxivshop/tree/main/core/tests/sample-shop
[stock.toml]: https://github.com/jaygtel/ffxivshop/blob/main/core/tests/sample-shop/stock.toml
[shop.toml]: https://github.com/jaygtel/ffxivshop/blob/main/core/tests/sample-shop/shop.toml
