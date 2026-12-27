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


## Added on the evening of December 26, 2026

- **The demo** plays straight through with nothing to press, keeps real time on a slow computer and never waits for a voice (`js/demo.js`).
- **See the story** (`js/tell.js`): the whole story from the washout to the green hill, about 50 minutes, with every memory, every tape, the radio, the Hollow, the mare on the ice and all the endings. `?story=4k` opens it at Ultra detail and 3840 by 2160 without changing saved settings.
- **Animals** (`js/wildlife.js`): moose, caribou, red squirrel, chipmunk, deer mouse, packrat, hedgehog, possum, porcupine, otter, marten, marmot, and a sick raccoon, hare and dog whose bites turn to fever if they are not dressed inside a day. Snares and deadfalls take the small ones, and bait helps.
- **Snakes, lizards, fish, hornets**: ten more snakes (two of them venomous), five lizards, ten more fish, bald-faced hornets.
- **Weather with a plan** (`js/plan.js`): a pressure wave decides the weather for the whole year from one number per game. The barometer reads the wave, the thermometer reads the air, and the **almanac** (`js/almanac.js`) reads the plan: checked over 200 days, all 4,800 hours matched.
- **Big snows** (`js/snowin.js`): up to three a winter. Snow loads the roof in four parts, drifts against the door, and can bring the roof in. Shovel it off.
- **The thing that follows you at night** (`js/stalker.js`): heard, never seen, only its shadow. It never touches you. It can be switched off in Settings.
