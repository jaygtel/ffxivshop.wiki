You can also work on the site with the tools installed on your own computer,
rather than in the [dev container][Developing in the dev container].

1. Install Rust from [rustup.rs][rustup.rs]. rustup reads
   [`rust-toolchain.toml`][rust-toolchain.toml] and installs the right
   version, components and WebAssembly target the first time you run `cargo`
   here (or run `rustup toolchain install`).
2. Install Trunk, at the version the dev container has:

   ```sh
   cargo install --locked "trunk@$(sed -n 's/^ARG TRUNK_VERSION=//p' Dockerfile)"
   ```

   Trunk downloads Dart Sass, at the version [`Trunk.toml`][Trunk.toml] names,
   the first time it builds the site (so it needs the internet that once), and
   keeps it for next time. There's nothing else to install.

3. Start the site. It opens at http://localhost:8080 and reloads whenever you
   save [`shop.toml`][shop.toml] or the code:

   ```sh
   trunk serve --open
   ```

To run the checks:

```sh
cargo test --workspace
```

To try **Send by email** or the contact page, run the orders service in a
second terminal while `trunk serve` is running. It saves each order and
message in `target/emails` instead of sending it (see
[Trying orders by email][trying orders by email]):

```sh
cargo run -p shop-orders -- --prices dist/prices.json --save-to target/emails --assets http://localhost:8080
```

To see the Tales pages, run the tales service the same way. It reads the
published tales from Ghost through cms.aetherandallure.com, with the Content
API key from your `.env` (see [Trying the Tales pages][trying the tales pages]):

```sh
GHOST_URL=https://cms.aetherandallure.com cargo run -p shop-tales
```

Make your `.env` too, as described in [Settings and secrets][]. When your
change is ready, see [Making changes][].

[Developing in the dev container]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[Making changes]: https://github.com/jaygtel/ffxivshop/wiki/Making-changes
[trying orders by email]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#trying-orders-by-email
[trying the tales pages]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#trying-the-tales-pages

[rust-toolchain.toml]: https://github.com/jaygtel/ffxivshop/blob/main/rust-toolchain.toml
[shop.toml]: https://github.com/jaygtel/ffxivshop/blob/main/shop.toml
[Trunk.toml]: https://github.com/jaygtel/ffxivshop/blob/main/Trunk.toml

[rustup.rs]: https://rustup.rs
