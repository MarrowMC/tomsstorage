# Parity Manifest: Tom's Simple Storage (`tomsstorage` / `toms_storage`)

- **Upstream:** `https://github.com/tom5454/Toms-Storage` (`snapshot` branch, version `2.13.0`, Minecraft `26.4`)
- **Pinned commit:** `1f77614b58ebfebb189c5634d840fcd9eddbc8f8` (2026-12-11)
- **License:** MIT (`LICENSE` blob `0b6a212b940891e07ec02e22f5d0d19cdd7845d6`)
- **Marrow snapshot verified:** `47465913` (`marrow 0.3.7`, `SDK_SCHEMA_HASH=0x820F30BED43AFD52`, `ABI_SCHEMA_HASH=0x85489C13272F9C82`)
- **Target Minecraft:** `26.4.1`
- **Overall status:** `100%` (`SHIPPED` `v0.0.1`: `0` remaining, `0` blocked; `marrow check --strict-wiring` 0 violations, `marrow test` 17/17, live `26.4.1` E2E 904/904 with save/quit/relaunch at `1280x720` `guiScale: 2`, 138/138 at `3440x1440` `guiScale: 3`, 57/57 JEI co-load, 677/677 demo recording)

## Summary Counts

| Surface | Upstream Count | Done | Remaining | Blocked | Notes |
|---|---:|---:|---:|---:|---|
| Blocks | 15 | 15 | 0 | 0 | All 15 registered with `MBSP`, `MSH2`, `BlockSound`, `MBLX`, and `SimpleWaterloggedBlock` |
| Standalone items | 7 | 7 | 0 | 0 | 22 total items including 15 block-items |
| Creative tabs | 1 | 1 | 0 | 0 | `toms_storage:tab`, 21 items, `painted_trim` hidden |
| Data components | 5 | 5 | 0 | 0 | Canonical `MCP1` (`minecraft:custom_data["marrow:mcp1"]`) + `marrow:mimic` |
| Recipes | 25 | 25 | 0 | 0 | All 25 load in live `26.4.1` with 0 errors (1 upstream typo fixed) |
| Loot tables | 15 | 15 | 0 | 0 | Painted blocks drop with `MCP1` `paint_state` + `marrow:mimic` in `on_block_break` |
| Advancements | 5 | 5 | 0 | 0 | All 5 recipe-unlock advancements load cleanly |
| Tags | 7 | 7 | 0 | 0 | 5 `toms_storage` + 2 `minecraft:mineable/*` (`c:*` via Marrow `c_tags`) |
| Entities / Effects / Fluids / Worldgen | 0 | 0 | 0 | 0 | None in upstream |
| GUIs / Menus | 8 | 8 | 0 | 0 | All 8 built with native `kit_vanilla` pixel-art bevels |
| Keybinds | 1 | 1 | 0 | 0 | `key.toms_storage.open_terminal` (`B`, Gameplay, `TBL_KEYBIND` + `Input.keybind_just_pressed`) |
| Commands | 0 | 0 | 0 | 0 | None in upstream |
| Config options | 15 | 15 | 0 | 0 | All 15 with exact defaults and clamping |
| Custom sounds | 0 | 0 | 0 | 0 | Uses vanilla `item.bucket.empty` and `item.axe.strip` via `WorldWrite.play_sound` |
| Localizations | 7 | 7 | 0 | 0 | 1,312 total keys across `en_us`, `fr_fr`, `ja_jp`, `ko_kr`, `pt_br`, `ru_ru`, `zh_cn` |

## 1. Blocks (15)

| ID | Upstream Props / Shape / Sound | Status | Verification Notes |
|---|---|---|---|
| `toms_storage:inventory_connector` | Full cube, strength 3, wood, axe, BFS scan, RMB usage actionbar, LMB highlight | `done` | `port_info` + `storage_transfer_ex` (full `meta_id`, `keep_per_slot`, `maxStack`, `canPlaceItem`), double-chest dedup, loop rejection, `PORT_FLAG_DYNAMIC` `on_port_io`, comparator, `BLK_ATTACK_INTERACT`, `BlockSound.Wood`. |
| `toms_storage:storage_terminal` | `facing` (4) + `pos` (`center/up/down`) + `waterlogged`, 6px slab, light 6, wood | `done` | 12-way `MBSP` `pos` + `STATE_FACING` + 12 `MSH2` shapes, `SimpleWaterloggedBlock`, light 6, `BlockSound.Wood`, verified live (`pos=center` and `pos=down`). |
| `toms_storage:crafting_terminal` | Same as `storage_terminal` + 3x3 matrix + drop on break | `done` | 12-way `MBSP`, live `marrow.match_crafting_3x3` (special recipes + exact `meta_id` remainders), shift-craft, auto-refill, clear, JEI `[+]`, break drop, `BlockSound.Wood`. |
| `toms_storage:open_crate` | `facing` (6, toward player), full cube, wood, exposes front `ItemEntity`s | `done` | Zero-velocity `drop_item_ex`, atomic partial `entity_item_take`, `PORT_FLAG_DYNAMIC` `on_port_io` (vanilla hopper push/pull verified live), `BlockSound.Wood`. |
| `toms_storage:trim` | Full cube, tickless, wood, `IPaintable` (converts to `painted_trim`) | `done` | Network bridging, `Paint Kit` conversion to `painted_trim` with `Gpu.set_block_mimic`, `BlockSound.Wood`. |
| `toms_storage:painted_trim` | Full cube, wood, `IPaintable`, hidden from tab, pick-block `trim`, highlight `0x888888` | `done` | Dynamic `Gpu.set_block_mimic` (S2C synced, restored on load/join), `marrow:retextured` item model, `MBLX` `clone_item = trim`, axe scrape reverts to `trim` and damages axe, atomic `meta_id` drop, `BlockSound.Wood`. |
| `toms_storage:level_emitter` | `facing` (6, outward) + `powered`, compound shape, cutout torch, weak 15 all / strong 15 front, dust particle | `done` | `BLK_FACE_CLICKED_OUTWARD`, compound `MSH2`, `redstone_set_sided` (weak 15 all / strong 15 outward `facing`, verified through solid stone to redstone lamp), `spawn_particle` redstone dust, `BlockSound.Wood`. |
| `toms_storage:inventory_cable` | `down/up/north/south/west/east` + `waterlogged`, 4x4 pipe, wood | `done` | 6-way `MBSP` bool props, upstream multipart blockstate, 64 `MSH2` shapes, `SimpleWaterloggedBlock` (`waterlogged=true` verified live), `BlockSound.Wood`. |
| `toms_storage:inventory_cable_framed` | 6-way bool props, full cube, non-occluding, `IPaintable`, highlight `0xFF0000` | `done` | 6-way `MBSP` multipart blockstate, `Gpu.set_block_mimic`, `marrow:retextured` item model, axe scrape, atomic drop, `BlockSound.Wood`. |
| `toms_storage:basic_inventory_hopper` | `facing` (6, clicked opp) + `enabled`, compound shape, redstone disable, RMB filter | `done` | `MBSP` `enabled` bool prop, import/export, filter-required-on-export, `IItemFilter` consume/refund/drop, redstone disable, cooldown, `BlockSound.Wood`. |
| `toms_storage:inventory_interface` | Full cube, wood, bridges touching connector and cable network | `done` | Connector bridge, `PORT_FLAG_DYNAMIC` `on_port_io`, comparator, `BlockSound.Wood`. |
| `toms_storage:filing_cabinet` | `facing` (4), full cube, stone, pickaxe, 512 slots of 1 unstackable item, drop on break | `done` | 512-slot `meta_id`-preserving storage (JVM-range `meta_id`s pinned across saves), `PORT_FLAG_DYNAMIC` `on_port_io` (vanilla hopper push/pull + stackable reject verified live), comparator (`powered=true` verified live), `BlockSound.Stone`. |
| `toms_storage:inventory_cable_connector` | `facing` (6) + 6-way bool props, stepped plate + pipe, beacon link GUI | `done` | `MBSP` 6-way bool props, upstream multipart blockstate, 384 `MSH2` shapes, `WorldRead.beacon_level`, `Inventory Link` GUI, `BlockSound.Wood`. |
| `toms_storage:inventory_cable_connector_framed` | Same as cable connector, full cube, `IPaintable`, highlight `0xFFFF00` | `done` | Same as above plus `Gpu.set_block_mimic` and `marrow:retextured` item model. |
| `toms_storage:inventory_proxy` | `facing` (6, clicked opp), full cube, `IPaintable`, cycle-safe proxy, highlight `0x880088` | `done` | 16-hop cycle guard, `Gpu.set_block_mimic` (biome-tinted `grass_block` verified live), `marrow:retextured` item model, `PORT_FLAG_DYNAMIC` `on_port_io`, comparator, `BlockSound.Wood`. |

## 2. Standalone Items (7) and Data Components (5)

| ID | Stack / Durability | Status | Verification Notes |
|---|---|---|---|
| `toms_storage:paint_kit` | 1 / 100 (returns `minecraft:bucket`) | `done` | Requires both `BLOCK_OCCLUDES` and `BLOCK_FULL_CUBE` (rejects slabs and glass live), preserves `minecraft:damage` across re-sampling, `damage_player_item` + bucket return on break, dynamic `TOOLTIP_KIND_NAME` (`Paint Kit (Grass Block)`), `SHIFT` tooltip. |
| `toms_storage:wireless_terminal` | 1 / 0 | `done` | Raycast remote activate (default 16 blocks, verified live at 10 blocks), 3D target outline, `on_item_tooltip` with configured reach. |
| `toms_storage:adv_wireless_terminal` | 1 / 0 | `done` | Sneak-bind, base range 64 (out-of-range reject verified at 85 blocks), `WorldRead.beacon_level` same-dim (120 blocks) and cross-dim (Nether) verified live, rebindable `KeyB` (`Input.keybind_just_pressed`), bound-pos tooltip. |
| `toms_storage:item_filter` | 1 / 0 | `done` | 3x3 phantom GUI, allow/deny, match components, locked-slot guard, `MCP1` persistence, `CTRL` configuration tooltip. |
| `toms_storage:polymorphic_item_filter` | 1 / 0 | `done` | Matches items already present in target inventory (no GUI in upstream), `SHIFT` tooltip, verified single drop when filtered vanilla chest is broken. |
| `toms_storage:tag_item_filter` | 1 / 0 | `done` | Sample-item tag list auto-populated via `Data.entry_tags` (scrollable, hover tooltip), allow/deny, manual `ns:path` input, `CTRL` configuration tooltip. |
| `toms_storage:inventory_configurator` | 1 / 0 | `done` | `ITEM_USE_FIRST` (`onItemUseFirst` bare RMB on vanilla chests), `ITEM_NO_CREATIVE_BREAK`, `HOOK_BLOCK_ATTACK` (LMB mass AABB select `< 64`, sneak+LMB abort, LMB connector highlight), `BEAM_NO_DEPTH` 2px wireframes, atomic vanilla `on_block_break` filter drop (verified count = 1). Note: upstream `2.13.0` has no copy/paste mode; none added. |

Data components (`toms_storage:paint_state`, `bound_pos`, `simple_item_filter`, `tag_filter`, `configurator`): all 5 implemented via canonical `MCP1` in `components.blood` (plus `marrow:mimic` for `marrow:retextured` painted block items), with live `WorldRead.component_export` fallback for JVM-range `meta_id`s.

## 3. Creative Tab (1)

- `toms_storage:tab` (`itemGroup.toms_storage.tab` = `"Tom's Simple Storage"`), icon `toms_storage:storage_terminal`, 21 items, `painted_trim` set to `CREATIVE_TAB_HIDDEN`. Status: `done`.

## 4. Recipes (25), Loot Tables (15), Advancements (5), Tags (7)

- **Recipes (25):** 19 shaped, 5 shapeless, 1 `smithing_transform` (`adv_wireless_terminal`): `done`. Fixed upstream typo in `inventory_cable_connector_framed_clean.json` (pointed at unframed connector).
- **Loot tables (15):** `done`. The 4 paintable blocks strip unregistered `copy_components` and drop `MCP1` `paint_state` + `marrow:mimic` atomically via `Core.suppress_vanilla_drops()` in `on_block_break`.
- **Advancements (5):** `unlock_chest`, `unlock_dia_pearl`, `unlock_glowstone`, `unlock_netherite`, `unlock_redstone`: `done`.
- **Tags (7):** 5 `toms_storage` tags + `minecraft:mineable/axe` (with `inventory_proxy` added) + `minecraft:mineable/pickaxe`: `done`. (`c:*` tags provided by Marrow `c_tags`.)

## 5. GUIs, HUDs, and Tooltips (8 Screens + 2 Overlays)

| Screen / Overlay | Status | Verification Notes |
|---|---|---|
| Storage Terminal (`0x5401`) | `done` | Verified at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`). Live `name`, `@mod` (`Core.mod_name_for_namespace`), `#tag` (`Data.tag_ids` + `Data.entry_tags`), `$` tooltip/component (`Ui.item_tooltip_lines` + `component_export`), 6 sort modes, asc/desc, 3 control modes, Shift-freeze, tall mode (clears bottom hotbar), search-mode popup, scrollbar, offhand slot, stats & beacon badges, `SLOT_FLAG_*`, `set_screen_menu_meta`, JEI exclusions. |
| Crafting Terminal (`0x5402`) | `done` | Verified at `720p` and `3440x1440` with 8px bottom hotbar clearance. Live `match_crafting_3x3`, shift-craft (64 sticks auto-refilled from chest), cake craft with 3 empty bucket remainders + auto-refilled sugar/egg/wheat, `SLOT_FLAG_OUTPUT`, clear `[x]`, `P+`/`P-`, JEI `[+]` transfer. |
| Level Emitter (`0x5403`) | `done` | `>`/`<`, `+`/`-` `1/10/100/1000` (Shift `1/16/32/64`), phantom slot (`SLOT_FLAG_GHOST`), `EDIT_FLAG_BORDERLESS` numeric field. |
| Inventory Link (`0x5404`) | `done` | Verified live on level-4 beacon (`Beacon Level: 4`, `[P] Main Vault`, owner tooltip, `Make Private`, `Delete`, persisted across relaunch). |
| Item Filter (`0x5405`) | `done` | 3x3 phantom grid, allow/deny, match components, locked slot (`SLOT_FLAG_IGNORED`). |
| Tag Item Filter (`0x5406`) | `done` | 232px panel, sample slot auto-populating `Data.entry_tags` (`c:planks`, `minecraft:planks` untruncated), scrollable left well with hover tooltips, `+`/`-`, allow/deny, 15px `EDIT_FLAG_BORDERLESS` input box. |
| Inventory Configurator (`0x5407`) | `done` | Opens on bare RMB of vanilla chests (`ITEM_USE_FIRST`), 7 side buttons, filter slot (RMB opens nested filter GUI), status summary. |
| Filing Cabinet (`0x5408`) | `done` | 5x9 scrollable window over 512 slots, locked slot 512, `used/512`, full enchantment/custom-name tooltips and glint, persisted across relaunch. |
| Configurator HUD Overlay | `done` | Sharp translucent top-left plate when holding `inventory_configurator`; suppressed on vanilla screens and F1. |
| Actionbar Messages | `done` | Native `WorldWrite.send_player_message(..., MSG_KIND_ACTIONBAR, ...)` (verified live for connector highlight, usage, and out-of-range). |

## 6. Keybinds (1), Config (15), Networking, Audio, Localization (7)

- **Keybind:** `key.toms_storage.open_terminal` (`KEY_B`, `GAMEPLAY`, `IN_GAME`): `done` (`TBL_KEYBIND` registered in `Options -> Controls`, queried via `Input.keybind_just_pressed`).
- **Config:** All 15 options in `config.blood`: `done`.
- **Networking:** `tomsstorage:c2s` (22 bounded opcodes, rate-limited 64/tick), `tomsstorage:s2c` (mimic set/clear + toast), `marrow:recipe_transfer` + `marrow:jei_transfer_result`: `done`.
- **Audio:** Zero custom sounds; vanilla `item.bucket.empty` and `item.axe.strip` via `WorldWrite.play_sound` (including server-side `CMD_SERVER_SOUND`): `done`.
- **Localization:** 7 files (`en_us`, `fr_fr`, `ja_jp`, `ko_kr`, `pt_br`, `ru_ru`, `zh_cn`), 1,312 keys total: `done`.

## 7. Cross-Mod Interop & Verification Receipts

- **`ns != mod.id` (`tomsstorage` vs `toms_storage`):** `done`.
- **`JEI` co-load:** `done` (`tests/e2e/tomsstorage_jei_coload.json`: 57/57 passed, 0 traps, 0 overlap on Storage and Crafting Terminals).
- **Mouse Tweaks / menu metadata:** `done` (`Ui.set_screen_menu_meta` + `SLOT_FLAG_{PLAYER_INV,OUTPUT,GHOST,IGNORED}`).
- **`PortBus` & vanilla hoppers:** `done` (`PORT_FLAG_DYNAMIC` + `on_port_io` + multi-slot `port_slots_query` + `comparator_set`).
- **Conservation & anti-exploit:** `done` (synchronous `storage_transfer_ex`, double-chest dedup, connector loop rejection, proxy cycle guard, shulker-in-shulker rejection, locked-slot guard, cursor refund on close/break/leave/shutdown, 500-step randomized conservation fuzz).
- **Note on `26.4.1` `render_layer`:** `ItemBlockRenderTypes` does not exist in `26.4.1`; cutout is automatic from sprite alpha (verified live on `level_emitter` torch).
- **Excluded upstream files:** `textures/gui/**` and `atlases/gui.json` (all 8 GUIs rebuilt natively with `kit_vanilla.VanillaTheme.light()`), and unreferenced legacy `models/block/cable_connector/cable_connector.json`.
