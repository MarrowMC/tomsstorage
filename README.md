# Tom's Simple Storage (Unofficial Marrow Port)

![Tom's Simple Storage on standalone Marrow 26.4.1](docs/cover.webp)

Clean-room, **unofficial** [Marrow](https://marrowmc.com) port of [Tom's Simple Storage Mod](https://github.com/tom5454/Toms-Storage) (`2.13.0`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1`.

> This project is an unofficial community port. It is not made by, endorsed by, or affiliated with `tom5454`.

## Status

**In progress (`BLOCKED_ON_CORE`, no `v0.0.1` release tagged yet).**

All 15 blocks, 22 items, 1 creative tab, 1 keybind, 8 native Minecraft pixel-art GUIs, 25 recipes, 15 loot tables, 5 advancements, 7 tags, 7 localizations, and 15 configuration options are implemented in Blood under the `tomsstorage` package with the exact upstream `toms_storage` Minecraft resource namespace.

- **Unit, property, conservation, and `SimHost` tests:** 13/13 passing (including a 500-step seeded randomized conservation fuzz test, double-chest deduplication, connector-loop and proxy-cycle guards, spoofed `NetC2s` rejection, save/load corruption rejection, and `@budget(max_heap_allocs: 0)` checks).
- **Live headless Minecraft `26.4.1` smoke E2E:** 192/192 checks passing on `snap-f2ab81b0` (`--strict-input --strict-logs --require-runtime`, 0 traps, 0 missing assets/models/textures/recipes/loot/advancements).
- **Open Marrow core gaps:** See [`PARITY.md`](PARITY.md) for the exact row-by-row parity status and `blocked:GAP-XX` items awaiting Marrow core primitives before `v0.0.1` is tagged.

## Identifiers

- **Marrow mod ID / Blood package:** `tomsstorage` (no underscore, matching `MarrowMC/registry` rules)
- **Minecraft resource namespace:** `toms_storage` (preserved verbatim from upstream)
- **Target Minecraft version:** `26.4.1`
- **Category:** `tech`
- **Upstream pinned commit:** `1f77614b58ebfebb189c5634d840fcd9eddbc8f8` (`snapshot` branch, `2.13.0`, MIT)

## Features Implemented

- **Blocks (15):** Inventory Connector, Storage Terminal, Crafting Terminal, Open Crate, Inventory Trim, Painted Trim (hidden from creative tab), Level Emitter, Inventory Cable, Framed Inventory Cable, Basic Inventory Hopper, Inventory Interface, Filing Cabinet (512 slots), Inventory Cable Connector, Framed Inventory Cable Connector, Inventory Proxy.
- **Items (7 standalone, 22 total):** Paint Kit (durability 100, returns empty bucket), Wireless Terminal, Advanced Wireless Terminal, Item Filter, Polymorphic Item Filter, Tag Item Filter, Inventory Configurator.
- **GUIs (8):** Storage Terminal, Crafting Terminal (3x3 grid, live `MRC2` lookup, shift-click craft capped to one stack per tick, auto-refill from network and optional player inventory, clear button, JEI `[+]` transfer on `marrow:recipe_transfer`), Level Emitter, Inventory Link, Item Filter, Tag Item Filter, Inventory Configurator, Filing Cabinet.
- **Network safety:** Canonical double-chest deduplication (wood, trapped, and copper chest variants), connector-to-connector loop rejection, proxy-to-proxy cycle guard (depth 16), priority-ordered (`Highest` to `Lowest`) root deduplication, `BlockFilter` (`skip`, `keep_last`, `side`, `connected` multiblock grouping), server-authoritative `NetC2s` with rate limiting, locked-slot guard on open item-backed screens, and fail-closed `TSAV` v1 saves with `xxh64` integrity checks.
- **Configuration:** All 15 upstream options under `tomsstorage.*` (`inventoryConnectorRange`, `onlyTrimsConnect`, `invCableConnectorMaxScanSize`, `wirelessReach`, `advWirelessRange`, `wirelessTermBeaconLvl`, `wirelessTermBeaconLvlDim`, `invLinkBeaconLvl`, `invLinkBeaconRange`, `invLinkBeaconLvlSameDim`, `invLinkBeaconLvlDim`, `runMultithreaded`, `basicHopperCooldown`, `blockedBlocks`, `blockedMods`).

## Build and Test

```powershell
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile . -o tomsstorage.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-fuse-db> --include-c-tags
marrow pack . -o dist --json
```

## License and Attribution

- Port code: MIT License ([`LICENSE`](LICENSE)), Copyright (c) 2026 MarrowMC contributors.
- Upstream mod and imported assets/data: MIT License ([`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)), Copyright (c) 2020 tom5454.
- Full provenance, asset exclusions, and migration notes: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
