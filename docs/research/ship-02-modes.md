# SHIP-02: which LotJ activities are "modes"

Status: **research** (2026-12-03), card #285 part 2. Piloting already has its
screen (the cockpit canopy, PR #325). This doc lists the other activities that
hold the player for a stretch, with their commands and the output we can parse.

A **mode** here is an activity that:

- keeps the player busy for more than one command (timed work, a channel, a
  game, a hunt), and
- has its own state worth showing (progress, parts, wounds, a board, a hand).

One-shot commands (`lookup`, `crackdatapad`, `sabotage`) are not modes; they
belong in context menus (UI-09, #292).

## Sources

| Source | What it gave |
| --- | --- |
| LotJ help files, local index `.cache/referencia/indice.sqlite3` (FTS `docs`) | Syntax and rules of every command below. |
| Upstream `LotJCommunity/LOTJ-Mudlet-Scripts`, packages Autobuildship and Autorepair | The only confirmed output strings (crafting). |
| `docs/data-request` (DATA-02, PR #315) | The icon keys we asked LotJ for: `item_type`, `ship_class`, `component_type`. |

**Rule:** a line is only parsed when a source shows it. Every "capture live"
below means: record the real output in the client before writing a trigger.

## 1. Workshop (engineering and crafting)

The most "mode-like" activity: long timed work, parts, tools, a result.

| Command | Syntax (help) | Needs |
| --- | --- | --- |
| `makeblaster` | `makeblaster <repeater/pistol/rifle> <name>` | duraplast, battery, circuit, superconductor, ammunition, 1–3 crystals, oven, toolkit |
| `makearmor`, `makeclothing`, `makejewelry`, `makecontainer` | `make* <type> <name>` | materials per item, toolkit |
| `makedroid` | `makedroid <type>` | droid parts |
| `buildship` | `buildship [clan \| <frame> <part>]` | parts HULL, CIRCUITS, ENGINES, WEAPONS |
| `repair*` | `repairarmor`, `repairship`, ... | toolkit |

Confirmed output (upstream Autobuildship / Autorepair):

| Line | Meaning |
| --- | --- |
| `You begin working on your new ship.` | build started |
| `You finish modifying the ship.` | build step done |
| `^Hull:      (.*)$`, `^Circuits:  (.*)$`, `^Engines:   (.*)$`, `^Weapons:   (.*)$` | build progress per part |
| `Your construction droid assists you!` | bonus tick |
| `Where to begin? It all looks so complex...` | not skilled enough |
| `You finish your work and hold up the fully repaired armor.` | repair done |
| `^(.*) takes (.*) tools and starts to work on (.*)$` | someone else starts (room echo) |
| `^(.*) steps away from (.*) looking very pleased with (.*).$` | someone else finishes |
| `^(.*) begins tuning (.*)$` | tuning started |

Capture live: the start and end lines of each `make*`, and the "missing
component" failures.

Screen: a workbench. The recipe (components ticked against the inventory),
the tools present, a progress bar while working, the result. Buildship shows
the four part bars. Icons: DATA-02 `item_type` and `component_type`.

## 2. Slicing

A datapad console: secure/slice ratings, lift and bank hacks, taps.

| Command | Syntax (help) | Notes |
| --- | --- | --- |
| `slice`, `secure` | `slice <ship\|turbolift>` | rating `Aurek-6` < `Aurek-7` < `Besh-0`; Cresh uncommon, Dorn excellent; a secured ship needs autopilot ON |
| `lifthack` | `lifthack [level]` | turbolift; needs a datapad |
| `hack` | `hack <bank account>` | banking terminal; a protected account can kill |
| `networkhack` | `networkhack <message>` | `[Comm Junction]` room, comlink |
| `tapdata` | `tapdata <comm/bank>` | `[Comm Junction]` room; streams the planet's CommNet or bank traffic |
| `locateship`, `fakesignal`, `lookup` | `locateship <ship>`, `fakesignal <ship> <hangar>` (3 rounds) | — |
| `crackdatapad` | `crackdatapad` | one-shot, holding a locked datapad |

Capture live: the rating line of `slice`/`secure`, the `fakesignal` rounds,
and the `tapdata` traffic lines (the main content of the screen).

Screen: a slicer datapad. The room's flags (`[Comm Junction]`, terminal,
lift) decide which actions show; the rating as a letter band (Aurek → Dorn);
`tapdata` as a scrolling feed (`data-scroll`). Icons: DATA-02 `slicing.csv`.

## 3. Medical

Channelled healing with a target and wounds.

| Command | Syntax (help) | Notes |
| --- | --- | --- |
| `first` | `first <victim>` | holding a medpac (consumed); **channelled** up to 100%; medpac quality sets the speed |
| `healwound` | `healwound <target> <wound location>` | needs a medpac |
| `diagnose` | `diagnose <target>` | lists the target's wounds |
| `wounds` | `wounds` | own wounds; untreated wounds bleed |
| `makemedpac` | — | crafting (see 1) |

Capture live: the channel tick and stop lines of `first`, and the `diagnose`
/ `wounds` list (wound locations).

Screen: a med scanner. A body outline with wound locations from `diagnose`;
the patient's HP while `first` channels (Char.Vitals for self, the tick lines
for others); one click per wound fills `healwound <target> <location>`.

## 4. Bounty hunting

A board and a hunt.

| Command | Syntax (help) | Notes |
| --- | --- | --- |
| `bounties` | `bounties` | bounty office: lists unclaimed bounties |
| `showbounty` | `showbounty <ID #>` | bounty office |
| `bounty`, `clanbounty` | `bounty <target> <amount> <capture/disintegration>` | bounty office |
| `track` | `track <mob>` | level 55 skill: direction to the prey |
| `claimbounty` | `claimbounty <stunned bountied player>` | — |

Bounty hunters cannot join clans (help BOUNTY HUNTER).

Capture live: the `bounties` table and the `track` direction line.

Screen: a hunter's board. The bounties as a sortable table; a hunt target
with the `track` direction on the map; `claimbounty` offered when the target
is in the room.

## 5. Smuggling (spice and disguise)

Two long-running states rather than one action.

| Command | Syntax (help) |
| --- | --- |
| `makespice` | `MAKESPICE <rawspice> <finished product's name>` (refinery) |
| `takedrug` | `takedrug <spice name>` |
| `affected` | shows the spice buff and withdrawal |
| `disguise` | `disguise create / edit / save / apply` (PUTTY) |

Capture live: the `affected` spice lines (buff, toxicity, withdrawal) and the
`disguise` list.

Screen: a smuggler's kit. The active disguise and saved slots; the spice buff
timer and toxicity as a gauge.

## 6. Pazaak

A Lua mini-game at an NPC dealer table (`a smartly dressed pazaak dealer is
attending the game table.`). Ten cards in a deck container; best of three
rounds to 20; ties do not count. `say rules` at the dealer lists the commands.

Capture live: everything (`say rules`, the deal and the score lines). Nothing
upstream parses it.

Screen: a card table. Both hands, the totals against 20, the side deck, and
the round score.

## Not modes

`sabotage <system>`, `meditate`, `jail`, `crackdatapad`, `lookup` are single
commands. They go into context menus (UI-09, #292), not screens.

## Order

Piloting and space first (done: the cockpit). Then by how long players stay
in the activity and how much output is already confirmed:

1. Workshop (confirmed output exists)
2. Slicing (space-adjacent: `fakesignal`, `locateship`, ship `slice`)
3. Medical
4. Bounty hunting (SHIP-06)
5. Smuggling
6. Pazaak

Each mode gets its own card and one PR per screen.
