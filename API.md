# Dream Infinite World — API (in-page)

`window.DREAM` proof/agent hooks:
- `talkBuild(text)` → pieces built; `dreamBuild()` → agent-team style build step
- `place(type,x,z)`, `addObject(type,x,z,opts)`, `world()`, `state()` → {objects,coins,px,pz,sky}
- `shareHash()` → `#world=...`; `yaml()` → world file text; `play()`, `build()`
- Sheets: `feed()` publish/remix/discovery, `bricks()` behavior bricks, `assets()` asset maker,
  `room()` internet room, `shop()` coins/fuel/ledger, `hud()` HUD editor, `agents()` agent team
- Demo links: `?demo=build|talk|night|dream` auto-start (menu shell dismisses even if 3D fails)
- Room actions (Trystero): `world` (full world doc), `chat` (text). Same-device: BroadcastChannel `dream-world-<room>`.
