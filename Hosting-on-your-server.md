The site runs on your server in a Docker container, behind your Traefik:

```text
browser ─HTTPS─▶ Cloudflare ─HTTPS─▶ Traefik (websecure) ─HTTP─▶ aether-allure-site:8080
```

Traefik handles HTTPS with your Cloudflare Origin certificate, as it does for
your other sites. Nothing in this project requests, renews or stores
certificates. The container is nginx serving the built site. The server builds
the image straight from this repository, so it only needs Docker.

## What you need

- Docker Engine with the Compose plugin on the server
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

## First deploy

On the server:

```sh
git clone https://github.com/jaygtel/ffxivshop.git aether-and-allure
cd aether-and-allure
cp .env.example .env               # then fill in SHOP_DISCORD and SHOP_EMAIL
docker compose up -d --build
```

The first build compiles the site and takes several minutes. If SHOP_DISCORD
or SHOP_EMAIL isn't set in `.env`, a live shop (`demo = false`) stops the build
and says which, while a sample shop (`demo = true`) builds with the examples
from [`shop.toml`][shop.toml] and a warning. Either way, fill them in in
`.env` and run the `up` command again. What goes in `.env` is on
[Settings and secrets][].

The container joins your existing `traefik_proxy` network and publishes no
ports on the server; Traefik reaches it by name through Docker's DNS (this is
set up in [`compose.yaml`][compose.yaml]). Then give Traefik the route by
copying the dynamic config into the folder its file provider reads:

```sh
cp deploy/traefik/aether-allure.yml /path/to/traefik/dynamic/
```

Traefik loads it straight away if the file provider has `watch: true`;
otherwise restart Traefik. To check:

```sh
docker compose ps                  # STATUS should end in (healthy)
curl -I https://aetherandallure.com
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

- nginx (`nginx/nginx-unprivileged`, Alpine, at the `NGINX_VERSION` set in
  the [`Dockerfile`][Dockerfile]), set up by
  [`deploy/nginx.conf`][deploy/nginx.conf]
- Runs as a non-root user, with a read-only filesystem and no Linux
  capabilities
- Listens on port 8080 inside the container only. No ports are published on
  the server: it's reachable just from the `traefik_proxy` network
- Serves the site at each page's address (`/` and `/shop`), and "not found"
  for any address that isn't a page or one of the site's files
- Browsers keep the build files with hashed names (`.wasm`, `.js`, `.css`) for
  a year and check everything else, including the page itself, on every visit,
  so changes show up straight away
- Has a health check, and its logs are capped at 30 MB

[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[Updating the site]: https://github.com/jaygtel/ffxivshop/wiki/Updating-the-site

[shop.toml]: https://github.com/jaygtel/ffxivshop/blob/main/shop.toml
[compose.yaml]: https://github.com/jaygtel/ffxivshop/blob/main/compose.yaml
[deploy/traefik/aether-allure.yml]: https://github.com/jaygtel/ffxivshop/blob/main/deploy/traefik/aether-allure.yml
[Dockerfile]: https://github.com/jaygtel/ffxivshop/blob/main/Dockerfile
[deploy/nginx.conf]: https://github.com/jaygtel/ffxivshop/blob/main/deploy/nginx.conf
