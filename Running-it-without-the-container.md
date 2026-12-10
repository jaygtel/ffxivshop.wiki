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

3. Make your `.env` and your shop folder, `shop-data/`, as described under
   [First time][first time].
4. Start the site. It opens at http://localhost:8080 and reloads whenever you
   save the code:

   ```sh
   trunk serve --open
   ```

5. In a second terminal, run the orders service, which gives the page the
   shop from `shop-data/`. Without it, the page says the shop cannot be
   loaded (see [The shop in trunk serve][the shop in trunk serve]):

   ```sh
   cargo run -p shop-orders -- --save-to target/emails --assets http://localhost:8080 shop-data
   ```

It also takes **Send by email** and the contact page's messages, and saves
each one in `target/emails` instead of sending it (see
[Trying orders by email][trying orders by email]).

To run the checks:

```sh
cargo test --workspace
```

To see the Tales pages, run the tales service the same way. It reads the
published tales from Ghost through cms.aetherandallure.com, with the Content
API key from your `.env` (see [Trying the Tales pages][trying the tales pages]):

```sh
GHOST_URL=https://cms.aetherandallure.com cargo run -p shop-tales -- shop-data
```

What goes in `.env` is on [Settings and secrets][]. When your change is
ready, see [Making changes][].

[Developing in the dev container]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container
[Settings and secrets]: https://github.com/jaygtel/ffxivshop/wiki/Settings-and-secrets
[Making changes]: https://github.com/jaygtel/ffxivshop/wiki/Making-changes
[first time]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#first-time
[the shop in trunk serve]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#the-shop-in-trunk-serve
[trying orders by email]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#trying-orders-by-email
[trying the tales pages]: https://github.com/jaygtel/ffxivshop/wiki/Developing-in-the-dev-container#trying-the-tales-pages

[rust-toolchain.toml]: https://github.com/jaygtel/ffxivshop/blob/main/rust-toolchain.toml
[Trunk.toml]: https://github.com/jaygtel/ffxivshop/blob/main/Trunk.toml

[rustup.rs]: https://rustup.rs
