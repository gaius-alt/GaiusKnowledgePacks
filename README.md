# Vanilla Knowledge Packs for SkyrimNet

A bundle of 64 SkyrimNet knowledge packs covering vanilla Skyrim and DLCs. 1,748 entries: notable people of the nine cities and of the villages, farms, mills and camps around them, the people and places of Dawnguard and Solstheim, buildings, quests (each hold's own, plus the main story, the guilds, the civil war, Dawnguard and Solstheim), dungeons, mines, and Orc strongholds. Every entry is faction-scoped so it doesn't leak to NPCs who'd have no reason to know, and secrets are split so that the town gets the rumour and only the people who really know get the truth.

(Depricated) Ships with a one-click **Bulk Importer** so you don't have to click *Import Pack* 64 times.

---

## Contents

- [What's in the bundle](#whats-in-the-bundle)
- [Install the packs](#install-the-packs)
- [How the packs are scoped](#how-the-packs-are-scoped)
- [Stage-gated quest content](#stage-gated-quest-content)
- [Bulk Importer tool](#bulk-importer-tool)
- [Repository layout](#repository-layout)
- [Compatibility and scope](#compatibility-and-scope)
- [Changelog](#changelog)
- [Author and credits](#author-and-credits)

---

## What's in the bundle

64 packs, 1,748 entries total. Every pack name is prefixed `_VKP - ` so they sort together in the SkyrimNet pack list.

| Category | Packs | Entries | Examples |
|---|---|---|---|
| Hold quest packs (x9) | Whiterun, Reach, Haafingar, Eastmarch, Rift, Winterhold, Pale, Falkreath, Hjaalmarch | 239 | The Whispering Door, Forsworn Conspiracy, Blood on the Ice, Waking Nightmare, Kyne's Sacred Trials, the nine Thane titles |
| Storyline quest packs (x7) | Main Story, Companions, College of Winterhold, Thieves Guild, Dark Brotherhood, Civil War, Dawnguard | 252 | Dragon Rising, Season Unending, Glory of the Dead, The Eye of Magnus, Speaking With Silence, Hail Sithis!, The Jagged Crown, Kindred Judgment |
| Solstheim Quests (x1) | Raven Rock, Skaal Village, Tel Mithryn, Thirsk Mead Hall | 60 | The Temple of Miraak, Cleansing the Stones, The Fate of the Skaal, Served Cold, Retaking Thirsk |
| Dawnguard People and Places (x1) | Fort Dawnguard, Castle Volkihar, the Soul Cairn, the Forgotten Vale | 52 | Isran, Sorine Jurard, Gunmar, Lord Harkon, Vingalmo, Orthjolf, Valerica, Dexion Evicus, Gelebor, Fort Dawnguard, Castle Volkihar |
| Solstheim People and Places (x1) | Raven Rock, Skaal Village, Tel Mithryn, Thirsk Mead Hall, Frostmoon Crag | 111 | Lleril Morvayn, Geldis Sadri, Teldryn Sero, Neloth, Storn Crag-Strider, Frea, the six Stones, the Bulwark, Raven Rock Mine |
| City building layouts (x9) | Whiterun, Falkreath, Morthal, Winterhold, Dawnstar, Solitude, Markarth, Windhelm, Riften | 124 | Dragonsreach, Jorrvaskr, Blue Palace, Understone Keep, Palace of the Kings, Mistveil Keep |
| Notable People (x9) | One per city | 588 | Jarls, court, the Companions Circle, the Thieves Guild, the Silver-Bloods, the Black-Briars, the Bards College, the College of Winterhold faculty |
| Notable People, Settlements (x9) | One per hold: everyone who lives outside the capital | 164 | Riverwood, Rorikstead, Ivarstead, Shor's Stone, Dragon Bridge, Karthwasten, Kynesgrove, Stonehills, Old Hroldan, Anga's Mill, the Greybeards, the Thalmor Embassy |
| Hold dungeon packs (x9) | Per hold | 129 | Bleak Falls Barrow, Saarthal, Folgunthur, Mzulft, Volskygge, Karthspire, Avanchnzel |
| Hold mine packs (x8) | Haafingar has none | 19 | Cidhna Mine, Kolskeggr, Gloombound, Iron-Breaker, Quicksilver, Steamscorch, Whistling Mine |
| Orc Strongholds (x1) | All four | 10 | Largashbur, Mor Khazgur, Narzulbur, Dushnikh Yal + Code of Malacath, The Forgemaster's Fingers |

---

## Install the packs

Three ways, listed best to worst:

1. (Depricated, do not use.) **Bulk Importer (recommended).** See [Bulk Importer tool](#bulk-importer-tool). Drag-and-drop a bookmarklet, pick the folder, done.
2. **Tampermonkey userscript.** Adds a permanent **Bulk Import** button to the SkyrimNet web UI.
3. **Manual.** Click **Import Pack** on the SkyrimNet web UI 64 times.

After import, packs appear in the web UI's Knowledge Packs list grouped under the `_VKP - ` prefix.

---

## How the packs are scoped

The big design principle: an entry should only be injected into an NPC's prompt if that NPC would plausibly know about it. The pack uses SkyrimNet's `condition_expr` to control this:

| What the entry is about | Scope |
|---|---|
| Personal favors (`Argonian Ale for Brenuin`, `Frost Salts for Arcadia`) | `actorName == "GiverName"`, plus the other party where the game shows they know. Only the people involved talk about the errand |
| City knowledge (residents, buildings, city-wide events such as `Blood on the Ice`) | `Town<City>Faction or GuardFaction<City>`, plus the few named residents the game leaves out of the town faction. Morthal and Winterhold have no guard faction of their own in the game records, so their guards are matched with `CrimeFaction<Hold> and IsGuardFaction` |
| Hold knowledge (dungeons, mines, Thane titles) | `CrimeFaction<Hold>` |
| Villages, farms, mills, camps | The settlement's own `Town...Faction` plus only the guards posted there. See [Guards know their own post](#guards-know-their-own-post) |
| A hold's civil-war field commander | The capital, plus that army's faction `and not` the crime factions of the other eight holds |
| Court intrigue (`The Whispering Door`, `The Mind of Madness`) | Specific court members by `actorName` |
| Guild and order business | The faction itself: `ThievesGuildFaction`, `DarkBrotherhoodFaction`, `CollegeofWinterholdFaction`. Where the game puts outsiders in the faction, they are excluded by name: `DarkBrotherhoodFaction` also holds the contract targets Agnis and Maluril, and `CollegeofWinterholdFaction` the exile Nelacar and the Alftand expedition's J'zhar and Endrast |
| Storyline events (main story, guilds, civil war, Dawnguard) | The storyline's own faction and the people the game shows to be involved. News reaches further only where the game's own dialogue shows it travelling. See [News that travels](#news-that-travels) |
| Solstheim | The community's own faction: Raven Rock's townsfolk and guards, the Skaal, Tel Mithryn, Thirsk Mead Hall, the Frostmoon pack. Another community gets an entry only where the game shows it knowing: the island's port, the Skaal village as outsiders describe it, the rumours Raven Rock tells of Neloth |
| Dawnguard people and places | The hunters' faction for Fort Dawnguard's people, the Volkihar court's faction for the court, each gated on the stage that brings the person in. The court's vampirism never goes public. Fort Dawnguard, Castle Volkihar and the quest sites have a plain public entry for their own hold only |
| Orc strongholds | `CrimeFactionOrcs` for what every tribal Orc knows; a stronghold's private matters on its own `Town<Stronghold>Faction` |
| Places (dungeons, ruins, mines) | The hold they stand in, and only what a local would know: where the place is, what kind of place it is, and its reputation as people tell it. Who or what is inside, traps, puzzles and named rooms are left out |
| Quest progress | Only the people involved. A town or hold entry tells the standing situation and public outcomes (a death, an arrest, a new title) from the stage they happen, and names the player only where the game's own townsfolk or guards do |
| Secrets | Split by who knows. See below |

Net effect: a Whiterun guard never receives Riften quest entries in their prompt. A Dawnstar beggar never hears about Companions politics. Dunmer in the Gray Quarter don't gossip about Reach gold mines. This keeps the prompt context lean and the NPC dialogue grounded in their actual position in the world.

### Guards know their own post

Every guard carries their hold's crime faction and `IsGuardFaction`, and for most of them nothing else ties them to a place. Scoping a village to "the hold's guards" would hand a Windhelm gate guard the family tree of Narzulbur. The packs use the narrowest test the game's records allow, taken from where each guard record is placed:

| Where | Which guards know its people |
|---|---|
| The capital | `GuardFaction<City>` |
| Karthwasten, Soljund's Sinkhole, Salvius Farm | Their own `GuardFactionKarthwasten`, `GuardFactionSoljund`, `GuardFactionKolskeggr` |
| Rorikstead | Its guards are members of `TownRoriksteadFaction`, so the town faction already covers them |
| Other villages with a guard post: Riverwood, Ivarstead, Shor's Stone, Sarethi Farm, Heartwood Mill, Kynesgrove, Darkwater Crossing, Dragon Bridge, Loreius Farm | `CrimeFaction<Hold> and IsGuardFaction and not GuardFaction<City>` - the hold's guards who are not capital guards |
| Places at a capital's gates: Left Hand Mine, Salvius Farm, Goldenglow Estate, the Argonian Assemblage | The capital's guards, and any guard posted at the place itself |
| Places with no guard post: the four Orc strongholds, Nightgate Inn, Old Hroldan, Anga's Mill, Half-Moon Mill, Mixwater Mill, Froki's Shack, Fort Greymoor, High Hrothgar, the Thalmor Embassy | No guards. Residents only |

Limits of what the records allow:

- Village guards of one hold share the same factions. A Shor's Stone guard and an Ivarstead guard know the same Rift villagers, and likewise Kynesgrove and Darkwater Crossing.
- Morthal and Winterhold have no city guard faction, so Stonehills and Whistling Mine entries stay open to every guard of those two holds.
- One `Haafingar Guard` record posted at Katla's Farm and the Solitude Sawmill lacks `GuardFactionSolitude`, so it counts as a Dragon Bridge guard.

Every hold guard is also in an army faction, `CWSonsFactionNPC` or `CWImperialFactionNPC`, depending on who holds the hold. An entry scoped to the army alone therefore reaches every guard in Skyrim on that side. A hold's field commander (Frorkmar Banner-Torn, Legate Skulnar and the like) is scoped to the army `and not` the other eight holds' crime factions: the hold's own guards and the army's soldiers know their commander, a guard three holds away does not. General Tullius, Legate Rikke and Galmar Stone-Fist lead the whole army and stay army-wide.

The same rule covers a village's own people. Innkeepers and village heads outside the capitals (Delphine, Gerdur, Rorik, Wilhelm, Faida, Kjeld and the like) are scoped to their village and its guards, not to the whole hold. Someone outside the village is added by name only where a record or a line of dialogue shows they know the person: Corpulus Vinius is Faida's cousin, Bryling owns the mine Sorli runs, Ulfric trained under Arngeir, and every Vigilant of Stendarr answers to Keeper Carcette. Sorli the Builder is also known in Morthal, because she is the Jarl the Stormcloaks seat there and no quest stage marks the change.

### Secrets: split by who knows

A secret is written as two or more entries that share one `knowledge_key`. SkyrimNet gives an NPC only the highest-importance entry of a key whose condition passes, so the wider, vaguer entry is what the town gets and the narrower, truer one replaces it for the people who actually know. Example, `quest.rift.lovers_requital`:

| Entry | Who gets it | Importance | What it says |
|---|---|---|---|
| The Lover's Requital | Riften townsfolk and guards | 0.50 | Sibbi Black-Briar is in jail for killing Wulfur, and Wulfur's sister Svidi has not been seen since |
| The Lover's Requital - Sibbi's Grudge | Sibbi Black-Briar | 0.65 | He blames Svidi and wants to know where she is hiding |
| The Lover's Requital - Lynly's Secret | Lynly Star-Sung | 0.66 | She is Svidi, living under another name in Ivarstead |

282 keys are shared this way across 666 entries. Vampires, werewolves, Thieves Guild and Dark Brotherhood ties, affairs, Daedric dealings and hidden pasts all follow the pattern, and where a quest makes a secret public the public entry opens up through its stage gate. If you edit a shared key's entries, keep their importances distinct or the insider entry stops winning.

### News that travels

Most quest news stays with the people involved and the place it happened. A few events travel further, and only as far as the game's own dialogue shows. Every guard in Skyrim draws on one pool of generic lines (`DialogueGuardsGeneral`, spoken by `GuardDialogueFaction`), and many of those lines wait for a quest stage. Where such a line exists, the news opens from that stage; where none exists, it stays local.

News that reaches everyone is also the news most likely to crowd a prompt (see [Importance](#importance-keeping-prompts-lean)). Each storyline's travelling news is therefore one rolling entry per audience on a `news.*` key, rewritten at each stage to tell the latest state with a short recap of what came before, at low importance. A narrower audience's entry carries everything the wider one does plus its own lines, and sits just above it on the key.

| Storyline | Key | Who hears it | What they hear | From |
|---|---|---|---|---|
| Main story | `news.main.dragons` | Everyone in the nine holds | Helgen burned; the dragon killed at Whiterun's watchtower; the Greybeards' Shout; the attack on Kynesgrove | `MQ101` 150, `MQ104` 90 and 110, `MQ201` 10 |
| | | Every guard, in addition | The peace council at High Hrothgar; the dragon freed from Dragonsreach; Alduin defeated | `MQ302` 40 and 300, `MQ303` 50, `MQ306` 5 |
| Dark Brotherhood | `news.dark_brotherhood` | Solitude and the Penitus Oculatus at once; the rest of the nine holds when each contract completes, which is when the guards elsewhere start talking | Vittoria Vici murdered at her wedding; the attempt that killed only the Emperor's double; the Sanctuary burned; the Emperor murdered aboard the Katariah. Solitude's guards add their own lines | `DB05`, `DB09`, `DB10` 60, `DB11` |
| Companions | `news.companions` | Every guard outside Whiterun (the city has its own entries) | The player joining; Kodlak Whitemane killed by the Silver Hand; his funeral at the Skyforge; the new Harbinger | `C00` 100, `C05` 1, `C06` 30 and 200 |
| College of Winterhold | `news.college` | Every guard outside Winterhold Hold (the town has its own entries) | Snooping at Saarthal; Psijic monks seen; Winterhold blown up; the College calm again | `MG02` 200, `MG04` 200, `MG05` 30, `MG08` 200 |
| Dawnguard | `quest.dawnguard.dawnguard` | Every guard | The Dawnguard recruiting at Fort Dawnguard | `DLC1VQ01MiscObjective` 5 |

The guards' own talk about the Dark Brotherhood (Gaius Maro's supposed plot, the Sanctuary wiped out, the Brotherhood's return to Dawnstar) stays on its own keys, also at low importance.

### Importance: keeping prompts lean

SkyrimNet does not hand an NPC every entry whose condition passes. It scores each one against the conversation and keeps at most five that clear a minimum score. The weights are set in `Memory.yaml` under `world_knowledge`; the numbers here use the weights SkyrimNet ships and a minimum score of 0.575 (SkyrimNet's own default minimum is 0.60, which makes every threshold below a little stricter):

```
score = 0.25 x keyword match + 0.45 x embedding similarity + 0.30 x importance      kept if score >= 0.575
```

Importance is the only part of the score that does not depend on what is being said. A high-importance entry clears the bar on weak relevance and takes one of the five slots in every conversation of every NPC who can see it, so the packs set importance by audience size, measured against the placed NPC records:

| Audience | Importance | Typical entries |
|---|---|---|
| Under 10 NPCs | 0.50-0.80 | Insider truths, personal favors, a household's own business |
| 10-39 | 0.48-0.75 | A village, a guild, a court, a stronghold |
| 40-129 | 0.45-0.70 | A city's people, buildings and events |
| 130-299 | 0.43-0.60 | A hold's dungeons, mines and titles; news among all guards |
| 300 or more | 0.45-0.50 | News for all nine holds |

What it means in play, with a full keyword hit (the conversation names the entry's tags) against none:

| Importance | Similarity needed, full keyword hit | Similarity needed, no keyword hit |
|---|---|---|
| 0.45 | 0.42 | out of reach (0.98) |
| 0.60 | 0.32 | 0.88 |
| 0.80 | 0.19 | 0.74 |

So wide news comes up when someone names it and stays out of the way otherwise, while a person's own secret can surface on topic alone. Within a shared key the order is kept exactly as before, so every insider entry still wins over its public version. If you edit importances, keep entries of one key distinct and in that order.

---

## Stage-gated quest content

Quest packs use Inja templates against `get_quest_stage(...)`. The same entry reads differently before, during, and after each quest. Example from *Return to Grace*, scoped to Svari and Addvar:

```jinja
{% if get_quest_stage("SolitudeFreeform03", false) < 10 %}
Greta of Solitude says little since her brother Roggvir was executed, and she no longer goes to the Temple of the Divines. Her daughter Svari, a child, wishes she would go back, so that she would at least have people to talk to. Svari's father Addvar says Greta may just need time.
{% elif get_quest_stage("SolitudeFreeform03", false) < 200 %}
Greta of Solitude says little since her brother Roggvir was executed, and she no longer goes to the Temple of the Divines. Her daughter Svari, a child, has asked {{ playerName }} to convince her to go back.
{% else %}
Greta has gone back to the Temple of the Divines in Solitude, which she had stopped attending after her brother Roggvir was executed. Her daughter Svari had asked {{ playerName }} to talk to her about it.
{% endif %}
```

NPCs answer questions about active quests with current state, not stale pre-quest setup. `{{ playerName }}` resolves to the player's character name at injection time. Greta's own entry shares the key and carries what only she knows: that she wants her brother's hidden amulet of Talos before she will go back.

713 entries are stage-gated against 319 quests. Outside the quest packs that includes people whose situation a quest changes (Wuunferth, Thorald Gray-Mane, Vittoria Vici, the housecarls, who exist only once the player is Thane; Kodlak Whitemane, Savos Aren, Mercer Frey, Keeper Carcette and the Dark Brotherhood Family, who die or flee during their storylines; the Brotherhood's contract targets once the contract is done) and places a quest changes (Helgen, Kolskeggr Mine, Soljund's Sinkhole, Sanuarach Mine, Honningbrew Meadery). Quests with more than one ending test each ending explicitly, so a failed or alternative outcome is not reported as the happy one.

---
## DEPRICATED. DO NOT USE. SKYRIMNET NOW HAS ITS OWN BULK IMPORTING TOOL!
## Bulk Importer tool

A small JavaScript snippet that drives the existing **Import Pack** button in the SkyrimNet web UI. Picks a folder via the File System Access API, feeds each `.sknpack` file through the same code path the manual button uses, optionally deletes existing same-named packs first.

> **v1.2 critical safety fix.** v1.1 had a bug where Replace mode could delete unrelated packs because its DOM walk for the matching pack-card could land on a parent containing multiple cards' Delete buttons and pick the wrong one. v1.2 fixes this with three guards: pack-name matching is restricted to heading elements only, the ancestor scope must contain exactly one Delete button, and Replace mode now shows a dry-run list with a second confirmation before deleting anything. Default mode is safe Add-as-duplicate; you have to explicitly opt into Replace.

### Install

**Bookmarklet (no extension required):**

1. Open [`install.html`](install.html) in Chrome or Edge.
2. Click the green **Open Bookmarklet URL** button. A new tab opens with the bookmarklet URL.
3. In the new tab, press <kbd>Ctrl</kbd>+<kbd>A</kbd> to select all, then <kbd>Ctrl</kbd>+<kbd>C</kbd> to copy.
4. If your bookmarks bar isn't visible, press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> to show it.
5. Right-click the bookmarks bar. Choose **Add favorite** (Edge), **Add page** (Chrome), or **New Bookmark** (Firefox).
6. Name it `Bulk Import`. In the URL field, delete what's there and paste (<kbd>Ctrl</kbd>+<kbd>V</kbd>) the URL you copied.
7. Click **Save**. The bookmark now lives on your bookmarks bar.

To use it: open the SkyrimNet web UI on the Knowledge Packs page, click your new Bulk Import bookmark, pick the folder of `.sknpack` files, answer the prompt (Cancel for safe first install), wait.

**Tampermonkey userscript (permanent button on the page):**

Modern browsers (Chrome, Edge, Firefox) block automatic userscript installs for security reasons. You'll see a popup that says "We can't add apps, extensions, or user scripts from this website". That's normal. Tampermonkey can still install the script, but you have to paste it in manually. Follow these steps:

1. **Install Tampermonkey first.** Go to [tampermonkey.net](https://www.tampermonkey.net/) and click the install button for your browser. After installing, look at the top-right of your browser window. You should see a small icon shaped like two black-and-red squares. If you don't see it, click the puzzle-piece icon (also top-right) and pin Tampermonkey to your toolbar.

2. **Open the Tampermonkey Dashboard.** Click the Tampermonkey icon. A small menu pops up. In that menu, click **Dashboard**. A new tab opens. This is the control panel.

3. **Open the new-script editor.** At the top of the dashboard there's a row of tabs. Find the tab labeled with a **+** symbol and click it. The page switches to a code editor. Some placeholder text is already in the editor. Ignore it for now.

4. **Clear the editor.** Click inside the code area. Press <kbd>Ctrl</kbd>+<kbd>A</kbd> (hold the Ctrl key, then tap A) to highlight everything. Press the <kbd>Delete</kbd> key. The editor is now empty.

5. **Copy the script text.** Open [`skyrimnet-bulk-importer.user.js`](skyrimnet-bulk-importer.user.js):
   - **On GitHub:** click the file to view it, then click the small "Copy raw file" icon in the top-right of the file content (it looks like two overlapping pages).
   - **If you downloaded the ZIP:** find the file on your computer, right-click it, choose **Open with**, then **Notepad** (Windows) or **TextEdit** (Mac). Click anywhere in the text, then press <kbd>Ctrl</kbd>+<kbd>A</kbd> to select all, then <kbd>Ctrl</kbd>+<kbd>C</kbd> to copy.

6. **Paste into the editor.** Switch back to the Tampermonkey editor tab. Click inside the empty editor area. Press <kbd>Ctrl</kbd>+<kbd>V</kbd> to paste. The script should appear; it starts with `// ==UserScript==` and is about 140 lines long.

7. **Save.** Press <kbd>Ctrl</kbd>+<kbd>S</kbd>. Or click **File** at the top of the editor, then **Save**.

8. **Test.** Reload your SkyrimNet web UI tab (`http://localhost:8080`). A green **Bulk Import** button should appear next to the existing **Import Pack** button. If it's there, you're done.

**If the button doesn't appear:** open the Tampermonkey Dashboard again and check that "SkyrimNet Bulk Pack Importer" appears in the list of scripts with a blue toggle switched on. If it's off, click the toggle to enable it.

### Replace-existing behavior

Right after picking the folder, a confirm dialog appears:

> Found *N* `.sknpack` files.
> **REPLACE MODE:** click OK ONLY IF you want any existing pack with the same name DELETED before the new one is imported. This is destructive.
> Click **CANCEL** to import safely (duplicates get `(1)` suffix). Recommended for first install.

**Cancel (default, safe):** all files import as new packs. If a name collides, the new one gets a `(1)` suffix. Nothing is deleted.

**OK (Replace mode):** a second dialog appears with a dry-run list of every pack that would be deleted and re-imported. You confirm again before anything is deleted. For each in-scope file:

1. Read the pack `name` field from the `.sknpack` JSON.
2. Find a heading element on the page whose text matches exactly. If zero or more than one match, abort the delete for this entry (the file imports as a duplicate).
3. Walk up the DOM to the smallest ancestor that contains exactly one Delete button. If multiple Delete buttons or none, abort.
4. Auto-accept the SkyrimNet delete dialog, click Delete, wait, then import.

During the import loop the script also auto-accepts the post-import "Pack created" confirmation dialog so you don't have to click OK 45 times.

The three guards above were added in v1.2 after the v1.1 bug. False negatives (a name doesn't match and the file gets a `(1)` suffix) are recoverable; false positives (wrong pack deleted) are not, so the importer errs heavily toward false negatives now.

Progress overlay shows three counters: imported, replaced, failed.

Full details in [`install.html`](install.html).

### Limitations

- Chrome and Edge only (Firefox does not yet support `showDirectoryPicker`).
- Replace mode matches pack names exactly. If your existing pack has a different name (capitalisation, trailing whitespace, no `_VKP - ` prefix), it won't match and the file will fall through to duplicate-creation.
- Default delay between imports is 2.5 s. Bump it in the userscript if your install is slow.

---

## Repository layout

```
/
├── README.md
├── LICENSE
├── install.html                            # bulk importer; one-page installer with draggable bookmarklet
├── bookmarklet.txt                         # raw bookmarklet URL
├── quest-stage-reference.csv               # per-quest stage data behind the quest packs' gating
├── skyrimnet-bulk-importer.user.js         # Tampermonkey userscript
└── Knowledge Packs/
    ├── Vanilla Knowledge Packs.zip         # the same 64 packs as one download
    └── Vanilla Knowledge Packs/            # the 64 .sknpack files (point the bulk importer here)
        └── _VKP_-_*.sknpack
```

Drop `_VKP_-_*.sknpack` files from `Knowledge Packs/Vanilla Knowledge Packs/` into the bulk importer.

---

## Compatibility and scope

- **Vanilla Skyrim and all four DLCs** (Dawnguard, Dragonborn, Hearthfire, the base game).
- **No modlist-specific content.** A separate Beyond Reach pack exists alongside this bundle but is not part of it.
- **Compatible alongside other knowledge packs.** Every key has the shape `<category>.<hold or storyline>.<slug>` and every entry is faction-scoped, so it won't conflict with hand-authored or other community packs. Keys are unique per subject, not per entry: a subject with a secret has several entries on one key (see [Secrets](#secrets-split-by-who-knows)).
- **Every reference is checked against the game's own records.** The packs are built by a script that reads the factions, quests, stages and NPC names extracted from the plugin files and refuses to write a pack if an entry names a faction that does not exist or has no members, a quest ID that does not resolve, a stage number that is not a real stage of that quest, or an `actorName` that matches no NPC. Earlier versions of this README listed `GuardFactionMorthal` as verified. It is not in the game: 29 conditions used it and never fired for Morthal's guards. Morthal and Winterhold guards are now matched with `CrimeFaction<Hold> and IsGuardFaction`.

If any specific entry's `condition_expr` doesn't fire on an NPC you expect, the underlying CK faction name is the likely culprit. Edit the entry in the SkyrimNet web UI's pack editor.

---

## Changelog

### Lean prompts, Dawnguard and Solstheim people (2026-12-09)

SkyrimNet keeps at most five knowledge entries per reply, and importance decides which ones get in when nothing in the conversation points at them. This pass lowers importance by audience, so widely known entries stop taking those slots, and moves quest progress and dungeon interiors out of public knowledge. 1,595 entries became 1,748 across 64 packs. **Import the two new packs and re-import all 62 others:** every pack's importances changed.

- **Two new packs:**
  - **Dawnguard People and Places, 52 entries.** Fort Dawnguard's hunters, the refugees at its gate, the Volkihar court, Serana and Valerica, Dexion Evicus, Jiub and Morven Stroud of the Soul Cairn, Gelebor and Vyrthur. Places: Fort Dawnguard, Castle Volkihar, the Soul Cairn, the Forgotten Vale and the eight quest sites. Each hunter appears from the stage that brings them to the fort, and the fort's leaders are written as dead from `DLC1RV10` 100. The court is known only to the court; Valerica's full story only to Serana and Valerica.
  - **Solstheim People and Places, 111 entries.** 31 people of Raven Rock, 34 of Tel Mithryn, Skaal Village, Thirsk Mead Hall and Frostmoon Crag, and 46 places: the settlements, the six Stones, the Temple of Miraak, Raven Rock's houses, the Bulwark and the mine, Fort Frostmoth, Hrothmund's Barrow and Nchardak. Places no Solstheim voice is shown knowing, such as Castle Karstaag, Kagrumez and Gyldenhul, get no entry.
- **Importance set by audience.** Every entry's importance was rescaled from the old 0.45-1.00 into a band for how many NPCs can see it: under 10 NPCs 0.50-0.80, a town 0.45-0.70, a hold 0.43-0.60, the nine holds 0.45-0.50. The order within every shared key is unchanged, so insider entries still win. See [Importance](#importance-keeping-prompts-lean).
- **Wide news merged into one rolling entry per audience.** The main story's travelling news (Helgen, the Whiterun dragon, the Greybeards, Kynesgrove, the peace council, Alduin's fall) and the Dark Brotherhood's (Vittoria Vici, the Emperor's double, the Emperor) are each one entry on a `news.*` key, rewritten at each stage, instead of one entry per event. The Companions and the College get the same for guards outside their own town. Storyline packs 262 -> 252 entries. See [News that travels](#news-that-travels).
- **Quest progress is personal.** 35 entries no longer narrate the steps of a quest to the public. Town and hold entries keep the standing situation and public outcomes: Blood on the Ice tells the city about the murders and later who was unmasked, not the player's investigation; The Forsworn Conspiracy tells Markarth about Weylin's attack in the market, not Eltrys's leads; the Thane titles and Laid to Rest, Waking Nightmare and Movarth's Lair show only before and after. People who helped the player now say what happened rather than who did it, except where the game's own guards or townsfolk name the player.
- **Places tell only what locals know.** Mzulft, Ansilvund, Alftand, Raldbthar, Nchuand-Zel, Mzinchaleft, High Gate Ruins, Hag Rock Redoubt, Liar's Retreat, Reachwater Rock, Snapleg Cave, Shimmermist Cave, Gloombound Mine, Northwind Mine and Bleak Falls Barrow no longer describe who or what is inside, and their tags no longer name it.
- **Fixes:**
  - A New Source of Stalhrim: Baldor Iron-Shaper reads as missing only until `DLC2SV02` 30, when the quest's script moves him back to the village, not until the quest ends.
  - The guards' rolling dragon news had an `{% else %}` followed by an `{% elif %}`, which would not render past Alduin's defeat.
- **`quest-stage-reference.csv` regenerated.** 319 quests. `dunFrostmereCryptQST` is no longer referenced.
- **How this pass was done.** Claude placed every entry's condition against the game's NPC records to count its audience, rescaled importances by tier, and checked that no shared key changed order. The DLC packs were drafted from evidence dossiers (each NPC's factions, race and placement, every dialogue line, the quest stages that move them) in four parts against one brief, then each draft was reviewed, evaluated against every placed NPC and run through the validator and a template renderer.

### Quest sweep: storylines, Solstheim and missing quests (2026-12-09)

The quest records of Skyrim.esm, Dawnguard.esm and Dragonborn.esm were listed against the packs, and every quest with a story of its own that no entry covered was assigned to a pack and written from its stages, journal text, objectives and dialogue. 111 quests were referenced before; 316 are now. 1,175 entries became 1,595 across 62 packs. **Import the eight new packs, and re-import these, replacing the old ones:** the nine hold quest packs, Orc Strongholds, Dungeons of the Pale, Notable People In Dawnstar, Falkreath, Markarth, Morthal, Riften, Solitude, Whiterun, Windhelm and Winterhold, and the Falkreath Hold, Pale, Rift and Whiterun Hold settlements packs.

- **Eight new packs, one per storyline:** Main Story Quests 49, Companions Quests 18, College of Winterhold Quests 43, Thieves Guild Quests 36, Dark Brotherhood Quests 63, Civil War Quests 14, Dawnguard Quests 39, Solstheim Quests 60. Members learn their storyline's business as it happens, the insiders hold its secrets on shared keys, and the public hears only what the game shows it hearing.
- **Hold quest packs 142 -> 239.** The Rift 28 -> 70, the Reach 19 -> 43, Whiterun 23 -> 37, Haafingar 25 -> 30, Hjaalmarch 7 -> 10, the Pale 8 -> 11, Eastmarch 10 -> 12, Falkreath 10 -> 12, Winterhold 12 -> 14. New quests include Kyne's Sacred Trials, The Book of Love, Siege on the Dragon Cult, The Blessings of Nature, Collecting the Edda with Pantea's Flute and Rjorn's Drum, Rising at Dawn, A Scroll For Anska, Discerning the Transmundane and Dravynea's Frost Salts. Orc Strongholds gains The Forgemaster's Fingers. All nine Thane titles were already covered and are unchanged.
- **News that travels.** A handful of events reach every guard, or everyone in the nine holds, from the stage at which the game's generic guard dialogue starts talking about them. Everything else stays local. See [News that travels](#news-that-travels).
- **People who die or leave during a quest are written in the past tense from that stage on:**
  - Kodlak Whitemane (`C04` 30).
  - Savos Aren (`MG05` 30), Mirabelle Ervine (`MG07` 50) and Ancano (`MG08` 40); Winterhold's townsfolk stop getting their entries once the College's troubles begin.
  - Keeper Carcette and the Hall of the Vigilant (`DLC1VQ01MiscObjective` 5).
  - Astrid, Gabriella, Veezara, Arnbjorn and Festus Krex (`DB10` 60), and Grelod the Kind (`DB01` 30).
  - Lucan Valerius (`MS13` 110). He had been thanked for the Golden Claw even after his death.
  - Mercer Frey, gone at `TG07` 30 and dead at `TG09` 20.
- **Contract targets stop being described as alive once their contract is done:** Narfi, Beitild, Hern, Anoriath, Helvard, Safia, Lurbuk and Balagog gro-Nolob.
- **Knowledge no longer arrives early:**
  - Orthus Endario learns of Suvaris's logbook only at `MS10` 30.
  - Brynjolf learns the truth about Gallus only at `TG07` 30.
  - Olfrid Battle-Born, Endon and Torsten Cruel-Sea know of their Thieves Guild dealings only once the influence job starts.
  - Markarth learns that Fjotra is the new Sybil only once she is back (`T01` 200).
  - Arniel Gane's Dwemer research is no longer known to the whole College and town. In the game he keeps it secret until he tells the player.
- **Other corrections:**
  - Whiterun as a whole no longer knows Thorald Gray-Mane is alive; the town knows only that he never came home.
  - Louis Letrush's scheme over Frost is known only to Louis and Sibbi.
  - Cicero waits for the Listener to bring the Binding Words.
  - "Sabine Nyette" is now "Sabine Nytte".
  - `DarkBrotherhoodFaction` also contains Agnis and Maluril, two contract targets, who were receiving the Family's secrets. They are now excluded.
  - Esbern could not see his own entry, because the game lists him in `BladesFaction` at rank -1, which counts as not a member.
- **`quest-stage-reference.csv` regenerated.** 316 quests. The accepted/done and USSEP columns are carried over for the 80 quests the original file listed and left blank for the other 236.
- **How this pass was done.** Claude listed the uncovered quests and split 244 of them into nine groups. For each group it built an evidence dossier: stages, journal text, objectives, aliases, every dialogue and scene line, and the existing entries touching those quests. Each group was drafted separately against one brief. Every draft was then reviewed in four ways:
  - each condition was evaluated against every placed NPC, flagging entries that reached another hold or nobody;
  - each Skyrim-wide entry was checked against the guard line that justifies it;
  - every reference went through the validator;
  - the existing entries the drafts showed to be wrong were fixed.

  This was not a line-by-line human review of the 420 new entries.
- **Known gaps:**
  - Radiant quests (repeatable jobs) and handler quests (ones that only manage other quests) have no entries, because they have no fixed story. Where a giver's errands still say something about them, they are folded into that person's standing entry instead: Neloth's research covers his staff collecting (*Azra's Staffs*), his Black Book hunting (*Lost Knowledge*) and *Wind and Sand*.
  - The civil war after the Battle for Whiterun runs on quests reused for every hold, so no stage says which hold has fallen. Those campaigns have no entries; the truce at the peace council does.
  - Some outcomes live only in script variables, so no condition can tell them apart. Whether Anton Virane survives *Recipe for Disaster* has no entry, and Orthorn's fate in *Hitting the Books* is told neutrally.
  - The city guards' lines about the Thieves Guild's influence test global variables the extraction does not read, so that news stays with the Guild.
  - Delphine and Esbern have no entry about Alduin's defeat.
  - Reviewed and left without entries of their own:
    - Yngol's Barrow, Silenced Tongues, Trius' Trinket, Forbidden Legend and Sanctuary (`DB02a`);
    - the Black Books Untold Legends, The Winds of Change, The Sallow Regent, Filament and Filigree and The Hidden Twilight;
    - The Kagrumez Gauntlet, Thirsk Rumors and The Final Descent Priest.

### Full sweep against the game records (2026-12-08)

Every pack was rebuilt from records extracted from the plugin files: NPC records (name, race, sex, factions, where they are placed and whether they start enabled), quests with every stage and its journal text, the dialogue each NPC speaks and is mentioned in, location and map-marker data, and interior cell contents. 45 packs and ~840 entries became 54 packs and 1,175 entries. **Re-import every pack, replacing the old ones, then delete `_VKP - Mines of Haafingar` by hand** - it has no entries left and there is no new file to replace it.

- **Nine new packs: `Notable People In <Hold> Settlements`.** The city packs covered the capitals only, so nobody in Riverwood, Ivarstead or Karthwasten had an entry. Each hold now has a pack for the people who live outside its capital, scoped to their own settlement's faction and the guards posted there: Eastmarch 24, Falkreath Hold 4, Haafingar 20, Hjaalmarch 7, the Pale 9, the Reach 32, the Rift 33, Whiterun Hold 32, Winterhold Hold 3. The nine city packs stay city-only.
- **City rosters filled in and corrected.** Windhelm 66 -> 71, Falkreath 31 -> 35, Solitude 85 -> 92, Morthal 18 -> 22, Dawnstar 29 -> 33, Markarth 86 -> 100, Riften 96 -> 106, Whiterun 80 -> 96, Winterhold 35 -> 33. Race and sex in every people entry were checked against the NPC record, and family ties against the relationship records and dialogue (Svidi is Sibbi Black-Briar's former betrothed, not his daughter).
- **People who are not in the game were removed.** No NPC record carries these names: Lynea (Markarth), Snippy, Swims-In-Deep-Water and Viriya (Riften), Rulnik Wind-Strider (Whiterun), the Emperor's decoy as a named person (Solitude). Inge Six Fingers was spelled "Six-Fingers" throughout, which matches no NPC name.
- **People who are not standing residents were removed.** They appear only during or after a quest, start disabled, or are hostile on sight, so an always-on entry described someone who is not there: Captain Aquilius, Vigilant Tyranus, Dryston, Kaie, Weylin and the dog Vigilance (Markarth); Drahff, Gian the Fist, Hewnon Black-Skeever, Knjakr, Syndus, Vanryth Gatharian, Orini Dral and Sarthis Idren (Riften; Sarthis is covered by *Supply and Demand*); J'datharr (Windhelm); Pelagius the Mad, Gianna and Alexia Vici (Solitude); Maurice Jondrelle (Whiterun); Gelebros, Quaranir, Tandil and Velehk Sain (Winterhold); Arcturus (Falkreath). Brelas and Malborn moved to the Haafingar settlements pack (the Thalmor Embassy) and Orthus Endario to Windhelm, where the game places them.
- **Secrets are split by who knows.** Before, a town-scoped entry often stated the secret outright, so any citizen could tell the player who the vampire was. A secret is now two or more entries on one `knowledge_key`: the rumour for the town, the truth at a higher importance for the people the game shows to know it. 151 keys work this way. See [Secrets: split by who knows](#secrets-split-by-who-knows).
- **Quest packs rewritten from stage journals and dialogue.** 79 quest entries became 142, mostly from splitting each quest by who knows what. Several entries described the wrong errand for their quest ID: seven of the Riften favors (`FreeformRiften03`, `04`, `06`, `07`, `08`, `12`, `13`), and in Solitude *No News is Good News* (Angeline Morrard asking Captain Aldis about her daughter Fura), *Delivery* (Sorex Vinius's rum for Falk Firebeard) and *The Spiced Wine* (Evette San's spices held by Vittoria Vici for a tariff). *A Cornered Rat* and *The Cursed Tribe* were filed under Eastmarch; both happen in the Rift and moved to the Rift pack.
- **Endings that fail or branch are tested explicitly.** Fjotra's rescue (`T01` can end with her sold instead), Thorald Gray-Mane (`MS09` can fail), Vittoria Vici's wedding (`DB05`), Wuunferth and Calixto (`MS11`), Saadia and Kematu (`MS08`), Azura's Star (`DA01`). Housecarls and Thane titles gate on stage 25 of the hold's `Favor25x` quest, where the title is actually granted, Lydia on `MQ104 >= 160`, and Iona on `FreeformRiftenThane >= 200`.
- **Guard scoping fixed.** `GuardFactionMorthal` does not exist in the game, so 29 Morthal conditions never matched a guard. Morthal and Winterhold guards are matched with `CrimeFaction<Hold> and IsGuardFaction`; the other seven cities keep their real `GuardFaction<City>`.
- **Guards know their own post.** Village and camp entries are open to the guards the game actually places there, not to every guard of the hold, and to residents only where no guard is posted (Orc strongholds, roadside inns, mills, the Thalmor Embassy). Entries for the civil-war field commanders reached every guard in Skyrim through the army factions and now exclude members of other holds. Each condition was then evaluated against every placed NPC record: the only hold-pack entries a faction clause still opens to another hold's guards are General Tullius, Legate Rikke and Galmar Stone-Fist, on purpose. See [Guards know their own post](#guards-know-their-own-post).
- **Village people are known in their village.** Fifteen innkeepers, village heads and the like were open to their whole hold through `CrimeFaction<Hold>`. They are now scoped like their neighbours: Delphine reaches 18 named NPCs instead of 114. The hold-wide scope had also missed people who belong to the place but not to the hold's crime faction (Barknar in Ivarstead, Balagog gro-Nolob at the Nightgate Inn, and every Vigilant of Stendarr for Keeper Carcette); they now receive the entry.
- **Dungeons and mines sit in the hold they are physically in.** Hold was taken from the exterior cell the map marker stands in, not from the location's name. Morvunskar and Lost Knife Hideout moved to Eastmarch, Bonechill Passage to Falkreath Hold, Shrouded Grove to the Pale, Yngvild and Whistling Mine to Winterhold Hold, Forelhost to the Rift, Mor Khazgur Mine to the Reach, Dead Men's Respite to Hjaalmarch. That gave Winterhold Hold its first mine pack and left Haafingar's empty, so `_VKP - Mines of Haafingar` is gone. Dungeon packs: Eastmarch 14 -> 23, Winterhold Hold 11 -> 12, the Rift 17 -> 18, Haafingar 12 -> 11, the Reach 16 -> 15, Whiterun Hold 17 -> 15; the rest unchanged in count.
- **Directions come from map coordinates.** Every "north of X" in the dungeon and mine packs is computed from map-marker positions and given from the hold capital where that is the natural reference, otherwise from the nearest village.
- **Building layouts verified, flavour kept.** Layout entries were checked against the interior cells (who is placed there, what each cell connects to and what it contains) and invented rooms and residents removed. Buildings: Windhelm 11 -> 18, Falkreath 7 -> 10, Morthal 6 -> 9, Dawnstar 7 -> 13, Markarth 11 -> 18, Riften 19 -> 25; Solitude, Whiterun and Winterhold unchanged in count.
- **Orc Strongholds 5 -> 9.** Each stronghold's public description is separate from what only its own tribe knows (Largashbur's curse, the fate of Chief Mauhulakh's wives at Narzulbur).
- **`quest-stage-reference.csv` regenerated.** 111 quests, with the thresholds each entry now uses. The stage, journal and Complete Quest columns are read from the records and match the previous file for every quest that was already listed. The accepted/done and USSEP columns are carried over for those quests and left blank for the 32 new ones, because USSEP records were not part of this extraction.
- **How this pass was done, and what that means.** Claude extracted the records, cut them into about a hundred evidence slices, had each slice rewritten separately against the same brief, built every pack through the validator described under [Compatibility and scope](#compatibility-and-scope), and reviewed the result with targeted scans (secrets in publicly scoped text, every stage gate against its journal entry, every dropped entry traced to where it went) and by reading the quest packs in full. It was not a line-by-line human review of all 1,175 entries, and it has not had the per-entry UESP check that `_gaius` gave earlier versions.
- **Known gaps.** A few NPCs whose presence hangs on an enable marker rather than on a quest stage are described without a gate: Captain Aldis, Ravyn Imyan and Arnskar Ember-Master. Syndus and Vanryth Gatharian, who like Arnskar set up shop in the Ragged Flagon only as the Thieves Guild recovers, have no entry at all, because there is no single stage to gate them on. The Falkreath Hold settlements pack holds only Half-Moon Mill. The villagers of Helgen have no entries: they exist only for the opening.

### Quest text follow-up: hooks read as acceptance (2026-08-31)

Follow-up to the stage-gating pass below, from a user report of Markarth NPCs describing quests the player had not begun. That pass set each entry's first branch to the quest's first journal stage, on the assumption that a journal entry means the player has taken the job. Often it does not - the first journal entry is frequently the *hook* (a note pressed into your hand, a rumour overheard, a body found on the way through town), and acceptance is a stage or two later. Nine entries changed. Re-run the Bulk Importer in Replace mode after pulling.

- **The Forsworn Conspiracy fired on arrival in Markarth.** `MS01` stage 15 is "I've received a note from a man named Eltrys ... He wants me to meet him at the Shrine of Talos" - handed to the player during the market attack, which happens automatically on first entering the city. Acceptance is stage 20, "Eltrys has asked me to uncover evidence". Boundary moved 15 -> 20.
- **No One Escapes Cidhna Mine described the player as imprisoned before the quest started.** Not a threshold problem: the not-started branch itself read "{{ playerName }} has been thrown into Cidhna Mine", so every Markarth and Reach NPC said it from a fresh save, and had since the first commit. The branches now shift down one, and the not-started branch was rewritten rather than just moved: describing the mine and Madanach restated what `mine.reach.cidhna` and `reach.people.madanach` already tell the same TownMarkarthFaction NPCs, so it now carries only what those two do not - that the Silver-Bloods use the mine to make inconvenient people disappear, which is the hook for both Reach quests. The in-progress branch carries the imprisonment.
- **Five more entries were gated on a hook stage.** *Laid to Rest* 20 -> 30 (stage 20 is "the Jarl **might** pay me to investigate"; 30 is "the Jarl **has asked** me to"). *Waking Nightmare* 20 -> 25 (20 is overhearing two citizens; 25 is "I have agreed to assist him"), and its second boundary 30 -> 50, where Erandur actually reaches the inner sanctum. *In My Time of Need* 10 -> 25 (10 is only "a group of men calling themselves the Alik'r are looking for a Redguard woman" - which is what the not-started branch already says). *Ill Met by Moonlight* 10 -> 20 (10 is "there are stories in Falkreath"; 20 is meeting Sinding), second boundary 20 -> 50. *Pieces of the Past* 10 -> 13 (10 is Silus wanting to hire you; 13 is the job accepted).
- **Two entries still gated their first branch on `== 0`.** `MS11` has a silent stage 1 (quest running, murder not yet discovered) and `DA07`'s lowest stage is 5, also silent - both below their first journal stage, so a background stage counted as the player being involved.
- **Blood on the Ice gained a fifth branch.** Its first branch named Susanna the Wicked, whose murder is what starts the quest at stage 10 - so before the quest ran, NPCs described a killing that had not happened. The not-started branch is now the standing Butcher rumour with no victim named, and a new branch covers stages 10-59 (body found, the guard has asked for help) ahead of the Hjerim search at 60.
- **`get_quest_stage` semantics confirmed against a live game.** An unstarted quest returns `0`; an editor ID that does not resolve returns `-1`, which falls into the first branch - so a typo'd quest ID fails safe rather than announcing a quest complete.
- **Three more not-started branches restated a pack that already said it better.** A quest entry and the buildings/people/dungeon entry for the same subject are scoped to the same faction, so they arrive together and spend two slots on one fact. *Pieces of the Past* opened by describing Silus and his museum, which is `pale.people.silus`'s job; it now leads with the job on offer and what Dawnstar thinks of reassembling a Daedric dagger. *The Pale Lady* was strictly contained by `dungeon.pale.frostmere_crypt`; it now carries the rule that governs the spirit - she cannot be put down while the Pale Blade is out of its pedestal. *The Black Star* lost two sentences about the shrine and Aranea's visions, both already in `winterhold.people.aranea`, and keeps the Azura and Malyn Varen hook. The division of labour: the place and people packs own the standing description, the quest entry's not-started branch owns the hook.
- **The rest of the bundle was re-read for the same fault.** Of the 82 gated entries, no other first branch presupposes the player has begun, and every remaining `== 0` test sits on a quest whose lowest stage above zero is the point the job is genuinely offered.

### Quest stage-gating pass (2026-08-29)

Re-checked every `get_quest_stage(...)` call in the bundle against the actual `QUST` records read out of the plugin files, rather than against a save or from memory. 82 entries across the nine quest packs and the Whiterun dungeon pack reference 81 distinct quests; all 81 editor IDs resolve, and every stage number referenced exists as a real stage. 68 entries changed. Re-run the Bulk Importer in Replace mode after pulling.

- **The big one: quests that had not started were being described as finished.** 52 entries gated their "done" text on `get_quest_stage(...) == 0`, on the assumption that a non-zero stage means the player has begun the quest. It does not. Skyrim starts most freeform and favor quests in the background - stage 10 means the quest object is running and the job is available, stage 20 means the player accepted, 200 means done - so the `{% else %}` branch fired the moment the cell loaded. Every Riften freeform quest, the Markarth and Solitude deliveries and the Whiterun favors would tell an NPC the player had already done a job nobody had offered. Those entries now gate on the quest's real completion stage.
- **Thirteen multi-branch entries flipped to their "resolved" text mid-quest.** Worst cases: *Waking Nightmare* called the nightmares over at stage 60 of 200 (the player has just been told to follow Erandur to the laboratory); *The Wolf Queen Awakened* announced Potema destroyed at stage 50, when that stage is Falk handing over Styrr's key and she is not defeated until 100. Also corrected: *The House of Horrors*, *Blood on the Ice*, *No One Escapes Cidhna Mine*, *In My Time of Need*, *Laid to Rest*, *The Black Star*, *Ill Met by Moonlight*, *The Forsworn Conspiracy*, *A Daedra's Best Friend*, *Supply and Demand*, *The Whispering Door*.
- **Two entries pointed at the wrong quest entirely.** The Bleak Falls Barrow cleared/uncleared pair gated on `MQ102` (*Before the Storm*, carrying word of Helgen to Balgruuf) instead of `MQ103` (*Bleak Falls Barrow*); they now split on `MQ103` stage 80, where the Dragonstone is in hand. The Dustman's Cairn entry gated on `C00` (*Take Up Arms*) instead of `C01` (*Proving Honor*), and on stage 200 - which `C00` never reaches, since it tops out at 150. That condition was therefore always true and the entry never retired. It now uses `C01 < 200`.
- **The same three dungeon conditions were parenthesised.** They were written `is_in_faction(Town) or is_in_faction(Guard) and get_quest_stage(...) < N`, and `and` binds tighter than `or`, so the stage check only ever applied to the guard clause - every town-faction NPC received both the cleared and uncleared entries regardless of quest state.
- **Blood on the Ice gained a fourth branch.** `MS11` has two real endings, each flagged Complete Quest in the record: stage 100 (Wuunferth the Unliving accused early and jailed) and stage 250 (Calixto Corrium killed). The Calixto path runs 105-205, above the first ending's stage, so no single threshold covers both. The entry now tests `== 100` before the range. Tags gained `Wuunferth the Unliving` and `Jorleif`.
- **Baseline is vanilla + DLC records.** Values were cross-checked against vanilla + USSEP and against a large modded load order: 75 of 81 quests give identical boundaries in all three. USSEP moves three (`FreeformMarkarthE`, `FreeformMorthalA`, `FreeformWinterholdC`) and mods moved three more (`DA02`, `DA08`, `DB01`); in each case the vanilla value is the one that is correct under both, so the packs stay USSEP-optional.
- **New file: `quest-stage-reference.csv`** - per quest, the full stage list, which stages carry journal entries, which carry the Complete Quest flag, the derived accepted/done boundaries, and the branch thresholds each entry now uses. Regenerate this before any future quest-gating edit rather than working from memory.
- **Deliberate omissions.** The 52 two-branch entries did not gain new "in progress" prose - they now show their setup text until the quest actually completes, which is accurate but less specific than the three-branch quest entries. Writing a middle branch for each is a content pass, not a gating fix. `FreeformMorthalA` keeps `< 200` even though USSEP adds a Complete Quest flag at stage 10; that early-out is the "Falion is harmless" path, and gating on 10 would call the quest finished mid-investigation on vanilla. `DA02` uses stage 40, where the journal reads "she has made me her new champion", rather than the script-set flag at 50. `MS02` uses stage 100, the lower of its two endings, which is safe because everything still in progress sits at or below stage 80.

### Notable People completeness pass (2026-05-20)

Cross-checked every Notable People pack against the in-game `TownXFaction` membership (dumped via an xEdit Pascal script over the vanilla masters) and filled in the gaps the 2026-05-18 expansion missed. Same install workflow; re-run the Bulk Importer in Replace mode after pulling.

- **Seven entries added across three holds.**
  - **Dawnstar:** Alesan - the Redguard orphan who runs food and water out to the miners at Iron-Breaker and Quicksilver, HearthFires-adoptable. Pack 28 -> 29.
  - **Solitude:** Elenwen (Thalmor First Emissary at the Embassy, ran Ulfric's Great War interrogation), Pelagius the Mad (the dead Septim emperor whose fractured mind Sheogorath keeps in the sealed wing of the Blue Palace), Ma'zaka (the Khajiit who tends the Solitude Lighthouse). Pack 82 -> 85.
  - **Whiterun:** Thorald Gray-Mane (Fralia and Vignar's missing son, held by the Thalmor at Northwatch Keep - *Missing in Action*), Sickly Farmer and Wounded Soldier (the two patients on the healing altars at the Temple of Kynareth). Pack 77 -> 80.
- **Oengul surname fix (Windhelm).** The Stormcloak smith was written as "Oengul One-Eye" in display_name, content, and tags; the in-game FULL name is "Oengul War-Anvil". All three references corrected; entry count unchanged.
- **Deliberate skips.** Ten other `TownXFaction` members were left out after UESP lookup. Captain Metilius (Solitude), Terek (Whiterun), Benkum, Brond, Edorfin, Huki Seven-Swords, Liesl, and Sulvar the Steady (all Windhelm) are unused/cut content - the Windhelm arena, the Wheelhouse, and a Dragon Rising legion variant that didn't ship. Gadnor is a Saints & Seducers Creation Club body in Crystaldrift Cave, not a Solitude resident. Valie is a dead-from-start corpse in a tent at Alftand. Gemma Uriel is a Kynesgrove resident who never enters Windhelm despite the faction membership.

### Pack content updates (2026-05-18)

Several rounds of edits to the pack data itself. None of these change the install process; just re-run the Bulk Importer in Replace mode after pulling the new files and your existing packs will be swapped out.

- **Notable People rosters roughly tripled.** The Notable People packs originally had only the most prominent characters per city. Added the rest of each city's named residents: shopkeepers, smiths, mages, beggars, retired soldiers, mill workers, dockhands, minor court members, faction members, and so on. New counts: Dawnstar 28, Falkreath 31, Markarth 86, Morthal 18, Riften 96, Solitude 82, Whiterun 77, Windhelm 66, Winterhold 35. About 340 new people-entries across the bundle.
- **Expanded tags on every Notable People entry.** Previously the tags were almost all proper nouns (the character's name, their family, their building). Added concept tags so the SkyrimNet tag search can surface a character by topic. Example: the court mage now has `magic` as a tag, so asking "does anyone here know magic?" can pull them up. Common new tags include `governance`, `military`, `mining`, `hospitality`, `music`, `faith`, `worship`, `redemption`, `feud`, `rivalry`, `domestic`, `veteran`.
- **Expanded tags on every quest entry.** Quest entries used to be tagged only with the quest's own name plus a generic `quest` tag, which made tag search useless for quests. Replaced with topical tags: hold name, quest category (`assassination`, `delivery`, `investigation`, `fetch`, `maritime`, `ritual`, etc.), quest classification (`misc_quest`, `side_quest`, `dark_brotherhood`), and key NPCs involved. Now an NPC can be matched to a quest by what the quest is *about*, not just by its in-game title.
- **Faction-name cleanup.** Several condition_expr strings had a stray `@` prefix on faction names (e.g. `is_in_faction(actorUUID, "@ThievesGuildFaction")`). The `@` was a leftover marker from the conversion pipeline that wasn't supposed to ship. Those conditions would never fire because no faction is literally named `@ThievesGuildFaction`. Affected several Notable People packs (Riften and Solitude were the largest); now stripped clean.
- **Morthal mill tag scoping fix.** The Morthal Lumber Mill building entry had `Lami` and `Idgrod` listed as tags, which would cause it to inject any time those names came up even when the conversation had nothing to do with the mill. Removed; the mill entry now tags only on the mill itself and its actual owner Jorgen.

### Bulk Importer v1.2 (2026-05-18)

Critical safety fix. v1.1 could delete unrelated packs in Replace mode.

- Fix: pack-name lookup restricted to heading elements (`h1` to `h6`) so it no longer matches text in descriptions or tags.
- Fix: ancestor scope must contain exactly one Delete button. If zero or more than one, the importer aborts the delete for that entry and falls through to safe duplicate-creation.
- New: Replace mode now shows a dry-run list of every pack that would be deleted and requires a second confirmation before anything is deleted.
- New: import loop auto-accepts the post-import "Pack created" confirmation, so you don't have to click OK after every file.
- Default mode is now safe Add-as-duplicate (Cancel button); Replace mode is explicit opt-in.
- Documentation rewritten with beginner-friendly step-by-step install for both bookmarklet and userscript.

### Bulk Importer v1.1 (2026-05-17)

- New: Replace mode. Optionally deletes any pack with the same name before importing the new version.
- New: progress overlay with imported / replaced / failed counters.
- **Known bug, fixed in v1.2:** Replace mode could delete unrelated packs in rare DOM layouts. Do not use v1.1; upgrade to v1.2.

### Bulk Importer v1.0 (2026-05-17)

- Initial release.
- Folder picker (Chrome / Edge File System Access API), feeds each `.sknpack` through the existing **Import Pack** input.
- Two install paths: bookmarklet (drag to bookmarks bar) and Tampermonkey userscript (permanent button injected next to **Import Pack**).
- No replace functionality; duplicates were created with `(1)` suffix.

### Vanilla Knowledge Packs (initial release, 2026-05-18)

- 45 packs covering vanilla Skyrim + DLCs (~840 entries after the 2026-05-18 Notable People expansion).
- Categories: hold quest packs, city building layouts, Notable People, hold dungeons, hold mines, Orc Strongholds + Code of Malacath.
- Faction scoping per quest archetype: personal favors keyed on `actorName`, hold-public events on `Town`/`Guard` factions, guilds on the guild faction, court intrigue on individual court rosters, Orc strongholds on `CrimeFactionOrcs`.
- Stage-gated quest content via Inja templates against `get_quest_stage(...)` with `{{ playerName }}` interpolation.
- Faction names verified against the IntelEngine plugin's `factions.yaml` and the existing knowledge entry corpus.
- All prose AI-drafted under design direction, then reviewed and corrected against UESP by `_gaius`.

---

## Author and credits

Pack authored by `_gaius`.

Built on top of [SkyrimNet](https://goncalo22.github.io/SkyrimNet-GamePlugin/) by MinLL. SkyrimNet's knowledge pack format, Inja templating, and faction predicate functions are documented at the SkyrimNet docs site.

Lore, NPC details, quest beats, and faction names cross-referenced against the [Unofficial Elder Scrolls Pages (UESP)](https://en.uesp.net/wiki/Main_Page), the authoritative community resource for Elder Scrolls content. The AI-drafted prose was checked against UESP entries and corrected where it diverged from canon.

---

## How this was made

This bundle was built as a collaboration between `_gaius` and Claude (Anthropic's LLM, accessed through Cowork mode). Plain accounting of who did what, so anyone reading can judge the work for what it is.

### Design and direction (`_gaius`)

- Defined the scope: vanilla + DLCs only, every entry faction-scoped so it doesn't flood every NPC's prompt.
- Set the structural patterns the bundle follows: naming conventions, knowledge-key shape, per-category scope rules, pack naming, the workflow for exporting and importing into the SkyrimNet web UI.
- Identified the `.sknpack` format from existing SkyrimNet packs and defined what the conversion pipeline needed to produce.
- Reviewed every AI-authored entry against [UESP](https://en.uesp.net/wiki/Main_Page) and corrected the prose and faction references where the AI drift produced wrong names, wrong roles, wrong relationships, or non-canon details.
- Used Deepseek v4 Flash for targeted bulk edits across the pack files when sweeping changes were faster than per-entry hand-editing. Examples: normalizing faction-name strings across hundreds of entries, fixing prose patterns that repeated incorrectly, applying a consistent rewrite to a whole category at once. Anything Deepseek touched was then re-checked against UESP.
- Tested every iteration, caught failures (malformed templates, schema mismatches, duplicate-on-reimport behavior), and pushed corrections back.
- Made every editorial call. Drove every decision about what belongs in scope and what doesn't.

### Execution (Claude)

- Queried the running Skyrim's plugin (FormIDs, editor IDs, quest stage indices) to ground every entry in actual game data rather than guesses.
- Wrote the prose for the bundle's entries: building layouts, NPC bios, dungeon descriptions, mine summaries, multi-stage quest narratives.
- Applied the scoping rules to each entry: personal favors to `actorName` checks, hold-public events to `Town`/`Guard` factions, guild operations to guild faction, court intrigue to specific court rosters, Orc strongholds to `CrimeFactionOrcs`.
- Cross-verified faction names against the SkyrimNet faction registry and live entry corpus; corrected several initial guesses before final export.
- Wrote the conversion pipeline that wraps source data in the `.sknpack` schema.
- Wrote the Bulk Importer (bookmarklet + Tampermonkey userscript), including the replace-existing flow.
- Wrote this README and the install documentation.

### Process

Iterative: Claude proposed, `_gaius` reviewed, approved, redirected, or rewrote. Several rounds of test, catch failure, fix, re-test before the bundle was stable. The Bulk Importer itself came out of the test loop, because manually importing 45 files one at a time wasn't sustainable.

The structural scaffolding (faction scoping, stage gating, key naming) was designed deliberately and should hold. The prose was AI-authored under direction, then reviewed against UESP and corrected by `_gaius` where the model drifted. Anything still in the bundle that doesn't fit the world (a wrong faction name, a name spelling that doesn't match the in-game NPC, a quest stage threshold that misses by a few indices) is fair to flag, and easy to fix in the SkyrimNet pack editor.

---

## License

[MIT](LICENSE). Use, fork, redistribute, modify. Attribution appreciated but not required.
