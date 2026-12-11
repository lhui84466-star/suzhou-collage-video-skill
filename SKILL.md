---
name: suzhou-collage-video
description: Make a ~4-minute cultural-context collage video in the style of 《寻脉姑苏》 — three small representative objects carried by boat and silk thread through garden / teahouse / embroidery acts, reuniting at a museum. Use when turning a city's local culture into a narrated, bright torn-paper collage video, especially for a local-context / cultural-tourism video category.
---

# Suzhou Collage Video

## When to use this skill

Use it when the task is a short cultural video (about 4 minutes) about a place, with:

- 3–4 cultural anchors, each reducible to **one small object**
- one journey linking them (a waterway + a thread, a road + a ribbon, etc.)
- a finale in a museum / hall / square where the objects meet — **not** a lecture about that building

Do not use it for a straight documentary, a talking-head explainer, or a video that needs real footage of people. This method is collage-first, narration-first, preview-first.

## Core principles

### 1. B for skeleton, A for energy

- **Structure from B** (BV18B4y1S7NT 《河南》): a waterway / old-map canvas, camera travelling to light up each anchor in turn, unified transitions (cloud / water / lattice / silk thread). No hard cuts between acts.
- **Visuals from A** (BV1DqqQaEEtu): cream / rice-paper base, teal, vermilion, lemon, big torn-paper stickers, bouncing entrances. Bright and lively, not dark, not vintage-yellow.
- **Rhythm:** ~50–60s per act. Small bouncy entrances inside an act (A), continuous transitions between acts (B).

### 2. One master shot per act

Each act is **one big collage composition**, not a sequence of scenes. Explaining a point does not mean changing scene — it means moving inside the shot:

1. Push in on the object being explained; other elements fade back / lose opacity.
2. Stick on a small keyword card.
3. Pull back to the full shot.

Transitions between acts use an element, never a red thread and never a hard cut: water ripple → rain under eaves → silk-thread texture → museum roofline.

### 3. Three small objects, one repeated ending

Pick objects that are:

- **small** — a boat can carry them, a museum shelf can hold them;
- **distinct in sense** — one is visual / structural, one is sound, one is touch / craft;
- **plausible as exhibits** in the finale.

Each act ends the same way: its object flies off toward the boat, the rest of the collage tears away. That repetition is the mnemonic.

Suzhou example — bone, sound, thread:

- Garden → Taihu stone （太湖石）: thin, wrinkled, perforated, translucent; the garden's bone.
- Teahouse & Pingtan → sanxian （三弦）: the Pingtan instrument; its vibration carries the transition.
- Embroidery → small embroidery frame （小绣绷）: needle and thread; the thread becomes the visual line for the whole film.

### 4. The museum is a stage, not a subject

Do **not** spend the finale introducing the architect, materials, or design philosophy of the museum. Instead:

1. The boat arrives at the museum water court carrying the three objects.
2. Each object lands in place in turn and is highlighted once.
3. A thread traces the museum's geometric roofline.
4. The objects dissolve into light / lines into the building; pull back to a wide shot.
5. One closing line. Example (undecided in the original): “文脉不在馆里，在生活里”.

### 5. Preview first, AE second

- Generate a preview frame for each act and get it approved **before** building the AE comp.
- Only change the element the reviewer named; keep everything else exactly as approved.
- Deliver preview images as JPG by default (webp may not open on the reviewer's machine).
- Spec used here: 1920×1080, 25fps. Narration recorded by the creator; subtitles Chinese only.

## Workflow

### Step 1 — Lock the outline (see `docs/outline.md`)

- Opening (~15s): panoramic miniature-model view, boat enters, title appears.
- Act 1 Garden (~50s): borrowed scenery / framed views; garden as ecological microclimate; take the Taihu stone.
- Act 2 Teahouse & Pingtan (~45–50s): overhanging eaves and lattice windows for plum-rain climate; Pingtan sound; teahouse as young people's slow-living / stress relief; take the sanxian.
- Act 3 Embroidery (~55s): Taihu sericulture ecology → silk splitting to 1/16, 1/64 → embroidery meets modern art; take the embroidery frame.
- Act 4 Museum unity (~50s): three objects arrive, land, merge. No architecture lecture.
- Ending (~8s): title card, fade out.

Total ~4 minutes. Time each act from the narration, not the other way round (~4.2 Chinese characters per second as a rough estimate; lock timings after the real recording).

### Step 2 — Write the narration (see `docs/narration-template.md`)

- One idea per act, one object taken per act.
- Each act's narration should name its object and why it matters, in plain language.
- Keep the whole draft around 950 Chinese characters for ~4 minutes.
- Subtitles: Chinese only (in the original project).

### Step 3 — Build the shot list (see `docs/shot-list.md`)

- One master shot per act, 5 sub-shots each: wide in → push to detail 1 → move to detail 2 → move to detail 3 → pull back + object flies out.
- Give every sticker a fixed number and fixed position in the comp; label it in the file name.
- Keyword cards: act title in calligraphy + pinyin / English note; detail cards are short — e.g. 「借景」, 「长檐·格窗·梅雨」, 「劈丝 1/64」.

### Step 4 — Visual style (see `docs/style-guide.md`)

- Base: rice-paper off-white / light cream yellow, with halftone dots.
- Palette: garden teal-green, dark-tile grey, vermilion, lemon yellow accents, embroidery pink-purple.
- Stickers: large torn-paper edges (light rough-edge effect), slight rotation wiggle on entry, main motion smooth at 25fps — do **not** apply full 12fps stop-motion to the whole film.
- No red thread as a transition device.
- Calligraphy act titles with pinyin / English notes for an international audience (Milan in the original).

### Step 5 — AE technique

Techniques that work for this style (2.5D miniature-model / pop-up-book look, scripted layer animation):

- Layered parallax, moon-gate / lattice-window mask transitions.
- Silk thread as a Trim Paths stroke animation.
- Sanxian string vibration (expression-driven), water ripple / reflection distortion, light sweep across white walls.
- Torn-paper exit: stickers tear away at the end of each act.
- Layer-by-layer growth （逐层生长） for entrances, alongside torn edges and jitter — use sparingly, on entrances only.

AE dispatch note from the original project (After Effects 2026): `AfterFX -r` did not execute scripts on that install. The working route was: copy the script into `Support Files\Scripts\Startup\zz-*.jsx`, launch AE, remove the startup script afterwards. Keep `Pref_SCRIPTING_FILE_NETWORK_SECURITY = "1"` (that value means allow).

### Step 6 — Assets and rights (see `docs/asset-rules.md`)

- **Free stock or self-generated only.** Log every asset's source and licence before submitting.
- Generate main visuals, then cut out transparent PNG stickers per element.
- Music / Pingtan audio: use licensed recordings or self-made audio; log the source. Do not reuse music from reference videos.
- Fonts: confirm the title / calligraphy font licence and log it.
- Museum building / collection images: use self-generated line outlines unless you have permission for photos.

## What good looks like

- A viewer can name the three objects after one watch, and say where they ended up.
- Each act's master shot is recognisable as a single poster frame.
- The finale feels like a reunion, not a tour.
- Every asset in the credits / asset log has a source.

## Common mistakes

- Making the finale an architecture lecture (Pei, materials, philosophy) — cut it; let the objects do the work.
- Using a red thread as the linking device — the original project explicitly dropped it.
- Changing unapproved elements when fixing one note — only touch what was named.
- Using reference videos' footage, music, or fonts in the submitted film.
- Timing shots before the narration is recorded — draft timings first, lock after the real audio.
