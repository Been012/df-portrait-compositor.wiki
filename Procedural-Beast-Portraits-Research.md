# Procedural Beast Portraits: Research & Findings

This page documents all approaches tried to generate portraits for procedurally generated creatures (demons, forgotten beasts, titans) in Dwarf Fortress Premium. These creatures don't have pre-made portrait sprites — DF composites their sprites at runtime from body part tiles.

**Status: Unsolved.** The key blocker is resolving `pcg_layering` values to tile rectangle names. All approaches below have been tested and documented.

---

## Table of Contents

- [The Problem](#the-problem)
- [DF's Internal System](#dfs-internal-system)
- [Approach 1: Body-Part Mapping](#approach-1-body-part-mapping)
- [Approach 2: pcg_layering File-Order Indexing](#approach-2-pcg_layering-file-order-indexing)
- [Approach 3: PCGLayeringType Enum](#approach-3-pcglayeringtype-enum)
- [Approach 4: DFHack Texture Registry](#approach-4-dfhack-texture-registry)
- [Approach 5: DFHack C++ Plugin](#approach-5-dfhack-c-plugin)
- [What We Know](#what-we-know)
- [What Would Solve It](#what-would-solve-it)
- [Example Demon Data](#example-demon-data)

---

## The Problem

Procedurally generated creatures (DEMON_27, FORGOTTEN_BEAST_1, etc.) have the `GENERATED` flag in their creature raw. Unlike normal creatures (DOG, CAT, ELF) which have pre-made portrait sprites in `creature_domestic_portrait.png` etc., generated creatures have their sprites composed at runtime from tiles in `beasts.png`, `beasts_organics.png`, and `beasts_decorations.png`.

DF knows which tiles to use via the `graphics_layer_set` on the creature raw, where each layer has a `pcg_layering` value that references a specific tile rectangle. We cannot resolve these values to actual tile positions.

---

## DF's Internal System

### graphics_layer_set Structure

Each generated creature has `raw.graphics.graphics_layer_set`, a vector of `creature_graphics_layer_setst` objects. Each set contains `graphics_layer`, a vector of `creature_graphics_layerst` objects.

Each layer has:

| Field | Type | Description |
|-------|------|-------------|
| `pcg_layering` | int32 | Index into unknown tile registry ("PCGLayeringType, gigantic enum") |
| `use_color_palette_token` | string | Per-layer color name (e.g. "CRIMSON", "LIME") |
| `texpos[3][2]` | int32 arrays | Runtime GPU texture positions (populated on-demand, usually [0,0]) |
| `token` | string | Always empty for generated creatures |
| `use_standard_beast_palette_row` | int32 | Usually -1 |
| `flags[32]` | bitfield | Layer flags |

### Beast Tile System

DF's `graphics_beasts.txt` defines 709 `TILE_GRAPHICS_RECTANGLE` entries mapping named tiles to positions on `beasts.png`:

```
[TILE_GRAPHICS_RECTANGLE:BEASTS:18:0:3:2:BEAST_SCORPION]
[TILE_GRAPHICS_RECTANGLE:BEASTS:18:2:3:2:BEAST_SCORPION_MANDIBLES_BACK]
```

Each rectangle is 3x2 tiles (96x64 pixels at 32px/tile). Body types include: AMORPHOUS, SNAKE, WORM_LONG, WORM_SHORT, INSECT, SPIDER, SCORPION, HUMANOID, BIPEDAL_DINOSAUR, QUADRUPED_BULKY, QUADRUPED_SLINKY, WALRUS. Each body type has attachments: WINGS_BAT/FEATHERED/LACY, MANDIBLES, SHELL, TRUNK, ANTENNAE, EYE_ONE/TWO/THREE, HORN, TAIL, QUILLS, PLATES, PROBOSCIS.

Additional files: `graphics_beasts_small.txt` (301 entries), `graphics_werebeasts.txt` (72 entries). Total: 1,082 tile definitions.

### Base Creature Color

The creature's body color comes from `raw.color[0]` (DF's classic 16-color palette) and `raw.color[2]` (bright flag). This is separate from the per-layer `use_color_palette_token` colors. Example: "Light Blue Demon" has `color[0]=3` (CYAN).

---

## Approach 1: Body-Part Mapping

**Idea:** Count legs, arms, wings, eyes from `caste.body_info.body_parts` and map to a beast body type.

**Implementation:** Built a Python compositor that maps body part counts to sprite types:
- 0 legs + ANTENNA → INSECT
- MANDIBLE + STINGER → SCORPION
- ARM_UPPER/ARM_LOWER → HUMANOID
- Single BODY (not split) + few parts → AMORPHOUS/WORM
- 4 legs → QUADRUPED

**Result: Failed.** Body-part counting can't distinguish between different body plans that share the same part counts. Two quadrupeds with 4 legs get the same sprite even if one looks like a dog and the other like a crocodile. The generated portraits didn't match in-game appearances for any demon.

**Body part categories available from DFHack:**
```lua
local body = caste.body_info
for i = 0, #body.body_parts - 1 do
    local bp = body.body_parts[i]
    -- bp.category: "LEG_FRONT", "ARM_UPPER", "WING", "STINGER", etc.
    -- bp.token: "RUA", "TAIL_STINGER", "RWING", etc.
end
```

---

## Approach 2: pcg_layering File-Order Indexing

**Idea:** The `pcg_layering` values might be sequential indices into the TILE_GRAPHICS_RECTANGLE entries, loaded in file order.

**Testing:** Built a global index from all TILE_GRAPHICS_RECTANGLE entries across:
1. `graphics_beasts.txt` (709 entries, indices 0-708)
2. `graphics_beasts_small.txt` (301 entries, indices 709-1009)
3. `graphics_werebeasts.txt` (72 entries, indices 1010-1081)
4. Various interface/mod files (742+ entries)

**Result: Partially worked, then failed.**

Some low pcg values seemed to map correctly:
- pcg 17 → BEAST_WORM_LONG (for Leech Monster — a worm body makes sense)
- pcg 24 → BEAST_WORM_LONG_WINGS_BAT_BACK
- pcg 118 → BEAST_HUMANOID_WINGS_LACY_BACK

But when rendered, the resulting sprites did NOT match in-game appearances. The apparent matches for low pcg values were coincidental.

Values above 1081 consistently mapped to interface elements (BUILDING_INFO_ANIMAL_TRAP, ADVENTURE_INTERACT, etc.) regardless of file ordering, confirming the index is not file-order based.

**Orderings tested:**
- beasts → beasts_small → werebeasts → interface
- beasts → beasts_small → werebeasts → mods → interface
- All permutations of mod/interface/adv_env ordering
- None produced beast tile names for pcg > 1081

---

## Approach 3: PCGLayeringType Enum

**Idea:** The df-structures XML describes `pcg_layering` as "PCGLayeringType, gigantic enum". If DFHack exposes this enum, we can resolve `df.PCGLayeringType[pcg_value]` directly.

**Testing:**
```lua
pcall(function()
    local enum = df.PCGLayeringType
    -- Returns nil — enum not defined
end)
```

**Result: Not available.** The PCGLayeringType enum is noted in df-structures comments but has not been defined/mapped by the DFHack team. It's marked as "gigantic" (probably thousands of values auto-generated from tile definitions).

**Source:** [df-structures/df.creature.xml](https://github.com/DFHack/df-structures/blob/master/df.creature.xml) — `<int32_t name='pcg_layering'/> bay12: PCGLayeringType, gigantic enum`

---

## Approach 4: DFHack Texture Registry

**Idea:** DF's runtime texture system might have a lookup table mapping pcg_layering to tile data.

**Tested paths:**
- `df.global.world.raws.graphics` → **Does not exist** in DF Premium
- `df.global.enabler.textures.raws` → 168,911 entries, but raw pixel data, not structured metadata
- `df.global.gps` → Screen rendering data, not tile definitions
- `dfhack.textures` module → Only has `loadTileset`, `createTile`, `getTexposByHandle` — no lookup functions
- `creature_graphics_layerst.texpos[3][2]` values → All [0,0] (not populated until render time)

**Result: No accessible lookup table.** The tile registry is internal to DF's rendering pipeline and not exposed through any DFHack-accessible data structure.

---

## Approach 5: DFHack C++ Plugin

**Idea:** A compiled C++ DFHack plugin could access DF's internal memory structures that Lua can't reach.

**Assessment:** Even a C++ plugin can't help because:
1. The PCGLayeringType enum isn't defined in df-structures
2. Without the enum, there's no type-safe way to index into DF's tile registry
3. The tile registry's memory location and structure are unknown

A plugin COULD potentially:
- Scan DF's memory for the tile registry by pattern matching
- Hook into DF's rendering code to intercept tile compositing
- Force-render a creature sprite and capture the output

But this would be fragile, version-specific, and complex to maintain.

---

## What We Know

### Data We CAN Extract from DFHack

For each procedurally generated creature:

```lua
-- Body parts
local caste = raw.caste[unit.caste]
local body = caste.body_info
-- body.body_parts[i].category ("LEG_FRONT", "ARM_UPPER", "WING", etc.)
-- body.body_parts[i].token ("RUA", "TAIL_STINGER", "RWING", etc.)

-- Graphics layers
local gls = raw.graphics.graphics_layer_set
local layers = gls[0].graphics_layer
-- layers[i].pcg_layering (unresolvable int32)
-- layers[i].use_color_palette_token ("CRIMSON", "LIME", etc.)

-- Base color
raw.color[0]  -- DF 16-color palette index (0-7)
raw.color[2]  -- bright flag (0 or 1)

-- Body size
caste.body_size[#caste.body_size - 1]

-- Flags
raw.flags.GENERATED  -- true for procedural creatures
```

### DF's 16-Color Palette

| Index | Normal | Bright |
|-------|--------|--------|
| 0 | Black | Dark Gray |
| 1 | Blue | Light Blue |
| 2 | Green | Light Green |
| 3 | Cyan | Light Cyan |
| 4 | Red | Light Red |
| 5 | Magenta | Light Magenta |
| 6 | Brown | Yellow |
| 7 | Light Gray | White |

---

## What Would Solve It

1. **DFHack defines PCGLayeringType enum** — A one-line Lua call `df.PCGLayeringType[pcg_value]` would resolve to the tile name. All compositing infrastructure is ready in [experimental/beast_compositor.py](https://github.com/Been012/df-storyteller/blob/main/experimental/beast_compositor.py).

2. **DFHack exposes a tile_graphics_rectangle lookup** — A C++ function that maps pcg_layering to (sheet, x, y, w, h, name).

3. **DF exports creature sprites** — If DF had a built-in export or DFHack added a `render-creature-sprite` command.

---

## Example Demon Data

Data captured from a real fortress via DFHack:

| Demon | Body Parts | Features | Color | pcg range | Layer Colors |
|-------|-----------|----------|-------|-----------|-------------|
| DEMON_27 "Light Blue Demon" | 4leg/0arm/0wing/2eye, 36 parts | MANDIBLE, STINGER, TAIL | Cyan (3) | 1144-1463 | CRIMSON, RED, CINNAMON, BLACK, LIME |
| DEMON_6 "Brine Monster" | 4leg/0arm/2wing/0eye, 23 parts | HORN | Gray (7) | 1066-1591 | WHITE |
| DEMON_4 "Steam Ghost" | 0leg/0arm/0wing/0eye, 5 parts | TAIL, TRUNK | Gray (7) | 933-1527 | (none) |
| DEMON_16 "Skink Demon" | 4leg/4arm/0wing/4eye, 56 parts | TAIL | Gray (7) | 1092-1602 | LAVENDER, YELLOW, BUFF, RASPBERRY_PINK, CINNAMON |
| DEMON_24 "Leech Monster" | 0leg/0arm/2wing/0eye, 7 parts | (none) | Magenta (5) | 17-622 | PALE_PINK, DARK_BROWN, CARMINE, WHITE |
| DEMON_1 "Snow Devil" | 4leg/0arm/0wing/0eye, 12 parts | TAIL x2 | Gray (7) | 139-784 | WHITE |
| DEMON_2 "Steam Banshee" | 4leg/4arm/0wing/0eye, 17 parts | SHELL | Gray (7) | 105-687 | (none) |
| DEMON_3 "White Haunt" | 4leg/0arm/0wing/0eye, 17 parts | HORN x4, PROBOSCIS | Gray (7) | 139-844 | WHITE |
| DEMON_20 "Dimetrodon Monster" | 4leg/0arm/2wing/4eye, 55 parts | TAIL | Cyan (3) | 159-874 | SLATE_GRAY, SEPIA, CROCUS_PURPLE, TAUPE_PURPLE, BROWN, ZESTY_GREEN, SILVER |
| DEMON_23 "Eucalyptus Demon" | 4leg/0arm/2wing/0eye, 43 parts | ANTENNA | Cyan (3) | 1066-1379 | EUCALYPTUS, DARK_CHESTNUT, CREAM, BURNT_SIENNA, RAW_UMBER, BLACK, PALE_CHESTNUT, SEPIA, CINNAMON |

### Full Body Part Categories (per demon)

```
DEMON_27: BODY_LOWER=1, BODY_UPPER=1, BRAIN=1, EYE=2, FOOT_FRONT=2, FOOT_REAR=2, 
  GUTS=1, HEAD=1, HEART=1, LEG_FRONT=2, LEG_REAR=2, LUNG=2, MANDIBLE=2, MOUTH=1, 
  NECK=1, RIB_FALSE=2, RIB_FLOATING=2, RIB_TRUE=2, SKULL=1, SPINE=3, STINGER=1, 
  TAIL=1, TONGUE=1, TOOTH=1

DEMON_4: BODY=1, HEAD=1, NECK=1, NOSE=1, TAIL=1

DEMON_24: BODY=1, BRAIN=1, GUTS=1, HEART=1, MOUTH=1, WING=2
```
