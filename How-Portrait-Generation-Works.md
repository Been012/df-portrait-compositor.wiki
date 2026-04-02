# How Portrait Generation Works

A plain-English explanation of how Dwarf Fortress renders character portraits and how this library replicates that process.

---

## The Big Picture

When you open a dwarf's character sheet in Dwarf Fortress, the game builds their portrait by stacking layers of tiny pixel-art tiles on top of each other — like stacking transparent sheets of paper. Each layer adds a feature: the body, then the head shape, then eyes, nose, mouth, hair, beard, eyebrows, and clothing. The game picks which specific tile to use for each layer based on the dwarf's appearance data (skin color, hair length, eye shape, etc.).

This library does exactly the same thing, outside the game.

---

## Step by Step

### 1. Reading the Rules

Dwarf Fortress ships with a text file called `graphics_creatures_portrait_dwarf.txt` (about 10,000 lines) that defines every possible portrait layer. Each race (dwarf, elf, human, goblin, kobold) has its own file.

A simplified example of what these rules look like:

```
[LAYER:DARK_BODY_M:PORTRAIT_DWARF_BODY:0:0]
    [CONDITION_CASTE:MALE]
    [CONDITION_TISSUE_LAYER:BY_CATEGORY:ALL:SKIN]
        [TISSUE_MAY_HAVE_COLOR:BURNT_UMBER:DARK_BROWN]
    [USE_PALETTE:BODY:0]
```

This says: "If the dwarf is male AND has dark brown skin, use tile (0,0) from the body sprite sheet, colored with body palette row 0."

Our parser reads this file and converts every rule into a structured format the evaluator can process.

### 2. Evaluating Conditions

For each layer rule, the evaluator checks whether ALL its conditions match the dwarf's appearance:

- **Sex** — male or female
- **Skin color** — which of the ~18 skin tones (PEACH, DARK_BROWN, PALE_PINK, etc.)
- **Hair color, length, and style** — is it long enough? Is it braided, combed, or a ponytail?
- **Head shape** — broad or narrow head
- **Eye shape** — round, narrow, or deep-set
- **Nose shape** — upturned, long, wide
- **Eyebrow thickness** — sparse, dense, or medium
- **Clothing** — what armor/helm are they wearing? What material? What quality?
- **Syndromes** — are they a vampire, zombie, or necromancer?

The rules are organized into groups. Within each group, only the FIRST matching rule wins (like a priority list). Different groups contribute different parts of the face — one group picks the body, another picks the eyes, another the hair, etc.

### 3. Loading Sprite Sheets

The actual pixel art lives in PNG sprite sheets — grids of 96x96 pixel tiles:

- **Body sheet** — torso, arms, head shapes, ears, mouth variants, eyes, nose
- **Hair sheet** — every combination of hair length x style (stubble, short, mid, long) x (unstyled, combed, braided, double braids, ponytail) x (straight, curly)
- **Clothing sheets** — 18 separate sheets for shirts, vests, coats, cloaks, helms, hoods, capes, masks, etc.
- **Baby/child sheets** — smaller proportioned versions for young dwarves

Each race has its own set of sheets (dwarf bodies look different from elf bodies).

### 4. Palette Recoloring

The sprite sheets are drawn in a "source" color scheme. To change a dwarf's skin from the default to dark brown, the compositor swaps every pixel that matches the source palette colors with the corresponding target palette colors.

Think of it like a paint-by-numbers system: the sprite uses color #1, #2, #3 etc., and the palette says "for dark skin, color #1 = this shade, #2 = that shade."

There are three palette types:
- **Body palette** — maps to skin tones (12 rows, one per tone)
- **Hair palette** — maps to hair colors (12 rows for dwarves, varies per race)
- **Clothing palette** — maps to material/dye colors. Uses HSV color tinting to match the item's actual color with naturally muted tones

### 5. Compositing

Once all matching layers are identified and their tiles loaded and recolored, they're stacked on a transparent canvas in order — body first (back), then features, then hair, then clothing on top. The result is a complete portrait.

### 6. Age Selection

DF has three separate sets of portrait rules and sprites:
- **Baby** (age 0-1) — simple, small sprites
- **Child** (age 1-12) — smaller proportions, no gender distinction
- **Adult** (age 12+) — full detail with gender-specific features

The compositor picks the right set based on the dwarf's age.

---

## Where the Appearance Data Comes From

The appearance data (skin color, hair length, etc.) lives inside Dwarf Fortress's memory. To extract it, you need DFHack — a memory-reading tool that runs inside DF. A Lua script reads each dwarf's data and writes it to JSON files.

The trickiest parts of data extraction:

### Tissue Layout

Hair/beard data is stored in `unit.appearance.tissue_length` — an array of numbers. But the indices aren't obvious:

**Males (12 entries):**
| Index | What It Is |
|-------|-----------|
| 0, 1 | Sideburns |
| 2 | Chin beard |
| 3 | Moustache |
| 4, 5 | Eyebrows |
| 6, 7 | Head hair |
| 8, 9 | Cheek beard |

**Females (6 entries):**
| Index | What It Is |
|-------|-----------|
| 0, 1 | Eyebrows |
| 2, 3 | Head hair |

Getting this mapping wrong was the single biggest source of bugs during development — reading index 3 (moustache) as head hair produces completely wrong portraits.

### Body Part Modifiers

Eye shape, nose shape, and eyebrow density come from `unit.appearance.bp_modifiers` — another array. Each value maps to a specific body part and modifier type through `caste.bp_appearance.modifier_idx`, `part_idx`, and `layer_idx` indirection tables. The modifier tells you things like "this dwarf's eyes are narrow" or "their nose is upturned."

### Colors

DF Premium doesn't actually randomize beard or eyebrow colors separately — they always return GRAY and WHITE defaults from the color modifiers. The correct approach is to use the head hair color for all hair-type tissues.

---

## Creature Portraits

For normal creatures (dogs, cats, elk birds, dragons), DF has pre-made 96x96 portrait sprites. These are simple lookups: creature ID and caste map to a tile position on a portrait sprite sheet. No condition evaluation needed — just crop and serve.

504 creatures have portrait sprites across 6 sprite sheets covering domestic animals, surface creatures, underground creatures, aquatic life, megabeasts, and animal people.

---

## What Doesn't Work (Yet)

**Procedurally generated creatures** (demons, forgotten beasts, titans) don't have pre-made portrait sprites. DF composites their sprites at runtime from body-part tiles using an internal value called `pcg_layering`. This value references a "gigantic enum" that maps to specific tile rectangles, but neither DFHack nor the df-structures project has mapped this enum yet. Until they do, we can't generate accurate portraits for these creatures.

See [Procedural Beast Portraits: Research](Procedural-Beast-Portraits-Research) for the full investigation.
