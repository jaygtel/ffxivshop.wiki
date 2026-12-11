The site runs on your server in Docker containers, behind your Traefik:

```text
browser ─HTTPS─▶ Cloudflare ─HTTPS─▶ Traefik (websecure) ─HTTP─▶ aether-allure-site:8080
```

Traefik handles HTTPS with your Cloudflare Origin certificate, as it does for
your other sites. Nothing in this project requests, renews or stores
certificates. The server runs the images GitHub builds for each published
release, pulled from Docker Hub (see [Releases][]). It never builds anything
or keeps a copy of the repository, so it only needs Docker and curl. There are
four containers:

- **the site** (`aether-allure-site`): nginx serving the built site (see
  [The container][the container]);
- **the prices service** (`aether-allure-prices`): builds the shop's item
  files, and works out their prices from the market board every week (see
  [The prices service][the prices service]);
- **the orders service** (`aether-allure-orders`): reads your shop folder and
  sends the shop to the page, and emails the orders sent with **Send by
  email** and the messages sent from the contact page (see
  [The orders service][the orders service]);
- **the tales service** (`aether-allure-tales`): reads Tales From Eorzea from
  Ghost for the site's Tales pages, and a YouTube channel's livestreams for
  its Live page (see [The tales service][the tales service]).

The site joins Traefik's network, so Traefik can reach it. The tales service
joins it too, but only to reach Ghost: Traefik has no route to it. The prices
and orders services stay on the project's own network, which Compose makes,
so nothing outside can reach them.

The shop itself isn't in the images. It's your shop folder, `shop-data/`,
which sits on the server beside [`compose.yaml`][compose.yaml] and `.env`
(see [The shop folder][the shop folder]).

Ghost, where you write the tales, runs beside them with its database, as a
Compose project of its own (see [Ghost][ghost]).

## What you need

- Docker Engine with the Compose plugin, and curl, on the server
- Your shop folder, made and checked on your computer (see
  [Editing the shop][] and [Adding items][])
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
- For Tales From Eorzea, Ghost and its database, set up as described in
  [Ghost][ghost], with a proxied `cms` DNS record in Cloudflare and a Postmark
  server of their own for Ghost's emails.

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
[Settings and secrets][open, busy or closed]).

Then copy your shop folder up. From the project folder on your computer:

```sh
scp -r shop-data you@your-server:/srv/aether-allure/
```

Back on the server, let the services use it (see
[The shop folder][the shop folder]), then start everything:

```sh
sudo chgrp -R 10001 shop-data
sudo chmod -R g+rwX,o+rX shop-data
sudo find shop-data -type d -exec chmod g+s {} +
docker compose up -d
```

Docker pulls the four images from Docker Hub and starts them. Nothing is
built on the server. If SHOP_DISCORD, SHOP_EMAIL or one of the footer's
profile links (SHOP_DISCORD_PROFILE, SHOP_X_PROFILE and
SHOP_LODESTONE_PROFILE) isn't set in `.env`, a sample shop (`demo = true`)
shows the example from `shop.toml` in its place, and a live shop
(`demo = false`) leaves it out: fill them in in `.env` and run
`docker compose up -d` again. Until `GHOST_CONTENT_API_KEY` is set, the
Tales pages say the tales cannot be loaded, and the tales service's log says
why (see [Settings and secrets][tales settings]).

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
docker compose ps            # the site's, orders' and tales' STATUS should end in (healthy)
curl -I https://aetherandallure.com
docker compose logs prices   # the item files it built and the prices it worked out
docker compose logs orders   # how many items are on sale, and that it's taking orders and messages
docker compose logs tales    # should say it's answering the Tales pages
```

If Traefik answers with "Bad Gateway", check that the site can be reached by
name on the network:

```sh
docker run --rm --network traefik_proxy busybox wget -qO- http://aether-allure-site:8080/ | head -3
```

Later changes go live as described in [Updating the site][].

## The shop folder

`shop-data/` is the live shop: `shop.toml` (the shop's settings),
`stock.toml` (what's on sale) and a file for each item under `stock/` (see
[Editing the shop][]). The prices, orders and tales services each have it
mounted at `/shop-data`. Only the prices service can write to it, and it only
writes the item files. Nothing in the folder reaches an image or GitHub.

- The three services run as different users (10001 for prices, 10002 for
  orders, 10003 for tales), and your own account copies `stock.toml` in. So
  the folder has to let user 10001 write in it, your account write
  `stock.toml` and `shop.toml`, and everyone read it. The three commands
  under [First deploy][first deploy] are one way: they give the folder to
  group 10001, let that group write and everyone read, and make new files
  and folders keep the group.
- After the first copy, only `stock.toml` goes up, and nothing needs
  restarting. `shop.toml` is edited on the server and needs a restart (see
  [Copying it to the server][copying it to the server]).
- If the folder is missing when the containers start, Docker makes an empty
  one, and the orders and tales services can't start without `shop.toml`.
  Docker's folder belongs to root, so your own account can't copy into it.
  Stop the three services and remove it (`rmdir` only removes a folder with
  nothing in it):

  ```sh
  docker compose stop prices orders tales
  sudo rmdir shop-data
  ```

  Then copy your folder up, let the services use it and start everything,
  with the commands under [First deploy][first deploy].

### Backing it up

The folder is the live shop and has no history of its own, so put it in the
server's backups. A copy of it is a whole backup:

```sh
sudo tar -czpf shop-data-backup.tar.gz shop-data
```

To put one back, stop the three services, unpack it and start them again:

```sh
docker compose stop prices orders tales
sudo tar -xzpf shop-data-backup.tar.gz
docker compose start prices orders tales
```

## The Traefik config

[`deploy/traefik/aether-allure.yml`][deploy/traefik/aether-allure.yml] sets up:

- `aetherandallure.com` on `websecure`, sent to the container at
  `http://aether-allure-site:8080`
- `www.aetherandallure.com`, permanently redirected to
  `https://aetherandallure.com` (keeping the rest of the address)

Both routers have `tls: {}` and no `certResolver`, so Traefik serves the
certificate it already has and never contacts Let's Encrypt. If your HTTPS
entry point has a different name, change `websecure` in the file.

Ghost's routes, for `cms.aetherandallure.com`, are in a file of their own,
[`deploy/traefik/cms.yml`][deploy/traefik/cms.yml] (see [Ghost][ghost]).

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
- Holds nothing about the shop and is given no settings. The page asks the
  orders service for the shop each time it opens
- Passes `/api/shop`, `/api/order` and `/api/contact` on to the orders
  service. If that's down, the page says the shop cannot be loaded
- Passes `/tales`, each tale's page (`/tales/<slug>`), their pictures and
  `/api/tales/` on to the tales service, which says for itself how long
  browsers keep what it sends. If that's down, the Tales pages say the tales
  cannot be loaded, answered as 503 so search engines come back later
- Lets other sites load the fonts, so the emails can use them
- Has a health check, and its logs are capped at 30 MB

## The prices service

`aether-allure-prices` keeps the shop folder's item files: their details
from the game, and their prices from the market board (see
[Prices from the market board][prices from the market board]). It needs
nothing set up beyond the folder.

- Runs shop-tools when it starts, so after every update, then every 7 days:
  it brings every item's file up to date with the game's data and works out
  its prices. Change the `7` in [`compose.yaml`][compose.yaml] to `1` for
  daily prices
- In between, looks at `stock.toml` every minute, and builds and prices the
  file of any new item straight away
- Writes the item files under `stock/`, and nothing else in the folder. If a
  run fails, it tries again an hour later, and the shop keeps the prices it
  has
- Runs as a non-root user with a read-only filesystem apart from the shop
  folder, and only reaches out to Universalis and GitHub (for Teamcraft's
  item data and recipes)
- `docker compose logs prices` shows what it did

## The orders service

`aether-allure-orders` is the shop's backend. It reads your shop folder and
answers the page with the shop: your details, and everything on sale with
its prices.

It also takes the orders sent with **Send by email** (see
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
- Reads the shop folder when it starts, and again within a minute of a
  change to `stock.toml` or an item file. `shop.toml` and `.env` are read
  only when it starts. If a new `stock.toml` has a mistake, it keeps the shop
  it has, and its log says what to fix, then says when the folder can be
  used again (see [Editing the shop][mistakes and going live])
- Prices each order from the same shop it sent the page, so the email has the
  prices the order panel showed. An order from a page whose prices have
  changed since isn't sent: the page loads the shop again and asks the buyer
  to check the order
- Has a health check, which shows in `docker compose ps` when it has stopped
  answering
- Counts orders and messages in memory for their limits, so the counts start
  again when it restarts
- Runs as a non-root user with a read-only filesystem, and only reaches out to
  Postmark
- `docker compose logs orders` shows the shop each time it's loaded, each
  order and message it sent, and any it turned away

Two things about Postmark:

- While your Postmark account is waiting for approval, Postmark only sends to
  addresses on your own domain, so try it with one of those.
- Each order and each message is one email, and counts towards your
  Postmark plan.

## The tales service

`aether-allure-tales` gives the site its Tales pages (see [Tales][]). It reads
the published tales from Ghost's Content API and cleans them. Then it answers
the cards and tales the pages show, and their pictures, which the site's nginx
passes on to it. It also writes each Tales page's own title, description and
link-preview tags into the site's `index.html`, so a shared tale shows its own
title, summary and picture.

It also gives the Live page what it shows (see [Live][]): the stream that's
live, coming next or newest, the channel's own playlists and its Shorts, read
from YouTube's Data API.

- Its settings come from `.env` (see [Settings and secrets][tales settings]).
  Until `GHOST_CONTENT_API_KEY` is set, the Tales pages say the tales cannot
  be loaded
- It's the only container given the key
- The Live page's settings are in `.env` too (see
  [Settings and secrets][live settings]). Until `YOUTUBE_CHANNEL` and
  `YOUTUBE_API_KEY` are both set, the Live page shows sample content. It's
  the only container given that key as well
- Keeps the stream that leads the Live page for a minute, and the channel,
  its playlists and its Shorts for a quarter of an hour. If YouTube can't be
  reached, it keeps showing what it last read, for up to a day
- Reads the shop's name and the site's address from `shop.toml` in the shop
  folder when it starts, and nothing else there
- Reaches Ghost by name on the `traefik_proxy` network, at
  `http://aether-allure-ghost:2368`. Traefik has no route to it, so nothing
  reaches it from outside
- Keeps each answer from Ghost for a minute, so a tale shows up, changes or
  goes within a minute of publishing, editing or unpublishing it. If Ghost
  can't be reached, it keeps showing what it last read, for up to a day
- Only asks Ghost for tales it knows are published, so mistyped addresses
  never count against Ghost's limit on failed requests
- Browsers keep the pictures for a year, as a picture's address changes
  whenever the picture does. They check the cards and tales on every visit.
  Those answers say `X-Robots-Tag: noindex`, and the pages carry their own
  canonical address, so search engines list the pages instead
- Runs as a non-root user with a read-only filesystem, and only reaches out to
  Ghost and to YouTube's Data API
- `docker compose logs tales` shows when it couldn't read the tales or the
  livestreams, and why, and whether the Live page is showing the sample

## Ghost

You write Tales From Eorzea in Ghost, at `https://cms.aetherandallure.com/ghost`
(see [Tales][]). Ghost and its MySQL database run as a Compose project of their
own, from [`deploy/ghost/`][deploy/ghost], apart from the shop's releases, the
way Traefik is:

```text
browser ─HTTPS─▶ Cloudflare ─HTTPS─▶ Traefik (websecure) ─HTTP─▶ aether-allure-ghost:2368
```

Traefik only lets Ghost's editor, previews and uploads through (see
[`deploy/traefik/cms.yml`][deploy/traefik/cms.yml]). Every other address on
cms.aetherandallure.com goes to aetherandallure.com/tales, and an address with
one part, such as `/the-first-tale/`, to that tale's page, so Ghost's own
website never shows. Every answer from cms.aetherandallure.com says
`X-Robots-Tag: noindex, nofollow`, so search engines leave it out.

### Setting it up

1. In Postmark, make a server for Ghost (Tales CMS, say) and turn on SMTP for
   its transactional stream. Ghost signs in with that server's Server Token,
   from its API Tokens tab.
2. In Cloudflare, add a `cms` DNS record, a CNAME to `aetherandallure.com`,
   proxied. Then add a Cache Rule (Caching → Cache Rules) for Hostname equals
   `cms.aetherandallure.com`, set to Bypass cache, so Cloudflare never keeps a
   copy of anything from Ghost, such as the files behind its access code.
3. Make Ghost's folder and its `.env`:

   ```sh
   mkdir -p /opt/docker/tales
   cd /opt/docker/tales
   curl -fsSLO https://raw.githubusercontent.com/jaygtel/ffxivshop/main/deploy/ghost/compose.yaml
   curl -fsSL -o .env https://raw.githubusercontent.com/jaygtel/ffxivshop/main/deploy/ghost/.env.example
   chmod 600 .env
   ```

   Fill in `.env` as its comments say: two long random passwords for the
   database (`openssl rand -hex 32` makes one), the Server Token in both
   `GHOST_SMTP_USER` and `GHOST_SMTP_PASS`, and `GHOST_MAIL_FROM`, the sender
   of Ghost's emails, on a domain you've confirmed in Postmark. MySQL only
   reads the passwords when it first sets up, so keep a copy of `.env` with
   your backups.
4. Start it. The first start sets up the database, which takes a minute or
   two:

   ```sh
   docker compose up -d
   docker compose ps     # both should end in (healthy)
   ```

5. Give Traefik Ghost's routes:

   ```sh
   curl -fsSL -o /path/to/traefik/dynamic/cms.yml https://raw.githubusercontent.com/jaygtel/ffxivshop/main/deploy/traefik/cms.yml
   ```

6. Open `https://cms.aetherandallure.com/ghost` straight away and make your
   account. Until you do, anyone who opens it can.

### Ghost's settings

Once you're signed in, change these in Ghost's settings (Ghost's own choice in
brackets):

- **Site timezone:** Europe/London (UTC), so each tale's date is the day it
  went out in London.
- **Membership → Access:** make the site private, with an access code only
  you know (public). Previews of tales then ask for the code, and the editor
  enters it for you. Let nobody subscribe and nobody comment (anyone can do
  both).
- **Membership → Analytics:** turn off outbound link tagging, which would add
  `?ref=cms.aetherandallure.com` to the links in your tales, and member
  sources and email opens and clicks (all on).
- **Growth:** turn off Network and Ghost Explore (both on).
- **Advanced → Integrations:** add a custom integration called Tales service.
  Its **Content API key** goes in the shop's `.env`, as
  `GHOST_CONTENT_API_KEY` (see [Settings and secrets][tales settings]), and is
  all the tales service needs. Its Admin API key isn't used.
- Delete Ghost's sample post and page (Coming soon, and About this site).
  They're published, so they would show on the Tales page.

### Keeping Ghost running

- Ghost emails you a code when you sign in from a new browser or device. If
  codes stop arriving, check the activity of Ghost's server in Postmark.
- Dependabot offers newer Ghost and MySQL images in one pull request (see
  [Keeping up to date][]). Merging it changes nothing on the server until you
  back up, then fetch the compose file again and pull:

  ```sh
  cd /opt/docker/tales
  curl -fsSLO https://raw.githubusercontent.com/jaygtel/ffxivshop/main/deploy/ghost/compose.yaml
  docker compose pull && docker compose up -d
  ```

- Your tales, their pictures and Ghost's settings live in the project's two
  volumes, `aether-allure-ghost_ghost-db` and
  `aether-allure-ghost_ghost-content`, not in git. Back both up somewhere
  other than the server. Ghost's own export (Settings → Advanced) is a handy
  extra copy of the words, though not of the pictures.
- `docker compose logs ghost` shows Ghost's log.

[Releases]: https://github.com/jaygtel/ffxivshop/wiki/Releases
[Editing the shop]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop
[copying it to the server]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop#copying-it-to-the-server
[mistakes and going live]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop#mistakes-and-going-live
[Adding items]: https://github.com/jaygtel/ffxivshop/wiki/Adding-items
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[open, busy or closed]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#open-busy-or-closed
[secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#secrets
[orders by email]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#orders-by-email
[tales settings]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#tales-from-eorzea
[Updating the site]: https://github.com/jaygtel/ffxivshop/wiki/Updating-the-site
[Keeping up to date]: https://github.com/jaygtel/ffxivshop/wiki/Keeping-up-to-date
[Tales]: https://github.com/jaygtel/ffxivshop/wiki/Tales
[Live]: https://github.com/jaygtel/ffxivshop/wiki/Live
[live settings]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#tales-from-eorzea-live
[Visitor orders]: https://github.com/jaygtel/ffxivshop/wiki/Visitor-orders
[messages from the contact page]: https://github.com/jaygtel/ffxivshop/wiki/Visitor-orders#messages-from-the-contact-page
[prices from the market board]: https://github.com/jaygtel/ffxivshop/wiki/Adding-items#prices-from-the-market-board
[first deploy]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#first-deploy
[the shop folder]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-shop-folder
[the container]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-container
[the prices service]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-prices-service
[the orders service]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-orders-service
[the tales service]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-tales-service
[ghost]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#ghost

[compose.yaml]: https://github.com/jaygtel/ffxivshop/blob/main/compose.yaml
[deploy/traefik/aether-allure.yml]: https://github.com/jaygtel/ffxivshop/blob/main/deploy/traefik/aether-allure.yml
[deploy/traefik/cms.yml]: https://github.com/jaygtel/ffxivshop/blob/main/deploy/traefik/cms.yml
[deploy/ghost]: https://github.com/jaygtel/ffxivshop/tree/main/deploy/ghost
[Dockerfile]: https://github.com/jaygtel/ffxivshop/blob/main/Dockerfile
[deploy/nginx.conf]: https://github.com/jaygtel/ffxivshop/blob/main/deploy/nginx.conf

[Postmark]: https://postmarkapp.com
[releases page]: https://github.com/jaygtel/ffxivshop/releases
