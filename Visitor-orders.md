A visitor's order is the items and how many of each, the note, the "I'll bring
the materials" tick, and their character's name, world and email. It's saved
in their own browser, so it survives a reload, and it stays there until they
send it.

## Sending an order

The order panel offers two ways to send it:

- **Send by email** sends the order to the orders service on your server,
  which emails it to you with a copy to the buyer (see
  [The orders service][the orders service]). It needs their character's name,
  world and email. The panel then shows "Order sent" and the order number,
  such as `AA-2611-7K3Q`, for 10 seconds, and goes back to an empty order. The
  items, the note and the tick go; the name, world and email stay for next
  time.
- **Copy for Discord** copies the order as a message, for the buyer to paste
  into a Discord message to you. Nothing is sent from the site. Without a
  Discord name in `.env`, the button says **Copy as a message** instead.

If an order can't be sent, the panel says so and suggests copying it for
Discord instead. To offer only the copy, set `send_by_email = false` under
`[contact]` in [`shop.toml`][shop.toml] (see [Editing the shop][]).

## The email

Each order reaches you as an email that looks like the order panel's slip,
with a plain-text copy for email programs that don't show it. It has the order
number, each item with how many and its price, the total, the character's name
and world, the buyer's email and note, and whether they'll bring the
materials. Its subject is like `Order AA-2611-7K3Q from Mira Ashwood
(Cerberus)`.

The buyer gets the same email as their copy. To answer them, reply to all, or
write to the email address in the order.

The orders service works the prices out again itself, from `shop.toml` and
this week's market prices, so the email always has the shop's own prices,
whatever the page sent.

## Keeping it to real orders

- A box that people can't see catches most bots: an order with it filled in
  is turned away.
- At most 3 orders an hour come from one visitor or go to one email address,
  and the shop takes at most 20 a day. Both can be changed (see
  [Settings and secrets][orders by email]).
- The note can be up to 200 characters, with no links in it.
- An order can have 1 to 999 of each item.

## Bringing the materials

When a buyer ticks "I'll bring the materials", the lower prices apply, and a
dashed box under the tick gives the rule: they must bring all the materials,
not just some, and if they can't, you'll use your own and charge the standard
price. The copied message and the email both say the buyer agrees to this.

## How long it's kept

It's kept for 12 hours after its last change, then cleared, unless they clear
it first. A small cookie, `ffxiv-shop.order-expires`, keeps the time: each
change sets it again for 12 hours (opening the page doesn't), and once the
browser has deleted it, the page clears the whole order. That happens when the
page is next opened, or within a minute if it's still open. The cookie holds
only that time, and the server ignores it.

**Clear order** empties the item list but keeps the note, the tick and the
buyer's details; those go when the 12 hours run out. Where a browser has
cookies turned off, the order is kept with no time limit.

## The code

How prices and "Ask" add up in the order total is on
[Editing the shop][ready times and prices].

- [`src/order.rs`][src/order.rs]: the order, saved in the browser, and the
  message it copies
- [`src/basket.rs`][src/basket.rs]: the sums and checks, which the orders
  service shares
- [`src/components/order_slip.rs`][src/components/order_slip.rs]: the order
  panel
- [`orders/`][orders/]: the orders service

[Editing the shop]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop
[ready times and prices]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop#ready-times-and-prices
[orders by email]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#orders-by-email
[the orders service]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-orders-service

[shop.toml]: https://github.com/jaygtel/ffxivshop/blob/main/shop.toml
[src/order.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/order.rs
[src/basket.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/basket.rs
[src/components/order_slip.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/components/order_slip.rs
[orders/]: https://github.com/jaygtel/ffxivshop/tree/main/orders
