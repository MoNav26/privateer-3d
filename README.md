# The Privateer 3D — Build 145 (Step 20)

A graphics-focused copy of **The Privateer 3D — Build 145 (Step 20)**. The campaign, 500 voyages, ships, controls, saves and 2D fallback are preserved; this edition rebuilds the look of the 3D view and adds a tactical AI overhaul, shared pickups, a rebalance pass, a 3D/2.5D view toggle, a 3D-aware, previewed, confirmed Sailmaker and a Sierra Water-inspired ocean pass while keeping the single-file, offline, no-build-step format.

**▶ Play in your browser:** https://monav26.github.io/privateer-3d/

![The Privateer 3D](screenshots/ultra-title.png)

## Graphics overhaul

### Rendering pipeline
- **HDR post-processing** — the 3D scene renders into a multisampled linear HDR target and is composited with a four-level bloom pyramid, ACES filmic tone mapping, a teal-and-gold colour grade, subtle edge chromatic aberration, gentle sharpening, a soft vignette and light film grain.
- **Higher fidelity frames** — all post-processing is built from the embedded three.js r160 core, so there are still no external libraries, assets, network requests or build steps.
- **Quality ladder preserved and extended** — the automatic performance governor lowers pixel ratio, then bloom, then shadow resolution, and finally falls back to direct rendering and the original 2D canvas if WebGL is unavailable.

### Ocean
- Reworked water shading with deep/shallow colour drift, crest light, finer animated chop, layered lacy whitecaps, wind streaks, caustic shimmer and soft shoreline surf.
- **Clear shallows** — in 3D the surface thins over every island's real submerged shelf, revealing the sand and rock beneath it. Moving caustic light networks play on the seabed while surf, foam collars and whitecaps stay opaque; storm water is deliberately murkier.
- **Planar reflections** — a half-resolution mirrored capture of the solid scene lets ships, islands and forts reflect in the surface, rippled by the wave normals. Stars, particle sprites, halos and line effects are filtered out of the mirror so they cannot appear as stray dots. A broad broken sun sheen joins the sharp, distance-faded glitter.
- Upgraded shore, sea-noise, foam and wake textures at higher resolution.
- These ocean upgrades apply to the 3D view; the 2.5D view keeps its original art.

![Clear shallows, caustic-lit seabed and reflected ships in the 3D ocean](screenshots/ocean-shallows.png)

### Sky, weather and lighting
- Procedural cloud/halo sky used for PBR reflections, with high-resolution cumulus sprites that have noise-eroded edges and softer shading (shared with the 2D fallback).
- **4K soft shadow maps on desktop** (2K on mobile) and a cool camera-side fill light that keeps silhouettes readable without flattening the scene.
- Additive fire, muzzle flashes, embers and ship lanterns now push into HDR so the bloom catches them.

### Ships and islands
- Hull, deck, sail, spar, flag, crate and fort-stone textures are generated at **twice the resolution**, with wood-grain fibres, salt bloom, stitching, patches and weathered paint.
- Improved bump, roughness and environment response on hulls, sails, deck timber and brass fittings.
- Island vegetation is pulled back from neon green, receives extra tonal depth, and gains a fine world-space micro-relief normal so slopes catch the changing light.

### Texture and fine-detail pass
- **Hulls:** copper plates carry rivet heads and verdigris blooms, the oak planking now has chipped paint, salt spray and individual butt joints, and the gunports have brass-edge fittings and hinges. Dedicated bump and roughness maps add plank grooves, wet streaks, copper plate seams and raised wales.
- **Decks and sails:** deck boards have treenails, iron centres, knots, caulking, salt and tar marks. Sails gain a tight canvas weave, twin-stitched seams, reef-band eyelets, hand-sewn repair patches, damp tide marks and a matching bump map.
- **Spars, flags and cargo:** spars have wood grain, knots, riveted iron bands and rope turns; flags have woven cloth, stitched hems, a frayed fly edge and their own bump map. Crates are reworked with six boards, bronze straps, an anchor stencil, damp corners and a bump map.
- **Fort masonry:** the stone texture is rebuilt with weathered ashlar blocks, mortar, pitting, lichen, soot streaks and hairline cracks. A world-space triplanar masonry overlay guarantees visible courses on every wall, and forts gain chimneys, a gilded weather-vane/finial and a weather-textured flag.
- **Ship fittings:** lidded casks, a lashed deck crate, a stowed spare spar, a bronze ship's bell on its arch, a brass cage around the stern lantern and a more sculpted figurehead with neck, snout, crest and side fins.
- **Buoys:** beacon masts, cross-arms, lantern housings and roofs, plus warm night-time lantern glows around fortified anchorages.
- **Pickups and power-ups:** the gold chest gains banded trim, a lock and keyhole, scattered coins and a warm HDR heart; the medicine flask has a neck, cork, bands and a green glow; the powder keg has iron hoops, end caps and a lit fuse. Power-ups now use gloss-enamel glyph medallions, a halo sprite, twin rings and a bright core.
- **Wildlife and ground:** gulls have primary feather tips and eyes; island grass gains deeper grain variation, sand receives fine speckle and all terrain has stronger micro-relief.
- **Atmosphere:** storm exposure and sun strength were retuned so rain fights stay moody but legible.

### Presentation
- Lighter title-screen scrim so the live sea, islands and drifting ships show through the wordmark.
- The HUD, input layout, controls and gameplay remain as in the original build; Settings gains the View row described below.

### View modes
- **Settings → View** offers **3D** and **2.5D**. 3D uses the full Three.js scene; 2.5D uses the original tilted Canvas renderer with the same simulation, rules and controls. The choice is remembered between sessions.
- If WebGL is unavailable, the 3D option is disabled and the game uses the 2.5D Canvas view automatically.

![Settings — View: 3D and 2.5D](screenshots/view-toggle.png)

### AI overhaul
- **Fleet-wide tactical core:** every non-player captain now scores targets by distance, wounded hulls, the threat a foe poses to the ship, merchant or anchorage it is protecting, convoy priority, and target stickiness.
- **Broadside tactics:** ships close on their chosen foe, then swing onto her beam at proper broadside range instead of steering bow-first into her. Guns only fire when the target is actually inside the broadside arc, and each AI shot is aimed at the target’s led position. A ship’s accuracy stat now controls how much of that lead it trusts.
- **Survival:** non-boss AI ships and consorts that fall below 30% hull head for docking water on the near side of their home anchorage, fire defensively while retreating, repair at a useful rate, and rejoin the fight at 58%. Hunt ships keep using the medical ship.
- **Friendly captains:** consorts and home defenders carry limited brace charges, formation consorts also carry a grapeshot charge, consorts have veteran accuracy, and the merchantman fires a defensive broadside when threatened.
- **Mission-aware behavior:** convoy hunters still prioritise the trader but can answer a close attacker; blockade raiders orbit inside the held water; siege ships switch to beam tactics when engaged; home defenders pick the threat closest to their fort.
- The tactical overhaul is paired with the balance pass below so it changes how fights play without simply inflating every stat.

### Friendly pickups
- All allied ships — consorts, home defenders, temporary escorts, prize ships and the convoy — can now collect floating loot and power-ups. The player keeps first claim while inside the pickup ring; otherwise the nearest friendly ship takes it.
- When no hostile is close enough to threaten them, consorts, home defenders and escorts now actively steer out of formation to fetch nearby flotsam and power-ups, then rejoin their post. A close enemy, a retreat for repairs or a threatened anchorage cancels the detour. The convoy stays on its route and collects whatever falls directly on it.
- Gold and salvage cargo still credit the captain. Health and ammunition drops restore the ally that took them, and timed gust, hot-shot and reinforced power-ups buff that ally directly. Escort power-ups still summon a temporary consort, while health and powder power-ups top up the collector.
- Enemies are not eligible to collect these items.

### Sailmaker confirmation and preview
- The Sailmaker now shows a small **ship preview** beside the Sails, Hull Paint, Figurehead and Flag swatches. It wears the current wardrobe, or the cosmetic currently being previewed.
- Clicking an unowned colour, figurehead or flag only selects it for preview — even when the purse cannot afford it. An explicit **BUY** button in the preview bar confirms the purchase (and stays disabled when the item is short of gold), while **CANCEL** or **Esc** restores the current look without spending.
- Rigging traditions sit in a responsive **two-column card grid** (one column on narrow screens) instead of a single tall list. Each card shows the rig preview on the left with its description and example ship names to the right (plus price on unowned traditions), and **RIG**, **RIGGED**, or **PREVIEW** for any unowned tradition (including ones that are locked or unaffordable). A previewed tradition also shows its own **BUY & RIG** button in the bar, disabled until both the sea requirement and the price are met.
- In **3D view**, both the main ship preview and every rigging-tradition card use the actual 3D ship models, canvas, hull paint, flags and figureheads from the 3D renderer; in 2.5D they use the hand-drawn preview. The grid and preview stack cleanly on narrow screens.
- This preview/purchase flow covers sails, hull paint, figureheads, flags and rigging traditions in both Campaign and Free Roam. Already-owned colours and gear still equip immediately, and Free Roam keeps its own wardrobe and purse.

### Balance pass after the AI overhaul
- **Enemy gunnery:** campaign captains cap at 90% accuracy instead of 100%, and accuracy grows more slowly at the top end. Even the best captain leaves 10% of the lead on the table.
- **Enemy toughness:** ordinary enemy hulls are 4% lighter and guns 10% softer; boss hulls inherit the same trim.
- **Hunt:** Hunt is the one mode with no consorts, so its accuracy ramp now levels off at 86% (around 18 kills) instead of reaching a perfect 100% lead at 15. Hull and gun growth are trimmed and the speed cap drops from 5.5 to 5.3.
- **Repairs:** AI repairs now run at 2.4%/s and leave the anchorage at 58% hull instead of 62%, keeping break-offs from turning into long stern chases.
- **Salvage:** with the wing fishing crates too, the winning haul is now 7 of 9; 8 earns two stars and all 9 earns three.
- **Loose coins:** flotsam gold drops and gold power-ups are worth about 12% less, offsetting friendly ships sweeping coins at full value instead of leaving them for the 85% salvage payout.
- **Forts:** formation escorts once again help bombard enemy shore batteries when no ship target is in range.
- Upgrade costs, difficulty reward multipliers and timed-star thresholds were left on their existing curves; the coin trim absorbs the extra full-value pickups.

## Before / after

Both images below show the original Build 145 on the left and this edition on the right, captured at the same resolution and deterministic scene. All four comparison images are 3200×900.

![Before and after: title screen](screenshots/before-after-title.png)

![Before and after: Caribbean anchorage](screenshots/before-after-caribbean.png)

More comparisons: [storm escort](screenshots/before-after-storm.png) · [Burning Isles at dusk](screenshots/before-after-burning-isles.png)

## More screenshots

| Caribbean anchorage | Burning Isles at dusk |
|---|---|
| ![Caribbean anchorage](screenshots/ultra-caribbean.png) | ![Burning Isles at dusk](screenshots/ultra-burning-isles.png) |

Original showcase images from the base build are also included in `screenshots/` (`splash.png`, `combat.png`, `gameplay.png`, `fort-and-fleet.png`, `campaign.png`, `hub.png`).

## Base game highlights
- **3D naval combat with automatic 2D fallback:** tilted horizon-view ocean, procedural swells, sun glint, shallow-water caustics, shoreline surf, and textured ships with planked oak hulls, copper sheathing, woven sails, deck furniture, and sculpted figureheads.
- **10 seas and 500 voyages:** sail from *The Caribbean* and *The Emerald Sea* to *The Frozen Reach*, *The Burning Isles*, and *The Cursed Twilight*, facing named boss flagships, fort sieges, convoy escorts, blockades, and endless *The Hunt* mode.
- **6 rigging traditions and ship progression:** Western, Mediterranean, Arabian, Indian, East Asian, and African ships across 14 hull tiers, with hull, cannon, reload, speed, oars, firebrand, and escort upgrades plus paint/sail/flag/figurehead cosmetics.
- **Tactical boarding and fort sieges:** send cutlass-wielding crew across the rails to claim prizes, or defend your coastal fort and battery against raiding squadrons.
- **Living crews and visible battle damage:** animated crews steer, scan, climb ratlines, haul guns, fight fires, and swim when sunk; sails tear, hulls scorch, and masts crash over the side.
- **Dynamic weather, time of day and sound:** day, golden hour, dawn, dusk and moonlight with stars, lanterns, storm lightning, rain, snow and embers; a built-in Web Audio soundtrack and broadside SFX.
- **Full input and custom remapping:** keyboard, mouse, touch and gamepad, with `Settings > CONTROLS` and `EDIT TOUCH`.

## Controls

| Input | Controls |
|---|---|
| **Keyboard** | `WASD` / Arrows sail · `Space` fire (hold to charge) · `C` ammo · `G` grape · `F` brace · `Q` oars · `E` aim · `B` board · `H` help · `Esc` pause |
| **Mouse** | Click sea to set course · `FIRE` button fires · Wheel changes ammo · Click any HUD button or `BOARD` prompt |
| **Touch** | Left-side stick steers · Tap `FIRE`, `AMMO`, `GRAPE`, `BRACE`, `AIM`, `OARS`, pause, or `BOARD` prompt |
| **Gamepad** | Left stick / triggers sail · `A` fire · `B` ammo · `X` oars · `Y` aim · `LB` brace · `RB` grape · D-pad up board · `Start` pause |

## Play locally

Open [index.html](index.html) in a modern desktop or mobile browser (Chrome, Edge, Safari, or Firefox). Everything needed to play — Three.js r160, geometry, generated textures, audio and game logic — lives inside that single HTML file. The game and its saves remain local to the browser.

## Credits

Based on **The Privateer 3D** by monav26 ([original repository](https://github.com/monav26/privateer-3d)). This copy adds the enhanced rendering and art pipeline on top of Build 145 (Step 20).

- **Sierra Water** by Rehan — reference and MIT-licensed shader inspiration for the clear-water shallows, seabed caustics, planar reflection and sun sheen ([project](https://patch.gg/rehan/sierra-water)). No Sierra Water art, audio, terrain or scene data is included; see [CREDITS.md](CREDITS.md) for the license notice.
