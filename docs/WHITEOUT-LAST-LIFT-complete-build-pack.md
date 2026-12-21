# WHITEOUT — LAST LIFT
## Complete AI Build Pack (give this whole file to the AI builder)

> **Honest status first:** This is a desk concept, not a validated game. ChatGPT Instant scored it **5.9/10 now, 7.8/10 ceiling** with the additions in this pack. It is **not 9/10**. 9/10 needs proof: the 15-second concept clip test (3,000+ organic views, 35% watch 12s+, 1.5% shares, 1% "where can I play" requests) plus 50 independent testers. Build the MVP prototype first, test, then expand. Features alone do not make 9/10.

---

## MASTER PROMPT — paste this into the AI builder verbatim

```
Build a complete mobile horror puzzle game called "WHITEOUT — LAST LIFT" from the full specification below. Follow the specification exactly. Do not invent extra systems, do not add ads, do not add gore, do not add multiplayer, accounts, or backend.

One-line hook: "There are four cabins. Only three passengers." You are the night operator of a cursed ski lift. Slide cable car cabins along the line to rescue stranded passengers before the blizzard kills them — but one cabin carries Passenger Zero, who is not on the manifest, wears your face's clothes, and must never reach the station.

Platform: Android first, iOS second, portrait 9:16, one-thumb touch controls, offline, no internet needed. Engine: Godot 4 (free, solo-friendly) — or Unity if Godot is unavailable. Target: runs smoothly on a mid-range Android phone, APK under 150 MB, 60 fps in gameplay, cold start under 3 seconds.

Core mechanic — Deadlock Lift: cabins sit on a cable network (nodes and tracks over a gorge). Tap a cabin, then tap a connected empty node, or swipe the cabin in a direction; it slides along the track until blocked. Goal of each shift: bring every real passenger cabin to the station dock before warmth runs out, without ever docking Passenger Zero's cabin. Cabins block each other, so order matters — an arrow-escape / sliding-block puzzle wearing a horror skin.

Every shift (3–5 minutes) follows this loop: (1) Manifest shows N passengers. (2) Inspect cabins: tap a cabin to zoom — check ticket date, reflection in frosted glass, frost pattern, breath fog. One passenger is wrong. (3) Slide cabins to rescue the real ones. (4) Radio events interrupt: the Dispatcher gives instructions, one per run is a lie; choose to obey or ignore. (5) Warmth meter drains; lantern light shrinks; the Faceless Mountaineer gets closer each time you make a mistake. (6) Shift ends: rescued count, manifest truth revealed, ending fragment unlocked.

Art: photorealistic-inspired 2.5D. Pre-rendered / AI-generated painted backgrounds (blizzard resort, gorge, frozen lake, lodge, pine forest), layered parallax snow, blue-grey storm light, orange lantern light as the only warm color. Characters: Survivor in torn red parka with brass lantern; Faceless Mountaineer, very tall, grey tattered clothes, red scarf, blank face; Lake Bride, pale woman in white dress, reflection moves alone; Passenger Zero, silhouette in the same red parka, face missing; Dispatcher, voice only on radio.

Horror rules: no gore, no blood, no cheap loud jump scares. Fear comes from wrong details, silence, stillness, and things moving when not watched. Sound: blizzard wind, cable creaks, ice cracks, radio static, heartbeat, sudden silence. No music except a deep drone.

Monetization: free demo (first 3 shifts), one-time $3.99 unlock for the full game. No ads inside horror. No energy timers, no pay-to-win.

Build in this order and stop after each phase for testing: Phase 1 — sliding cabin puzzle prototype with 3 shifts, warmth meter, win/lose. Phase 2 — inspection system, Passenger Zero rules, radio choices. Phase 3 — art, sound, all screens, daily challenge, endings. Phase 4 — polish, store assets, release build. After each phase, report what works, what is placeholder, and run the acceptance tests listed in the specification. Never claim a feature works unless it was tested.

The full specification follows. Build exactly that.
```

---

## 1. Game identity

- **Title:** WHITEOUT — LAST LIFT
- **Hook:** "There are four cabins. Only three passengers."
- **Genre:** Horror sliding-puzzle / anomaly-inspection. Arrow-escape puzzle × cursed ski-lift rescue × spot-the-wrong-passenger.
- **Platform:** Android first, iOS second. Portrait 9:16. Offline. One-thumb play.
- **Engine:** Godot 4 (free, light, good 2.5D, solo $0). Unity acceptable fallback. No custom engine.
- **Session:** 3–5 minutes per shift. Designed for night play, headphones recommended (say so on loading screen).
- **Audience:** Horror-short / anomaly-game fans (Exit 8, That's Not My Neighbor audience), puzzle players who want dread instead of candy.
- **Price:** Free demo 3 shifts → $3.99 one-time unlock. No ads in horror.

## 2. Core loop, minute by minute (one shift)

1. **0:00 — Manifest (10s).** Clipboard UI: "SHIFT 7 — Passengers: 3. Cabins on line: 4. Storm: severe." One line of Dispatcher radio text/voice. Player taps BEGIN SHIFT.
2. **0:10 — Inspect (30–60s).** Cabins hang over the gorge. Tap any cabin to zoom to its frosted window: passenger silhouette, ticket stub, reflection, breath fog on glass. Player marks one cabin SUSPECT (or none). Inspection is free but warmth drains slowly, so dawdling costs.
3. **1:00 — Slide (2–3 min).** Slide cabins along tracks to the station dock. Each docked real passenger: bell, lantern flare, warmth +small. Wrong dock (Passenger Zero) = shift fail sequence. Blocked slides, deadlocks, and re-ordering are the puzzle.
4. **Interruptions (2–3 per shift).** Radio choice events, Lake Bride sighting on the ice below, Mountaineer appears one step closer after each mistake, wind gust randomly slides an unsecured cabin one node (telegraphed 2s before).
5. **End (20s).** Manifest truth reveal: "Passengers rescued: 3. Manifest said: 3. Cabins returned: 4." Stamp: SHIFT COMPLETE / SHIFT LOST. Unlock: ending fragment, warmth-debt choice (see §7), next shift.

## 3. Deadlock Lift mechanic — exact rules

- **Board:** A graph of nodes connected by cable tracks, drawn over the gorge. Node types: track node (holds 1 cabin), station dock (goal), siding (holds 1 cabin, off main line), frozen node (cabin there cannot move until thawed with lantern, costs warmth).
- **Move:** Tap cabin → legal destination nodes glow → tap destination, OR swipe cabin toward a connected node. Cabin slides along the track until it reaches the tapped node or is blocked by another cabin / broken track. One move = one slide, any distance along a straight connected path. No diagonal, no passing through cabins.
- **Goal:** Dock all real passenger cabins. Empty cabins may dock or stay. Passenger Zero's cabin must never dock; if it enters the dock node, fail.
- **Blocking:** Cabins block each other. Some shifts require parking a cabin in a siding, or docking an empty cabin first to clear the line.
- **Cable tension:** Each slide adds tension; at max tension the cable screams and the next slide is forced to be the shortest one (or tension resets by waiting 5s while warmth drains). Prevents mindless shuffling. (Introduce Shift 4+.)
- **Wind gust:** Telegraph: cables sway + audio cue 2s before. One random unsecured cabin slides 1 node downwind if free. Player can "brake" a cabin (long-press, costs warmth) to lock it for the shift.
- **Undo:** 3 undos per shift, free. After that, undo costs warmth. Undo never reverses a dock.
- **Win:** All real passengers docked. **Lose:** Passenger Zero docked, warmth reaches 0, or all real passengers freeze (their individual warmth timers expire).

## 4. Passenger Zero inspection — exact rules

- Exactly one cabin per shift (Shift 2+) carries Passenger Zero, except rare "clean" shifts (manifest = cabins, all real — teaches doubt) and late shifts with a decoy anomaly.
- **Tell categories (exactly one primary tell per shift, from this list):**
  1. Ticket date is tomorrow / 1966 / the player's shift number.
  2. Reflection in frosted glass faces the wrong way or moves late.
  3. No breath fog on glass while others fog.
  4. Frost pattern forms a handprint from inside.
  5. Silhouette wears the survivor's exact torn red parka.
  6. Passenger count inside cabin changes between zooms (1 → 2).
  7. Cabin sways against the wind.
  8. Manifest name matches the player's entered name.
- Inspection zoom shows: silhouette, ticket, glass. Player can tag SUSPECT (one tag, movable). Tagging correctly before docking anyone grants warmth bonus; tagging wrong costs warmth when revealed.
- The player may also choose to never dock the suspect and finish with it stranded — that is the correct play. Stranding a real passenger = they freeze = partial fail (shift completes, ending worsens).

## 5. Radio choices (Last Signal)

- 2–3 radio events per shift. Dispatcher voice + text. Two choices each, timer 10s (no answer = silence choice).
- **One instruction per run is false** (e.g., "Cabin 4 is clear, dock it first" when Cabin 4 is Zero). Tells for the lie: static burst before it, wrong call-sign, dispatcher uses player's name (he should not know it).
- Choice consequences: warmth, cabin position change, Mountaineer distance, ending flags. Choices are remembered across shifts (save flags).
- Sample events: "Do not rescue cabin four. The passenger is you." / "Turn your lantern off. He finds you by light." (true — Mountaineer pauses, but inspection gets harder in dark) / "The woman on the lake is a passenger. Bring her up." (lie — docking her cabin equivalent fails).

## 6. Characters — behavior rules

- **Survivor (player character):** Night operator, torn red parka, brass lantern. Never speaks except radio replies (choice text). His lantern radius = warmth meter visual.
- **Faceless Mountaineer:** Very tall, grey tattered clothes, red scarf, blank face. Stands motionless in background. **Distance system:** 5 steps away at shift start. Each mistake (wrong tag, tension max, docking empty cabin unnecessarily, obeying false radio) = 1 step closer. At 0 steps: he is directly behind the operator → shift fail, cut to black, no scream. He only moves when screen is dark / during radio static / between zooms. Never animated walking.
- **Lake Bride:** Pale woman, white dress, barefoot on frozen lake below. Body still; reflection walks. Appears in background of some shifts. If player zooms her (tap lake), reflection looks up — warmth penalty, lore fragment. She is a warning system: when she faces the station, a wind gust is coming.
- **Passenger Zero:** Silhouette in survivor's red parka, face missing. Sits still; stands up slowly if his cabin is left adjacent to the station for 20s. If docked: lights die, manifest rewrites itself, fail.
- **Dispatcher:** Voice only. Calm, professional, one lie per run. Late-game reveal: dispatcher died in 1966; the radio has no battery.
- **Treeline Giant (background only):** Huge silhouette, two amber eyes, pine forest zone. Pure dread dressing, appears in menu/loading art and Shift 9+ backgrounds. No mechanic.

## 7. Warmth Debt upgrades (meta progression)

Between shifts, spend rescued-passenger "warmth" on upgrades. **Every upgrade attracts the creature** — power has a horror price:

| Upgrade | Benefit | Debt (cost) |
|---|---|---|
| Bigger lantern | +warmth pool | Mountaineer starts 1 step closer |
| Cable grease | Slides add less tension | Wind gusts stronger |
| Manifest carbon copy | One free correct-tag hint per shift | Dispatcher lies twice per run |
| Brake pads | Braking free | Frozen nodes appear earlier |
| Radio filter | Lie tell is clearer | Radio events +1 per shift |
| Second siding key | Extra siding node unlocked | One extra empty cabin blocks line |

Max 3 upgrades equipped. Respec free between shifts. No real-money upgrades.

## 8. Daily challenge — "Today's Last Lift"

- One seeded shift per day, same for all players (date seed, offline-generated, no server).
- Fixed board + fixed tell + fixed lie. Score: time, moves, warmth left, correct tag. Share card image: "4 cabins. 3 passengers. I got them home in 2:41." with manifest stamp art. No leaderboard server needed for MVP; share via system share sheet.
- Streak counter, no punishment for missing a day (no streak guilt).

## 9. Endings (Missing Manifest)

5 endings, determined by flags: Zero docked count, real passengers stranded, radio lies obeyed, Lake Bride interactions, final shift choice.

1. **Dawn Shift (best):** All real passengers saved across final arc, Zero stranded on line at dawn. Operator walks down mountain. Manifest blank.
2. **The Fourth Passenger:** Zero docked in final shift. Next night, a new operator arrives; manifest already lists 4.
3. **Warmth Debt Paid:** Player took all upgrades; Mountaineer takes the lantern; operator becomes the still figure in the snow.
4. **Dispatcher:** Player obeys every radio order including lies; final reveal — player voice is now on the radio, guiding the next operator.
5. **Lake Bride:** Player repeatedly zooms/answers the Bride; final shift ends on the ice, reflection walking away wearing red.

Ending gallery screen: manifest pages, locked ones shown as frosted silhouettes.

## 10. Levels — first 10 shifts

| Shift | Cabins | Passengers | New element | Tell |
|---|---|---|---|---|
| 1 | 2 | 2 | Sliding + docking tutorial, no Zero | — |
| 2 | 3 | 2 | Passenger Zero introduced, inspection | No breath fog |
| 3 | 4 | 3 | The hook shift: 4 cabins 3 passengers, siding | Ticket date tomorrow |
| 4 | 4 | 3 | Cable tension | Reflection wrong way |
| 5 | 5 | 3 | Wind gusts + brake | Sways against wind |
| 6 | 5 | 4 | Radio lie introduced | Red parka silhouette |
| 7 | 5 | 3 | Frozen node + lantern thaw | Handprint frost |
| 8 | 6 | 4 | Clean shift (no Zero — doubt) | — |
| 9 | 6 | 4 | Lake Bride gust warning, Treeline Giant bg | Passenger count changes |
| 10 | 6 | 5 | Two anomalies, one is decoy (real passenger, odd ticket) | Name = player name |

Full game: 30 shifts (3 acts × 10), each act adds one system, final shift = dawn choice. Demo = Shifts 1–3 free.

## 11. Environment zones (backgrounds)

1. **Station platform** (main gameplay): operator booth, manifest board, dock, gorge below, cable lines. 2. **Gorge / cable span:** cabins over drop, frozen river far below. 3. **Frozen lake:** Lake Bride zone, visible below station in later shifts. 4. **Lodge interior:** menu, upgrades (fireplace), ending gallery (manifest desk). 5. **Pine forest / treeline:** loading art, Giant sightings, final walk. 6. **Summit station:** Act 3 background, dawn ending.
Each zone: 1 hero background + parallax layers (far mountains, mid pines, near snow) + falling snow particle layer.

## 12. Screens — complete list with layout

1. **Splash:** Black, lantern relights, title fades. 2. **Main Menu (lodge window view):** Title, CONTINUE SHIFT, SHIFT SELECT, TODAY'S LAST LIFT, MANIFEST (endings), SETTINGS. Mountaineer silhouette far outside window; each menu visit he is randomly nearer (never explained). 3. **Manifest / Briefing:** Clipboard, shift number, passengers, cabins, storm level, dispatcher line, BEGIN. 4. **Gameplay (station):** Top bar: warmth lantern icon + meter, manifest count "3 / 4", pause. Center: cable network + cabins. Bottom: SUSPECT tag button, UNDO (count), BRAKE hint. Mountaineer in background at current distance. 5. **Inspection Zoom:** Full-screen cabin window, ticket stub bottom-left, TAG SUSPECT / CLOSE buttons, breath fog animation. 6. **Radio Event:** Gameplay dims, radio UI bottom sheet, waveform, two choice buttons, 10s timer ring. 7. **Shift Result:** Manifest stamp animation, rescued/stranded/Zero truth, warmth earned, NEXT SHIFT / RETRY / MENU. 8. **Warmth Debt (upgrades):** Lodge fireplace, upgrade cards with benefit + debt in red. 9. **Shift Select:** Cable line map, 30 nodes, locked = frosted. 10. **Daily Challenge:** Date, seed manifest, best score, share card preview. 11. **Ending Gallery:** Manifest book pages. 12. **Settings:** Sound/music/voice volume, vibration, reduce flashing, text size, language (EN first), restore purchase, credits. 13. **Pause:** Resume, restart shift, settings, quit to menu. 14. **Fail Sequence:** Full-screen black, one sound, manifest rewrite, RETRY. 15. **Paywall (after Shift 3):** "The storm is not done. Unlock all 30 shifts + daily challenge — $3.99 once. No ads. Ever." Restore purchase link.

## 13. UI / HUD rules

- Fonts: condensed typewriter/manifest style for documents; clean sans for buttons. Minimum touch target 48dp. All critical info readable in 1 glance: warmth, manifest count, undo count.
- Colors: storm blue-grey `#2E3B47`, snow `#E8EEF2`, lantern orange `#E8862E` (only warm color, used for warmth/interactables), parka red `#A62B25` (danger/Zero/suspect), ink black `#0B0E11`. No purple/blue neon gradients, no cartoon colors.
- Interactable nodes glow lantern-orange; suspect tag = red stamp; docked passenger = soft bell + warm flare. Colorblind-safe: suspect also gets an X stamp shape, warmth also shown as number.

## 14. Controls

- Tap cabin → legal nodes glow → tap node to slide. Swipe cabin = slide that direction. Tap cabin twice / long-press cabin = inspection zoom. Long-press + BRAKE = lock cabin. Pinch = slight zoom on board (optional). All one-thumb, portrait. Haptics: soft tick on slide start, thunk on block, heartbeat vibration when Mountaineer ≤2 steps (can disable).

## 15. Art direction + generation prompts

Style: photorealistic-inspired painted 2.5D, cinematic, blue-grey storm light, orange lantern accent, heavy snow atmosphere, no cartoon, no gore. Backgrounds AI-generated then cleaned; cabins/characters as layered sprites with rim light matching storm.

**Character lock (paste in every image/video prompt):**
```
Same characters every scene: (1) Survivor — young man, torn red parka, black gloves, flickering brass lantern, terrified expression. (2) Faceless Mountaineer — very tall, tattered grey mountaineer clothes, red scarf, smooth blank face with no eyes, nose or mouth, stands perfectly still. (3) Lake Bride — pale woman, long black hair, white dress, barefoot on ice, body still, reflection moves on its own. (4) Passenger Zero — silhouette inside cable car cabin, same red parka as survivor, face missing.
```
**Environment lock:**
```
Same place every scene: alpine ski resort in blizzard at dusk/night, four cable car cabins on one line over a gorge, frozen lake, pine forest, abandoned lodge with warm dying fireplace light, deep snow, blue-grey storm light, orange lantern light as the only warm color.
```
**Negative prompt:**
```
cartoon, anime, CGI game render look, plastic skin, blurry, low quality, deformed hands, extra fingers, text, watermark, logo, bright daylight, cheerful mood, gore, blood
```

## 16. Animation list

Cabin slide (ease-in-out + sway settle), cabin sway idle (wind-synced), dock arrival + door light, silhouette stand-up (Zero, slow), breath fog pulse on glass, reflection delay (inspection), manifest number rewrite (3→4, ink bleed), stamp slam (result), lantern flicker (warmth-linked), snow particles (3 layers), Mountaineer appearance (cut, never walk), Lake Bride reflection walk, ice crack spread, radio waveform, fireplace embers (menu/upgrades), cable tension shake + frost fall, wind gust sway wave across line.

## 17. Sound & music list (+ prompts)

No melodic music. Deep drone bed + diegetic sound. Generate/record: blizzard wind loop (3 intensities), cable creak, cabin slide rumble, block thunk, dock bell, manifest stamp, radio static burst, dispatcher voice lines (calm male, slight radio filter; record TTS then process), radio whisper (Zero), ice crack, heartbeat (2 speeds), lantern glass tick, silence cut (fail), distant scream (once, Act 3 only), UI paper/clipboard sounds.
**Sound generation prompt:**
```
blizzard wind, cable car creaking, ice cracking, radio static whisper, heartbeat rising, sudden total silence at end, deep drone only, no music, no melody
```

## 18. Horror rules

- Fear = wrong details + stillness + silence. No gore, no blood, no screaming jump scares; max one soft scare per shift, earned by player mistake.
- **Snow Tells the Truth:** footprints appear in snow toward station after mistakes; player can read danger from environment.
- Pacing: quiet puzzle → small wrongness → radio interruption → consequence. Never two scares back-to-back.
- The Mountaineer never runs, never speaks, never touches on screen. Cut to black is the scare.
- Reduce-flashing + scare-intensity setting (Standard / Reduced) for accessibility; Reduced removes heartbeat vibration and silhouette stand-up speed doubles down (slower = less startling).

## 19. Difficulty & fail states

Difficulty from puzzle complexity + warmth pressure + tell subtlety, never from controls. Assist options: extra undo, warmth +50% ("Lantern Keeper" mode), tell category hint after 2 fails on same shift. Fail states: Zero docked; warmth 0 (lantern dies, black); Mountaineer reaches operator; all real passengers freeze. Partial fail: real passenger stranded. Retry is instant, same shift, tell may re-roll after 3 fails.

## 20. Save / progression

Local save only (no account, no server): unlocked shifts, stars (warmth/moves), upgrades equipped, ending flags, daily streak + best, settings, purchase unlock flag. Autosave after every shift and choice. Cloud save optional later via platform (Play Games / Game Center), not MVP.

## 21. Monetization

Free demo Shifts 1–3 → **$3.99 one-time unlock**: all 30 shifts, daily challenge, endings. No ads (ads kill horror), no energy, no loot, no pay-to-win. Optional later: $1.99 "Act 4 — Summit" expansion only if base sells. Regional pricing via store tiers.

## 22. ASO / store

- **Title:** WHITEOUT: Last Lift — Horror Puzzle
- **Subtitle:** 4 cabins. 3 passengers. Slide, inspect, survive the shift.
- **Keywords:** horror puzzle, offline horror game, anomaly game, sliding puzzle, ski lift, whiteout, scary puzzle, spot the difference horror.
- **Screenshots (in order):** 1) 4 cabins + manifest 3 (the hook, big text "4 CABINS. 3 PASSENGERS.") 2) Inspection zoom, wrong reflection 3) Mountaineer behind operator 4) Radio choice "Do not rescue cabin four" 5) Lake Bride reflection 6) Daily share card.
- **Icon:** Red parka silhouette in cabin window, manifest "3" crossed to "4", storm background. No text except 3→4.
- **Trailer:** 15s concept clip first (cabin mechanic), then 30s world trailer.

## 23. Tech architecture (simple)

Godot 4, 2D scenes + parallax. Data-driven shifts: each shift = JSON/resource (graph nodes, edges, cabin start positions, passenger/Zero assignment, tell type, radio events, warmth budget). Puzzle solver check in editor: every shift must be solvable and Zero-dock must be avoidable — validate all 30 shifts with a BFS solver before shipping. Seeded RNG for daily. Local save file (JSON, versioned). No backend, no analytics SDK in MVP (privacy label: no data collected). Build: Android AAB, target API current Play requirement, 64-bit.

## 24. Build order — MVP phases + acceptance tests

**Phase 1 — Prototype (the only phase before clip-test verdict):** sliding mechanic, graph board, warmth meter, Shifts 1–3 grey-box, win/lose/retry. *Accept:* 3 shifts playable start-to-finish on a real Android phone; solver confirms solvable; 60 fps; no crash in 20 runs.
**Phase 2 — Horror systems:** inspection + tells, Zero rules, radio choices + lie, Mountaineer distance, fail sequences. *Accept:* tester can explain the tell unprompted; Zero dock fails correctly; lie is detectable but not obvious (test with 5 people).
**Phase 3 — Content & art:** all 30 shifts, zones, characters, sound, daily challenge, endings, upgrades, all 15 screens. *Accept:* full playthrough, all 5 endings reachable, daily seed identical on 2 devices.
**Phase 4 — Release:** paywall/IAP, store assets, privacy policy, AAB, closed test 50 testers. *Accept:* purchase + restore works, crash-free 99.5%+, Day-1 retention target 30%+ in closed test before public launch.

**Validation gates (do not skip):** Clip test pass → Phase 1. Phase 1 fun with 10 testers → Phase 2. Closed test retention pass → launch. If clip test fails at real view counts, do not build the full game.

## 25. Asset list

Backgrounds: 6 zones × (hero + 2 parallax layers). Sprites: cabin (4 variants: empty, passenger, Zero, docked-lit), survivor (idle, lantern raise), Mountaineer (5 distance scales), Lake Bride + reflection, Giant eyes, manifest board, ticket stubs (8 tell variants), radio UI, stamp. UI: buttons, meters, icons (warmth, undo, brake, suspect). Audio: §17 list (~25 files). Fonts: 2. Store: icon, 6 screenshots, feature graphic, 15s + 30s trailers.

## 26. Per-asset generation prompts (copy-paste)

- **Station background:** `abandoned ski lift station platform at night in blizzard, cable car line over deep gorge, operator booth with warm lantern light, frozen lake far below, pine forest, blue-grey storm light, photorealistic painted game background, vertical 9:16, no characters, no text` + environment lock + negative.
- **Cabin sprite:** `single vintage cable car cabin, frosted windows, warm interior light, snow on roof, side view, transparent background, photorealistic painted game sprite, storm rim light` + negative.
- **Mountaineer:** `very tall faceless mountaineer, tattered grey clothes, red scarf, smooth blank face no eyes nose mouth, standing perfectly still in snowstorm, full body, transparent background, photorealistic horror` + negative.
- **Lake Bride:** `pale woman in white dress barefoot on frozen lake in blizzard, long black hair, body perfectly still, reflection in ice walking toward camera, photorealistic horror, vertical` + negative.
- **Icon:** `cable car cabin window with red parka silhouette, face missing, manifest numbers 3 crossed out replaced by 4, blizzard storm background, bold readable mobile game icon, no other text` + negative.
- **Concept clip:** use the 15-second clip pack prompts (Clip 1 cabin mechanic first).
- **Trailer:** use the video prompt pack master prompt.

---

*End of pack. Reminder: desk concept 5.9/10 now, 7.8/10 ceiling, not validated 9/10. Clip test first, prototype second, full build only after proof.*
