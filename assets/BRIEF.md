# Illustration brief for Scarlett's Rink

The app now loads illustrations from the `assets/` folder. Every slot has a fixed file name. If a file is missing, the app falls back to its built-in drawing, so you can add pictures one at a time. Drop the files into the paths below (upload to the GitHub repo under `assets/`, or send them in chat and I will place them).

## Global style line (paste at the start of every prompt)

> Children's storybook illustration, soft coloured-pencil texture, gentle hand-drawn shading, warm and cosy, cute and round, big soft eyes, simple shapes, no outlines, no text, no watermark. Transparent background PNG.

Keep this line identical for every image so the whole app looks like one book. Generate the first puppy, keep it, then say "same puppy, same style" for every other image. If the tool cannot give a transparent background, ask for a plain flat #FDF3EE cream background and I will cut it out.

## File rules

| Rule | Value |
|---|---|
| Format | PNG with transparency (RGBA). JPEG is not accepted. |
| Size | 1024 x 1024 px, square. The app scales down. |
| Subject fills | about 80% of the square, centred, feet near the bottom edge |
| Pose | facing the viewer, full body, nothing cropped |
| Background | transparent (or flat cream to be removed) |
| Extras | no props unless the prompt asks, no text, no borders, no drop shadow (the app adds one) |

## Phase 1 — the puppy (do this first, 6 images)

Folder: `assets/pets/puppy/`

| File | Shown when | Prompt (after the style line) |
|---|---|---|
| `baby.png` | pet is Rookie or Junior | A tiny chubby golden retriever puppy, newborn, extra round, sitting facing the viewer, head tilted, big round eyes, tiny pink tongue, fluffy. |
| `baby_sleepy.png` | baby and hungry / after noon unfed | Same puppy as a newborn, curled up asleep, eyes closed, content little smile. |
| `happy.png` | default, Pro and up | Same puppy a bit older and fluffier, sitting proudly facing the viewer, happy open-mouth smile, tail up. |
| `sleepy.png` | hungry, late in the day | Same puppy curled up asleep on a small red gingham cushion, eyes closed. |
| `eating.png` | for 3 seconds after each feed | Same puppy happily eating from a small blue bowl, tail up, crumbs flying, delighted. |
| `sad.png` | health below 35% | Same puppy sitting with droopy ears and big pleading eyes, slightly sad, waiting to be looked after. |
| `legend.png` | optional, Legend stage | Same puppy fully grown but still cute, wearing a small red bandana, proud sitting pose, tiny sparkles around it. |

The app also uses `baby.png` as the thumbnail in the "Pick your pet" screen.

## Phase 2 — reveal moments (3 images)

Folder: `assets/ui/`

| File | Shown when | Prompt |
|---|---|---|
| `chest.png` | 5-day treasure chest opens | A small round wooden treasure chest with brass corners and a soft glow from inside, closed lid, centred. |
| `blindbox.png` | blind box opens | A cute cream gift box with a pink ribbon and a question-mark sticker, closed, centred. |
| `egg.png` | egg / trip reveal | A speckled pastel egg sitting in a knitted nest. |

## Phase 3 — pet supplies shop (the new rewards)

Folder: `assets/shop/`, file name = item id. Prompt each as "a single [item], centred, no character". Existing den items you can draw now:

| File | Item |
|---|---|
| `bed.png` | cozy round pet bed, cream with a pink blanket |
| `rug.png` | small oval rug in red and white |
| `bowl.png` | blue pet food bowl full of kibble |
| `poster.png` | a framed poster on the wall |
| `lamp.png` | a small red goal lamp |
| `plant.png` | a little plant in a pink pot |
| `window.png` | a round window with snow falling outside |
| `bag.png` | a blue duffel bag |
| `slights.png` | string of fairy lights |
| `shelf.png` | small wooden shelf with three tiny trophies |
| `mininet.png` | a tiny red hockey net |
| `tv.png` | a small retro TV |
| `blind.png` | the blind box (same as ui/blindbox.png) |

New pet-supply items for the general version (food, toys, outfits) will be listed here once the habit redesign starts. Food icons currently use emoji and need no art.

## Phase 4 — the den room

Folder: `assets/den/`. Not wired yet; will be after the puppy is approved.

| File | Prompt |
|---|---|
| `room.png` | 1600 x 1000 px, opaque. A cosy empty children's room corner, cream wall, warm wooden floor, soft light from the left, nothing on the walls or floor. |

## Phase 5 — other animals

Same six files per animal in `assets/pets/<id>/`: `cheetah`, `kitten`, `moose`, `bear`, `husky`, `otter`, `bunny`, `fox`. Only after the puppy is signed off.

## Checklist before sending

- All files are PNG, 1024 x 1024, transparent.
- The puppy looks like the same puppy in every file (same colour, same ear shape, same eyes).
- Nothing is cropped at the edges.
- File names match exactly, lower case.
