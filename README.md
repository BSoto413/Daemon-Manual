# Daemon Manual V0.77

Player reference and character builder for the Daemon Cyberpunk 5e campaign. Everything lives in `index.html` (no build step), so it can go straight onto GitHub Pages.

## What's in it
- Rules page (`#rules`) with a chapter sidebar and search. It's the official rules reference, there's no separate document. The Every Perk tables are built from the same `PERKS` data as the trees, so editing a perk updates both
- Chapters are plain HTML sections with ids starting `r-` (like `#r-reactions`), so you can link straight to one in Discord
- Your Mercs, a roster of saved characters, plus the party database tools
- Onboarding in five steps (handle, background with 2 of 3 skills, role, 27-point buy, review). Role gives two skill proficiencies (`ROLES` in the script) and locks once picked. Older mercs without a role get one pick on the sheet
- Each merc has two tabs
  - Perks and skills. Level, perk points, stat increases, the six perk trees and the skill list
  - Character sheet. Handle, origin, eddies, HP and NET HP trackers, RAM tracker, primary and secondary weapon slots, inventory, cyberware slots and notes

## Rules the builder follows
- Point buy 27 points, stats 8 to 15
- Level 1 to 20. One perk point per level up (0 at level 1, 19 at level 20)
- Two stat increases at levels 4, 6, 8, 12, 14, 16 and 19, max 20 per stat
- Max RAM is 4 + INT mod + the RAM bonus of every installed cyberware
- Reactions cost 2 RAM (the Reaction button)
- HP. Level 1 is 10 + 10 + BOD mod and is set automatically on a new merc. Every level after adds 10 + 1d10 + BOD mod. After a level up the sheet asks for the d10 roll (or rolls it). `hpLv` tracks which levels have had HP added. NET HP uses the same max
- Perk trees are shaped like a fork or a "W". The middle branch opens from either Rookie perk and ends at Phenom. Each Legend opens only from its own branch's Phenom

## Settings
- The SETTINGS button (bottom right, next to SFX and FX) opens the settings panel. Saved per device in `daemon-theme`
- Four animated backgrounds. Circuit (the original), Nomad (sunset desert with drifting dunes, blowing dust and drifter headlights on the far ridge), Corpo (glass shards on an angular grid with light sweeps and data blips) and Streetkid (Night City skyline in the rain with flickering neon, spotlights and flying cars). Each has its own four colors, labeled for that scene, plus the six color presets. They live in `STYLES` and `SCENES` in the script. FX off freezes them. Merc Bar is a smoky dive bar with backlit bottle shelves, a ceiling fan and flickering neon

- Settings has four tabs. Look (background, colors, background brightness). Comfort (text size, compact sheet, color-blind friendly bars, reduce flashing, battery saver). Sound (volume, plus toggles for UI clicks, game sounds and big moments). Controls (keyboard shortcuts). Stored in `daemon-theme` and `daemon-prefs`, and synced through the Google account when signed in
- Themes. A fifth background, The Net (data rain, a perspective grid, an ICE wall and floating nodes). Time of day (scene default, follow the clock, dawn, day, dusk, night) and weather (scene default, clear, rain, fog, sandstorm) work on every background. Nomad gets a moon at night and a rare Badlands sandstorm that rolls through every several minutes
- Match my origin switches to the merc's Nomad, Corpo or Streetkid background when their sheet is open. React to my merc drains the color and slows everything at low HP, goes red for cyberpsychosis, green for hacks and ripples with heat when overheated
- Jack in on the NET HP track swaps to The Net until you jack out
- The DM's Party mood panel pushes a background, time and weather to everyone in the session (stored as `mood` on the session doc). Players can turn off Let the DM set the mood
- Unlockable color presets in `UNLOCKS`. Iconic Gold (any Legend perk), Veteran (level 10), Black ICE (INT Phenom perk), Cyberpsycho (any merc snaps) and Chromed Out (6 pieces of chrome). Once unlocked they stay unlocked
- Site accent recolors the cyan text, panel edges and buttons through `--cyan` and `--crgb`
- Keyboard shortcuts. 1 to 4 jump to Rules, Your Mercs, Live Session and Codex. P and C switch sheet tabs. D and H damage or heal using the amount box. R spends a Reaction. S opens settings. ? lists them all

## Merc tools
- Undo (button on the sheet or Ctrl Z) steps back through your last 30 changes. Anything the DM sends clears the undo history so players can't undo damage
- Eddies ledger on the Character sheet logs every payment in and out with a note and running balance. Got paid and Spent buttons add entries by hand
- Achievements tab with 25 achievements, progress bars and lifetime stats. They unlock on their own and show up in the activity log. Definitions live in `ACH`
- XP bar shows on the sheet once a merc has XP (5e table in `XP_TABLE`)
- Merc ID card makes a 1200x675 PNG styled to the merc's origin, with download and copy
- Print or PDF prints a clean black and white one page sheet

## DM tools
- The dashboard has four tabs. Party (party roster, encounter, progress, activity log), NPCs (master list, Black ICE, NPC generator), Items (library and generators) and Session (handouts, mood, notes, recap, backups)
- Crew tab. A compact roster of every merc shows HP and NET bars, AC, RAM, COOL and status tags. An alert strip above it flags anyone down, hacked, overheated, cyberpsycho or jack-out locked, and tapping an alert opens that merc
- Tap a merc to open their controls, split into Vitals, Give, Chrome and Sheet tabs. On a tablet or laptop held sideways (900 px and wider) the roster sits on the left and the controls stay pinned on the right. On a phone the controls open right under the merc you tapped
- Party hit. Tick the boxes beside several mercs, enter an amount, then Damage, NET dmg, Net to body or Heal hits them all at once, like a grenade. Net to body is IRL HP damage from Black ICE or a Daemon, and it's halved automatically (rounded down) for anyone with Insulated Wires. End round for everyone shows while any timed status effect is running
- Players on a screen 1000 px or wider see Combat and Gear side by side on their sheet
- NPCs only reach the players' Codex once the DM hits Add to codex or Show ID card
- Party progress. Milestone levels up the whole party. Award XP to everyone or one player
- Handouts. Upload an image (compressed under 1 MB), then Show to everyone pops it up on every player's screen. Players can reopen any handout from the Live page
- Session recap turns a day's activity log into a summary to paste in Discord

## App and search
- Search everything with the Search link, / or Ctrl K. Covers rules, perks, skills, Black ICE, mercs, gear, notes, the Codex and achievements
- Installable app. `manifest.json` and `sw.js` sit next to `index.html`. Pages load network first so pushes show up right away, and everything is cached for offline. Icons go in an `icons` folder as `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` and `apple-touch-icon.png`. Bump `V` in `sw.js` to force every device to drop its old cache

## Inventory, chrome and vitals

- The backpack is a grid. Always 6 wide, with 4 rows plus the STR mod. Items have a size (`w`, `h`) and a spot (`gx`, `gy`). `gx: -1` means the floor, which makes the merc Encumbered.
- Equipped weapons, worn armor (`eq.armor`), installed chrome and vehicles don't use bag space.
- Cyberware installs onto a body map. Shards are their own item type and go in the two Shard Slots. Anyone can slot or pull a shard, and it never counts against the cyberware threshold.
- AC is 10 + REF mod + TEC mod + chrome AC (`cyber[].ac`) + temporary AC (`acTemp`).
- Death saves live in `ds: {p, f}` and `dead`. Three passes brings a merc back with 1 HP. Three fails sets `dead` and plays the afterlife screen. Healing above 0 HP resets both.
- Status effects live in `status: [{id, r, v}]`. `r` is rounds left (null means until removed) and `v` is the Exhaustion level. The DM applies them from the party card and ends rounds for everyone.

## Vehicles
- Vehicles have a Kind. Car, Bike, Water or Air (AV). It's guessed from the name and can be changed in the item editor
- The garage on the Gear tab shows what the merc drives well. No Vehicle proficiency means they pick Car or Bike. Proficiency covers Car, Bike and Water. Double proficiency adds Air
- Each vehicle is tagged Drives well (add proficiency) or Not their strength (roll without proficiency)
- The Immune chrome slot is gone. Chrome that was installed there goes back to the backpack

## Net dives
- Jacking in is saved on the merc and synced. The DM's roster and the party cards show IN THE NET, and moving around the site no longer jacks you out
- Jacking in reminds you to stay within 15 ft of the access point. Jacking out asks Safe (an ACTION and 3 RAM) or Unsafe (free, but anything not de-rezzed gets a free hit)
- A Kraken lock only blocks a Safe Jack-Out. The player can still take an Unsafe one
- Flatlining in The Net (0 NET HP) jacks the runner out automatically
- The DM's Unsafe jack-out button is for a runner who's moved past 15 ft. It jacks them out on their device and logs it as unsafe
- A runner's Net panel lists anyone else diving, in their signature color
- The Rules page has a Diving during combat section

## Cyberware deck (DM)
- The Items tab has a Cyberware deck. Add cards with + Add card (name, slot, tier, CW load, RAM bonus, effect, copies, hot-swap) or fill the Cyberware tab of the preload sheet. Tap a card to edit or delete it
- Hand out. +1 draw lets a player pull a random card. Give card hands over a specific one. Both are also on each merc's Give tab
- The player sees a face-down deck on their Crew tab, taps Draw a card, and the card flips. Add to inventory puts it in their backpack as cyberware (a RipperDoc still installs it). Put it back returns it to the deck
- Every card shows art for its slot category (eye for Ocular, heart for Circulatory and so on). Deck cyberware in the backpack uses the same art
- Drawn cards leave the deck for good. The Handed out list has Back in deck to send a copy out again. Players never see how many cards are left
- The deck is saved on the DM's device. The DM's device has to be in the session for a draw to go through, otherwise the draw waits

## Encounters (DM)
- Grunts are added with a threat preset (Gonk, Ganger, Corpo Security, Elite, Boss). Each grunt gets its own HP. Presets has a button to edit, add or reset them, saved on the DM's device
- Each enemy has an amount box with Dmg and Heal (Enter also deals damage)
- The ✎ button on any enemy edits its AC, to hit, damage, attacks and HP for this encounter. NPCs in the NPC list have the same fields, or fill them from a preset. NPCs made before stats existed show up in the threat meter as "Not counted yet" until they get AC and HP. The ✎ preset fills the encounter entry and the NPC record together, and an NPC's own HP is used when the entry has none
- Difficulty meter. Weighs the party's live HP, AC and equipped weapons against the enemies and rates the fight Easy, Medium, Hard or Deadly, with a suggestion to go up or down. Black ICE gets its own Net rating against the party's netrunners. Only the DM sees it, and cover and terrain aren't counted
- Saved encounters. Name and save the current encounter, then load it later (it's added to whatever is already there)
- Short rest and Long rest buttons in the Party hit box. Tap twice to confirm
  - Short rest. RAM full, heal half max HP, timed effects end
  - Long rest. HP, NET HP and RAM full, timed effects end, death saves reset. Fried processors stay
- Bring back. A merc who is Lost to cyberpsychosis or Dead shows a Bring back button at the top of their controls (tap twice). Lost mercs come back playable with their chrome, and only get lost again if their chrome load goes up. Dead mercs come back at 1 HP with death saves reset
- Undo. Most DM changes to a merc can be undone with the Undo button in the Party hit box (the last 15)

## Ammo
- The vitals bar shows ammo for the equipped primary gun with a ↻ reload button

## Activity log
- Shows the latest 40 entries, with a Show more button for older ones

## Flair
- Signature color. Each merc picks one on the Profile tab. It shows on the roster, party cards, the DM's roster and the activity log
- Low HP vision. Under a quarter HP (or Net HP) the screen edges pulse red and the vitals bar flickers. While down the screen goes nearly black and white with a heartbeat glow. Table mode keeps the red edge but stops the motion
- Jacked in. The sheet gets scanlines, terminal headings and a NET LINK tag. Net HP moves to the front of the vitals bar and the Net panel moves to the top of Combat
- Level up shows a firmware update card with what the new level gives. Tap to close. It's skipped when effects are off

## Saving
- Mercs save automatically in the browser
- Copy save code gives a `DMN1.` code to paste into Import on another device or in Discord
- Copy for DM gives one merc as readable JSON
- Party database (on the roster) copies or downloads every merc on the device as one JSON file
- Deleted mercs go to Recently deleted on the roster for 30 days, with Restore and Delete forever
- Cloud saves (optional). Sign in with Google from the roster or the Live page. It links the browser's anonymous Firebase ID to the Google account, so nothing already saved is lost. After that every merc (notes included), portrait, hosted session and joined session lives under `users/{uid}` and follows you to any device you sign in on. Newest change wins per merc
- Turn it on in Firebase under Authentication > Sign-in method > Google. Your site's domain has to be on the Authorized domains list

## Database format (for the DM)
```json
{
  "format": "daemon-db",
  "version": 2,
  "mercs": [
    {
      "id": "keep this the same so import updates the right merc",
      "name": "Vex",
      "background": "Nomad",
      "role": "Netrunner",
      "level": 3,
      "base": {"STR": 10, "REF": 15, "BOD": 14, "INT": 12, "TEC": 12, "COO": 9},
      "asi": ["REF", "REF"],
      "unlocked": ["REF.A.r"],
      "hpMax": 24, "hp": 15, "netHp": 24, "ram": 3, "eddies": 1500,
      "eq": {"primary": "<item id>", "secondary": null},
      "inv": [{"id": "...", "name": "Unity", "type": "Weapon", "qty": 1, "stats": "2d6 pistol, Power"}],
      "cyber": [{"id": "...", "slot": "nervous", "name": "Kerenzikov", "ram": 2, "effect": "slow time on dodge"}],
      "notes": "Owes Padre 500",
      "derived": {"...": "read only summary, ignored on import"}
    }
  ]
}
```
- Item types are Weapon, Armor, Consumable, Ammo, Gear and Cyberware. New items can leave out `id` and one will be made
- Cyberware slots are `os`, `cortex`, `ocular`, `circ`, `immune`, `nervous`, `integ`, `skeleton`, `hands`, `arms`, `legs`
- Importing a database replaces any merc with a matching `id` and adds the rest
- `hp`, `netHp` or `ram` set to `null` means full

## Live sessions (Firebase)
- Project `daemonmanual`, Firestore plus Anonymous sign-in. Config is in `FIREBASE_CONFIG` in the script
- Security rules are in `firestore.rules`. Paste them into Firestore > Rules and hit Publish
- Live sessions only work from a web address (GitHub Pages, or a local server like `py -m http.server 8000` then http://localhost:8000). Opening the file directly still works for everything else
- DM hosts and gets a 6 character code. Players join with the code and pick a merc
- Players own their merc. Their sheet syncs to the DM about half a second after any change
- The DM never edits a merc directly. Items, eddies, damage, healing and RAM restores go into the player's inbox and the player's page applies them, so nothing gets overwritten
- Sessions work like a campaign. A live game stays open week to week until the DM hits Delete live game. Each night of play is numbered (`play` and `plays` on the session doc, and every log entry carries its `play` number). Close dashboard saves the current one. Reopening asks whether to continue that session or start the next, and the activity log and recap can be filtered by session
- Disconnect keeps a player's merc in the party (shown offline). Next week they hit Rejoin. Leave party removes them
- Anything the DM sends while a player is offline lands on their sheet when they reconnect
- New device? Enter the code and hit Restore to pull your merc (and portrait) from the session. The DM's dashboard drops the old copy on its own
- Activity log. Every change to a merc in a session (HP, NET HP, RAM, eddies, items, gear, perks, levels, stats, cyberware, hacks, Cool, notes) is written to `sessions/{code}/log`, newest first, grouped by day. Changes from the DM or another player are tagged. Edits made between sessions are logged when the player reconnects. The DM can filter by merc or clear it
- Party backups. The DM's page keeps a copy of every merc that plays in `dms/{uid}/party`. Send back (or Restore merc on the party card) puts a deleted merc back on the player's roster. Copy save code works for players who left the party
- Generators on the DM dashboard. NPC (random name, origin, gender and age group, each one lockable so a reroll leaves it alone, add straight to your NPCs), Weapon and Item (pick a tier and class or type, or leave them on Any). Save drops the result in the library and can hand it to a player. The tables live in `GEN` and `EFFECTS` in the script, swap them for the GM's tables when they're ready
- Item tiers. Every item is Tier 1 to 4 (`tier` 0 to 3 in the data). Tier names, buffs and effects are placeholders in `ITEM_TIERS` and show on the Rules page under Item Tiers. Fabricator upgrades raise an item one tier
- Quickhacks. The list lives in `QUICKHACKS` and fills the Quickhacks chapter. The Character sheet has a Quickhacks panel where tapping one spends its RAM (Automation takes 1 off), greys out what you can't afford and logs it for the party. The RAM Cooldown round button brings all RAM back
- Black ICE. Stats live in `BLACK_ICE` and fill the table in the Netrunning chapter. The DM's NPCs tab has an Encounter panel (kept on the DM's device under `daemon-enc`, never in the NPC list) for Black ICE, NPCs and grunts with HP counters. Send combat alert writes `combat` {at, list} to the session doc, which pops a COMBAT INCOMING overlay on players' screens and keeps an In combat bar on their sheet until End combat clears it. NPCs the party hasn't met go out as Unknown. Sent or revealed Black ICE ids go in the session's `ice` array and fill the Codex's Black ICE tab. Program art lives in `ICE_ART`. The party card has Force jack-out (Ogre) and Lock jack-out (Kraken), which go through the inbox as `jackout` and `jacklock` and show on the player's sheet
- COOL Tokens. The DM hands them out from the party card, no cap. Use on the sheet opens a picker (my roll, each party member, each Black ICE or NPC in the session, or another enemy) and adds your COO mod to that d20 roll. In a session it lands in the activity log
- Session notes for the DM, private, saved per session in `dms/{uid}/notes/{code}`
- Players see a live party view with everyone's portrait, HP, NET HP, RAM, eddies, weapons and items
- Portraits are cropped to 256x256 JPEGs and stored in Firestore (no Firebase Storage needed, so it stays on the free plan)
- Only a merc with the TEC Legend perk RipperDoc (`TEC.B.l`) can install or remove cyberware, in themselves or (in a live session) in other players. The DM can too. The rules enforce this server-side
- Players can hand items and send eddies to each other in a live session. Everything moves through the target's inbox
- Hot-swap parts (house rule draft). A RipperDoc spends 500 €$ to make a Cyberware item hot-swappable (`hot: true`). Anyone can swap a hot part in or out of themselves for 2 RAM, but it only gives half its RAM bonus. Tweak `HOTSWAP_COST` and `HOTSWAP_RAM` in the script
- Fabrication (draft prices). Only a merc with the TEC Phenom perk Fabricator (`TEC.B.ph`) gets the Fabrication bench on the character sheet. Create 300 €$, Upgrade 200 €$ per Mk level (Mk II to Mk IV, item `tier` 1 to 3), Fortify 150 €$ (item `fort`). Tweak `FAB_COST` in the script
- Cyberpsychosis status (`psycho` on the merc). Set from the sheet (Lose it / Pull back) or by the DM from the dashboard. Turning it on glitches the whole page, then leaves a lingering vignette until it's cleared
- Hitting 0 HP or 0 NET HP plays the FLATLINED screen
- DM hacks (draft list in `HACKS`). System Lockout, Weapon Glitch, Optics Reboot, Cyberware Malfunction and Short Circuit. They stack on the merc (`hacks`), lock the matching sheet features, mark disadvantage and glitch the page until the DM clears them
- Overheated. When a merc's RAM hits 0 they're OVERHEATED (stunned) and the sheet locks every action until RAM comes back. The INT perk Insulated Wires (`INT.A.p`) makes them immune. It's worked out from RAM, nothing extra is stored
- The DM can damage or heal NET HP and drain or add RAM, not just restore it
- Cyberware threshold. Each cyberware item has a cost (`cw`), set in the DM library or by the Fabricator. Installed costs plus manual tallies (`cwAdj`) fill the tally. Threshold (`cwT`, default 10) and max (`cwMax`, default 15) are set by the DM. Each point past the threshold is +2 to the Cyberpsychosis DC, and nothing can be installed past the max
- Cool bonuses (`cool`). The DM awards them like inspiration, the player spends them from the sheet header
- NPCs. The DM keeps private NPCs (`dms/{uid}/npcs`, HP, advantage, notes, portrait). Show ID card publishes a public card to `sessions/{code}/npcs` (name, origin, portrait, critical, down) and pops it up for everyone via `spotlight` on the session doc. Under 30% HP the card shows CRITICAL, at 0 FLATLINED. Players never see HP
- Codex (`#codex`). Tabs for NPCs, Black ICE, Weapons, Vehicles, Items and Cyberware, built from NPCs the crew has met and the DM's library (anything not set to Hidden). It's cached in the browser so it works between sessions and offline
- The DM's item library lives under that browser's DM account and carries between sessions. Copy library and Import library move it to another browser
- Firestore layout
  - `sessions/{code}` holds dmUid, name, created
  - `sessions/{code}/players/{uid}` holds name, mercId, merc, updatedAt, seen (heartbeat every minute)
  - `sessions/{code}/players/{uid}/inbox/{op}` holds kind (item, eddies, hp, net, ram, ramDelta, cwDelta, cwSet, install, uninstall, psycho, hack, unhack, cool), amount, item, itemId, slot, cyberId, from, fromName, at
  - `sessions/{code}/portraits/{uid}` holds img (data URL) and mercId
  - `dms/{uid}/library/{item}` holds name, type, qty, stats

## Updating perks
Edit the `PERKS` object in the script. Any slot left out shows as Classified.
Slots are `A.r`, `B.r`, `A.p`, `S.p`, `B.p`, `A.ph`, `S.ph`, `B.ph`, `A.l`, `B.l`
(A and B are the outer branches, S is the middle). Branch names are in `STATS`, connections in `SLOTS`.
Cyberware slot names and counts are in `CYBER_SLOTS`.
- Random roller tables. The DM's Items tab has Download tables (`templates/daemon-random-tables.xlsx`, the defaults) and Upload tables. Each filled tab replaces that list (Items and Tier effects per type, Odds per roll). Saved on the DM's device under `daemon-tables`, applied over `GEN`, `EFFECTS`, `HANDLES` and `TIER_WEIGHT` from a copy of the defaults (`GEN_DEF`). Custom handles go to the session doc as `handles` so players' Random button uses them
- Player layout. Your Mercs (`#mercs` roster, `#sheet` sheet) and Live Session (`#live`) are separate pages. The sheet has tabs Combat, Gear, Chrome, Perks and skills, Party and Profile (`sheetTab`). Combat, Gear, Chrome and Profile are views of `#vCS`, chosen by `data-sub` on each section. While a player is in a session, `placeLive()` moves `#liveBody` into the Crew tab (`#vParty`), and the Live Session page shows a pointer to it. `#vitalsBar` is the sticky HP, Net HP, RAM and AC strip. `‹ All mercs` and the browser back button go between sheet and roster
- Table mode (`PREFS.table`, Settings > Comfort) hides the canvas, glitch layers and big flash text and puts solid backing behind panels. Tapping HP or Net HP in the vitals bar opens the quick HP pad (`#vpad`, `hitVital`). While connected to a live session the site holds a screen wake lock (`syncWake`, `PREFS.awake`)
- Phone layout. Settings opens from the ⚙ link in the top menu (`#navSet`), with quick Sound, Motion and Table mode buttons; the old floating dock is hidden. Notifications show at the top. The sheet header keeps name, level, COOL Tokens and Undo, plus a yellow note when perk points or stat increases are waiting. The level-up tiles live at the top of Perks and skills (`#lvlTiles`), and Merc ID card and Print are in Profile (`#profTools`)

## Dismemberment (Blender)
- The REF perk Blender. CRITing a foe below 50 HP takes a limb. Roll 1d6 (Head, L. Arm, R. Arm, L. Leg, R. Leg, Gut), reroll a limb that's already gone. Lost limbs are gone for good. The table is in Rules under Status Effects
- Players with Blender get a Roll limb button under Equipped on the Combat tab
- The DM's ✂ button on an enemy rolls 1d6 (skipping lost limbs) or sets a limb by hand. Tapping a lit limb undoes it. Head drops HP to 0. Tags show on the enemy row. For NPCs from the NPC list the limbs save to the NPC record and show on its card, so they carry into later encounters
- I'm Special (BOD) halves the Overflow penalty, so each point adds +1 to the Cyberpsychosis DC instead of +2

## Accessibility and live sync pass
- Deleting a live game takes it off everyone's lists. The DM's Your sessions, players' Rejoin, and the Google cloud copy all drop it (deleted codes are remembered in `daemon-gone` so a cloud merge can't bring them back). Lists are also checked once per visit and any game that no longer exists is removed
- While a player has a dropdown open on their sheet, DM updates wait and apply as soon as it closes, so the picker doesn't slam shut or reset. Unsaved text in sheet fields (new item name, amounts) survives redraws
- Smallest text raised to at least 10px (item names in the backpack grid 10.5px). Locked perk glyphs, tier labels and locked achievements are brighter. Form fields all have labels for screen readers. Bigger tap areas for the top nav, back button and DM focus tabs on touch screens

## Black ICE art
- All 9 Black ICE use the DM's art from `art/ice/<id>.png` (listed in `ICE_IMG`). Lines recolored to the site's ICE red with a soft glow. If a file fails to load the old drawing shows instead
- Combat alerts with more than 6 enemies switch to three smaller cards per row so they fit on a phone

## DM notes, Nov 14
- Max RAM is 4 + the RAM skill (INT mod, plus proficiency if proficient in RAM, double with double proficiency), plus cyberware, doubled by Extra Slot
- Equipped guns have Full ROF and Single shot buttons, on the Combat tab and in the quick ammo bar at the top of the sheet
- Combat alerts center the enemy cards, so one enemy sits in the middle
- Party cards show each teammate's primary and secondary weapon with its picture, weapon type, tier and ROF

## The Crew board
- New Crew tab for the DM and a Crew section on every player sheet in a live game
- Street Cred is one number for the whole crew, set by the DM. It gates the shop by tier. Tier 1 is always open, tier 2 at 10, tier 3 at 25, tier 4 at 50 (draft numbers in `CRED_TIER` until the DM settles them)
- Gig board. The DM posts a gig with a title, a fixer, a pay and notes, then marks it Offered, Taken or Done. Done puts the pay straight into the crew stash
- Crew stash. Shared eddies and shared gear. Anyone in the crew can put in or take out. The eddie pool can't go below zero. Every move is written to the activity log
- Shop. The DM names it, stocks it from the item library or by hand, sets prices and opens or closes it. Players see it only while it's open, and only buy what their Street Cred allows. Stock is unlimited for now
- Needs the new `firestore.rules` published in the Firebase console, or the board stays empty

## Ripperdoc visits
- A ripperdoc no longer installs chrome straight onto someone. They pick the item and slot on the patient's party card, set a fee and send a quote
- The patient sees the quote on their Chrome tab with their humanity threshold before and after, the new Cyberpsychosis DC and the fee. Accept installs it and pays the ripper. Decline drops it. Removals work the same way
- New chrome a ripper makes on the fly becomes a draft (name, tier, slot, stats, who it's for). The DM approves or rejects it on the Crew tab. Approved chrome lands in the patient's bag, ready for a quote
- Offline, rippers keep the old free-form install on their own sheet

## Table helpers
- Your rolls card on the Combat tab lists every modifier the player needs at the table. Attack and damage for each equipped weapon, unarmed, initiative, the six saves and proficient skills. Nothing is rolled for them
- Tap any condition chip or limb tag to see its rule
- The DM's session recap has a Show to the party button. Players get a Previously in Night City popup once
- Keep screen awake and text size were already in Settings
- For now every up and down sound (steppers, +/− buttons, point buy) plays the select sound. Remove the first line of `sfx()` to bring them back

## Role perk, stash grid, COOL stacking
- New opener at the top of the rules, in the DM's words
- Role perk. Every merc gets one free perk at level 1 from one of their role's key stat trees (Soldier REF or STR, Technician TEC or INT, Bruiser STR or BOD, Netrunner INT, Shinobi REF). Normal stat requirements apply. Picked on the last builder step or later on the Perks tab. Existing mercs get it too. Roles stay locked
- Crew stash is a 10 × 8 spatial grid. Items land in the first spot that fits. Drag items to move them, or tap one to Take, Rotate or move it with a tap on an empty space. The DM can Remove items and Auto sort. A full stash refuses new items
- COOL Tokens stack. Several can go on one roll, each adding the spender's COOL mod
- The player sheet's Party tab is now called Crew
- Only Netrunners and mercs with the INT perk Jack In get the Jack in button and the Net panel. Everyone keeps their NET HP track

## Combat tab and ammo
- Combat and Gear are separate on every screen size. Combat has vitals, equipped gear, quick slots, then Your rolls and Quickhacks folded down (tap to open, remembered per device). Gear has the backpack, inventory, fabricator and ledger
- Quick slots. Two slots, each holds one stack of a Consumable the player picks. Slotted stacks ride on the belt, out of the backpack. Every other consumable shows as a small tile with Use, so nothing is locked out. Use takes one off and shows its stats. No action cost is enforced. Teammates see quick slots on the party card
- Standard ammo is assumed and never runs out. Pistol ammo for Light Pistol, Heavy Pistol and SMG. Heavy for Hand Cannon, Assault Rifle and LMG. Sniper for Sniper Rifle. Shotgun for Shotgun
- Special rounds are Ammo items read by name (Armor Piercing, Incendiary, EMP, Tracking, Tranquilizer, Toxin, plus Pistol, Heavy, Sniper or Shotgun). No ammo type in the name means they fit any gun. The effect goes in the item's stats
- Explosive ammo for Grenade and Rocket Launchers is finite, like special rounds. Any Ammo item named Explosive, Grenade or Rocket. Reload tops the launcher up from the bag, and new launchers arrive empty. Special rounds only go in tier 2+ guns or a fortified tier 1, never explosive weapons
- Reload asks standard or special when special rounds fit. The whole clip goes special. Reloading standard early returns the special rounds left in the clip to the bag. Launchers reload like before

## Stacking, shop stock, weapon types
- Only Consumables and Ammo stack. Consumables cap at a Max stack the DM sets per library item (default 5). Past the cap a new stack starts in its own backpack space. Ammo has no cap unless the DM sets one. Weapons, armor, cyberware, shards, gear and vehicles are always one per item, so buying two guns gives two guns. Old saves with stacked weapons or gear split on load
- The shop has finite stock. The DM sets how many when stocking and can edit the Left number any time (blank means unlimited, for shop items stocked before this). Players see how many are left, and Sold out when it hits 0. Buying takes one from stock in a transaction, so two players can't buy the last one
- Weapon type picker on the player's Add an item form, the DM's library form, the ripperdoc chrome forms (install, draft and inline edit) and the DM's draft approval. Picking a type sets the picture, damage, clip and reload. A cyberweapon like Mantis Blades shows the weapon picture in the bag and its damage when installed. A weapon just named "gun" with no type now looks like a pistol
- The preload spreadsheet has a new Items tab (Name, Type, Stats, Tier, Max stack, Width, Height, Hidden) and a Weapon type column on the Cyberware tab
- Needs the new `firestore.rules` published, or players can't buy from a stocked shop

## DM notes, Nov 16
- Saves come from your role. Netrunner INT and COO, Bruiser BOD and STR, Soldier STR and REF, Technician TEC and INT, Shinobi REF and COO. No role yet falls back to STR and BOD. Shown on the role cards, the roles table and Your rolls
- Weapon ranges (normal/disadvantage, past it is a miss). Light Pistol, Heavy Pistol and SMG 80/100. Hand Cannon, LMG, Assault Rifle and Grenade Launcher 100/400. Shotgun 60/80. Sniper Rifle 200/600. Rocket Launcher fixed 200 ft. Melee weapons say Melee. Shown on weapon cards, Your rolls, party cards and the rules table
- Quickhacks use the DM's RAM costs and effects and unlock by level (Ping, Distract, Hijack and Short Circuit at 1, Cripple 3, Malfunction and Contagion 5, Overheat 7, Sonic and Memory Wipe 9, Burnout and Collapse 11, Detonate 13). Edit `QUICKHACKS` to change RAM or levels
- Hack DC is 10 + Hacking. Shown on the Quickhacks panel and Your rolls
- CODE skill write-up in the Skills rules, and tapping Code on the sheet shows it (`SKILL_INFO`)
- Locked quickhacks have a pink LV badge, a dashed striped card and "Unlocks at level X". A banner above the list names the next unlock. Leveling up lists new quickhacks on the level-up card and toast, and they get a green NEW tag at that level

## DM notes, Nov 17
- Safely jacking out undetected saves your progress in that network. Every Unsafe Jack-Out undoes any progress. In the rules and on the Jack out buttons
- Skunk Black ICE is −2 to the Netrunner's SLIDE checks, stacking with each hit
- Petrified is gone from the effects list. Anyone who had it loses it on load

## Mobile pass, Nov 17
- Swept every screen at 360, 390 and 430 wide (roster, builder, every sheet tab, modals, rules, codex, live join and host, every DM tab, player Crew tab). No JS errors and no sideways scrolling
- Fixed the point-buy rows overflowing on phones, chrome chip names getting cut off, the Perks tab RAM tile using an old formula (now Max RAM), a broken font rule on the vitals bar labels, and the DM shop rows crowding
- Bigger tap targets for the vitals fire buttons, status chip ✕, "What these do" toggles, rules contents links and NPC lock buttons. Small buttons are 11px text now

## DM notes, Nov 17 (afternoon)
- Domain perk costs 10 RAM and an ACTION, pulls in everyone within a 30 ft radius, and covers how the Domain looks, how people are arranged, its locked 60 ft box, and your personal ICE acting at the top of your turn
- NPC presets carry weapons. Gonk Light Pistol and Knife or Club. Gangster (was Ganger) SMG or Shotgun and Sword or Light Hammer. Corpo Security Assault Rifle or Shotgun and Club. Elite LMG or Sniper Rifle and Sword or Heavy Hammer. Boss Hand Cannon and Sword. Damage is the main gun's tier 1 dice. A DM's saved presets keep any numbers they changed and pick up the weapons
- Death saves. Three passes bring you back at 1 no matter what dropped you, unless the DM says otherwise
- Concussed now makes you Incapacitated

## Motion (Anime.js)
- `vendor/anime.umd.min.js` is Anime.js 4.5 (MIT, animejs.com), kept in the repo so it works offline. The service worker precaches it (cache bumped to daemon-v3)
- Sheet tabs slide their panels in on a stagger and the line art draws itself on (`createDrawable`). Bag tiles, roster cards, codex cards and opened folds pop in (`stagger`)
- Headings decode with `scrambleText` (page title, rules section headings as they scroll in, the level-up patch number, contact names on the combat alert)
- HP, RAM, AC and ammo numbers roll to their new value and get a spring nudge (`createSpring`)
- All of it is off when Motion effects is off in Settings, in Calm or Battery saver, or when the device asks for reduced motion. If the file fails to load the site works the same, just without the motion
- Boot screen. A short DAEMON OS boot once per visit (per browser tab session). The logo draws on and the status lines decode. Tap or press any key to skip
- Hits you can feel. HP and Net HP changes float a red −N or green +N under the bar. Damage flashes the screen edge red, and a big hit (a quarter of max HP or 5+) also shakes the page. Heals pulse green
- Perk unlock. A spark runs down the line from the parent perk (`createMotionPath`), the line redraws, and the new node rings out
- Combat entrance. When the DM sends combat, players get a red flash and a jolt, the title punches in, and the contact cards slam in on a spring
- Ambient. Buttons glitch when pressed, a scan line sweeps the screen on sheet tab switches, and Black ICE art flickers every few seconds
- Tests set `sessionStorage['daemon-booted']` so the boot screen doesn't block them

## DM notes, Nov 17 (quickhacks)
- New quickhacks. Screech (4 RAM, level 3), Cupid's Bow (5 RAM, level 5) and EMP (6 RAM, level 7)
- Hijack has an 80 ft range
- Fried processors also cap any single RAM spend at 3. Quickhacks over 3 RAM show "FRIED · 3 MAX" and can't be used (`friedCap`)

## Motion fixes, Nov 17
- Perk nodes no longer jump off their line when installed. Nodes are positioned with a CSS transform, so the bounce now goes on the hexagon inside, and the ring is centered from the hexagon itself. Effects skip any element that has its own transform (`txFree`)
- Battery saver no longer turns the animations off (they're short and cheap). Reduce flashing and Table mode keep the gentle ones and turn off only the screen shake, red flashes, ICE flicker, button glitch and scan line
- Tapping FX on is now remembered over the phone's reduced-motion setting. Settings, Comfort shows whether animations are on, and why not if they're off, with a Turn animations on button
- Perk tree on phones. Tier names run sideways in a thin column so the tree gets the width. Node width and hexagon size follow the space between columns (`--colw`, `--hexw` set in `layout()`), so names wrap instead of overlapping, even at 140% text size

## Holo cyberware cards
- When a player pulls or is given a cyberware card, it shows up face down and flips over to reveal a live holographic foil. Tilt it with the mouse or a finger, and tap it to flip it again.
- Each tier has its own foil. T1 glitter, T2 cracked ice shards, T3 cosmic rings, T4 gold.
- The foil sits on top of the real card so text stays sharp. It is strongest over the art window and very light over the text.
- Small cards in the DM's deck grid get a light rainbow sweep instead (browsers can only run a few of the 3D effects at once).
- Calm mode, Table mode and FX off all turn it off. Devices without WebGL2 still get the tilt and flip with the light sweep.
- Foil shader adapted from the React Bits HoloCard component, ported to plain JavaScript.

## Hyperspeed Net background
- While a merc is jacked in and on their sheet, a 3D highway of light runs behind the page. Cyan lights come at you, magenta ones head away, on a road that dives down into the Net.
- Jacking in plays a warp-in. Quickhacks and SWORD, SHIELD and SCAN give it a speed burst. Losing Net HP flashes the lights red. A safe jack-out slows it to a stop. An unsafe jack-out or flatlining in the Net cuts it off.
- It uses three.js (vendor/three.module.min.js, MIT license in vendor/three.LICENSE). The file only downloads the first time someone jacks in, then the app keeps it for offline use.
- Phones get a lighter version with fewer lights, a smaller glow and half-resolution rendering. It stops completely when you leave the sheet or jack out, so nothing keeps running.
- Calm mode, Table mode and FX off all skip it.
- Settings, Look has a Net lights section. Pick a preset (Netrunner, Black ICE, Arasaka, Toxic, Ghost, Militech) or set the oncoming and outgoing colors yourself. Changes show live, and Preview plays it for a few seconds even when you aren't jacked in. The choice is saved with your other settings and syncs with Google sign-in.
- Ported from the React Bits Hyperspeed component.

## Phone layout pass
- Phones and small tablets (760px and under) get a bottom bar with Merc, Live, Rules, Codex and More. More holds All mercs, Search, Settings, and the Sound and Motion switches. The top menu hides at that size. Desktop is unchanged.
- Tapping Merc opens the sheet you were on, or jumps back to the top if you're already there. Tapping Live in a session opens the Crew tab.
- The top of the sheet is about a third of what it was. Smaller title, one slim row for name and level, and the "perk points to spend" banner became a yellow dot on the Perks tab.
- Sheet tabs fit on one row with short names and stay pinned under the vitals bar.
- Combat on phones puts Equipped, Quick slots and Your rolls first, then Vitals. HP and NET HP are slimmer, weapons are compact rows, and death saves only show when you're down.
- Tapping a perk opens its details in a panel that slides up from the bottom. Close it with ✕, by tapping outside it, or by swiping down.
- Achievements fold into one row with your count. A back-to-top button shows up after a couple of screens of scrolling (not on the Rules page).
- Rules were left as they are for now.

## Sheet tabs at the bottom (phones)
- On a merc sheet the bottom bar becomes the sheet's tabs. Combat, Gear, Chrome, Perks and Menu, with icons. The tab row at the top is gone on phones.
- Menu holds Profile, Crew (in a session), Rules, Codex, Live session, All mercs, Search, Settings, and the Sound and Motion switches.
- Perks shows a yellow dot when you have points to spend. Menu and Crew show one when new log lines or handouts come in while you're on another tab.
- Off the sheet (Rules, Codex, Live, the merc list) the bar goes back to Merc, Live, Rules, Codex, More.
- Fixed a gap that was spreading the bottom bar wider than the screen on some phones.

## Scroll performance
- The moving background draws at 1x resolution and 30 fps on phones. Every device drops it to 30 fps while the page is scrolling, so scrolling gets the frames.
- With motion off, the background no longer redraws on every scroll event.
- The background stops drawing while the Hyperspeed Net background covers it. Hyperspeed itself runs at 30 fps on phones.
- Ready perks pulse with a glow that only changes opacity, instead of an animated drop-shadow that repainted every node every frame.
- Decorative loops (perk tree line flow, perk glow, deck card shimmer) pause while you scroll.

## React Bits extras
- Three live backgrounds sit in Settings, Look, Background next to the classic styles, marked LIVE. Terminal (flickering CRT glyph wall), Grid scan (3D grid room with a scan beam) and Radar (sweep with blips). They use your site accent color.
- A red electric border crackles around the vitals bar while Black ICE has your jack-out locked.
- Unsafe jack-out and deleting a merc are hold-to-confirm buttons, so a mis-tap at the table can't do them.
- All of it comes from React Bits (reactbits.dev, MIT plus Commons Clause, see vendor/reactbits.LICENSE), bundled with Preact into vendor/rb.min.js (about 40 KB gzipped). It only downloads the first time one of these is used.
- They hold still while the page scrolls and run at about 30 fps on phones. Phones also render the live backgrounds below screen resolution. Calm mode, Table mode and Motion off turn them all off.

## Settings cleanup
- Look is grouped. Background is one grid with the classic and live styles. Colors, Net lights and Scene (time, weather, brightness, auto switching) are folding sections that remember if they're open.
- While you're jacked in, Net lights moves to the top and opens, because that's what's on screen. A note explains your background colors come back when you jack out. That was why color edits looked like they did nothing while netrunning.
- On phones the background picker is three short columns.
- The sound board and the keyboard shortcut list fold away.

## Design language pass (site version 0.85)
- Design tokens at the top of the stylesheet. One type scale (10, 11, 12, 13, 14, 16, 18, 20, 24, 30, 36 px), named colors (ink levels, surfaces, gold, green, blue, orange, purple, magenta, red) and motion timings (fast, base, slow). About 300 hand-picked colors and 360 font sizes now point at them, so a change in one place carries everywhere.
- Inline styles went from 589 to 232. The common ones (text size, top margin, gaps) became small utility classes.
- Emoji icons (✕ 🔒 ★ ⚙ ⌕ ⚔ ✎ ✂ ✓) became line icons in the same stroke style as the item art, so they look the same on every phone.
- Every tag and badge (tiers, weapon stats, status, LIVE, HOT, locks, NEW) shares one chip shape.
- Wording: NET HP everywhere (it was half Net HP), and RipperDoc everywhere.
- The footer shows the site version next to the V0.77 name. Settings, Controls shows it too. Bump SITE_VER and the footer together when you release.

## Jack-in fade, color fixes, death saves (DM notes)
- Jacking in no longer warps. The Net background fades in over about two seconds while the road eases up to speed, and the old background fades down with it.
- Color pickers in Settings apply right away on phones. Phone pickers often report only when they close, and the site was only listening for live changes.
- The "Cyan accent" button is now "Default accent".
- Death saves follow the DM's wording. Three successes bring whatever zeroed you back to 1 and you're PRONE. Coming back from 0 NET HP also fries your processors, so no diving The Net until a Ripper repairs you. Both come back if both were at 0. Three failures and you're dead.

## Live backgrounds follow your colors
- Terminal, Grid scan and Radar now use the same colors as the classic backgrounds. Lights is the glow, Board traces is the grid, and Glow adds a faint tint to the dark behind them. Color presets and every picker in Colors recolor them right away, without restarting the scene.
- The site accent is back to only coloring text, panel edges and buttons.

## Rules and DM screens on phones
- Rules on phones (760px and under) are one list of section titles, about two screens instead of 68. Tap a title to open it; opening one closes the others. Search and a Jump to menu stay pinned at the top. Search opens every matching section and highlights the words. Links like #r-ice, and Search everything results, open the right section. Back to top works on the Rules page too. Desktop is unchanged.
- DM screens on phones: the session header is compact (the explanation under the buttons is hidden). Long tool panels fold and are closed to start: Generators, Preload, Random roller tables, Item library, Party progress, Activity, Party mood and Session notes. Tap a panel title to open or close it. The Items tab went from 7.4 screens to 1.3.
- DM inputs and checkboxes are bigger on tablets and phones.
- The live session test checklist is a separate doc, shared in chat: https://claude.ai/artifact/1TFP3g6vbRp9yXeqJWWtyk

## Accessibility, first-time players, backups
- Accessibility. A Skip to content link and a main landmark for keyboards and screen readers. Every tappable thing is a real button, including status chips, Rules section titles and DM panel titles. HP and NET HP on the vitals bar work with Enter or Space. Ammo buttons say what they do. Perk nodes read their tier and whether they're installed. A clear focus outline shows when you use a keyboard. Purple was lightened so its text passes contrast. The axe audit comes back clean on every page.
- First-time players. With no mercs yet, the Mercs page shows a three-step welcome card (make a merc, join your crew on Live, open the Rules). It can be closed and stays closed. The first time someone opens a sheet, three quick tips walk through the vitals bar, the bottom tabs and Rules links. Skip tips turns them off for good.
- Backups. The Mercs page has a Backups panel. Download a backup saves a dated file, Copy as text gives the same thing for pasting, and Restore a backup loads one back. Restoring never just overwrites; if a merc changes, the old copy goes to the trash so it can be brought back.
- Automatic copy on update. The first time a phone opens a new site version, it keeps a copy of every merc from before the update and shows a one-time note pointing to it. The Backups panel can restore that copy with two taps.
- If a phone's storage for the site fills up, the player gets told their last change didn't save, instead of losing it quietly.
- Saves carry a save version and the site version. For future releases, bump SITE_VER (and the footer). If the save shape ever changes, bump SAVE_V and add a step to MIGRATIONS so old mercs get updated when they load.

## One rules block, draw-in, sound pass, What's new (site version 0.90)
- DM RULES. Every rule number and table now sits in one block near the top of the script, starting at the DM RULES banner. Death saves, Net program costs, hot-swap and fabrication prices, quickhacks, Black ICE, the weapon chart, clips, ammo, item tiers, dismemberment, Street Cred tiers, hacks and status effects. The Rules page and the sheet both read from it, so a DM note is a change in one place. Numbers inside the Rules text are tagged too, so they follow.
- Design cleanup. 161 of the 231 one-off styles became shared utility classes. The 70 left are computed (colors and sizes from data) and have to stay inline. A pixel comparison of every main screen at phone and desktop size came back identical.
- Panels draw in when a page or tab opens. The frame wipes open from its lit left edge, one panel after another. Only panels on screen animate, and Motion off, Calm and Table mode skip it.
- Sound pass. Added cash (eddies, the shop, gig payouts, crew stash), handout and card sounds. Every sound was rendered and measured, then trimmed so UI sits around −47 dB, game sounds around −32 and big moments around −25. The new ones show up on the Settings sound board.
- What's new. Shows once to returning players after an update, with a note about the automatic backup. New players skip it. Tap the site version in the footer, or What's new in Settings, Controls, to see it again.
- Releasing. Bump SITE_VER, add a WHATS_NEW entry at the top, and add the same notes to CHANGELOG.md. The footer fills in the version by itself now.
- Smart weapons and EMP rounds (DM notes). Smart Pistol, Smart SMG and Smart Rifle are in WEAPON_TABLE with smart set. They use INT, Smart Ammo and the same clips as their regular versions. SMART_PERK is the Nerd! perk key, and the sheet won't equip or fire a smart weapon without it. EMP_ONLY and NO_SPECIAL in the DM RULES block decide which guns take EMP and which take no special rounds.
- Car or Bike (vpick) is chosen on the last creator step when the merc has no Vehicle proficiency, and Jack in waits for it. The sheet only offers a pick if vpick is empty, and it locks after one tap.
- Walkthroughs (COACH). Each entry is a list of steps, each step a target finder, a title and a line of text. cH('Heading') finds a panel by its heading, cS('#id') by selector. Missing targets are skipped. coachSoon(key) runs one the first time that part opens. Seen keys live in daemon-coach, Skip all sets daemon-coach-off, and Settings, Controls can replay them. Tests set daemon-coach-off so cards don't cover clicks.
- Panel opacity (PREFS.panelA, 10 to 100, default 88). applyPrefs sets --panel and --inbox (quickhacks, cyberware slots, vitals) and adds body.seethru below 70% for a text shadow. Toasts, the dock, modals and Settings stay solid.

## Meds, boosts, bonus pools and BURNING (site version 0.91)
- MEDS, BOOST_SAVE, GRENADE and ITEM_DC live in the DM RULES block. A consumable is a med or a hand grenade if its name matches (medOf, grenadeOf). The Rules tables and the loot generator read the same lists.
- Stat boosts sit in C.fx and only change the modifier. Every modifier goes through smod(stat), which is mod(score) plus boostOf(stat). score() is untouched, so perks never unlock from a boost.
- Bonus HP and RAM are C.bhp and C.bram. hurtHp() and spendRam() spend them first. New amounts keep the higher one.
- BURNING is a status with an amount (amt). v is the damage per turn, 0 means the DM hasn't said yet. The DM's status row has a Fire box that halves what they type, and a Hellhound fire button that skips BURNING for Insulated Wires.

## Cyberware sets (site version 0.92)
- The DM's chrome lives in templates/daemon-cyberware.xlsx. It has a How to use tab, then one tab per slot (Optics, Frontal Cortex, Circulatory, Nervous, Integumentary, Skeleton, Hands, Arms, Legs, INT OS, REF OS, STR OS) with the columns Name, Tier, CW, Effect, RAM bonus, Copies and Hot-swap. The tab name sets the slot, so don't rename them.
- To change the set for everyone, edit that file and push it, and Load the Daemon Manual set picks up the new version.
- Any group can use their own list. On the DM screen, Items, Cyberware deck, tap Import and upload the spreadsheet. Pasting a table from a doc works too, where a header row like OPTICS, TIER, VALUE, EFFECTS sets the slot for the rows under it. Export saves the current deck back out as the same spreadsheet.
- An effect with "+2 AC" adds AC once installed, and "+4 RAM MAX" fills in the RAM bonus on its own.
- The DM preload sheet (templates/daemon-dm-preload.xlsx) has the same cyberware tabs and columns, with one Example row in each. Both files work in both upload spots. Keep the two in step if the columns ever change.
