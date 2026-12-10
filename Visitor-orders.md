A visitor's order is the items and how many of each, the note, the "I'll bring
the materials" tick, and their character's name, world and email. It's saved
in their own browser, so it survives a reload, and it stays there until they
send it.

## Sending an order

The order panel offers two ways to send it:

- **Send by email** sends the order to the orders service on your server,
  which emails it to you (see [The orders service][the orders service]). It
  needs their character's name, world and email. The panel then shows "Order
  sent", the order number, such as `AA-2611-7K3Q`, and that you'll reply to
  their email, for 10 seconds, and goes back to an empty order. The items,
  the note and the tick go; the name, world and email stay for next time.
- **Copy for Discord** copies the order as a message, for the buyer to paste
  into a Discord message to you. Nothing is sent from the site. Without a
  Discord name in `.env`, the button says **Copy as a message** instead.

If an order can't be sent, the panel says so and suggests copying it for
Discord instead. To offer only the copy, set `send_by_email = false` under
`[contact]` in your shop folder's `shop.toml` (see [Editing the shop][]).

## How many

Gear is ordered one at a time, up to 999 of an item, with the **−** and
**+** buttons. An item that stacks, such as a meal or a potion, is priced
for one, with "each" under its price, and an order can hold up to 9,999 of
it:

- when one craft makes several, the item is ordered in whole crafts. An item
  made 3 at a time says "each · sold in 3s", and **−** and **+** move by 3;
- the number can be typed as well. It's rounded up to the next whole craft
  when the buyer leaves the box, and the buyer gets, and pays for, the number
  the box then shows;
- a line for more than one of the game's stacks (more than 999 of most
  items) shows "Ask" in place of an amount, as that's a price to agree.

## While the shop is closed

While the shop is closed (`SHOP_STATUS=closed`, see
[Settings and secrets][open, busy or closed]), visitors can still look through
the wares and prices, but there's no **Add**, and the order panel says the
shop is closed and points to Request a craft and the contact page. An order
already saved in their browser stays there for when you open again. The orders
service turns away any order sent anyway, such as from a page opened before
you closed. Messages from the contact page still go through.

## The email

Each order reaches you as an email that looks like the order panel's slip,
with a plain-text copy for email programs that don't show it. It has the order
number, each item with how many and its price, the total, the character's name
and world, the buyer's email and note, and whether they'll bring the
materials. Its subject is like `Order AA-2611-7K3Q from Mira Ashwood
(Cerberus)`.

The buyer gets no copy: nobody has confirmed the address they gave, so the
site sends nothing to it. To answer them, reply to the email. Its Reply-To is
their address, and your reply carries the receipt, so that's their copy. A
buyer who wants a copy straight away can use **Copy for Discord** before they
send the order.

The orders service prices every order itself, from the same shop it sent
the page, so the email always has the shop's own prices, whatever the page
sent. Its **Page** row names the version of the shop the buyer's page
showed, for finding the orders sent from one.

A price can change while a page is open. If the price of something in the
order isn't what the buyer's page showed, or an item has gone, the order
isn't sent: the page loads the shop again, keeps the order, and asks the
buyer to check it and send it again.

## Keeping it to real orders

- A box that people can't see catches most bots: an order with it filled in
  is turned away.
- At most 3 orders an hour come from one visitor or with one email address,
  and the shop takes at most 20 a day. Both can be changed (see
  [Settings and secrets][orders by email]).
- The note can be up to 200 characters, with no links in it.
- An order can have up to 999 of each item, or 9,999 of one that stacks (see
  [How many][how many]).

## Bringing the materials

When a buyer ticks "I'll bring the materials", the lower prices apply, and a
dashed box under the tick gives the rule: they must bring every material
except the crystals, which you supply, and if they can't bring them all,
you'll use your own and charge the standard price. The copied message and
the email both say the buyer agrees to this.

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

## Messages from the contact page

The contact page, aetherandallure.com/contact, has a form for anything else a
visitor wants to ask: their name, their email, a subject and a message of up
to 2,000 characters. For orders, it points them to the shop.

- **Send message** sends it to the orders service on your server, which
  emails it to you (see [The orders service][the orders service]). It comes
  from your `CONTACT_EMAIL_FROM` with the visitor's name beside it, such as
  "Mira Ashwood via Aether & Allure", and goes to your `CONTACT_EMAIL_TO` (see
  [Settings and secrets][messages settings]). Its subject is the one the
  visitor wrote.
- Replying to it answers the visitor: its Reply-To is the address they gave.
  They get no copy, so nobody can use the form to email someone else.
- The email looks like the order receipt, with a plain-text copy. It holds
  the visitor's name and email, when they sent it, the subject, and the
  message with its paragraphs and line breaks. Links in the message are fine,
  as it only goes to you.
- The page shows one problem at a time, such as a missing subject, and moves
  the cursor to the box to put right. Once the message has gone, it says so
  and offers to write another, keeping the name and email.
- What the visitor types lasts while they move around the site, so looking
  something up in the shop loses nothing. It isn't saved in the browser, so a
  reload clears it.
- The same kind of hidden box as the order panel's turns bots away. At most 3
  messages an hour come from one visitor or one email address, and the site
  takes at most 20 a day, counted apart from orders.
- If a message can't be sent, or sending isn't set up yet, the page says so
  and names the other ways to reach you: Discord and email, from `.env`.

## The code

How prices and "Ask" add up in the order total is on
[Editing the shop][ready times and prices].

- [`src/order.rs`][src/order.rs]: the order, saved in the browser, and the
  message it copies
- [`core/src/basket.rs`][core/src/basket.rs] (in shop-core): the sums and
  checks, which the orders service uses too
- [`src/components/order_slip.rs`][src/components/order_slip.rs]: the order
  panel
- [`core/src/message.rs`][core/src/message.rs] (in shop-core): a message from
  the contact page and its checks, which the orders service uses too
- [`src/pages/contact.rs`][src/pages/contact.rs]: the contact page
- [`orders/`][orders/]: the orders service, with the receipt in
  [`receipt.rs`][orders/src/receipt.rs], the message's email in
  [`letter.rs`][orders/src/letter.rs], and what both share in
  [`look.rs`][orders/src/look.rs]

[Editing the shop]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop
[ready times and prices]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop#ready-times-and-prices
[orders by email]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#orders-by-email
[open, busy or closed]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#open-busy-or-closed
[messages settings]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#messages-from-the-contact-page
[the orders service]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-orders-service
[how many]: https://github.com/jaygtel/ffxivshop/wiki/Visitor-orders#how-many

[src/order.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/order.rs
[core/src/basket.rs]: https://github.com/jaygtel/ffxivshop/blob/main/core/src/basket.rs
[src/components/order_slip.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/components/order_slip.rs
[core/src/message.rs]: https://github.com/jaygtel/ffxivshop/blob/main/core/src/message.rs
[src/pages/contact.rs]: https://github.com/jaygtel/ffxivshop/blob/main/src/pages/contact.rs
[orders/]: https://github.com/jaygtel/ffxivshop/tree/main/orders
[orders/src/receipt.rs]: https://github.com/jaygtel/ffxivshop/blob/main/orders/src/receipt.rs
[orders/src/letter.rs]: https://github.com/jaygtel/ffxivshop/blob/main/orders/src/letter.rs
[orders/src/look.rs]: https://github.com/jaygtel/ffxivshop/blob/main/orders/src/look.rs
