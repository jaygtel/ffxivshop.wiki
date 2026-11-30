The server only runs published releases. To put merged changes live, make a
release of `main` (see [Releases][]). Then, in the shop's folder on the
server, the one with your `.env` in it (see [Hosting on your server][]),
download the release's `compose.yaml` and start it:

```sh
cd /srv/aether-allure
curl -fsSLO https://github.com/jaygtel/ffxivshop/releases/download/v1.2.3/compose.yaml
docker compose up -d
```

The release's notes start with the same two commands. Docker pulls the
release's images from Docker Hub, by their digests, and restarts the
containers whose image or settings changed, with your `.env`. The prices
service works out the prices again straight away. Nothing is built on the
server, so an update only takes as long as the download.

If a release changes the Traefik config, copy it across again from that
release (see [The Traefik config][the traefik config]):

```sh
curl -fsSL -o /path/to/traefik/dynamic/aether-allure.yml https://raw.githubusercontent.com/jaygtel/ffxivshop/v1.2.3/deploy/traefik/aether-allure.yml
```

## After changing .env

Run `docker compose up -d` again in the shop's folder. It restarts the
containers whose settings changed: the site reads your Discord name and email,
and whether the shop is open, each time it starts, and the orders service reads
its settings (see [Settings and secrets][]).

```sh
docker compose up -d
```

That's how you open and close the shop, with no new release: set
`SHOP_STATUS` to `open`, `busy` or `closed` in `.env`, and `SHOP_STATUS_NOTE`
to a line in your own words if you like (see
[Settings and secrets][open, busy or closed]), then run it.

## Going back

Download the earlier release's `compose.yaml` and start it. Docker still has
its images unless you've cleared them, and pulls them again if not.

```sh
curl -fsSLO https://github.com/jaygtel/ffxivshop/releases/download/v1.2.2/compose.yaml
docker compose up -d
```

Clear out images you're sure you won't go back to:

```sh
docker image prune -a
```

## Security fixes in the base images

The nginx, Rust and Debian base images are pinned by digest, so every build of
a release uses the same ones. Their security fixes arrive as Dependabot pull
requests (see [Keeping up to date][]). Merge them, and they reach the server
with your next release.

## Logs and stopping

From the shop's folder, `docker compose logs -f` follows all three containers'
logs. The site's starts with the shop details it was given from `.env`, and
any that were empty. After that, nginx's shows visitors with Traefik's address
(Traefik's access log has the real ones). The prices service's shows the
prices it worked out, and the orders service's each order and message it sent
or turned away. Add a service's name to see only its log. `down` stops them
all.

```sh
docker compose logs -f
docker compose logs site
docker compose logs prices
docker compose logs orders
docker compose down
```

[Releases]: https://github.com/jaygtel/ffxivshop/wiki/Releases
[Hosting on your server]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[open, busy or closed]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets#open-busy-or-closed
[Keeping up to date]: https://github.com/jaygtel/ffxivshop/wiki/Keeping-up-to-date
[the traefik config]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-traefik-config
