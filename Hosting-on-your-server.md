The site runs on your server in Docker containers, behind your Traefik:

```text
browser ─HTTPS─▶ Cloudflare ─HTTPS─▶ Traefik (websecure) ─HTTP─▶ aether-allure-site:8080
```

Traefik handles HTTPS with your Cloudflare Origin certificate, as it does for
your other sites. Nothing in this project requests, renews or stores
certificates. The server runs the images GitHub builds for each published
release, pulled from Docker Hub (see [Releases][]). It never builds anything
or keeps a copy of the repository, so it only needs Docker and curl. There are
three containers:

- **the site** (`aether-allure-site`): nginx serving the built site (see
  [The container][the container]);
- **the prices service** (`aether-allure-prices`): works out the prices from
  the market board every week (see [The prices service][the prices service]);
- **the orders service** (`aether-allure-orders`): emails the orders sent with
  **Send by email**, and the messages sent from the contact page (see
  [The orders service][the orders service]).

Only the site joins Traefik's network. The other two stay on the project's own
network, which Compose makes, so nothing outside can reach them.

## What you need

- Docker Engine with the Compose plugin, and curl, on the server
- Traefik with a file provider (dynamic YAML files), your Origin certificate on
  the `websecure` entry point, and the `traefik_proxy` Docker network
- In Cloudflare, for aetherandallure.com:
  - DNS records for `aetherandallure.com` (and `www`, which redirects to it)
    pointing at the server, proxied (orange cloud)
  - SSL/TLS encryption mode set to **Full (strict)**
  - **Always Use HTTPS** turned on (SSL/TLS → Edge Certificates), so
    `http://` visits are redirected before they reach your server
- An Origin certificate that covers `aetherandallure.com` and
  `*.aetherandallure.com`. If the one Traefik serves was made for a different
  domain, create one for this domain in Cloudflare (SSL/TLS → Origin Server)
  and add it to the `tls.certificates` list in your Traefik config, next to the
  existing one. Traefik picks the right certificate for each domain itself.
- For orders by email and the contact page, a [Postmark][Postmark] account
  with:
  - a server, and its server token (see [Settings and secrets][secrets]);
  - your domain, or sender signatures for the addresses orders and messages
    come from, confirmed in Postmark;
  - the server able to connect out to Postmark on port 587, or on 2525 if your
    host blocks 587 (set `POSTMARK_SMTP_PORT=2525` in `.env`).

## First deploy

The server keeps no copy of the repository: it runs the images of a published
release (see [Releases][]). Make a folder for the shop, and download the
release's `compose.yaml` and the template for `.env`, here from `v1.0.0` (the
[Releases page][releases page] lists them):

```sh
mkdir -p /srv/aether-allure
cd /srv/aether-allure
curl -fsSLO https://github.com/jaygtel/ffxivshop/releases/download/v1.0.0/compose.yaml
curl -fsSL -o .env https://raw.githubusercontent.com/jaygtel/ffxivshop/v1.0.0/.env.example
chmod 600 .env
```

Fill in your details and the email settings in `.env` (see
[Settings and secrets][]). Until you're ready to take orders, set
`SHOP_STATUS=closed` there too (see
[Settings and secrets][open, busy or closed]). Then start it:

```sh
docker compose up -d
```

Docker pulls the three images from Docker Hub and starts them. Nothing is
built on the server. If SHOP_DISCORD or SHOP_EMAIL isn't set in `.env`, a
sample shop (`demo = true`) shows the example from [`shop.toml`][shop.toml] in
its place, and a live shop (`demo = false`) leaves it out. Either way, the
site's log says which: fill them in in `.env` and run `docker compose up -d`
again.

The site's container joins your existing `traefik_proxy` network and publishes
no ports on the server; Traefik reaches it by name through Docker's DNS (this
is set up in [`compose.yaml`][compose.yaml]). Then give Traefik the route by
copying the dynamic config from the release into the folder its file
provider reads:

```sh
curl -fsSL -o /path/to/traefik/dynamic/aether-allure.yml https://raw.githubusercontent.com/jaygtel/ffxivshop/v1.0.0/deploy/traefik/aether-allure.yml
```

Traefik loads it straight away if the file provider has `watch: true`;
otherwise restart Traefik. To check:

```sh
docker compose ps            # the site's STATUS should end in (healthy)
curl -I https://aetherandallure.com
docker compose logs site     # which shop details the page was given
docker compose logs prices   # the prices it worked out
docker compose logs orders   # should say it's taking orders and messages
```

If Traefik answers with "Bad Gateway", check that the site can be reached by
name on the network:

```sh
docker run --rm --network traefik_proxy busybox wget -qO- http://aether-allure-site:8080/ | head -3
```

Later changes go live as described in [Updating the site][].

## The Traefik config

[`deploy/traefik/aether-allure.yml`][deploy/traefik/aether-allure.yml] sets up:

- `aetherandallure.com` on `websecure`, sent to the container at
  `http://aether-allure-site:8080`
- `www.aetherandallure.com`, permanently redirected to
  `https://aetherandallure.com` (keeping the rest of the address)

Both routers have `tls: {}` and no `certResolver`, so Traefik serves the
certificate it already has and never contacts Let's Encrypt. If your HTTPS
entry point has a different name, change `websecure` in the file.

## The container

- nginx (`nginx/nginx-unprivileged`, Alpine, at the version on the `site`
  stage's `FROM` line in the [`Dockerfile`][Dockerfile]), set up by
  [`deploy/nginx.conf`][deploy/nginx.conf]
- Runs as a non-root user, with a read-only filesystem and no Linux
  capabilities
- Listens on port 8080 inside the container only. No ports are published on
  the server: it's reachable just from the `traefik_proxy` network
- Serves the site at each page's address (`/`, `/shop` and `/contact`), and
  "not found" for any address that isn't a page or one of the site's files
- Browsers keep the build files with hashed names (`.wasm`, `.js`, `.css`) for
  a year and check everything else, including the page itself, on every visit,
  so changes show up straight away
- Serves `/prices.json` from the prices service's volume. Until that file
  exists, the site uses the prices in `shop.toml`
- Each time it starts, writes your Discord name and email, and whether the
  shop is open, from `.env` into `/details.json` (with
  [`deploy/details.sh`][deploy/details.sh]), and serves it. The page fills
  them in from it when it opens (see [Settings and secrets][])
- Passes `/api/order` and `/api/contact` on to the orders service. If that's
  down, an order or a message gets an error, and the page says it could not
  be sent
- Lets other sites load the fonts, so the emails can use them
- Has a health check, and its logs are capped at 30 MB

## The prices service

`aether-allure-prices` keeps the site's prices in step with the market board
(see [Prices from the market board][prices from the market board]). It needs
nothing set up.

- Runs shop-tools when it starts, so after every update, then every 7 days.
  Change the `7` in [`compose.yaml`][compose.yaml] to `1` for daily prices
- Writes `prices.json` to the `prices` volume, which the site serves. If a run
  fails, it tries again an hour later, and the site keeps the last prices
- Runs as a non-root user with a read-only filesystem, and only reaches out to
  Universalis and GitHub (for Teamcraft's recipes)
- `docker compose logs prices` shows what it did

## The orders service

`aether-allure-orders` takes the orders sent with **Send by email** (see
[Visitor orders][]), which the site's nginx passes on to it. It emails each one
through Postmark to your `ORDER_EMAIL_TO`, from your `ORDER_EMAIL_FROM`, with
replies going to the buyer. Then it tells the page the order's number.

It takes the contact page's messages the same way (see
[Messages from the contact page][messages from the contact page]), and emails
each one to your `CONTACT_EMAIL_TO`, from your `CONTACT_EMAIL_FROM`, with
replies going to the visitor.

- Its settings come from `.env` (see [Settings and secrets][orders by email]).
  Until they're set, the order panel says sending by email isn't ready, and
  the contact page says the same of messages. Orders and messages are each
  ready once their own addresses are set
- While the shop is closed (`SHOP_STATUS`, see
  [Settings and secrets][open, busy or closed]), it turns orders away, and
  its log says so when it starts. Messages still go through
- It's the only container given the Postmark token, and only when it starts
- Reads this week's prices from the `prices` volume, so the email has the
  prices the order panel showed
- Counts orders and messages in memory for their limits, so the counts start
  again when it restarts
- Runs as a non-root user with a read-only filesystem, and only reaches out to
  Postmark
- `docker compose logs orders` shows each order and message it sent, and any
  it turned away

Two things about Postmark:

- While your Postmark account is waiting for approval, Postmark only sends to
  addresses on your own domain, so try it with one of those.
- Each order and each message is one email, and counts towards your
  Postmark plan.

[Releases]: https://github.com/jaygtel/ffxivshop/wiki/Releases
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[open, busy or closed]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#open-busy-or-closed
[secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#secrets
[orders by email]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#orders-by-email
[Updating the site]: https://github.com/jaygtel/ffxivshop/wiki/Updating-the-site
[Visitor orders]: https://github.com/jaygtel/ffxivshop/wiki/Visitor-orders
[messages from the contact page]: https://github.com/jaygtel/ffxivshop/wiki/Visitor-orders#messages-from-the-contact-page
[prices from the market board]: https://github.com/jaygtel/ffxivshop/wiki/Adding-items#prices-from-the-market-board
[the container]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-container
[the prices service]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-prices-service
[the orders service]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-orders-service

[shop.toml]: https://github.com/jaygtel/ffxivshop/blob/main/shop.toml
[compose.yaml]: https://github.com/jaygtel/ffxivshop/blob/main/compose.yaml
[deploy/traefik/aether-allure.yml]: https://github.com/jaygtel/ffxivshop/blob/main/deploy/traefik/aether-allure.yml
[Dockerfile]: https://github.com/jaygtel/ffxivshop/blob/main/Dockerfile
[deploy/nginx.conf]: https://github.com/jaygtel/ffxivshop/blob/main/deploy/nginx.conf
[deploy/details.sh]: https://github.com/jaygtel/ffxivshop/blob/main/deploy/details.sh

[Postmark]: https://postmarkapp.com
[releases page]: https://github.com/jaygtel/ffxivshop/releases
