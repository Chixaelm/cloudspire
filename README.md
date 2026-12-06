# Cloudspire — The Ten Bells

A 3D jumping puzzle in a single HTML file, built with three.js.

**Play: https://chixaelm.github.io/cloudspire/**

Climb 300 m as a small monk, ringing ten temple bells on the way. Three courses, picked on the title screen:

- **Spire**: platforms winding round a mountain that leans back at the foot and overhangs at the top.
- **Bamboo**: stone columns and giant bamboo spiralling in toward a central rock. The tops shrink, sway and sink as you climb.
- **Wall**: a cliff of pegs that goes from slab to vertical to overhang. Drums bounce you upward and turn the route.

A fall is not instantly fatal. You drop, slide down the slab if there is one, and stand up wherever you land, which low down is usually a rung or two below and high up can be most of the mountain. Falling into the cloud sea costs one of your three lives and returns you to the last bell; losing all three sends you back to the foot. Glowing spirit stones mark harder side routes, each ending in a koi that banks a one-use perk (slow fall, double jump, undo, extra life).

## Controls

| | Desktop | Touch |
|---|---|---|
| Move | W A S D | Left thumbstick |
| Look | Mouse | Drag the right side |
| Jump | Space (hold for height) | Jump button (hold for height) |
| Perks | Shift, Space in air, Z, X | Tap the perk |
| View | V | ◉ button |
| Graphics | G | Title screen |

Graphics has Low, High and Ultra settings. Phones start on Low.

On a phone it installs as a full-screen app: in Safari use Share → Add to Home Screen, in Chrome use the menu → Install app. Once loaded it also works offline.

The game is all in `index.html`; three.js loads from a CDN.
