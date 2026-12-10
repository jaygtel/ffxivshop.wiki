- Item names link to the official **[Eorzea Database][Eorzea Database]** on
  The Lodestone (`lodestone = "eu"` in your shop folder's `shop.toml`; `na`,
  `fr`, `de` and `jp` also work).
- Hovering a link shows Square Enix's official Eorzea Database tooltip
  (`tooltips = false` turns this off).
- Item icons are loaded from [XIVAPI][XIVAPI] (`icons = false` shows the drawn
  category symbols instead).
- [`shop-tools`][tools/] looks items up in [FFXIV Teamcraft][FFXIV Teamcraft]'s
  game data and [Asvel's Eorzea Database ID list][Asvel].

All three settings are in the `[shop]` part of `shop.toml`, as in the sample
shop's [`shop.toml`][shop.toml]:

```toml
lodestone = "eu"                         # which Lodestone the item links open: na, eu, fr, de or jp
icons = true                             # item icons, loaded from XIVAPI
tooltips = true                          # Square Enix's Eorzea Database hover tooltips
```

Each item's Eorzea Database ID and icon are in its own file in the shop
folder, which shop-tools writes. To look up new items with shop-tools, see
[Adding items][].

The item names, data, icons and tooltips are Square Enix's, and the data
shop-tools downloads comes with its own terms: see [License and credits][].

[Adding items]: https://github.com/jaygtel/ffxivshop/wiki/Adding-items
[License and credits]: https://github.com/jaygtel/ffxivshop/wiki/License-and-credits

[shop.toml]: https://github.com/jaygtel/ffxivshop/blob/main/core/tests/sample-shop/shop.toml
[tools/]: https://github.com/jaygtel/ffxivshop/tree/main/tools

[Eorzea Database]: https://eu.finalfantasyxiv.com/lodestone/playguide/db/
[XIVAPI]: https://v2.xivapi.com
[FFXIV Teamcraft]: https://github.com/ffxiv-teamcraft/ffxiv-teamcraft
[Asvel]: https://github.com/Asvel/ffxiv-lodestone-item-id
