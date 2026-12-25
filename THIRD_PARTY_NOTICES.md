# Third-Party Notices

This repository is an **unofficial** clean-room Marrow port of **Tom's Simple Storage Mod** written in Blood. It is not made by, endorsed by, or affiliated with the upstream author.

## Upstream Source

- **Project:** Tom's Simple Storage Mod (`toms_storage`)
- **Author / Copyright:** Copyright (c) 2020 tom5454
- **Repository:** https://github.com/tom5454/Toms-Storage
- **Branch / Version:** `snapshot` (`2.13.0`, Minecraft `26.4` port)
- **Pinned Commit SHA:** `1f77614b58ebfebb189c5634d840fcd9eddbc8f8` (2026-12-11)
- **License:** MIT License (verbatim copy in [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM))
- **Root `LICENSE` Git Blob SHA:** `0b6a212b940891e07ec02e22f5d0d19cdd7845d6`
- **Nested License Audit:** Scanned entire repository tree at the pinned commit. Zero nested `LICENSE*`, `COPYING*`, `NOTICE*`, or `CREDITS*` files exist. Both `NeoForge/src/main/resources/META-INF/neoforge.mods.toml` and `Fabric/src/main/resources/fabric.mod.json` declare `MIT` and author `tom5454`. Zero `.ogg`/`.wav` audio files and zero bundled `.ttf`/`.otf` fonts exist. Zero non-MIT license headers exist in upstream Java sources.

## Imported Upstream Resources (MIT)

Copied from `NeoForge/src/platform-shared/resources/` and `NeoForge/src/main/resources/data/minecraft/`:

- `assets/toms_storage/textures/block/*.png` (19 files)
- `assets/toms_storage/textures/item/*.png` (7 files)
- `assets/toms_storage/models/block/**` (20 files; see exclusions and edits below)
- `assets/toms_storage/models/item/*.json` (9 files)
- `assets/toms_storage/items/*.json` (22 files; normalized `"type": "model"` to `"minecraft:model"`)
- `assets/toms_storage/blockstates/*.json` (15 files; see edits below)
- `assets/toms_storage/lang/*.json` (7 files: `en_us`, `fr_fr`, `ja_jp`, `ko_kr`, `pt_br`, `ru_ru`, `zh_cn`)
- `data/toms_storage/recipe/*.json` (25 files)
- `data/toms_storage/loot_table/blocks/*.json` (15 files)
- `data/toms_storage/advancement/*.json` (5 files)
- `data/toms_storage/tags/**` (5 files)
- `data/minecraft/tags/block/mineable/{axe,pickaxe}.json` (2 files)

## Excluded Upstream Files

- `assets/toms_storage/textures/gui/**` and `assets/toms_storage/atlases/gui.json`: Excluded to avoid bundling container sheets derived from vanilla Mojang GUI art. All 8 GUIs are rendered natively in Blood using Marrow's `kit_vanilla` 9-slice bevels.
- `assets/toms_storage/models/block/cable_connector/cable_connector.json`: Excluded unreferenced legacy model pointing at obsolete `blocks/*` texture paths (`blocks/inventory_block`, `blocks/white_wool`).
- `NeoForge/libs/*.jar`, `Fabric/libs/*.jar`, `gradle*`, `gradlew*`, `*.java`, `curios/`, `trinkets/`: Excluded. No upstream code, build scripts, or binaries were copied or executed.

## Adaptations for Standalone Minecraft `26.4.1` and Marrow

- `assets/toms_storage/models/block/level_emitter_template.json`: Removed NeoForge-only `"render_type": "cutout"` field (declared via `content.RENDER_CUTOUT` in `defs.blood`).
- `assets/toms_storage/blockstates/{storage_terminal,crafting_terminal}.json`: Restored upstream 12-way `facing` + `pos=center|up|down` variants with rotations normalized to `0/90/180/270`.
- `assets/toms_storage/blockstates/{inventory_cable,inventory_cable_framed,inventory_cable_connector,inventory_cable_connector_framed}.json`: Restored upstream 6-way multipart blockstates with rotations normalized to `0/90/180/270` and boolean `when` values quoted as strings for strict `26.4.1` JSON parsing.
- `assets/toms_storage/items/{painted_trim,inventory_cable_framed,inventory_cable_connector_framed,inventory_proxy}.json`: Set model `type` to `marrow:retextured` so painted block items render their `marrow:mimic` block model while unpainted items keep the upstream base model.
- `data/toms_storage/loot_table/blocks/{painted_trim,inventory_cable_framed,inventory_cable_connector_framed,inventory_proxy}.json`: Removed `minecraft:copy_components` referencing unregistered `toms_storage:paint_state`; painted drops are emitted atomically in `on_block_break` using `Core.suppress_vanilla_drops()` and `MCP1` `meta_id`.
- `data/toms_storage/recipe/inventory_cable_connector_framed_clean.json`: Fixed upstream typo that referenced `toms_storage:inventory_cable_connector` instead of `toms_storage:inventory_cable_connector_framed`.
- `data/toms_storage/advancement/*.json`: Normalized bare item IDs (such as `"chest"`) to explicit `"minecraft:*"` IDs.
- `data/minecraft/tags/block/mineable/axe.json`: Added `toms_storage:inventory_proxy` (wooden block, strength 3).
- `assets/toms_storage/lang/ru_ru.json`: Replaced 9 `U+2014` characters with ASCII `-` to satisfy repository typography hygiene.
