# The Privateer 3D — Build 145 (Step 20)

A single-file 3D arcade naval combat game built with embedded Three.js r160 (with automatic 2D Canvas fallback). Command your ship and squadron across **10 seas and 500 voyages** — storm coastal forts, board crippled warships, watch living crews haul guns and climb rigging, and fight through dynamic weather and time of day.

**▶ Play in your browser:** https://monav26.github.io/privateer-3d/

![The Privateer 3D Title Showcase](screenshots/splash.png)

## Screenshots

| Fort Siege & Broadsides | Lagoon Atoll & Squadron |
|---|---|
| ![Fort Siege & Broadsides](screenshots/combat.png) | ![Lagoon Atoll & Squadron](screenshots/gameplay.png) |

| Anchorage, Jetty & Fleet | 10 Seas · 500 Voyages Campaign |
|---|---|
| ![Anchorage, Jetty & Fleet](screenshots/fort-and-fleet.png) | ![10 Seas · 500 Voyages Campaign](screenshots/campaign.png) |

| Port Hub (Modes, Dockyard & Sailmaker) | |
|---|---|
| ![Port Hub](screenshots/hub.png) | |

## Highlights
- **3D Naval Combat with Automatic 2D Fallback:** Tilted horizon-view ocean with procedural swells, sun glint, shallow-water caustics, shoreline surf, and textured ships with planked oak hulls, copper sheathing, woven sails, deck furniture, and sculpted figureheads.
- **10 Seas & 500 Voyages:** Sail from *The Caribbean* and *The Emerald Sea* to *The Frozen Reach*, *The Burning Isles*, and *The Cursed Twilight*, facing named boss flagships, fort sieges, convoy escorts, blockades, and endless *The Hunt* mode.
- **6 Rigging Traditions & Ship Progression:** Command Western, Mediterranean, Arabian, Indian, East Asian, and African ships across 14 hull tiers with hull, cannon, reload, speed, oars, firebrand, and escort upgrades plus paint/sail/flag/figurehead cosmetics.
- **Tactical Boarding & Fort Sieges:** Shoot enemies down to boarding threshold and send cutlass-wielding crew leaping across the rails to claim prizes, or defend your coastal fort and battery against raiding squadrons.
- **Living Crews & Visible Battle Damage:** Animated crews steer the wheel, scan from crow's nests, climb ratlines, haul and ram guns, fight fires, and swim when sunk; sails tear, hulls scorch, and masts crash over the side.
- **Dynamic Lighting, Firelight & Weather:** Voyages span bright day, golden hour, dawn, dusk, and moonlight with stars, flickering stern lanterns, fort keep beacons, storm lightning, rain, snow, and embers.
- **Procedural Soundtrack & SFX:** Built-in Web Audio cinematic score and broadside sound effects — no external audio files required.
- **Full Input & Custom Remapping:** Keyboard, mouse, touch, and gamepad support, with `Settings > CONTROLS` to remap every key/button and `EDIT TOUCH` to customize mobile controls.

## Controls

| Input | Controls |
|---|---|
| **Keyboard** | `WASD` / Arrows sail · `Space` fire (hold to charge) · `C` ammo · `G` grape · `F` brace · `Q` oars · `E` aim · `B` board · `H` help · `Esc` pause |
| **Mouse** | Click sea to set course · `FIRE` button fires · Wheel changes ammo · Click any HUD button or `BOARD` prompt |
| **Touch** | Left-side stick steers · Tap `FIRE`, `AMMO`, `GRAPE`, `BRACE`, `AIM`, `OARS`, pause, or `BOARD` prompt |
| **Gamepad** | Left stick / triggers sail · `A` fire · `B` ammo · `X` oars · `Y` aim · `LB` brace · `RB` grape · D-pad up board · `Start` pause |

## Play Locally

Open [index.html](index.html) in any modern desktop or mobile browser (Chrome, Edge, Safari, or Firefox). All 3D geometry, Three.js r160, textures, audio, and game logic live inside that single HTML file. Saves are stored locally in your browser with JSON export/import support.
