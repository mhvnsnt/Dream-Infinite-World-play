# Dream Infinite World — the world that builds itself

Play: open `dream-world.html` in any phone or computer browser (with the
`vendor/` folder beside it). No account, no app store, no paid keys.

Boss order 2026-12-14: build this world out by studying spawn.co and the
open-source game builders and pulling them in completely, so the game can
build itself. This file is the pull map: every system, its source, its
license, and what is actually wired in the game today. Full studies:
`STUDY_OPEN_BUILDERS.md` and `STUDY_LIVE_SELFBUILD.md` (build lane,
2026-12-14).

## What you can do in the game right now

- **Walk the endless world** — procedural terrain chunks stream forever,
  left stick + A jump, drag to look, minimap, coins to collect.
- **BUILD (B)** — picture-card tray (16 pieces: house, castle, tower,
  arena, portal, car, buddy…), tap card → tap ground to place, drag to
  move, turn / bigger / smaller / copy / delete, paint colors.
- **Behaviors** — every piece gets one behavior chip: still, spin, bob,
  patrol, collect, portal, bounce, glow. Pick a piece, tap how it acts.
- **TALK (Y)** — "build a castle", "make a village", "5 trees",
  "purple tower", "fight arena", "sky island", "make it night",
  "party plaza", "race track". Local word-matcher + templates, works
  offline, no AI key, no fuel cap.
- **✨ Dream-build / 🤖 Auto-grow** — the world builds itself: it proposes
  the next sensible thing (lamp path, coin trail, buddy, lookout…),
  applies it live, and reports exactly how many pieces it added.
  Auto-grow keeps building every 9 seconds until switched off.
- **Portals & places** — Meadow ⇄ Sky Island ⇄ Arena Fields (X to use).
- **Share / publish** — the whole world packs into the link
  (`#world=…`). Send the link; whoever opens it lands in your exact
  world. Autosave on device; **My Worlds** shelf saves named worlds.
- **World file** — export/import the world as YAML rows, edit the words,
  load it back and the world rebuilds itself live, no reload.
- **Rooms** — world carries a room name; same-device tabs sync live
  (BroadcastChannel). Room state is multiplayer-ready; internet rooms
  need a relay/server (named below, not hidden).

## Pull map — source by source

| System in game | Studied / pulled from | License | Wired how |
|---|---|---|---|
| World = one row per object, YAML export/import | Spawn.co engine 6 (llms.txt, agent skills — public docs studied 2026-12-14, `SPAWN_REVERSE_ENGINEERED.md`) | Their platform/code not used; pattern rebuilt ours | `world.objects[]` rows `{id,type,x,y,z,ry,scale,color,behavior,place}`; YAML sheet round-trips |
| One behavior per object, runs every frame | Spawn one-script-per-behavior `update(ctx,dt)` + GDevelop condition→action event sheets | GDevelop MIT; pattern only | Behavior chips evaluated in the game loop |
| Talk-to-build | Spawn Savi (in-world builder agent) | Pattern only; no Spawn code/text | Local matcher + 8 build templates + chips; unknown words answer plainly |
| Self-build / auto-grow loop | Spawn Savi + wisps; Replit Agent (describe → build → test → deploy) | Pattern only | Dream-build plans propose→apply→proof-count; auto-grow timer |
| Live edit, no reload | Spawn push-to-live; Replit live preview | Pattern only | Every edit applies in the running world instantly; YAML load rebuilds live |
| Rooms / places / portals | Spawn rooms+places+instances skill | Pattern only | Places + portal pieces + room name in share link; BroadcastChannel live sync |
| Publish = one link, My Worlds | Spawn publish/feed; PlayCanvas publish/download | PlayCanvas MIT (engine/editor frontend); hosted backend not used | Share link packs world; My Worlds shelf in localStorage |
| Play ⇄ Build in the live game | PlayCanvas Launch; three.js editor Player | MIT | B toggles build tray inside the running world |
| Scene rows + select/drag/turn/scale | three.js editor (scene graph, TransformControls, inspector) | MIT | Tap-to-pick, drag-move, turn/scale/copy/delete, paint + behavior inspector row |
| 3D engine | three.js r160, vendored at `vendor/three.module.js` | MIT (license header in file) | Real pulled code, self-contained — no CDN needed |
| Picture-card asset tray, templates | PlayCanvas Assets; Godot nested scenes/prefabs | MIT | 16 card prefabs built from primitives; talk templates compose them |
| Local-first autosave, no account | tldraw local-first pattern | tldraw is source-available, production needs a license — **pattern only, never embedded** | localStorage autosave + hash share state |
| Infinite terrain | Godot/three.js procedural chunk patterns | MIT | Seeded deterministic chunks recycle around the player forever |

## Honest limits (named, with the free-now substitute)

- **Hosted always-on rooms / discovery feed / guaranteed connections**
  (Spawn's server side) cannot run on a static page. Substitute now:
  share-link worlds + same-device room sync. Upgrade path: free-tier
  realtime relay or the boss's own server — boss's call, needs an account.
- **Frontier AI builder in-page** needs a paid key. Substitute now:
  local talk-to-build that never runs out. Muse lanes build the game
  itself from outside, which is how this slice was made.
- **Real model assets**: the 🗿 Model Tray loads GLB models by link or
  file (vendored three.js GLTFLoader, MIT) plus pictures and sounds,
  with a SHA-256 manifest. Preset cards pointing at the boss's own
  repos are the next slice; file models too big for device storage
  place for the session and say so plainly.
- **Check runs / CI** for this repo still only guard deletions; the
  logic gate for this slice is `proof-tools/logic-test.mjs` in the build
  lane (11 checks: starter, talk builds, dream-build, share pack,
  YAML rows, autosave — all PASS 2026-12-14).

## Next slices toward 100%

1. Boss-asset preset cards (GLBs from his repos into the Model Tray).
2. Internet co-build op channel + second-peer proof on a real network
   (same-device merge/cursors proven; Trystero world-send wired).
3. Full rigid-body physics solver depth; avatar body shapes.
4. Repo gallery feed (local gallery + covers wired now; hosted feed
   needs a hosting call).
5. Wisps to 8 agent lanes; skill playbooks as cards; crew proposals.

## ALL PARTS checklist (boss correction 2026-12-14: all parts, not best parts)

Full extraction from SPAWN_REVERSE_ENGINEERED.md, SPAWN_STYLE_BUILDER_PLAN.md,
STUDY_LIVE_SELFBUILD.md, STUDY_OPEN_BUILDERS.md: **161 distinct parts**
(Spawn core/rooms/state 38, Savi/assets/publish/money/API/social/MCP 36,
Replit/live-edit/world-doc/share/talk 30, serverless rooms tech 10,
open builders three.js/GDevelop/Godot/PlayCanvas/Babylon/tldraw 41,
do-not-pull/rejected 6). No part is silently omitted: each is wired,
built as our equivalent, or named below with its free substitute.

### Wired/proven in game (incl. 2026-12-14 expansion)
Endless seeded terrain; joystick+A/B/X/Y; 16 picture cards; drag/turn/
scale/copy/delete; paint; behavior chips + 🧩 Behavior Bricks sheet;
talk-to-build + chips; ✨ dream-build + auto-grow + 🤖 Agent Team
(Builder/Decorator/Guide sub-agents with log); portals/places; coins;
minimap; share-link world; My Worlds; YAML world-file live round-trip;
BroadcastChannel room sync; 🌐 World Feed (starter worlds, publish shelf,
likes/plays local, remix/clone); 🎨 Asset Maker (custom assets shelf);
🏠 Room/Friends (Trystero peer-to-peer internet room code + chat +
send-world, same-device fallback); 💰 Coins & Shop + ⛽ fuel (free refill)
+ creator ledger; 🖼 HUD Editor (rename, toggle HUD pieces); ↩ Undo
snapshots before talk/dream orders; ⬇ Download game single file;
🌳 World list outliner (pick/delete rows); menu shell that always works
even if 3D fails, with on-screen load errors; demo links
?demo=build|talk|night|dream; AGENTS.md + API.md in repo.

### Depth pass wired 2026-12-14 (boss: keep building the remaining parts)
🎯 Quests + score rules (8 quests, progress bars, node chain, auto-check
+ coin/score payout); 🌦 day cycle on a seeded clock (sun/moon/stars,
sunrise/noon/sunset/midnight) + weather (rain/snow/fog particles);
🔎 Inspector with exact numbers (x/y/z/turn/size), color, roughness +
metalness sliders, behavior, solid/gravity physics flags, name, snap
toggle, and a draggable red/green/blue gizmo on the picked piece;
⚡ GDevelop-style event sheets (WHEN variable op value THEN action),
variables editor, touch signals; ✏️ Bricks Editor with line numbers,
live brick-word check, snippets, per-piece script DSL (spin/bob/move/
say/give/score — parsed, never eval) + world validator naming row/field;
🧊 Modes over the same world doc: voxel blocks (grid snap), 2D top-down,
2D side platformer, UI/score banner, plus avatar outfit colors;
🖼 Gallery with real cover snapshots snapped from the 3D view, publish
with cover, IndexedDB big shelf; 🗿 Model & Asset Tray: GLB load by link
or file (three.js GLTFLoader r160 vendored in `vendor/`, MIT), picture
billboards, sound shelf, prefabs (picked piece + neighbors), SHA-256
asset-bank manifest + JSON download; 👥 Co-Build: presence cursors with
name tags, operation log, lamport-clock last-writer-wins merge with
tombstones (Yjs-pattern equivalent, no foreign SDK embedded);
row schema fields (name/rough/metal/solid/gravity/script) in YAML v2
with vars/events/clock/weather/mode/seed; 🛠 Console & Health (fps,
chunks, link-budget meter + gzip size, storage, error log), Lock-In
plan preview (approve/skip), checkpoints + rollback, screenshot PNG,
headless bot play-test; talk grammar: rain/snow/fog/sunrise/noon/
midnight/quest/voxel/top-down/side view/score. New demo doors:
?demo=quest|day|inspector|events|bricks|voxel|top|side|gallery|model|
cobuild|console|bot.

### Partial — core wired, depth remaining (disposition: keep building)
HUD rows depth; per-place config/instances/persistence modes; state
split; physics solver depth (solid blocking + gravity fall now, full
rigid-body solver next); Savi taste (local agent + outside Muse
lanes); wisps (3 agents now, 8 lanes next); skill playbooks as cards;
creator mods; boss-asset tray presets from his repos (GLB link/file
loading wired now, repo gallery presets next); avatar body shapes
(outfit colors now); feed repo gallery (local gallery + covers now);
currency/shop (local now); crew proposals; MCP-style JS API depth
(window.DREAM + __dreamDepth now); Replit file-tree/console tabs;
internet co-build op channel (same-device op merge + cursors proven
with a real second tab; Trystero 0.21.5 MIT now vendored in
`vendor/trystero-nostr.js` so rooms need no CDN — it loads and joins,
but peer discovery did not complete within 120s from the build VM,
so second internet peer remains pending a real-network check); PlayCanvas ZIP export (single-file HTML + YAML +
manifest now); Babylon inspector tabs depth; tldraw planner/bindings
(snap now); CodeMirror proper (line-number bricks editor now).

### Impossible on static/no-server — named substitute, never faked
Hosted always-on rooms/crons (catch-up on open); frontier AI in-page
(local talk-to-build, no fuel cap); AI generation of art/music/voice
(procedural + WebAudio + speechSynthesis); content-hash CDN (repo +
IndexedDB hash manifest); character generation (primitive avatar builder);
real feed counts/reviews/social graph/notifications (local shelf, party
links, toasts); Creator Fund/Stripe payouts (local creator ledger;
real money = boss's own Stripe decision, 100% his); agent API accounts/
tokens/budgets (no-account local id + repo agents); Linux container
(phone is the container); guaranteed TURN relay (free STUN/Trystero,
plain fail message); hosted room backends PartyKit/Colyseus/Nakama/
Liveblocks (upgrade path only); embedding GDevelop/Godot/PlayCanvas
backend/Babylon/tldraw SDK/Monaco (patterns rebuilt ours; tldraw needs
paid production key, Monaco fails mobile — CodeMirror instead).
Spawn's no-export restriction is beaten: this game exports HTML/YAML/
share links anywhere, no platform permission.

### Counts
161 parts total. Core wired/proven: the playable self-building loop plus
feed/remix, bricks, asset maker, room, shop/fuel/ledger, HUD editor,
agent team, undo, download, outliner, and the 2026-12-14 depth pass
above (quests, day/weather, inspector/gizmo, events/variables, bricks
editor, modes/avatar, gallery covers/IndexedDB, GLB/picture/sound tray
+ manifest + prefabs, co-build cursors/op-merge, console/health,
plan preview, checkpoints, bot). Partial: depth items listed above,
each with a buildable next step. Impossible-static: 22, each with
named free substitute. Nothing omitted, no numbers faked: the 161
denominator is unchanged; depth items moved from Partial to Wired,
they were not new parts invented to inflate the count.
