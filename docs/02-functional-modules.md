# Pokescientia — Functional Module Specification

**Version 1.86 — approved 2027-01-02** · Owner: @Alex

## Document status

Version 1.86, approved. Describes **what** each module does, from the user's point of view. It does not describe how it is built (architecture doc), where data comes from (data strategy), or how it looks (design spec).

- Decisions referenced as `D#` and requirements as `R#` live in [`01-vision-and-requirements.md`](01-vision-and-requirements.md).
- Open questions live in [`00-decision-map.md`](00-decision-map.md).
- Changes are made by editing this file and recording the decision in the vision doc's Decision log.
- Detail follows the phase: Phases 0–2 in full, Phase 3 in medium detail, Phases 4–7 as outlines. Later modules are detailed when their phase approaches.

### Feature IDs

Every feature has a stable ID: `<MODULE>-F<number>` (for example `ARC-F03`). Milestones, the progress log and commit messages refer to these IDs. IDs are never reused; a removed feature keeps its ID with the status "Removed".

### Acceptance criteria format

Key features have criteria in **Given / When / Then** form. A feature is done when all its criteria pass, ideally as automated tests.

## Module map

Each module is presented as a hall of the Roman academy; the Latin hall names and the book presentation of the Pokédex are defined in [`05-design-and-interaction.md`](05-design-and-interaction.md). Feature IDs keep their original codes.

| ID | Module | Code | Phase | Depends on |
| --- | --- | --- | --- | --- |
| M0 | Academy shell · ATRIUM | `SHL` | 0 | M1 |
| M1 | Data pipeline | `DAT` | 0 | — |
| M2 | Pokédex · BIBLIOTHECA | `ARC` | 1 | M0, M1 |
| M3 | Teams · LEGIO | `STR` | 2 | M0, M1, M2 |
| M4 | Calculator and strategy · ABACUS, ATHENAEUM | `CMP` | 3 | M1, M2, M3 |
| M5 | Battle stage · COLOSSEUM | `LAB` | 4 | M1, M4 |
| M6 | Accounts | `ACC` | 5 | M3 |
| M7 | Games · AENIGMA | `QUZ` | 6 | M1, M2 |
| M8 | AI assistant | `AIA` | 6 | M2, M3, M4 |
| M9 | Forum · FORUM | `FOR` | 7 (optional, D157) | M6 (attachments from M2–M5) |
| M10 | Tournaments · CIRCUS | `CIR` | 3 | M0, M1, M3 |

```
M1 Data pipeline ──► M2 Pokédex ──► M3 Teams ──► M4 Calculator & metagame
        │                 │                │                       │
        │                 │                ├──► M10 Tournaments    └──► M5 Battle stage
        │                 │                └──► M6 Accounts
        │                 │                      │
        │                 │                      └──► M9 Forum ◄── attachments from M2–M5
        │                 └──► M7 Quiz
        └──► M0 Academy shell (hosts every hall)          M8 AI assistant ◄── M2, M3, M4
```

---

## Cross-cutting capabilities

These rules apply to every module and are not repeated in module sections.

| ID | Capability | Rule |
| --- | --- | --- |
| X-01 | Languages | The whole interface exists in Spanish (primary, R9) and English (D1). With no saved choice, the site opens in the browser's language if it is Spanish or English, otherwise in English (D114). Switching language keeps the current page by swapping the `/es/` or `/en/` prefix (D17). |
| X-02 | Game data language | Names and descriptions appear in the active language (D2). If a Spanish text is missing, the English text is shown and marked. |
| X-03 | Bilingual search | Any search box matches names in **both** languages, ignoring accents and capitals, so "Lanzallamas", "flamethrower" and "lanzallamas" find the same move. Results show the active-language name with the other name beside it, and open the same page (D30). |
| X-04 | Themes | Light and dark themes (D19). With no choice made, the theme follows the browser's or device's setting; a manual choice, or the time-of-day mode once turned on, is remembered and respected (D62). |
| X-05 | Accessibility | WCAG 2.2 AA (D20): full keyboard use, visible focus, labels for screen readers, 4.5:1 text contrast. **No information is shown by color alone** (D78): types and tiers show their name or letter, HP and stat bars show their value, coverage shows ×4, ×2, ×½, ×¼ and ×0, KO chances show percentages. |
| X-06 | Reduced motion | With `prefers-reduced-motion` on, large motion becomes fades or is skipped; nothing essential depends on animation (D20). |
| X-07 | Responsive | Desktop-first, fully usable from 360 px width (A1). |
| X-08 | States | Every data view has loading, empty and error states, each with a clear message and, for errors, a way to retry. |
| X-09 | Shareable URLs | Every Pokémon, form, move, ability, item and hall has its own URL with stable English IDs (D17). |
| X-10 | Presenters | Each hall has a presenter: portrait plus a short introduction (D14). The introduction can be dismissed. From Phase 2 the trainer can talk to the presenter (SHL-F19, D195), which also receives what a connection brings (SHL-F18, D194). In Phase 6 the presenter is also the AI assistant's voice in its hall (D82). Cast and personalities: D84, design spec §7. |
| X-11 | Legal | Every page links to About; the unofficial fan-project disclaimer is always reachable (Constraints). |
| X-13 | Flashing | Nothing flashes more than three times per second, including battle effects (D78, WCAG 2.3.1). |
| X-14 | Sound | Sound, if ever added, is optional, off by default, and never carries information that isn't also shown on screen. Any video has captions (D78). |
| X-15 | Replaceable official images | Every official Pokémon image goes through one image service with an original fallback (a silhouette or type emblem in the academy's style). One setting replaces all official images with the fallback, so they can be removed in minutes if the rights holders ever ask (D79). |
| X-12 | Active team | One saved team can be the **active team** (D68). It stays selected across halls and visits, appears in a compact strip with its six Pokémon, and every hall that works with teams uses it: LEGIO analyses it, ABACUS loads its members, ATHENAEUM compares the metagame against it, the Pokédex adds to it first. From Phase 2. |
| X-16 | Terms explained in place | A competitive term in our own texts (section labels, introductions, help, analyses) shows its short definition from the glossary (DAT-F17) on hover, focus or tap, readable by screen readers and keyboard (D107). From Phase 3 the definition links to the term's fundamentals page when there is one (CMP-F16). Game data descriptions from the sources are not marked. From Phase 1. |
| X-17 | Moving between halls | A **connection** takes what is selected to another hall; a **manual switch**, by the hall names in the top bar, carries nothing. Every hall keeps what it had until something new replaces it, while the site is open (D193). The list and the rules are in the section «Moving between halls» below. From Phase 2. |

### Moving between halls (X-17, D193)

Each hall has a fixed list of connections in its side menu (SHL-F16). A connection comes alive when what it needs is selected. "Phase" is when both halls and what the connection needs exist.

| From | To | Comes alive with | On arrival | Phase |
| --- | --- | --- | --- | --- |
| BIBLIOTHECA | LEGIO | A Pokémon | The trainer chooses the team and slot (ARC-F11, STR-F12) | 2 |
| BIBLIOTHECA | ATHENAEUM | A Pokémon | Its usage page opens; one with no usage says so (D165) | 3 |
| BIBLIOTHECA | ABACUS | A Pokémon | It is loaded, ready for its benchmarks (CMP-F19) | 3 |
| BIBLIOTHECA | CIRCUS | A World Champion page with a video | That final opens in the player (D169) | 3 |
| BIBLIOTHECA | FORUM | A Pokémon | It is attached to a post (FOR-F03) | 7 |
| LEGIO | BIBLIOTHECA | A member | Its entry opens | 2 |
| LEGIO | ABACUS | A member or a threat | The member, or the matchup against that threat, is loaded (STR-F22) | 3 |
| LEGIO | ATHENAEUM | A member or a formation | The member's usage page or the formation's page opens (CMP-F24) | 3 |
| LEGIO | COLOSSEUM | A team | The battle setup opens with it (STR-F33) | 4 |
| LEGIO | FORUM | A team | It is attached to a post (FOR-F03) | 7 |
| ABACUS | LEGIO | A finished spread | It is applied to the member once confirmed; a Pokémon in no team goes to the team and slot the trainer chooses, with its spread (CMP-F19) | 3 |
| ABACUS | ATHENAEUM | An opponent | Its usage page opens (CMP-F15) | 3 |
| ABACUS | COLOSSEUM | An opponent's team on the match board | The battle is set up against it (D138) | 4 |
| ABACUS | FORUM | A calculation | It is attached to a post (FOR-F03) | 7 |
| ATHENAEUM | BIBLIOTHECA | A Pokémon | Its entry opens | 3 |
| ATHENAEUM | LEGIO | A set, a formation or a sample game's team | The set fills a slot (STR-F16), the formation starts a team (CMP-F24), the team opens (D149) | 3 |
| ATHENAEUM | ABACUS | A Pokémon | It is loaded as the opponent, with its most common set, labelled as assumed | 3 |
| ATHENAEUM | AENIGMA | The type matchups or speed control page | Its practice game opens (D183, D189) | 6 |
| COLOSSEUM | ABACUS | A turn or matchup | It is loaded for a closer look | 4 |
| COLOSSEUM | ATHENAEUM | A key of the battle | That Pokémon's usage page opens (LAB-F19) | 4 |
| COLOSSEUM | LEGIO | A key of the battle | It is saved in the team's notes once confirmed (LAB-F20) | 4 |
| COLOSSEUM | FORUM | A battle | It is attached to a post (FOR-F03) | 7 |
| CIRCUS | LEGIO | A player's team | It opens unsaved, its spreads assumed (CIR-F05) | 3 |
| CIRCUS | BIBLIOTHECA | A Pokémon in a team | Its entry opens | 3 |
| CIRCUS | FORUM | A replay | It is attached to a post (FOR-F03) | 7 |
| AENIGMA | BIBLIOTHECA | A Pokémon, once the game ends | Its entry opens (D192) | 6 |
| AENIGMA | FORUM | A games card or a reading | It is shared as a card (QUZ-F13) | 7 |

**Rules**

- The ATRIUM and the FORUM have no side menu: the ATRIUM is all doors, and an attachment opens in its own hall.
- A CIRCUS team reaches ABACUS and the COLOSSEUM only through LEGIO (D171), and AENIGMA has no connection with LEGIO, ABACUS or the COLOSSEUM (D192): the menu never shows a connection that isn't in the list.
- «Comparar en combate» / "Compare in battle" (ARC-F21) is a button inside the two-Pokémon comparison, outside the menu.
- Buttons the features already place beside something («Calcular» on a threat's row, «Ver en el Ateneo» on a key of the battle) are the same connection and behave the same.
- What arrives replaces only what it brings, and is selected on arrival. The hall asks first only if work would be lost.
- The active team and the rival are the same in every hall, whichever way the trainer moves (X-12, D148).
- Leaving Voltorb Flip or a Grand Quiz run counts as quitting (D191, D186); every other hall and game waits as it was left.
- Closing or reloading the site, changing language included, keeps only what is already saved.

**What each presenter looks at on arrival (SHL-F18, D194).** The examples are drafts; the texts are written when each hall is built.

| Hall | Presenter | Looks at | Example |
| --- | --- | --- | --- |
| BIBLIOTHECA | Mew | A detail of the entry | «¡Azumarill! ¿Sabías que…?» |
| LEGIO | Falinks | What it changes in the active team; with no team, the Pokémon's own facts | «Te envía Mew con Azumarill. Inmune a Dragón: cubre nuestro flanco débil.» |
| ABACUS | Metagross | What was loaded and what is assumed | «Regieleki, como rival. Objeto y puntos: supuestos.» |
| ATHENAEUM | Noctowl | How common it is in the current regulation | «Lo verás a menudo. Mira con quién suele ir.» |
| COLOSSEUM | Incineroar | What is about to be tested | «¡Tu equipo contra tu rival! Elige a tus cuatro.» |
| CIRCUS | Rillaboom | The match about to be watched, never its result (D134) | «¡Redoble! La final del Mundial.» |
| AENIGMA | Delphox | The game about to be practised | «Las llamas preguntan: ¿quién es más rápido?» |

Arcanine receives no connection, since none leads to the ATRIUM. Braviary's part is left to the FORUM's specification (Phase 7).

**What can be asked of each presenter before the AI (SHL-F19, D195, D196).** Every answer says something the screen doesn't already make obvious. Besides «¿Qué puedo hacer aquí?» / "What can I do here?" in every hall, and «¿Adónde puedo llevar esto?» / "Where can I take this?" in those with a connections menu. A first version: what each option does and its wording are refined when each hall is built. The subtitles are decided (D197; in English, design §7).

| Presenter | Subtitle | Own options | Answered with | Phase |
| --- | --- | --- | --- | --- |
| Arcanine (ATRIUM) | «El guía de la academia» | «¿Adónde debería ir?» | The trainer picks what they need; the door that covers it | 2 |
| | | «Háblame de los demás» | A line about each presenter whose hall is open, ending at its door | 2 |
| Mew (BIBLIOTHECA) | «El origen de las especies» | «¿Qué tiene de especial Azumarill?» | Its rarest fact (DAT-F29); asked again, the next one | 2 |
| | | «Sorpréndeme» | Opens a random Pokémon's entry and tells its rarest fact | 2 |
| Falinks (LEGIO) | «Los instructores de la legión» | «¿Cómo veis a mi equipo?» | The main facts from the team's analyses (STR-F08 to STR-F11), with no fixes (AIA-F05) | 2 |
| | | «¿Qué aporta Azumarill?» | What the team would lose without the selected member | 2 |
| Metagross (ABACUS) | «El maestro del cálculo» | «Explícame este resultado» | The result in plain words | 3 |
| | | «¿Qué das por supuesto?» | Only the assumptions that would change the result | 3 |
| Noctowl (ATHENAEUM) | «El búho de Minerva» | «Soy nuevo, ¿por dónde empiezo?» | Opens the learning path (CMP-F23) | 3 |
| | | «¿Qué papel tiene Azumarill?» | Its roles (CMP-F17), common set, teammates and usage (CMP-F02), joined | 3 |
| Rillaboom (CIRCUS) | «El heraldo de los juegos» | «¿Qué torneo debería seguir?» | The live or next event (CIR-F09) and why it is worth following | 3 |
| | | «¿Qué final me falta por ver?» | The most recent unwatched World Championship final (CIR-F08, CIR-F10), never its result (D134) | 3 |
| Incineroar (COLOSSEUM) | «El veterano de la arena» | During a battle: «¿Quién es más rápido?» | The order in the real state of the battle; advice on the turn stays in the turn advisor (AIA-F03) | 4 |
| | | After it: «¿Qué decidió la batalla?» | The keys of the battle (LAB-F19) joined with the key moments they took part in (LAB-F18) | 4 |
| Delphox (AENIGMA) | «El oráculo de las llamas» | «Explícame las reglas» | The game's rules (QUZ-F03) | 6 |
| | | «Dame una pista» | The game's one hint, never in hard mode (QUZ-F03) | 6 |
| Braviary (FORUM) | «El guardián del foro» | Left to the FORUM's specification | — | 7 |

**Conkeldurr at the ATRIUM (D197).** Clicking Conkeldurr at the door being built opens the same conversation box, with «El capataz de las obras» as his subtitle and two options by code: «¿Qué estáis construyendo?» (what the hall being built will offer) and «¿Qué viene después?» (the halls that follow, in order, never with dates). He is still not a presenter: no hall, no remark on arrival and no AI voice. He covers only halls not built yet, and leaves when they all are (D115). Only one character speaks at a time: opening his conversation closes Arcanine's box, and the other way round.

**Five questions about the same Pokémon (D196).** Each discipline keeps to its own: Mew **discovers** (what it is, what makes it interesting), Noctowl **understands** (how it is used competitively), Falinks **applies** (what it gives this team), Metagross **measures** (the numbers), Incineroar **tests** (how it goes in a battle).

**How the answers are found (D196)**

- **Mew's rarest fact:** the fewer Pokémon share it, the more special it is. Nothing competitive, except the laurel (ARC-F22).
- **Falinks, without the member:** the team's analyses (STR-F08 to STR-F11) run again without it, and what gets worse is what it brings: the only immunity to a type, the only Fake Out, the fastest member. When nothing is lost, he says another member already covers it, as a fact and not as advice. From Phase 3, also the threats (STR-F21) only it handles.
- **Metagross's assumptions:** anything the trainer didn't set (item, ability, spread, nature). Each is replaced, one at a time, by the next most used values; it is named only if the KO chance crosses a line (a sure knockout, a possible one, none) or the one who moves first changes. The option isn't shown when nothing is assumed.
- **Noctowl's role:** VGC only, in the regulation chosen in the selector (CMP-F25). With no usage data, he says so (D165).
- **Rillaboom's reason:** it is live now, it is the World Championships, or it is played in the current regulation, so its teams are ones the trainer may face. With no live or upcoming event the option isn't shown; nor is the one about finals when all are watched.
- **Incineroar's order:** before the moves are chosen, the Speed order with every modifier in play (stat changes, Tailwind, Trick Room, items, abilities, paralysis), ties said as ties, and who has priority moves; once they are chosen, the expected order of the turn.

**Acceptance criteria (cross-cutting)**

- *Given* I am on `/es/pokedex/charizard`, *when* I switch to English, *then* I land on `/en/pokedex/charizard` with all interface text in English.
- **X-04** *Given* no saved theme and a dark browser or device setting, *when* I open the site, *then* it opens in Noche and the switch shows Lunatone; *when* I choose Día, *then* Día stays after reload, whatever the device setting.
- *Given* reduced motion is enabled in my OS, *when* I open any hall, *then* no element moves more than a fade or a short opacity change.
- *Given* I use only the keyboard, *when* I navigate any page, *then* I can reach and operate every control, and focus is always visible.
- **X-12** *Given* team A is active, *when* I go from LEGIO to ABACUS and reload the page, *then* team A is still active and its six Pokémon appear in the strip.
- **X-17** *Given* Azumarill's entry is open, *when* I follow the connection to LEGIO and return by the top bar, *then* the BIBLIOTHECA still shows Azumarill; *given* I had gone to LEGIO by the top bar, *then* LEGIO opens as I left it and nothing about Azumarill is added.
- **X-17** *Given* my Garchomp in ABACUS, *when* I bring Regieleki from the ATHENAEUM, *then* Regieleki is the opponent and Garchomp and the field are unchanged. *Given* a battle at turn 5, *when* "Play this match" brings another one, *then* I am asked first, and declining keeps the battle.

**Testing approach:** automated accessibility checks (axe) in end-to-end tests on every page type; an end-to-end test of the language switch; visual review of both themes.

---

## M0 — Academy shell (`SHL`) · Phase 0

**Purpose.** The frame of the site: the academy entrance, navigation between halls, global search, and site-wide settings.

### Features

| ID | Feature | Phase |
| --- | --- | --- |
| SHL-F01 | **Academy entrance (home).** The site's features presented as halls of the academy, each with its presenter, name and a one-line description. Search is visible from the entrance. | 0 |
| SHL-F02 | **Hall navigation.** Always available; shows which hall I am in. | 0 |
| SHL-F03 | **Global search.** One search box in the header, searching Pokémon (with forms), moves, abilities and items; results grouped by kind; opens the detail page. | 1 |
| SHL-F04 | **Language switch** (X-01). The last choice is remembered and used when visiting the site root; with no choice, the browser's language decides, else English (D114). | 0 |
| SHL-F05 | **Theme switch** (X-04, D113). In the top right of the header, showing the current theme: Solrock (Día) or Lunatone (Noche) as pixel sprites, with a plain sun and moon when official images are off (X-15). One click switches between Día and Noche; the other theme modes are in Settings (SHL-F10). | 0 |
| SHL-F06 | **About and credits.** Purpose, unofficial disclaimer, every data and asset source with its license, and the data version (DAT-F09). | 0 |
| SHL-F07 | **Not-found page**, in the academy style, with a way back. | 0 |
| SHL-F08 | **Presenter area** in each hall (X-10). | 0 |
| SHL-F09 | **Music** (D80). A small control in the header: play or pause, volume, track name. Off by default and remembered (X-14); files load only when played. Only free-licensed tracks in a style that fits the academy or Pokémon, credited on About; optionally a different track per hall. | 1 |
| SHL-F10 | **Settings** (D112): a plain page at `/settings`, from a gear icon in the header. Preferences: language, theme (with the time-of-day mode), music, reduced motion (follows the device unless turned on here), official images (X-15), restoring dismissed presenter introductions, the presenters' remarks on arrival (from Phase 2, SHL-F18), and the user's Pokémon (SHL-F15). **Clear local data**, after a confirmation that says what will be removed. | 1 |
| SHL-F11 | **Full backup** (D112): in Settings, export everything (teams, marks, watched replays and preferences, D121, D135) to one file and import it back, and see the storage used. LEGIO's backup (STR-F07) uses the same file. **Importing replaces, never merges** (D155): what the file holds replaces the current data after a confirmation that counts what is replaced and offers to download the current data first; older backup versions are upgraded, newer ones refused. | 2 |
| SHL-F12 | **The builders** (D115): at the entrance, Conkeldurr and his Timburrs work together at the door of the hall being built now; every closed door shows a short line from Conkeldurr whose tone depends on how close the hall is (being built now, the next one, further away), in both languages, beside its phase. From Phase 2 the trainer can talk to him, with two options (D197, SHL-F19). | 0 |
| SHL-F13 | **The upcoming-generation page** (D118, D119): news and information about the next generation of the main games (Gen 10 first), only before it releases: its revealed Pokémon, region and new mechanics, from official reveals. Reached through Gothitelle's announcement at the ATRIUM, shown from the announcement until the release; not a hall, no menu entry, its own address. At release the announcement goes away and the revealed Pokémon become normal Pokédex entries. | Open (Q96) |
| SHL-F14 | **The wax tablet** (D120): at the ATRIUM, a small wax tablet with one line while a CIRCUS team opened in LEGIO is left unsaved (CIR-F05): the player, the event and the round, with "Open in LEGIO" and "Wipe", framed by Arcanine in a fixed text. Only the latest unsaved team; it expires one week after it was opened. Not shown when there is no draft. | 3 |
| SHL-F15 | **Your Pokémon** (D160): in Settings, choose a Pokémon Mystery Dungeon portrait as the avatar: search a Pokémon, then its form, shiny or not, and the expression, with a preview. Any Pokémon (Legendary, Mythical, Ultra Beast and Paradox included) and any expression the set has for it; never an upload. Once AENIGMA is open, a line links to Delphox's reading (QUZ-F11). The choice is kept with the preferences and in the full backup; it shows in the account menu (Phase 5, ACC-F06), beside the user's messages to presenters (Phase 6) and beside posts and replies (Phase 7). | 1 |
| SHL-F16 | **The connections menu** (X-17, D193): in every hall except the ATRIUM and the FORUM, a side menu with that hall's connections. A live one says what it does and with what («Ver Azumarill en el Ateneo» / "See Azumarill in the Athenaeum"); one that isn't alive is dimmed and says what it needs («Elige un Pokémon» / "Choose a Pokémon"). Connections to halls not built yet are not shown. | 2 |
| SHL-F17 | **Clear the hall** (D193): in each hall with a side menu, «Limpiar la sala» / "Clear this hall" (wording to be settled) empties what it is showing, the conversation with its presenter included (SHL-F19), and returns it to its start; what is saved is never touched, and it asks first if work would be lost. | 2 |
| SHL-F18 | **The presenter receives a connection** (D194): on arrival through a connection, the hall's presenter says in one or two sentences who sent the trainer and with what, and the one thing worth noticing, chosen by fixed rules from data the hall shows; a plain confirmation when nothing stands out. It is said in the conversation box, which opens with it, the hall lit (SHL-F19, D195). Silent after a manual switch and when something is selected inside the hall. The presenter also explains its hall's connections when asked. Fixed texts in both languages, several for each case; it can be turned off in Settings (SHL-F10). | 2 |
| SHL-F19 | **Talking to a presenter** (D195): clicking a hall's presenter opens a conversation box at the bottom of the hall, in its own space, with the presenter large on the left, its name, its subtitle and its words. Before the AI, at most four options that follow what is selected in the hall, each with a true answer by code or something to open; one without an answer isn't shown. The hall dims while the options or the whole conversation are open and is lit the rest of the time; an answer folds the options, and touching the hall folds and lights it while still doing what was clicked. Only the trainer opens it, with a click or by following a connection (SHL-F18), and it closes at any time. In Phase 6 it gains a text field, the last answer under the trainer's question, and an arrow that opens the whole conversation; the options stay as suggestions. Each presenter keeps its conversation until the hall is cleared (SHL-F17) or the site is closed. | 2 |

### Rules

- Halls that don't exist yet are not navigable. At the entrance they appear as closed doors showing their phase (design spec §3).
- Global search shows at most a handful of results per kind, with a link to the full filtered list.
- The global search needs the Pokédex's data, so it arrives with Phase 1. In Phase 0 the search box is not shown.
- No copyrighted music is ever used, published or committed, including Pokémon songs (D80).
- **Utility pages stay plain** (D112): Settings, About and the not-found page use the academy's fonts and colors, with no Latin inscription, no presenter and no lore.
- Settings is private: it shows only the visitor's own preferences and data (D97).
- **Avatars only from the PMD portrait set** (D160): never an upload or any other image; every Pokémon and every expression open to everyone, nothing earned or unlocked (D97).
- **The wax tablet** (D120) holds only the latest CIRCUS team left unsaved: never site news, work from other halls or reminders of saved teams. It never pushes the doors aside: they stay the entrance's main content.
- **The upcoming-generation page** (D118) is not a hall and has no menu entry: it is reached only through its announcement at the ATRIUM, or its address. Official reveals only, never leaks. Rillaboom's notices stay for competitive events (D119).

### Data

Reads the search index (DAT-F10), the list of halls with their phases and the current phase (D115); for SHL-F13, the Pokédex records with the status *revealed* and the reveal data (source open, Q96); for SHL-F15, the portrait index (DAT-F23). Stores the preferences in the browser; from Phase 2, Settings reads and writes the teams for the full backup (SHL-F11); from Phase 3, the ATRIUM reads the CIRCUS draft for the wax tablet (SHL-F14, D120).

### Connections

Hosts every hall and the connections between them (X-17, SHL-F16). Global search links into M2.

### Acceptance criteria

- **SHL-F01** *Given* I open the site root, *when* the page loads, *then* I see the available halls, each with presenter, name and description, and I can enter each one.
- **SHL-F03** *Given* the Pokédex exists, *when* I type "char" in the global search, *then* I see Charmander, Charmeleon, Charizard and any moves, abilities or items matching, grouped by kind, and I can open any result with the keyboard.
- **SHL-F04** *Given* I chose English last time, *when* I visit the site root, *then* I am sent to `/en/`. *Given* no saved choice, *then* a browser set to Spanish opens `/es/`, one set to English opens `/en/`, one set to French opens `/en/`, and one set to French then Spanish opens `/es/`.
- **SHL-F05** *Given* Día is active, *then* the switch shows Solrock and its label says "Cambiar a Noche"; *when* I press it, *then* Noche applies, Lunatone shows, and the choice is remembered. *Given* official images are off, *then* the switch shows the plain sun or moon and works the same way.
- **SHL-F12** *Given* the current phase is 1 and LEGIO opens in Phase 2, *then* the crew stands at LEGIO's door and its line says it is almost finished; *given* the FORUM (Phase 7), *then* its line says there is only ground for now; every closed door still shows its phase as text. *Given* official images are off, *then* the crew shows the original fallback and the lines are unchanged.
- **SHL-F13** *Given* a new generation has been announced and has not released, *then* the ATRIUM shows Gothitelle's announcement, and it opens the page with every revealed Pokémon showing only what was officially revealed. *Given* the generation has released, *then* the announcement is gone and those Pokémon are normal Pokédex entries, with nothing moved.
- **SHL-F14** *Given* I open a team from the CIRCUS in LEGIO and leave without saving it, *when* I go to the ATRIUM, *then* the tablet shows that team with "Open in LEGIO" and "Wipe", and "Open in LEGIO" opens it with any changes I made. *Given* I save it, *then* no tablet appears. *Given* I then open a second CIRCUS team and leave it unsaved, *then* only the second is on the tablet. *Given* a week has passed since it was opened, or I wipe it, *then* the tablet is gone. *Given* there is no draft, *then* the ATRIUM shows no tablet.
- **SHL-F07** *Given* I open a URL that doesn't exist, *then* I see the not-found page in my language, with a link to the entrance.
- **SHL-F10** *Given* I change the theme in Settings, *then* the header's theme switch shows the same choice and it is remembered. *Given* I choose "clear local data" and confirm, *then* every preference returns to its default, every mark is removed (D121) and, from Phase 2, every team is removed; *if* I cancel, nothing changes.
- **SHL-F11** *Given* two teams and a chosen language, *when* I export from Settings and import the file in another browser, *then* both teams and the language are restored.
- **SHL-F11** *Given* a browser with three teams, *when* I import a backup holding two other teams, *then* the confirmation says three teams will be replaced and offers to download them first; after confirming, only the two teams from the file remain. *Given* a damaged file or one from a newer backup version, *then* nothing changes and the message says why.
- **SHL-F09** *Given* a first visit, *then* no music plays. *When* I press play and reload the page, *then* the music control remembers my choice and volume, and plays only after I interact with the page (browsers block sound before that).
- **SHL-F15** *Given* I choose shiny Mew with the Happy expression and reload, *then* Settings shows that portrait. *Given* a Pokémon whose set lacks some expressions, *then* only the expressions it has are offered. *Given* I export a backup and import it in another browser, *then* my Pokémon is restored. *Given* official images are off, *then* the original fallback shows in its place and the choice is kept.
- **SHL-F16** *Given* the BIBLIOTHECA with no entry open, *then* its connections are dimmed and say what they need; *when* I open Azumarill, *then* those that need a Pokémon come alive with its name, by keyboard and screen reader too, never by color alone; *when* I open Incineroar, *then* they name Incineroar.
- **SHL-F17** *Given* the BIBLIOTHECA on Azumarill's entry, *when* I clear the hall, *then* it returns to its shelf and Azumarill's mark is still there. *Given* a battle begun, *when* I clear the COLOSSEUM, *then* I am asked first.
- **SHL-F18** *Given* an active team with an open weakness to Dragon, *when* I bring Azumarill from the BIBLIOTHECA, *then* Falinks says that Mew sent me with it and that it is immune to Dragon, and the team's analysis shows the same; *given* a Pokémon with nothing that stands out, *then* he only confirms it has arrived. *When* I go to LEGIO by the top bar, *then* he says nothing. *Given* the remarks are off in Settings, *then* the connection works the same, in silence.
- **SHL-F19** *Given* LEGIO with Azumarill selected, *when* I click Falinks, *then* the box opens, the hall dims and the options name Azumarill; *when* I choose one, *then* the answer appears, the options fold and the hall is lit. *Given* the options open, *when* I click Garchomp in the hall, *then* Garchomp is selected with that one click, the hall is lit, and the options name Garchomp when I open them again. *Given* no team, *then* «¿Cómo veis a mi equipo?» isn't shown. *When* I go to another hall by the top bar, *then* no box opens by itself.
- **SHL-F19** (D196) *Given* any Pokémon's entry, *when* I ask Mew what is special about it, *then* I get a true fact, and a different one if I ask again while there are more. *Given* a team where only Azumarill is immune to Dragon, *when* I ask Falinks what it brings, *then* he names that immunity. *Given* (Phase 3) an opponent with an assumed item and spread, *when* I ask Metagross what he assumes, *then* he names only those whose alternatives change the result, and choosing that value in the calculator gives the result he said.
- **SHL-F19** (D197) *Given* the current phase is 2, *when* I click Conkeldurr at the ATRIUM and ask what comes next, *then* the box shows his name and subtitle, and he names the following halls in order, with no dates; *when* I then click Arcanine, *then* Arcanine's conversation takes the box.
- **X-15** *Given* the official-images setting is off, *when* I open any page, *then* every Pokémon image shows the original fallback and nothing breaks.

**Testing approach:** end-to-end tests for navigation, search and settings; unit tests for the search ranking.

### Out of scope

User accounts in the header (M6, from Phase 5 their section lives in Settings), notifications (except the herald's event notices, CIR-F07), a public profile page (D97, D112).

---

## M1 — Data pipeline (`DAT`) · Phase 0

**Purpose.** Produce all the game data the site needs, in Spanish and English, as static files built ahead of time (D18). This section defines **what** data must exist. Sources are chosen in the data strategy; the processing design is in the architecture doc.

### Features

| ID | Data | Phase |
| --- | --- | --- |
| DAT-F01 | **Pokémon and forms**, all generations: National Pokédex number, English ID (PokéAPI style, D37), names (es/en), forms grouped under their number (D11), types, base stats, abilities (including hidden), height and weight, evolution chain with conditions, image URL, flags "fully evolved" and "competitive view". | 0 |
| DAT-F02 | **Moves**: ID, names and descriptions (es/en), type, category, power, accuracy, PP, priority, **target** (single, both foes, all others…; essential for doubles), and flags such as contact or sound. | 0 |
| DAT-F03 | **Abilities**: ID, names and descriptions (es/en). | 0 |
| DAT-F04 | **Items**, every item in PokéAPI's data (D100): ID, names and descriptions (es/en), category, icon URL. **Battle items** (those in Showdown's data) also carry: whether the item is available in the current game (D101), the Mega form a Mega Stone unlocks, and the Pokémon a species-specific item works for (e.g. Light Ball). | 0 |
| DAT-F05 | **Learnsets**: every move each Pokémon or form has learned in any game, with the generations and methods, and a flag for moves available in the current game (D32, D39). | 0 |
| DAT-F06 | **Type chart** of the current generation. | 0 |
| DAT-F07 | **Competitive middle evolutions**: a short, hand-maintained list (e.g. Porygon2, Dusclops) included in the competitive view (D12, D33). | 0 |
| DAT-F08 | **Regulation data**: which Pokémon and forms are legal in the current VGC regulation, plus the format rules (level, team size, clauses, Mega Evolution). Item availability comes from DAT-F04 (D101). The current regulation is named in one file that is easy to update (R17, D35), with its **end date** (D156). | 2 |
| DAT-F09 | **Data version**: the date the data was built and the game it reflects, shown in About. | 0 |
| DAT-F10 | **Search index**: names in both languages for every Pokémon, form, move, ability and item. | 1 |
| DAT-F11 | **Doubles move categories**: hand-maintained lists of moves for speed control, redirection, Fake Out, Protect-like moves, etc., used by STR-F11. Finer groups for the picker's "provides" filter (STR-F34, D150): speed control split into Tailwind, Trick Room and slowing the opponent; redirection by move and by ability; the abilities that count (Intimidate, Lightning Rod, Storm Drain, Prankster, Gale Wings, Triage…). Priority is read from each move's priority value; spread moves from their target. | 2 |
| DAT-F12 | **Usage statistics** for the current regulation (see M4). | 3 |
| DAT-F13 | **Type combination tiers** (D71): the owner's hand-made ranking of all 171 type combinations (18 single types, 153 pairs) in six tiers, S, A, B, C, D and F, kept in `pipeline/manual/type-tiers.csv`. | 0 |
| DAT-F14 | **Smogon tiers** (D81, D83): for every Pokémon and form, read from Showdown's data: the Champions singles tier, the National Dex tier, and the Doubles tier from the most recent generation in which it was legal, with that generation; the **Generation 9 singles tier**, for LEGIO's tier filter (D167); and the **best tier ever** (D164), doubles and singles, each with its generation (highest tier, most recent generation on a tie; bracketed values, LC, NFE, CAP, Illegal and pre-Generation 5 doubles values are not records). Nothing is maintained by hand; values change only when the `@pkmn` packages are updated. | 0 |
| DAT-F15 | **VGC usage history** (D83): for every Pokémon and form, its best usage rank in any VGC format in Smogon's statistics archive, with the format and month, condensed by the pipeline into one small file. | 3 |
| DAT-F16 | **Official tournaments** (D104): the hand-curated tournaments file for the CIRCUS (events, video IDs, the two players and their open team lists for each replay, each World Championships Masters final with its video and the runner-up's team (D169), the season's top players, the upcoming covered events with the date each was checked against the official calendar (D136), the winner of each final, used only after it is watched (D134), a source link for every fact), validated like the other manual files: every Pokémon, ability, item and move resolves to our IDs, and a replay without both team lists stops the build. | 3 |
| DAT-F17 | **Glossary** (D107): competitive terms with a short definition in Spanish and English, hand-written in `pipeline/manual/`, each with a stable ID and, from Phase 3, the fundamentals page it links to. | 1 |
| DAT-F18 | **Fundamentals texts** (D107, D131): one written explanation per concept in both languages, including the beginner pages of the learning path, hand-written in `pipeline/manual/`, with the doubles category (DAT-F11) its live part reads. Mechanics only: no usage or regulation-specific claims. | 3 |
| DAT-F19 | **Pokémon categories** (D109): each Pokémon's category and sublabel from Showdown's tags, written into the Pokédex data; the PANTHEON's group texts in both languages and the notes where lore differs, hand-written in `pipeline/manual/`. | 1 |
| DAT-F20 | **Berries** (D111): for every berry, PokéAPI's berry data (flavours, firmness, size, growth time, Natural Gift type and power), its chapter and its functions; chapters and functions start from PokéAPI's item categories and a short hand-maintained list in `pipeline/manual/` for the rest. | 1 |
| DAT-F21 | **Formation definitions** (D125): for each formation, its name and a short text in both languages and its checklist premises (moves, abilities, doubles categories from DAT-F11, Speed thresholds), hand-written in `pipeline/manual/` and validated by the pipeline. Mechanics only. | 3 |
| DAT-F22 | **Curiosities and the Grand Quiz bank** (D144, D173): hand-written curiosities about the games, the anime and the franchise, in the owner's words in both languages, each with a source (a link wherever possible); a curiosity may carry questions, each with four answers, the correct one and a difficulty. In `pipeline/manual/`, validated by the pipeline. Feeds the book of curiosities (ARC-F23) and the Grand Quiz (QUZ-F08). Competitive facts only when they don't expire (D186). Every hand-written question names its source, and the pipeline stops on one without it or without four different answers and one marked correct (D191). | 6 |
| DAT-F23 | **Portrait index** (D160): for every Pokémon and form, which Pokémon Mystery Dungeon portraits exist in PMDCollab's SpriteCollab repository (expressions, shiny) with the artist credited for each, read from the repository's tracker and credit files at a pinned commit and mapped to our IDs (forms through a small hand-written map in `pipeline/manual/`). Only the index is written; the images stay linked. | 1 |
| DAT-F24 | **Delphox's questions** (D161): the reading's question pool, each answer with the points it adds to natures, types and shapes, hand-written in both languages in `pipeline/manual/` and validated by the pipeline. | 6 |
| DAT-F25 | **World Champions** (D162): for each VGC World Championships from 2011, Masters division: year, place, game and regulation, the champion's name and country, and the six Pokémon of the winning team as form IDs with their items, each with its set where the published list shows it; the pipeline derives each battle-only form from Showdown's data (D163); every fact with a source link; hand-curated in `pipeline/manual/` and validated by the pipeline. From Phase 3 the CIRCUS's «Campeón» label reads its World Championships winners from it. | 1 |
| DAT-F26 | **Pokédex entries** (D179, D187): for every Pokémon, the distinct Pokédex entries of the games in Spanish and English, with its own name and its evolution family's names marked so they can be hidden; without the entries of a hand-written list of excluded ones; and, for each entry, the Pokémon whose entries share most words with it, computed by the pipeline for the list of eight. Only for the riddles (QUZ-F04). | 6 |
| DAT-F27 | **Regional forms for the games** (D182): the 57 regional forms with their full names in both languages, types, height, weight, abilities, generation and evolution stage from the sources (D190: no colour). Spanish names missing in PokéAPI are built by rule («Growlithe de Hisui»); only Paldea's three Tauros have a hand-written label. | 6 |
| DAT-F28 | **PokéConexión's catalogue of groups** (D184): each kind of group with its tier (hand-written), its name in both languages and its members: computed from the data where possible (types, regional forms, ×4 weaknesses, how a Pokémon evolves, gender, abilities, weight) and hand-written for famous sets the data doesn't name (the Tapus, starters, fossils…), in `pipeline/manual/`. It also prepares the boards (D191): a few thousand that pass every rule of QUZ-F18, stored as lists of Pokémon and groups; the daily takes one by date, Unlimited one at random. The pipeline stops on a group with fewer than four members or a name missing in either language. | 6 |
| DAT-F29 | **Rarest facts** (D196): for every Pokémon and form, its few rarest facts in order, prepared by the pipeline from data already collected: abilities, type combinations, ways of evolving and moves that few others have, and extremes of base stats, height and weight, among all Pokémon or, failing that, within its type or generation, so that none is left without one. Shared traits are counted by evolution family, so a pre-evolution doesn't make one less rare. Each fact is a kind and its values, never a sentence. | 2 |

### Rules

- Every entity has a stable English ID, used in URLs and references (D17).
- Data is split into small files loaded on demand (D18). A Pokémon page never loads the whole Pokédex.
- Images are referenced by URL, never stored in the repository (D18, D40).
- Each field comes from exactly one source (D36). Spanish gaps are filled from the overrides file or fall back to English, and the build reports them (D44).
- Refreshing the data is a single, documented command run by hand (D18). Running it twice with the same sources gives the same files.
- Hand-maintained lists (DAT-F07, DAT-F08, DAT-F11, DAT-F13) live in the repository as small, readable files.
- **An old regulation never passes for the current one** (D156): once the regulation file's end date has passed without an update, every place that names the current regulation says the data is pending; a weekly CI check warns the owner when Showdown's data has a newer Champions regulation.
- Our own texts (DAT-F17, DAT-F18, and the PANTHEON's texts in DAT-F19) are written by the owner in both languages; they are not game data, so X-02's fallback to English never applies to them: both languages are required.
- The type tier file must contain every combination exactly once, with valid types and tiers; otherwise the build stops. Order doesn't matter: Fire/Flying and Flying/Fire are the same combination.

### Acceptance criteria

- **DAT-F01** *Given* the pipeline has run, *then* every Pokémon from #1 to the latest has an entry with Spanish and English names, and Ninetales has two forms (standard and Alolan) under number 38.
- **DAT-F04** *Given* the pipeline has run, *then* every item in PokéAPI's data has an entry with its category; Sitrus Berry and Choice Scarf are battle items available in the current game, Choice Band is a battle item not available in it, Charizardite Y links to Mega Charizard Y, and the Bicycle is an item with names, description and category only.
- **DAT-F05** *Given* the pipeline has run, *then* every form has a learnset, and each move in it says whether it is available in the current VGC game.
- **DAT-F08** *Given* the regulation file's end date has passed, *when* I open a Current team's warnings, *then* a notice says the regulation may have changed and its data is pending (D156); a Free team shows no notice.
- **DAT-F09** *Given* the pipeline has run, *then* the data version file contains the build date and the source game.
- **DAT-F13** *Given* the tier file is missing one combination or lists one twice, *when* the pipeline runs, *then* it stops and names the combination.
- **DAT-F14** *Given* the pipeline has run, *then* every Pokémon and form has its Champions singles, National Dex and Doubles tiers exactly as in the pinned Showdown data, or an explicit empty value; Pokémon not legal in Champions have no Champions tier; Mega Kangaskhan's Doubles tier is DUber from Generation 7. *Given* the 2026-12-14 data (`@pkmn/dex` 0.11.3), *then* Darmanitan's best tiers are DUU (Generation 5) and UU (Generation 8), Galarian Darmanitan's are no doubles record and Uber (Generation 8), and Garchomp's are DOU (Generation 7) and Uber (Generation 4).
- **DAT-F17** *Given* a glossary term missing its English or Spanish definition, or linking to a fundamentals page that doesn't exist, *when* the pipeline runs, *then* it stops and names the term.
- **DAT-F23** *Given* the pipeline has run, *then* every Pokémon from #1 to the latest has at least a Normal portrait listed with its artist; a listed portrait with no credit stops the build and names it.
- **DAT-F24** *Given* an answer that adds points to a nature, type or shape that doesn't exist, or a question missing its Spanish or English text, *when* the pipeline runs, *then* it stops and names the question.
- **DAT-F25** *Given* a team with fewer than six Pokémon, a form that doesn't resolve, two entries for one year, or a fact without a source, *when* the pipeline runs, *then* it stops and names the year.
- **DAT-F15** *Given* the archive has been processed, *then* each Pokémon with a VGC record has its best rank with format and month, a Pokémon never used in VGC has none, and two runs give the same file.
- **General** *Given* the pipeline runs twice with the same sources, *then* the output files are identical.

**Testing approach:** validation tests on the generated files (schema checks, no missing IDs or names, references between files resolve); snapshot tests on a few known Pokémon.

### Out of scope

Live querying of external APIs from the browser (A4); data for spin-off games; anime or card-game data.

---

## M2 — Pokédex · BIBLIOTHECA (`ARC`) · Phase 1

**Purpose.** The Pokédex: look up any Pokémon, move, ability or item, in Spanish or English, with a competitive emphasis.

### Features

| ID | Feature | Phase |
| --- | --- | --- |
| ARC-F01 | **Pokémon list.** Each item shows image, number, name and types. The competitive view is the default (D12); "Show all" reveals every Pokémon. | 1 |
| ARC-F02 | **List filters and sorting.** Filter by type (one or two), generation, name, category (D109) and World Champions (D162); sort by number, name, each base stat and stat total. The view, filters and sort are kept in the URL. | 1 |
| ARC-F03 | **Pokémon entry.** Independent sections (R16): header, base stats, abilities, type effectiveness, evolution chain, learnable moves (D10). | 1 |
| ARC-F04 | **Form selector.** Switches all sections to the selected form; each form has its own URL (e.g. `/pokedex/ninetales-alola`). | 1 |
| ARC-F05 | **Previous and next** entry by National Pokédex number. | 1 |
| ARC-F06 | **Moves list** with filters (type, category, name, and a "spread moves" filter) and sorting. | 1 |
| ARC-F07 | **Move detail page.** All move data and description, and the Pokémon that can learn it, marking those that learn it in the current game. | 1 |
| ARC-F08 | **Abilities list and detail page.** Description and the Pokémon that have it (regular or hidden). | 1 |
| ARC-F09 | **The ARMAMENTARIUM: items list and detail page** (D99, D100). The list opens on items available in the current game; "Show all" reveals every item, marking those not available in the current game; filters by category and name; view and filters are kept in the URL. A battle item's page shows its description, category, whether it is available in the current game, and the Mega form it unlocks or the Pokémon it works for, each linked. Any other item's page shows its description, category and icon. Berries are in the HERBARIUM (ARC-F17), not among the ARMAMENTARIUM's chapters (D111). | 1 |
| ARC-F10 | **Type chart page.** Full 18×18 chart; pick one or two defending types to see what hits them. | 1 |
| ARC-F11 | **"Add to team" button** on a Pokémon entry (D28). | 2 |
| ARC-F12 | **VGC in the competitive section** (ARC-F14, D13, D83): current usage rank and percentage, best VGC record (DAT-F15) and common sets (CMP-F02), each with source and period. How the Pokémon is played is explained on its usage page in the ATHENAEUM: by Noctowl from Phase 6 (AIA-F10, D165); the side menu's connection opens that page from any entry (X-17, D193). | 3 |
| ARC-F13 | **Type tier** (D71): every entry shows the tier of its type combination (S to F) next to its types, with a short note that it is the site's own assessment, mixing competitive and general play. Each form shows the tier of its own types. | 1 |
| ARC-F14 | **Competitive section** (D83): a section of its own in every entry, in three parts, in this order: **VGC** (ARC-F12, from Phase 3), **Doubles** (Smogon Doubles tier with its generation) and **Singles** (Champions and National Dex tiers); Doubles and Singles each end with the **best tier ever** and its generation, marked as that generation's final tier, or «Sin registro» (D164). Plain text, credited to Smogon; "—" when a value is missing; each form shows its own values. Until Phase 3 the section shows Doubles and Singles only. | 1 |
| ARC-F15 | **The PANTHEON** (D108, D110): a book of four chapters (Legendary, Mythical, Ultra Beast, Paradox), Legendary split into Sub-legendary and Restricted; for each, its written text, its members and whether it is allowed in the current regulation. | 1 |
| ARC-F16 | **Category label** (D109, D110): a bookmark on the entry of every Pokémon with a category ("Legendario · Restringido", "Singular"…), linking to its PANTHEON group, with a short note where the lore differs from the label. | 1 |
| ARC-F17 | **The HERBARIUM** (D111): the book of berries, in chapters by battle use, opening on all berries; each berry page a two-page spread (names, flavours, firmness, size; battle effect, Natural Gift, Fling, availability in the current game), with bookmarks for its functions and, from Phase 3, "commonly used". | 1 |
| ARC-F18 | **Aegislash bookend** (D117): Aegislash in Shield Forme as the bookend of the ARMAMENTARIUM on the shelf; when the book is taken, it switches briefly to Blade Forme. Decorative only. | 1 |
| ARC-F19 | **Your marks** (D121): mark any page of any book (a Pokémon or form, a move, an ability, an item, a berry), with an optional note of up to 200 characters; the mark shows as the ribbon sewn into the book's spine; "My marks" is a filter of the List view across every book, showing each note. Stored in the browser; in the full backup from Phase 2. | 1 |
| ARC-F20 | **Navigation bar** (D122): on every page of the *Historia Naturalis*, previous and next in National Pokédex order (ARC-F05) with number and name, a search box that jumps to a Pokémon of the book by name or number, and the List view's filters (type, generation, category), which open the List view already filtered. One row on phones. | 1 |
| ARC-F21 | **Two books open** (D123): "Compare" on an entry, then a second Pokémon; each is condensed into one page, side by side: header, base stats with each difference marked, type effectiveness with the differences marked, abilities; a form selector on each side; stacked on phones. "Compare in battle" opens ABACUS's matchup grid (CMP-F07) with both, from Phase 3. | 2 |
| ARC-F22 | **The laurel** (D162): on the entry's left page, a laurel for each form that won the VGC World Championships (Masters division), one wreath per win, each naming its year, also shown on that form's tab; never on a form that didn't win. A battle-only form that won (Mega Evolution, Primal Reversion, Zacian's Crowned forme) shares the win with the form it comes from, so both carry the laurel (D163). Choosing it turns to the World Champion page: per win, newest first, year, place, game and regulation, the champion and country, the team of six linking to their entries with this form highlighted, its set where published, and the source; from Phase 3 «Abrir en LEGIO» and «Ver la final», which opens that final in the CIRCUS's finals playlist (CIR-F10), or «Sin vídeo oficial» / "No official video" as plain text when the final has none (D169). The List view gains the «Campeones del mundo» filter (ARC-F02). | 1 |
| ARC-F23 | **The book of curiosities** (D173): on the shelf of other books, «Curiosidades» / "Curiosities" (Latin title at the names review), route `/curiosities`, presented by Mew; short facts about the games, the anime and the franchise from DAT-F22, each with its source; opened like every book (codex, chapters, List view). Linked from the Grand Quiz's review and Mew's lifeline. | 6 |

### Entry sections (ARC-F03)

| Section | Contents |
| --- | --- |
| Header | Image, number, name (active language, with the other language shown smaller), types with their type tier (ARC-F13), form selector |
| Base stats | Six stats with bars, and the total |
| Abilities | Each ability with a short description and a link to its page; hidden ability marked |
| Type effectiveness | Weaknesses (×4, ×2), resistances (×½, ×¼) and immunities. A note appears when an ability can change them (e.g. Levitate). |
| Evolution chain | Every stage with its condition (level, item, trade…), each linking to its entry |
| Learnable moves | Every move the Pokémon has learned in any game, with type, category, power, accuracy and how it is learned; moves available in the current game are marked, and a filter shows only those (D32); filterable and sortable |
| Competitive | VGC (from Phase 3): current usage rank, best VGC record, common sets. Doubles: Smogon Doubles tier and its generation. Singles: Champions and National Dex tiers. Each with the best tier ever (ARC-F14, D164) |
| World Champion | Only for forms that won (D162): each win with its year, place, champion and team of six, and the source; an extra page reached from the laurel (ARC-F22) |

### Rules

- A Pokémon is defined by its National Pokédex number; forms are shown within one entry (D11).
- The competitive view contains fully evolved Pokémon plus the hand-maintained middle evolutions (D12, DAT-F07). The ARMAMENTARIUM's default view, likewise, contains the items available in the current game (D100).
- Display names follow the active language; links always use English IDs (D17).
- New sections can be added to the entry without changing existing ones (R16).
- **Every section of the BIBLIOTHECA is a book** (D110): opened the same way, with chapters, thumb index and the List view; labels are bookmarks.
- **Marks are not labels** (D121): a user's mark is the ribbon in the spine, private and shown only to that user; labels are tabs on the page edge, the same for everyone. Notes are plain text, never rendered as HTML (D98).
- **The comparison states facts, never a verdict** (D123): no "better" or "winner"; the battle side is ABACUS's.
- **The laurel belongs to the form** (D162): a form carries it only if it played a winning World Championships final in the Masters division; the species never inherits it from a permanent form; a battle-only form shares its win with the form it comes from (D163). Its page states what was won, never a verdict, and is separate from the competitive section, which stays Smogon's data (D83).
- **Category labels come from the competitive data** (D109), never from the games' legendary flag; one label per Pokémon. Mythical is never shown as a kind of Legendary.

### Data

Reads DAT-F01 to DAT-F08, DAT-F10, DAT-F13, DAT-F14, DAT-F19, DAT-F20 and DAT-F25; from Phase 3, usage data (DAT-F12) and VGC usage history (DAT-F15). Writes only the user's marks and notes, in the browser (ARC-F19, D121).

### Connections

Global search (M0) links here. ARC-F11 sends a Pokémon to the teams hall, LEGIO (M3). M4 adds the competitive section (ARC-F12) and receives the two Pokémon of a comparison in its matchup grid (ARC-F21, CMP-F07). Marks join the full backup in Settings (SHL-F11).

### Acceptance criteria

- **ARC-F01** *Given* I open the Pokédex, *then* I see the competitive view; Charizard and Porygon2 appear and Charmander doesn't. *When* I choose "Show all", *then* Charmander appears.
- **ARC-F02** *Given* I filter by Fire and sort by Speed, *when* I copy the URL and open it in a new tab, *then* I see the same filtered, sorted list.
- **ARC-F04** *Given* the Ninetales entry is open, *when* I select the Alolan form, *then* types, stats, abilities and moves change to Alolan Ninetales and the URL becomes `/pokedex/ninetales-alola`.
- **ARC-F03** *Given* the Gengar entry, *then* the type effectiveness shows Ground as ×2 and Normal and Fighting as immune.
- **ARC-F07** *Given* the Flamethrower page in Spanish, *then* it is titled "Lanzallamas" and lists Charizard among the Pokémon that learn it.
- **ARC-F18** *Given* the shelf view, *when* I take the ARMAMENTARIUM, *then* the bookend shows Blade Forme briefly and returns to Shield Forme; *given* reduced motion, *then* it swaps without moving; a screen reader does not announce it.
- **ARC-F17** *Given* I open the HERBARIUM, *then* every berry appears, including those not in the current game, each in one chapter; *given* a berry page, *then* its availability in the current game is shown as a fact and not as a bookmark.
- **ARC-F16** *Given* the entries of Zacian, Landorus, Mew, Nihilego and Flutter Mane, *then* they show "Legendary · Restricted", "Legendary · Sub-legendary", "Mythical", "Ultra Beast" and "Paradox", each linking to its PANTHEON group.
- **ARC-F15** *Given* the current regulation bans Restricted Legendary and Mythical Pokémon, *when* I open the PANTHEON, *then* those groups are marked as not allowed and the others as allowed.
- **ARC-F09** *Given* I open the ARMAMENTARIUM, *then* Choice Scarf appears and Choice Band doesn't; *when* I choose "Show all", *then* Choice Band appears, marked as not available in the current game. *Given* the Charizardite Y page, *then* it links to Mega Charizard Y. *Given* the Bicycle's page, *then* it shows its description and category in both languages, or the English text marked.
- **ARC-F10** *Given* I pick Water and Ground as defending types, *then* Grass shows ×4 and Electric shows ×0.
- **ARC-F13** *Given* the Gengar entry (Ghost/Poison), *then* its header shows tier B with the note that it is the site's own assessment. *Given* Alolan Ninetales (Ice/Fairy), *then* it shows tier D, while standard Ninetales (Fire) shows tier B.
- **ARC-F14** *Given* the Incineroar entry, *then* the competitive section shows Doubles: DOU (Generation 9), and its Singles tiers, credited to Smogon. *Given* Mega Kangaskhan, *then* Doubles shows DUber (Generation 7). *Given* a Pokémon not legal in Champions (e.g. Amoonguss in the 2026-11 data), *then* its Champions tier shows "—". *Given* Charizard's entry, *when* I select Mega Charizard Y, *then* the Mega's own values are shown. *Given* Darmanitan's entry, *then* Doubles ends with «Mejor tier: DUU (tier final de la 5.ª generación)» and Singles with UU (8.ª generación); *given* Galarian Darmanitan, *then* its doubles best tier shows «Sin registro».
- **ARC-F19** *Given* I mark Incineroar with the note "¿Fake Out en Champions?" and Choice Scarf with no note, *when* I reload and choose "My marks" in the List view, *then* both appear, Incineroar with its note; the ribbon shows on both pages and no label changes. *When* I remove a mark, *then* it leaves the list.
- **ARC-F20** *Given* Charmander's page, *then* the bar shows previous #003 Venusaur and next #005 Charmeleon; *when* I type "25" or "Pikachu" in its box, *then* Pikachu's page opens; *when* I choose Fire in its filters, *then* the List view opens filtered by Fire, with the filter in the URL.
- **ARC-F21** *Given* Charizard's entry, *when* I compare it with Blastoise, *then* both appear on one page each, side by side, Speed shows Charizard +22, and Rock ×4 is marked only on Charizard; *when* I select Mega Charizard Y on the left, *then* only the left side changes; *when* I close the comparison, *then* Charizard's spread returns. (Phase 3) *When* I choose "Compare in battle", *then* ABACUS's matchup grid opens with both.
- **ARC-F22** *Given* the entries of Alolan Marowak and Marowak, *then* the laurel shows on Alolan Marowak's page and, on Marowak's page, only on the Alolan form's tab. *Given* Incineroar, *then* three wreaths show (2022, 2019, 2018) and its page lists 2022, 2019 and 2018 in that order, each with six Pokémon and a source. *Given* Pachirisu, *when* I choose the laurel, *then* the page turns to the 2014 win with Sejun Park's team and Pachirisu highlighted. *When* I choose «Campeones del mundo» in the List view, *then* Alolan Marowak appears and Marowak doesn't.
- **ARC-F22/D163** *Given* the 2026 win, *then* Dragonite and Mega Dragonite both show the laurel, Eternal Flower Floette and Mega Floette both show it and Floette doesn't; *given* Garchomp, *then* it shows three wreaths (2026, 2014, 2012) and Mega Garchomp shows no laurel.
- **ARC-F12** (Phase 3) *Given* usage data is loaded, *then* the VGC part shows the current rank and percentage and the best VGC record with format and month, each naming its source and period; a Pokémon never used in VGC shows "Sin registro VGC".

**Testing approach:** unit tests for type effectiveness and filtering logic; end-to-end tests for list, entry, form switch and detail pages in both languages; prerender check that every entity page is generated.

### Out of scope (for now)

Pokédex flavor text (used only by AENIGMA's riddles, D179), locations and encounter data (for Pokémon and for items), sprites from every game and cries. Comparing two Pokémon was here until D123 (ARC-F21). Any of them can be added later as a new entry section (R16).

---

## M3 — Teams · LEGIO (`STR`) · Phase 2

**Purpose.** Build VGC teams, keep them in the browser, and understand their strengths and weaknesses. The team built here is the one every other hall works with (X-12): calculating damage with your own team is one of the platform's core motivations (R20).

### Features

| ID | Feature | Phase |
| --- | --- | --- |
| STR-F01 | **Team library.** List of saved teams (name, author if any, the six Pokémon, last edited), with tags, filters, search and sort (STR-F36, STR-F37). Create, rename, duplicate and delete (delete can be undone). | 2 |
| STR-F02 | **Team editor.** Up to six slots. Each slot: Pokémon and form, ability, held item (including Mega Stones), four moves, nature, and stat spread in the team's stat system (STR-F18). Level is always 50. Final stats are calculated and shown. | 2 |
| STR-F03 | **Smart pickers.** Searchable choices for Pokémon, abilities, items and moves. Move choices are every move the Pokémon has ever learned; in the regulation format, moves not available in the current game are marked. Item choices are battle items; in the regulation format, items not available in the current game are marked (D101).  The Pokémon picker also has the competitive filters (STR-F34). | 2 |
| STR-F34 | **Competitive filters** (D150): a filter panel in the Pokémon picker, beside the name search, with six filters that combine, all applied at the same time (D177): **base Speed** above or below a number, a member of the team or any Pokémon (base stat only; the same base Speed shown apart as a possible tie); **learns a move** (one or more, all required, in the team's format); **ability** (D177: one or more, hidden included, any of them; an ability only its Mega Evolution has is labelled); **type and resistance** (has one or two types; resists, is immune to or is not weak to one or more types, all required, abilities included: a result that relies on an ability names it, and one ability must meet every condition, D177); **provides** a doubles role (Tailwind, Trick Room, slows the opponent, Fake Out, Intimidate, redirection by move or ability, a spread move optionally of a type, priority; DAT-F11); **Smogon tier** (D167): a list (Generation 9 singles, Generation 9 Doubles, Champions singles, National Dex) and a tier, read as "allowed in" it (that tier and every tier below, without the BL above; NFE and LC count as the lowest; unranked values at their level), each result showing its tier; Pokémon with no tier in that list are left out. Opened from the analyses with the filter set: a shared weakness (STR-F08) → resists or is immune to it; a missing essential (STR-F11) → provides it; a member in the speed tiers (STR-F10) → base Speed against that member. Results in National order, or by base Speed when that filter is on; the filters can be cleared or changed. | 2 |
| STR-F04 | **Rule warnings** (D27). In every format: moves the Pokémon can never learn, impossible abilities and invalid spreads. In the regulation format only: duplicate species, duplicate items, and Pokémon, moves or items not legal in the current regulation (D101). Warnings never block editing or saving. | 2 |
| STR-F05 | **Import from Showdown text.** Paste the text and the team is created. Lines that can't be read are reported; the rest is imported. Lines left out get the defaults stated in the rules below, and the import says what it assumed. EV spreads imported into a Stat Point team are converted (STR-F19), with a warning when the conversion isn't exact. Available from the team library and from the active-team strip; an imported team becomes the active team. | 2 |
| STR-F06 | **Export to Showdown text**, with one-click copy. Every member includes `Level: 50`, so the text imports correctly anywhere. Author and notes are not part of Showdown text and are left out. | 2 |
| STR-F07 | **Backup:** export all teams to a file and import them back, replacing the library (D155). The same file as the full backup in Settings (SHL-F11, D112). | 2 |
| STR-F08 | **Defensive analysis.** For each of the 18 attacking types: how many members are weak, resistant or immune; shared weaknesses are highlighted. Abilities that grant immunity (e.g. Levitate, Flash Fire) are counted. Shown for the whole team, with each member's values side by side (D72). | 2 |
| STR-F09 | **Offensive coverage.** Which types the team's damaging moves hit super-effectively, and which types nothing hits super-effectively. Shown for the whole team, with each member's contribution (D72). | 2 |
| STR-F10 | **Speed tiers.** Each member's final Speed, ordered, with views for +1, −1, Tailwind and Choice Scarf, and a Trick Room view (reversed order). | 2 |
| STR-F11 | **Doubles essentials.** For each category (speed control, Fake Out, Intimidate, redirection, spread moves, Protect, priority) whether the team has it and which members provide it (DAT-F11). | 2 |
| STR-F12 | **Add from the Pokédex.** Receives a Pokémon from ARC-F11 into a new or existing team (D28). | 2 |
| STR-F13 | **Live analysis.** All analyses update immediately as the team changes. | 2 |
| STR-F14 | **Autosave.** Changes are saved in the browser automatically; no "Save" button (D34). | 2 |
| STR-F17 | **Team format** (D32). Each team is either **Free** (all Pokémon, every move ever learned, no legality warnings) or **Current regulation** (the same choices, plus the regulation warnings in STR-F04). New teams use the current regulation; the format can be changed at any time. Both formats play by the same rules (D154): switching changes only the warnings, never stats or damage. There are no other formats: past regulations can no longer be played. | 2 |
| STR-F23 | **Import from a PokéPaste link** (D95). The import box accepts Showdown text or a `pokepast.es` link. With a link, the paste is read and its text goes through the same importer as STR-F05; the paste's title becomes the team name (or "Equipo importado" if it has none) and its author and notes fill STR-F25. If the paste can't be read (no connection, wrong link, site down), the message says so and suggests pasting the text instead. Works from the library and the active-team strip; the team becomes active, as in STR-F05. | 2 |
| STR-F24 | **Team sheet** (D95). A read-only view of a team, as clear as a PokéPaste page in the academy's design: team name, author and notes; for each member its image, name, types, item, ability, nature, spread in the team's stat system, final stats and four moves. Two or three columns on wide screens, one on phones; prints cleanly. Opened from the library and the editor. The game plan (STR-F28, STR-F29) can be shown as a section, off by default (D126). | 2 |
| STR-F25 | **Author and notes** (D95). Each team can have an author and free-text notes, both optional, editable in the editor, kept in the backup (STR-F07) and filled by a PokéPaste import. | 2 |
| STR-F26 | **Export to PokéPaste** (D95). Creates a new paste with the team's Showdown text (STR-F06), its name as title, its author and notes, and opens it in a new tab with its link ready to share. It asks first, because a paste can be read by anyone with the link and can't be changed or deleted from here. Optional: it may move to a later phase without blocking Phase 2. | 2 |
| STR-F27 | **Versions and variants** (D124): save a version by hand with a name and optional note; create a variant from the team or a version, in the same family; the library groups a family and shows its core and flexible slots; compare any two (members in and out, each member's changes, and the analysis differences); restore a version, keeping the current state as a version first. | 2 |
| STR-F28 | **Openings** (D126): name, two leads and two in the back chosen from the six, when to use it and the plan for turn 1; for each opening, the four's shared weaknesses, speed order (normal, Tailwind, Trick Room) and doubles essentials. Several per team. | 2 |
| STR-F29 | **Matchups** (D126): tips against a Pokémon or, from Phase 3, a formation, with one of the team's openings recommended; from Phase 3, the threat list (STR-F21) shows the note on that threat's row; from Phase 4, keys of a COLOSSEUM battle can be saved here (LAB-F20, D172). | 2 |
| STR-F30 | **Formation and checklist** (D125): choose the team's formation (optional, one), shown as a label in the library; its checklist of premises, each ticked or not with the member that covers it, and a link to its fundamentals page. No recognition, no change to the analyses. | 3 |
| STR-F31 | **A spread's reasons** (D128): each member keeps the benchmarks its spread was made for, shown in the editor and on the team sheet as plain lines recalculated with the current spread (a line that no longer holds is marked), with "Optimize again". | 3 |
| STR-F32 | **The rival** (D148): at most one team is the rival; "Make rival" on a team or on the match board's opponent; it loads by default as the other side in the match board and the COLOSSEUM; marking a new rival takes the label off the old one, which stays an ordinary team; marking a team with versions or variants uses a fixed copy; while it is the rival it has no versions, variants, formation or game plan; assumed values stay marked until edited. | 3 |
| STR-F33 | **Test in the Colosseum** (D137): from the editor, opens the COLOSSEUM's battle setup with this team, as "Calcular" opens ABACUS. | 4 |
| STR-F20 | **Active team** (X-12, D68). Choose the active team from the library or the strip; switch or clear it at any time. The strip shows the six Pokémon, opens the team in LEGIO, and offers to create or import a team when none is active. | 2 |
| STR-F35 | **Back to the previous team** (D151): the strip remembers the team active before the current one and offers «Volver a [nombre]» / "Back to [name]"; one click makes it active and the two swap places. Set whenever the active team changes (choosing, importing, creating, opening a CIRCUS team); remembered across visits; gone if that team is deleted; never the rival. | 2 |
| STR-F36 | **Tags** (D152): personal labels on a team, free text up to 24 characters, several per team; tags in use are suggested as you type, with «En construcción» / "In progress" ready-made; a tag can be renamed or deleted on every team at once. Edited in the editor and the library; shown as text chips. A new variant copies its team's tags; versions don't keep them. In the backup; never in Showdown text or PokéPaste. | 2 |
| STR-F37 | **Finding a team** (D152): filters that combine, by tag (all chosen), Pokémon (teams with all chosen, any form), format, teams with warnings and, from Phase 3, formation; search by name; sort by last edited (default), name or date created; all kept in the URL. Each team in the list shows its six Pokémon, name, tags, family grouping, format, active or rival mark, formation (Phase 3) and its number of rule warnings (STR-F04). | 2 |
| STR-F15 | **Benchmarks.** Speed tiers compared against popular threats in the regulation. | 3 |
| STR-F16 | **Fill from common set.** Fill a slot with a common set from usage data. | 3 |
| STR-F38 | **«Sugerir equipo» / "Suggest teammates"** (D176): with one to five members, opens the Pokémon picker for an empty slot as a list of partners, each with its facts against the current team: the **open weaknesses** it resists or is immune to (attacking types that more members are weak to than resist or are immune to; an immunity from an ability names the ability), the open weaknesses it repeats, the missing doubles essentials it can provide in the team's format (STR-F11), and how often it is used together with each member (CMP-F02), pair by pair, with source and period. Listed are the Pokémon that answer an open weakness, provide a missing essential or are used with a member; the team's own Pokémon are left out. Sorted by one named fact at a time (open weaknesses answered, essentials provided, fewest repeated, used with a chosen member, base Speed, National number), opening on open weaknesses answered, ties in National order. The competitive filters (STR-F34) still apply. Choosing one fills that slot only; the facts are recalculated for the next. | 3 |
| STR-F18 | **Stat system per team** (D38). Stat Points (66 total, 32 per stat, IVs fixed at 31; default) or EVs and IVs (510 total, 252 per stat, IVs 0–31). Changing the system converts every spread (STR-F19). | 2 |
| STR-F19 | **Spread converter.** Shows a spread in both systems side by side (`EVs = 8 × SP − 4`). Stat Points to EVs is exact; EVs to Stat Points warns when an IV isn't 31 or the total exceeds 66, and asks which stat to trim. Available inside the editor and as a standalone tool. | 2 |
| STR-F21 | **Threat list** (D69). The most-used Pokémon of the regulation, each with its most common set, against the team: which members can KO it and how reliably, which members it can KO, and who moves first. Threats no member handles are highlighted. Needs usage data (CMP-F02) and the calculator (CMP-F03). | 3 |
| STR-F22 | **Calculate from the team** (D69). Each member, and each row of the threat list, has a "Calcular" action that opens ABACUS with that matchup already loaded. | 3 |

### Rules

- A team has at most six Pokémon; analysis works with any number from one to six.
- Format rules (level 50, species clause, item clause, legality) come from the regulation data (DAT-F08), not from code, so a new regulation needs only a data update (R17).
- Game availability never limits what can be built; it only adds warnings, and only in the regulation format (D27, D32).
- **One rulebook, two formats** (D154): Free and Current regulation use the same Champions rules; Free only widens what is allowed. A team is not tied to the regulation it was built under: when a regulation changes, a Current team is checked against the new rules.
- Spreads are always valid for the team's stat system: at most 66 Stat Points (32 per stat), or at most 510 EVs (252 per stat).
- **Missing lines in Showdown text** (STR-F05, STR-F23) follow Showdown's defaults: a stat missing from `EVs` is 0, a stat missing from `IVs` is 31, no `EVs` line means an empty spread. A member imported with an empty spread shows a note ("El texto no incluía reparto"). The `Level` line is ignored, because every team is level 50 (STR-F02); a level other than 50 is noted. Notes are information, not warnings (D27).
- Showdown text has no place for a team's name, author or notes; a PokéPaste link is how they travel with the team (STR-F23, STR-F26).
- PokéPaste is only contacted when the user pastes a link (STR-F23) or confirms an export (STR-F26). Teams stay in the browser (D3); PokéPaste is a way in and out, never storage.
- Analysis covers all six members. In VGC you bring six and choose four per game: **the trainer chooses the four** in an opening (STR-F28) and the code describes them; it never picks four, ranks openings or predicts the opponent (D126).
- **Versions are saved by hand** (D124); the rival has none (D148); restoring one first keeps the current state as a version, the only automatic save. Comparisons state facts, never a verdict.
- **The trainer filters; the code never picks** (D150): the competitive filters (STR-F34) narrow the picker's list and nothing else. Results are never ranked, scored or recommended; a filter opened from an analysis is shown and can be changed. «Sugerir equipo» (STR-F38, D176) keeps the rule: it lists partners with facts, sorted by one named fact the trainer can change, never by a combined score, and never fills a slot by itself. Speed filters use base Speed only, never a final stat. The Smogon tier filter (D167) is a search aid, not a format: it is not saved on the team, gives no warnings and covers only Pokémon, never a format's other bans. The picker follows the competitive view (D12) and, in the regulation format, shows only Pokémon legal in the current regulation, each with "Show all".
- **A formation is the trainer's choice** (D125): the code checks its premises as facts and never recognizes a formation, changes the analyses or picks Pokémon.
- **The game plan is private** (D126): never in Showdown text or a PokéPaste export; on the team sheet only when chosen.
- Deleting the active team leaves no team active; nothing else changes.
- **One team at a time in LEGIO** (D151): the active team. Switching is made quick (STR-F35); several teams are never shown side by side, except when comparing versions or variants (D124).
- **Tags have no behaviour** (D152): only the active team and the rival, role labels held by one team each, load a team anywhere; tags only sort and filter the library.
- **Team and member view** (D72): coverage (STR-F08, STR-F09) shows the whole team by default. Selecting a member shows that member's own coverage; deselecting returns to the team view.
- The threat list uses a neutral field by default (no weather, terrain, boosts or screens) and assembles each threat's set from its most-used item, ability, nature, spread and moves; the set used is always shown.
- Teams live only in this browser until accounts exist (D3). The backup (STR-F07) is how they move between devices.
- The analysis functions are independent of the screens, so the calculator (M4) and the AI assistant (M8) can reuse them.

### Data

Reads Pokémon, moves, abilities, items, learnsets, type chart, regulation data and doubles move categories; from Phase 3, usage data and the formation definitions (DAT-F21). Reads and writes teams, with their versions, families and game plans, in browser storage (D43); the active team is remembered as a preference.

### Connections

Receives Pokémon from M2. Provides the active team to every hall (X-12), above all M4 (calculator and strategy), and later M6 (sync) and M8 (assistant). Formations link to M4's fundamentals pages (D125); a member's spread reasons come from M4's optimizer (D128); the threat list shows matchup notes (D126); from Phase 4, an opening starts a test battle in M5 (LAB-F07). «Sugerir equipo» reads M4's usage data for Pokémon used together (STR-F38), and M8's Falinks builds on its facts (AIA-F13).

### Acceptance criteria

- **STR-F01** *Given* I delete a team, *when* I choose "Undo" in the message that appears, *then* the team is back unchanged.
- **STR-F04** *Given* a team in the regulation format where two members hold Sitrus Berry, *then* a duplicate-item warning appears on both, and I can still keep editing and the team is still saved.
- **STR-F04** *Given* a team in the regulation format where a member holds Choice Band, *then* that member shows a warning that the item is not available in the current game, and the team is still saved.
- **STR-F17** *Given* the same team, *when* I switch it to the Free format, *then* the duplicate-item and legality warnings disappear, while a move the Pokémon can never learn is still flagged.
- **STR-F34** *Given* an empty slot, *when* I filter the picker by base Speed above 100 and "provides Fake Out", *then* every result has base Speed over 100 and can learn Fake Out, in National order, and Pokémon with base Speed exactly 100 are shown apart. *Given* a team in the regulation format, *when* I filter by the move Trick Room, *then* only Pokémon that can learn it in the current game appear; *when* I switch the team to Free, *then* Pokémon that learned it in any game appear too.
- **STR-F34** *Given* a team where Ground is a shared weakness, *when* I choose Ground in the defensive analysis, *then* the picker opens with "resists or is immune to Ground" set, and Levitate Pokémon are among the results. *Given* Fake Out shows as missing in the doubles essentials, *when* I choose it, *then* the picker opens with "provides Fake Out" set. *When* I remove a filter, *then* the list widens and nothing else changes.
- **STR-F34** *Given* a Free team, *when* I filter by Smogon tier, Generation 9 singles, allowed in NU, *then* every result is NU, PUBL, PU, ZUBL, ZU, NFE or LC in that list, shows its tier, and no RU or NUBL Pokémon appears; a Pokémon not in Generation 9 does not appear. *When* I save the team, *then* no tier is stored and no warning is added.
- **STR-F34/D177** *Given* an empty slot in a Free team, *when* I filter by the ability Prankster and the move Tailwind, *then* Whimsicott and Tornadus are among the results and every result has both; *when* I add a second ability, *then* Pokémon with either ability appear. *When* I filter by "resists Ice" and "resists Fairy", *then* every result resists both, Steel and Fire types among them. *Given* a Pokémon that is immune to one chosen type only with one ability and resists another only with a different one, *then* it does not appear. *Given* an ability only a Mega Evolution has, *then* the result is labelled as the Mega's.
- **STR-F05** *Given* valid Showdown text for six Pokémon, *when* I import it, *then* the team has the same Pokémon, items, abilities, moves, natures and spreads. *Given* one line has an unknown move, *then* that line is reported and the rest is imported.
- **STR-F05/F06** *Given* a team, *when* I export it and import the text again, *then* the result is identical to the original.
- **STR-F05** *Given* a set with no `EVs` line, *when* I import it, *then* the member has an empty spread and a note saying the text had none. *Given* a set with `Level: 100`, *then* the member is level 50 and the level is noted.
- **STR-F23** *Given* a working PokéPaste link, *when* I paste it into the import box, *then* a team is created with the paste's six sets, its title as the team name, and its author and notes. *Given* a link to a paste that doesn't exist, or no connection, *then* I see a message that suggests pasting the text instead, and no team is created.
- **STR-F24** *Given* a team of six with author and notes, *when* I open its team sheet, *then* every member shows image, name, types, item, ability, nature, spread, final stats and moves, with the team name, author and notes above; *when* I print it, *then* it fits the page without the site's navigation.
- **STR-F25** *Given* a team with author and notes, *when* I export the backup and import it back, *then* author and notes are unchanged.
- **STR-F26** *Given* a team, *when* I choose "Exportar a PokéPaste", *then* I am told the paste will be public to anyone with the link; *when* I confirm, *then* a new tab opens on the new paste, with the team's text, name, author and notes.
- **STR-F08** *Given* a team with three Pokémon weak to Ground and none resistant or immune, *then* Ground is highlighted as a shared weakness. *When* I add a Levitate Pokémon, *then* it counts as immune to Ground.
- **STR-F08/F09** *Given* no member is selected, *then* coverage shows team totals. *When* I select Garchomp, *then* it shows Garchomp's own weaknesses and the types its moves hit super-effectively; *when* I deselect it, the team view returns.
- **STR-F10** *Given* a member with 100 final Speed, *when* I open the Tailwind view, *then* it shows 200.
- **STR-F19** *Given* a Stat Point spread of 32 Atk / 2 Def / 32 Spe, *when* I convert it to EVs, *then* it shows 252 Atk / 12 Def / 252 Spe, and the final stats are identical. *Given* 252 HP / 252 Atk / 4 Spe, *then* it converts to 32 / 32 / 1 with no warning.
- **STR-F18** *Given* a team in EVs, *when* I switch it to Stat Points, *then* every spread is converted and any inexact conversion is flagged on its member.
- **STR-F11** *Given* a team with Tailwind on one member and no Fake Out, *then* speed control shows as covered by that member and Fake Out shows as missing.
- **STR-F14** *Given* I edit a team and reload the page, *then* my changes are still there.
- **STR-F12** *Given* the Garchomp entry, *when* I choose "Add to team" and pick a team with a free slot, *then* Garchomp appears in that team.
- **STR-F35** *Given* team A is active, *when* I import a PokéPaste link, *then* the new team B is active and the strip offers «Volver a A»; *when* I choose it, *then* A is active and the strip offers «Volver a B». *Given* I reload the page, *then* the link is still there. *When* I delete B, *then* the link disappears.
- **STR-F36** *Given* a team tagged "Reg M-A", *when* I start typing "reg" on another team, *then* "Reg M-A" is suggested; *given* an untagged team, *then* «En construcción» is suggested. *When* I rename "Reg M-A" to "Regulación M-A", *then* every team with it shows the new name. *When* I create a variant, *then* it has the same tags. *When* I export to Showdown text, *then* no tag appears.
- **STR-F37** *Given* three teams, two with Incineroar and one of them tagged «En construcción», *when* I filter by Incineroar and that tag, *then* only that team is listed; *when* I copy the URL and open it in a new tab, *then* I see the same filtered list. *Given* a regulation team holding an item not available in the current game, *then* its row shows one warning, and the "with warnings" filter lists it.
- **STR-F20** *Given* no team is active, *when* I paste Showdown text from the strip, *then* a new team is created and becomes the active team. *Given* I delete the active team, *then* no team is active and the strip offers to create or import one.
- **STR-F27** *Given* a team, *when* I save a version "v1", replace Talonflame with Thundurus and save "v2", *then* comparing v1 and v2 shows Talonflame out and Thundurus in, and the analysis differences (for example, Tailwind still covered, Electric coverage gained). *When* I restore v1, *then* the team is v1 again and the state before restoring is a new version. *When* I create a variant from v2 and change its sixth member, *then* the library groups both teams, shows the five shared Pokémon as the core and the sixth slot as flexible. *Given* I only edit moves without saving a version, *then* no version is created.
- **STR-F28** *Given* a team with Incineroar, Rillaboom, Urshifu and Amoonguss, *when* I create an opening with Incineroar and Rillaboom as leads and the other two in the back, *then* it shows the four's shared weaknesses, their speed order in the normal, Tailwind and Trick Room views, and Fake Out covered by both leads.
- **STR-F29** *Given* a matchup note against Flutter Mane recommending my "Standard" opening, *then* it links to that opening. (Phase 3) *Given* Flutter Mane is on the threat list, *then* its row shows my note.
- **STR-F30/D132** (Phase 3) *Given* a team with a formation, *then* its checklist links to that formation's page in the ATHENAEUM.
- **STR-F30** (Phase 3) *Given* a team with the formation Trick Room and no member with the move Trick Room, *then* the setter premise is unticked; *when* I add a member with Trick Room, *then* it is ticked and names that member, and no analysis changes.
- **STR-F24/D126** *Given* a team with a game plan, *when* I open its team sheet, *then* the game plan is hidden until I choose to show it; *when* I export to Showdown text, *then* it is not included.
- **STR-F31** (Phase 3) *Given* a member whose spread was optimized against two benchmarks, *then* the editor and the team sheet show both lines; *when* I move 8 points out of HP, *then* a line that no longer holds is marked; *when* I choose "Optimize again", *then* ABACUS opens with the same benchmarks.
- **STR-F32** (Phase 3) *Given* an opponent on the match board, *when* I choose "Make rival", *then* it is saved as a team with its assumed values marked and is the rival; *when* I open the match board or the COLOSSEUM's setup, *then* it is the other side by default; *when* I make another team the rival, *then* the first loses the label and stays in the library; *given* I make one of my own teams with versions the rival, *then* a fixed copy becomes the rival and my team and its versions are unchanged; *given* a team is the rival, *then* "Save version" and "Create variant" are off.
- **STR-F21** (Phase 3) *Given* usage data and an active team, *then* each listed threat shows its set, the best KO chance any member has against it, and its best KO chance against each member. *Given* a threat that no member can KO in two hits and that outspeeds the whole team, *then* it is highlighted.
- **STR-F22** (Phase 3) *Given* a member with its item, ability, nature, spread and moves, *when* I choose "Calcular", *then* ABACUS opens with that member as the attacker, identical in every value.
- **STR-F38** (Phase 3) *Given* a team with only Garchomp, *when* I choose «Sugerir equipo», *then* Ice, Dragon and Fairy show as its open weaknesses, and each partner shows which of them it resists or is immune to, which it repeats, the missing essentials it can provide and how often it is used with Garchomp, with no combined score. *When* I choose a partner, *then* only that slot is filled, and opening it again shows the facts for the two members. *Given* a member with no usage data, *then* the list says so for that member and still shows types and essentials. *Given* a team of six, *then* «Sugerir equipo» is not offered.

**Testing approach:** unit tests for stat calculation in both systems (checked against `@smogon/calc`), the converter, every analysis, the competitive filters and the Showdown parser (including round-trip tests with real exported teams and real PokéPaste texts); end-to-end tests for building, importing, exporting and reloading a team; the PokéPaste requests are replaced by recorded responses in tests, so tests never depend on the live site.

### Out of scope

Team sharing by a PokéScientia link (needs M6; PokéPaste links cover sharing until then, STR-F26), team-preview simulation (the code choosing four of six; openings chosen by the trainer are in, D126), opponent prediction, recognizing a team's formation automatically or adapting the analyses to it (D125), filling several slots at once or a "synergy" score (D176), either/or between the competitive filters (D177), Showdown text with Spanish names (Showdown's format uses English names only), and reading teams saved inside Showdown or the game. Damage calculations live in M4; LEGIO links to them (STR-F22).

---

## M4 — Calculator and strategy · ABACUS, ATHENAEUM (`CMP`) · Phase 3

**Purpose.** Bring real competitive data into the platform: what people actually use, and how much damage attacks do, **above all with the owner's own team** (R20, D69). The ATHENAEUM also **teaches** (R23, D106): next to what is used, it explains how competitive play works, through fundamentals pages, roles on usage pages and a glossary (D107). Medium detail; specified fully before Phase 3 starts.

### Features

| ID | Feature | Phase |
| --- | --- | --- |
| CMP-F01 | **Usage overview.** Most used Pokémon in the current regulation, with usage rank and percentage. | 3 |
| CMP-F02 | **Common sets.** For each Pokémon: most used moves, items, abilities, spreads and teammates. Shown in the entry (ARC-F12) and usable to fill a team slot (STR-F16). | 3 |
| CMP-F03 | **Damage calculator** (D42). Attacker against one or two defenders, with the full doubles field: spread-move reduction, weather, terrain, screens, Helping Hand, Friend Guard, Tailwind, Ruin abilities and more; boosts, status, current HP, critical hits. Shows **all 16 rolls**, the % range, and the KO chance (OHKO, 2HKO…) including hazards and end-of-turn effects. The field is laid out by CMP-F26. Any team member can be calculated, Free teams included: what Champions lacks comes from earlier games' data and the result says so (D154). | 3 |
| CMP-F04 | **Calculator from a team.** The active team's six members are one click away as attacker, defender or partner (for combined damage), with all their values; any other saved team can be loaded too. Changes made in the calculator never alter the saved team unless saved back on purpose. | 3 |
| CMP-F05 | **Speed benchmarks** feeding STR-F15. | 3 |
| CMP-F06 | **Usage trends** over time, if the data source allows it. | 3 (stretch) |
| CMP-F07 | **Matchup grid.** Two Pokémon, all four moves each way, in one view. | 3 |
| CMP-F08 | **Scenario comparison.** The same attack under several conditions side by side (e.g. with or without Intimidate, Helping Hand, screens, a critical hit). | 3 |
| CMP-F09 | **Roll distribution chart** for any result. | 3 |
| CMP-F10 | **Combined damage.** Two attackers hitting the same target in one turn, with the exact combined KO chance. | 3 |
| CMP-F11 | **Accuracy-adjusted KO chance**, combining the KO chance with the move's accuracy. | 3 |
| CMP-F12 | **One against many.** One attack against the most-used Pokémon of the regulation. | 3 |
| CMP-F13 | **Formula explainer.** A step-by-step page showing how stats and damage are calculated for a chosen example. | 3 (stretch) |
| CMP-F14 | **One against the team.** A chosen Pokémon's attacks against each of the active team's six, with damage range and KO chance; and the reverse, each member's best attack against it. | 3 |
| CMP-F15 | **Your team in the metagame.** On each Pokémon's usage page, a short summary of how it fares against the active team, from the same calculation as the threat list (STR-F21). | 3 |
| CMP-F16 | **Fundamentals pages** (D107): one page per concept, starting with speed control, Trick Room, Protect, Fake Out, Intimidate, redirection, spread moves, weather and terrain, type matchups, and team structure. Each has the written explanation (DAT-F18) and a live part from usage data, such as the most used Pokémon providing that role in the current regulation, each opening its entry. From Phase 6, the type matchups page opens the wall with the current regulation's Pokémon: «Practicar en el Aenigma» (QUZ-F20, D175, D189), and the speed control page opens Higher or Lower in Only Speed with the current regulation's Pokémon (QUZ-F15, D183). | 3 |
| CMP-F17 | **Roles on usage pages** (D107): what each Pokémon does in doubles (speed control, Fake Out, Intimidate, redirection…), from the doubles categories (DAT-F11) and its common sets, each role linking to its fundamentals page. From Phase 6 the usage page also has Noctowl's explanation of how the Pokémon is played (AIA-F10, D165). | 3 |
| CMP-F18 | **Glossary page** (D107): every term of the glossary (DAT-F17), searchable, each linking to its fundamentals page when there is one. | 3 |
| CMP-F19 | **Spread optimizer** (D127): one Pokémon against a list of benchmarks (survive, KO, outspeed, move after under Trick Room), each with its opponent and field, added from any result ("Add as benchmark") or, with usage data, from a threat's common set; finds the smallest spread meeting all of them, and the nature unless fixed; leftover points to a chosen stat; each benchmark's exact result and every assumption shown; when not all can be met, what the best spread meets and what each missing one needs; one benchmark is the reverse calculation; "Apply to member" after confirmation, or, for a Pokémon in no team, add it with its spread to the team and slot the trainer chooses (D193). | 3 |
| CMP-F20 | **Copy result** (D129): every result copies as the community's standard result line, in English, as produced by `@smogon/calc`. | 3 |
| CMP-F21 | **The opponent's team** (D130): six quick fields (keyboard only, either language), a pasted Showdown text or PokéPaste link, or any saved team, **the rival by default** (D148); every value not given comes from the most common set (or a plain default before usage data) and is labelled as assumed; revealed values corrected with one click; "Save as team". | 3 |
| CMP-F22 | **The match board** (D130): the active team against the opponent's six; from Phase 4, "Play this match" opens a COLOSSEUM battle against that opponent (D138); for each pair the best attack each way with range and KO chance and who moves first, computed in the background in under a second; one click to the full calculation and back; one field bar for the whole board; an optional match state (current HP, stat changes) kept across reloads until cleared. Works on phones. | 3 |
| CMP-F23 | **The learning path** (D131): "Start here" leads through the beginner pages, then the fundamentals, then the formation pages, in order; previous and next lesson and the reader's place on each page; "Skip to the fundamentals"; pages read marked in the browser. Every page stays reachable directly. | 3 |
| CMP-F24 | **Formation pages** (D132): one per formation (DAT-F21), with the written part and a live part listing, for each premise, the most used Pokémon providing it in the current regulation; linked from LEGIO's checklist, with "Build with this formation". Two or three fixed **sample games** per formation, from the official channels, each with one line on what to watch for and its teams openable in LEGIO (D149). | 3 |
| CMP-F25 | **Past regulations** (D133): the usage overview's regulation selector also lists past regulations, each with its final ranking, dates and most used Pokémon, from the usage history. | 3 |
| CMP-F26 | **The field panel** (D153): the field sits between attacker and defender. Whole-field conditions (weather, terrain, Trick Room) on top; one-side effects (Tailwind, Reflect, Light Screen, Aurora Veil, Helping Hand, Friend Guard) as a pair of toggles, one for each side, placed on that side; these are always visible. «Más» / "More" opens every other effect the engine supports and shows how many of them are on. A Ruin ability or aura of the attacker or defender is turned on automatically, labelled with its source, and can be turned off. | 3 |
| CMP-F27 | **The matchup summary** (D159): «Resumen» / "Summary" on the match board, computed from the board in the same background work: one speed order of both teams, also under each side's Tailwind and under Trick Room; the quick knockouts each way (one-hit and two-hit KOs); each side's doubles tools side by side (speed control, Fake Out, Intimidate, redirection, weather and terrain, Trick Room, spread moves) from the doubles categories (DAT-F11); and the opponent's Pokémon that nothing on the team answers well (no member KOs it in two hits and it KOs a member in two). Every line opens the pairs it comes from; assumed values keep their label. The evidence for Noctowl's matchup briefing (AIA-F09). | 3 |
| CMP-F28 | **The cost of a benchmark** (D168): «¿Cuánto cuesta?» / "What does it cost?" on one benchmark runs the optimizer again without it and shows both spreads side by side: the points and nature that benchmark takes, and how the member's results change (other benchmarks met or missed; damage and bulk against their opponents). Beside it, facts about the benchmark's opponent: its best attack against this member (labelled when it comes from the most common set); with an active team, the same against each member and which members already meet the benchmark's goal against that opponent. «Ver en el Ateneo» / "See in the Athenaeum" opens the opponent's usage page (CMP-F15), when usage data is loaded. Facts only; nothing is dropped or applied. | 3 |

### Rules

- Usage data always shows its source, the period it covers and the format.
- Damage comes from `@smogon/calc` (D42). Combined damage, accuracy adjustments and charts are our own calculations on top of its rolls.
- **Assumed is always labelled** (D130): on the match board, any value the trainer didn't give (spread, item, ability, moves) is shown as assumed, with where it came from (common set or default).
- **The summary states, it never advises** (D159): the matchup summary lists facts computed from the board; what they mean for the match is Noctowl's briefing (AIA-F09), from Phase 6.
- **The optimizer finds, it never judges** (D127): it meets the benchmarks it is given with the smallest spread, by exhaustive search; it never drops a benchmark or decides which are worth having. What a benchmark costs is shown as facts (CMP-F28); whether it is worth it is Metagross's recommendation from Phase 6 (AIA-F11, D168). Item, ability and moves are never changed. Its result reaches a team only after confirmation.
- Mechanics are always the current game's (Champions), whatever the team's stat system (D38) or format (D154). A Pokémon, form, move, ability or item missing from Champions is taken from earlier games' data, Champions' version winning where both exist; mechanics Champions lacks (Terastallization, Dynamax, Z-Moves) are left out. **A result that uses earlier games' data says so** («Datos de juegos anteriores»).
- Team-based calculations (CMP-F04, CMP-F14, CMP-F15, STR-F21) always use the team's exact values; when a value comes from usage data instead, it is labelled.
- **The path guides, it never blocks** (D131): every page is reachable without it; read marks are private and never become points or ranks.
- **One click for what matters** (D153): the field's short list is always in view; anything turned on under «Más» is counted on the button, so a hidden effect never changes a result unseen.
- **Written once, kept current by data** (D107): fundamentals texts explain mechanics only and never name what is popular now; examples of who uses a concept come from the live part, with its source and period like all usage data.

### Open questions

None. Usage data (D41) and the calculator (D42) were decided in the data strategy. The exact format of the usage data files is confirmed when Phase 3 starts.

### Acceptance criteria (outline)

- **CMP-F03** *Given* a well-known matchup with published results, *then* our result matches the reference calculator within its rounding.
- **CMP-F03** *Given* a Free team with Kyogre (not in Champions), *when* I calculate its Water Spout against Garchomp, *then* Kyogre's stats follow the Stat Point formula, the result shows all 16 rolls and carries the «Datos de juegos anteriores» note; a calculation between two Champions Pokémon with Champions moves carries no note.
- **CMP-F26** *Given* a calculation, *when* I turn on Tailwind's left toggle, *then* only the left side has Tailwind; *when* I turn on Gravity under «Más» and close it, *then* the button reads «Más (1)»; *given* Chi-Yu as the attacker, *then* Beads of Ruin is on, labelled as Chi-Yu's, and turning it off changes the result.
- **CMP-F02** *Given* usage data is loaded, *then* each common-set panel names its source and period.
- **CMP-F10** *Given* two attackers that each have a 50% chance to deal at least half of a target's HP, *then* the combined KO chance equals the probability computed from all pairs of their rolls.
- **CMP-F04** *Given* an active team, *when* I open ABACUS, *then* its six members can be placed on either side with one click each, and editing them in the calculator does not change the saved team.
- **CMP-F16** *Given* the Fake Out page and loaded usage data, *then* it shows the written explanation in the active language and, below it, the most used Pokémon with Fake Out in the current regulation, with source and period.
- **CMP-F17** *Given* Incineroar's usage page, *then* it shows the roles Fake Out and Intimidate, each linking to its fundamentals page.
- **CMP-F19** *Given* Incineroar and the benchmarks "survive Flutter Mane's Moonblast (its common set) at least 94%" and "outspeed base 50 Pokémon with neutral nature and no investment", *then* the optimizer returns the smallest spread meeting both, its nature, and each benchmark's rolls; *when* I fix the nature, *then* it is kept; *given* a third benchmark no spread can meet together with the others, *then* it shows the spread meeting the first two and how many points the third would need, and drops nothing. *Given* any returned spread, *then* no spread with fewer points meets the same benchmarks (checked by brute force in tests).
- **CMP-F20** *Given* any result, *when* I choose "Copy result", *then* the clipboard holds the same line `@smogon/calc` produces for it.
- **CMP-F21** *Given* usage data, *when* I type the first letters of six Pokémon, pressing Enter after each, *then* the opponent has six members, each with its most common set and every value labelled as assumed; *when* I set one member's item to Choice Scarf, *then* only that value stops being assumed and the board updates. *Given* an open team list pasted as Showdown text without spreads, *then* items, abilities and moves are kept and the spreads are assumed.
- **CMP-F22** *Given* an active team and an opponent's six, *then* the board shows 36 pairs with the best attack each way, its range and KO chance, and who moves first, within one second; *when* I turn on Tailwind for my side, *then* the speed order changes across the board; *when* I set an opponent at 60% HP and reload, *then* it is still at 60%.
- **CMP-F27** *Given* an active team with Tailwind and an opponent's six with Trick Room, *then* the summary shows one speed order of all twelve, and the orders under my Tailwind and under Trick Room; it lists Trick Room as the opponent's speed control and Tailwind as mine; *given* an opponent that no member knocks out in two hits and that knocks out a member in two, *then* it is listed as unanswered, and opening the line shows its pairs on the board; *given* an assumed spread behind a line, *then* that line is marked as assumed.
- **CMP-F28** *Given* a member with two benchmarks that can't both be met, *when* I choose «¿Cuánto cuesta?» on one, *then* ABACUS shows the spread found without it beside the current one, the points and nature it takes, and which of the other benchmark's results change; *given* an active team, *then* the opponent's best attack is shown against each member, and a member that already meets the same goal against that opponent is named; *then* no benchmark is removed and the member's spread is unchanged.
- **CMP-F23** *Given* the ATHENAEUM, *when* I choose "Start here", *then* the first beginner page opens with "Lesson 1 of N" and a next lesson; *when* I choose "Skip to the fundamentals", *then* the first fundamentals page opens; *given* I have read three lessons and reload, *then* they are still marked as read.
- **CMP-F24** *Given* the Trick Room formation page and usage data, *then* it shows its written part and, for the setter premise, the most used Pokémon with Trick Room in their common sets, with source and period; *when* I choose "Build with this formation", *then* LEGIO opens a new team with that formation and its checklist.
- **CMP-F25** *Given* usage history for a past regulation, *when* I choose it in the selector, *then* the overview shows its final ranking and dates, labelled as past; the current regulation is the default.
- **CMP-F14** *Given* a chosen Pokémon and an active team, *then* every one of its damaging moves shows a damage range and KO chance against each of the six members.

**Testing approach:** comparison tests against the reference calculator for a set of known matchups; unit tests for combined and accuracy-adjusted probabilities; validation tests on the usage data files.

---

## M5 — Battle stage · COLOSSEUM (`LAB`) · Phase 4

**Purpose.** Test a team **turn by turn** in a doubles battle (D73). It is not another battle simulator: Showdown already exists. It is a place to study what actually happens in a turn, and why: theory in practice (D147).

- **Testing mode is the hall:** you set up the scenario and control both sides, see what every move does to every target before choosing, decide what chance does (or leave it to real luck), and can rewind and branch.
- **Real match mode** (Phase 6): you control only your side and the rival is played by the assistant (LAB-F13, LAB-F14); a practice partner, never a full opponent.

Turns are resolved by Showdown's open-source battle engine (D74); Pokescientia builds the analysis, the history and the animated stage around it. Medium detail; specified fully before Phase 4.

### Features

| ID | Feature | Phase |
| --- | --- | --- |
| LAB-F01 | **Doubles stage.** Two Pokémon per side on a battle field (R19, D29), drawn with PixiJS. | 4 |
| LAB-F02 | **Animated turns.** The stage plays each resolved turn: entrances, moves in order, hit effects, HP bar changes, fainting and replacements. | 4 |
| LAB-F03 | ~~Fixed demo scene~~ **Removed**: replaced by real battles (LAB-F07 onward, D73). | — |
| LAB-F04 | **Real damage values.** All numbers come from the battle engine and the calculator, never scripted (closes Q5). | 4 |
| LAB-F05 | **Playback controls:** play, pause, replay, speed. A calm version for reduced motion (X-06). | 4 |
| LAB-F06 | **Effect library** by move type and category (generic effects per type, not one per move). | 4 |
| LAB-F07 | **Battle setup.** Your side starts from the active team (X-12) or any saved team. The other side starts from **the rival** (D148) when there is one, or any other saved team, a pasted Showdown team, a sample team from usage data, or the opponent of ABACUS's match board ("Play this match", D138). The version or variant to test is chosen here (D137). Team preview: **you choose four and the two leads for both sides** (D147); "Test this opening" fills your side from one of the team's openings (STR-F28, D126). | 4 |
| LAB-F08 | **Turn matrix.** Before choosing, every move of each active Pokémon is shown against each possible target: damage range and KO chance (ABACUS), or what the move does if it deals no damage (Protect, Tailwind, Fake Out, stat changes…). | 4 |
| LAB-F09 | **Play a turn.** Choose an action for each active Pokémon (a move with its target, a switch, or Mega Evolution when available) and resolve the turn with the battle engine: order, damage, effects, fainting and replacements. | 4 |
| LAB-F10 | **You choose what chance does** (testing mode). Before playing a turn, set the outcome of each random event: damage roll (minimum, average, maximum or a specific roll), critical hit, hit or miss, secondary effects, speed ties. Anything not set is left to **real luck**. | 4 |
| LAB-F11 | **Turn history.** Every turn is logged: the actions chosen, the order they happened in, damage dealt, effects, and each Pokémon's HP afterwards. Forced outcomes are marked. | 4 |
| LAB-F12 | **Branching.** Go back to any earlier turn and choose different actions or outcomes; this creates a new branch while the original is kept. Switch between branches to compare them. | 4 |
| LAB-F13 | **Real match mode** (D147). You choose only your side's actions; the rival is played by the assistant (LAB-F14) or, as a fallback, simple documented rules (D75): the move with the best KO chance or damage according to the calculator, Protect when threatened, speed control when slower. Chance is always real. Open team sheets as in official VGC: the rival's moves, items and abilities are visible; its spreads and natures are not. | 6 |
| LAB-F14 | **Smarter rival.** A rival that plans ahead and predicts, possibly using the AI assistant (M8). Still a practice partner, not an unbeatable player (D76). | 6+ |
| LAB-F15 | **Action scoring** (D77, D147). For a given battle state and Pokémon, every possible action (each move with each target, each switch) ranked with a score and its facts: damage, KO chance, speed order, what the other side can do in return. A study aid in testing mode from Phase 4; reused by the rival of real match mode and the turn advisor (AIA-F03) in Phase 6. Works without the user interface. | 4 |
| LAB-F16 | **Restart with the current team** (D137): starts the battle again with the team as it is now in LEGIO, keeping the rival and the opening. | 4 |
| LAB-F17 | **Replay with another variant** (D137): the same turns (rival, opening, actions, forced outcomes) replayed with another variant or version of the family, as a new branch; stops at the first action the other variant cannot take and names it. | 4 |
| LAB-F18 | **Battle summary** (D139): the result (won, lost or unfinished; tested results labelled, forced outcomes noted) and at most five key moments found by fixed rules from the history, ordered by turn. Facts only. | 4 |
| LAB-F19 | **Keys of the battle** (D170): after the summary, «Claves del combate» / "Keys of the battle", under Incineroar's frame with fixed texts: the opposing Pokémon that decided the battle (at most two, by fixed rules: knockouts made, then damage dealt), each with facts only (its knockouts, whether any member outsped it, the most damage the team dealt to it and the most it dealt) and «Ver en el Ateneo» opening its usage page (CMP-F02, CMP-F15). No advice. | 4 |
| LAB-F20 | **Save to the team's notes** (D172): on each key of the battle, «Guardar en las notas del equipo» / "Save to the team's notes" opens a matchup note (STR-F29) for that opposing Pokémon, pre-filled from the facts with the date, the opponent's team name and «una batalla de prueba» / "one test battle"; editable, saved only on confirmation; added to an existing note for that Pokémon. From Phase 6, Incineroar's reading (AIA-F07) can be saved the same way, labelled as his. | 4 |

### Rules

- The COLOSSEUM **does not implement battle rules itself**: Showdown's battle engine (`@pkmn/sim`, MIT) is the referee (D74). This replaces the earlier rule that the COLOSSEUM only played scripted scenes (D7).
- Mechanics follow the current game (Champions) as far as the engine supports it; any mechanic it doesn't support is listed as a known limitation on the page.
- Testing mode controls both sides and allows forced outcomes; real match mode (Phase 6) controls one side and never forces outcomes. A tested result is never presented as a real one.
- **The code never chooses four** (D147): at team preview the trainer chooses both sides' four and leads.
- Every turn can be read as text in the history; the animation is optional and has a reduced-motion version (X-06).
- A battle lasts while the site is open, and waits as it was left when the trainer visits another hall (D193). Saving and sharing battles is not part of the first version.
- **The battle summary states facts, never a judgment** (D139): its key moments come from fixed rules over the history; why they happened is Incineroar's review in Phase 6 (AIA-F07). The keys of the battle (LAB-F19, D170) are facts too; how often that matchup happens is the ATHENAEUM's.
- The rival and the turn advisor share one action scoring (LAB-F15, D77). Anything that simulates the rival must **not** assume it always plays the top-scored action; simulations include other reasonable choices.
- Pokémon images come only from the chosen sources; all effects, fields and UI are original work.

### Data

Reads Pokémon, moves, abilities, items and saved teams; usage data for sample rival teams (Phase 3). Uses the calculator's domain functions (M4) and the battle engine.

### Connections

Receives the active team from M3 (X-12), any version or variant of it (D124), and damage calculations from M4. LEGIO's editor opens a test here (STR-F33); ABACUS's match board opens a battle against its opponent (D138). A turn or matchup can open ABACUS for a closer look. LAB-F14 may later use M8.

### Acceptance criteria (draft)

- **LAB-F07** *Given* an active team, *when* I start a test, *then* my side shows its six Pokémon and I choose four and the two leads, and I do the same for the other side; *given* a rival is set (D148), *then* it is the other side by default.
- **LAB-F08** *Given* both sides' leads, *then* each move of each active Pokémon shows a damage range and KO chance against each possible target, or a description of its effect.
- **LAB-F10** *Given* I set Earthquake's roll to minimum and no critical hit, *when* the turn is played, *then* the history shows exactly the minimum damage of the calculator's range against each target, with spread damage applied, and marks the outcome as forced.
- **LAB-F12** *Given* three turns have been played, *when* I return to turn 2 and choose different moves, *then* a new branch is created and the original turn 3 can still be viewed.
- **STR-F33/LAB-F16** *Given* a battle started from LEGIO, *when* I change a move in LEGIO and choose "Restart with the current team", *then* the battle restarts with the new move, the same rival and the same opening.
- **LAB-F17** *Given* three turns played with variant A, *when* I replay with variant B, *then* a new branch plays the same actions and forced outcomes with B and can be compared with A's turn by turn; *given* B lacks a move A used on turn 2, *then* the replay stops before turn 2 and names the move.
- **LAB-F18** *Given* a finished battle where my Urshifu was knocked out on turn 2 before moving, *then* the summary shows the result and "Urshifu was outsped and knocked out on turn 2 before acting" among at most five key moments; *given* a forced critical hit decided a knockout, *then* that moment says so.
- **LAB-F19** *Given* a finished battle where one opposing Pokémon knocked out two of my members and none of them outsped it, *then* «Claves del combate» names it with those two knockouts, «ningún miembro lo superó en velocidad» and the most damage each side dealt, with no suggested change; *when* I choose «Ver en el Ateneo», *then* its usage page opens.
- **LAB-F20** *Given* a key of the battle about an opposing Pokémon, *when* I choose «Guardar en las notas del equipo», *then* a matchup note for that Pokémon opens pre-filled with the key's facts, today's date, the opponent's team name and «una batalla de prueba», and nothing is saved until I confirm; *given* the team already has a note for that Pokémon, *then* the new text is added to it.
- **LAB-F13** (Phase 6) *Given* real match mode, *then* the rival's actions are chosen automatically, no outcome can be forced, and the rival's spreads and natures are not shown.

**Testing approach:** unit tests for the setup, the rival's rules and the history and branching logic; tests that compare forced outcomes with the calculator's numbers; end-to-end tests for a full test battle (and, in Phase 6, a real match); the animated stage checked visually and in reduced motion.

---

## M6 — Accounts (`ACC`) · Phase 5

**Purpose.** Sign in and keep teams in sync across devices, through the Go backend (D4). Accounts are also what the FORUM needs to post (M9, Phase 7, D157); the AI assistant (M8) does not need them, since the user's own AI key stays in the browser (Q8). Outline.

- **ACC-F01** Sign in and sign out (method: Q6).
- **ACC-F02** First sign-in uploads existing local teams; the app keeps working offline and syncs later (D3).
- **ACC-F03** Conflicts between devices are shown to the user, never silently overwritten.
- **ACC-F04** Delete my account and all my data.
- **ACC-F05** Share a team by link.
- **ACC-F06** The **Account** section of Settings (D112): account details, sync status, sign out, and account deletion (ACC-F04). The header's gear becomes the account menu.

---

## M7 — Games · AENIGMA (`QUZ`) · Phase 6

**Purpose.** A games room (D143): short Pokémon-themed browser games for fun, hosted by Delphox (D84). Not about competitive data: Pokémon data is the games' material, never what is tested. Two sections: **Daily**, one puzzle of each game a day, the same for everyone; **Unlimited**, the Grand Quiz and endless versions of the other games. Outline; specified fully after the AI assistant, in Phase 6 (D158). The menu label "Quiz" goes to the names review.

### Features

| ID | Feature | Phase |
| --- | --- | --- |
| QUZ-F01 | **Daily and Unlimited** (D143, D190). Daily: today's puzzle of each game that has one, chosen from the date, the same for everyone, no server; always in normal mode, always a single puzzle, with a button to the next unsolved one; the entrance shows today's puzzles and which are solved. A new day starts at 00:00 Madrid time (Europe/Madrid). Unlimited: every game without limit, the answer chosen at random, hard mode included. | 6 |
| QUZ-F02 | **Scores** of every game kept in the browser. | 6 |
| QUZ-F03 | **Rules and one hint** (D94, D190). Delphox explains each game the first time it is opened (goal, controls, one example) and always behind «Cómo se juega» / "How to play". In normal mode, one hint per puzzle when asked for, built by code and never the answer: Deduction, an ability; Who's That Pokémon? and the riddles, a type; PokéConexión, two Pokémon that go together; the mosaic, the right place of one piece; the detective, one more clue; Pokédex Memory, a type for the chosen gap, once per box; Voltorb Flip, a row or column where something can be worked out, never a tile, once per board; Higher or Lower, whether the hidden stat is above or below the average of all Pokémon, and the wall, the multiplier of one option, once per run. None in hard mode, in the reading or in the Grand Quiz. It costs nothing; the shared result shows it was used. Works without a language model; from Phase 6 Delphox may word it (AIA-F08). | 6 |
| QUZ-F04 | **The oracle's riddles** (D144, D179, D187): Delphox reads a real Pokédex entry (DAT-F26) with the Pokémon's name and its evolution family's names hidden. **Normal:** the answer is among eight Pokémon, unlimited guesses, each miss crossed out. **Hard:** no list; the trainer types the name, six guesses. The other seven are chosen by code: three whose entries share words with the riddle, two that look like the answer, two that look like one of those three; never the answer's evolution family. The daily is always in normal mode; unlimited has both. Regional forms stay out (D190). Fallback without entries: the riddle built from the data. | 6 |
| QUZ-F05 | **Pokémon Deduction** (D144, D181): guess a hidden Pokémon in the fewest guesses; the first guess opens the board and each one adds a row of clues: first type, second type («Ninguno» if none), generation, evolution stage, height and weight, plus habitat when the game uses only Generations 1 to 3. Green right, yellow a type in the other slot, red wrong, arrows for higher or lower. **Normal:** unlimited guesses, with a button to give up. **Hard:** the opening Pokémon plus five guesses. Daily (every generation, normal mode, D190) and unlimited (both modes, generations chosen by the trainer). The 57 regional forms are answers of their own (D182). | 6 |
| QUZ-F06 | Removed by D184 (Pokémon Wordle; replaced by QUZ-F18). | — |
| QUZ-F07 | **Who's That Pokémon?** (D144, D182): name a Pokémon from its silhouette, painted from its official artwork; solved, it appears in colour. **Easy:** the whole silhouette, unlimited guesses, with a button to give up. **Hard:** a small window on the silhouette's edge that grows after each wrong guess; six guesses, the whole silhouette on the last. Regional forms are answers of their own (DAT-F27); Pokémon with the same silhouette (Finizen and Palafin) are both accepted. Daily (easy mode, D190) and unlimited. Cries parked (P9). | 6 |
| QUZ-F08 | **Grand Quiz** (D144, D186): one complete game with one mode: fifteen questions in three blocks of five (easy, medium, hard), four answers each. The trainer may quit before any answer and keeps the number of the last question answered right; leaving counts as quitting; a miss ends the run and drops the score to the last block completed (0, 5 or 10). The best run is kept. Three lifelines, each once per run: Mew's (QUZ-F12), 50/50 (two wrong answers disappear) and «Llama Embrujada» / "Mystical Fire" (Delphox burns the question and another of the same block takes its place). Questions built from data with rule-based difficulty, World Championship history included (DAT-F25, D174), plus the hand-written ones of the curiosities (DAT-F22), on any subject, competitive facts that don't expire included; questions seen lately come last. Unlimited only. At the end of a run, «Repasar respuestas» / "Review answers" lists each question, its correct answer and a link to the BIBLIOTHECA's record or the curiosity's page (D173). | 6 |
| QUZ-F09 | **Share and streaks** (D145): a spoiler-free grid of symbols to share after a daily, with a mark when the hint was used (D190); the days in a row each daily is solved, kept in the browser. | 6 |
| QUZ-F10 | **Voltorb Flip** (D146): the HeartGold and SoulSilver minigame recreated in its rules: 5×5 hidden tiles (1, 2, 3 or Voltorb), row and column clues (points and Voltorbs), coins multiplied per flip, eight levels with the original's progression and drops, marks for Voltorb, 2 and 3 (none for 1, D180), quitting keeps the coins; leaving counts as quitting the round and resets to level 1 (D191). Unlimited only. Coins are a score. Delphox explains the rules and reasoning; its one hint names a row or column where something can be worked out, never a tile (D190). Hisuian Voltorb on a wooden board. **Mouse** (D180): left click flips, right click marks a Voltorb; with number marks on, left marks 2 and right marks 3; a mark never blocks a flip. Also playable by keyboard alone and by touch. | 6 |
| QUZ-F11 | **Delphox's reading** (D161): Delphox reads the trainer's aura in a conversation of about eight questions drawn from a pool (DAT-F24); the answers' hidden points rank every Pokémon by nature (stat shape), type and shape (colour dropped, D190); the result names the nature and its battle effect and gives one Pokémon, the closest match (ties by chance, D180), with a short reason and «Usar como mi Pokémon» (SHL-F15). Repeated at any time with new questions, never the same Pokémon twice in a row; no score; the answers are never stored. | 6 |
| QUZ-F12 | **Mew's lifeline** (D173, D186): once per Grand Quiz run, Mew says it is looking through the books and then gives the correct answer, always right, with the entry or curiosity it comes from, in a letter under its seal; with the AI, a timed call with Mew instead (AIA-F12). In every game, once it ends, each Pokémon on the screen opens its entry in the BIBLIOTHECA, never before (D192). | 6 |
| QUZ-F13 | **Cards to share** (D174): «Compartir en el Foro» / "Share in the Forum" builds a **games card** from what the trainer ticks (today's dailies as spoiler-free grids, current streaks, best Unlimited results) or a **reading card** (the suggested Pokémon's portrait and the nature named, never the answers); posted as a FORUM attachment (FOR-F03) or in the daily thread (FOR-F19). A snapshot; nothing else is stored. | 7 |
| QUZ-F14 | **The detective** (D175, D178, D189): name a hidden typing from a few clues of how it defends, which together fit exactly one of the 171 typings of the current chart (DAT-F06). A wrong answer only says it is wrong. **Normal:** as many answers as wanted, with a button to give up. **Hard** (unlimited only): a streak of typings that ends at the first wrong answer. Solved, it shows the multiplication behind each clue and links the type chart (ARC-F10). Typing only, abilities ignored and said so. Daily (one typing, normal mode, share grid, QUZ-F09) and unlimited. | 6 |
| QUZ-F15 | **Higher or Lower** (D179, D183; working name): is the second Pokémon's base stat higher or lower than the first one's? Both values are then shown and the second Pokémon stays as the first of the next round; ties are always right; pairs get closer as the run grows (D191: a difference of 40 or more in rounds 1–5, 20–39 in 6–10, 10–19 in 11–20, 1–9 from 21); a miss ends the run; the only result is the streak, and the best one is kept. **All stats** (default): the stat changes every round; normal shows the first value, hard hides it and may compare different stats (one's Attack with the other's Defense). **Only Speed:** no hard mode; a note says these are base Speeds. Every Pokémon takes part; opened from the ATHENAEUM (CMP-F16), Only Speed uses only the Pokémon legal in the current regulation, Megas included. No timer. Unlimited only. | 6 |
| QUZ-F16 | **The mosaic** (D179, D185; working name): a 3×3 board with one Pokémon fixed and eight to place, so that its twelve joints are all right; each joint says which link it needs, a shared type or the same generation. Any arrangement that meets every joint is accepted; boards have at most four. **Normal:** each joint shows at once a solid green or a broken red line; unlimited moves, with a button to give up. **Hard:** the same board without lines; six validations of the whole board, each saying how many joints are right, not which. Daily (normal mode, D190; share grid, QUZ-F09) and unlimited. | 6 |
| QUZ-F17 | **Pokédex Memory** (D179, D188; working name): know who goes in each Pokédex number. **Normal:** one box of thirty numbers per game, chosen or at random (D191), in order, with landmarks already in place: one Pokémon of each evolution family and half of those without one; a generation, or the whole Pokédex, is a collection of boxes; fill the gaps in any order, choosing from the search list (QUZ-F19); a miss is told at once and costs nothing; progress kept in the browser. **Hard:** a generation or the whole Pokédex, empty, in number order; the first mistake ends the run; the best run is kept. Unlimited only. | 6 |
| QUZ-F18 | **PokéConexión** (D184): sixteen Pokémon hide four groups of four, one from each tier (easy, medium, hard, very hard); pick four and confirm; a right group shows its name and tier, and three of the four gives a "one is wrong" notice. Every board has groups of four different kinds, exactly one solution, at least two traps and no other group of four hidden in it (D191), prepared and checked by the pipeline (DAT-F28). **Normal:** no limit of mistakes, with a button to give up. **Hard:** four mistakes end the game. Regional forms take part. Daily (normal mode, D190; share grid, QUZ-F09) and unlimited. | 6 |
| QUZ-F19 | **The search list** (D188): wherever a game asks for a Pokémon by name, typing opens a list to choose from: from the first letter, names that start with what is typed; from the third, also names that contain it, after the others. Accents, capitals, spaces and symbols ignored; both languages (X-03); regional forms listed where they take part. Alphabetical, without Pokédex numbers, with images except in Who's That Pokémon?. Used by Deduction, Who's That Pokémon?, the riddles' hard mode and Pokédex Memory. | 6 |
| QUZ-F20 | **The wall** (D175, D189): a streak of rounds by type only, two sides mixed: **defend**, choose which of a few Pokémon takes the attacking types shown best (the smallest worst hit, then the other hits); **attack**, choose which of four attacking types hits the Pokémon shown best (the largest worst result, then the others). Rounds with a tie are never shown. Four options per round, by steps (D191): rounds 1–3, one opponent or attack and one option clearly best; 4–8, two; from 9, two or three, and the second hit may decide. Every answer shows its multiplication; a miss ends the run; the best run is kept. Every Pokémon takes part; opened from the ATHENAEUM (CMP-F16), only those legal in the current regulation, Megas included. Unlimited only. | 6 |

### Rules

- **Fun, not competitive** (D143): no Speed tiers, damage, usage or other competitive data in any game. World Championship history (who won, with which Pokémon) is the franchise's history, not competitive data, and may be asked (D174); type effectiveness is game knowledge, and the detective and the wall are built on it (D175, D189); base stats are game knowledge too, used by Higher or Lower (D179). One exception, only when Higher or Lower or the wall is opened from the ATHENAEUM (D183, D189): their Pokémon are the ones legal in the current regulation, never their usage (D183). The Grand Quiz may also ask competitive facts that don't expire: what a move, ability or item does, how doubles works; never usage, tiers or what is legal now (D186).
- **Answers come from the data**, so every game is fair; the Grand Quiz's hand-written questions are reviewed like the other manual texts (DAT-F22).
- **Original games on known formats:** no code, art, levels, names or branding copied from existing games or shows. An official Pokémon minigame may be recreated in its rules (Voltorb Flip, D146); its code, art, sounds and music never. Pokémon images only from the chosen sources (D29).
- **The reading suggests, never decides** (D161): a game, never presented as a personality assessment; the user may ignore the result and choose any portrait; only the chosen portrait is kept. As many Pokémon as possible can be the result, measured with simulated readings; full coverage is a goal, not a requirement (D180).
- **Open games** (D182): nothing is done against cheating; the trainer may look anything up, in the BIBLIOTHECA or elsewhere, during any game. No real scores or rankings: what is kept is only for the trainer.
- **Every Pokémon counts** (D180): any Pokémon can be an answer, a question or a result in any game; only the ones featured as pieces or decoration follow D116.
- **The Roman theme only where it comes naturally** (D180): never forced on a game.
- **Coins are a score** (D146): never bought, spent or exchanged.
- **Help explains, never solves** (D146): in Voltorb Flip, Delphox explains rules and reasoning, and its hint may name a row or column, never which tiles are safe on the board in play (D190).
- **Personal, never a ranking** (D97, D145): scores and streaks stay in the browser; no public leaderboards.
- **Calm and accessible:** no timers by default, with one exception, Mew's call in the Grand Quiz (D173, D174); every game playable by keyboard; clues never by colour alone (each has a symbol); a reduced-motion version (X-06).

### Data

Reads the type chart (DAT-F06) for the detective and the wall, and the current regulation's legal Pokémon when the wall is opened from the ATHENAEUM (D189); the Pokédex entries (DAT-F26) for the riddles; base stats for Higher or Lower, and the current regulation's legal Pokémon when it is opened from the ATHENAEUM (D183); National Pokédex numbers for Pokédex Memory; Pokémon names, types, generations, abilities, habitats (Generations 1 to 3, D181), evolution data, heights, weights and images (M1); the curiosities and their questions (DAT-F22); the World Champions file (DAT-F25) for the Grand Quiz; Delphox's questions (DAT-F24), base stats, PokéAPI's shapes and the portrait index (DAT-F23) for the reading. Voltorb Flip needs only Hisuian Voltorb's image and its own level table. Writes scores, streaks and today's progress in the browser.

### Build order (D189)

Delphox's reading first (D161; it opens the hall), then Voltorb Flip (D146; it sets up the scores), then Deduction (it sets up the daily seed, the guessing input, the streaks and the share grid), Who's That Pokémon?, Higher or Lower, PokéConexión, the mosaic, the Grand Quiz, the riddles, Pokédex Memory, the detective and the wall (D189). Each game is detailed on its own before it is built (Q109). The hall opens when the first games are ready and grows one game at a time.

### Connections

Reads data from M1 and images as the BIBLIOTHECA does (M2). Links to the BIBLIOTHECA after each game (D173); from Phase 7, results and the reading's Pokémon can be shared in the FORUM as cards (QUZ-F13, D174). From Phase 6, Delphox hosts the games as the assistant's voice here (AIA-F08, D82).

---

## M8 — AI assistant (`AIA`) · Phase 6

**Purpose.** The project's **distinguishing feature** (D158): AI used to learn and to prepare. A **tutor**, not an unbeatable player (D76): it never plays for the trainer or makes them win; it explains, and the trainer decides. Its primary use is advising each turn in the COLOSSEUM: why to use, or not use, each action a Pokémon has. It also critiques teams and answers questions with evidence. Outline; model source: Q8.

**Voice (D82).** The assistant has no figure of its own: each hall's presenter speaks for it in that hall (the turn advisor through the COLOSSEUM's presenter, team critique through LEGIO's) and can hand a question to another presenter. The direction agreed for that (D194, Q82): a connection is the hand-off, and a presenter refers the trainer to the hall that covers the rest of the question. The trainer talks to it in the conversation box (SHL-F19, D195). In the FORUM it speaks as Braviary, the voice of reporting and moderation (AIA-F04, D90). Details are open (Q82).

**Responsibilities (D94).** Every presenter answers questions in its own way; some also carry a responsibility, a job that acts, owns a process and would be missed (design §7): Falinks inspects and fixes teams and proposes partners for unfinished ones (AIA-F01, AIA-F05, AIA-F13), Noctowl writes the metagame report and the matchup briefing and explains how each Pokémon is played (AIA-F06, AIA-F09, AIA-F10), Incineroar coaches the battle (AIA-F03, AIA-F07), Braviary moderates (AIA-F04, with the FORUM in Phase 7, D157) and Delphox runs the quiz (AIA-F08). Arcanine, Mew and Metagross have none. A hint mode in every hall is open (Q90).

**Principle: code calculates, the AI explains** (D76). Every number (damage, KO chance, speed order, win estimate) comes from the battle engine, the calculator or simulations. The language model only explains and weighs strategy, using those results as tools, and never invents a number. Its advice is expected to be useful and predictable, not perfect: it runs on modest resources, and its assumptions are always shown.

### Features

| ID | Feature | Phase |
| --- | --- | --- |
| AIA-F01 | **Team critique** by Falinks (D94) that cites the same analyses the teams hall shows (STR-F08 to STR-F11) and, when available, usage data and damage calculations. | 6 |
| AIA-F02 | **Evidence:** every claim points to the data it comes from. | 6 |
| AIA-F03 | **Turn advisor** (primary use, D76). After start-of-turn effects (Intimidate, weather…), for each Pokémon on your side: every action (its moves with their targets, and each switch) with a short reason to use it or not, and an estimated win chance. Built in four steps; steps 1–3 need no AI and are useful on their own. | 6 |
| AIA-F04 | **Moderation through Braviary** (D90). In the FORUM, users report a post by talking to Braviary. It reads the post against the public rules, says what it will do and why, may hide the post at once while it is reviewed, and proposes the penalty. A moderator confirms every penalty; appeals go to a person (D87). Acting alone on clear cases is open (Q88). | 7 |
| AIA-F05 | **Inspection and fixes by Falinks** (D94). After a critique, Falinks proposes concrete fixes (a move or item swap, an illegal set, a spread conversion with STR-F19); the trainer accepts or rejects each one, and only accepted fixes change the team. It offers an inspection when a team enters the COLOSSEUM (LAB-F07) or is attached to a FORUM post (FOR-F03). The team's matchup notes, including those saved from the COLOSSEUM (LAB-F20), are among its inputs; each fix can be applied to the team or made into a variant (D124) to test against the same rival (D172); for a matchup whose frequency matters, Falinks points to the ATHENAEUM rather than judge it. It warns and proposes, never blocks (D27). | 6 |
| AIA-F06 | **Metagame report by Noctowl** (D94). Noctowl writes a briefing in the ATHENAEUM when a new regulation arrives: what changed, what rose and fell, what to watch; with the FORUM (Phase 7, D157), also the weekly "metagame of the week" thread (FOR-F13), from ATHENAEUM's data. Every figure comes from the usage data; Noctowl explains it. | 6 (thread: 7) |
| AIA-F07 | **Battle review by Incineroar** (D94). After a battle, Incineroar goes through the turn history (LAB-F11) and points out the two or three turns that decided it. The turns are found by code, where the estimated win chance (AIA-F03 step 3) swung most; Incineroar explains why. From the keys of the battle (LAB-F19) it also gives its reading of the matchup and recommendations to prepare, every fact checked by code, says what one battle can't show (luck, the choices made for the opponent), and offers to go further in the ATHENAEUM, where Noctowl weighs how often the matchup happens (D170; hand-offs: Q82). Recommendations only (D158). | 6 |
| AIA-F08 | **Delphox hosts the games** (D94, D143). It words the riddles (QUZ-F04) and the rules and hints of every game (QUZ-F03), hosts the Grand Quiz (QUZ-F08) and its lifelines, accepts answers written in the player's own words and keeps the score; it may word the reading (QUZ-F11), never changing its result. The correct answer always comes from the data. | 6 |
| AIA-F09 | **Matchup briefing by Noctowl** (D159). In the ATHENAEUM, from the matchup summary (CMP-F27) and the match board: possible leads on each side, what has to be protected, each side's win condition and the dangerous turns, each point opening its calculation in ABACUS (AIA-F02). Options with their reasons, never which four to bring (D158); it states what it assumes (assumed values; four of six brought). Battles already played against that opponent in the COLOSSEUM are optional extra evidence. Written for the rival when it is made rival, kept with it, marked out of date when either team changes and rewritten when next opened; for any other opponent on request («Informe de Noctowl» on the board). Any point can be copied into the team's matchup notes or game plan (STR-F29, D126) once the trainer confirms. | 6 |
| AIA-F10 | **How a Pokémon is played, by Noctowl** (D165). On each Pokémon's usage page in the ATHENAEUM (and reached from its BIBLIOTHECA entry, D193), Noctowl explains how it is played from its most common set: code gives the most common ability, item and moves with their percentages (CMP-F02) and each one's effect text; Noctowl explains how they work together, never relying on its own memory for mechanics or numbers (D76). The set is labelled as assembled from the statistics; where usage is split, Noctowl sets out the options. A Pokémon not used in the current regulation: Noctowl says so and may explain from its facts why no plan stands out, never inventing one. | 6 |
| AIA-F11 | **Metagross's reading of the benchmarks** (D168). In ABACUS, from the cost and the opponent facts (CMP-F28), Metagross gives its general view of which benchmarks seem worth their cost for this Pokémon and the loaded team, with recommendations and their reasons, and says what it cannot see (how common each opponent is); it then offers to go further in the ATHENAEUM, where Noctowl has the metagame view (how the conversation passes on: Q82). Recommendations only: no benchmark is dropped and the spread changes only after confirmation (D127, D158). | 6 |
| AIA-F12 | **The call to Mew** (D173). Mew's lifeline in the Grand Quiz becomes a call: Delphox's fire opens a short chat with Mew with a timer of about one minute; the trainer types what they like and Mew answers in its voice. Code gives Mew the current question's correct answer and its record or curiosity; Mew never contradicts them and answers anything else from the BIBLIOTHECA's data or declines. The only place a presenter speaks outside its hall. | 6 |
| AIA-F13 | **Partners proposed by Falinks** (D176). In LEGIO, for a team with one to five members, Falinks reads the facts of «Sugerir equipo» (STR-F38) and the trainer's formation if there is one (STR-F30), and sets out two or three directions the team could take (for example Tailwind or Trick Room), each with its reason, what the open slots would need, and one or two partners for the next slot. The trainer accepts or rejects each partner one by one; after each, Falinks looks again. He explains how the Pokémon work together beyond types and roles, every claim checked by code (AIA-F02), says when there is no usage data, and points to the ATHENAEUM for how common something is (D170). Never a finished six, and no member already chosen is changed (that is AIA-F05). | 6 |

### Turn advisor steps (AIA-F03)

| Step | What it adds | Needs a language model |
| --- | --- | --- |
| 1. Facts | Per action: damage, KO chance, speed order, what the rival can do in return (much of it from the turn matrix, LAB-F08) | No |
| 2. Ranking | The shared action scoring (LAB-F15) with short template reasons ("87% chance to KO Flutter Mane; you move first") | No |
| 3. Win estimates | Playouts with the battle engine from the current turn give each action an estimated win chance, with its assumptions shown (how the rival was assumed to play, which spreads were assumed) | No |
| 4. Explanations | A language model turns steps 1–3 into one or two sentences per action, adding strategic judgment the rules can't capture | Yes |

### Rules

- Win estimates are always labelled as estimates and show their assumptions. They never assume the rival plays the top-scored action (D77).
- A shown limitation is better than hidden certainty: when the advisor can't evaluate something (a mechanic the engine lacks, too many options to simulate), it says so.
- If no language model is available, steps 1–3 still work.

**Requirement for earlier phases:** analyses, calculations and the action scoring must be callable without the user interface (see M3 rules, LAB-F15), so the assistant can use them later without rewrites.

---

## M9 — Forum · FORUM (`FOR`) · Phase 7

**Purpose.** The academy's public square: users open topics and others discuss them, like Reddit (R21, D85). What sets it apart is that a post can carry work from the other halls, shown already analysed. **The last phase, and optional** (D157): it may stay a design, and nothing in the other halls depends on it. Outline: the full specification is written at the start of Phase 7, together with Q84, Q86, Q87 and Q102. Presenter: Braviary, the guardian of the square (D89).

### Features

| ID | Feature | Phase |
| --- | --- | --- |
| FOR-F01 | **Read** without an account: categories, post lists and threads. | 7 |
| FOR-F02 | **Open a topic:** a post with a title, text and a category. Needs an account (M6). | 7 |
| FOR-F03 | **Attachments:** a post can carry one item from another hall: a team (LEGIO, with its analysis), a Pokémon (BIBLIOTHECA), a calculation (ABACUS) or a battle (COLOSSEUM), or, from AENIGMA, a games card or a reading card (QUZ-F13, D174). It is shown as a card that opens the item in its hall. A **CIRCUS replay** can also be attached, as a card with both teams (D142). Every team in a post, attached or in a replay, has "Import into my teams" and "Copy as Showdown text"; a team's game plan is never included (D126). | 7 |
| FOR-F04 | **Replies**, nested up to 3–4 levels, readable on a phone. | 7 |
| FOR-F05 | **Votes** up and down on posts and replies. | 7 |
| FOR-F06 | **Sorting:** topics by Hot, New and Top; replies within a thread by votes ("Best") by default, or New, at each level of nesting (D140). | 7 |
| FOR-F07 | **Categories:** a few at launch (for example Competitive, Team rating, Questions, Pokédex and lore, General); new ones only when the existing ones are busy. | 7 |
| FOR-F08 | **Edit and delete** my own posts and replies. | 7 |
| FOR-F09 | **Report** a post or reply, with a reason. | 7 |
| FOR-F10 | **Trust levels:** users unlock abilities through good participation (D87). Internal only: never shown as badges, titles or ranks (D97). | 7 |
| FOR-F11 | **Moderation tools:** review queue, actions with a logged reason, the penalty ladder, appeals (the *provocatio*, D96). | 7 |
| FOR-F12 | **Automatic filters** that hold suspicious posts for review. | 7 |
| FOR-F13 | **Seeded threads:** a weekly thread opened automatically (for example the metagame of the week, from ATHENAEUM's data), so the forum never looks empty. A template, or Noctowl's metagame thread (AIA-F06, D94) if the FORUM's specification finds a model to write it (Q8). | 7 |
| FOR-F14 | **Reply notices** on the site when someone answers my post or reply. | 7 |
| FOR-F15 | **LEX FORI** (D96): the public rules as twelve tablets, *TABULA I* to *TABULA XII*, each with the rule in plain language in both languages. Moderation actions, reports and appeals refer to a tablet by its number. | 7 |
| FOR-F16 | **ACTA** (D96): the public log of moderation actions, each with the date, the tablet it applies and the reason. Whether it names the user is decided with Q86. | 7 |
| FOR-F17 | **Polls** (D141): one poll per post, 2–6 options, one choice per account, optional closing date; anonymous totals; results after voting, or at close if the author chooses. | 7 |
| FOR-F18 | **Event threads** (D142): opened automatically in Competitive when a covered event starts, one per event, in Rillaboom's name, linking to the CIRCUS; a "contains results" warning in the thread and on the CIRCUS's link to it. | 7 |
| FOR-F19 | **The daily games thread** (D174): opened automatically each day for AENIGMA's dailies, where trainers post their games cards and comment; results are spoiler-free grids. Never a ranking (D145). Its category is settled in the FORUM's specification. | 7 |

### Rules (D87)

- Reading is open to everyone. Posting, replying, voting and reporting need a signed-in account with a verified email.
- **Limits by design at launch:** no private messages and no image uploads. Links only from users with enough trust.
- **New accounts start limited:** fewer posts per hour and no links; the limits lift with trust levels.
- **Every user looks the same (D97):** trust levels are internal and never shown. When a limit applies, the message explains it in plain words without naming a level.
- **Filters never delete:** they hold a post for review, and a person decides.
- **Reports:** a post reported by several trusted users is hidden until a moderator reviews it.
- **Rules are public**, in plain language and in both languages, as the LEX FORI (FOR-F15, D96). Real-world politics is off-topic. Moderation follows a ladder (warning, temporary mute, suspension, ban). Every action is logged with its reason in the public ACTA (FOR-F16); the user is told why and can appeal (*provocatio*), always to a person.
- Votes rank content and feed trust levels. Nobody votes on their own posts. Replies are sorted by votes by default; there is no "accepted answer" (D140).
- **Poll votes are anonymous** (D141): only totals are ever shown or stored with a post.
- **Results are flagged** (D142): event threads and the CIRCUS's links to them warn that they contain results.
- Deleting an account (ACC-F04) removes or anonymises its posts; the exact rule is part of Q86.
- Personal data, the minimum age to sign up and the duties of a hosting service follow EU law (Q86).

### Connections

Needs accounts (M6). Attachments open in LEGIO, BIBLIOTHECA, ABACUS, the COLOSSEUM and the CIRCUS (D142); teams in posts import into the reader's LEGIO through the Showdown text import (STR-F05, STR-F06); a shared team reuses share by link (ACC-F05). Seeded threads read ATHENAEUM's usage data (M4). From Phase 7 the AI assistant (M8) speaks as Braviary and becomes the main way to report and moderate (AIA-F04, D90): it handles reports and proposes actions, and a moderator confirms penalties. It may also summarise threads or analyse attached teams.

### Out of scope (for now)

Private messages, image uploads, avatars other than the PMD portraits (D160), real-time chat, email notifications, visible ranks or badges (D97, parked as P4).

---

## M10 — Tournaments · CIRCUS (`CIR`) · Phase 3

**Purpose.** Watch official VGC competition (R22, D102): the current big tournament, past ones, and the season's best players, with the teams in play beside every replay. It is a place to watch, not a results database: full standings and brackets are linked, not copied. Medium detail; specified fully before Phase 3 starts, with the rest of the phase. Presenter: Rillaboom, the herald (D105).

### Features

| ID | Feature | Phase |
| --- | --- | --- |
| CIR-F01 | **The player** (D103). The centre of the page: Pokémon's official YouTube broadcast of the current or latest big event, live while it runs, otherwise its recorded matches. YouTube's embedded player in privacy-enhanced mode, loaded only when I press play (D104). | 3 |
| CIR-F02 | **The event panel.** Beside the player: the event's name, dates, place, game, regulation and division, and links to the official results and to community sources for the full standings. | 3 |
| CIR-F03 | **Past replays.** A row of recorded matches to choose from, mainly the top cut and finals of past Internationals and Worlds, grouped by season, each labelled with its round and the two players' names; choosing one loads it in the player and updates the panel. A watched final shows "Champion" beside its winning team (D134). | 3 |
| CIR-F04 | **Both teams beside the replay** (D103). The two players' open team lists, shown beside the video and never over it: species, ability, item and moves, plus Tera Type in Scarlet and Violet events. Each Pokémon links to its Pokédex entry. Source linked. | 3 |
| CIR-F05 | **Open in LEGIO.** Each team opens in LEGIO with one click as a new, unsaved team in the Free format, with no legality warnings (STR-F17); what Champions handles differently, such as a Tera Type or earlier games' data, is labelled (D154); spreads and natures, which the lists don't carry, are filled from the Pokémon's most common usage set and labelled as assumed, as on the match board (D130, D171). Nothing goes into the team library until I save it; until then it is kept as a draft for one week, only the latest, and the ATRIUM's wax tablet reminds me of it (SHL-F14, D120). | 3 |
| CIR-F06 | **The season's top players.** A short list, about the top ten of the Masters Championship Points standings: name, country and points, with the date of the standings and a link to the official standings. | 3 |
| CIR-F07 | **The herald's notices** (D105). Rillaboom announces the big events, from the dates in the data: before and during an event, the CIRCUS door at the ATRIUM shows the event and when it airs; while it is live, a small notice that can be dismissed appears in every hall and leads to the CIRCUS. | 3 |
| CIR-F08 | **Watched marks** (D135): a replay is marked as watched once played; the mark can be undone by hand; stored in the browser and in the full backup. | 3 |
| CIR-F09 | **Season calendar** (D136): the upcoming International and World Championships with name, dates, place and regulation, each "from the official calendar, checked on [date]", and a link to the official calendar. | 3 |
| CIR-F10 | **World Championship finals** (D169): «Finales del Mundial» / "World Championship finals", a playlist of the VGC Masters final of every World Championships from 2011 that has an official video, one per year, newest first, each with year, place and the two finalists; choosing one loads it in the player with both teams beside it (CIR-F04), watched marks and the "Champion" label after watching as for any replay. A final is covered on its own, even when its event isn't; the winner's team comes from the World Champions file (DAT-F25). | 3 |

### Rules (D102–D104)

- **VGC only, Masters only,** and only the big events of the official circuit: the International Championships and the World Championships. Other tournaments wait for Q95, under the same coverage rule.
- **Coverage rule:** an event is shown only when its data is complete and the teams of every replay shown are public (open team lists). In practice the archive starts at the 2023 season at most. One exception (D169): every World Championships Masters final with an official video, covered on its own when both finalists' teams come from a source (CIR-F10).
- **Embed only:** videos come from Pokémon's official channel and are never downloaded, re-uploaded or restreamed. Nothing is drawn over the player. If a video is removed or can't be embedded, the panel offers a link to watch it on YouTube.
- **Facts with sources:** every event, team and ranking shows where it comes from; nothing is copied from articles or reports. Event dates come only from the official Play! Pokémon calendar (D136).
- **No result before the match** (D134): the hall never shows who won an event; a final's winner appears only on its teams, after that final is watched. The official results are linked.
- **Players:** adults of the Masters division only; name, country, results and teams as the official results publish them; no profiles, photos or personal details. A player who asks to be removed is removed.
- **No live detection:** "live" means the event's broadcast times in the data. The CIRCUS never reads any API.

### Data

Reads the tournaments file (DAT-F16) and, for the finals playlist's winners, the World Champions file (DAT-F25). Stores a dismissed herald notice, the watched marks (D135) and, through LEGIO, the latest team left unsaved as a draft (D120), all in the browser.

### Connections

Teams open in LEGIO (M3) through the same import as Showdown text. The BIBLIOTHECA's World Champion page opens its final in the finals playlist (D169). Each Pokémon in a team list links to the BIBLIOTHECA (M2). The herald's notices appear in the shell (M0), on the CIRCUS door at the ATRIUM and in every hall. Once the FORUM exists (Phase 7), each event links to its FORUM thread, with a "contains results" warning (D142). A team left unsaved is remembered on the ATRIUM's wax tablet (SHL-F14, D120). From Phase 6 Rillaboom is also the assistant's voice here (M8, D82).

### Acceptance criteria (outline)

- **CIR-F01** *Given* I open the CIRCUS, *then* no request goes to YouTube until I press play, and the video then plays in the embedded player.
- **CIR-F04** *Given* a replay, *then* both players' teams are shown beside the video, and no element covers the player.
- **CIR-F05** *Given* a team from a Scarlet and Violet event, *when* I open it in LEGIO, *then* it opens unsaved in the Free format with no legality warnings, its Tera Types kept and labelled as having no effect under Champions rules (D154), and its spreads and natures labelled as assumed (D171); *if* I leave without saving, *then* it is kept as the draft shown on the ATRIUM's wax tablet (SHL-F14).
- **DAT-F16** *Given* a replay in the tournaments file with only one team list, *then* the pipeline stops and names the replay.
- **CIR-F02/D134** *Given* a past event, *then* the panel names no winner and the replay row labels each replay with its round and players; *when* I watch its final, *then* "Champion" appears beside the winning team; *when* I undo the watched mark, *then* the label disappears.
- **CIR-F08** *Given* I play a replay and reload, *then* it is marked as watched; *when* I undo the mark, *then* it is unwatched; *when* I export a full backup and import it elsewhere, *then* the marks come with it.
- **CIR-F09** *Given* the tournaments file lists an upcoming International with its checked date, *then* the calendar shows it with dates, place, regulation and "checked on", and links to the official calendar; *given* an event's dates have passed, *then* it leaves the calendar.
- **CIR-F07** *Given* an event's broadcast times include now, *when* I open any hall, *then* I see the herald's notice, and once dismissed it stays dismissed for that event.
- **CIR-F10** *Given* a World Championships final with an official video and both finalists' teams in the data, *then* it appears in «Finales del Mundial» with its year, place and finalists, and plays with both teams beside it; *given* a year whose final has no official video, *then* it is not in the playlist, and that year's World Champion page in the BIBLIOTHECA shows «Sin vídeo oficial» instead of «Ver la final».
- **QUZ-F12** *Given* a Grand Quiz question built from data, *when* I use Mew's lifeline, *then* a letter under Mew's seal gives the correct answer and links its BIBLIOTHECA page, and the lifeline is spent for the run; *given* the run ends, *then* «Repasar respuestas» lists every question with its correct answer and a link to its record or curiosity.
- **QUZ-F08** *Given* I answered nine questions right, *when* I quit or leave the game, *then* my score is 9; *when* I miss the tenth instead, *then* the run ends with 5. *Given* I use «Llama Embrujada», *then* another question of the same block replaces the current one and my number does not change. *Given* I use the 50/50, *then* the correct answer and one wrong one remain. *Given* a lifeline is spent, *then* it can't be used again in the run.
- **QUZ-F13** *Given* I solved today's Wordle and Deduction, *when* I choose «Compartir en el Foro» and tick both and my streaks, *then* a card with their spoiler-free grids and my streaks is ready to post in today's games thread or any post; *then* no answer, guess or other score appears on it, and no list or ranking of cards exists anywhere.
- **QUZ-F14** *Given* the clues ×4 from Grass, ×0 from Electric and ×1 from Water, *then* only Water/Ground fits them; *when* I answer Rock/Ground, *then* it says it is wrong and nothing else; *when* I answer Water/Ground, *then* the explanation shows Grass ×2 × ×2 = ×4 and links the type chart. *Given* hard mode, *when* I answer wrong, *then* the streak ends and the typing is shown.
- **QUZ-F20** *Given* Electric, Rock, Fire and Ice against Corviknight and Gyarados, *when* I choose Electric, *then* it is right and shows ×2 and ×4; *when* I choose another, *then* the run ends with the explanation. *Given* any round, *then* exactly one option is best by the rule. *Given* I open it from the ATHENAEUM, *then* every Pokémon shown is legal in the current regulation.
- **QUZ-F04** *Given* a riddle about Sawsbuck, *then* its Pokédex entry is shown in the active language with neither «Sawsbuck» nor «Deerling» readable. *Given* normal mode, *then* eight different Pokémon are offered, Sawsbuck among them and Deerling not; *when* I pick a wrong one, *then* it is crossed out and I can go on. *Given* hard mode, *then* no list is shown; *when* I type Sawsbuck, *then* it is solved and Sawsbuck opens its entry in the BIBLIOTHECA (D192); *when* I miss the sixth guess, *then* the answer is shown.
- **QUZ-F05** *Given* the hidden Pokémon is Arbok (Poison), *when* I guess Gengar (Ghost/Poison), *then* the first type is red, the second yellow, and evolution stage and weight carry arrows (lower and higher). *Given* hard mode, *when* the opening Pokémon and five more guesses miss, *then* the game ends and shows the answer. *Given* a game with a generation after the third, *then* no habitat is shown.
- **QUZ-F05** (forms) *Given* I type "Marowak", *then* Marowak and Alolan Marowak are offered as two answers; Alolan Marowak's row shows Fire, Ghost and Generation 7.
- **QUZ-F15** *Given* All stats in normal mode, *when* a round ends, *then* the next one asks about a different stat. *Given* hard mode, *then* no value is shown before I answer, and the question names both stats when they differ. *Given* two equal values, *when* I answer either way, *then* it counts as right. *Given* I open the game from the ATHENAEUM's speed control page, *then* it starts in Only Speed and every Pokémon shown is legal in the current regulation; *given* I open it from AENIGMA, *then* any Pokémon may appear.
- **QUZ-F07** *Given* easy mode, *when* I guess wrong, *then* I can go on guessing without limit. *Given* hard mode, *when* a game starts, *then* the window shows part of the outline, never only black or only background; *when* I miss, *then* it grows; *when* I miss the sixth guess, *then* the Pokémon is revealed. *Given* the hidden Pokémon is Palafin, *when* I answer Finizen, *then* it counts as right.
- **QUZ-F10** *Given* a board in play, *when* I right-click a tile, *then* it shows the Voltorb mark; *when* I left-click it, *then* it flips all the same. *Given* number marks are on, *when* I left-click and right-click a tile, *then* it shows 2 and 3 and nothing is flipped, and the board shows clearly that number marks are on.
- **QUZ-F11** *Given* I answered every question, *then* Delphox names my nature and one Pokémon; *when* I choose «Repetir», *then* new questions come and the next result is a different Pokémon.
- **QUZ-F01** *Given* it is 23:59 in Madrid, *when* the clock reaches 00:00 there, in winter or summer, *then* the dailies change for every trainer, wherever they are. *Given* any daily, *then* no mode is offered; *when* I solve it, *then* a button leads to the next one unsolved.
- **QUZ-F03** *Given* a game I have never opened, *then* Delphox explains it before I start. *Given* normal mode, *when* I ask for the hint, *then* it is given once and never names the answer; *when* I share the result, *then* it shows the hint was used. *Given* hard mode, *then* no hint is offered.
- **QUZ-F12** (D192) *Given* a PokéConexión board in play, *when* I click a Pokémon, *then* it is only picked; *given* the board is solved or given up, *when* I click any of the sixteen, *then* its BIBLIOTHECA entry opens, on its regional form if it is one; *when* I go back, *then* the finished board is still there.
- **QUZ-F16** *Given* normal mode, *when* I place a Pokémon next to another, *then* their joint turns solid green if they share what it asks for and broken red if not; *when* the twelve are green, *then* it is solved, whether or not it is the arrangement the code started from. *Given* hard mode, *when* I validate a full board with nine right joints, *then* it says 9 of 12 without showing which, and one attempt is used; *when* the sixth fails, *then* a solution is shown.
- **QUZ-F18** *Given* any board, *then* its four groups are of four different kinds, one per tier, and no other way of splitting the sixteen Pokémon into four groups of the catalogue exists. *When* I confirm three of a group and one wrong, *then* the game says one is wrong without naming it. *Given* normal mode, *then* mistakes never end the game; *given* hard mode, *when* I make the fourth, *then* it ends and shows the four groups. *Given* an unsolved group, *then* its tier is not shown.
- **QUZ-F18** (D191) *Given* any board, *then* no kind of group of the catalogue besides its own four, and no generation, has four or more of its Pokémon, unless they are all in the same group. (A trap fits two of the board's own four groups; only the split that uses all sixteen is right.)
- **QUZ-F17** (D191) *Given* I open a box in normal mode, *then* every evolution family in it with a member in the box's range has one in place.
- **QUZ-F20** (D191) *Given* rounds 1 to 8 of the wall, *then* the best option does at most half the damage of the next when defending, or at least double when attacking.
- **QUZ-F10** (D191) *Given* a round with 24 coins, *when* I leave the game, *then* the 24 coins are kept and the next game starts at level 1.
- **QUZ-F17** *Given* normal mode, *then* each gap shows only its number; *when* I choose the wrong Pokémon for it, *then* it says so and the gap stays open; *when* I come back another day, *then* what I placed is still there. *Given* hard mode, *when* I choose a wrong Pokémon, *then* the run ends and says how far I got.
- **QUZ-F19** *Given* I type "al", *then* only names that start with it are listed; *when* I type "tle", *then* Squirtle is listed; *when* I type "ting lu", *then* Ting-Lu is listed. *Given* any list, *then* no Pokédex number is shown.

**Testing approach:** pipeline validation tests on the tournaments file; end-to-end tests of loading on click, opening a team in LEGIO and the herald's notice.

### Out of scope

Standings tables, brackets and player pages (linked instead), Twitch, live game data such as each game's four picks or HP (none is published, D103), statistics from tournaments (the ATHENAEUM covers usage), hosting events.

---

## Review decisions

The assumptions in Draft 1 were reviewed on 2026-11-03.

| Where | Outcome |
| --- | --- |
| X-03 | Bilingual search kept (D30). |
| DAT-F04 | Battle items by default; categories kept to allow other items later (D31). Revised on 2026-11-21: every item is shown, battle items in full (D100). |
| DAT-F05, ARC-F03, STR-F17 | Learnsets cover every game; teams choose Free or Current regulation format (D32). Replaces the "current game only" assumption. |
| DAT-F07 | Hand-maintained list of competitive middle evolutions kept (D33). |
| STR-F14 | Autosave kept (D34). |
| LAB-F03 | Fixed demo first kept (D29); further ideas explored before Phase 4. |
