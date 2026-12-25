# Tom's Simple Storage (Unofficial Marrow Port)

![Tom's Simple Storage on standalone Marrow 26.4.1](docs/cover.webp)

Clean-room, **unofficial** [Marrow](https://marrowmc.com) port of [Tom's Simple Storage Mod](https://github.com/tom5454/Toms-Storage) (`2.13.0`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1`.

> This project is an unofficial community port. It is not made by, endorsed by, or affiliated with `tom5454`.

## Status

**`v0.0.1` shipped (100% parity with upstream `2.13.0`, 0 remaining, 0 blocked).**

All 15 blocks, 22 items, 1 creative tab, 1 rebindable keybind, 8 native Minecraft pixel-art GUIs, 25 recipes, 15 loot tables, 5 advancements, 7 tags, 7 localizations, and 15 configuration options are implemented in Blood under the `tomsstorage` package with the exact upstream `toms_storage` Minecraft resource namespace. See [`PARITY.md`](PARITY.md) and [`CHANGELOG.md`](CHANGELOG.md).

- **Static wiring check:** `marrow check . --strict-wiring` passed (0 violations).
- **Unit, property, conservation, and `SimHost` tests:** 17/17 passing (including a 500-step seeded randomized conservation fuzz test, double-chest deduplication, connector-loop and proxy-cycle guards, spoofed `NetC2s` rejection, save/load corruption rejection, multi-slot `PortBus`, mimic S2C codecs, and `@budget(max_heap_allocs: 0)` checks).
- **Live headless Minecraft `26.4.1` E2E (`--strict-input --strict-logs --require-runtime`):**
  - Full parity + save/quit/relaunch (`1280x720`, `guiScale: 2`): **904/904** checks passed.
  - Ultrawide layout (`3440x1440`, `guiScale: 3`): **138/138** checks passed.
  - JEI co-load (`1280x720`, `guiScale: 2`): **57/57** checks passed.
  - Gameplay demo capture (`1280x720`, `guiScale: 2`): **677/677** checks passed.

## Identifiers

- **Marrow mod ID / Blood package:** `tomsstorage`
- **Minecraft resource namespace:** `toms_storage` (preserved verbatim from upstream)
- **Target Minecraft version:** `26.4.1`
- **Marrow SDK:** `^0.3.7` (verified on snapshot `47465913`, `SDK_SCHEMA_HASH = 0x820F30BED43AFD52`)
- **Category:** `tech`
- **Upstream pinned commit:** `1f77614b58ebfebb189c5634d840fcd9eddbc8f8` (`snapshot` branch, `2.13.0`, MIT)

## Features

- **Blocks (15):** Inventory Connector, Storage Terminal, Crafting Terminal, Open Crate, Inventory Trim, Painted Trim (hidden from creative tab, pick-block returns Trim), Level Emitter, Inventory Cable, Framed Inventory Cable, Basic Inventory Hopper, Inventory Interface, Filing Cabinet (512 slots), Inventory Cable Connector, Framed Inventory Cable Connector, Inventory Proxy.
- **Items (7 standalone, 22 total):** Paint Kit (durability 100, returns empty bucket), Wireless Terminal, Advanced Wireless Terminal, Item Filter, Polymorphic Item Filter, Tag Item Filter, Inventory Configurator.
- **GUIs (8):** Storage Terminal, Crafting Terminal (live server-side 3x3 matching, special recipes, exact remainders, shift-click craft, auto-refill, clear button, JEI `[+]` transfer), Level Emitter, Inventory Link, Item Filter, Tag Item Filter (live sample-item tag list), Inventory Configurator, Filing Cabinet.
- **Painting & mimics:** Sample any solid, occluding, full-cube block (slabs and glass are rejected) and paint trims, framed cables, framed cable connectors, and proxies with biome-tinted mimic rendering, painted item models, native durability, axe scraping, and dynamic names like `Paint Kit (Grass Block)`.
- **Automation & interop:** Vanilla hopper push/pull and comparators on container blocks, multi-slot cross-mod `PortBus`, directional Level Emitter redstone (weak 15 all faces, strong 15 front) with dust particles, and JEI / Mouse Tweaks UI metadata.
- **Wireless & beacons:** Rebindable `Open Terminal` keybind (default `B`), active beacon range boosts (same-dimension at level 1+, cross-dimension at level 4), and beacon-backed Inventory Link channels.
- **Safety & persistence:** Synchronous component-preserving transfers, canonical double-chest deduplication (wood, trapped, and copper chests), loop and proxy-cycle guards, shulker-in-shulker rejection, carried-stack refund on close/break/leave/shutdown, and versioned `TSAV` v1 world saves.

## Build & Test

```bash
marrow check . --strict-wiring
marrow test .
marrow fuse --compile . -o tomsstorage.clot --mc 26.4.1 --release --include-c-tags
```

## License & Attribution

Licensed under the [MIT License](LICENSE). Upstream license and asset notices are preserved in [LICENSE-UPSTREAM](LICENSE-UPSTREAM) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Original mod, textures, models, recipes, and translations are from [Tom's Simple Storage Mod](https://github.com/tom5454/Toms-Storage) by `tom5454` (MIT, commit `1f77614b58ebfebb189c5634d840fcd9eddbc8f8`). This repository is an unofficial clean-room Blood port for Marrow; see [`PARITY.md`](PARITY.md) for exact upstream differences (native `kit_vanilla` GUIs, fixed `inventory_cable_connector_framed_clean.json` recipe, and `inventory_proxy` added to `minecraft:mineable/axe`).
