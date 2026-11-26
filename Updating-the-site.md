The server only runs published releases. To put merged changes live, make a
release of `main` (see [Releases][]), then deploy it from the shop's folder on
the server, the one with your `.env` and `deploy.sh` in it (see
[Hosting on your server][]):

```sh
cd /srv/aether-allure
./deploy.sh v1.2.3
```

`deploy.sh` checks the release on GitHub, refusing drafts and pre-releases,
downloads its bundle, checks it against the release's `SHA256SUMS`, unpacks it
into `releases/v1.2.3`, and builds and restarts all three containers from
there with your `.env`. The prices service works out the prices again straight
away. Compiled dependencies are cached between builds, so updates are quick,
and if a build fails, the site that's running carries on as it was.

When it's done, it says how to go back, and whether the release changed the
Traefik config, which you then copy again (see
[The Traefik config][the traefik config]), or came with a newer `deploy.sh`,
which it tells you how to take.

## After changing .env

Run `deploy.sh` on its own. It builds and restarts the release that's running,
with the new values: the `SHOP_…` values are built into the site, and the
orders service reads its settings when it starts (see
[Settings and secrets][]).

```sh
./deploy.sh
```

## Going back

Each release keeps its folder and its images, so going back to an earlier one
is quick:

```sh
./deploy.sh v1.2.2
```

`current` always points at the folder of the release that's running. Clear
out releases you're sure you won't go back to, and their images:

```sh
rm -rf releases/v1.1.0
docker image prune -a
```

## Security fixes in the base images

The nginx, Rust and Debian base images are pinned by digest, so every build of
a release uses the same ones, and `docker compose build --pull` changes
nothing. Their security fixes arrive as Dependabot pull requests instead (see
[Keeping up to date][]). Merge them, and they reach the server with your next
release.

## Logs and stopping

From the shop's folder, `docker compose --project-directory current logs -f`
follows all three containers' logs. nginx's shows visitors with Traefik's
address (Traefik's access log has the real ones). The prices service's shows
the prices it worked out, and the orders service's each order and message it
sent or turned away. Add a service's name to see only its log. `down` stops
them all.

```sh
docker compose --project-directory current logs -f
docker compose --project-directory current logs prices
docker compose --project-directory current logs orders
docker compose --project-directory current down
```

[Releases]: https://github.com/jaygtel/ffxivshop/wiki/Releases
[Hosting on your server]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[Keeping up to date]: https://github.com/jaygtel/ffxivshop/wiki/Keeping-up-to-date
[the traefik config]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-traefik-config
