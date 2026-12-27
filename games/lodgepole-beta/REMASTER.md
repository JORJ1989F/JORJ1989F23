# Green Hill Beta 0.9: notes

Produced by Jack Orville Rose Jr

Started from Green Hill 5.1 (`JORJ1989F11/games/lodgepole`) and kept level with it up to 6.0, the full year. The original is never changed. This version has its own folder and its own save names (`lodgepole-beta.v1`, `lodgepole-beta.set`).

## What is new
- Water: waves that follow the wind on the lakes, creeks in three sizes of ripple, foam only where water is fast (`world.js`)
- Ground: stones and soil with relief on High and Ultra (`world.js`)
- Forest floor: ferns, moss, leaves, needles, clover, sedge, dropped branches, dry stalks in snow (`under.js`)
- Trees: roots, dead lower limbs, fuller crowns, lichen and moss on bark (`flora.js`)
- Surfaces: worn edges, rain streaks, dust, mud, moss, rust, weave; boards with real edges (`detail.js`)
- Shadows that are sharp at the foot and softer farther off (`engine.js`)
- Things people left behind in all 44 places. Nothing there blocks the way or can be picked up (`dress.js`)
- Coats on the animals, light through the skin of the hill people (`animals.js`, `folk.js`)
- `quality.js` says what each level turns on

## Second pass: realism
- Rock breaks along flat faces, with cracks, lichen and a wet foot by the water (`flora.js`)
- Falling water in threads, glass at the lip, white lower down (`cascade.js`)
- Light that comes off the ground and onto walls and animals, on High and Ultra (`light.js`)
- Creeks and lakes clearer and calmer, green water where it was too blue (`world.js`)
- Faded, rusted paint and dirty glass on cars and the bus (`detail.js`)
- Natural grass, needles, earth and low sun; clouds with clean edges (`climate.js`, `gfx.js`)

## The demo
- `demo.js`: "Watch the demo" on the title screen, or add `?demo` to the address. About fifteen minutes, twelve parts, spoken by the browser's own voice with captions. The game plays itself; nothing is recorded, and it cannot touch a saved game

## Starting up
- `warm.js`: each graphics program is built once instead of twice, what the title screen needs comes first, and the bar counts them
- A start that does not finish makes the next one begin a detail level lower. Picking a level in Settings clears that
- The level picked now also decides which shaders are made, so Low and Medium are lighter than before

## Fixed here, still in the original
- `main.js`: the sky was made after the programs that depend on it, so every program was built twice and the page froze while it happened.
- `main.js`: when a browser will not capture the mouse, `G.edge` was used both for the pointer's place and for how sharp a tool is. That stopped the game (the same crash was seen when testing the original 6.0). The pointer's place is now `G.rimXY`.

## Checked
On a computer with no graphics card, by script, at the Low level: a new full-year game, walking, twelve menus, save and continue, all 44 places, 24 kinds of season and weather, and the cave (in with a light, walk, out again). No errors and no missing files, and the original's save was left alone. High was looked at in pictures.

## Not done
Graphics chooser, new menus, the long settings lists, controller remapping, new touch layout, soundtrack. The game was not played from start to credits, and frame rate was not measured.
