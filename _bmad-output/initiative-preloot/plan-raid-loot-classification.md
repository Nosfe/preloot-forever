---
title: 'Raid loot classification: next round'
type: 'feature'
ticket: ''
created: '2026-12-11'
status: 'built'
baseline_revision: '810349c4de16e13a435e34ec0491ed744a8882e2'
route: 'full'
route_source: 'auto'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The raid loot import (gargul-preloot-forever `810349c4de16e13a435e34ec0491ed744a8882e2`) leaves defensive-only items and text-only trinkets without any spec, uses vanilla weapon skills that differ from WoW Forever, and gives the owner no way to check the result before importing.

**Approach:** Extend the rules in `src/raidloot.js` with the owner's decisions (2026-12-11) and add a preview file listing every item of the three raids with the specs it gets.

Owner decisions (2026-12-11):
- a. Preview: a separate Markdown file in the project, one table of every item with the specs it would get.
- b. Items with no offensive stat but defensive stats: ALT for every spec that can wear or wield them.
- c. Text-only effects (`equip_*`, `use_*`, `onhit_*` with no numeric offensive stat): classified from keywords; no keyword recognised → listed for manual handling.
- d. WoW Forever weapon skills: Rogue wields one-hand axes, Druid wields polearms. Enhancement does not dual wield, Hunter has no maces (unchanged).
- e. Nothing else.
- Hyjal tokens without `classes`: unchanged, listed for manual handling.

## Boundaries & Constraints

**Always:** defensive stats never decide between specs when an item has offensive stats; hit, crit and haste are one family shared by physical and spell specs; armour and weapon use by class first; Statut written is ALT; only missing items added and only empty Statut cells filled; one `applyBatch_` per run; summary lists items no spec gets. Order per item: numeric offensive stats → text keywords → defensive stats (all wearers) → manual.

**Never:** overwrite a filled Statut; change BiS import behaviour; fetch Wowhead; write a Gain; map tokens by name.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| DEFENSIVE_ONLY | Plate, stamina + defense | ALT for Guerrier ×3, Paladin ×3 | No error expected |
| RESIST_ONLY | Cloak, fire resistance | ALT for all 28 specs | No error expected |
| TEXT_SPELL | Trinket, `equip_1` "Increases damage and healing done by magical spells…" | Casters + healers + spell-power paladins | No error expected |
| TEXT_PHYS | Trinket, `use_1` "Increases attack power by 200…" | Physical specs | No error expected |
| TEXT_UNKNOWN | Trinket, `use_1` "Negates the next Knockback…" | Listed in the summary, not written | No error expected |
| TEXT_RELIC | Libram, text without keyword | Every Paladin spec (unchanged) | No error expected |
| NUMERIC_WINS | Trinket with `attack_power` and a spell text | Physical specs (text ignored) | No error expected |
| ROGUE_AXE | One-hand axe, agility | Voleur ×3 included | No error expected |
| DRUID_POLEARM | Polearm, agility | Druide félin/ours included | No error expected |

</frozen-after-approval>

## Code Map

- `D:/Repos/gargul-preloot-forever/tools/google_apps_script/src/raidloot.js` -- `RAID_LOOT_WEAPONS` (add `axe:1h` to Voleur, `polearm` to Druide); `raidLootFamilies_` (numeric only today); `raidLootSpecs_` (`byClassOnly` for tokens and stat-less relics; add text and defensive fallbacks); `raidLootSuits_`; `fetchRaidLootLists_` (`skipped`); `raidLootStatFamily_`.
- `D:/Repos/gargul-preloot-forever/tools/google_apps_script/src/bisimport.js` -- `buildItemListRequests_` and `BIS_IMPORT_SLOTS`: reuse, do not change.
- `D:/Repos/gargul-preloot-forever/tools/google_apps_script/src/schema.js` -- `SPEC_COLUMNS`, `ITEM_SLOTS`.
- `D:/Repos/gargul-preloot-forever/tools/google_apps_script/tests/raid-loot.html` -- 17 assertions; Rogue/Druid expectations in items 1, 4, 10 change with decision d.
- `D:/Repos/gargul-preloot-forever/tools/google_apps_script/README.md` -- import row in the Configuration table.
- wowtbc.gg: `https://wowtbc.gg/page-data/warcraftforever/loot-tables/raids/{hyjal-summit|barrow-deeps|onyxia-s-lair}/page-data.json`; `loot[0].bosses[].{name,items}`, `gearData[]`. Defensive keys seen: `stamina`, `*_resistance`, `defense`, `dodge`, `parry`, `block_rating`, `block_value`, `hp5`, `special_stats.armor|block`.

## Tasks & Acceptance

**Execution:**
- [x] `src/raidloot.js` -- weapon skills per decision d; `raidLootTextFamilies_(info)` mapping effect text to families (spell damage and healing → `spell`; spell/magical damage → `dmg`; `<school>` spell damage → `school:<x>`; healing → `heal`; attack power, strength, agility → `phys`; intellect → `int`; mana per 5 / restores mana → `mp5`; critical strike, hit, haste, attack/casting speed → `generic`), used only when numeric families are empty; defensive fallback (any defensive key → every spec that can use it) after text; keep stat-less relics by class; expose a pure `classifyRaidLoot_(pages)` used by both the import and the preview -- one source of rules.
- [x] `tools/google_apps_script/scripts/raid-loot-preview.js` -- Node script: loads `schema.js`, `bisimport.js`, `raidloot.js` in a VM context, fetches the three pages, writes the preview -- runnable again after each rule change.
- [x] `tools/google_apps_script/raid-loot-preview.md` -- generated: per raid and boss, rows `ID | Objet | Emplacement | Type | Spés (ALT)` with a "par classe" shorthand when every spec of a class gets it, then a "À attribuer à la main" section.
- [x] `tests/raid-loot.html` -- update d expectations; add the matrix cases.
- [x] `README.md` -- import row: defensive and text rules; preview script line in Tests or Configuration.

**Acceptance Criteria:**
- Given the three live pages, when the preview script runs, then every boss item appears once either in a table row or in the manual section.
- Given the same pages, when the import runs in the workbook, then the specs written match the preview.

## Implementation Notes

- 2026-12-11: `raidLootClassify_(info)` returns `{ slot, labels, rule, reason }`; `classifyRaidLoot_(pages)` (pages already checked by `raidLootPageContext_`) feeds both `fetchRaidLootLists_` and the preview. Relics without numeric offensive stats stay by class and skip the text step (TEXT_RELIC).
- Keyword choices beyond the list: "healing received" is not healing (Seed of Eternity falls to its defensive stats); "harmful spell cast" counts as spell damage; a "hit chance … against you" is not hit.
- Decision d leaves items 4 and 10 of the test page unchanged (Rogues and Druids already got them); item 1 and the new ROGUE_AXE / DRUID_POLEARM cases carry it.
- Live run: 225 items, 222 with specs, 3 manual (Featherstorm Longbow, Deathbringer, Vis'kag: proc text only, no stat). No Hyjal token lacks `classes` today.

- 2026-12-11, after build (owner request, outside the workflow): `RAID_LOOT_OVERRIDES` in `raidloot.js` fixes the specs of five items by ID before any rule (preview rule `choix`): Featherstorm Longbow → Chasseur ×3; Deathbringer and Vis'kag the Bloodletter → Guerrier Fureur, Voleur ×3; Old Gloomlurker Eye → caster DPS specs; Seed of Eternity → the three tanks. Tests: override wins, every override names an existing spec column (raid-loot PASS 31, bis-import PASS 19). Preview: 225 items, 225 with specs, 0 manual.

- 2026-12-11, after build (owner request, outside the workflow): `RAID_LOOT_NO_TWO_HAND = ['Guerrier Fureur']` — Fury gets no two-hand weapon (gargul-preloot-forever `f540b8c`; Dreampiercer, Wyr'raendor, Halberd of Regret, Abysswalker Greathammer lose Fury). `RAID_LOOT_NO_ONE_HAND = ['Guerrier Armes']` with `raidLootIsOneHandWeapon_` — Arms gets no one-hand, main-hand or off-hand weapon, shields and held-in-off-hand items unaffected (`7bb3f48`; nine weapons lose Arms). Both filters apply with class usability, before any stat rule; owner overrides bypass them. Tests PASS (raid-loot 31, bis-import 19, story-4-1 31); preview 225 items, 0 manual; pushed with clasp.

- 2026-12-11, after the first import in the workbook (owner, outside the workflow): decision b renegotiated — items with no offensive stat (numeric or text) now go to the **tank** specs that can use them, not to every wearer (gargul-preloot-forever `4226e42`). Triggered by Barrow Bastion (defensive shield) reaching the Shamans. The DEFENSIVE_ONLY and RESIST_ONLY matrix rows above are superseded: plate → Guerrier Protection, Paladin Protection; resistance cloak → the three tanks. Owner kept the hit/crit/haste rule as is (Crystalline Rampart stays with Chaman Amélioration). Live defensive items now: Basaltus' Seal, Ring of Binding, Barrow Bastion, Deceit. Tests PASS (raid-loot 31, bis-import 19, story-4-1 31).

- 2026-12-11 (owner, outside the workflow): Chaman Amélioration uses two-hand weapons only — added to `RAID_LOOT_NO_ONE_HAND`, and new `RAID_LOOT_NO_OFF_HAND` excludes every off-hand item (shields, off-hand weapons, held-in-off-hand) (gargul-preloot-forever `6c5ebf3`). Six items lose Enhancement: Eskhandar's Right Claw, Stormwraith's Talon, Dreadmire Hatchet, Secare'alas, Deepscar Knucklebreaker, Crystalline Rampart. Tests PASS (raid-loot 32, bis-import 19, story-4-1 31).

- 2026-12-11 (owner, outside the workflow): a weapon (sword, axe, mace, dagger, fist, polearm, staff, bow, gun, crossbow, thrown) whose offensive families hold no caster family (int, mp5, spell, dmg, heal, school) also gets `phys` (`raidLootWeaponFamilies_`, numeric and text paths) (gargul-preloot-forever `b0999a5`). Triggered by Secare'alas (dagger, hit only) reaching casters; it now goes to physical dagger users. wowtbc.gg added 25 items since the morning: preview 250 items, 0 manual. Tests PASS (raid-loot 34, bis-import 19, story-4-1 31).

- 2026-12-11 (owner, outside the workflow): the Boundary "defensive stats never classify" is renegotiated for tanks — an item with offensive stats (numeric or text) goes to a tank spec only if it also has a tank stat: defense, dodge, parry, block rating/value or a shield's block; stamina alone is not one (`raidLootHasTankStat_`). Mixed items (offensive + tank stat) still go to the physical DPS too. Defensive-only items unchanged (tanks). (gargul-preloot-forever `d7b3a9c`.) 127 items change in the preview, 29 offensive items keep the tanks (all with a tank stat). Tests PASS (raid-loot 34, bis-import 19, story-4-1 31).

- 2026-12-11 (owner, outside the workflow): an item with strength or agility and a tank stat but no DPS stat (attack power, hit, crit, haste, expertise — expertise counts, owner's answer) no longer goes to specs that want physical stats; tanks only (`raidLootHasDpsStat_`). (gargul-preloot-forever `d59335f`.) 15 items become tank-only (Ironoak Breastplate, Dreambound Husk, Chillhowl's Dominion…). Roostkeeper's Visage and Greatbear Legguards keep the DPS through their expertise. Tests PASS (raid-loot 36, bis-import 19, story-4-1 31).

- 2026-12-11 (owner correction): expertise is not a DPS stat for the tank-only rule — the earlier "expertise counts" answer contradicted the owner's own example (Roostkeeper's Visage, tank only). (gargul-preloot-forever `25ace88`.) Roostkeeper's Visage, Greatbear Legguards, Leggings of Forgotten Duty, Helm of the Unbreakable become tank-only. Tests PASS (raid-loot 36, bis-import 19, story-4-1 31).

- 2026-12-11 (owner, outside the workflow): the Boundary "Statut written is ALT" is renegotiated for set tokens — tokens are written as CLASS_BOUND (`RAID_LOOT_TOKEN_STATUT`), every other item stays ALT; the preview marks them **CLASS_BOUND**. (gargul-preloot-forever `fc134bd`.) 12 live tokens (Helm, Pauldrons, Chestguard, Boots × Harbinger/Sentinel/Warden). Tests PASS (raid-loot 37, bis-import 19, story-4-1 31).

- 2026-12-11 (owner, outside the workflow): healers and caster DPS are split. Spell power with damage equal to healing (`spell_power`) is a caster stat and no longer goes to healers; healers need a healing figure above damage (Venomclasp Gauntlets: healers; Thunderwake Handguards: no healers). (gargul-preloot-forever `3a63e6f`.) 30 items lose the healers. Tests PASS (raid-loot 38, bis-import 19, story-4-1 31). Items with only Int, Spirit, mp5 or hit/crit stay shared (owner: distribution OK).

- 2026-12-11 (owner, outside the workflow): when an item's numeric offensive stats are only hit, crit or haste, its effect text families are added (gargul-preloot-forever `c2884d7`). Prism of Duality (hit + "harmful spellcast") now goes to caster DPS and spell-power paladins/shamans only, no healers, no physical. Only item changed in the preview. Tests PASS (raid-loot 39, bis-import 19, story-4-1 31).

- 2026-12-11 (owner, outside the workflow): an item with a spell family (spell, dmg, heal, school) goes to the Melee DPS specs only if it has strength or agility, numeric or in its text (`raidLootHasStrengthOrAgility_`); otherwise it is a caster item. Paladin Vindicte and Chaman Amélioration lose the caster items (Thunderwake Handguards → Chaman Élémentaire only). (gargul-preloot-forever `78b97a2`.) 46 items change in the preview. Tests PASS (raid-loot 42, bis-import 19, story-4-1 31).

- 2026-12-11 (owner, outside the workflow): Hunters do not use thrown weapons — `thrown` removed from `RAID_LOOT_WEAPONS.Chasseur` (gargul-preloot-forever `ced187f`). Wraithfang Knives and Dragonslayer's Javelin lose the Hunters. Rescan of wowtbc.gg the same day: 250 items (Hyjal 178, Barrow Deeps 53, Onyxia 19), all imported; six Wowhead Hyjal items and three Barrow Deeps bosses are not published on wowtbc.gg yet. Tests PASS (raid-loot 44, bis-import 19, story-4-1 31).

- 2026-12-11 (owner report: no caster staff in the workbook): items listing `spell_damage` and `spell_healing` separately with equal values were read as dmg + heal, so healers took them and casters excluded them. Equal values now count as plain spell power (`spell`), a caster stat; healing above damage stays a healer stat (gargul-preloot-forever `1370571`). Six weapons move from healers to casters: Soulrip Staff, Key to the Kingdom, Dream's Divide, Eventide Blade, Bandalar's Grasp, The Tangleclaw. Tests PASS (raid-loot 45, bis-import 19, story-4-1 31).

- 2026-12-11 (owner, after a full pass on the 250 items): (1) Intellect without a physical stat (strength, agility, attack power) no longer goes to the Melee DPS specs nor to Hunters — Wildkeeper's Cord, Hood of Twisted Renewal, Summitrider Footpads; (2) an item with physical and caster stats that suits nobody as a whole goes to the specs of each part — Gharalis' Nightmare (attack power and spell damage vs undead) now reaches physical specs and casters, no healers; it was the only item left to assign by hand. (3) Eskhandar's Pelt and Collar (hit/crit only) stay broad, owner OK. (gargul-preloot-forever `4041589`.) Preview: 250 items, 0 manual. Tests PASS (raid-loot 48, bis-import 19, story-4-1 31).

## Plan Change Log

## Review Triage Log

Pass 1 (quick lens), 2026-12-11 — high 0, medium 1, low 3, false 0, maybe-false 0; 1 rejected (low).

| Finding | Verdict | Route | Evidence / action |
|---|---|---|---|
| "attack speed" → `generic` puts a melee fist weapon on caster/healer specs | medium | patch | `raidloot.js:333`; live Eskhandar's Right Claw goes to Resto/Élém Shamans, Resto/Balance Druids. Attack speed is physical, casting speed spell: move to `phys` / `spell`. |
| `\bcritical strike\b` misses "critical strikes" | low | patch | `raidloot.js:333`; trailing `\b` fails before "s". Direct correction `strikes?`. |
| Families suiting no wearer go to manual, skipping the defensive step | low | rejected | No live item; e.g. plate with a Shadow-spell text is a caster item on plate, manual handling is acceptable; fix adds a branch. |
| `raidLootSpecs_` dead code with changed signature | low | patch | Grep: only its definition. Delete. |
| TEXT_SPELL test compares item 16 to item 2's output | low | patch | `tests/raid-loot.html`; replace with the explicit list. |

## Design Notes

Text keywords are English (wowtbc.gg text). Match case-insensitively and most specific first: "damage and healing" before "healing" and "damage"; "<school> spells" before generic spell damage. A text item then goes through `raidLootSuits_` like a numeric one, so want/exclude per spec still apply.

## Verification

**Commands:**
- Headless Edge `--dump-dom` on `tests/raid-loot.html`, `tests/bis-import.html`, `tests/test-data.html` -- expected: `PASS: <n> assertions` each.
- `node tools/google_apps_script/scripts/raid-loot-preview.js` -- expected: writes `raid-loot-preview.md`, prints item and manual counts (about 225 items in total).
