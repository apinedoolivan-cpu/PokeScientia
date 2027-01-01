# Pokescientia — Data Strategy

**Version 1.40 — approved 2027-01-02** · Owner: @Alex

## Document status

Version 1.40, approved. Defines where every piece of data comes from, under which license, how it is kept current, and the risks. Research done on 2026-11-04; source versions checked that day are listed in [Sources](#sources).

- Decisions (`D#`) and requirements (`R#`) live in [`01-vision-and-requirements.md`](01-vision-and-requirements.md); feature IDs (`DAT-F05`…) in [`02-functional-modules.md`](02-functional-modules.md).
- Proposals DS-1 to DS-9 were reviewed and approved on 2026-11-04 (some revised). Section 14 maps each one to its decision (`D35`–`D44`).
- How the pipeline is built (scripts, folders, schedules) belongs to the architecture doc. This document covers **what** comes from **where**.
- Version 1.5 adds PokéPaste (D95) as an external service for importing and exporting teams. It is not a data source: it carries the user's own teams, only when the user asks.
- Version 1.7 adds official tournaments for the CIRCUS (D104), in section 15: hand-curated results and team lists, and videos embedded from Pokémon's YouTube channel.
- Version 1.11 adds revealed Pokémon for the upcoming-generation page (D118), in section 19, and a risk for a new generation.
- Version 1.12 adds the CIRCUS draft (D120) to browser storage, in section 10.
- Version 1.13 adds the user's marks in the BIBLIOTHECA (D121) to browser storage, in section 10.
- Version 1.14 adds the formation definitions (DAT-F21, D125) to our own texts in section 16, and teams' versions, families and game plans (D124, D126) to browser storage in section 10.
- Version 1.15 adds the match board's current match (D130) to browser storage, in section 10.
- Version 1.16 adds the learning path's beginner texts (D131) to the fundamentals texts, the formation pages' written part (D132) to the formation definitions, and past regulations (D133) as a use of the usage history.
- Version 1.17 adds the CIRCUS's watched marks (D135) to browser storage, and the upcoming events and their check dates, from the official calendar only (D136), to the tournaments file.
- Version 1.18 adds the curiosities and the Grand Quiz's questions written on them (DAT-F22, D144, D173) to our own texts, and AENIGMA's scores, streaks and daily progress (D143, D145) to browser storage.
- Version 1.40 adds Mew's rarest facts (DAT-F29, D196), in section 20.
- Version 1.39 adds PokéConexión's prepared boards (DAT-F28, D191), in section 20.
- Version 1.38 drops colour from AENIGMA's games and with it the regional forms' hand-written colours (D190), in section 20.
- Version 1.37 adds how the riddles' entries are cleaned and compared (DAT-F26, D187), in section 20.
- Version 1.36 adds PokéConexión's catalogue of groups (DAT-F28, D184), in section 20.
- Version 1.35 adds the regional forms' colours for AENIGMA (DAT-F27, D182), in section 20, and that silhouettes come from the linked artwork.
- Version 1.34 adds the Pokédex entries for AENIGMA's riddles (DAT-F26, D179), in sections 1 and 20.
- Version 1.33 adds, in section 8, how LEGIO's «Sugerir equipo» uses the teammates statistics (D176).
- Version 1.32 adds, in section 21, that the Grand Quiz reads the World Champions file for its World Championship questions (D174).
- Version 1.31 turns the Grand Quiz bank into the curiosities file, which also feeds the BIBLIOTHECA's book of curiosities (DAT-F22, D173).
- Version 1.30 adds, in section 15, that no spreads are recorded for CIRCUS teams (D171).
- Version 1.29 adds, in sections 15 and 21, the World Championship finals covered on their own for the CIRCUS's playlist (D169), and removes a wrong 2022 example (`calyrex-shadow`).
- Version 1.28 adds, in section 3, the Generation 9 singles tier, read for LEGIO's Smogon tier filter (D167).
- Version 1.26 adds, in section 3, each Pokémon's best Smogon tier in any generation (D164), read from the same per-generation tier data.
- Version 1.25 adds, in section 21, how battle-only forms share a win with the form they come from (D163).
- Version 1.24 adds the World Champions list for the BIBLIOTHECA's laurel (D162), in section 21, which also becomes the CIRCUS's source for World Championships winners.
- Version 1.23 adds the Pokémon Mystery Dungeon portraits for the users' avatars (D160), in section 20, with their credits (section 12) and the avatar choice in browser storage (section 10); and Delphox's reading (D161), scored from base stats, types and PokéAPI's colour and shape, with its question pool among our own texts (section 16).
- Version 1.22 corrects section 9: the COLOSSEUM's engine needs no generation 9 fallback, since the Champions mod inherits it (engine spike, Q75).
- Version 1.21 moves the AI assistant and AENIGMA to Phase 6 and the FORUM to Phase 7 (D157, D158); section 11 no longer calls the assistant deferred.
- Version 1.20 records Regulation Set M-D as current (section 1) and adds, in section 6, how a new regulation is noticed (D156).
- Version 1.19 adds, in section 9, how the calculator handles Pokémon, moves, abilities and items outside Champions (D154).
- Version 1.4 moves the AI assistant to Phase 7 (D86). What users write in the FORUM (Phase 6) is not game data: its storage and legal handling are specified with Phase 6 (Q86).

## Summary

| Need | Source | License | Decision |
| --- | --- | --- | --- |
| Game mechanics: Pokémon, forms, stats, abilities, moves, battle items, learnsets, formats | Pokémon Showdown data, through the `@pkmn/dex` and `@pkmn/mods` packages | MIT | D36 |
| Spanish and English names, descriptions, evolution conditions, Pokédex numbers, the full item list with categories | PokéAPI raw data (CSV files in its GitHub repository) | BSD-style | D36 |
| Current game and regulation | Pokémon Champions, Regulation Set M-D, from Showdown's Champions data | MIT | D35, D38, D39 |
| Images | PokéAPI sprites repository, linked through `raw.githubusercontent.com` | Images © The Pokémon Company; repository CC0 | D40 |
| Usage statistics (Phase 3) | Smogon's monthly statistics for Showdown's Champions VGC ladder | Aggregated stats: public domain | D41 |
| Damage calculator (Phase 3) | `@smogon/calc` as the engine; our own calculator experience on top | MIT | D42 |
| Users' avatars (Phase 1) | PMDCollab's SpriteCollab repository (Pokémon Mystery Dungeon portraits), linked through `raw.githubusercontent.com` | Fan-made portraits CC BY-NC 4.0, credited per artist; the games' own portraits © their owners | D160 |
| Browser storage (Phase 2) | localStorage for preferences, IndexedDB through Dexie for teams | Dexie: Apache-2.0 | D43 |
| Official VGC tournaments (Phase 3): events, team lists, top players, videos | Hand-curated from official results (Play! Pokémon, RK9), cross-checked with community sources; videos embedded from Pokémon's official YouTube channel | Facts, credited; videos under YouTube's terms, never copied | D104 |
| World Champions (Phase 1): each VGC World Championships' Masters winner and winning team | Hand-curated from official results, cross-checked with community records | Facts; no license published | D162 |
| Pokédex entries for AENIGMA's riddles (Phase 6) | PokéAPI raw data (`pokemon_species_flavor_text.csv`) | Official game text, © Nintendo, Creatures Inc., GAME FREAK inc. | D179 |

## 1. The current competitive context (Q22)

Official VGC moved from Scarlet and Violet to **Pokémon Champions** in 2026. Champions launched on April 8, 2026 (Switch; mobile on June 17), and Play! Pokémon uses it for official events from May 2026 ([Wikipedia](https://en.wikipedia.org/wiki/Pok%C3%A9mon_Champions)).

| Regulation | Dates | Notes |
| --- | --- | --- |
| M-A | April 8 – June 17 | First Champions set |
| M-B | June 17 – September 9 | |
| M-C | September 9 – December 2 | Adds Pokémon and six Mega Evolutions, including new "Z" Megas ([The Pokémon Company press release](https://asia-press.portal-pokemon.com/press-release/pokemon-champions_20260830/), [Victory Road](https://victoryroad.pro/champions-regulations/)) |
| **M-D** | **December 2, 2026 – March 3, 2027** | Current. Adds 24 Pokémon and four Mega Evolutions (Latias, Latios, Heatran, Tatsugiri); every Pokémon legal before stays legal ([Bulbapedia](https://bulbapedia.bulbagarden.net/wiki/Regulation_Set_M-D); checked 2026-12-09). In Showdown's data from `@pkmn/mods` 0.11.2 (2026-12-06) |

**Format rules** (Showdown's in-game "Flat Rules" for Champions): doubles, bring 6 and pick 4, level 50, species clause, item clause, no Mythical or Restricted Legendary Pokémon, open team sheets.

**Mechanics that change the team builder (STR-F02):**

| Mechanic | Champions | Earlier games |
| --- | --- | --- |
| Stat investment | **Stat Points**: 66 per Pokémon, at most 32 per stat; each point adds 1 to the stat at level 50 | EVs (510 total, 252 per stat) |
| IVs | Fixed at 31; not shown | 0–31 per stat |
| Natures | Kept (called Stat Alignments; 21 options) | 25 natures |
| Battle gimmick | **Mega Evolution**, one per battle, with Mega Stones | Terastallization (Scarlet and Violet) |

Sources: [Champsdex guide](https://champsdex.com/posts/pokemon-champions-ev-iv-stats-guide-2026/); confirmed in Showdown's code, whose Champions validator requires all IVs at 31 and rejects more than 32 Stat Points in a stat. Terastallization is not active in M-C and may arrive in a later set.

**DS-3 (revised in review), approved as D38: both stat systems, chosen per team.**

- Each team chooses its stat system: **Stat Points** (Champions: 66 total, at most 32 per stat, IVs fixed at 31) or **EVs and IVs** (earlier games: 510 total, at most 252 per stat, IVs 0–31). New teams use Stat Points. The choice is independent of the team format (D32).
- All teams use natures and level 50.
- A **converter** shows any spread in both systems. At level 50 with IVs at 31, the first Stat Point equals 4 EVs and each further point equals 8 EVs, so `EVs = 8 × SP − 4` (for SP ≥ 1). This follows Showdown's Champions stat formula.
  - Stat Points to EVs is always exact.
  - EVs to Stat Points is exact for most spreads. It warns when an IV is not 31, and when the converted total goes over 66, asking which stat to trim.
- Damage is always calculated with the current game's mechanics (Champions). EV-based stats are calculated with the classic formula, which at level 50 gives the same stats as the equivalent Stat Points.

## 2. Sources evaluated (Q1)

| Source | What it provides | Strengths | Weaknesses |
| --- | --- | --- | --- |
| **Pokémon Showdown data** (`@pkmn/dex`, `@pkmn/mods`, v0.10.13, updated 2026-11-03) | Species, forms, base stats, types, abilities, moves (target, priority, flags), battle items, learnsets of every generation, formats and legality, a Champions mod | Exactly the mechanics competitive tools use; IDs match Showdown team texts and `@smogon/calc`; Champions support (current and previous regulation); MIT | English only; few encyclopedic details |
| **PokéAPI** (raw CSV in GitHub repo, updated 2026-11-02) | Names and descriptions in many languages, evolution chains and conditions, Pokédex numbers, generations, item categories and flags, learnsets per game (including a Champions version group) | Spanish names for all 1,025 species and 919 moves; downloadable files, no API calls needed; BSD-style license | Newest entries lack Spanish; item "holdable" flags incomplete (Mega Stones not flagged); mechanics less detailed |

Neither source is enough alone: Showdown has the mechanics but no Spanish; PokéAPI has Spanish but weaker mechanics. This confirms the "mix of sources" in D18.

**DS-1, approved as D36: one master per kind of data.** Each field comes from exactly one source, so the two never disagree silently.

| Data (feature) | Master | Other source used for |
| --- | --- | --- |
| Pokémon and forms: types, base stats, abilities, weight (DAT-F01) | Showdown | — |
| Pokémon: Pokédex number, generation, height, evolution chain and conditions (DAT-F01) | PokéAPI | — |
| Names and descriptions, Spanish and English (DAT-F01–F04) | PokéAPI | Showdown English names as fallback |
| Moves: type, category, power, accuracy, PP, priority, target, flags (DAT-F02) | Showdown | — |
| Abilities (DAT-F03) | Showdown | — |
| Items: which items appear and their category (DAT-F04) | PokéAPI (every item, D100) | Showdown marks the battle items and gives their battle data (D100, D101) |
| Items: availability in the current game, Mega form, species-specific holder (DAT-F04) | Showdown Champions mod | — |
| Learnsets (DAT-F05) | Showdown | — |
| Type chart (DAT-F06) | Showdown | — |
| Legality and format rules (DAT-F08) | Showdown Champions mod | Hand-maintained regulation file for name and dates |
| Smogon tiers: Champions singles, National Dex, Doubles, Generation 9 singles, best tier ever (DAT-F14, D164, D167) | Showdown (`tier` in the Champions mod, `natDexTier`, `tier` and `doublesTier` of each generation, through `@pkmn/dex`'s `forGen`) | — |
| VGC usage history (DAT-F15, Phase 3) | Smogon's statistics archive | — |
| Search index (DAT-F10) | Built from the above | — |

**Items (D100, D101).** Checked on 2026-11-21 in `@pkmn/dex` and `@pkmn/mods` (0.10.13 and 0.11.0 give the same counts):

| | Count |
| --- | --- |
| Items in PokéAPI's data (2026-11-04) | 2,223 (2,218 with a Spanish name) |
| Items in Showdown's data (battle items) | 587 |
| Available in Champions (no `isNonstandard` flag in the Champions mod) | 166 |
| Marked `Past` (earlier games only) | 408 |
| Other flags (`Future`, `Legends`, `CAP`, `Unobtainable`) | 13 |

- A **battle item** is an item present in Showdown's data. PokéAPI's "holdable" flag is not used to decide it, because it is incomplete (Mega Stones are not flagged).
- Showdown's data includes Poké Balls (marked `Past` in Champions); they still count as battle items and get the full page.
- Spanish descriptions are less complete than names, so more item pages fall back to English, marked (X-02, D44). The build report lists every fallback.
- Showdown's Champions data says whether an item is available **now**, not since which regulation, and its count (166) is higher than the 117 items third-party sites listed for M-A. The difference may be the items added in M-B and M-C, or Mega Stones in the game but not in the current regulation. Both are checked in Q93.

PokéAPI is used through its **raw data files**, never through the live API, so its fair-use limits don't apply and builds don't depend on its servers.

## 3. Identifiers and mapping

The two sources name things differently. For example, Showdown uses `ninetalesalola` and PokéAPI uses `ninetales-alola`.

**DS-2, approved as D37: public IDs follow PokéAPI's hyphenated style** (`ninetales-alola`, `fake-out`, `sitrus-berry`). They are readable in URLs (D17) and match the image file names. Each entity also stores its Showdown ID internally, for team import and export and for the calculator.

The pipeline matches the two sources automatically by comparing names without hyphens or spaces, plus a small **hand-maintained mapping file** for the exceptions. Any entity that can't be matched stops the build with a clear message, so nothing is lost silently.

IDs are treated as opaque text everywhere (architecture guideline, see parked idea P1).

## 4. Languages (D2, X-02)

Spanish coverage in PokéAPI on 2026-11-04:

| Entity | Total | With Spanish name |
| --- | --- | --- |
| Species | 1,025 | 1,025 |
| Moves | 919 | 919 |
| Abilities | 314 | 311 |
| Items | 2,223 | 2,218 |

Descriptions are less complete (for example, 826 moves have a Spanish description). The gaps are mostly the newest content: for example, the Champions ability Aura Guard and the form Mega Absol Z exist only in English.

**DS-9, approved as D44: Spanish overrides file.** A small hand-maintained file supplies official Spanish names missing from PokéAPI. Anything still missing falls back to English, marked as such (X-02). The build reports every fallback, so the list of gaps is always visible.

## 5. Learnsets and team formats (D32)

D32 needs two things: every move a Pokémon has ever learned, and whether each move is available in the current game.

- **Every game:** Showdown's learnsets list each move with codes per generation and method (for example `9M` = generation 9 by TM, `8L` = generation 8 by level). The pipeline keeps the generations and methods.
- **Current game:** Showdown's Champions mod has its own learnsets (about 260 species) and legality data (about 350 species and forms usable in Champions). A move is "available in the current game" when it appears in the Champions learnset.

**DS-4, approved as D39:** learnset detail is kept **per generation**, not per individual game. That is enough for "learned in any game" and "available now", and it keeps the data smaller. PokéAPI also offers per-game learnsets if more detail is ever wanted.

## 6. Keeping up with regulations (R17)

The current set, M-D, runs from December 2, 2026 to March 3, 2027. No update has been needed yet: the pipeline doesn't exist (M0.9). Updating is a data task, not a code change:

1. Update `@pkmn/dex` and `@pkmn/mods` to a version that includes the new regulation. So far Showdown has added each Champions regulation within days: M-B, M-C and M-D are all in its data (M-D in `@pkmn/mods` 0.11.2, published four days after it began).
2. Edit the regulation file: name, dates, Showdown format ID.
3. Run the pipeline by hand (D18) and check its report.
4. In Phase 3, usage statistics for the new format appear after its first full month.

Package versions and the PokéAPI commit are pinned, so the same inputs always give the same output (DAT acceptance criteria).

**Noticing the change (D156).** The source keeps up; the risk is not noticing. Two safeguards, both free: a **weekly scheduled CI job** compares the newest Champions VGC format in the latest `@pkmn/mods` with the regulation file's format ID and fails when a newer one exists, so GitHub's email is the reminder; and the regulation file keeps the **end date**, after which the site says the regulation may have changed and the data is pending. Free teams don't depend on either (D154).

## 7. Images (Q23)

| Image set (PokéAPI sprites repository) | Looks like | Used for |
| --- | --- | --- |
| Official artwork (about 1,540, including forms) | Large, high-quality illustrations | Pokédex entry header, presenters, academy entrance; Noctowl from the shiny set (`official-artwork/shiny/164.png`, D166) |
| Default sprites | Small 96×96 in-game sprites | Lists, search results, team slots: light and fast |
| Animated battle sprites, **front and back** (about 1,470 each) | Animated images | Battle stage, COLOSSEUM (Phase 4): front for the opponent, back for your side |
| HOME renders | 3D-style renders, with shiny and female variants | Optional alternative to artwork |
| Per-game sprites | Sprites from each generation's games | Possible future entry section (R16) |
| Item sprites and type icons | Small icons | Item lists, type badges |
| Dream World | Vector art, older generations only | Not used |

**DS-5, approved as D40: link images from PokéAPI's repository through `raw.githubusercontent.com`, pinned to a commit.** This is the address PokéAPI itself gives to applications. Pinning prevents a repository change from breaking images. If an image fails to load, an original placeholder is shown.

Not used:

- **Showdown's sprite server:** the `@pkmn/img` documentation strongly asks projects to host their own copies instead, to avoid raising Showdown's bandwidth costs.
- **jsDelivr CDN:** its terms forbid using it as a general media host and forbid content that violates others' proprietary rights.

**Licensing note.** The sprites repository is CC0, but it states that "all image contents within are Copyright The Pokémon Company". The images are **not** free-licensed. Pokescientia uses them the way fan sites do: non-commercially, credited, with the disclaimer, and complying promptly with any takedown request. Being non-commercial lowers the risk a lot, but it relies on the rights holder's tolerance, not on a license. R18 was reworded accordingly: it covers the assets we add, not official Pokémon images.

**Update 2026-11-11 (D79).** The Pokémon Company's support page says it is "not in a position to review requests to use the Pokémon intellectual property" and asks projects not to use it. There is no permission to rely on, only tolerance. As a safeguard, every official image goes through one image service with an original fallback, and one setting replaces them all (X-15).

**Risk:** GitHub's raw file service is not a CDN and may throttle heavy traffic. For a personal site this is acceptable. If the site is deployed publicly and grows, revisit (for example, mirroring to the free host chosen in Q7).

## 8. Usage statistics (Q32, Phase 3)

Smogon publishes monthly statistics for Showdown's ladder formats. They include usage %, moves, items, abilities, spreads and teammates, which covers common sets (CMP-F02). The current format's ID on Showdown is `gen9championsvgc2026regmd` (M-D).

**DS-6, approved as D41:** use Smogon's monthly statistics for the current Champions VGC format, downloaded by the pipeline. Use only the **aggregated numbers**. The `@pkmn/smogon` project describes them as "freely available in the public domain", while Smogon's written sets and analyses are "copyrighted by Smogon and its contributors", so those are not used.

Limits to state in the interface (CMP rules):

- The data comes from Showdown's ladder, not from the in-game ranked mode or official tournaments. Sites like MunchStats read in-game data but publish no license, so they are not used.
- Statistics appear monthly, about a month behind.
- **Teammates are counted in pairs** (D176): the statistics say how often two Pokémon are used together, never how often a group of three or more is. LEGIO's «Sugerir equipo» (STR-F38) shows the figure for each member separately and never combines them. Rarely used Pokémon have little or no teammate data, and the list says so. A Free team uses the same statistics, labelled with their regulation.
- This session's network could not reach Smogon's servers, so the exact file format will be confirmed when Phase 3 starts.

**VGC usage history (D83, DAT-F15).** The same archive keeps past months for earlier VGC formats. The pipeline reads one rating cut-off for every VGC format, keeps each Pokémon's best rank with its format and month, maps old names to our IDs (D37), and writes one small file; the site never loads the archive. *Assumption:* the archive covers VGC formats from several generations; its real extent, the cut-off and the download size are confirmed in M3.3.

## 9. Damage calculator (Q33, Phase 3)

**DS-7 (revised in review), approved as D42: `@smogon/calc` is the damage engine; Pokescientia builds its own calculator on top.**

`@smogon/calc` (v0.12.0, MIT, updated 2026-09-18) is a modernized, library version of Honko's original damage calculator, the same lineage as the [NCP VGC Damage Calculator](https://nerd-of-now.github.io/NCP-VGC-Damage-Calculator/) (MIT) used as the reference for this module. The library has no interface; everything on screen is ours. It implements Champions mechanics (its own Champions calculation and Stat Point formula) and classic EV stats.

What the engine provides (checked in its code):

- All 16 damage rolls, per hit for multi-hit moves; % range.
- KO chances (OHKO, 2HKO…) with exact probability, including hazards, end-of-turn damage and healing items; recoil and drain.
- Doubles field: Helping Hand, Friend Guard, Tailwind, screens, Protect, Gravity, Magic Room, Wonder Room, Ruin abilities, auras, Battery, Power Spot, Steely Spirit, Flower Gift, Stealth Rock, Spikes; weather (including extreme) and terrain.
- Pokémon state: boosts −6 to +6, status, current HP, ability on or off, item, Tera type, allies fainted, weight. Move options: critical hit, hits, times used, overrides.

What Pokescientia builds on top (CMP features in the module spec):

- Matchup grid: both Pokémon, all four moves each way.
- Scenario comparison: the same attack under different conditions, side by side.
- Roll distribution chart.
- Combined damage: two attackers on one target in the same turn, with an exact combined KO chance (our own probability math).
- Accuracy-adjusted KO chances (our own math).
- One attack against the most-used Pokémon in the regulation (with usage data).
- A step-by-step explainer of how damage is calculated, using the engine's description of applied modifiers and our own stat code.

Not in the engine: a few niche field effects some calculators offer (Sea of Fire, Swamp, G-Max fields, custom multipliers). A custom modifier can be added on our side if needed.

Stat formulas (both systems and the converter, DS-3) are written by us, because the team editor needs them anyway; they are tested against the engine's results.

**Outside Champions (D154).** The engine's Champions mode (generation `0` in `@smogon/calc`) only knows what is in the game. Checked on 2026-12-09 with v0.12.0:

| Data | Champions mode | Generation 9 |
| --- | --- | --- |
| Species and forms | 359 | 1,406 |
| Abilities | 215 | 320 |
| Items | 166 | 583 |

Kyogre, Mewtwo, Clefairy, Glacial Lance, Choice Specs and Assault Vest are missing from Champions mode; asking it for Kyogre throws an error. Generation 9 has them, older Megas included (Mega Mewtwo X). So the damage wrapper looks each entry up in Champions mode first and, only when it is missing, in the same library's generation 9 data, then calculates with Champions mechanics. In the check, Kyogre's Water Spout and Arctozolt's Glacial Lance calculated against Garchomp, with Kyogre's stats from the Stat Point formula (175 HP at level 50 with 0 Stat Points). Abilities and items were not tried yet; they are confirmed in M3.1. Every result that used a generation 9 entry is labelled (CMP rules). The COLOSSEUM's engine doesn't need this fallback: the Champions mod it runs on (`@pkmn/mods/champions`) is built on generation 9, so anything Champions lacks keeps its generation 9 data and behaviour, and Champions' version wins where both exist. Checked in the engine spike on 2026-12-10 (Q75): Kyogre with Choice Specs and Drizzle, Arctozolt's Glacial Lance and Mega Mewtwo X battled under Champions rules, Kyogre's stats by the Stat Point formula. The calculator still needs its own wrapper, because its Champions mode doesn't inherit.

## 10. Browser storage (Q26, Phase 2)

| Data | Storage | Why |
| --- | --- | --- |
| Language, theme, dismissed presenters, the avatar choice (D160) | localStorage | Tiny values, read on startup; the avatar choice is in the full backup |
| Teams (STR-F01, STR-F14) | IndexedDB, through **Dexie** (Apache-2.0) | Structured, large, asynchronous; Dexie makes it simple |
| Versions, families and game plans (D124, D126, Phase 2) | IndexedDB, with the teams | Grows with the versions kept; how many is settled when built, after measuring |
| The current match (D130, Phase 3) | localStorage | Small: the opponent's six and the optional match state, until cleared; a rival saved as a team goes with the teams |
| AENIGMA's scores, streaks and today's progress (D143, D145, Phase 6) | localStorage | Small; personal, never shared except as a spoiler-free result grid |
| The CIRCUS draft (D120, Phase 3) | localStorage | One small team, temporary: the latest CIRCUS team left unsaved, kept a week, outside the team library and the backup |
| Marks and their notes (D121, Phase 1) | localStorage | Small: page IDs and short notes; in the full backup from Phase 2 |
| Watched replays (D135, Phase 3) | localStorage | Small: replay IDs; in the full backup |
| Pokédex data for offline use | Service worker cache | Later, optional |

**DS-8, approved as D43:** adopt this split, and ask the browser for persistent storage so teams aren't cleared under storage pressure. Backup export (STR-F07) remains the safety net. This closes Q26.

## 11. AI integration (Phase 6)

The AI assistant (M8) is the project's distinguishing feature (D158), built in Phase 6, right after accounts; its model source is Q8. The only requirement for now, already in the module spec: analyses and calculations must work without the interface, so the assistant can call them later. The assistant must cite the same data sources listed here.

## 12. Licenses and credits

The About page (SHL-F06) credits:

| Source | License | Credit |
| --- | --- | --- |
| Pokémon Showdown data (via `@pkmn`) | MIT | Pokémon Showdown and its contributors; pkmn |
| PokéAPI data | BSD-style | PokéAPI and its contributors |
| PokéAPI sprites | Repository CC0; images © The Pokémon Company | PokéAPI sprites; The Pokémon Company |
| Smogon usage statistics | Aggregated statistics, public domain | Smogon University / Pokémon Showdown |
| Smogon tiers (in Showdown's data) | MIT, as part of the Showdown data | Smogon University (tiering) |
| `@smogon/calc` | MIT | Smogon |
| Dexie | Apache-2.0 | Dexie.js |
| PokéPaste (service used to import and export team links, D95) | Source code BSD-style; pastes are their authors' | PokéPaste, by Felix Friedlander |
| Official results, team lists and Championship Points (D104, D162) | Facts; no license published | Play! Pokémon (The Pokémon Company International); RK9 |
| Tournament videos, through YouTube's embedded player (D104) | YouTube API Services Terms; videos are their owner's | The Pokémon Company, on YouTube |
| Pokémon Mystery Dungeon portraits (D160) | Fan-made portraits CC BY-NC 4.0; the games' own portraits © Spike Chunsoft and The Pokémon Company | PMDCollab's SpriteCollab and every artist named in its credit files, per portrait; Spike Chunsoft |

Plus the unofficial fan-project disclaimer (README, Constraints).

## 13. Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| A source changes its data format | Pipeline fails | Pinned versions; validation in the pipeline (DAT tests) |
| Spanish missing for new content | English shown in places | Overrides file (DS-9); build report lists gaps |
| Name mismatches between sources | Missing or wrong entries | Mapping file; unmatched entities stop the build |
| A new regulation brings a new mechanic (e.g. Terastallization) | Team builder needs new fields | Planned as a code change when announced; formats otherwise data-driven |
| A new generation arrives (Gen 10, 2027) | New Pokémon, moves, items, perhaps a new mechanic | Two waves: knowledge with the sources' updates at release, competition with Champions' regulations (R17); a new mechanic as in the row above; revealed Pokémon before release (D118, section 19) |
| GitHub throttles image links | Images fail under heavy use | Placeholders; revisit hosting if the site grows |
| Usage data only covers Showdown's ladder | Common sets differ from in-game trends | Source and period always shown |
| Takedown request from a rights holder | Content removed | Non-commercial, credited, disclaimer; comply promptly |
| PokéPaste is down, changes its addresses or closes (its code was last changed in 2021) | Link import and export stop working | Pasting Showdown text always works (STR-F05, STR-F06); errors say so; tests use recorded responses (D95) |
| Sources disagree on a result right after an event | A wrong winner or team in the CIRCUS | Wait for the official results; cross-check two sources before adding an event (D104) |
| A tournament video is removed or can't be embedded | Empty player | A link to watch it on YouTube; the panel and the teams still show (CIR rules) |
| A player asks to be removed from the CIRCUS | Personal data shown against their wish | Remove them promptly (D104) |

## 14. Approved proposals

All approved on 2026-11-04 and recorded in the vision document.

| ID | Proposal | Decision | Closes |
| --- | --- | --- | --- |
| — | Current official game is Pokémon Champions; the current regulation is set in one regulation file | D35 | Q22 |
| DS-1 | Showdown data (`@pkmn`) is master for mechanics; PokéAPI raw files are master for languages and encyclopedic data; one master per field | D36 | Q1 |
| DS-2 | Public IDs follow PokéAPI's hyphenated style; Showdown IDs stored internally; mapping file for exceptions | D37 | — |
| DS-3 | Both stat systems, chosen per team (Stat Points by default); converter between them; damage always with Champions mechanics | D38 | Q22 |
| DS-4 | Learnsets kept per generation and method; "current game" means the Champions learnset | D39 | Q22 |
| DS-5 | Images linked from PokéAPI's sprite repository via `raw.githubusercontent.com`, pinned to a commit, with placeholders; R18 reworded | D40 | Q23 |
| DS-6 | Smogon monthly aggregated statistics for the Champions VGC format; no Smogon written content | D41 | Q32 |
| DS-7 | `@smogon/calc` as the damage engine, with our own calculator experience on top | D42 | Q33 |
| DS-8 | localStorage for preferences, IndexedDB via Dexie for teams, persistent storage requested | D43 | Q26 |
| DS-9 | Hand-maintained Spanish overrides file; English fallback marked and reported | D44 | — |
| — | Every item from PokéAPI, battle items marked and completed from Showdown; availability in the current game from the Champions mod (approved 2026-11-21) | D100, D101 | — |
| — | Official tournaments hand-curated from official results, team lists from RK9, videos only embedded from Pokémon's YouTube channel; covered only where every replay's teams are public (approved 2026-11-24) | D104 | Q94 |

## 15. Official tournaments (Phase 3, D104)

The CIRCUS (M10) shows the big official VGC events. No source offers them as open data: official results and team lists are published as web pages, and community sites publish no license. So the data is **hand-curated**, a few events a season, in one file in `pipeline/manual/` that the pipeline validates (DAT-F16).

| Data | Comes from | How it is used |
| --- | --- | --- |
| Event facts: name, dates, place, regulation, winner | Pokémon's official event pages, cross-checked with Victory Road or Liquipedia | Typed by hand, with a link to the source |
| Team lists | RK9, the official registration and pairings system, which publishes the open team lists during the event | Copied by hand for the two players of each replay, with a link. Only what the list shows: no spreads or natures are recorded; LEGIO assumes them when a team is opened (D171) |
| Top players | The official Championship Points standings, Masters division | The top of the standings, by hand after each big event, with its date and a link |
| Videos | Pokémon's official YouTube channel (`@Pokemon`), which broadcasts VGC at every big event | Only the video ID is stored; the video plays in YouTube's embedded player |

**Open team lists set the coverage.** TPCi events have used open team lists since the 2023 season, and the 2026 handbook keeps them for Pokémon Champions. A list shows each Pokémon's species, ability, item and moves (plus Tera Type in Scarlet and Violet), never its stats. Because an event is covered only when every replay can show both teams (D104), the archive starts at the 2023 season at most; earlier events come in only if their teams can be found complete (Q95). **One exception, the World Championship finals (D169):** each VGC Masters final from 2011 that has an official video is covered on its own, with the runner-up's team and its source in this file and the winner's read from the World Champions file (section 21); teams only as far as a source shows them. Which sources are reliable for older finals is open (Q107).

**Embedding.** YouTube's embedded player is governed by the YouTube API Services Terms. It is used in privacy-enhanced mode (`youtube-nocookie.com`), where views don't personalize the viewer's YouTube experience, and it loads only when the user presses play. YouTube requires the page to send its address (an HTTP Referer), or embedded videos refuse to play, and its minimum functionality rules forbid covering the player. The videos stay on Pokémon's channel: nothing is downloaded, re-uploaded or restreamed.

**Live broadcasts.** The data holds each event's broadcast times; "live" means now falls within them. The live video's ID is added by hand when Pokémon publishes the stream; until then the player shows the latest replay and a link to the channel. Whether a channel-level live address can be embedded instead is checked in M3.8.

**Facts, not content.** Results, rankings and team lists are facts. Only those are copied, always credited; never articles, reports, images or commentary from the sources.

**People.** Only adults of the Masters division appear, with what the official results publish: name, country, results and teams. No photos and no personal details. A player who asks to be removed is removed.

## 16. Our own texts (Phases 1 and 3, D107)

The glossary (DAT-F17), the fundamentals texts (DAT-F18), the PANTHEON's group texts (DAT-F19) and the formation definitions (DAT-F21, D125, with the written part of their ATHENAEUM pages, D132), plus the learning path's beginner pages (D131) the curiosities and the Grand Quiz's questions written on them (DAT-F22, D144, D173) and Delphox's questions for the reading (DAT-F24, D161), are not data from a source: the owner writes them, in Spanish and English, as hand-maintained files in `pipeline/manual/`. They belong to the project, so no license or credit is needed beyond the site's own.

- **No translation from sources** (D2 is about game data): both languages are written, and the pipeline rejects a term or text missing either.
- **What they may say:** mechanics only. Anything that changes with the regulation (who is popular, what is legal) is read from the usage and regulation data at build time, never written into the text, so a new regulation needs no rewriting.
- **Review:** when a new game changes a mechanic, the affected texts are revised as part of that game's data milestone (section 6).
- **Format:** chosen when M1.10 is built (for example one file for the glossary, and one Markdown file per concept and language for the fundamentals); the pipeline validates them and writes JSON like the rest of the data.

## 17. Pokémon categories (Phase 1, D108, D109)

Each Pokémon's category comes from **Showdown's tags** (MIT, like the rest of its data): Restricted Legendary, Sub-Legendary, Mythical, Ultra Beast and Paradox. The games' own legendary and mythical flags (in PokéAPI) are not used for the label, because the PANTHEON shows the competitive distinction; where the two disagree, the hand-written notes explain it. Whether each group is allowed comes from the regulation data (DAT-F08), so the PANTHEON follows each new regulation with no rewriting. Whether the Champions data carries the tags for every Pokémon, or they must be read from the national data, is checked in M1.12.

## 18. Berries (Phase 1, D111)

PokéAPI (CC BY-SA 4.0 for its data, like the rest) has a berry resource beside the item: flavours, firmness, size, growth time, smoothness and Natural Gift type and power. The pipeline joins it to the berry's item (DAT-F04) by ID. Chapters and functions start from PokéAPI's item categories for berries (such as type protection, in a pinch, picky healing, effort drop); where they don't match the battle use, a short hand-maintained list in `pipeline/manual/` decides. Battle effects and availability come from Showdown's data, as for every battle item (D101). The exact categories and their match to the draft chapters are checked in M1.13.

## 19. Revealed Pokémon (D118)

Before a new generation releases, its officially revealed Pokémon are **Pokédex records like any other** (DAT-F01), with the status *revealed* and only the fields that were shown (names, types, artwork, a short description); every other field is empty and shown as pending. At release, the sources' updates fill the records and the status is removed: nothing is copied or moved. Showdown and PokéAPI add a generation only around its release, so before then the data must come from somewhere else; the likely way is a hand-written file in `pipeline/manual/` with a link to the official source for every fact, as for the CIRCUS (section 15). Not decided (Q96). Official reveals only: never leaks or datamined data.

## 20. Pokémon Mystery Dungeon portraits (Phase 1, D160)

The users' avatars come from **PMDCollab's SpriteCollab repository** on GitHub, the community collection behind the PMD portrait sites (its viewer is `portraits.pmdcollab.org`). Checked on 2026-12-11 at commit `aea4a61`:

- **Coverage:** all 1,025 species have at least a Normal portrait; 716 have the full set of expressions, 309 are marked unfinished. Forms, shiny versions and female variants have their own folders.
- **Format:** 40×40 PNG, up to 18 named expressions (Normal, Happy, Pain, Angry, Worried, Sad, Crying, Shouting, Teary-Eyed, Determined, Joyous, Inspired, Surprised, Dizzy, Sigh, Stunned, plus two Special slots whose use varies). Files ending in `^` are right-facing versions. Path: `portrait/<dex number>/<form>/<shiny>/<Expression>.png`, each folder with a `credits.txt`.
- **License:** the repository's submission policy licenses submitted portraits under **CC BY-NC 4.0**: non-commercial use with appropriate credit, which fits R7. The portraits made for the games by Spike Chunsoft are official art: used as fan content, like every official image (D79).
- **Credits:** `tracker.json` gives each species' and form's portrait credit (an artist ID), and `credit_names.txt` turns IDs into names and links. The pipeline builds the portrait index (DAT-F23) and the credits list from them; About credits every artist whose portrait can be chosen, and the picker shows the chosen portrait's artist.

**Linking, not storing** (as D40): images are linked through `raw.githubusercontent.com`, pinned to a commit, and served through the `ImageService` with the original fallback (X-15). Only the index is committed. The same risk as section 7 applies: GitHub's raw service is not a CDN; if the site is deployed publicly and grows, mirror the few files in use.

**Shiny Noctowl (D166, Q103):** if presenters speak through PMD portraits, Noctowl uses its shiny portrait (`portrait/0164/0000/0001/`), which has all 16 standard expressions (checked on 2026-12-16).

**Mapping forms:** SpriteCollab numbers forms inside each species' folder (`0001`, `0002`…, named in `tracker.json`); a small hand-written map in `pipeline/manual/` ties them to our form IDs (`ninetales-alola`), and the build reports any form left unmapped.

**Delphox's reading (D161)** needs no new source: it ranks Pokémon by Showdown's base stats and types and PokéAPI's species shape (`pokemon_species.csv`; colour dropped by D190); its question pool is our own text (DAT-F24, section 16).

**Pokédex entries for the riddles (DAT-F26, D179)** come from PokéAPI's `pokemon_species_flavor_text.csv`. Checked on 2026-12-23: all 1,025 Pokémon have entries in Spanish and in English, with a median of 8 different ones in each language; three have only one. The pipeline removes line breaks and duplicates and marks the names to hide. The texts are official game text, © Nintendo, Creatures Inc., GAME FREAK inc. (PokéAPI's license covers its database, not them): fan content under D79, credited in About, read only by the riddles. Unlike images they are stored in our data files, so they live in files of their own that can be removed at once, the riddles then falling back to the ones built from the data.

**Comparing and cleaning the entries (D187).** The pipeline compares the entries by their less common words, separately in each language, and keeps for each entry the closest Pokémon, so the browser never needs all the texts. PokéAPI stores entries by species, not by form: the regional forms have none of their own, and some entries of *Legends: Arceus* describe the Hisuian form (Typhlosion's, for one), so that game's entries are left out for the species with a Hisuian form. Entries too easy or too vague are excluded by hand, in `pipeline/manual/`.

**PokéConexión's boards (D191)** are prepared by the pipeline, not in the browser: about one random board in 130 passes every rule. The check for hidden groups uses the whole catalogue and the nine generations. New Pokémon or a changed catalogue mean preparing them again, which the pipeline does by itself.

**Mew's rarest facts (DAT-F29, D196)** need no new source: the pipeline counts how many evolution families share each ability, type combination, way of evolving and move, finds the extremes of stats, height and weight, and keeps each Pokémon's rarest few. The Pokédex entries (DAT-F26) are not used for them: they are read only by the riddles (D179); whether Mew may read one aloud is open (Q110). Design and historical curiosities have no source either, beyond what the owner writes in the book of curiosities (DAT-F22, Phase 6).

**Silhouettes and regional forms (D182).** Who's That Pokémon? needs no new images: the official artwork (section 7) has a transparent background, checked on 2026-12-25 for the 1,025 Pokémon and the 57 regional forms, and `raw.githubusercontent.com` lets a page read the pixels (`access-control-allow-origin: *`), which the growing window needs to find the edge. PokéAPI gives regional forms their own types, height, weight and generation but not their own colour (`color_id` belongs to the species: Alolan Vulpix would be brown), so colour was dropped from every game (D190) and nothing is written by hand for them. PokéAPI also lacks the Spanish names of 20 of the 57 (Hisui's and Paldea's); the pipeline builds them by rule, with a hand-written label only for Paldea's three Tauros. Their Pokédex entries are not collected: they stay out of the riddles.

**PokéConexión's groups (DAT-F28, D184)** come from PokéAPI's raw data where it has them: types and the type chart (for ×4 weaknesses), abilities, gender (`gender_rate`), weight, babies, mythical Pokémon and the way each one evolves (`pokemon_evolution.csv`). Famous sets it does not name are written by hand, and grow whenever the owner likes. The evolution data mixes methods from every game (Golem also evolves with an item in *Legends: Arceus*), so each computed group is reviewed once, and a group whose membership is debatable is left out.

## 21. World Champions (Phase 1, D162)

The laurel (ARC-F22) needs, for each VGC World Championships, the Masters champion and the six Pokémon of the winning team. The list grows by one entry a year, so it is **hand-curated** in one file in `pipeline/manual/` (DAT-F25), like the tournaments file (section 15), with a source link for every fact.

- **Coverage:** the Masters division only, from 2011, the first World Championships with a VGC Masters division (2009 and 2010 had Juniors and Seniors only); 2020 and 2021 were not held. Fourteen finals by 2026.
- **Sources:** Pokémon's official World Championships pages, which publish the Masters results and top teams for recent years; for older years, community records (Bulbapedia, Victory Road), each cross-checked with a second source. Open team lists, from the 2023 season, add each Pokémon's ability, item and moves; earlier teams are recorded only as far as a source shows them, never completed by guesswork.
- **Forms:** each Pokémon is stored as the form that played (`marowak-alola`), mapped to our form IDs; forms the Pokédex does not separate (Gastrodon's East Sea) are stored as the form it shows. **Battle-only forms** (D163) are not typed by hand: the file records each Pokémon with its item, as the team list shows it, and the pipeline reads Showdown's data (`battleOnly`, `requiredItem`) to give the win to the battle-only form as well (Dragonite with its Mega Stone: Dragonite and Mega Dragonite; Eternal Flower Floette with its Mega Stone: both, never plain Floette; Zacian with the Rusted Sword: Zacian and Crowned Zacian). Masked Ogerpon is a permanent form there, so it wins alone. Where an older source names a Mega Evolution without its item, the Mega and its base form are recorded.
- **Upkeep:** one entry a year, after the World Championships in August, once the official results are out (section 13: wait for them, then cross-check).
- **One source for winners:** from Phase 3, the CIRCUS's «Campeón» label (D134) reads a World Championships' winner from this file, so a winner is written once; the tournaments file keeps the replays and every other team list, including each Worlds final's runner-up (D169).
- **People:** as in section 15: adults of the Masters division, name and country only, removed on request.

The Grand Quiz also reads this file for its World Championship questions (D174): only checked records are used, so a question is never asked about a year whose record is incomplete.

## Sources

Opened on 2026-11-04.

- [Pokémon Champions — Wikipedia](https://en.wikipedia.org/wiki/Pok%C3%A9mon_Champions)
- [Regulation Set M-C press release — The Pokémon Company](https://asia-press.portal-pokemon.com/press-release/pokemon-champions_20260830/)
- [Pokémon Champions regulations — Victory Road](https://victoryroad.pro/champions-regulations/)
- [Pokémon Champions regulations — Pokémon Zone](https://www.pokemon-zone.com/champions/regulations/)
- [EVs, IVs and stats in Pokémon Champions — Champsdex](https://champsdex.com/posts/pokemon-champions-ev-iv-stats-guide-2026/)
- [Pokémon Showdown source code](https://github.com/smogon/pokemon-showdown) (commit `62597d9`, 2026-11-02): `config/formats.ts`, `data/mods/champions/`, `sim/team-validator.ts`
- [Add Champions Doubles format — Showdown pull request #12401](https://github.com/smogon/pokemon-showdown/pull/12401)
- [PokéAPI repository](https://github.com/PokeAPI/pokeapi) (commit `e5b79b2`, 2026-11-02): license and `data/v2/csv`
- [PokéAPI sprites repository](https://github.com/PokeAPI/sprites) (commit `1b3b7c0`, 2026-11-03): license and README
- npm packages: `@pkmn/dex`, `@pkmn/data`, `@pkmn/mods` (0.10.13; item counts rechecked with 0.10.13 and 0.11.0 on 2026-11-21), `@pkmn/img` (0.3.5, README on hosting sprites), `@smogon/calc` (0.12.0), `dexie` (4.4.7); `@pkmn/sim` and `@pkmn/mods` 0.11.2 in the engine spike (2026-12-10)
- [Pokémon Champions format snapshot — MetaVGC](https://metavgc.com/guides/pokemon-champions-format-legal-pokemon-items-moves) (opened 2026-11-21): 117 allowed items in M-A
- [pkmn/smogon — Smogon data APIs](https://github.com/pkmn/smogon)
- [jsDelivr terms of use](https://raw.githubusercontent.com/jsdelivr/jsdelivr/master/Terms%20of%20Use.md)
- [About MunchStats](https://munchstats.com/about)
- [PMDCollab SpriteCollab repository](https://github.com/PMDCollab/SpriteCollab) (commit `aea4a61`, 2026-12-11): README (submission and use policy), `LICENSE.md`, `tracker.json`, `credit_names.txt`
- [PMDCollab portrait viewer](https://portraits.pmdcollab.org)
- Opened on 2026-11-24, for official tournaments (D104): [2023 season — Victory Road](https://victoryroad.pro/2023-season) (open team lists in TPCi events), [VGC handbook update for Pokémon Champions — Bulbanews](https://www.bulbagarden.net/threads/pokemon-champions-axes-local-communication-options-new-information-released-in-vgc-handbook.310263/), [Pokémon Champions regulations — Victory Road](https://victoryroad.pro/champions-regulations/), [2026 LAIC broadcast — The Pokémon Company press release](https://press.pokemon.com/en/Tune-In-to-the-2026-Latin-America-International-Championships-Live-Nov), [Embed videos and playlists — YouTube Help](https://support.google.com/youtube/answer/171780), [YouTube API Services Required Minimum Functionality](https://developers.google.com/youtube/terms/required-minimum-functionality)
- [NCP VGC Damage Calculator](https://nerd-of-now.github.io/NCP-VGC-Damage-Calculator/) and [its repository](https://github.com/nerd-of-now/NCP-VGC-Damage-Calculator) (MIT; commit `a2e408c`, 2026-10-24)
