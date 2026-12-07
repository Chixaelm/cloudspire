# Cloudspire — The Ten Bells

A 3D jumping puzzle in a single HTML file, built with three.js.

**Play: https://chixaelm.github.io/cloudspire/**

Climb as a small monk, ringing ten temple bells on the way. Three courses, picked on the title screen:

- **Spire**: platforms winding round a mountain that leans back at the foot and overhangs at the top.
- **Bamboo**: a wide grove of stone columns and giant bamboo, crossed on the tops toward a shrine rock. Between every pair of bells there are several lines (solid, swaying, sinking, drum-thrown) and a field of loose tops between them, so you choose your own way; tops too tall to reach act as walls.
- **Wall**: a cliff of pegs that goes from slab to vertical to overhang. Drums bounce you upward and turn the route.

A fall is not instantly fatal. You drop, slide down the slab if there is one, and stand up wherever you land, which low down is usually a rung or two below and high up can be most of the mountain. Falling into the cloud sea costs one of your three lives and returns you to the last bell; losing all three sends you back to the foot. Glowing spirit stones mark harder side routes, each ending in a koi that banks a one-use perk (slow fall, double jump, undo, extra life).

Higher up the mountain gets stranger: turning beams you can only board when they point your way, shelves of blue ice that slide underfoot, lotus leaves that fade in and out, and a wind that gusts in pulses and pushes you sideways in the air — wait for the lull.

**Paths** set the stakes: *Pilgrim* (endless lives), *Monk* (three lives) and *Ascetic* (one). **Peaks** change the route: *Cloudspire*, the gale-swept *Windward Tooth* and the icy *Frozen Needle*. Paths and peaks apply to all three courses. Best times are kept per course, peak and path, and the climb is saved at every bell, so you can close the game and continue later.

## Controls

| | Desktop | Touch |
|---|---|---|
| Move | W A S D | Left thumbstick |
| Look | Mouse | Drag the right side |
| Jump | Space (hold for height) | Jump button (hold for height; drag it to look) |
| Perks | Shift, Space in air, Z, X | Tap the perk |
| View | V | ◉ button |
| Graphics | G | Title screen |

Graphics has Low, High and Ultra settings. Phones start on Low.

On a phone it installs as a full-screen app: in Safari use Share → Add to Home Screen, in Chrome use the menu → Install app. Once loaded it also works offline. If a phone cannot hold the frame rate the game lowers its render resolution by itself.

The game is all in `index.html`; three.js loads from a CDN.

`?bot&fast` (main route) and `?bot=2&fast` (every koi route) run a headless bot up the mountain to prove each jump is makeable; add `&m=0..2` to pick the peak and `&c=spire|bamboo|wall` to pick the course.

## Monk's Edge

**Play: https://chixaelm.github.io/cloudspire/edge.html** (also linked from the title screen)

A second game in `edge.html` built on the same engine: the mountain is half as big again (450 m) and the monk free-runs it. Keeping up speed builds *flow*, which raises top speed from 6.4 to 10.2 m/s.

| Move | Keyboard | Controller | Touch |
|---|---|---|---|
| Run | W A S D | Left stick | Left thumbstick |
| Look | Mouse | Right stick | Drag right side |
| Jump, and again in the air | Space | A / LB | Jump |
| Slide (under lintels; hold) | Shift / C | B / LT | Slide |
| Dash (once per jump) | F / right click | X / RT / RB | Dash |
| View · pause | V · Esc | Y · Start | ◉ · ❚❚ |

- **Wall-run**: jump into a mural wall at speed and the monk runs along it; jump again to kick off. A wall-kick restores the air jump and dash.
- **Mantle**: reach a ledge within arm's length of its lip and the monk hauls up.
- **Saffron** marks what you can run, slide under and vault.

The route is assembled from set pieces — boardwalks, slide lintels, mural walls, double-jump leaps, tall masonry steps, dash-length chasms, strings of crumbling slabs — mixed with the movers, lifts, drums, turning beams, lotus leaves, ice and wind of the original. Paths differ here: *Pilgrim* returns you to your last firm footing, *Monk* to the last bell, *Ascetic* has three lives.

`edge.html?bot&fast&m=0..2` runs the verification bot, which uses the full move set.
