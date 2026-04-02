# DF Premium Appearance Data: Undocumented Internals

This page documents Dwarf Fortress Premium (Steam) internal data structures for dwarf appearance that are not covered by the [DF Wiki Graphics Token page](https://dwarffortresswiki.org/index.php/Graphics_token) or [DFHack documentation](https://docs.dfhack.org/). Everything here was reverse-engineered by inspecting live data via DFHack Lua scripts and cross-referencing with the game's portrait graphics definition file.

All findings are specific to **DF Premium (Steam release)** and verified against DFHack 0.53.x. Classic DF may differ.

---

## Table of Contents

- [Tissue Length Index Layout](#tissue-length-index-layout)
- [HEAD Body Part Layer Indices](#head-body-part-layer-indices)
- [bp_appearance Structure](#bp_appearance-structure)
- [Appearance Modifier Types](#appearance-modifier-types)
- [Color Modifier Behaviour](#color-modifier-behaviour)
- [Tissue Style Enum](#tissue-style-enum)
- [PONY_TAILS vs PONY_TAIL](#pony_tails-vs-pony_tail)
- [Hairstyle Definitions](#hairstyle-definitions)

---

## Tissue Length Index Layout

`unit.appearance.tissue_length` and `unit.appearance.tissue_style` are parallel arrays. The number of entries differs by sex because males have facial hair tissues that females lack.

### Male (12 entries)

| Index | Tissue Template | Notes |
|-------|----------------|-------|
| 0, 1 | SIDEBURNS | Paired (left/right). On HEAD body part, layers 0-1. |
| 2 | CHIN_WHISKERS | Beard (chin). On HEAD body part, layer 2. |
| 3 | MOUSTACHE | On HEAD body part, layer 3. **Often misidentified as head hair.** |
| 4, 5 | EYEBROW | Paired. On HEAD body part, layers 4-5. Usually `len=-30000` (not grown). |
| 6, 7 | HAIR | Scalp hair (TOP and BACK). On HEAD body part, layers 6-7. **This is the actual head hair.** |
| 8, 9 | CHEEK_WHISKERS | On separate CHEEK body parts (L_CHEEK, R_CHEEK), not HEAD. |
| 10, 11 | N/A | Typically `len=-30000`. |

### Female (6 entries)

| Index | Tissue Template | Notes |
|-------|----------------|-------|
| 0, 1 | EYEBROW | Usually `len=-30000` or 0 with `style=4` (CLEAN_SHAVEN). |
| 2, 3 | HAIR | Scalp hair. |
| 4, 5 | N/A | `len=-30000`. |

### Key Pitfall

Index **[3] for males is MOUSTACHE, not head hair**. The actual head hair is at indices **[6, 7]**. This was the single biggest source of portrait generation errors during development — reading index [3] as head hair produces moustache length/style data, which can be wildly different from the actual scalp hair.

### How to Verify

The mapping is determined by `caste.bp_appearance.style_part_idx` and `style_layer_idx`. Each entry maps a tissue_length index to a body part + tissue layer:

```lua
local bpa = caste.bp_appearance
for i = 0, #bpa.style_part_idx - 1 do
    local part = bpa.style_part_idx[i]   -- body part index
    local layer = bpa.style_layer_idx[i] -- tissue layer on that part
    -- Look up: caste.body_info.body_parts[part].layers[layer].layer_name
end
```

---

## HEAD Body Part Layer Indices

The HEAD body part (typically `body_info.body_parts[3]` with token `HD`) has multiple tissue layers. These are added by body detail plans in this order:

| Layer Index | Tissue | Added By |
|-------------|--------|----------|
| 0, 1 | SIDEBURNS | `FACIAL_HAIR_TISSUE_LAYERS` |
| 2 | CHIN_WHISKERS | `FACIAL_HAIR_TISSUE_LAYERS` |
| 3 | MOUSTACHE | `FACIAL_HAIR_TISSUE_LAYERS` |
| 4, 5 | EYEBROW | Manually in `creature_standard.txt` |
| 6, 7 | HAIR (TOP, BACK) | `HEAD_HAIR_TISSUE_LAYERS` |
| 8 | SKIN | `VERTEBRATE_TISSUE_LAYERS` |
| 9 | FAT | `VERTEBRATE_TISSUE_LAYERS` |
| 10 | MUSCLE | `VERTEBRATE_TISSUE_LAYERS` |

These layer indices are used by `bp_appearance.layer_idx` when referencing specific tissue layers for appearance modifiers.

### Verifying Layer Names

```lua
local head_bp = caste.body_info.body_parts[3]  -- HD
for i = 0, #head_bp.layers - 1 do
    print(i, head_bp.layers[i].layer_name)
end
```

---

## bp_appearance Structure

`caste.bp_appearance` is **not** a simple list. It is a struct with indirection tables:

```
caste.bp_appearance
  .modifiers[]       -- 32 modifier definitions (bp_appearance_modifier objects)
  .modifier_idx[]    -- 106 entries: maps bp_modifiers[i] -> modifier definition index
  .part_idx[]        -- 106 entries: maps bp_modifiers[i] -> body part index
  .layer_idx[]       -- 106 entries: maps bp_modifiers[i] -> tissue layer index (-1 = body part itself)
  .style_part_idx[]  -- maps tissue_length[i] -> body part index
  .style_layer_idx[] -- maps tissue_length[i] -> tissue layer index
  .style_list_idx[]  -- maps tissue_length[i] -> style list reference
```

### Accessing a Modifier

To find the type and value of `unit.appearance.bp_modifiers[i]`:

```lua
local bpa = caste.bp_appearance
local body = caste.body_info

local mod_def_idx = bpa.modifier_idx[i]
local part_idx = bpa.part_idx[i]
local layer_idx = bpa.layer_idx[i]

local mod_def = bpa.modifiers[mod_def_idx]
local type_int = mod_def.modifier.type  -- numeric enum
local type_name = tostring(df.appearance_modifier_type[type_int])
local part_cat = string.upper(body.body_parts[part_idx].category)
local value = unit.appearance.bp_modifiers[i]

-- Now you know: modifier "type_name" on body part "part_cat" layer "layer_idx" = value
```

### Common Mistakes

- **`caste.bp_appearance_modifiers` does not exist.** This field name appears in some documentation but is not present in DF Premium. The correct path is `caste.bp_appearance.modifiers`.
- **`mod_def.modifier` is not a string.** It is an `appearance_modifierst` object. Access the type via `mod_def.modifier.type` which returns a numeric enum value.
- **`mod_def.modifier.type` is numeric.** Resolve it via `df.appearance_modifier_type[n]` to get the string name.

---

## Appearance Modifier Types

The `df.appearance_modifier_type` enum:

| Value | Name | Typical Body Parts |
|-------|------|--------------------|
| 0 | HEIGHT | body (via body_modifiers) |
| 1 | BROADNESS | HEAD (-1), NOSE |
| 2 | LENGTH | NOSE, HEAD layers (hair, sideburns) |
| 3 | CLOSE_SET | EYE |
| 4 | DEEP_SET | EYE |
| 5 | HIGH_POSITION | HEAD layers (eyebrows) |
| 6 | LARGE_IRIS | EYE |
| 7 | WRINKLY | HEAD layer 8 (SKIN), NOSE |
| 8 | CURLY | HEAD layers 6-7 (HAIR), 2-3 (beard) |
| 9 | CONVEX | NOSE |
| 10 | DENSE | HEAD layers 0-1 (SIDEBURNS), 2-3 (beard), 4-5 (EYEBROW), 6-7 (HAIR) |
| 11 | THICKNESS | various |
| 12 | UPTURNED | NOSE |
| 13 | SPLAYED_OUT | EAR |
| 14 | HANGING_LOBES | EAR |
| 15 | GAPS | MOUTH (teeth) |
| 16 | HIGH_CHEEKBONES | HEAD |
| 17 | BROAD_CHIN | HEAD |
| 18 | JUTTING_CHIN | HEAD |
| 19 | SQUARE_CHIN | HEAD |
| 20 | ROUND_VS_NARROW | EYE |
| 21 | GREASY | HEAD layers (HAIR) |
| 22 | DEEP_VOICE | (not visual) |
| 23 | RASPY_VOICE | (not visual) |

### Modifiers Used by Portrait Graphics

The portrait graphics definition file (`graphics_creatures_portrait_dwarf.txt`) uses `BP_APPEARANCE_MODIFIER_RANGE` with these specific modifiers:

| Modifier | Body Part | Range | Effect |
|----------|-----------|-------|--------|
| BROADNESS | HEAD | 0-99 / 100+ | Thin vs broad head shape |
| BROADNESS | NOSE | 0-99 / 101-200 | Narrow vs wide nose |
| ROUND_VS_NARROW | EYE | 0-99 | Narrow eyes |
| DEEP_SET | EYE | 101-200 | Deep-set eyes |
| UPTURNED | NOSE | 101-200 | Upturned nose |
| LENGTH | NOSE | 101-200 | Long nose |

Tissue density conditions (`TISSUE_MIN_DENSITY` / `TISSUE_MAX_DENSITY`) are used for eyebrows:

| Condition | Density Range | Result |
|-----------|---------------|--------|
| Dense | 110-150 | Thick/bushy eyebrows |
| Sparse | 50-90 | Thin eyebrows |
| Mid | (no density check) | Default eyebrows |

**Eyebrow density** comes from the DENSE modifier at **HEAD layer 4 or 5** (EYEBROW tissue), NOT layers 0-1 (which are SIDEBURNS).

---

## Color Modifier Behaviour

`unit.appearance.colors` is an array indexed by `caste.color_modifiers`. For dwarves, there are 5 color modifiers:

| Index | Tissue | Body Part Count | Behaviour |
|-------|--------|-----------------|-----------|
| 0 | Head hair | 6 (F) / 12 (M) | Randomized at birth. Unique per dwarf. |
| 1 | Facial hair | 6 (F) / 12 (M) | **Always returns GRAY.** Not randomized. |
| 2 | Eyebrow | 6 (F) / 12 (M) | **Always returns WHITE.** Not randomized. |
| 3 | Skin | 48 | Randomized at birth. Unique per dwarf. |
| 4 | Eyes | 2 | **Always returns WHITE.** Not randomized. |

### Key Finding

**DF Premium does not randomize beard, eyebrow, or eye colors.** Modifiers [1], [2], and [4] always resolve to default values (GRAY, WHITE, WHITE respectively) regardless of the dwarf. Only head hair (modifier [0]) and skin (modifier [3]) are truly randomized.

**Recommendation:** Use the head hair color (modifier [0]) for beard and eyebrow colors. This matches in-game visual appearance.

### Color Resolution

Each color modifier resolves through a chain: `colors[i]` -> `color_modifiers[i].pattern_index[colors[i]]` -> `descriptor_pattern` -> `descriptor_color.id`:

```lua
local cm = caste.color_modifiers[i]
local color_idx = unit.appearance.colors[i]
local pattern_id = cm.pattern_index[color_idx]
local pattern = df.descriptor_pattern.find(pattern_id)
local color = df.descriptor_color.find(pattern.colors[0])
local color_name = color.id  -- e.g. "PEACH", "DARK_BROWN", "GOLD"
```

### Distinguishing Modifiers

All three hair-type modifiers (head hair, facial hair, eyebrow) have the same body part count and the same `first_cat` (EYELID). They cannot be distinguished by body part count alone. Use the original index order: [0]=hair, [1]=facial hair, [2]=eyebrow.

---

## Tissue Style Enum

`unit.appearance.tissue_style[i]` stores a numeric value from the `df.tissue_style_type` enum:

| Value | Name | Portrait Graphics Shaping |
|-------|------|--------------------------|
| -1 | N/A | (tissue not styled) |
| 0 | NEATLY_COMBED | `TISSUE_MAY_HAVE_SHAPING:NEATLY_COMBED` |
| 1 | BRAIDED | `TISSUE_MAY_HAVE_SHAPING:BRAIDED` |
| 2 | DOUBLE_BRAIDS | `TISSUE_MAY_HAVE_SHAPING:DOUBLE_BRAIDS` |
| 3 | PONY_TAIL | `TISSUE_MAY_HAVE_SHAPING:PONY_TAILS` |
| 4 | CLEAN_SHAVEN | No hair rendered (length effectively 0) |

The available styles per tissue category are defined by the civilization entity at `entity_raw.tissue_styles`:

```lua
local civ = df.historical_entity.find(df.global.plotinfo.civ_id)
local styles = civ.entity_raw.tissue_styles
-- styles[0].name = "HAIR", styles[0].preferred_shapings = {0,1,2,3,4}
-- styles[1].name = "SIDEBURNS", styles[1].preferred_shapings = {0,1,4}
-- styles[2].name = "MOUSTACHE", styles[2].preferred_shapings = {0,4}
-- styles[3].name = "BEARD", styles[3].preferred_shapings = {0,1,2,4}
```

---

## PONY_TAILS vs PONY_TAIL

The tissue style enum uses `PONY_TAIL` (singular):
```
df.tissue_style_type[3] = "PONY_TAIL"
```

But the portrait graphics definition file uses `PONY_TAILS` (plural):
```
[TISSUE_MAY_HAVE_SHAPING:PONY_TAILS]
```

Any code that maps between these must account for this naming mismatch. All other shaping names (NEATLY_COMBED, BRAIDED, DOUBLE_BRAIDS) are consistent between the enum and graphics file.

---

## Hairstyle Definitions

The `entity_raw.tissue_styles` field (note: plural `tissue_styles`, not `tissue_style`) contains the civilization's hairstyle definitions. Each entry has:

- `name` — tissue category ("HAIR", "SIDEBURNS", "MOUSTACHE", "BEARD")
- `preferred_shapings` — list of `tissue_style_type` enum values allowed for this category
- `maintain_length_min` / `maintain_length_max` — target length range (-30000 = no limit)

These define what hairstyles dwarves in this civilization can have. The `tissue_style` value on a unit indexes into the `tissue_style_type` enum directly, not into `preferred_shapings`.

---

## Debug Scripts

The [dfhack_scripts/](https://github.com/Been012/df-portrait-compositor/tree/main/dfhack_scripts) directory contains Lua scripts for inspecting these structures in a running game:

| Script | What It Shows |
|--------|---------------|
| `storyteller-debug-bpmod.lua` | All bp_appearance modifiers with resolved type names, body part categories, and tissue layer templates |
| `storyteller-debug-colors.lua` | All color modifier values for every citizen with body part counts |
| `storyteller-debug-hair.lua` | Tissue length/style values with resolved tissue template names (HAIR, SIDEBURNS, MOUSTACHE, etc.) |

Copy to `{DF install}/hack/scripts/` and run from the DFHack console.
