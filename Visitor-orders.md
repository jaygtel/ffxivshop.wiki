A visitor's order (the items, the note, the "I'll bring the materials" tick and
their character name) is saved in their own browser, so it survives a reload.
It's never sent to the server.

It's kept for 12 hours after its last change, then cleared, unless they clear
it first. A small cookie, `ffxiv-shop.order-expires`, keeps the time: each
change sets it again for 12 hours (opening the page doesn't), and once the
browser has deleted it, the page clears the whole order. That happens when the
page is next opened, or within a minute if it's still open. The cookie holds
only that time, and the server ignores it.

**Clear order** empties the item list but keeps the note, tick and name; those
go when the 12 hours run out. Where a browser has cookies turned off, the order
is kept with no time limit.

How prices and "Ask" add up in the order total is on
[Editing the shop][ready times and prices]. The code for this is in
[`src/order.rs`][src/order.rs].

[ready times and prices]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop#ready-times-and-prices

[src/order.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/order.rs
