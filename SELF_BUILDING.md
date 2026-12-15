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

1. ~~Boss-asset preset cards~~ DONE 2026-12-14 final pass (8 preset cards, real repo GLBs).
2. Internet co-build op channel + second-peer proof on a real network
   (same-device merge/cursors proven; Trystero world-send wired).
3. ~~Avatar body shapes~~ DONE; rigid-body-lite DONE, full solver rotation/joints depth remains.
4. Repo gallery feed (local gallery + covers wired now; hosted feed
   needs a hosting call).
5. ~~Wisps to 8; skill playbooks; crew proposals~~ DONE 2026-12-14 final pass.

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

### Final partials pass wired 2026-12-14 (boss: keep building the last partials)
🧍 Avatar body shapes (Hero/Slim/Stocky/Tall/Kid/Giant presets +
height/width/head/arm/leg sliders, live + saved + share-link);
📦 ZIP export/import in-browser (game HTML + world.yaml + world.json +
state.json + README + manifest with SHA-256; ZIP import rebuilds the
world live); 🛠 Studio file-tree tabs (Files / Inspector / API / State /
Export — world.yaml and world.json open live-editable and apply with no
reload, Babylon-style inspector tabs Transform/Material/Behavior/Script);
🤖 wisps 3→8 agent lanes (Builder/Decorator/Guide/Gardener/Architect/
Engineer/Artist/Scout, send one or all, full log); 📖 skill playbooks
as cards (Castle Town, Race Day, Party Night, Sky Base, Forest Village
— stepped, logged) + 👅 Savi taste profile learned from playbooks and
crew approvals; 🧑‍🤝‍🧑 crew proposals (crew reads the world, proposes
next build with reasons, approve/skip, taste-sorted); 💎 local currency
Dream Gems (exchange coins↔gems, gem kits, quests pay a gem, creator
ledger); 🧩 creator mods (Night Party / Coin Rain / Giant Trees / Spin
World packs + save-your-own mod from a piece's bricks); 🗂 per-place
config (each place own clock/weather/gravity, applied on portal travel)
+ place instances (separate saved copies of a place, switch live);
📦 rigid-body-lite solver (dynamic pieces: gravity per place, bounce,
friction, stacking support, player-bump shove; drop-crates demo);
💾 state split (player/economy/progress/settings separate from world
rows, state.json in ZIP + Studio tab); 🖼 HUD rows depth (add/remove/
reorder/resize/hide rows — score/quest/gems/coins/clock/custom words,
rendered live); 🔌 MCP-style API depth (window.DREAM_API: 12 tools with
tools/list + tools/call JSON-RPC-style envelope, testable in Studio);
⭐ boss-repo preset model cards in the Model Tray (Bannon, Atlas Vance,
Base Fighter, MDickie Fighter, Ladder, Table, Laura Matsuda, Karlach —
real GLB URLs from the boss's own public repos, sizes labeled);
🌐 repo gallery feed (live GitHub listing of the boss's public game
repos with play links); 🗺 tldraw-pattern planner (top-down drag map,
snap grid, bindings — bound pieces travel together; pattern only, no
SDK embedded); ✏️ editor depth (syntax highlight with unknown-word
marking, Tab autocomplete of brick words, find/replace, line errors —
CodeMirror-pattern rebuilt ours, no foreign editor embedded);
🌐 internet second-player fallback chain (boss 2026-12-14: wire the
fallback routes in): Route 1 Trystero MQTT, Route 2 PeerJS public
broker with deterministic room-code host ID (dream-iw-<room>),
Route 3 Trystero torrent trackers, Route 4 Trystero nostr relays,
Route 5 same-device tabs — staggered start, whichever finds a friend
first carries ops + presence cursors + chat + send-world; hello
actor-ID dedupe so multi-route friends count/merge once; route status
list + connection log in 🏠 Room; all libraries vendored MIT
(vendor/trystero-mqtt.js, vendor/peerjs.min.js,
vendor/trystero-torrent.js, vendor/trystero-nostr.js), no CDN, no
accounts/keys. Local proof: chain attempts all routes, dedupe proven,
same-device 2-tab merge proven, 0 page errors. Internet join itself
NOT proven from the build VM — its egress proxy refuses every
WebSocket upgrade (proxy tunnel failures in proof log), which also
explains earlier nostr timeouts; needs live two-tab/device check on a
normal network after landing. Talk grammar: crates/physics, zip, playbook,
crew, wisps, gems, avatar/tall/slim/stocky/giant, studio, planner,
places, mods. New demo doors: ?demo=avatar|zip|studio|wisps|playbook|
crew|gems|places|physics|planner|presets|api|mods|hudrows|bricks3|room.

### Partial — core wired, depth remaining (disposition: keep building)
Internet second-peer join on a real network (5-route fallback chain
wired, all routes attempt + wait locally, dedupe + same-device merge
proven; build-VM egress proxy blocks WebSocket signaling, so the join
proof needs a normal-network two-tab/device check after landing); full rigid-body solver depth beyond
rigid-body-lite (rotation dynamics, joints); Savi taste beyond
playbook/crew learning (frontier taste = impossible-static below);
hosted repo gallery counts/reviews (local + live repo listing now;
hosted feed needs a server call); CodeMirror proper embedding (editor
depth equivalent wired; embedding foreign editors stays in the
impossible-static list); Babylon scene-graph depth beyond inspector
tabs; tldraw bindings beyond planner move-together (constraints graph).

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
plan preview, checkpoints, bot). Partial: the short depth list above,
each with a buildable next step; the final-partials pass moved the
rest to Wired/proven. Impossible-static: 22, each with
named free substitute. Nothing omitted, no numbers faked: the 161
denominator is unchanged; depth items moved from Partial to Wired,
they were not new parts invented to inflate the count.

## Robustness note — WebGL degraded mode (2026-12-14)
WebGL/renderer creation failure no longer kills the module (the old catch
re-threw before any sheet/room wiring ran — live cloud-browser test: menu
dismissed, HUD live, snag toast, but no Room sheet or route statuses).
Now the game degrades to a 2D top-down map view with a clear card + toast
("3D is off — building, talk and rooms still work"); all sheets, the
5-route room chain, talk/build logic, share links and YAML keep working,
demo doors open their sheets, and a lost graphics context mid-session
degrades the same way. Proven in real Chrome with WebGL forced to fail
(?demo=room: sheet + route statuses/log, talk castle 12→24, build cards,
share/YAML, 0 page errors) plus normal-WebGL regression (meadow/player,
talk castle, room sheet, 0 errors). Proof: proof-tools/proof-degraded.cjs.

## Self-healing 3D (2026-12-14 night, boss: "Why is 3d off and why is it not fixing it?")
3D failure is never a user-facing state. Silent ladder: full attrs → no-AA → low-power/DPR1 → small buffer → tiny buffer, fresh canvas per attempt, failIfMajorPerformanceCaveat:false, contextlost auto-recreate with backoff, quiet 2D only as last resort with background retry every 12s and automatic swap back to 3D. Context freed on pagehide (cloud browser rendered once then failed = context exhaustion across retained tabs). Audit: exactly one WebGL context in the game; covers/screenshots reuse the main renderer. Proven local Chrome: normal 3D, forced context loss recovers, 3 failed attempts recover down ladder, all-fail quiet 2D then auto-back-to-3D, 0 page errors.

## WebGPU rung + polished 2D game view (2026-12-14 night, boss standard)
Spawn/open builders never show a broken state, so neither do we. When the
whole WebGL ladder fails, the game now tries WebGPU before any 2D:
three.js r160 WebGPURenderer bundled with esbuild from
examples/jsm/renderers/webgpu against our exact vendored three.module.js
(vendor/three.webgpu.js, 303,750 B, MIT; lazy-loaded only on WebGL
failure, so normal play never downloads it). Same scene/materials/fog/
points/GLB meshes — the game's renderer surface is only
render/setSize/setPixelRatio/domElement/dispose, all guarded, render
throws drop back into recovery. No navigator.gpu / no adapter / module
missing fall through quietly (never constructs the renderer's internal
WebGL2 backend). Final fallback is a real 2.5D top-down game view, not a
debug map: terrain tiles with water/sand/paths, grass and flowers,
deterministic forest/rock scatter (same formula as 3D chunks), every
piece a recognizable sprite with shadow (house/castle/tower/tree/wall/
bridge/ramp/arena/portal/lamp/fountain/rock/coin/bot/car/sign/block/
platform/model/picture), animated player in avatar colors, bob/bounce/
coin-spin/portal-pulse/fountain spray, day/sunset/night tint with stars
and lamp glow, rain/snow/fog. No "3D is off" card, no "bringing 3D
back" pill; background retry (WebGL ladder, then WebGPU) every 12s swaps
back silently. Pointer input is delegated so canvas swaps never lose
drag/place, and tap-to-place/select/drag map correctly in the 2D view.
Proof: proof-tools/proof-webgpu-2d.cjs (normal 3D regression; WebGL
forced-fail → WebGPU rung attempted; both forced-fail → polished 2D with
talk/build/room working; silent swap back to 3D; 0 page errors).
Honest limit: this VM's headless Chrome exposes navigator.gpu but no
adapter (no Dawn), so a completed WebGPU render is not proven here —
the rung, guards and fall-through are; real Chrome/Android with WebGPU
takes the rung before 2D.
