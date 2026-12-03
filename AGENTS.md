# Gearhollow

Work only in `/tmp/colony-sim-game`. Build the project independently without delegation. Write new original implementation from the supplied design; do not copy earlier session transcripts.

## Delivery sequence

1. Verify freshness anchor and LICENSE, commit this brief, create the public GitHub repository `unaykuhy/colony-sim-game`, push, and verify remote HEAD. Do not write game files until this push succeeds.
2. Create the static HTML/CSS/JavaScript shell, deterministic root main.ts, vendored minified three.js, oblique WebGL clock interior, and DOM HUD; commit and push.
3. Add six visible 3D colonists, movement, work, and carried items; commit and push.
4. Add all resources, production chains, ten buildings, and construction controls; commit and push.
5. Add four needs per colonist, five functioning threats, daily orders, and colony score; commit and push.
6. Add interactive tutorial, procedural audio, and win/loss states; commit and push.
7. Obtain real browser playtest evidence and four unedited screenshots through Muse; commit and push.
8. Verify deterministic output from cwd `/`, dossier generation, file/size limits, and request external bundle validation from Muse.

Do not cut features to meet a session boundary. Commit and push after each completed stage. Record any blocked stage honestly. Never claim browser testing or screenshots without evidence.

## Complete design

An original colony of clockmakers inhabits a broken giant clock. The WebGL camera is oblique at about 45 degrees; use textured tarnished brass, warm furnace light, teal oil pipes, and shadows. All game text is English.

Six named colonists: Brin (foreman), Mabel (smith), Pip (oiler), Wren (gardener), Tock (cook), Ada (winder). Each has Hunger, Energy, Warmth, and Morale; colonists visibly move, work, and carry resources.

Resources: Brass, Cog, Oil, Steamroot, Meal, Mainspring percentage, Tools. Initial quantities: 40 Brass, 5 Cog, 20 Oil, 10 Steamroot, 5 Meal, 2 Tools, 40% Mainspring.

Buildings: Forge, Workshop, Steam Garden, Kitchen, Dormitory, Storage, Winding Room, Oil Pump, Scrap Yard, Furnace. Implement every building and construction.

Production per worker: Scrap Yard +1 Brass/4 seconds; Forge 2 Brass -> 1 Cog/8 seconds; Oil Pump +1 Oil/6 seconds; Steam Garden +1 Steamroot/5 seconds; Kitchen 2 Steamroot -> 1 Meal/10 seconds; Workshop 1 Cog + 1 Brass -> 1 Tool/12 seconds; Winding Room +2% Mainspring/10 seconds. Mainspring unwinds 1%/15 seconds. Furnace consumes 1 Oil/20 seconds to warm everyone. Storage increases capacity by 50 per resource.

A day lasts 90 seconds. Hunger declines 1/12 seconds, Energy 1/15 seconds, Warmth 1/20 seconds. One Meal restores 40 Hunger. Dormitory rest restores Energy. Reach 100% Mainspring before the end of Day 7; 0% Mainspring loses. Also implement the Day 7 deadline outcome.

Threats: Rust Mites, Gear Jam, Oil Leak, Boiler Pressure, Mainspring Unwind. Implement all five, warnings, consequences, and player responses. Include Daily Orders, Colony Score, interactive tutorial, procedural WebAudio, and victory/defeat.

HUD: six material resource counts, clock and Day/Season, Mainspring percentage, score, daily order, boiler gauge; an open build menu above the map; six bottom colonist cards with four need bars; event warning banner. Click assigns/builds; Space pauses; 1/2/3 set simulation speed. Hero frame shows the 3D colony, working colonists, open build menu, all HUD elements, and a Gear Jam.

## Files and submission

Use `game/index.html`, `game/css/style.css`, and these single-purpose modules under `game/js/`: main.js, clockwork.js, tinkers.js, jobs.js, forge.js, resources.js, needs.js, events.js, render.js, input.js, ui.js, audio.js, orders.js. Root `main.ts` is the submission program.

Read kit RULES.txt, competition.yaml, and starter/main.ts before implementing main.ts. The kit is `/home/hatch/workspace/makefun/best-colony-sim-game-20261203-0200/kit` (read only). Copy its vendor/makefun-game.ts unchanged when implementation starts. Node 22 standard library only in main.ts. Resolve inputs relative to `dirname(fileURLToPath(import.meta.url))`, never process.cwd(). Copy game/ and screenshots/ into MAKEFUN_OUTPUT_DIR or `/output`; write dossier.json using buildDossier. Repeated runs must be byte-identical.

Download official three.js, minify it, and verify content/banner/size before using `game/vendor/three.module.min.js`. If minification cannot work, use raw WebGL and disclose the change. The game must run offline without a build step or external assets. Limits: game tree <=993 entries and <=48 MiB, index.html <=1 MiB; 3-4 genuine screenshots, each <=256 KiB, 1280x720 requested.

Never run any `makefun` command in this environment. Never launch Chromium or Playwright here. Muse handles external screenshots and bundle/check/submit. Run git through bash, and commit/push each stage. All written files, including test output and logs, must stay inside this repository; use MAKEFUN_OUTPUT_DIR for local checks.

## Freshness

Verified drand round: 34488641.
Anchor: `fb3781abf78aed3bfdd28be184bdce3cf59163ba`.
Required printed line: `makefun anchor fb3781abf78aed3bfdd28be184bdce3cf59163ba round 34488641`.
