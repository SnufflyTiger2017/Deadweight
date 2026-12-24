# Deadweight

A 3D horror game set on cargo ships at night. Every round a coin flip decides whether you **are the monster**, hunting the crew one by one, or **one of the crew**, trying to survive until dawn while something hunts you.

It runs in the browser: open `index.html` and play. Everything (the ships, the monsters, the sounds) is generated in code with [three.js](https://threejs.org/), so there are no models or sound files to download.

## Modes

- **Monster:** stalk the crew in the dark before they radio for help. Pick from 21 monsters, each with its own body, arms, perk and home map, plus 9 arm weapons that burst out of your forearm.
- **Survivor:** find the fuse, the antenna cable and the power cell, repair the radio and send a Mayday, or just survive until dawn. Each level sends a different monster.
- **Free play:** pick any map and spawn any crew member or monster.
- **Online:** play with friends, one monster against the survivors.
- **Holiday update:** Christmas and Halloween decorations and monster makeovers (button on the start screen).

## Controls

| Key | Action |
|---|---|
| Mouse / arrow keys | Look |
| W A S D | Move |
| Shift | Sprint |
| C | Crouch |
| Click | Pounce (monster) / use weapon (survivor) |
| Right-click or X | Push your arm weapon out (monster) |
| Q | Sense the crew (monster) / deep sniff (Blind One) |
| R | Roar |
| K | Kill cam on/off |
| F | Flashlight (survivor) |
| - / = | Brightness |

## Maps

13 monster home maps plus 8 for the armed monsters: one of four ships (the container ship *Kestrel*, the trawler *Grey Gull*, the tanker *Marrow* and the ferry *Aurora*) with its own weather and lighting, from *Blood Moon* to *Frozen Sea*.

## How it's built

One big `index.html`:

- **Three.js r128** draws the 3D world (loaded from cdnjs).
- The post-processing add-ons (bloom) from the three.js examples are copied inline in the page.
- Crew and monster AI use grid pathfinding (A*) and state machines (patrol, investigate, flee, chase...).
- Sounds are synthesized with the Web Audio API; voices use the browser's speech synthesis.
- Online play uses a shared "room" where every player broadcasts their position. The room comes from the Claude artifact the game runs in, so online play only works there; opened as a plain file, the other modes still work.

## Credits

Made with Claude. Uses [three.js](https://github.com/mrdoob/three.js) (MIT licence).
