What's on sale needs no release: it's in your shop folder, and changes
within a minute or two of copying `stock.toml` up (see
[Copying it to the server][copying it to the server]).

For everything else, the server only runs published releases. To put merged
changes live, make a release of `main` (see [Releases][]). Then, in the
shop's folder on the server, the one with your `.env` in it (see
[Hosting on your server][]), download the release's `compose.yaml` and start
it:

```sh
cd /srv/aether-allure
curl -fsSLO https://github.com/jaygtel/ffxivshop/releases/download/v1.2.3/compose.yaml
docker compose up -d
```

The release's notes start with the same two commands. Docker pulls the
release's images from Docker Hub, by their digests, and restarts the
containers whose image or settings changed, with your `.env` and your shop
folder as they are. The prices service brings the item files up to date and
works out the prices again straight away. Nothing is built on the server, so
an update only takes as long as the download.

If a release changes the Traefik config, copy it across again from that
release (see [The Traefik config][the traefik config]):

```sh
curl -fsSL -o /path/to/traefik/dynamic/aether-allure.yml https://raw.githubusercontent.com/jaygtel/ffxivshop/v1.2.3/deploy/traefik/aether-allure.yml
```

Ghost's routes, in `cms.yml`, are copied the same way when they change.

## After changing .env

Run `docker compose up -d` again in the shop's folder. It restarts the
containers whose settings changed: the orders service reads your Discord name
and email, whether the shop is open and its email settings when it starts,
and the tales service reads its own (see [Settings and secrets][]).

```sh
docker compose up -d
```

That's how you open and close the shop, with no new release: set
`SHOP_STATUS` to `open`, `busy` or `closed` in `.env`, and `SHOP_STATUS_NOTE`
to a line in your own words if you like (see
[Settings and secrets][open, busy or closed]), then run it.

## After changing shop.toml

`shop.toml`, in the shop folder, is read when the services start, so restart
the three that read it. `stock.toml` and the item files need nothing (see
[Editing the shop][]).

```sh
docker compose restart orders tales prices
```

## Going back

Download the earlier release's `compose.yaml` and start it. Docker still has
its images unless you've cleared them, and pulls them again if not.

```sh
curl -fsSLO https://github.com/jaygtel/ffxivshop/releases/download/v1.2.2/compose.yaml
docker compose up -d
```

Going back changes the code, not the shop: the shop folder stays as it is.
To take the shop itself back, restore the folder from a backup (see
[Backing it up][backing it up]). A release from before the shop folder, up
to `v0.6.0`, has the shop built into its images. Going back to one of those
shows the shop as that release had it, and leaves the folder alone.

Clear out images you're sure you won't go back to:

```sh
docker image prune -a
```

## Security fixes in the base images

The nginx, Rust and Debian base images are pinned by digest, so every build of
a release uses the same ones. Their security fixes arrive as Dependabot pull
requests (see [Keeping up to date][]). Merge them, and they reach the server
with your next release.

## Ghost

Ghost isn't part of the shop's releases, so a release never changes it. It's
updated on its own, from Dependabot's pull requests (see
[Keeping Ghost running][keeping ghost running]).

## Logs and stopping

From the shop's folder, `docker compose logs -f` follows all four containers'
logs. The site's is nginx's, and shows visitors with Traefik's address
(Traefik's access log has the real ones). The prices service's shows the item
files it built and the prices it worked out. The orders service's shows the
shop each time it's loaded, with anything in the shop folder that needs
fixing, and each order and message it sent or turned away. The tales
service's shows any time it couldn't read the tales from Ghost. Add a
service's name to see only its log. `down` stops them all.

```sh
docker compose logs -f
docker compose logs site
docker compose logs prices
docker compose logs orders
docker compose logs tales
docker compose down
```

[Releases]: https://github.com/jaygtel/ffxivshop/wiki/Releases
[Hosting on your server]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server
[backing it up]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#backing-it-up
[Editing the shop]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop
[copying it to the server]: https://github.com/jaygtel/ffxivshop/wiki/Editing-the-shop#copying-it-to-the-server
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[open, busy or closed]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#open-busy-or-closed
[Keeping up to date]: https://github.com/jaygtel/ffxivshop/wiki/Keeping-up-to-date
[the traefik config]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-traefik-config
[keeping ghost running]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#keeping-ghost-running
