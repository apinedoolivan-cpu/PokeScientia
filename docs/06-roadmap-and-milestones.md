# Pokescientia — Roadmap and Milestones

**Version 1.79 — approved 2027-01-02** · Owner: @Alex

## Document status

Version 1.79, approved. Turns the approved documents (`01`–`05`) into an ordered plan of small milestones. It adds no features: every milestone points to features, decisions and acceptance criteria already defined.

- Phases 0–2 are planned in detail, Phase 3 in medium detail, Phases 4–7 as outlines. Later phases are detailed when they approach.
- Progress is tracked **in this document** (milestone checkboxes) and in `docs/progress.md` (session log). GitHub Issues are not used for now (D65).
- Changes are recorded in the vision's decision log. Later phases are added as new versions of this document.
- New decisions from this document: **D65–D67** (section 12). Version 1.1 adds the active team and team-centered calculation (D68, D69); version 1.2 adds type tiers and the member coverage view (D71, D72); version 1.3 redefines Phase 4 (D73–D75); version 1.4 adds the action scoring and the turn advisor (D76, D77); version 1.5 adds low-cost accessibility checks (D78); version 1.6 adds the image fallback switch and music (D79, D80); version 1.7 adds Smogon tiers (D81); version 1.8 adds the presenters as the assistant's voice to Phase 6 (D82); version 1.9 adds the competitive section and the VGC usage history (D83); version 1.10 adds the FORUM as Phase 6 and moves the quiz and the AI assistant to Phase 7 (D85–D87); version 1.11 casts Braviary for the FORUM (D89); version 1.12 makes Braviary the voice of moderation in Phase 7 (D90, D91); version 1.13 adds the `/commit-message` skill to M0.1 (D93); version 1.14 adds the presenters' responsibilities to Phase 7 (D94); version 1.15 adds PokéPaste links and the team sheet to Phase 2 (D95); version 1.17 adds low-cost security checks (D98); version 1.18 adds the ARMAMENTARIUM and every item (D99–D101); version 1.19 adds the CIRCUS to Phase 3 (D102–D105); version 1.44 makes the AI assistant and AENIGMA Phase 6 and the FORUM Phase 7, last and optional (D157, D158); version 1.49 adds the Smogon tier filter to M2.7b (D167).

## 1. Planning principles

1. **No deadlines.** Pokescientia is a personal project for practicing how to run a full project professionally. Effort is estimated in **hours of work**, never dates.
2. **Small milestones** (D66). Each one is roughly **4–12 hours**: one to four sessions at the owner's usual pace of about 2–3 hours a day. Each ends in a **working, committed state**.
3. **One milestone at a time.** Finish, check the definition of done, commit, then start the next. Within a phase, milestones can be reordered when their dependencies allow.
4. **Scope stays fixed per milestone.** New ideas go to the decision map (as an open question or a parked idea), not into the current milestone.
5. **Estimates are rough** and only help to size work. Being slower than an estimate is information, not failure.

## 2. Definition of done

A milestone is done when all of these hold:

- [ ] Its acceptance criteria (from `02-functional-modules.md`, or listed here for technical milestones) pass, as automated tests where possible.
- [ ] Lint, unit tests and the production build pass locally and in CI.
- [ ] Every new screen works in **Spanish and English**, in **Día and Noche**, from **360 px** wide, with the **keyboard**, and with **reduced motion** (X-01, X-04–X-07).
- [ ] No accessibility errors from axe on new screens (D20), and nothing shown by color alone, checked with the browser's color-blindness simulation (D78).
- [ ] Documents touched by the milestone are updated (new decisions in the vision and decision map).
- [ ] Committed with Conventional Commits and feature IDs (D53), and an entry added to `docs/progress.md`.
- [ ] Its box in the phase's **Progress** list is ticked.

## 3. How a milestone runs

1. **Start:** open Claude Code in VS Code's terminal at the repository root. It reads `CLAUDE.md`, `docs/progress.md` and the milestone here.
2. **Plan:** Claude restates the milestone's scope and proposes steps; the owner approves or adjusts.
3. **Build:** Claude implements in small steps; the owner reviews each change and runs the app.
4. **Check:** run the definition of done.
5. **Close:** the owner commits (Claude may suggest the message), adds the progress entry and ticks the box.

## 4. Overview

| Phase | Hall(s) | Goal | Milestones | Rough effort | Tag |
| --- | --- | --- | --- | --- | --- |
| 0 | ATRIUM | Foundations: project, CI, design system, shell, data pipeline | 10 | 61–92 h | `v0.1.0` |
| 1 | BIBLIOTHECA | The Pokédex as the *Historia Naturalis* with the PANTHEON and the HERBARIUM, plus the glossary and music | 15 | 95–151 h | `v0.2.0` |
| 2 | LEGIO | Team building and analysis; the active team; comparing two Pokémon in the BIBLIOTHECA; versions, variants and the game plan; competitive filters; organising the library; moving between halls; talking to the presenters | 19 | 121–187 h | `v0.3.0` |
| 3 | ABACUS, ATHENAEUM, CIRCUS | Calculator with your own team and the spread optimizer, then metagame and fundamentals, then official competition | 16 | 144–223 h | `v0.4.0` |
| 4 | COLOSSEUM | Turn-by-turn battle testing and the animated stage | outline | 120–200 h (the largest phase) | `v0.5.0` |
| 5 | — | Accounts and sync (Go backend) | outline | 70–110 h | `v0.6.0` |
| 6 | Every hall, AENIGMA | The AI assistant, voiced by the presenters (D158); then AENIGMA's games | outline | open | `v0.7.0`+ |
| 7 | FORUM | Reddit-style discussion with attachments from the halls; moderation in layers. Last and optional (D157) | outline | 90–150 h | `v0.8.0` |

At around 14 hours a week, Phase 0 takes roughly a month. This is only a sizing aid, not a schedule.

## 5. Phase 0 — Foundations (ATRIUM) · `v0.1.0`

**Goal:** a working, deployable skeleton. Both languages and themes, CI, the design foundations, the academy shell with its entrance, and real Pokémon data produced by the pipeline. No Pokédex pages yet.

**Progress**

- [ ] M0.1 — Workspace and tooling
- [ ] M0.2 — Continuous integration
- [ ] M0.3 — Prerender spike
- [ ] M0.4 — Design tokens and themes
- [ ] M0.5 — First components
- [ ] M0.6 — Academy shell
- [ ] M0.7 — ATRIUM and the presenter
- [ ] M0.8 — Pipeline foundation
- [ ] M0.9 — Pipeline content
- [ ] M0.10 — Close Phase 0

**Order:** M0.1 → M0.2 → M0.3 come first. After that, two tracks can alternate: the **interface track** (M0.4 → M0.7) and the **data track** (M0.8 → M0.9). M0.10 closes the phase.

### M0.1 — Workspace and tooling · ~6–10 h

- Node 26 LTS and `.nvmrc` (D54); `ng new` with the options in architecture §15 (D16, D52, D55).
- `outputMode: "static"`; `@angular/localize` with Spanish source under `/es/` and English under `/en/` (D1, D17, D50).
- ESLint with the layer import rules (architecture §3), Prettier, Vitest; `.vscode/extensions.json`.
- AI guidelines arranged at the root as in architecture §12 (D55).
- The `/commit-message` skill for Claude Code (`.claude/skills/commit-message/SKILL.md`): reads architecture §12 and the staged changes, and drafts the message for the owner to review (D93). From this milestone on, every commit message comes from it.

**Done when:** a production build produces `/es/` and `/en/` with a placeholder page each; lint and tests pass; Claude Code loads `frontend/CLAUDE.md`; the Angular MCP server works from the root; `/commit-message` drafts a §12-compliant message for M0.1's own commit.

### M0.2 — Continuous integration · ~3–5 h

- GitHub Actions workflow: install, lint, unit tests, production build on every push to `main` (D21).
- `npm audit` step in the workflow and Dependabot turned on (D98).

**Done when:** a push shows a green run; a deliberately failing test shows a red one.

### M0.3 — Prerender spike · ~5–8 h

- On an **optional experiment branch** (D57): generate a few hundred test pages per language from sample JSON with `getPrerenderParams`.
- Measure build time and output size; confirm how the data service reads data during the build and reuses it on hydration (architecture §7).

**Done when:** results and the chosen data-loading approach are written into architecture §7; the experiment is merged or discarded.

### M0.4 — Design tokens and themes · ~6–10 h

- Tokens for Travertino, Día and Noche (design §4, D63, D88); the generated type colors.
- Theme service: follows the device by default, remembers a manual choice, optional time-of-day mode (D62); a `MotionService` for reduced motion.
- Cinzel and Alegreya Sans self-hosted (architecture §8).
- **Design review:** decide **DP-2** (typography), **DP-6** (layout) and **DP-7** (motion) on a sample page.

**Done when:** the theme switches and is remembered; axe shows no contrast errors in either mode on the sample page; DP-2, DP-6 and DP-7 are recorded as decisions or revised.

### M0.5 — First components · ~6–10 h

- `ps-button`, `ps-toggle-group`, `ps-inscription`, `ps-type-badge`, `ps-stat-bar`, `ps-notice` (design §10), built on Angular CDK with component tests.

**Done when:** each component works with the keyboard, in both modes, and has tests.

### M0.6 — Academy shell · ~8–12 h

- Header with wordmark, plain-label menu, language switch and theme switch (with the plain sun and moon, D113); dentil band; footer with disclaimer (SHL-F02, SHL-F04, SHL-F05, X-11).
- Root redirect page as a post-build step (D51).
- About and credits (SHL-F06), not-found page (SHL-F07).
- **Design review:** decide **DP-1** (navigation, including the phone menu).

**Done when:** SHL-F04 and SHL-F07 acceptance criteria pass; switching language keeps the page (X-01); DP-1 is recorded.

### M0.7 — ATRIUM and the presenter · ~6–10 h

- Entrance with doors for every hall: open or closed with its phase (SHL-F01, design §3); the builders at the door being built and Conkeldurr's line on every closed door (SHL-F12, D115).
- `ps-presenter`: arch, plinth, dismissible introduction (SHL-F08, X-10). First presenter text.
- `ImageService` and `ps-pokemon-image` with the original fallback and the switch for all official images (X-15, D79). The theme switch gets its Solrock and Lunatone sprites through it (SHL-F05, D113).
- **Design review:** decide **DP-3** (presenter frame) and **DP-4** (artwork treatment).

**Done when:** SHL-F01, SHL-F05, SHL-F12 and X-15 acceptance criteria pass; the introduction stays dismissed after reload; DP-3 and DP-4 are recorded.

### M0.8 — Pipeline foundation · ~8–12 h

- `pipeline/` package (D45); inputs pinned (`@pkmn` versions, PokéAPI commit, D36).
- Download cache, ID mapping with `manual/id-mapping` (D37), CAP exclusion, validation and build report; `meta.json` (DAT-F09).

**Done when:** the report shows no unmatched entities; two runs produce identical output (DAT criteria).

### M0.9 — Pipeline content · ~9–14 h

- Output files for DAT-F01 to DAT-F07: Pokémon index and entries with forms, moves, abilities, items, learnsets, type chart.
- The files LEGIO's filters will read (architecture §5): abilities in the Pokémon index and the compact `learnsets/index.json`, about 1–2 h; written here because the same code produces them, used from M2.7b.
- Spanish overrides (D44), the middle-evolutions list (D33) and the type tiers file with its checks (DAT-F13); Smogon tiers from Showdown's data (DAT-F14); fallback report.

**Done when:** DAT-F01, DAT-F05, DAT-F09, DAT-F13 and DAT-F14 acceptance criteria pass; the measured data size is recorded in architecture §5; generated data is committed (D46).

### M0.10 — Close Phase 0 · ~4–6 h

- Playwright end-to-end tests and axe checks for the shell, in both languages and modes, added to CI.
- Review `docs/progress.md`; update documents; tag `v0.1.0` (D57).

**Done when:** CI runs end-to-end tests green; the tag exists.

## 6. Phase 1 — The Pokédex (BIBLIOTHECA) · `v0.2.0`

**Goal:** the *Historia Naturalis*: every Pokémon, move, ability and item, as a book and as a list, in both languages.

**Progress**

- [ ] M1.1 — Pokédex list
- [ ] M1.2 — Filters and sorting
- [ ] M1.3 — The entry: identity and science
- [ ] M1.4 — Forms and learnsets
- [ ] M1.5 — The book
- [ ] M1.6 — Moves
- [ ] M1.7 — Abilities and the ARMAMENTARIUM
- [ ] M1.8 — Type chart
- [ ] M1.9 — Global search
- [ ] M1.10 — Glossary and term tooltips
- [ ] M1.11 — Music and Settings
- [ ] M1.12 — The PANTHEON
- [ ] M1.13 — The HERBARIUM
- [ ] M1.14 — Marks and the navigation bar
- [ ] M1.14b — The laurel
- [ ] M1.15 — Close Phase 1

### M1.1 — Pokédex list · ~6–10 h

- Routes and prerender parameters from the generated data (M0.3 approach); data access service.
- List with the competitive view by default and "show all" (ARC-F01, D12).

**Done when:** ARC-F01 acceptance criterion passes; every Pokémon page is generated at build time.

### M1.2 — Filters and sorting · ~5–8 h

- Type, generation and name filters; sorting; state kept in the URL (ARC-F02).

**Done when:** ARC-F02 acceptance criterion passes.

### M1.3 — The entry: identity and science · ~8–12 h

- Entry sections: header with the type tier (ARC-F13), the competitive section with Doubles and Singles (ARC-F14), base stats, abilities, type effectiveness (domain logic with unit tests), evolution chain (ARC-F03); previous and next (ARC-F05).

**Done when:** ARC-F03, ARC-F13 and ARC-F14 acceptance criteria pass (Gengar's matchups and tier, both languages; competitive section without the VGC part).

### M1.4 — Forms and learnsets · ~6–10 h

- Form selector with form URLs (ARC-F04); learnable moves with generations, methods and the current-game marker (D32, D39).

**Done when:** ARC-F04 acceptance criterion passes (Alolan Ninetales).

### M1.5 — The book · ~10–14 h

- BIBLIOTHECA bookcase with its three shelves (D110) and Aegislash's bookend (ARC-F18, D117): the nine books, the appendices and the place of the other books; codex spread; thumb index; bookmarks; Libros/Lista switch; one page at a time on phones (D61, design §8). The book components are built once, for every book.
- **Design review:** decide **DP-5** (page turn) with the real animation.

**Done when:** the same entry is reachable as a book page and from the list with the same URL; page turns work with keyboard, swipe and reduced motion; DP-5 is recorded.

### M1.6 — Moves · ~6–8 h

- Moves list with filters including "spread moves" (ARC-F06); move detail page with the Pokémon that learn it (ARC-F07).

**Done when:** ARC-F07 acceptance criterion passes (Lanzallamas).

### M1.7 — Abilities and the ARMAMENTARIUM · ~8–12 h

- Abilities list and detail pages (ARC-F08), linked from the shelf's appendices.
- The ARMAMENTARIUM (D99, D100, D110): the book on the third shelf, its chapters by category, the items list opening on items available in the current game with "Show all", and the item page as a book page in its two levels of detail (ARC-F09).
- **Design review:** the chapters and the item page (design §8, §14).

**Done when:** every ability and every item has a page in both languages; ARC-F09 acceptance criteria pass.

### M1.8 — Type chart · ~4–6 h

- The 18×18 chart with one or two defending types (ARC-F10).

**Done when:** ARC-F10 acceptance criterion passes.

### M1.9 — Global search · ~6–8 h

- Bilingual, accent-insensitive search across Pokémon, moves, abilities and items (SHL-F03, DAT-F10, X-03).

**Done when:** SHL-F03 acceptance criterion passes in both languages.

### M1.10 — Glossary and term tooltips · ~5–8 h

- The glossary file in `pipeline/manual/` with its validation (DAT-F17, D107): the terms that appear in the BIBLIOTHECA first (spread move, priority, STAB, Stat Points…), in both languages.
- `ps-term` in `ui/` and the terms marked in our own texts (X-16). **Design review:** the tooltip on a real page.

**Done when:** DAT-F17 acceptance criterion passes; a marked term shows its definition by mouse, keyboard, touch and screen reader, in both languages.

### M1.11 — Music and Settings · ~10–16 h

- Choose free-licensed tracks that fit the academy or Pokémon (D80) and record their licenses for About; `AudioService` and `ps-music-control` (SHL-F09).
- The Settings page (SHL-F10, D112): the gear in the header, the Preferences section (music included) and clearing local data.
- «Tu Pokémon» (SHL-F15, D160): the portrait index from SpriteCollab at a pinned commit (DAT-F23), the picker with forms, shiny and expressions, portraits through the `ImageService` with the fallback.
- **Design review:** the picker (design §3, §14).

**Done when:** SHL-F09, SHL-F10, SHL-F15 and DAT-F23 acceptance criteria pass; every track's source and license, and SpriteCollab with its artists and license, appear on About.

### M1.12 — The PANTHEON · ~5–8 h

- Categories from Showdown's tags in the Pokédex data, with the group texts and lore notes in `pipeline/manual/` (DAT-F19); confirm the official Spanish term for Restricted.
- The category bookmark on the entry and the category filter in the list (ARC-F16, ARC-F02); the PANTHEON book with its four chapters and the allowed mark from the regulation data (ARC-F15). Glossary terms for the categories link to it (DAT-F17).
- **Design review:** the chapters and the bookmark (design §8, §14).

**Done when:** ARC-F15 and ARC-F16 acceptance criteria pass in both languages.

### M1.13 — The HERBARIUM · ~4–6 h

- PokéAPI's berry data joined to the berry items, with chapters and functions from its categories and a short hand-maintained list (DAT-F20); settle the draft chapters.
- The HERBARIUM book, opening on all berries; the berry spread; the function bookmarks (ARC-F17). The ARMAMENTARIUM's chapters no longer list berries.
- **Design review:** the chapters, the spread and the botanical drawings (design §8, §14).

**Done when:** ARC-F17 acceptance criterion passes in both languages.

### M1.14 — Marks and the navigation bar · ~6–9 h

- Marks and notes on every book's pages, the ribbon in the spine, and the "My marks" filter of the List view (ARC-F19, D121), through `MarksService`.
- The navigation bar on the *Historia Naturalis*: previous and next with number and name, the search box inside the book (on the search index from M1.9) and the filters (ARC-F20, D122).

**Done when:** ARC-F19 and ARC-F20 acceptance criteria pass in both languages, with keyboard and on a phone.

### M1.14b — The laurel · ~5–8 h

- The World Champions file in `pipeline/manual/` from 2011, every fact with its source, validated by the pipeline, with battle-only forms derived from Showdown's data (DAT-F25, D163).
- The laurel on the entry and on the winning form's tab, the World Champion page after the spread, and the «Campeones del mundo» filter of the List view (ARC-F22, ARC-F02).
- **Design review:** the wreath and the page (design §8, §14).

**Done when:** ARC-F22 and DAT-F25 acceptance criteria pass in both languages, with keyboard and on a phone.

### M1.15 — Close Phase 1 · ~4–6 h

- End-to-end tests for the Pokédex flows; performance check of a large list and an entry; data refresh if a new regulation is out (section 10); tag `v0.2.0`.

## 7. Phase 2 — Teams (LEGIO) · `v0.3.0`

**Goal:** build, keep and understand VGC teams in the browser, with one active team that every hall can use.

**Progress**

- [ ] M2.1 — Stat formulas and converter
- [ ] M2.2 — Showdown text
- [ ] M2.3 — Saving and the team library
- [ ] M2.4 — Team editor
- [ ] M2.5 — Rule warnings
- [ ] M2.6 — Type analysis
- [ ] M2.7 — Speed and doubles essentials
- [ ] M2.7b — Competitive filters
- [ ] M2.8 — From the Pokédex to the legion
- [ ] M2.8b — Moving between halls
- [ ] M2.8c — Talking to the presenters
- [ ] M2.8d — What the presenters find
- [ ] M2.9 — The active team
- [ ] M2.10 — PokéPaste and the team sheet
- [ ] M2.11 — Two books open
- [ ] M2.12 — Versions and variants
- [ ] M2.12b — Organising the library
- [ ] M2.13 — The game plan
- [ ] M2.14 — Close Phase 2

### M2.1 — Stat formulas and converter · ~6–8 h

- Domain code for Stat Points and EVs/IVs at level 50, natures, and the converter (STR-F19, D38), tested against `@smogon/calc`.

**Done when:** STR-F19 acceptance criteria pass as unit tests.

### M2.2 — Showdown text · ~6–8 h

- Parser and writer for Showdown team texts (STR-F05, STR-F06), with round-trip tests on real exported teams and real PokéPaste texts; defaults and notes for missing lines; `Level: 50` written on export.

**Done when:** STR-F05 and STR-F06 acceptance criteria pass, including the round trip and the missing-lines cases.

### M2.3 — Saving and the team library · ~8–10 h

- `TeamRepository` on Dexie with schema version 1, autosave, persistent storage (D43, STR-F14); team library with undo on delete (STR-F01); backup export and import (STR-F07), and the full backup in Settings with the storage used (SHL-F11, D112); import replaces after a confirmation, older backup versions upgraded, newer refused, sample files per version (D155).

**Done when:** STR-F01, STR-F14 and SHL-F11 acceptance criteria pass.

### M2.4 — Team editor · ~10–14 h

- Six slots with pickers (STR-F02, STR-F03), team format (STR-F17) and stat system (STR-F18); final stats shown.

**Done when:** STR-F17 and STR-F18 acceptance criteria pass.

### M2.5 — Rule warnings · ~5–8 h

- Regulation data (DAT-F08) and non-blocking warnings (STR-F04, D27), including items not available in the current game (D101). Research Q93 first.
- The regulation's end date and its notice, and the weekly CI check against Showdown's newest Champions format (D156).

**Done when:** STR-F04 acceptance criterion passes (duplicate Sitrus Berry), and DAT-F08's notice criterion (D156).

### M2.6 — Type analysis · ~6–8 h

- Defensive and offensive analysis with immunity abilities (STR-F08, STR-F09), team view and member view (D72), updating live (STR-F13).

**Done when:** STR-F08 and STR-F08/F09 acceptance criteria pass (Ground and Levitate; selecting a member).

### M2.7 — Speed and doubles essentials · ~6–8 h

- Speed tiers with Tailwind, +1, −1, Choice Scarf and Trick Room (STR-F10); doubles essentials from the move categories (STR-F11, DAT-F11).

**Done when:** STR-F10 and STR-F11 acceptance criteria pass.

### M2.7b — Competitive filters · ~6–10 h

- The filter panel in the Pokémon picker (STR-F34, D150): base Speed, learns a move, ability and several resistances at once (D177), type, provides a doubles role, Smogon tier (D167), as pure functions in `domain/`; the finer groups of the doubles categories (DAT-F11); opening the picker from the defensive analysis, the doubles essentials and the speed tiers with the filter set. Comes after M2.6 and M2.7, whose analyses open it. Q100 is reviewed here, once the analyses are working.

**Done when:** STR-F34 acceptance criteria pass in both languages, with keyboard and on a phone.

### M2.8 — From the Pokédex to the legion · ~3–5 h

- "Añadir a una legión" on entries (ARC-F11, STR-F12, D28).

**Done when:** STR-F12 acceptance criterion passes.

### M2.8b — Moving between halls · ~8–12 h

- The list of connections and `ConnectionsService` in `core/`; `ps-connections` in the shell with the connections between the BIBLIOTHECA and LEGIO (X-17, SHL-F16, D193); halls that keep their state; the question before losing work; «Limpiar la sala» (SHL-F17).
- **Design review:** the side menu beside the open book and LEGIO's editor, and on a phone.

**Done when:** X-17's first criterion and those of SHL-F16 and SHL-F17 that need only these two halls pass, in both languages and with the keyboard. Later halls add their own connections in the milestones that build them.

### M2.8c — Talking to the presenters · ~10–15 h

- `ps-conversation` and its place in the shell: the box, the options that follow what is selected, the dimming, the conversation kept with the hall's state and emptied by «Limpiar la sala» (SHL-F19, D195).
- Mew's, Falinks's and Arcanine's subtitles and options, as pure functions, with their texts in both languages; the answers that need more than what the hall shows come in M2.8d.
- Conkeldurr in the same box, with his two options (D197), about 1 h.
- The presenters' remarks on arrival, in the box (SHL-F18, D194), about 3–5 h: Mew's and Falinks's rules and texts, and the switch in Settings.
- **Design review:** the artwork's size, how dark the hall gets in both themes, the single column on phones.

**Done when:** the acceptance criteria of SHL-F18 and SHL-F19 pass, in both languages, with the keyboard, with reduced motion and on a phone. Later halls add their presenter's remarks and options in the milestones that build them.

### M2.8d — What the presenters find · ~4–7 h

- The rarest facts in the pipeline (DAT-F29); Mew's «¿Qué tiene de especial…?» and «Sorpréndeme» with them (D196).
- Falinks's «¿Qué aporta…?»: the team's analyses with and without the member, as a pure, tested function.
- Read the facts of a good number of ordinary Pokémon, and review Q110 with what is seen.

**Done when:** SHL-F19's acceptance criteria for Mew and Falinks (D196) pass in both languages.

### M2.9 — The active team · ~7–10 h

- `ActiveTeamService` in `core/`, remembered across visits (X-12, D68, architecture §3); `ps-team-strip` in the shell with switch and import (STR-F20); importing Showdown text makes the new team active (STR-F05); "Añadir a una legión" offers the active team first; «Volver a» the previous team (STR-F35, D151).

**Done when:** X-12, STR-F20 and STR-F35 acceptance criteria pass.

### M2.10 — PokéPaste and the team sheet · ~8–10 h

- Author and notes on teams (STR-F25); `PasteService` and import from a PokéPaste link in the library and the strip (STR-F23, D95, architecture §3); the team sheet with its print style (STR-F24, `ps-team-sheet`); export to PokéPaste with its confirmation (STR-F26, optional: may move later); PokéPaste credited on About.

**Done when:** STR-F23, STR-F24 and STR-F25 acceptance criteria pass, with PokéPaste replaced by recorded responses in tests; STR-F26's too if it is built here.

### M2.11 — Two books open · ~5–8 h

- "Compare" on an entry, the client-rendered `/pokedex/compare/:id/:otherId` route, the two condensed pages with the differences marked and a form selector on each side, stacked on phones (ARC-F21, D123). "Compare in battle" waits for M3.2.
- Marks join the full backup (SHL-F11, D121) if M2.3 didn't include them.

**Done when:** ARC-F21 acceptance criteria pass, except "Compare in battle".

### M2.12 — Versions and variants · ~8–12 h

- The `versions` table and `familyId` (schema migration); saving a version by hand; variants and the library's family groups with the core; comparing any two with the analysis differences; restoring (STR-F27, D124).

**Done when:** STR-F27 acceptance criteria pass; a backup with versions and variants round-trips unchanged.

### M2.12b — Organising the library · ~6–9 h

- Tags with suggestions, «En construcción» ready-made, renaming and deleting across teams (STR-F36, D152); the library's filters by tag, Pokémon, format and warnings, search and sort, kept in the URL; each row with its tags, format, marks and warning count (STR-F37). After versions and variants, so families are grouped and variants copy tags; the warning count reuses M2.5.

**Done when:** STR-F36 and STR-F37 acceptance criteria pass in both languages, with keyboard and on a phone.

### M2.13 — The game plan · ~8–12 h

- Openings with the four's facts and matchups against Pokémon (STR-F28, STR-F29, D126); the optional game plan section on the team sheet; the game plan in the backup and copied into variants.

**Done when:** STR-F28, STR-F29 and STR-F24/D126 acceptance criteria pass.

### M2.14 — Close Phase 2 · ~4–6 h

- End-to-end tests for building, importing (text and PokéPaste link), exporting and reloading a team, and for keeping the active team across halls and reloads; tag `v0.3.0`.

## 8. Phase 3 — Calculator, strategy and competition (ABACUS, ATHENAEUM, CIRCUS) · `v0.4.0`

Medium detail; specified fully when Phase 2 closes.

The phase starts with the calculator and the owner's own team (R20, D69), which needs no usage data. The CIRCUS closes it (D102): its data is small and static, and it opens teams in LEGIO.

- [ ] **M3.1 — ABACUS with your team** (CMP-F03, CMP-F04, CMP-F20, CMP-F26, STR-F22, D42, D129, D153, D154): the calculator with all 16 rolls and KO chances, in three columns with the field panel in the middle; every team member calculable, Free teams included, with what Champions lacks filled from generation 9 and labelled (confirm abilities and items here); the active team's members one click away; "Calcular" from LEGIO; "Copy result".
- [ ] **M3.2 — ABACUS analysis** (CMP-F07 to CMP-F11, CMP-F14): matchup grid, scenarios, roll chart, combined damage, accuracy-adjusted chances, one against the team; "Compare in battle" from the BIBLIOTHECA's comparison into the matchup grid (ARC-F21, D123).
- [ ] **M3.2b — Benchmarks and the spread optimizer** (CMP-F19, STR-F31, D127, D128) · ~12–18 h: benchmarks from any result, the exhaustive search in a Web Worker with nature choice, met and missing benchmarks, "Apply to member", and the member's spread reasons in LEGIO. Benchmarks from common sets wait for M3.7.
- [ ] **M3.2c — The cost of a benchmark** (CMP-F28, D168) · ~4–6 h: «¿Cuánto cuesta?» on a benchmark (the optimizer again without it, both spreads side by side), the opponent's best attack against the member and the active team, and the members that already meet the goal. The link to the opponent's usage page waits for M3.7.
- [ ] **M3.3 — Usage data pipeline** (DAT-F12, DAT-F15, D41, D83): confirm Smogon's file format and the archive's extent, add current usage and the VGC usage history to the pipeline.
- [ ] **M3.3b — The match board** (CMP-F21, CMP-F22, STR-F32, D130) · ~12–16 h: the first thing built with usage data. The opponent's six by quick fields, pasted text or a saved team, with assumed values labelled; the 6×6 board in the Web Worker under one second; the field bar and the match state; "Save as team" and the "Rival" tag. Measure the board's speed on a phone.
- [ ] **M3.3c — The matchup summary** (CMP-F27, D159) · ~4–6 h: the «Resumen» panel computed with the board in the Web Worker: the speed order of both teams with Tailwind and Trick Room, quick knockouts each way, both sides' doubles tools, the unanswered Pokémon; each line highlights its pairs; assumed values labelled.
- [ ] **M3.4 — ATHENAEUM** (CMP-F01, CMP-F02, CMP-F25, ARC-F12, D133): usage overview and common sets in entries, with past regulations in the selector; the VGC part of the competitive section (ARC-F12, ARC-F14).
- [ ] **M3.5 — Fundamentals, formations and the learning path** (CMP-F16 to CMP-F18, CMP-F23, CMP-F24, DAT-F18, DAT-F21, STR-F30, D106, D107, D125, D131, D132) · ~22–35 h: the beginner pages and the path with its read marks; the formation pages with their live part by premise; the formation definitions and LEGIO's formation label and checklist, linked to their fundamentals pages; matchups against a formation (STR-F29); the ten fundamentals texts in both languages and their validation; the fundamentals pages with their live part; roles on usage pages; the glossary page, and tooltips linked to the fundamentals pages. Design review of the ATHENAEUM's two sides (design §14).
- [ ] **M3.6 — Threat list** (STR-F21): the most-used threats against the active team, with "Calcular" on each row and the team's matchup note on its threat's row (STR-F29, D126).
- [ ] **M3.7 — Teams meet the metagame** (CMP-F05, CMP-F12, CMP-F15, STR-F15, STR-F16): benchmarks, one against many, your team in the metagame, fill from common set; benchmarks from a threat's common set in the optimizer (CMP-F19).
- [ ] **M3.7b — «Sugerir equipo»** (STR-F38, D176) · ~6–9 h: the partner facts as pure functions in `domain/` (open weaknesses answered and repeated, missing essentials provided, use together with each member), the list in LEGIO's picker with its sorts and the competitive filters, one slot at a time, and the no-usage-data case. Comes after the usage data (M3.4). Done when STR-F38's acceptance criteria pass in both languages, with keyboard and on a phone.
- [ ] **M3.8 — CIRCUS data** (DAT-F16, D104) · ~6–10 h: the tournaments file in `pipeline/manual/` and its validation; the current season's Internationals and Worlds, with the top cut replays and both team lists for each, and the top players; every World Championships Masters final from 2011 with an official video and the runner-up's team (D169, about 3–5 h more, after Q107); check how a live broadcast is embedded (the live video's ID by hand, or a channel-level live address).
- [ ] **M3.9 — CIRCUS** (CIR-F01 to CIR-F10, D169, SHL-F14, D102, D103, D105, D120, D134–D136) · ~13–18 h: watched marks and the "Champion" label after a watched final; the season calendar from the official calendar; the page with the player (privacy-enhanced, loaded on click), the event panel, the replay row, both teams beside each replay with "open in LEGIO", the season's top players; Rillaboom in the hall header and its event notices at the ATRIUM and in every hall; the draft of a team left unsaved and the wax tablet at the ATRIUM (SHL-F14, D120). Design review of the page (design §14).
- [ ] **M3.10 — Stretch** (CMP-F06, CMP-F13): trends and the formula explainer.
- [ ] **M3.11 — Close Phase 3** and tag `v0.4.0`.

## 9. Phases 4–7 (outlines)

**Phase 4 — COLOSSEUM (`v0.5.0`).** The largest phase, on purpose (D73). Specify it fully first (LAB features, Q63), then three parts:

1. **Battle engine spike** (Q75): check `@pkmn/sim` for Champions support, Free teams with Pokémon outside Champions (D154), forced outcomes, saving and restoring states, and simulation speed.
2. **Testing mode, without animation:** battle setup from the active team (LAB-F07), including "Test this opening" (D126), "Test in the Colosseum" from LEGIO, the version or variant choice, "Restart with the current team" and "Play this match" (STR-F33, LAB-F16, D137, D138), the turn matrix (LAB-F08), playing turns with the engine (LAB-F09), chosen or real chance (LAB-F10), the turn history (LAB-F11) and branching (LAB-F12), replaying with another variant (LAB-F17) and the battle summary (LAB-F18, D139) with the keys of the battle (LAB-F19, D170), each savable to the team's notes (LAB-F20, D172). Usable as text alone.
3. **The animated stage:** PixiJS setup, doubles stage, effect library, animated turns and playback controls with a reduced-motion version (LAB-F01, F02, F04–F06); the optional Three.js exploration (Q63).
4. **The action scoring** (LAB-F15, D77) as a study aid in testing mode. Shape the standing luck rules (Q99) in the specification.

Real match mode and the rival that plays by itself (LAB-F13, LAB-F14) wait for Phase 6 (D147, D157).

**Phase 5 — Accounts (`v0.6.0`).** Specify accounts and sync first (ACC features, Q6, Q34). Then the OpenAPI contract, the Go service, sign-in, sync of local teams, account deletion, the Account section of Settings (ACC-F06, D112), and hosting for the backend (Q7). The specification settles the account security checklist (Q91, D98).

**Phase 6 — The AI assistant and AENIGMA (`v0.7.0`+).** The project's distinguishing feature (D158), right after accounts: the assistant does not need them, since a user's own AI key stays in their browser (Q8). Specify the assistant first (AIA features, Q8, Q82). Each hall's presenter is the assistant's voice there (D82): a coach that explains and never plays for the trainer. The assistant's primary feature is the turn advisor (AIA-F03, D76), built in its four steps: facts, ranking and win estimates first (no language model needed), explanations last. The presenters' responsibilities come with it (D94): Falinks's inspection and fixes (AIA-F05) and his partners for an unfinished team (AIA-F13, D176), Noctowl's regulation briefing and matchup briefing in the ATHENAEUM (AIA-F06, AIA-F09, D159), Incineroar's battle review (AIA-F07), Metagross's reading of the benchmarks in ABACUS (AIA-F11, D168; an answer, not a responsibility), Incineroar's conclusions savable to the team's notes and Falinks's fixes from them, applied or as a variant (D172), and Delphox hosting the games (AIA-F08) with its rules and hints (QUZ-F03, D190), which works without a language model. Real match mode and the rival played by the assistant (LAB-F13, LAB-F14, D147) join the COLOSSEUM. Decide the hint mode (Q90) in the specification. Braviary's moderation waits for the FORUM (Phase 7). Then AENIGMA, specified on its own (QUZ features).

**AENIGMA's games** (D143–D145, order D189) are built one at a time, after the assistant, each one or two small milestones, in this order: Delphox's reading (D161, with the hall; its question pool DAT-F24 and the simulation that measures how many Pokémon can be the result, D180), Voltorb Flip (D146, with the scores), Deduction (D181, with the shared daily seed, guessing input, streaks and share grid), Who's That Pokémon? (D182), Higher or Lower (QUZ-F15, D183), PokéConexión (QUZ-F18, D184, with its catalogue of groups DAT-F28), the mosaic (QUZ-F16, D185), the Grand Quiz (D186) with the curiosities file (DAT-F22), the book of curiosities, the end-of-run review and Mew's lifeline (D173; the call, AIA-F12, once the assistant exists), the riddles (D187) with the Pokédex entries (DAT-F26), Pokédex Memory (QUZ-F17, D188), then the detective (QUZ-F14, D189) and the wall (QUZ-F20, D189), on one engine (about 8–12 h for the detective, less for the wall). The hall opens when the first games are ready. The games depend only on the Phase 1 data (the riddles also on DAT-F26, PokéConexión on DAT-F28), so the owner may build them earlier if wanted.

**Phase 7 — FORUM (`v0.8.0`).** The last phase, and optional: it may stay a design, and nothing in the earlier phases depends on it (D157). Needs a public deployment. Specify it fully first (FOR features): build or adopt (Q84), the legal requirements and minimum age (Q86), free CAPTCHA and filter tools (Q87), and personal mute (Q102). The presenter is Braviary (D89). Then:

1. **Reading:** categories, post lists and threads from the API (FOR-F01, FOR-F06, FOR-F07).
2. **Writing:** posts, nested replies, editing and deleting (FOR-F02, FOR-F04, FOR-F08), with entrance and rate limits from the first day (D87).
3. **Attachments** from the other halls, CIRCUS replays included, and importing teams from posts (FOR-F03, D142); AENIGMA's games and reading cards and the daily games thread (QUZ-F13, FOR-F19, D174).
4. **Votes, trust levels and reply notices** (FOR-F05, FOR-F10, FOR-F14), with replies sorted by votes (D140) and polls (FOR-F17, D141). Trust levels stay internal (D97). Event threads (FOR-F18, D142) join the seeded threads.
5. **Moderation:** reports, filters, review queue, penalty ladder, appeals, the LEX FORI and the public ACTA (FOR-F09, FOR-F11, FOR-F12, FOR-F15, FOR-F16; D96). Complete **before** the forum opens to the public. In the FORUM the assistant speaks as Braviary and becomes the main way to report and moderate (AIA-F04, D90): it handles reports and proposes actions, a moderator confirms penalties. Whether it may act alone on clear cases is decided once it has run (Q88).
6. **Launch content:** the first categories and seeded threads (FOR-F13), with Noctowl's metagame thread (AIA-F06) if a model can write it (Q8).

**Public deployment** is not tied to a phase. When the owner wants the site online, a short milestone decides hosting and address (Q7, Q35) and adds a deployment step to CI, with a Content Security Policy (D98). A natural moment is after Phase 1, when the Pokédex is usable. It must happen before Phase 7: the FORUM only makes sense online (D86, D157).

## 10. Recurring work

| Task | When | How |
| --- | --- | --- |
| **Regulation update** | When a new regulation starts (M-D runs until 2027-03-03); from M2.5, the weekly CI check says when (D156) | Data strategy §6: update `@pkmn` packages, edit the regulation file, run the pipeline, review the report, commit as `data:` (R17) |
| **Dependency updates** | About once a month | `ng update` for Angular, `npm outdated` for the rest, and any Dependabot proposals; one commit per update, CI must stay green (D98) |
| **Progress log** | End of every session | One entry in `docs/progress.md` |
| **Accessibility check** | At each phase close | Use the main flows with the Orca screen reader (included in Ubuntu); when possible, ask a color-blind user to try the new screens (D78) |
| **Builders' phase** | At each phase close | Update the current-phase value so Conkeldurr's crew moves to the next hall and the closed doors' lines change (D115) |
| **Document upkeep** | When a decision changes | Vision, decision map and the affected document in the same commit |

Before the pipeline exists (M0.9), a new regulation needs no work.

### Progress log format

```markdown
## 2026-11-14 · M0.1 Workspace and tooling

- Done: Angular 22 project in frontend/, both locales building.
- Next: ESLint import rules.
- Notes: ng new asked about SSR; chose static output as planned.
```

## 11. Risks

| Risk | Effect | Mitigation |
| --- | --- | --- |
| Scope creep from new ideas | Milestones never finish | New ideas go to the decision map or parked ideas (principle 4) |
| Prerendering ~6,600 pages is slow | Long builds | Measured in M0.3 before the Pokédex is built |
| Design choices keep changing | Rework | Decided at fixed review points (M0.4–M0.7, M1.5); tokens make colors cheap to change |
| A source changes format, or a regulation adds a mechanic | Pipeline or team builder breaks | Pinned inputs, pipeline validation; mechanics changes become their own milestone |
| Moderating the FORUM takes over the owner's time | Spam or abuse stays up, or the project turns into policing | Layers that need no moderator come first (D87); moderators recruited from trusted users later; the forum can be switched to read-only, or never built: it is the last phase and optional (D157) |
| The FORUM looks empty at launch | Visitors leave | Few categories and seeded weekly threads (FOR-F07, FOR-F13) |
| Keeping the CIRCUS current takes time | Missing or stale events | Only the big events, a few a season; the coverage rule keeps each one complete; the herald reads the dates already in the file (D104, D105) |
| Long breaks between sessions | Lost context | `docs/progress.md` and this checklist are the memory; every session starts from them |

## 12. Decisions

Recorded in [`01-vision-and-requirements.md`](01-vision-and-requirements.md).

| ID | Decision |
| --- | --- |
| D65 | Work is tracked in the documents: milestone checkboxes in `06-roadmap-and-milestones.md` and a session log in `docs/progress.md`. GitHub Issues and Projects are not used for now (revises the tracking part of D21). |
| D66 | Milestones are small (about 4–12 hours each, ending in a committed, working state) and estimated in hours, never dates. |
| D67 | Design proposals DP-1 to DP-7 are decided during Phase 0 and Phase 1 at fixed review points: DP-2, DP-6 and DP-7 in M0.4; DP-1 in M0.6; DP-3 and DP-4 in M0.7; DP-5 in M1.5. |
| D68 | The active team is built in Phase 2 (M2.9). |
| D69 | Phase 3 starts with ABACUS and the active team (M3.1–M3.2), before the usage data; the threat list follows the usage data (M3.6; renumbered by D107). |
| D86 | The FORUM is Phase 6, right after accounts; the quiz and the AI assistant move to Phase 7. A public deployment comes before Phase 6. |
| D95 | PokéPaste links, the team sheet, and author and notes are built in Phase 2 (M2.10, after the active team); the parser's missing-line rules go into M2.2. |
| D99, D100 | The ARMAMENTARIUM and every item are built in Phase 1 (M1.7, about 2–4 h more); item availability warnings in M2.5 (D101). |
| D93 | The `/commit-message` Claude Code skill is added in M0.1 and drafts every commit message from then on. |
| D102–D105 | The CIRCUS closes Phase 3, after the ATHENAEUM (M3.8, M3.9; renumbered by D107). Rillaboom's event notices come with it, built by code, without the assistant. |
| D106, D107 | The glossary and term tooltips come in Phase 1 (M1.10, before music); the fundamentals pages, roles and glossary page in Phase 3 (M3.5, right after the ATHENAEUM's usage pages, which their live part needs). Later milestones are renumbered: Phase 1 closes with M1.12 (M1.13 since D108), Phase 3 with M3.11. |
| D108, D109 | The PANTHEON and the category labels are built in Phase 1 (M1.12, about 5–8 h), after the glossary so its category terms can link to it; Phase 1 closes with M1.13 (M1.14 since D111). |
| D110, D111 | The bookcase and the book components are built once in M1.5 and reused by every book; the HERBARIUM is built in Phase 1 (M1.13, about 4–6 h); Phase 1 closes with M1.14. |
| D112 | Settings grows with the phases: Preferences and clearing data in M1.11, the full backup in M2.3, the Account section in Phase 5 (ACC-F06), the persona switch in Phase 6 if Q82 adopts it. |
| D113 | The theme switch is built in M0.6 with a plain sun and moon, and gets its Solrock and Lunatone sprites in M0.7, once the image service exists. |
| D115 | The builders are built with the ATRIUM in M0.7; at each release the current-phase value is updated, which moves the crew and changes the lines. |
| D117 | Aegislash's bookend is built with the bookcase in M1.5. |
| D120 | The CIRCUS draft and the ATRIUM's wax tablet are built with the CIRCUS in M3.9 (about 1 h more). |
| D121, D122 | Marks and the books' navigation bar are built in Phase 1 (M1.14, about 6–9 h), after the global search; Phase 1 closes with M1.15. Marks join the full backup in Phase 2. |
| D123 | Two books open is built in Phase 2 (M2.11, about 5–8 h); "Compare in battle" in M3.2 with the matchup grid; Phase 2 closes with M2.12. |
| D124, D126 | Versions and variants (M2.12, about 8–12 h) and the game plan (M2.13, about 8–12 h) are built in Phase 2; Phase 2 closes with M2.14. Matchup notes reach the threat list in M3.6; "Test this opening" comes with the COLOSSEUM's battle setup in Phase 4. |
| D125 | Formations are built in Phase 3 with the fundamentals (M3.5, about 4–6 h more), so each checklist can link to its page. |
| D127–D129 | "Copy result" in M3.1; the optimizer and spread reasons in their own milestone after M3.2 (about 12–18 h); benchmarks from common sets in M3.7. |
| D130 | The match board is built right after the usage data (M3.3b, about 12–16 h), before the ATHENAEUM: it is one of the project's reasons to exist (R20). |
| D131–D133 | The learning path and formation pages join M3.5 (about 8–13 h more, mostly writing); past regulations join M3.4 (about 2 h). |
| D134–D136 | Watched marks, the winner after watching and the season calendar join M3.9 (about 2–3 h more). |
| D137–D139 | The LEGIO link, "Play this match", replaying with another variant and the battle summary join Phase 4's testing mode; the match record (P7) and saving battles (P8) are parked. |
| D140–D142 | Reply sorting, polls, event threads, replay attachments and team import join Phase 7's FORUM parts 3 and 4. |
| D143–D145 | AENIGMA's games in Phase 6, one at a time in the order set by D179; they need only Phase 1 data, except the riddles' Pokédex entries (DAT-F26) and PokéConexión's groups (DAT-F28). |
| D146 | Voltorb Flip is AENIGMA's first game; it needs no Pokémon data beyond one image, so it can be built at any time. |
| D147–D149 | Phase 4 loses real match mode and the rule-based rival (to Phase 7, now Phase 6 by D157); the rival label changes in M3.3b; sample games join the formation pages in M3.5 when the videos are found. |
| D151, D152 | The way back is built with the active team (M2.9, about 1–2 h more); tags, filters, search and sort in their own milestone after versions and variants (M2.12b, about 6–9 h); the formation filter joins in Phase 3 with formations (M3.5). |
| D153 | The field panel is built with the calculator in M3.1 (about 2–3 h more). |
| D150 | The competitive filters are built in Phase 2 (M2.7b, about 5–8 h), after the type analysis and the speed and essentials milestones that open them. |
| D167 | The Smogon tier filter is built with the others in M2.7b, adding about an hour. |
| D177 | The ability filter and several resistances join M2.7b (about 1–2 h more). |
| D169 | The finals' data joins M3.8 (about 3–5 h more, once Q107 settles the sources) and the playlist joins M3.9 (about 1–2 h); «Sin vídeo oficial» joins the laurel's «Ver la final» in M3.9. |
| D170 | The keys of the battle join the battle summary in Phase 4's testing mode (about 2–3 h more); Incineroar's reading of them comes with its review in Phase 6. |
| D172 | Saving a key to the team's notes joins Phase 4's testing mode (about 1–2 h); Incineroar's conclusions in the notes and Falinks's fixes from them come with Phase 6. |
| D173 | The book of curiosities, the review and Mew's lifeline join the Grand Quiz's milestones in Phase 6 (about 4–6 h more, plus the owner's writing); «Ver en la Biblioteca» joins each of the other games (minutes each). |
| D174 | AENIGMA's cards and the daily games thread join Phase 7's attachments (about 3–4 h); World Championship questions join the Grand Quiz's milestone in Phase 6 (about 1–2 h, once Q107 settles the sources). |
| D175 | The type laboratory is the last game in AENIGMA's build order (D179); «Practicar en el Aenigma» on the ATHENAEUM's type matchups page comes with it. |
| D176 | «Sugerir equipo» gets its own small milestone in Phase 3 (M3.7b, about 6–9 h), once usage data exists; Falinks's directions come with the assistant in Phase 6. |
| D178 | AENIGMA's build order: Delphox's reading, Voltorb Flip, Deduction (with the daily seed, guessing input, streaks and share grid), Who's That Pokémon?, Wordle, the Grand Quiz, the riddles, the type laboratory; its detective is also unlimited, on the same engine. |
| D179 | Three more games join AENIGMA, each its own small milestone; the order is now: Delphox's reading, Voltorb Flip, Deduction, Who's That Pokémon?, Higher or Lower, Wordle, the mosaic, the Grand Quiz, the riddles, Pokédex Memory, the type laboratory (revises D178's row). |
| D180 | The reading's milestone measures coverage instead of requiring it; Voltorb Flip's includes the mouse, keyboard and touch schemes. |
| D181 | Deduction's milestone includes both modes, the choice of generations and the habitat clue for Generations 1 to 3. |
| D182 | The regional forms' data and colours (DAT-F27, about 2–3 h) join Deduction's milestone and serve Who's That Pokémon? too, whose own milestone has the silhouette, the reveal and the growing window. |
| D183 | Higher or Lower's milestone includes All stats, Only Speed and «Practicar en el Aenigma» on the ATHENAEUM's speed control page. |
| D184 | PokéConexión takes Wordle's place in AENIGMA's build order (revises D178's and D179's rows): Delphox's reading, Voltorb Flip, Deduction, Who's That Pokémon?, Higher or Lower, PokéConexión, the mosaic, the Grand Quiz, the riddles, Pokédex Memory, the type laboratory. |
| D185 | The mosaic's milestone includes the generator with its solver and both modes on the same board; no colour data needed. |
| D186 | The Grand Quiz's milestone includes the run with its blocks, quitting and drop, and the 50/50 and «Llama Embrujada»; writing enough hand-written questions for the three blocks is the owner's part. |
| D187 | The riddles' milestone includes the pipeline's comparison of entries, the choice of eight options and both modes; regional entries are not part of it. |
| D188 | The search list (QUZ-F19) is built with Deduction, the first game that needs it, and reused by the rest; Pokédex Memory's milestone includes the boxes, the landmarks and both modes. |
| D189 | The detective and the wall replace the type laboratory, last in AENIGMA's build order (revises D175's, D178's and D184's rows): Delphox's reading, Voltorb Flip, Deduction, Who's That Pokémon?, Higher or Lower, PokéConexión, the mosaic, the Grand Quiz, the riddles, Pokédex Memory, the detective, the wall. «Practicar en el Aenigma» on the type matchups page comes with the wall. |
| D190 | Rules, the hint and the Madrid-time day are shared parts built with the first games and reused by the rest; each game's milestone adds its own rules text and hint. The regional forms' colours (D182's row) are no longer needed. |
| D191 | PokéConexión's milestone includes preparing its boards in the pipeline; the difficulty steps of the wall and Higher or Lower are tuned when played. |
| D192 | Opening a Pokémon's entry when a game ends is a shared part, built with the first game that shows Pokémon and reused by the rest. |
| D193 | Moving between halls is built in M2.8b (about 8–12 h, before D194), as soon as there are two halls to connect; each later hall adds its connections as it is built. Taking a spread to a team the Pokémon isn't in joins M3.2b (about 1–2 h more); the connections that open usage pages wait for M3.4. |
| D194 | The presenters' remarks on arrival, with Mew and Falinks, take about 3–5 h (in M2.8c since D195); each later hall writes its presenter's when it is built. Presenters handing tasks to each other belongs to Phase 6 (Q82). |
| D195 | Talking to the presenters gets its own milestone, M2.8c (about 9–14 h, before D197), with Mew, Falinks and Arcanine and the remarks of D194, which leave M2.8b (back to about 8–12 h). Each later hall writes its presenter's options when it is built (a small addition, sized then); the chat with the AI belongs to Phase 6. |
| D196 | Mew's rarest facts and Falinks's comparison without the member make M2.8d (about 4–7 h). In Phase 3, about 3–5 h more in all: Noctowl's role with M3.4 and M3.5, Metagross's assumptions with M3.7 (they need usage data), Rillaboom's reasons with M3.9. Incineroar's answers belong to Phase 4's specification. |
| D197 | Talking to Conkeldurr joins M2.8c (about 1 h more). The subtitles cost nothing extra. |
| D157, D158 | The phases swap: Phase 6 is the AI assistant (first) and AENIGMA's games, Phase 7 the FORUM, last and optional; Braviary's moderation and the FORUM's metagame thread move with the FORUM; public deployment must come before Phase 7. Revises D86's row. |
| D159 | The matchup summary is built right after the match board (M3.3c, about 4–6 h); Noctowl's matchup briefing comes with the other responsibilities in Phase 6. |
| D160, D161 | «Tu Pokémon» joins Settings in M1.11 (about 3–4 h more, with the portrait index); Delphox's reading is AENIGMA's first piece in Phase 6, before Voltorb Flip (revises D146's row), and opens the hall. |
| D162 | The laurel is built after the marks (M1.14b, about 5–8 h, mostly the data file); «Abrir en LEGIO» and «Ver la final» join M3.9 with the CIRCUS, which then reads its World Championships winners from the same file. |
| D163 | Battle-only forms are derived by the pipeline in M1.14b; no change in time. |
| D98 | `npm audit` and Dependabot join CI in M0.2; the first public deployment adds a Content Security Policy; the Phase 5 specification settles the account security checklist (Q91). |
