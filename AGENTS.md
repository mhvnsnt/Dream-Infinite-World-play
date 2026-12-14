# Dream Infinite World — agent guide (one screen)

The world is data: one row per object, one behavior per object.
- Play/build: `dream-world.html` (static, GitHub Pages) + `vendor/three.module.js` (three.js r160, MIT).
- World rows: `{id,type,x,y,z,ry,s,color,behavior,place}` — types: house tower castle tree wall bridge ramp arena portal lamp fountain rock coin bot car sign. Behaviors: still spin bob patrol collect portal bounce glow.
- Talk-to-build is a local word matcher (no paid keys): "build a castle", "5 trees", "purple tower", "make it night", "clear".
- Share link = whole world packed in `#world=` hash. YAML world file exports/imports live in-game.
- Rooms: same room code syncs live (BroadcastChannel same-device; Trystero peer-to-peer over internet).
- Safety: behaviors from links/peers are data from an allowlist, never evaluated code.
- Menu shell loads before the 3D module: PLAY always dismisses, load errors show on screen.
- Full all-parts checklist: `SELF_BUILDING.md`. API summary: `API.md`.
