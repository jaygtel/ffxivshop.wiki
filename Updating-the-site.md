Once a change has been merged into `main` on GitHub (see [Making changes][]),
run this on the server:

```sh
git pull
docker compose up -d --build
```

That rebuilds and restarts all three containers (see
[Hosting on your server][]), and the prices service works out the prices again
straight away. Compiled dependencies are cached between builds, so updates are
quick. Traefik keeps routing to the new container by name; copy
[`aether-allure.yml`][deploy/traefik/aether-allure.yml] again only if that file
itself changed (see [The Traefik config][the traefik config]). After changing
`.env` on the server, run `docker compose up -d --build` too: the `SHOP_…`
values are built into the site, and the orders service reads its settings when
it starts (see [Settings and secrets][]).

## Every month or so

Run `docker compose build --pull` before `up` to pick up security fixes in the
nginx, Rust and Debian base images, and `docker image prune` to clear out old
images:

```sh
docker compose build --pull
docker compose up -d --build
docker image prune
```

## Logs and stopping

`docker compose logs -f` follows all three containers' logs. nginx's shows
visitors with Traefik's address (Traefik's access log has the real ones). The
prices service's shows the prices it worked out, and the orders service's each
order and message it sent or turned away. Add a service's name to see only its
log. `docker compose down` stops them all.

```sh
docker compose logs -f
docker compose logs prices
docker compose logs orders
docker compose down
```

[Making changes]: https://github.com/jaygtel/ffxivshop/wiki/Making-changes
[Hosting on your server]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[the traefik config]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-traefik-config

[deploy/traefik/aether-allure.yml]: https://github.com/jaygtel/ffxivshop/blob/main/deploy/traefik/aether-allure.yml
