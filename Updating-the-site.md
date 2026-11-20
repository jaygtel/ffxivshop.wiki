Once a change has been merged into `main` on GitHub (see [Making changes][]),
run this on the server:

```sh
git pull
docker compose up -d --build
```

Compiled dependencies are cached between builds, so updates are quick. Traefik
keeps routing to the new container by name; copy
[`aether-allure.yml`][deploy/traefik/aether-allure.yml] again only if that file
itself changed (see [The Traefik config][the traefik config]). After changing
`.env` on the server, run `docker compose up -d --build` too: the values are
built into the site (see [Settings and secrets][]).

## Every month or so

Run `docker compose build --pull` before `up` to pick up security fixes in the
nginx and Rust base images, and `docker image prune` to clear out old images:

```sh
docker compose build --pull
docker compose up -d --build
docker image prune
```

## Logs and stopping

`docker compose logs -f` shows nginx's log (visitors appear with Traefik's
address there; Traefik's access log has the real ones). `docker compose down`
stops the site.

```sh
docker compose logs -f
docker compose down
```

[Making changes]: https://github.com/jaygtel/ffxivshop/wiki/Making-changes
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[the traefik config]: https://github.com/jaygtel/ffxivshop/wiki/Hosting-on-your-server#the-traefik-config

[deploy/traefik/aether-allure.yml]: https://github.com/jaygtel/ffxivshop/blob/main/deploy/traefik/aether-allure.yml
