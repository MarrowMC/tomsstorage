# Parity Manifest: Tom's Simple Storage (`tomsstorage` / `toms_storage`)

- **Upstream:** `https://github.com/tom5454/Toms-Storage` (`snapshot` branch, version `2.13.0`, Minecraft `26.4`)
- **Pinned commit:** `1f77614b58ebfebb189c5634d840fcd9eddbc8f8` (2026-12-11)
- **License:** MIT (`LICENSE` blob `0b6a212b940891e07ec02e22f5d0d19cdd7845d6`)
- **Marrow snapshot audited:** `f2ab81b0` (`marrow 0.3.6`, `SDK_SCHEMA_HASH=0x04393F27529464E3`)
- **Target Minecraft:** `26.4.1`
- **Overall status:** `BLOCKED_ON_CORE` (working slice implemented, unit-tested 13/13, live smoke E2E 192/192; 10 Marrow core gaps `GAP-01`..`GAP-10` block 100% parity and `v0.0.1` tagging)

## Summary Counts

| Surface | Upstream Count | Implemented | Blocked on Core | Notes |
|---|---:|---:|---:|---|
| Blocks | 15 | 15 | 10 (partial aspects) | All 15 registered, modeled, textured, and functional on working slice |
| Standalone items | 7 | 7 | 4 (partial aspects) | 22 total items including 15 block-items |
| Creative tabs | 1 | 1 | 0 | `toms_storage:tab`, 21 items, `painted_trim` hidden |
| Data components | 5 | 5 | 1 (partial) | Stored via Blood-range `MCP1` in `minecraft:custom_data` |
| Recipes | 25 | 25 | 0 | All 25 load in live `26.4.1` with 0 errors (1 upstream typo fixed) |
| Loot tables | 15 | 15 | 0 | Painted blocks drop with `MCP1` `meta_id` in `on_block_break` |
| Advancements | 5 | 5 | 0 | All 5 recipe-unlock advancements load cleanly |
| Tags | 7 | 7 | 0 | 5 `toms_storage` + 2 `minecraft:mineable/*` (`c:*` via Marrow `c_tags`) |
| Entities / Effects / Fluids / Worldgen | 0 | 0 | 0 | None in upstream |
| GUIs / Menus | 8 | 8 | 3 (partial aspects) | All 8 built with native `kit_vanilla` pixel-art bevels |
| Keybinds | 1 | 1 | 1 | `TBL_KEYBIND` emitted + default `B` works; Controls screen blocked by `GAP-03` |
| Commands | 0 | 0 | 0 | None in upstream |
| Config options | 15 | 15 | 0 | All 15 with exact defaults and clamping |
| Custom sounds | 0 | 0 | 1 (dedi) | Uses vanilla `item.bucket.empty` and `item.axe.strip` |
| Localizations | 7 | 7 | 0 | 1,312 total keys across `en_us`, `fr_fr`, `ja_jp`, `ko_kr`, `pt_br`, `ru_ru`, `zh_cn` |

## 1. Blocks (15)

| ID | Upstream Props / Shape / Sound | Status | Notes / Gap |
|---|---|---|---|
| `toms_storage:inventory_connector` | Full cube, strength 3, wood, axe, BFS scan, RMB usage toast | `blocked:GAP-01,GAP-04,GAP-05` | BFS, double-chest dedup, loop rejection, trims, cables, and usage toast done. Needs vanilla `meta_id` + `port_slot_count` + atomic transfer (`GAP-01`), vanilla hopper/multi-slot `PortBus` (`GAP-04`), wood sound (`GAP-05`). |
| `toms_storage:storage_terminal` | `facing` (4) + `pos` (`center/up/down`) + `waterlogged`, 6px slab, light 6, wood | `blocked:GAP-05` | 6-way `facing`, `MSH2` 6px slab, light 6, GUI done. Needs `MBSP` for 12-way floor/ceiling rotation, `SimpleWaterloggedBlock`, and wood sound (`GAP-05`). |
| `toms_storage:crafting_terminal` | Same as `storage_terminal` + 3x3 matrix + drop on break | `blocked:GAP-05,GAP-10` | 3x3 grid, `MRC2` matching, shift-craft, refill, clear, JEI `[+]`, break drop done. Needs `GAP-05` and special recipes/remainders (`GAP-10`). |
| `toms_storage:open_crate` | `facing` (6, toward player), full cube, wood, exposes front `ItemEntity`s | `blocked:GAP-04,GAP-05,GAP-10` | Placement, spawn, whole-entity extract done. Needs zero-velocity spawn and atomic partial `ItemEntity` split (`GAP-10`), vanilla hopper (`GAP-04`), wood sound (`GAP-05`). |
| `toms_storage:trim` | Full cube, tickless, wood, `IPaintable` (converts to `painted_trim`) | `blocked:GAP-02,GAP-05` | Bridging and paint conversion done. Needs mimic rendering (`GAP-02`) and wood sound (`GAP-05`). |
| `toms_storage:painted_trim` | Full cube, wood, `IPaintable`, hidden from tab, pick-block `trim`, highlight `0x888888` | `blocked:GAP-02,GAP-05` | Paint persistence, axe scrape, atomic `meta_id` drop, highlight done. Needs dynamic `BlockState` mimic rendering (`GAP-02`) and wood sound (`GAP-05`). |
| `toms_storage:level_emitter` | `facing` (6, outward) + `powered`, compound shape, cutout torch, weak 15 all / strong 15 front, dust particle | `blocked:GAP-05,GAP-10` | Compound `MSH2`, outward flip on place, `>`/`<` logic, `redstone_set`, `powered` sync, GUI done. Needs directional `getDirectSignal` + dust particle (`GAP-10`), `BLK_FACE_CLICKED_OUTWARD` + wood sound (`GAP-05`). |
| `toms_storage:inventory_cable` | `up/down/north/south/east/west` + `waterlogged`, 4x4 pipe, wood | `blocked:GAP-05` | Dynamic 6-way `batch3d` mesh with real `inventory_cable.png` verified live. Needs `MBSP` 6-way bool props for per-arm `MSH2` collision/outline and `SimpleWaterloggedBlock` (`GAP-05`). |
| `toms_storage:inventory_cable_framed` | 6-way bool props, full cube, non-occluding, `IPaintable`, highlight `0xFF0000` | `blocked:GAP-02,GAP-05` | Frame + live `batch3d` 6-way cable, paint state, scrape, drop, highlight done. Needs mimic rendering (`GAP-02`) and `GAP-05`. |
| `toms_storage:basic_inventory_hopper` | `facing` (6, clicked opp) + `enabled`, compound shape, redstone disable, RMB filter | `blocked:GAP-05` | Import/export, filter-required-on-export, `IItemFilter` consume/refund/drop, redstone disable, cooldown done. Uses `STATE_ACTIVE` pending `MBSP` `enabled` + wood sound (`GAP-05`). |
| `toms_storage:inventory_interface` | Full cube, wood, bridges touching connector and cable network | `blocked:GAP-04,GAP-05` | Connector bridge and `PortBus` insert done. Needs vanilla hopper + multi-slot `PortBus` (`GAP-04`) and wood sound (`GAP-05`). |
| `toms_storage:filing_cabinet` | `facing` (4), full cube, stone, pickaxe, 512 slots of 1 unstackable item, drop on break | `blocked:GAP-04` | Full 512-slot `meta_id`-preserving storage, lock/unlock, GUI, break drop, save/load done. Needs vanilla hopper + multi-slot `PortBus` (`GAP-04`). |
| `toms_storage:inventory_cable_connector` | `facing` (6) + 6-way bool props, stepped plate + pipe, beacon link GUI | `blocked:GAP-05,GAP-08` | Stepped `MSH2`, 6-way plate, `batch3d` cable, filter wrap, beacon link logic & GUI done. Needs `MBSP` (`GAP-05`) and exact `BeaconBlockEntity` beam query (`GAP-08`). |
| `toms_storage:inventory_cable_connector_framed` | Same as cable connector, full cube, `IPaintable`, highlight `0xFFFF00` | `blocked:GAP-02,GAP-05,GAP-08` | Same as above plus mimic rendering (`GAP-02`). |
| `toms_storage:inventory_proxy` | `facing` (6, clicked opp), full cube, `IPaintable`, cycle-safe proxy, highlight `0x880088` | `blocked:GAP-02,GAP-04,GAP-05` | Proxy forwarding with 16-hop cycle guard, paint state, scrape, drop done. Needs mimic rendering (`GAP-02`), vanilla hopper (`GAP-04`), wood sound (`GAP-05`). |

## 2. Standalone Items (7) and Data Components (5)

| ID | Stack / Durability | Status | Notes / Gap |
|---|---|---|---|
| `toms_storage:paint_kit` | 1 / 100 (returns `minecraft:bucket`) | `blocked:GAP-02,GAP-09` | Sneak-sample, paint, damage counter, bucket return, sound done. Needs `BLOCK_OCCLUDES` (`GAP-02`), native `minecraft:damage` sync, and dynamic `getName`/tooltip in vanilla screens (`GAP-09`). |
| `toms_storage:wireless_terminal` | 1 / 0 | `blocked:GAP-09` | Raycast remote activate (default 16 blocks) + 3D target outline done. Needs vanilla-screen `appendHoverText` (`GAP-09`). |
| `toms_storage:adv_wireless_terminal` | 1 / 0 | `blocked:GAP-03,GAP-08,GAP-09` | Sneak-bind, range (64), beacon same-dim/cross-dim, loaded/valid checks, `B` keybind done. Needs Controls rebinding (`GAP-03`), exact beacon beam query (`GAP-08`), vanilla-screen tooltip (`GAP-09`). |
| `toms_storage:item_filter` | 1 / 0 | `blocked:GAP-09` | 3x3 phantom GUI, allow/deny, match components, locked-slot guard, `MCP1` persistence done. Needs vanilla-screen `CTRL` tooltip (`GAP-09`). |
| `toms_storage:polymorphic_item_filter` | 1 / 0 | `blocked:GAP-09` | Matches items already present in target inventory (no GUI in upstream). Needs vanilla-screen tooltip (`GAP-09`). |
| `toms_storage:tag_item_filter` | 1 / 0 | `blocked:GAP-06,GAP-09` | GUI, allow/deny, exact `ns:path` tag add/remove & `MTAG` eval done. Needs tag-name enumeration from sample item (`GAP-06`) and vanilla-screen `CTRL` tooltip (`GAP-09`). |
| `toms_storage:inventory_configurator` | 1 / 0 | `blocked:GAP-07,GAP-09,GAP-10` | GUI, priority/side/skip/keep_last/filter slot/nested filter GUI, single-select, HUD overlay, 3D outlines done. Needs `onItemUseFirst` on vanilla chests, left-click block hook for mass box select & connector highlight, `canDestroyBlocksInCreative=false`, and vanilla `BlockBreak` event (`GAP-07`), tooltip (`GAP-09`), no-depth lines (`GAP-10`). |

Data components (`toms_storage:paint_state`, `bound_pos`, `simple_item_filter`, `tag_filter`, `configurator`): all 5 implemented via canonical `MCP1` in `components.blood` and wrapped in `minecraft:custom_data`.

## 3. Creative Tab (1)

- `toms_storage:tab` (`itemGroup.toms_storage.tab` = `"Tom's Simple Storage"`), icon `toms_storage:storage_terminal` (linked via `add_creative_tab_with_icon`), 21 items (linked via `add_item_in_tab`), `painted_trim` set to `CREATIVE_TAB_HIDDEN`. Status: `done` (verified live in `01_creative_tab.png`).

## 4. Recipes (25), Loot Tables (15), Advancements (5), Tags (7)

- All 25 recipes in `data/toms_storage/recipe/` (19 shaped, 5 shapeless, 1 `smithing_transform` for `adv_wireless_terminal`): `done` (verified `mrcp2: 25` and 0 errors in live `26.4.1`). Note: fixed upstream typo in `inventory_cable_connector_framed_clean.json` (pointed at unframed connector).
- All 15 block loot tables in `data/toms_storage/loot_table/blocks/`: `done` (4 paintable blocks strip unregistered `copy_components` and drop `MCP1` `paint_state` in `on_block_break`).
- All 5 recipe-unlock advancements (`unlock_chest`, `unlock_dia_pearl`, `unlock_glowstone`, `unlock_netherite`, `unlock_redstone`): `done`.
- All 5 `toms_storage` tags (`block/inventory_configurator_skip`, `block/inventory_connector_skip`, `block/remote_activate`, `block/trims`, `item/trims`) + `minecraft:mineable/axe` (with `inventory_proxy` added) + `minecraft:mineable/pickaxe`: `done`. (`c:*` tags provided by Marrow `c_tags`.)

## 5. GUIs, HUDs, and Tooltips (8 Screens + 2 Overlays)

| Screen / Overlay | Status | Notes / Gap |
|---|---|---|
| Storage Terminal (`0x5401`) | `blocked:GAP-01,GAP-06,GAP-09` | Verified live (`03_storage_terminal_gui.png`). Search (`|`, AND, `@mod`, `#tag`, `$comp`), 6 sort modes, asc/desc, 3 control modes, ghost/Shift-freeze, tall/auto, search-mode popup, scrollbar, offhand slot, stats & beacon badges, JEI exclusions done. Substring `#tag` needs `GAP-06`; vanilla `$comp`/tooltip search & stored-item enchantment tooltips need `GAP-09`; vanilla-chest `meta_id` items need `GAP-01`. |
| Crafting Terminal (`0x5402`) | `blocked:GAP-01,GAP-06,GAP-09,GAP-10` | Verified live (`04_crafting_terminal_gui.png`). 3x3 grid, clear `[x]`, arrow, 26px result slot, `P+`/`P-` pull toggle, shift-craft, auto-refill, JEI `[+]` transfer done. Special recipes and full `getRemainingItems` need `GAP-10`. |
| Level Emitter (`0x5403`) | `done` | Verified live (`05_level_emitter_gui.png`). `>`/`<`, `+`/`-` `1/10/100/1000` (Shift `1/16/32/64`), phantom slot, numeric field. |
| Inventory Link (`0x5404`) | `blocked:GAP-08` | Built with beacon level label, name box, `Pub`/`Prv`, create, recessed scrollable list, owner tooltip, edit/delete. Exact beacon beam query needs `GAP-08`; live screenshot pending final E2E pass. |
| Item Filter (`0x5405`) | `done` | Verified live (`07_item_filter_gui.png`). 3x3 phantom grid, allow/deny, match components, locked slot. |
| Tag Item Filter (`0x5406`) | `blocked:GAP-06` | Verified live (`08_tag_filter_gui.png`). Sample slot, dual recessed lists, `+`/`-`, allow/deny, manual `ns:path` input. Auto-populating sample item's tag list needs `GAP-06`. |
| Inventory Configurator (`0x5407`) | `blocked:GAP-07` | Verified live (`09_configurator_gui.png`). 7 side buttons, filter slot (RMB opens nested filter GUI), status summary. Opening on bare RMB of vanilla chests needs `GAP-07`. |
| Filing Cabinet (`0x5408`) | `blocked:GAP-09` | Verified live (`06_filing_cabinet_gui.png`). 5x9 scrollable window over 512 slots, locked slot 512, `used/512`. Enchantment/custom-name tooltips for stored vanilla `meta_id` items need `GAP-09`. |
| Configurator HUD Overlay | `done` | Sharp translucent top-left plate when holding `inventory_configurator`; suppressed on vanilla screens and F1. |
| Actionbar Toast Overlay | `blocked:GAP-10` | Client-rendered transient overlay via `tomsstorage:s2c` (no `.Host` cap). Native `ServerPlayer.sendOverlayMessage` needs `GAP-10`. |

## 6. Keybinds (1), Config (15), Networking, Audio, Localization (7)

- **Keybind:** `key.toms_storage.open_terminal` (`KEY_B`, `GAMEPLAY`, `IN_GAME`): `blocked:GAP-03` (registered in `TBL_KEYBIND`, default `B` wired via `Input.key_just_pressed`; Controls-screen registration & rebind query missing in `mc264`).
- **Config:** All 15 options in `config.blood`: `done`.
- **Networking:** `tomsstorage:c2s` (22 bounded opcodes, rate-limited 64/tick), `tomsstorage:s2c` (toast), `marrow:recipe_transfer` + `marrow:jei_transfer_result`: `done` (full multiplayer dedicated-server S2C terminal snapshot sync to be verified on final pass).
- **Audio:** Zero custom sounds; vanilla `item.bucket.empty` and `item.axe.strip` via `WorldWrite.play_sound`: `blocked:GAP-10` (dedicated-server `ServerLevel.playSound` path).
- **Localization:** 7 files (`en_us`, `fr_fr`, `ja_jp`, `ko_kr`, `pt_br`, `ru_ru`, `zh_cn`), 1,312 keys total: `done`.

## 7. Cross-Mod Interop & Security Invariants

- **`ns != mod.id` (`tomsstorage` vs `toms_storage`):** `done` (verified working in `marrow fuse`, `marrow pack`, and live `mc264`).
- **`JEI` interop:** `Ui.r#region(..., true)` exclusions on all panels/sidebars/offhand/popups + `marrow:recipe_transfer` (`JeiTransferC2sV2` / `JeiTransferResultS2c`): implemented; live JEI co-load E2E and bidirectional search-sync check scheduled for post-unblock release gate.
- **`PortBus` & vanilla hoppers:** `blocked:GAP-04` (single-stack `PortBus` insert/extract wired; multi-slot `PortBus` and `MarrowBlock.getContainer` pending).
- **Conservation & anti-exploit:** Double-chest dedup, connector loop rejection, proxy cycle guard, shulker-in-shulker rejection, locked-slot guard, rapid `PickupAllMatching`, cursor refund on close/break/leave/shutdown, fail-closed `meta_id != 0` on vanilla containers (never strips enchantments), 500-step randomized conservation fuzz: `done` (atomic server-side vanilla `storage_transfer` pending `GAP-01`).
- **Final release gate (deferred until core gaps close):** Full interactive gameplay E2E + save/quit/reload + JEI co-load + `1280x720` (`guiScale: 2`) AND `3440x1440` (`guiScale: 3`) + `tomsstorage-demo.webm`/`.mp4` + extracted keyframes + zoomed crops + `v0.0.1` pre-release.
