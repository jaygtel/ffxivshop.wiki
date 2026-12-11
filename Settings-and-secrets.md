`.env` holds your shop details that shouldn't live in the shop's files,
whether the shop takes orders, the settings for orders by email, the contact
page, Tales From Eorzea and the Live page, and the project's secrets. Make it
from the template, [`.env.example`][.env.example], on your computer and on
the server, then fill in the values:

```sh
cp .env.example .env
```

It is:

- ignored by git (see [`.gitignore`][.gitignore]), so it never reaches GitHub,
  and
- ignored by Docker (see [`.dockerignore`][.dockerignore]), so it's never
  copied into an image.

## Shop details

`SHOP_DISCORD` and `SHOP_EMAIL` hold your Discord username and email. In
`.env` they look like this (with your own details):

```dotenv
SHOP_DISCORD=your.discord.name
SHOP_EMAIL=commissions@example.com
```

`shop.toml`, in your shop folder, reads them as
`${SHOP_DISCORD:-your.discord.name}` and
`${SHOP_EMAIL:-commissions@example.com}`: the value from `.env`, or the
example after `:-` when it isn't set. The sample shop's
[`shop.toml`][shop.toml] has them:

```toml
discord = "${SHOP_DISCORD:-your.discord.name}"
email = "${SHOP_EMAIL:-commissions@example.com}"
```

The icons in every page's footer link to your profiles, set the same way:
`SHOP_DISCORD_PROFILE` for your Discord profile (`https://discord.com/users/`
and your user ID), `SHOP_X_PROFILE` for your X profile and
`SHOP_LODESTONE_PROFILE` for your character's page on the Lodestone.
`shop.toml`'s `[social]` part reads them. Each needs a whole web address,
starting `https://`, and one left empty has no icon on the live site (see
[Site design][the footer]).

```dotenv
SHOP_DISCORD_PROFILE=https://discord.com/users/your-user-id
SHOP_X_PROFILE=https://x.com/your-handle
SHOP_LODESTONE_PROFILE=https://eu.finalfantasyxiv.com/lodestone/character/your-character-id/
```

When an example is used, a sample shop's notice says so. The live shop
(`demo = false`) never shows an example: it leaves out anything `.env`
doesn't set, and the browser's console names what was left out. Any
double-quoted value in `shop.toml` can work the same way, with a name of its
own that starts with `SHOP_`, as long as it's also passed to the orders
service under `environment:` in [`compose.yaml`][compose.yaml].

- These aren't secrets: every visitor sees them on the contact card and in
  the footer. Keeping them in `.env` keeps them out of the shop's files,
  GitHub and the images.
- Only names that start with `SHOP_` are read, and whatever they hold is
  published on the page. So never give a real secret a `SHOP_` name.
- They aren't built into the site. The orders service fills them in when it
  starts, with [`core/src/vars.rs`][core/src/vars.rs], and sends them to the
  page with the rest of the shop:
  - on the server, it's given them from `.env` (`environment:` in
    `compose.yaml`). After changing them, run `docker compose up -d` (see
    [Updating the site][]);
  - on your computer, the `orders service: save emails to files` task reads
    `.env` when it starts, so stop it and start it again after a change.

## Open, busy or closed

`SHOP_STATUS` says whether the shop takes orders: `open`, `busy` or `closed`.
`SHOP_STATUS_NOTE` is a line beside it, in your own words:

```dotenv
SHOP_STATUS=closed
SHOP_STATUS_NOTE=Back on 12 February
```

- Left empty, the shop is open, with no note. A status that isn't `open`,
  `busy` or `closed` counts as closed, so a mistake never opens the shop; the
  orders service's log says what was wrong.
- The footer of every page shows the status, with the note beside it. While
  the shop is busy, everything else works as usual.
- While it's closed, the wares and prices stay on show, but the **Add**
  buttons are hidden and the order panel says the shop is closed. The shop
  page starts with "Closed for orders." and your note, or "Please check back
  soon." without one, and the homepage's buttons say **Browse the Shop**
  instead of **Order Now**. The orders service turns orders away too, so
  nothing gets round the page. The contact page and Request a craft keep
  working.
- They aren't in `shop.toml`, so opening and closing the shop needs no new
  release and no change to the shop folder. On the server, change them in
  `.env` and run `docker compose up -d` (see [Updating the site][]). On your
  computer, stop the orders service's task and start it again.
- Like the shop details, every visitor sees them, and they reach the page the
  same way: the orders service reads them when it starts and sends them with
  the rest of the shop.

## Orders by email

These tell the orders service where to send the orders made with **Send by
email** (see [Visitor orders][]). They aren't secret either:

```dotenv
ORDER_EMAIL_FROM=shop@example.com
ORDER_EMAIL_TO=orders@example.com
```

- `ORDER_EMAIL_FROM` is the address orders come from. It must be on a domain,
  or have a sender signature, that you've confirmed in Postmark.
- `ORDER_EMAIL_TO` is where each order goes. It can be the same address.

Replying to an order answers the buyer: its Reply-To is the address they gave.
They get no copy of their own (see [Visitor orders][]).

These are optional:

| Setting | What it's for | Left out |
| --- | --- | --- |
| `POSTMARK_SMTP_PORT` | The port for Postmark: `2525` if your server's host blocks `587` | `587` |
| `ORDERS_PER_HOUR` | The most orders an hour from one visitor, or with one email address | `3` |
| `ORDERS_PER_DAY` | The most orders a day for the whole shop | `20` |

Until these and `POSTMARK_SERVER_TOKEN` (below) are set, the order panel says
sending by email isn't ready. They aren't built into the site: the orders
service reads them when it starts (`environment:` in `compose.yaml`). On the
server, run `docker compose up -d` after changing them, as for any change to
`.env`.

On your computer, the orders service only needs `ORDER_EMAIL_FROM` and
`ORDER_EMAIL_TO`: it saves each email to a file instead of sending it (see
[Trying orders by email][trying orders by email]).

## Messages from the contact page

These tell the orders service where to send the messages written on the
contact page (see [Visitor orders][messages from the contact page]):

```dotenv
CONTACT_EMAIL_FROM=support@example.com
CONTACT_EMAIL_TO=support@example.com
```

- `CONTACT_EMAIL_FROM` is the address messages come from, with the visitor's
  name beside it, such as "Mira Ashwood via Aether & Allure". It must be on a
  domain, or have a sender signature, that you've confirmed in Postmark.
- `CONTACT_EMAIL_TO` is where each message goes. It can be the same address.
- Replying to a message answers the visitor: its Reply-To is the address they
  gave. They get no copy of their message.

These are optional:

| Setting | What it's for | Left out |
| --- | --- | --- |
| `MESSAGES_PER_HOUR` | The most messages an hour from one visitor, or from one email address | `3` |
| `MESSAGES_PER_DAY` | The most messages a day for the whole site | `20` |

Messages are counted apart from orders. Until both addresses and
`POSTMARK_SERVER_TOKEN` (below) are set, the contact page says sending
messages isn't ready yet, while orders carry on as before. Like the order
settings, the orders service reads these when it starts, so on the server run
`docker compose up -d` after changing them. On your computer it only needs the
two addresses, and saves each message to a file.

## Tales From Eorzea

These tell the tales service how to read the tales from Ghost (see [Tales][]
and [Hosting on your server][the tales service]):

```dotenv
GHOST_CONTENT_API_KEY=your-content-api-key
GHOST_URL=
```

- `GHOST_CONTENT_API_KEY` is the Content API key of the Tales service
  integration in Ghost (Settings → Advanced → Integrations → Tales service).
  Until it's set, the Tales pages say the tales cannot be loaded, and the
  tales service's log says so.
- Ghost makes Content API keys safe to show in a browser, as they can only
  read what's published. This one stays on the server anyway: only the tales
  service's container is given it, when it starts, and it never goes into an
  image or the page.
- `GHOST_URL` is optional: where the tales service reads Ghost. Left out, it's
  Ghost's own container on the server, `http://aether-allure-ghost:2368`. On
  your computer, the "tales service" task reads Ghost through
  `https://cms.aetherandallure.com` instead (see
  [Developing in the dev container][trying the tales pages]).
- The tales service reads these when it starts, so on the server run
  `docker compose up -d` after changing them.

Ghost's own settings, such as its database passwords and its Postmark token,
aren't in this `.env`. They're in Ghost's own, in Ghost's folder (see
[Hosting on your server][ghost]).

## Tales From Eorzea: Live

These tell the tales service which YouTube channel the Live page shows, and
give it the key that reads it (see [Live][]):

```dotenv
YOUTUBE_CHANNEL=@yourchannel
YOUTUBE_API_KEY=your-api-key
```

- `YOUTUBE_CHANNEL` is the channel's handle, as YouTube shows it, with or
  without its `@`. To show a different channel, change it and run
  `docker compose up -d` on the server. Nothing is built again.
- `YOUTUBE_API_KEY` is a Google API key that may use the YouTube Data API v3.
  [Live][setting it up] says how to make one. It only reads what's public,
  but it's a secret all the same: only the tales service's container is
  given it, when it starts, and it never goes into an image or the page.
- Until both are set, the Live page shows sample content, and the tales
  service's log says so.
- The tales service reads these when it starts, so on the server run
  `docker compose up -d` after changing them.

## Secrets

The project has two secrets. `YOUTUBE_API_KEY` is described above.
`POSTMARK_SERVER_TOKEN` is the token the orders service signs in to Postmark
with, for orders and for the contact page's messages, used as both its user
name and its password. It's on the **API Tokens** tab of your server in
Postmark.

```dotenv
POSTMARK_SERVER_TOKEN=your-server-token
```

- Only the orders service's container is given the token, when it starts, and
  only the tales service's the key. Neither is ever a build argument, so
  neither goes into an image or the page.
- Never put passwords, tokens or keys in the shop folder or the code. If you
  add another secret later, put it in `.env` under a name that doesn't start
  with `SHOP_`, add its name (without the value) to `.env.example`, and pass
  it to the container that needs it under `environment:` in `compose.yaml`.
- `git status` should never list `.env`.

Your Cloudflare Origin certificate and its private key belong with Traefik's
own config. Never copy them into this repository.

[Updating the site]: https://github.com/jaygtel/ffxivshop/wiki/Updating-the-site
[the footer]: https://github.com/jaygtel/ffxivshop/wiki/Site-design#the-footer
[Visitor orders]: https://github.com/jaygtel/ffxivshop/wiki/Visitor-orders
[trying orders by email]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#trying-orders-by-email
[messages from the contact page]: https://github.com/jaygtel/ffxivshop/wiki/Visitor-orders#messages-from-the-contact-page
[Tales]: https://github.com/jaygtel/ffxivshop/wiki/Tales
[Live]: https://github.com/jaygtel/ffxivshop/wiki/Live
[setting it up]: https://github.com/jaygtel/ffxivshop/wiki/Live#setting-it-up
[the tales service]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-tales-service
[ghost]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#ghost
[trying the tales pages]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#trying-the-tales-pages

[.env.example]: https://github.com/jaygtel/ffxivshop/blob/main/.env.example
[.gitignore]: https://github.com/jaygtel/ffxivshop/blob/main/.gitignore
[.dockerignore]: https://github.com/jaygtel/ffxivshop/blob/main/.dockerignore
[shop.toml]: https://github.com/jaygtel/ffxivshop/blob/main/core/tests/sample-shop/shop.toml
[compose.yaml]: https://github.com/jaygtel/ffxivshop/blob/main/compose.yaml
[core/src/vars.rs]: https://github.com/jaygtel/ffxivshop/blob/main/core/src/vars.rs
