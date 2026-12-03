Everything on the page comes from **[`shop.toml`][shop.toml]**. Each part is
commented:

| Section | What it controls |
| --- | --- |
| `[site]` | The site address and the copyright notice in the footer |
| `[shop]` | Name, owner, crafter levels, ordering steps, and whether it's the live site (whether you're taking orders comes from `.env`) |
| `[location]` | The house where buyers collect orders: world, district, ward and plot |
| `[contact]` | `/tell`, friend request, message book, Discord, email, other links (your Discord name and email come from `.env`), the reply-time note (shown on the contact page too), and whether the order panel offers **Send by email** |
| `[social]` | The footer's links to your Discord, X and Lodestone profiles (they come from `.env` too) |
| `[[category]]` | The tabs above the item list |
| `[prices]` | How far under the market board's cheapest listing the prices go |
| `[[item]]` | One per listing: name, category, price in gil, ready time, HQ, notes, and limits on its market prices |

To add a listing and have its details looked up for you, see [Adding items][].

## Ready times and prices

Ready times are written like `"now"`, `"45m"`, `"6h"`, `"2d"`, `"1d 12h"` or
`"1w"`. Leave out `price` to show "Ask". The order total then shows "Ask" too
(or, for example, "12,000 + Ask"), so an order never looks free.
`price_own_mats` adds a cheaper price for buyers who bring the materials.

On your server, the prices the site shows come from the market board and
update every week (see
[Prices from the market board][prices from the market board]). The prices
written here are used wherever the market has none, so keep them filled in,
and no lower than the item's `min_price`. Three settings keep an item's market
prices in check:

- `min_price`: its price never goes below this. Make it what the item's
  materials cost, plus your margin (see
  [Prices from the market board][prices from the market board]). Every item
  priced from the market needs one before the site goes live: with
  `demo = false`, the build stops without it;
- `min_price_own_mats`: nor does its price with the buyer's own materials.
  Make it your margin on its own;
- `auto_price = false`: it always has the prices written here.

For example:

```toml
[[item]]
name = "Courtly Lover's Rapier"
category = "arms"
price = 380_000
price_own_mats = 90_000
min_price = 82_300
min_price_own_mats = 13_800
ready = "2d"
hq = true

[[item]]
name = "Semicircular Outdoor Stage"
category = "housing"
ready = "1w"
note = "Price depends on materials; ask me."
auto_price = false
```

The second item has no `price`, and `auto_price = false` keeps the market's
prices off it, so the page always shows "Ask" for it.

## Mistakes and going live

If something in `shop.toml` is wrong, the build stops and says exactly what to
fix.

`demo = false` under `[shop]` makes it the live site: there's no "sample shop"
notice, and the page never shows an example in place of your Discord name or
email. That's how it's set now. With `demo = true`, the page says it's a sample
shop, for trying the site out before your own details are in.

```toml
[shop]
# …
demo = false
```

Whether you're taking orders isn't in `shop.toml`. You open and close the shop
with `SHOP_STATUS` in `.env`, without a new release (see
[Settings and secrets][open, busy or closed]). Going live means putting your
real listings in, releasing them as `v1.0.0` (see [Releases][]), then opening
the shop.

## Your Discord name and email

Your Discord name and email aren't written in `shop.toml`. They come from
`.env` (`SHOP_DISCORD` and `SHOP_EMAIL`), so they stay out of the code and
GitHub; see [Settings and secrets][]. The page still shows them on its contact
card, as it has to. If one isn't set, a sample shop shows an example in its
place. With `demo = false`, as now, the page leaves it out instead, so the
live site never shows the examples.

The footer's links to your profiles work the same way. `[social]` reads them
from `.env` (`SHOP_DISCORD_PROFILE`, `SHOP_X_PROFILE` and
`SHOP_LODESTONE_PROFILE`), a sample shop links to its examples where one isn't
set, and the live site leaves that icon out.

[Adding items]: https://github.com/jaygtel/ffxivshop/wiki/Adding-items
[prices from the market board]: https://github.com/jaygtel/ffxivshop/wiki/Adding-items#prices-from-the-market-board
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[open, busy or closed]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#open-busy-or-closed
[Releases]: https://github.com/jaygtel/ffxivshop/wiki/Releases

[shop.toml]: https://github.com/jaygtel/ffxivshop/blob/main/shop.toml
