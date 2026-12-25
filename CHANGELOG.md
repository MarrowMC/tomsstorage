# Changelog

## 2026-12-25 v0.0.1

### Highlights

Initial unofficial Marrow port of Tom's Simple Storage Mod `2.13.0` (MIT, by `tom5454`) for standalone vanilla Minecraft `26.4.1`. All 15 blocks, 22 items, 8 native Minecraft pixel-art GUIs, 25 recipes, 15 loot tables, 5 advancements, 7 tags, 7 localizations, and 15 config options are complete and verified live with zero remaining parity gaps.

### Storage Networks & Automation

#### Improvements

- Added Inventory Connector, Inventory Trim, Painted Trim, Inventory Interface, Inventory Proxy, Inventory Cable, Framed Inventory Cable, Inventory Cable Connector, and Framed Inventory Cable Connector with full double-chest deduplication, loop rejection, and 16-hop proxy cycle guards.
- Added full component-preserving vanilla container transfers for enchanted, named, dyed, potion, and filled shulker box items, plus exact `maxStack` handling (including 16-stack items) and per-slot `keep_last`.
- Added 6-way auto-connecting block-state properties, upstream multipart models, and per-state voxel shapes for cables and cable connectors, plus waterlogging on cables and terminals.
- Added 12-way terminal placement (wall, floor, and ceiling with horizontal rotation) and outward face placement on the Level Emitter.
- Added vanilla hopper, dropper, comparator, and multi-slot cross-mod `PortBus` support for Inventory Connector, Inventory Interface, Filing Cabinet, Open Crate, and Inventory Proxy.
- Added zero-velocity item spawning and atomic partial item-entity extraction for the Open Crate.
- Added directional redstone output on the Level Emitter (weak 15 on all faces, strong 15 on the facing side) with redstone dust particles when powered.
- Added the 512-slot Filing Cabinet for unstackable items with full component persistence across world saves and reloads.
- Added the Basic Inventory Hopper with redstone `enabled` state, item/filter-card filtering, and configurable cooldown.

### Terminals, Crafting & Wireless

#### Improvements

- Added the Storage Terminal and Crafting Terminal with live search (`name`, `@mod` namespace and display name, `#tag` exact and substring, `$` tooltip and component, `|` OR, space AND), 6 sort modes, ascending/descending order, 3 control modes, Shift-freeze sorting, tall/auto mode, offhand slot, and slot/beacon badges.
- Added live server-side 3x3 crafting in the Crafting Terminal with special recipes, exact crafting remainders (such as 3 empty buckets from cake), shift-click crafting, auto-refill from storage (and optional player inventory), grid clear, and JEI recipe transfer support.
- Added the Wireless Terminal (raycast reach, default 16 blocks) and Advanced Wireless Terminal (sneak-bind, default 64 blocks, rebindable `B` keybind in Controls, and active beacon range boosts including cross-dimension access at level 4).
- Added the Inventory Link GUI on beacon-facing cable connectors with public/private channels, owner tooltips, edit/delete controls, and save persistence.

### Filters, Configurator & Painting

#### Improvements

- Added Item Filter (3x3 phantom grid, allow/deny, match components), Polymorphic Item Filter, and Tag Item Filter (auto-populated scrollable tag list from a sample item, plus manual `ns:path` input).
- Added the Inventory Configurator with bare right-click on vanilla containers, left-click connector network highlighting, two-corner mass box selection, creative break protection, through-wall 2 px wireframe outlines, and single-drop filter recovery when a filtered vanilla chest is broken.
- Added the Paint Kit with dynamic biome-tinted block mimic rendering (synced over the network and restored on reload), painted block-item rendering, solid full-cube validation (rejecting slabs and glass), native durability damage with empty bucket return, axe scraping, and dynamic item names such as `Paint Kit (Grass Block)`.
- Added native vanilla-screen `SHIFT` and `CTRL` tooltips, wood/stone block sound presets, and native actionbar status messages.

#### Bug fixes

- Fixed an upstream typo in `inventory_cable_connector_framed_clean.json` that referenced the unframed cable connector, and added `toms_storage:inventory_proxy` to `minecraft:mineable/axe`.
- Preserved `paint_state` and `waterlogged` cleanly across `trim` to `painted_trim` swaps and non-player `/setblock` placements.

### Credits

- Thanks to `tom5454` for creating and maintaining Tom's Simple Storage Mod under the MIT license. This is an unofficial port and is not affiliated with or endorsed by `tom5454`.
