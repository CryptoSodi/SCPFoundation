# Phobies-Inspired SCP Tactics Plan

Research date: 2026-07-08

## Goal

Build a turn-based tactical card/creature battler inspired by the structure of Phobies, but with original rules, screens, art direction, names, maps, UI, and SCP-themed systems. Phobies should be treated as a genre reference and product-flow reference, not as something to copy directly.

Our version should feel like a Foundation containment-breach strategy game: cold facility UI, dangerous anomalies, risk management, and tense asynchronous decisions.

## Source Pass

Useful references found:

- Google Play listing: https://play.google.com/store/apps/details?id=com.smokingguninc.phobies
- Official Phobies site: https://www.phobies.com/
- Steam page: https://store.steampowered.com/app/1254130/Phobies/
- Community Game Help Hub: https://www.reddit.com/r/PhobiesGame/comments/1ohg5wj/game_help_hub/
- Wiki-style mechanics summary: https://fr.wikipedia.org/wiki/Phobies_batailles_de_cartes

Important source notes:

- Google Play currently describes Phobies as a TCG/CCG with 200+ Phobies, tactical positioning, board control, panic points, hex maps, hazards, real-time Arena Mode, asynchronous PvP, Challenge Mode, Friend Duels, cross-platform play, weekly leagues, seasonal rewards, daily rewards, quests, and events.
- The official site describes the game as a tactical CCG where players summon Phobies, use abilities, fight in asynchronous battles and Arena, complete challenges, and duel friends.
- Steam describes it as a tactical card-collecting strategy game with hex-based environments, hazardous tiles, practice mode, PvE challenge mode, asynchronous PvP, Arena Mode, cross-platform capabilities, and Steam turn notifications.
- The wiki-style page notes the core win paths: control panic points to damage the enemy heart, kill all opposing Phobies, or attack the heart directly. It also mentions keys as the summon economy.

## What Phobies Is Doing

Phobies combines four game types:

- Tactical board game: hex map, movement, terrain, hazards, control points, line/area abilities.
- Collectible card game: unlockable creature cards with costs, rarity, levels, stats, roles, and abilities.
- Async tactics PvP: multiple slow-turn matches can run in parallel.
- Live PvP: Arena Mode lets both players sit down for a faster real-time turn-based session.

The main appeal is not one mechanic by itself. It is the combination of:

- Short readable turns.
- Long-term collection.
- Many concurrent async matches.
- Strong creature personality.
- Small tactical maps with pressure points.
- Enough special abilities to create memorable combos.

## Core Battle Loop

The likely Phobies-style turn loop:

1. Player enters a match with a roster/hand of available Phobies.
2. Each side protects a heart/base.
3. Player gains or spends keys to summon units.
4. Units move across a compact hex board.
5. Units attack, use special abilities, capture panic points, or threaten the enemy heart.
6. Panic points apply pressure through recurring heart damage.
7. The player submits the turn.
8. The opponent responds either immediately in live Arena or later in async mode.

For our SCP version, this becomes:

1. Player opens an Incident Loadout.
2. Each side protects a Site Core.
3. Player gains Containment Resources.
4. Player deploys anomalies, MTF squads, equipment, or GOI assets.
5. Units move, attack, capture Breach Nodes, trigger containment abilities, or damage the Site Core.
6. Breach Nodes and Breach Risk create ongoing pressure.
7. Player submits the turn.
8. Opponent responds live or later from their Incident Queue.

## Screen Study

These are the Phobies screen categories we should study and recreate as original SCP equivalents.

### 1. Home / Lobby

Observed purpose:

- Main navigation hub.
- Large entry points for Play and Arena.
- Profile/portrait/rank area.
- Currency/resource counters.
- Deals/shop entry.
- Settings.
- Event/reward prompts.

SCP equivalent:

- "Site Command" hub.
- Primary buttons: Incidents, Live Breach, Archives, Requisitions, Training, Personnel.
- Profile shown as Foundation clearance badge.
- Currencies become Clearance, Research Data, Containment Credits, and classified materials.
- Event area becomes active breach bulletin or O5 directive.

### 2. Mode Select

Observed purpose:

- Async battles.
- Arena Mode.
- Challenges.
- Friend duels/Frenemies.
- Practice/testing.

SCP equivalent:

- Delayed Multiplayer: "Open Incidents"
- Live Multiplayer: "Live Breach"
- PvE Puzzles: "Containment Drills"
- Friend Duels: "Cross-Test Authorization"
- Practice: "Simulation Chamber"

This screen should clearly explain time commitment through UI labels:

- Live Breach: both players online, timed turns, finish in one sitting.
- Open Incidents: play many cases at once, close the app, return when another player acts.

### 3. Async Match List

This is critical because the user specifically wants delayed multiplayer.

Required screen behavior:

- List 10-20 active matches/cases at once.
- Sort "Your Turn" matches to the top.
- Show opponent, map, turn number, remaining timer, current Site Core health, and last action summary.
- States: Your Turn, Waiting, New Move, Expiring Soon, Victory, Defeat, Forfeit Risk.
- Allow one-tap resume into a match.
- Show a badge count from home when any match needs attention.
- Support push notifications later.

SCP equivalent:

- "Incident Queue" with case cards.
- Each case card displays:
  - Case ID, opponent codename, facility/map, threat class, turn timer.
  - Site Core health for both sides.
  - Breach Risk level.
  - Last event: "SCP-173 captured Relay B" or "MTF Squad eliminated SCP-939."

### 4. Live Arena Screen

Observed purpose:

- Faster competitive mode for players who are online together.
- Uses the same tactical battle rules but changes pacing and matchmaking expectations.

SCP equivalent:

- "Live Breach" matchmaking.
- Queue screen with selected loadout, estimated wait, cancel button, and ranked/unranked toggle later.
- In-match UI should include a visible turn timer and connection state.
- Live mode should reuse the same deterministic battle engine as async mode.

### 5. Battle Screen

Observed purpose:

- Hex/isometric tactical board.
- Player status in top corners.
- Hand/card row along the bottom.
- Selected unit/card detail panel.
- Key/resource display.
- End Turn button.
- Movement, attack, special ability, undo, and submit-turn actions.
- Environmental hazards and control points visible on the map.

SCP equivalent:

- Hex or square tactical containment map.
- Top UI: Player A/B Site Core health, resources, turn number, timer.
- Bottom UI: deployable Case Files/cards.
- Right/side panel: selected unit stats and ability controls.
- Board objects: Breach Nodes, containment doors, hazard tiles, cover, elevators, portals, reality anchors.
- Action buttons: Move, Attack, Ability, Wait, Undo, Submit Turn.

Important: keep battle UI readable before adding horror polish. Players must instantly understand legal moves, attack ranges, node ownership, and the consequences of ending a turn.

### 6. Collection / Card Roster

Observed purpose:

- Browse unlocked Phobies.
- See stats, rarity, levels, costs, abilities, and upgrades.
- Encourage collection and long-term progression.

SCP equivalent:

- "Anomaly Archives" or "Case Files."
- Unit card details include:
  - SCP/asset name.
  - Object class or role.
  - Cost, health, move, attack, range.
  - Passive and active ability.
  - Breach Risk.
  - Tags: Anomalous, Human, Mechanical, Cognitohazard, Undead, Reality-Bender, Foundation, GOI.
  - Upgrade/research path.

### 7. Upgrade / Progression Screen

Observed purpose:

- Level up favorite units.
- Spend earned resources.
- Improve competitive edge.

SCP equivalent:

- "Research Lab" or "Containment Upgrade."
- Upgrades must be careful: avoid making PvP pay-to-win in the prototype.
- For MVP, use fixed unit stats.
- For later progression, upgrades can be cosmetic, PvE-only, or league-separated until balance is solved.

### 8. Challenge / Practice Screen

Observed purpose:

- Teach tactics through puzzle objectives.
- Let players test units and strategies.

SCP equivalent:

- "Containment Drills."
- Puzzle examples:
  - Contain SCP-173 before it reaches the Site Core.
  - Use Scranton Reality Anchor to suppress a reality-bender.
  - Bait SCP-096 without triggering lethal pursuit.
  - Capture two Breach Nodes in one turn.

### 9. Rewards / Events / Shop

Observed purpose:

- Daily rewards.
- Quests.
- Weekly/seasonal rewards.
- Events.
- Packs, currencies, offers.

SCP equivalent:

- "Requisitions" for unlocks.
- "O5 Directives" for missions.
- "Incident Reports" for daily/weekly rewards.
- "Black Vault" for packs/unlocks if we choose that route later.

MVP should not start here. Build core gameplay first.

### 10. Social / Friends / Logs

Observed purpose:

- Friend duels.
- Community, battle logs, replays, support resources.

SCP equivalent:

- "Personnel Network."
- Friend duels become "Authorized Cross-Tests."
- Battle logs become "After-Action Reports."
- Replays are valuable for async tactics and should be planned early.

## SCP Theme Translation

- Phobies -> SCP anomalies, MTF squads, D-Class, Foundation equipment, GOI agents.
- Heart -> Site Core, Command Bunker, or Reality Anchor.
- Panic Points -> Breach Nodes, Control Rooms, Hume Stabilizers, or Containment Relays.
- Keys -> Containment Resources, Clearance, or Black Budget.
- Cards -> Case Files.
- Hand/roster -> Incident Loadout.
- Summon -> Deploy, release, manifest, or authorize.
- Challenge Mode -> Containment Drills.
- Arena -> Live Breach.
- Async battles -> Open Incidents.
- Friend duels -> Cross-Test Authorization.
- Battle logs -> After-Action Reports.

## Original Twist: Breach Risk

Add a containment-risk layer that makes the SCP version meaningfully different.

Each anomalous unit has Breach Risk.

- Using powerful anomaly abilities raises Breach Risk.
- Foundation support units can reduce Breach Risk.
- High Breach Risk can trigger side effects:
  - Friendly fire.
  - Lost control for one turn.
  - Random movement.
  - New hazard tile.
  - Breach Node flips neutral.
  - Site Core takes pressure damage.
  - Anomaly ignores orders and attacks nearest target.

Design goal:

Players should ask: "Do I weaponize the anomaly now and risk containment failure, or play safer with weaker Foundation assets?"

## Two Multiplayer Modes

### Mode 1: Live Multiplayer

Purpose:

- For players who want one focused session.
- Same rules as async, but with active presence and timed turns.

Required design:

- Real-time matchmaking.
- Short turn timers.
- Reconnect handling.
- Surrender/timeout rules.
- Live status indicators.
- Server-validated moves.
- Same battle engine as async.

MVP approach:

- Implement local hot-seat first.
- Then online private live match.
- Then matchmaking.

### Mode 2: Delayed Multiplayer

Purpose:

- The player can run many matches at once, close the app, and return when opponents have moved.

Required design:

- Match inbox/Incident Queue.
- 10-20 simultaneous active matches per player.
- Turn notifications.
- Long turn timers.
- Server-stored match state.
- Complete action log.
- Deterministic replay of every submitted turn.
- Clear "waiting for opponent" state.
- Expiration/forfeit rules.
- Resume exactly where the player left off.

Core async flow:

1. Player opens Incident Queue.
2. Player taps a "Your Turn" case.
3. Client loads latest state and opponent's submitted turn animation.
4. Player takes actions.
5. Player can undo before submitting.
6. Submit sends action list to server.
7. Server validates actions, advances state, stores replay log.
8. Match returns to Waiting state.
9. Opponent receives notification.

Implementation rule:

Async should not be a separate battle system. It should be the same deterministic turn engine with a different transport, timer, and UX wrapper.

## Core Rule Engine Requirements

The game should be designed around a shared deterministic rules package:

- Input: match state plus submitted player actions.
- Output: next match state plus event log.
- Server must validate every move.
- Client can predict moves for responsiveness but server remains authority.
- Replays come from the event log.
- Live and async both call the same engine.

Entities:

- Match
- Player
- Loadout
- Unit
- Tile
- Hazard
- Objective
- Site Core
- Action
- Event
- Timer
- Reward

Action types:

- Deploy unit.
- Move unit.
- Attack target.
- Use ability.
- Capture node.
- Wait.
- Undo local pending action.
- Submit turn.
- Surrender.

## MVP Scope

Build the smallest version that proves the formula:

- 1v1 local hot-seat.
- One board.
- Two Site Cores.
- Three Breach Nodes.
- One resource economy.
- Eight units.
- Basic movement, attacks, health, death, capture, and core damage.
- One or two special abilities.
- Breach Risk prototype.
- Turn submit and replay log locally.

Do not start with:

- Card packs.
- Ranked ladder.
- Monetization.
- Full account system.
- Live matchmaking.
- 200-unit roster.
- Elaborate animations.

## First SCP Unit Set

Starter roster should prove roles, not fan service alone:

- SCP-173: Fast pressure unit. Strong if enemies lose line of sight or become isolated.
- SCP-096: Passive until triggered, then becomes a pursuit threat.
- SCP-049: Debuff/conversion unit that punishes organic enemies.
- SCP-106: Terrain-ignoring displacement/decay unit.
- SCP-939: Ambush unit with lure/sound mechanics.
- MTF Squad: Reliable ranged human unit.
- Scranton Reality Anchor: Static support unit that suppresses anomalous effects.
- D-Class Decoy: Cheap scout/bait/capture unit.

## First Screen Build Order

1. Site Command Home
2. Mode Select
3. Local Prototype Battle Screen
4. Anomaly Archives
5. Incident Queue mock screen
6. Delayed Multiplayer state flow
7. Live Multiplayer private match flow
8. Containment Drills
9. Rewards/Progression

Why this order:

- The battle screen proves fun.
- The Incident Queue proves the delayed multiplayer identity.
- Collection and progression matter, but they should not hide weak core gameplay.

## Prototype Milestones

### Milestone 1: Paper Rules

- One-page ruleset.
- Starter roster with stats.
- One board layout.
- Breach Node and Site Core damage rules.
- Breach Risk rules.

### Milestone 2: Local Playable Battle

- Select, move, attack, capture, end turn.
- Local event log.
- Basic UI with cards, stats, resources, Site Core health.
- No networking.

### Milestone 3: Async Prototype

- Save match state.
- Create multiple local "incidents."
- Resume a case from the Incident Queue.
- Submit turn to local storage or mock server.
- Replay opponent turn from event log.

### Milestone 4: Online Foundation

- Backend match state.
- Server validation.
- Account identity.
- Private async match.
- Private live match.

### Milestone 5: SCP Identity Pass

- Breach Risk polish.
- Better unit abilities.
- Facility hazards.
- Audio/visual style.
- After-Action Reports.

## Design Guardrails

- Do not copy Phobies art, names, UI layout, maps, animations, sounds, exact unit stats, exact cards, or exact economy values.
- Keep only broad genre learnings: tactical board control, collectible units, async/live mode split, compact turns, and readable abilities.
- Verify SCP licensing and attribution before public release.
- Keep SCP-derived lore in credits from the start.
- Use original SCP interpretations for mechanics and art.
- Prioritize gameplay readability over horror decoration.

## Immediate Next Step

Write the one-page paper ruleset:

- Board size.
- Turn sequence.
- Resource income.
- Site Core health.
- Breach Node capture and damage rules.
- Eight-unit starter stat table.
- Breach Risk rules.

After that, build the local battle prototype and an Incident Queue mock. Those two pieces will tell us whether the game has both tactical bite and the async "come back later" habit loop.
