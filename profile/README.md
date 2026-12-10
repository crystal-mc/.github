<div align="center">

<img src="https://raw.githubusercontent.com/crystal-mc/Crystal/master/icon.png" alt="Crystal logo" width="128" />

# Crystal MC

**A fast, modern Minecraft server written in Rust.**

Crystal is a [Pumpkin](https://github.com/Pumpkin-MC/Pumpkin) fork focused on
performance, compatibility, security, and extensibility — a lightweight
alternative for hosting Minecraft servers without the Java runtime overhead.

[![CI](https://github.com/crystal-mc/Crystal/actions/workflows/rust.yml/badge.svg)](https://github.com/crystal-mc/Crystal/actions/workflows/rust.yml)
[![License: GPLv3](https://img.shields.io/badge/License-GPLv3-yellow.svg)](https://github.com/crystal-mc/Crystal/blob/master/LICENSE)
![Rust](https://img.shields.io/badge/written%20in-Rust-orange)

[Get started](#get-started) · [Features](#features) · [Repositories](#repositories) · [Contributing](#contributing)

</div>

---

## About

[Crystal](https://github.com/crystal-mc/Crystal) is a Minecraft server written
entirely in Rust and forked from [Pumpkin](https://github.com/Pumpkin-MC/Pumpkin).
It aims to support the latest Java Edition protocol (with Bedrock support in
progress) while sticking to vanilla game mechanics.

Crystal is under active development. Some systems — including Bedrock support,
advancements, and several entity types — are still a work in progress.

Because Crystal shares much of its foundation with Pumpkin, the
[Pumpkin documentation](https://docs.pumpkinmc.org/) covers most shared server
features. Crystal-specific differences: the executable is named `crystal`,
the config file is `crystal.toml`, and server information is available via
the `/crystal` command.

### Goals

| Goal | What it means |
| --- | --- |
| ⚡ **Performance** | Multi-threaded design for maximum speed and efficiency. |
| 🎮 **Compatibility** | Latest Java (and, work-in-progress, Bedrock) support with vanilla mechanics. |
| 🔒 **Security** | Hardened against known exploits by default. |
| 🛠️ **Flexibility** | Highly configurable via TOML — disable what you don't need. |
| 🧩 **Extensibility** | A foundation for plugin development. |

## Get started

Install Rust with [rustup](https://rustup.rs/), then build and run Crystal
from the repository root:

```bash
git clone https://github.com/crystal-mc/Crystal.git
cd Crystal
cargo build --release --locked -p crystal
./target/release/crystal    # Windows: .\target\release\crystal.exe
```

Crystal creates `crystal.toml` on first startup. Migrating from Pumpkin?
Copy your existing `pumpkin.toml` to `crystal.toml` before starting the server.

Prebuilt binaries, when available, are published under
[GitHub Releases](https://github.com/crystal-mc/Crystal/releases). A
`Dockerfile` and `docker-compose.yml` are also included in the repository.

## Features

- **Protocol** — Server status/ping, encryption, packet compression,
  Java Edition support, Bedrock Edition (WIP)
- **World** — Tab-list, scoreboards, world loading/saving, time and borders,
  lighting, boss bars, chunk loading/generation/saving
  (Vanilla, Linear, and Pump formats), redstone, liquid physics
- **Player** — Skins, teleportation, movement, animation, inventory, combat,
  experience, hunger, off-hand, eating, advancements (WIP)
- **Entities** — Players, entity effects and saving, entity spawning;
  mobs, animals, villagers, bosses, and non-living entities (WIP)
- **Server** — Plugins, query, Minecraft Server Management Protocol (MSMP),
  inventories, particles, chat, commands, permissions, translations
- **Proxy support** — [BungeeCord](https://github.com/SpigotMC/BungeeCord),
  [BungeeGuard](https://github.com/lucko/BungeeGuard),
  [Velocity](https://github.com/PaperMC/Velocity)

## Repositories

| Repository | Description |
| --- | --- |
| [**Crystal**](https://github.com/crystal-mc/Crystal) | The Minecraft server itself — written in Rust, forked from Pumpkin. GPL-3.0. |
| [**`.github`**](https://github.com/crystal-mc/.github) | This organization profile and community files. |

## Contributing

Contributions are welcome! Start with the
[contributing guide](https://github.com/crystal-mc/Crystal/blob/master/CONTRIBUTING.md),
and please follow our
[code of conduct](https://github.com/crystal-mc/Crystal/blob/master/CODE_OF_CONDUCT.md).

- Found a bug or have an idea? Open an issue or start a discussion on
  the [Crystal repository](https://github.com/crystal-mc/Crystal).
- Found a security vulnerability? Please follow the
  [security policy](https://github.com/crystal-mc/Crystal/blob/master/SECURITY.md)
  instead of opening a public issue.

## Upstream & attribution

Crystal is a fork of [Pumpkin](https://github.com/Pumpkin-MC/Pumpkin) by the
Pumpkin contributors. Thank you to the upstream project and everyone who has
contributed to it — Crystal would not exist without it.

## License

- **Crystal server** — [GNU GPL v3.0](https://github.com/crystal-mc/Crystal/blob/master/LICENSE)
- **Plugin API** (`crystal-plugin-api` & `crystal-plugin-wit`) — dual-licensed
  under MIT OR Apache-2.0 for maximum flexibility when writing plugins
- **Third-party assets & data** — see
  [`assets/NOTICE.md`](https://github.com/crystal-mc/Crystal/blob/master/assets/NOTICE.md)
  for the respective licenses and attribution terms

---

<div align="center">

**Crystal MC** — fast, flexible Minecraft servers in Rust. 🔮

Forked from [Pumpkin](https://github.com/Pumpkin-MC/Pumpkin) · Built with Rust

</div>
