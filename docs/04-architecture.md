# Pokescientia — Technical Architecture

**Version 1.57 — approved 2027-01-02** · Owner: @Alex

## Document status

Version 1.57, approved. Describes **how** Pokescientia is built: structure, layers, rules and tools. It covers Phases 0–2 in detail and only reserves space for later phases. Versions were checked on 2026-11-04 ([Sources](#sources)).

- Decisions (`D#`), requirements (`R#`) and features (`ARC-F03`…) are defined in docs 01–03.
- Decisions A1–A12 from the review are recorded as **D45–D56** (section 16). Three.js is recorded as a Phase 4 exploration option (Q63).

## 1. System overview

Pokescientia is a **static website**: every page is generated at build time, and no server runs while people use it. The only program besides the website is the data pipeline, which runs on the owner's computer.

```
 BUILD TIME (owner's computer)                          RUN TIME (visitor's browser)

 Showdown data (@pkmn) ─┐                               ┌──────────────────────────────┐
 PokéAPI CSV files ─────┼─► pipeline/ ─► frontend/      │ Angular app (static files)   │
 Hand-maintained files ─┘   (Node)       public/data/ ─►│  · prerendered pages /es/ /en/│
                                         (committed)    │  · JSON data, loaded on demand│
                                              │         │  · teams in IndexedDB         │
                                              ▼         └──────────────┬───────────────┘
                              ng build (CI or locally)                 │ images
                              ─► static files ─► free static host      ▼
                                                        raw.githubusercontent.com
                                                        (PokéAPI sprites, D40)

 Only when the user asks: pokepast.es, to read a pasted team link or create a paste (D95).

 Phase 5: Go API (backend/) with its OpenAPI contract (api/) for accounts and sync.
 Phase 6: the AI assistant; the user's own AI key stays in the browser (Q8).
 Phase 7: the same API serves the FORUM: posts, replies, votes and moderation (Q84).
```

## 2. Repository structure

The monorepo (D9) holds independent parts that share nothing but documents and, later, the API contract.

```
PokeScientia/
├── CLAUDE.md                     permanent instructions for Claude
├── .claude/
│   └── skills/commit-message/    the /commit-message skill, SKILL.md (section 12, D93)
├── README.md
├── .github/
│   └── workflows/ci.yml          CI (section 12)
├── .vscode/
│   ├── settings.json             shared editor settings
│   └── extensions.json           recommended extensions
├── .gitattributes                line endings (D57)
├── .nvmrc                        Node version (D54)
├── docs/                         planning documents
├── pipeline/                     data pipeline (D45), its own package.json
│   ├── manual/                   hand-maintained files (D33, D35, D37, D44, D104, DAT-F11, DAT-F13, DAT-F17, DAT-F18, DAT-F19, DAT-F20)
│   ├── src/                      pipeline code (TypeScript)
│   └── test/                     validation tests
├── frontend/                     Angular application, its own package.json
│   ├── public/data/              generated data, committed (D46)
│   └── src/                      application code (section 3)
├── backend/                      Phase 5: Go API
└── api/                          Phase 5: OpenAPI contract
```

`backend/` and `api/` don't exist until Phase 5. Each part is installed and tested on its own (`npm install` in `pipeline/` and in `frontend/`).

## 3. Frontend architecture

### Folder structure

Organized by hall, so each part of the site lives together and loads only when visited. Folder and route names use the English menu words; Latin inscriptions are display text only (D59, D60).

```
frontend/src/app/
├── core/          app-wide services: data access, preferences, theme, motion, storage
├── domain/        pure TypeScript: models, formulas, analyses (section 4)
├── ui/            our component library on Angular CDK (D49): ps-button, ps-card,
│                  ps-type-badge, ps-stat-bar, ps-dialog…
├── shell/         layout, header, navigation, global search, presenter area
└── halls/
    ├── atrium/       ATRIUM: home and hall doors (SHL-F01)
    ├── pokedex/      BIBLIOTHECA: shelf, codex, list, moves, abilities, items (the ARMAMENTARIUM, D99), berries (the HERBARIUM, D111), the PANTHEON (D108), types (M2)
    ├── teams/        LEGIO: team library, editor, analysis, converter (M3)
    ├── calculator/   ABACUS: damage calculator (M4, Phase 3)
    ├── strategy/     ATHENAEUM: usage data and trends, fundamentals, glossary (M4, Phase 3; D106)
    ├── tournaments/  CIRCUS: player, event panel, replays, teams, top players (M10, Phase 3)
    ├── colosseum/    COLOSSEUM: turn-by-turn battle testing and stage (M5, Phase 4)
    ├── forum/        FORUM: categories, threads, moderation (M9, Phase 7)
    ├── quiz/         AENIGMA (M7, Phase 6): the games room, one folder per game
    ├── settings/     Settings: preferences, data, later the account (D112)
    └── about/        About and credits, not-found page
```

### Layers and rules

| Layer | May use | Must not use |
| --- | --- | --- |
| `halls/` pages and components | `ui/`, `core/`, `domain/` | Another hall's internals |
| `shell/` | `ui/`, `core/`, `domain/` | Hall internals |
| `ui/` | Angular, Angular CDK | `core/`, `domain/`, halls (it only displays what it receives) |
| `core/` | Angular, `domain/` | `ui/`, halls |
| `domain/` | Plain TypeScript, `@smogon/calc` | **Angular**, the browser, `core/`, `ui/`, halls |

These rules are enforced by ESLint import restrictions, so a violation fails CI.

- Components are standalone (Angular's default).
- State lives in **signal-based services** (D16). A hall's state lives in its own service; shared state lives in `core/`.
- **The active team** (X-12, D68) is shared state: an `ActiveTeamService` in `core/` holds the selected team as a signal, reading it through `TeamRepository`. Every hall reads it from there, never from `halls/teams/`, so the layer rules hold. The strip that shows it is a `ui/` component placed by `shell/`.
- **PokéPaste** (D95): a `PasteService` in `core/` reads `https://pokepast.es/<id>/json` (text, title, author and notes; the site allows reading from any website) and hands the text to the Showdown parser in `domain/`. Export (STR-F26) submits PokéPaste's public form (`/create`: `paste`, `title`, `author`, `notes`) in a new tab, so no cross-site request is needed. Nothing else in the app talks to PokéPaste.
- **Opening a calculation from another hall** (STR-F22) navigates to `/calculator` with query parameters naming the team, the member and the side (for example `?team=…&attacker=2`); ABACUS reads them and loads the values from `core/`.
- **Moving between halls** (X-17, D193). The connections are **one typed list** in `core/` (from, to, what it needs, its label), matching the modules document. Each hall publishes what is selected as a signal in a `ConnectionsService` in `core/`; the live connections are computed from it, and `shell/` passes them to the menu in `ui/`, so no hall imports another. Following one navigates with query parameters, as in STR-F22: only IDs travel, and the destination loads the rest from `core/`.
- **Halls keep their state** (D193): each hall's state service lives as long as the site is open, not as long as its page, and the top bar's hall names link to that hall's last address. It is kept in memory only, so a reload, which a language change also is (one build per language), loses it. Before applying what arrives, or clearing, the hall's service says whether work would be lost, and only then is the trainer asked. The COLOSSEUM's battle is kept as the engine's saved state (Q75).
- Every hall is **lazy-loaded**: visiting the Pokédex never downloads the COLOSSEUM.
- Pages read route parameters as English IDs (D17, D37) and ask `core/` data services for data.

### Change detection: zoneless and OnPush (D52)

Angular has to know when to update the screen. Older versions used a library called **Zone.js**, which watched every click, timer and network response and then checked the whole page for changes. That works, but it's broad and wasteful.

New Angular 22 projects are **zoneless** and use **OnPush** by default:

- **Zoneless:** Angular no longer watches everything. It updates when something it tracks changes, mainly **signals**.
- **OnPush:** a component is only re-checked when its inputs change, one of its signals changes, or an event happens inside it.

In practice, the rule for us is simple: **anything that changes on screen is held in a signal** (or comes in through an input). Pokescientia already chose signals for state (D16), so this default fits naturally and makes pages faster.

## 4. Domain logic (D48)

`frontend/src/app/domain/` contains the platform's "science", in plain TypeScript with **no Angular imports**:

| Area | Contents | Features |
| --- | --- | --- |
| Models | Types for Pokémon, forms, moves, abilities, items, teams, spreads | All |
| Type effectiveness | Multipliers, including immunity abilities | ARC-F03, ARC-F10, STR-F08 |
| Stats | Formulas for Stat Points and EVs/IVs at level 50; natures | STR-F02, STR-F10 |
| Converter | `EVs = 8 × SP − 4` and the reverse, with warnings | STR-F19 |
| Team analysis | Defensive, offensive, speed tiers, doubles essentials, rule warnings | STR-F04, STR-F08–F11 |
| Competitive filters | Pure predicates over Pokémon data and the team's format: base Speed, learns a move, has an ability (any of those chosen), type and resistance (several types, all required, on the type-effectiveness functions; checked ability by ability, so one ability meets every condition, D177), provides a doubles role (on DAT-F11), Smogon tier "allowed in" (on DAT-F14, by Smogon's tier order, D167); combined with AND; never rank | STR-F34 |
| Partner facts (Phase 3) | For a team of one to five and a candidate: open weaknesses answered and repeated (on the type-effectiveness functions), missing doubles essentials provided (on DAT-F11), and use together with each member (usage data); each fact returned on its own, never a combined score | STR-F38, AIA-F13 |
| Showdown text | Parse and write team texts; recognize a PokéPaste link; report what was assumed for missing lines | STR-F05, STR-F06, STR-F23 |
| Damage (Phase 3) | Wrappers around `@smogon/calc`, always in its Champions mode, filling missing Pokémon, moves, abilities and items from its generation 9 data and reporting which were filled (D154); combined and accuracy-adjusted probabilities; benchmarks and the spread optimizer (exhaustive search, run in a Web Worker by ABACUS), and the result line from `@smogon/calc`'s description (D127, D129) | CMP-F03, CMP-F07–F13, CMP-F19, CMP-F20 |
| Team against the metagame (Phase 3) | Threat list and one-against-the-team: every member against a list of sets, built on the damage wrappers and speed formulas | STR-F21, CMP-F14, CMP-F15 |

**Battle logic (Phase 4)** lives in `halls/colosseum/`, next to the `@pkmn/sim` wrapper, because it depends on the engine's battle state: the action scoring (LAB-F15, D77) and, in Phase 6, the playouts for win estimates (AIA-F03). Both work without the user interface so the assistant can call them. Playouts run in a **Web Worker** so the page stays responsive; their affordable number depends on the speed measured in Q75.

Rules:

- Functions are **pure** where possible: same input, same output, no hidden state.
- Everything here has unit tests (section 11).
- Because it has no Angular imports, this folder can later become its own package (for the AI assistant, M8, or the Go backend) without rewrites.

## 5. Data pipeline (D45, D46)

### Technology

TypeScript run directly by Node 26 (Node runs `.ts` files without a separate build step, as long as the code uses only TypeScript features that can simply be erased, such as types; enums and similar are avoided). Dependencies: `@pkmn/dex`, `@pkmn/mods`, a CSV reader. Inputs are pinned (D36): package versions in `package-lock.json`, the PokéAPI data commit in a config file.

### Steps

1. **Download** PokéAPI's CSV files at the pinned commit (into an ignored cache folder).
2. **Read** Showdown data from `@pkmn/dex` and the Champions mod from `@pkmn/mods`.
3. **Filter**: official content only. Showdown also contains fan-made "CAP" Pokémon, moves and items; these are excluded (`isNonstandard: "CAP"`).
4. **Map IDs** between the sources (D37), using `manual/id-mapping` for exceptions. Unmatched entities stop the build.
5. **Merge**, taking each field from its single master source (D36).
6. **Apply manual files**: Spanish overrides (D44), middle evolutions (D33), doubles move categories (DAT-F11), regulation file (D35), and from Phase 3 the tournaments file (D104).
7. **Validate**: every reference resolves, required fields exist, both languages present or reported (DAT acceptance criteria). In the tournaments file, every Pokémon, ability, item and move in a team list must resolve, and a replay without both team lists stops the build (DAT-F16).
8. **Write** JSON to `frontend/public/data/` and a **build report** (fallbacks, warnings, counts).

Running it twice with the same inputs gives identical files.

### Output layout

```
frontend/public/data/
├── meta.json                  data version: build date, sources, game (DAT-F09)
├── pokemon/index.json         list data: ID, number, names, types, stats, abilities, flags
├── pokemon/<id>.json          one entry with all its forms (D11)
├── learnsets/index.json       every Pokémon and form: the moves it can learn, compact, for LEGIO's filters (STR-F34)
├── learnsets/<id>.json        per Pokémon: moves by generation and method (D39)
├── moves/index.json  moves/<id>.json
├── abilities/index.json  abilities/<id>.json
├── items/index.json  items/<id>.json
├── types.json                 type chart (DAT-F06)
├── search.json                bilingual search index (DAT-F10)
├── regulation.json            current regulation and rules (DAT-F08)
└── tournaments.json           CIRCUS: events, replays with both team lists, top players (DAT-F16, Phase 3)
```

Both languages live in the same files; every name and description has `es` and `en`.

**Estimated size:** learnsets are the largest part (about 3 MB as compact JSON, measured from Showdown's data); everything together should be roughly 5–10 MB, split into small files. Each refresh only commits what changed.

**Files for the filters** (STR-F34, D150, D177): LEGIO's picker filters every Pokémon at once, so it can't open one learnset file per Pokémon (over a thousand). `learnsets/index.json` lists, for each Pokémon and form, the moves it can learn, as positions in one shared list of move IDs, each marked when available in the current game (D32); generations and methods stay in the per-Pokémon files. It is loaded once, when the picker's filters are first used. Abilities, hidden and Mega ones included, are in `pokemon/index.json`. Measured on 2026-12-21 with `@pkmn/dex`, outside the repository: 1,416 Pokémon and forms and 840 moves take about 76 KB compressed (without the current-game mark), and a search by four moves and three stats takes well under a millisecond.

### Running it

From `pipeline/`: `npm run build-data`. Then review the report and the changes in `frontend/public/data/`, and commit (D46).

## 6. Internationalization (D1, D17, D50, D51)

- **Source language:** Spanish. Templates are written in Spanish and marked with `i18n` attributes; texts in code use `$localize`.
- **Translation file:** English, in **XLIFF** (`frontend/src/locale/messages.en.xlf`), extracted with `ng extract-i18n`. Each marked text carries a meaning and description (`i18n="meaning|description@@id"`) to give context when translating.
- **Builds:** one per language. Both languages live in subdirectories: Spanish under `/es/` and English under `/en/` (the `subPath` of each locale in `angular.json`).
- **Language switch:** a link to the same path in the other language (swap `/es/` and `/en/`). The choice is saved in localStorage.
- **Root page (`/`):** static hosting can't choose a language. A tiny static `index.html` at the root sends visitors to their saved language, otherwise the first of the browser's preferred languages (`navigator.languages`) that is Spanish or English, otherwise English (D114). It's written into the build output by a small post-build step, because Angular only writes files inside each language folder.
- **Game data:** names come from the data files (D2); the interface picks `es` or `en` based on the active build.

## 7. Rendering and routing (D16, D47)

### Rendering

`outputMode: "static"`: every route is **prerendered** to HTML at build time, for both languages, and no server is produced. The browser then **hydrates** each page (Angular takes over the prerendered HTML instead of redrawing it).

### Routes

Path words are English and identical in both languages (D17). Hall names and Latin inscriptions (D59, D60) only affect what's shown, not URLs.

| Route | Content | Rendering |
| --- | --- | --- |
| `/` (inside each language) | ATRIUM: academy entrance | Prerendered |
| `/pokedex`, `/pokedex/:id` | BIBLIOTHECA: shelf and list; entries as codex pages (forms have their own IDs, D37) | Prerendered, every ID |
| `/moves`, `/moves/:id` | Moves | Prerendered, every ID |
| `/abilities`, `/abilities/:id` | Abilities | Prerendered, every ID |
| `/items`, `/items/:id` | ARMAMENTARIUM: every item, a book of the BIBLIOTHECA (D99, D100, D110); berry pages too | Prerendered, every ID |
| `/berries` | HERBARIUM: the book of berries (D111); each berry's page stays at `/items/:id` | Prerendered |
| `/legendaries` | PANTHEON: Legendary, Mythical, Ultra Beast and Paradox Pokémon, a book of the BIBLIOTHECA (D108–D110) | Prerendered |
| `/pokedex/compare/:id/:otherId` | Two books open: two Pokémon compared (D123, Phase 2) | Shell prerendered; content in the browser (too many pairs to prerender) |
| `/types` | Type chart | Prerendered |
| `/teams`, `/teams/:teamId` | LEGIO: team library and editor (Phase 2) | Shell prerendered; content in the browser (teams live in IndexedDB) |
| `/calculator` | ABACUS: calculator (Phase 3) | Prerendered shell |
| `/strategy`, `/strategy/start`, `/strategy/fundamentals/:id`, `/strategy/formations/:id`, `/strategy/glossary` | ATHENAEUM: usage data and trends (past regulations by query parameter), the learning path, fundamentals and formation pages, and the glossary (Phase 3, D106, D107, D131–D133) | Prerendered, every ID |
| `/tournaments` | CIRCUS: official VGC tournaments (Phase 3) | Prerendered |
| `/colosseum` | COLOSSEUM: turn-by-turn battle testing and stage (Phase 4) | Prerendered shell |
| `/forum`, `/forum/:postId` | FORUM: categories and threads (Phase 7) | Shell prerendered; content loaded from the API in the browser |
| `/quiz` | AENIGMA (later) | Prerendered shell |
| `/settings` | Settings: preferences, data and, from Phase 5, the account (D112) | Prerendered shell; content from the browser's storage |
| `/about` | About and credits | Prerendered |
| `/404` | Not-found page | Prerendered; the host serves it for unknown URLs |

Parameterized routes list their IDs at build time with `getPrerenderParams`, read from the generated data.

**Size of the build:** about 4,900 entity pages (≈1,300–1,400 Pokémon and forms, ≈940 moves, ≈310 abilities, ≈2,200 items, D100) × 2 languages ≈ **9,800 HTML pages**, plus a copy of `public/data/` per language. Build output is **not** committed; CI builds it. Angular's documentation warns that large prerenders take time; the Phase 0 spike measures it (section 15).

**Data during prerendering:** pages load their JSON through one data service in `core/`. How that service reads files during the build (from disk) versus in the browser (over HTTP), and how the data is reused when the page hydrates, is validated in the Phase 0 spike before the Pokédex is built.

## 8. Styling (D16, D19, D49)

- **Design tokens** as CSS custom properties in `frontend/src/styles/tokens/`, in two levels:
  - *Primitives:* raw values (a marble white, a bronze, a spacing scale).
  - *Semantic tokens:* what they mean (`--color-surface`, `--color-text`, `--color-accent`, `--space-m`). Components only use semantic tokens.
- **Themes:** light and dark redefine the semantic tokens. The default follows `prefers-color-scheme`; a saved choice sets `data-theme` on `<html>`.
- **SCSS** is used for mixins, breakpoints and file organization, not for colors (those are tokens, so themes work at run time).
- **Components:** pages use only our `ui/` components (D49). Those are built on **Angular CDK** for behavior and accessibility (overlays, dialogs, listboxes, focus management, keyboard navigation) and styled with tokens.
- **Fonts:** free-licensed (R18) and self-hosted through Fontsource packages (OFL), so no external font requests are made. Specific fonts are chosen in the design document (Q28).
- **Type colors** (Fire, Water…) are tokens too, with contrast checked in both themes (D20).

## 9. Animation (D20, R15)

| Tool | Used for | Loaded |
| --- | --- | --- |
| CSS transitions | Small state changes (hover, focus, theme switch) | Always |
| GSAP (free, proprietary license, D56) | Interface motion and choreography: presenter entrances, hall transitions, list choreography, and the COLOSSEUM's timelines (it also animates PixiJS objects) | Where used |
| PixiJS (MIT) | The COLOSSEUM's 2D battle stage (WebGL/WebGPU) | Only in `/colosseum` |
| `@pkmn/sim` (MIT, Phase 4, D74) | Showdown's battle engine, extracted as a package: resolves each turn of a COLOSSEUM battle in the browser. Wrapped in `halls/colosseum/` behind a small interface (start battle, play turn, save and restore state), so the rest of the app never depends on it directly; possibly run in a Web Worker to keep the page responsive. Verified first (Q75) | Only in `/colosseum` |

- A `MotionService` in `core/` exposes a signal for `prefers-reduced-motion`. **Every** animation checks it; with reduced motion, motion becomes a fade or is skipped (X-06).
- Animations never hold essential information; the page must work with them off.
- The stack is **2D** (D56): Pokémon images are 2D (D40), and official 3D models can't be used.
- **Exploration option (Q63, Phase 4):** Three.js (MIT, 3D) for experiments with original content only, such as a 3D academy entrance or 2.5D camera effects in the COLOSSEUM. Evaluated when Phase 4 is specified; not part of the core stack.

## 10. Persistence (Phase 2, D3, D43)

- **Dexie** over IndexedDB, wrapped by a `TeamRepository` service in `core/`. Halls never use Dexie directly.
- Database schema has a **version number**; each change adds a migration so saved teams survive updates.
- **Versions, families and game plans** (D124, D126, Phase 2): a `versions` table (team ID, name, note, date, a full copy of the team) beside `teams`; each team gains a `familyId` (shared by its variants), an optional `formation` (Phase 3, D125) and its `gamePlan` (openings and matchups); each member gains its `benchmarks` (Phase 3, D128); the rival (D148) is marked by an `isRival` flag on at most one team, kept with the active team ID among the preferences' references, and its members mark which values are assumed (D130); a rival never has rows in `versions` nor a `familyId`. Added by a schema migration; `TeamRepository` is still the only way in. The family's core and every comparison are computed by the pure analysis functions, never stored.
- Every team stores its format (STR-F17) and stat system (STR-F18), plus an optional author and notes (STR-F25).
- **Tags** (D152): each team stores its `tags` as a list of strings, indexed as multi-entry so the library can filter by tag; renaming or deleting a tag runs as one transaction over every team that has it. Tags are not part of a version's copy. The library's filters by Pokémon, format and warnings are computed from the loaded teams, not indexed.
- Persistent storage is requested on first save (D43).
- **Backup format** (STR-F07, SHL-F11): a JSON file with a format version, the export date, the teams with their versions, families and game plans (D124, D126) and, from the full backup in Settings, the marks (D121) and the preferences. **Importing replaces, never merges** (D155): the file is parsed and validated in full first; then, in one Dexie transaction, the teams and their tables are cleared and written from the file; marks, watched replays and preferences are replaced only if the file holds them. An older format version is upgraded by the same migration steps as the database schema; a newer one is refused. Tests keep one sample file per format version.
- Preferences (language, theme, dismissed presenters, **active team ID**) use localStorage through a `PreferencesService`, with safe defaults if storage is unavailable. If the stored active team no longer exists, no team is active.
- **The CIRCUS draft** (D120, Phase 3): the latest CIRCUS team left unsaved, with its event, player, round and the date it was opened, as one localStorage entry through a `DraftService` in `core/`, outside the team library and its schema. Opening another CIRCUS team replaces it; it is removed when the team is saved, wiped, a week old (checked on read) or local data is cleared. It is not part of the backup.
- **Marks** (D121, Phase 1): the user's marked pages and notes, as one localStorage entry through a `MarksService` in `core/`, keyed by the page's kind and stable ID (`pokemon:ninetales-alola`, `item:choice-scarf`). Notes are plain text, at most 200 characters, never rendered as HTML (guideline 10).
- **Watched replays** (D135, Phase 3): the IDs of replays played, as one localStorage entry through a `WatchedService` in `halls/circus/`; the "Champion" label reads it (D134). In the full backup.
- **The current match** (D130, Phase 3): the opponent's six and the optional match state as one localStorage entry through a `MatchService` in `halls/calculator/`, kept until cleared.

## 11. Testing

| Level | Tool | What | Where |
| --- | --- | --- | --- |
| Unit | Vitest (Angular's default runner) | All of `domain/`: formulas, converter, analyses, parser, probabilities; checked against `@smogon/calc` where relevant | `frontend` |
| Component | Vitest with Angular testing utilities | `ui/` components and key page components | `frontend` |
| End-to-end | Playwright | User flows from the acceptance criteria, in both languages | `frontend/e2e` |
| Accessibility | axe (in Playwright) | Every page type, both themes (X-05) | `frontend/e2e` |
| Data | Vitest | Pipeline validation and snapshots of known Pokémon (DAT criteria) | `pipeline/test` |

**Guidelines:**

- Acceptance criteria in the module spec become tests, named with their feature ID (`ARC-F04: switching to the Alolan form…`).
- `domain/` aims for near-complete coverage; UI tests cover behavior, not appearance.

## 12. Tooling and CI (D21, D53, D54)

### Tools

- **Node 26 LTS** ("Lithium", LTS since 2026-10-28), recorded in `.nvmrc` and in both `package.json` files (`engines`).
- **ESLint** with Angular's rules and the import restrictions from section 3. **Prettier** for formatting.
- **npm scripts** (frontend): `start`, `build`, `test`, `e2e`, `lint`, `extract-i18n`. (pipeline): `build-data`, `test`.

### Commit messages (D53, D92)

This is the one place where commit message rules are written. `CLAUDE.md` points here, so Claude Code follows the same rules. **Who writes them:** Claude prepares each message; the owner reviews it and commits. Copilot's message generator is not configured (D92).

- **In the terminal (from M0.1):** the `/commit-message` skill (`.claude/skills/commit-message/SKILL.md`, D93). It reads this section and the staged changes (`git diff --staged`), uses what the session knows about why the changes were made, and drafts the message for review. It never commits. Claude Code may also load it on its own when asked for a commit message. Skills are Claude Code's current format for custom slash commands.
- **In a chat session:** Claude writes the message in the chat, following this section.

A good message lets someone reading the history understand **what changed and why** without opening the files. Messages are in English (D22) and follow **Conventional Commits**.

```
type(scope): summary

- ID or topic: what was decided or changed (IDs, versions)
- ID or topic: what was decided or changed
- versions: the document versions touched
```

**First line**

| Part | Rule |
| --- | --- |
| type (required) | `feat` new feature · `fix` bug fix · `docs` documentation only (`docs/`, `README.md`, `CLAUDE.md`) · `test` tests only · `refactor` code change that neither fixes a bug nor adds a feature · `style` formatting · `chore` tooling, configuration, dependencies · `data` regenerated data in `frontend/public/data/` or hand-maintained files in `pipeline/manual/` · `ci` GitHub Actions |
| scope (optional) | `shell`, `arc`, `str`, `cmp`, `lab`, `domain`, `ui`, `pipeline`, `i18n`, `docs`. Omitted when the change spans several areas |
| summary (required) | The **most important change, stated specifically**: imperative, lowercase, no final period, at most 72 characters for the whole line. Never vague on its own ("update files", "improve docs", "minor changes"); never a list of file names |
| IDs first | A feature being implemented or fixed starts the summary (`feat(arc): ARC-F04 add form selector`); so do decisions being recorded (`docs: D90, D91 …`) |
| mixed types | Use the type of the most important change; list the rest in the body |

**Body.** Required when the commit touches more than one area, adds or changes a decision, requirement or document version, or when the summary can't say everything important. Optional for small, single-purpose changes.

- **Organized by what changed, not by file**: Git already lists the files. One bullet per decision, requirement, question or feature, led by its ID (`D90:`, `Q88:`, `AIA-F04:`); a change without an ID is led by its topic (`Design §7:`, `pipeline:`).
- Say what was decided or changed, not that something changed: "R7 reworded to allow approved free proprietary tools", not "updated R7"; never "reflect changes" or "log updates".
- The right verb for each ID: **add** a new one, **revise** an existing one (naming it: "revises D89"), **close** a question ("closes Q85").
- The last bullet lists the document versions touched and the other files changed (`vision v1.23, modules v1.15, decision map, CLAUDE.md, progress`).
- If the reason for a change isn't known, describe the change precisely and don't guess a reason.
- Lines wrap at about 72 characters.

**Where each ID lives** (check before naming one):

| ID | Meaning | Defined in |
| --- | --- | --- |
| `D#` | Decision | `01-vision-and-requirements.md` (some documents repeat theirs in a closing table) |
| `R#` | Requirement | `01-vision-and-requirements.md` |
| `Q#` | Open question | `00-decision-map.md`, which never holds `D#` entries; a decided question points to its `D#` |
| `XXX-F##` | Feature (`ARC-F04`) | `02-functional-modules.md` |
| `DP-#` | Design proposal | `05-design-and-interaction.md` |
| `M#.#` | Milestone | `06-roadmap-and-milestones.md` |

**Examples**

Small changes, no body: `feat(arc): ARC-F04 add form selector` · `fix(str): STR-F19 correct rounding in EV to SP conversion` · `data: refresh for regulation M-D`.

Decisions across several documents:

```
docs: D90, D91 Braviary as the voice of moderation; presenters alive

- D90: in Phase 7 Braviary is the AI face of reporting and moderation;
  it proposes, a moderator confirms penalties, appeals go to a person;
  new AIA-F04
- Q88: Braviary acting alone on clear cases, once proven reliable
- D91: presenters shown alive with vivid personalities; statue
  treatment dropped for Braviary (revises D89); DP-3, DP-4 wording
- vision v1.23, modules v1.15, design v1.12, roadmap v1.12,
  decision map, CLAUDE.md, progress
```

### AI guidelines (D55)

The owner writes code with **Claude Code in VS Code's integrated terminal**, started from the repository root, and uses **Copilot** in VS Code for chat. Each tool reads its own instruction files:

| File | Written by | Read by | Contents |
| --- | --- | --- | --- |
| `CLAUDE.md` (root) | Us | Claude Code, always | Project rules, decisions, pointers to `docs/`. **Authoritative.** |
| `frontend/CLAUDE.md` | `ng new --ai-config claude-code` | Claude Code, when working on files in `frontend/` | Angular's official best practices (about 60 lines: standalone components, signals, `input()`/`output()`, native control flow, Signal Forms, `inject()`, WCAG AA and axe checks) |
| `.mcp.json` (root) | Generated in `frontend/`, moved to the root | Claude Code | Angular CLI's MCP server (`npx @angular/cli mcp`), which gives Claude Angular-specific tools and documentation |
| `.claude/skills/commit-message/SKILL.md` | Us (M0.1) | Claude Code, on `/commit-message` or when asked for a commit message | Reads section 12 and the staged changes; drafts the message (D93) |
| `AGENTS.md` (root) | Generated in `frontend/`, moved to the root, plus a short header we add | Copilot chat | Angular's best practices, preceded by: "Project rules are in `CLAUDE.md` and `docs/`; they win on conflict." |
| `.vscode/mcp.json` (root) | Generated in `frontend/.vscode/`, moved to the root | Copilot in VS Code | The same Angular MCP server |

Why files move: both tools read their configuration from the folder that is opened or where they start (the repository root), so files generated inside `frontend/` would otherwise be ignored. `frontend/CLAUDE.md` stays where it is, because Claude Code reads nested `CLAUDE.md` files when it works in that folder, which is exactly where Angular's rules apply.

Rules:

- The root `CLAUDE.md` and `docs/` win over any generated guideline. If a generated rule contradicts a decision, the generated file is edited and the change noted in the decision log.
- Phase 0 checks that each tool actually loads its files, and that the MCP server finds the Angular project when started from the root. Paths are adjusted if not.
- When Angular publishes new recommendations, the generated files can be regenerated (`ng generate ai-config`) and compared.

### Git practices (D57)

The owner works alone and commits straight to `main` (D21). These habits keep the history useful and `main` healthy:

1. **Review before committing.** Check the staged changes in VS Code's Source Control panel. Claude prepares the message (in the chat, or Claude Code from the staged changes) following the rules above; the owner reviews it and commits. Copilot's generated messages are not used (D92).
2. **One logical change per commit.** From Phase 0, commit each feature or step on its own (`feat(arc): ARC-F04 add form selector`), not a day's work at once.
3. **Commit often, push regularly.** GitHub is also the backup; unpushed work exists only on one computer.
4. **Never rewrite pushed history.** No force-push to `main`; a mistake is fixed with a new commit.
5. **Keep `main` working.** If CI fails, fixing it comes before new work.
6. **Tag milestones.** The end of each phase gets a version tag (`v0.1.0` after Phase 0, `v0.2.0` after the Pokédex…), optionally with a GitHub Release listing the changes.
7. **Track work in the documents.** Milestone checkboxes in `06-roadmap-and-milestones.md` and the session log in `docs/progress.md` (D65); a commit names its feature ID or milestone instead of an issue number.
8. **Consistent line endings.** `.gitattributes` stores every text file with LF endings, so Windows editors never make whole files appear changed.
9. **Experiment branches are optional.** A short-lived branch may be used for a risky experiment (for example, the Phase 0 spike) and deleted if it fails. Not required by the workflow.

### CI (GitHub Actions)

On every push to `main`:

1. Install with `npm ci` (frontend; pipeline when its files change).
2. Lint.
3. Unit and component tests; pipeline tests when it changes.
4. Production build (both languages, prerendered).
5. End-to-end and accessibility tests against the built site.
6. `npm audit --audit-level=high` (D98). Dependabot, enabled in the repository settings, proposes dependency updates; each is reviewed like any other change.

**Weekly (D156, from M2.5):** a scheduled workflow installs the latest `@pkmn/mods`, finds its newest Champions VGC format and compares it with the regulation file's format ID; a newer one fails the run. It changes nothing in the repository.

A failure shows on the commit in GitHub; a failed scheduled run is emailed to the owner. Deployment is added when hosting is chosen (Q7), with a Content Security Policy that allows only our own scripts and the sites we read from (image sources, `pokepast.es`) (D98), plus, from Phase 3, YouTube's privacy-enhanced player (`youtube-nocookie.com`) and its video thumbnails for the CIRCUS (D104). The referrer policy must still send the site's address: YouTube's embedded player refuses to play without it.

## 13. Coding guidelines

1. **Types and type chart come from data.** Never hardcode the 18 types.
2. **IDs are opaque text.** Never assume an ID contains a Pokédex number.
3. **Components receive data as inputs.** Entry sections don't look things up by number themselves.
4. **Image URLs come from data**, never built from a pattern in components (D40). Components ask an `ImageService` in `core/` for a Pokémon's image; it returns the official URL or the original fallback, depending on one setting (X-15, D79). The users' Pokémon Mystery Dungeon portraits (D160) go through the same service, from the portrait index (DAT-F23) and SpriteCollab's pinned commit.
- **Music** (SHL-F09, D80): an `AudioService` in `core/` plays free-licensed tracks from `frontend/public/audio/`, loaded only when played; volume and on/off are stored with the other preferences.
5. **No hardcoded format rules.** Level, clauses and legality come from `regulation.json` (R17).
6. **Every visible text is translatable** (`i18n` or `$localize`); no concatenated sentences.
7. **Everything that changes on screen is a signal** (D52).
8. **Accessibility is part of "done"** (D20): keyboard, labels, contrast, reduced motion.
9. **Small, focused files**, named with Angular's 2025 style guide (the default for new projects).
10. **Imported text is never HTML** (D98). Showdown text, PokéPaste fields and backup files are shown through interpolation only, never `[innerHTML]` or `bypassSecurityTrust…`, and are checked against their expected shape, with length limits, before they are saved.

Guidelines 1–4 also keep the parked fakémon idea (P1) cheap if it's ever reopened.

## 14. Future: backend (Phases 5 and 7)

Reserved only:

- `backend/`: a Go API for accounts and team sync (D4); framework and database are Q34.
- `api/openapi.yaml`: the contract; the frontend generates its TypeScript types from it.
- The frontend keeps working without it (local-first, D3).
- From Phase 7 the API also serves the FORUM (M9), the last and optional phase (D157): posts, replies, votes, reports and moderation, under the rules of D87. Whether the forum is built on our own API or adopts an existing open-source forum engine is Q84.
- Security for accounts, the FORUM and the AI assistant follows D98; its checklist is Q91.

## 15. Phase 0 setup

The steps that start Phase 0, after this document and the design document are approved.

1. Install **Node 26 LTS**; add `.nvmrc` with `26`.
2. From the repository root, create the Angular project in `frontend/`:

   ```bash
   npx @angular/cli@22 new pokescientia --directory frontend --style scss --ssr --routing --prefix ps --skip-git --package-manager npm --ai-config claude-code --ai-config vscode
   ```

   | Option | Why |
   | --- | --- |
   | `--directory frontend` | The app lives in `frontend/` (D9) |
   | `--style scss` | D16 |
   | `--ssr` | Adds `@angular/ssr`, needed for prerendering (switched to static output in step 3) |
   | `--routing` | Routes per hall |
   | `--prefix ps` | Component names start with `ps-` (`ps-button`) |
   | `--skip-git` | The repository already exists |
   | `--package-manager npm` | D16 |
   | `--ai-config claude-code --ai-config vscode` | Angular's official AI guidelines for Claude Code and Copilot (D55, section 12) |

   Defaults kept: standalone components, zoneless with OnPush (D52), Vitest, strict TypeScript, 2025 file naming.
3. Set `outputMode: "static"` and the i18n configuration (Spanish source under `/es/`, English under `/en/`) in `angular.json`; add `@angular/localize`.
4. Add ESLint (`ng add angular-eslint`), Prettier, Playwright and axe.
5. Create `pipeline/` with its own `package.json`, and the hand-maintained files in `pipeline/manual/`.
6. Add `.vscode/settings.json` (shared editor settings) and `.github/workflows/ci.yml`.
6b. Arrange the AI guidelines as described in section 12 (move the MCP configurations to the repository root, create the root `AGENTS.md`, and check that both tools load them).
6c. Add the `/commit-message` skill (section 12, D93).
7. **Spike** (a short experiment, kept or discarded): prerender a few hundred test pages in both languages, measuring build time and size, and confirm how the data service reads data during the build and during hydration. Results are written into this document before the Pokédex is built.

[`06-roadmap-and-milestones.md`](06-roadmap-and-milestones.md) turns these steps into Phase 0 milestones M0.1–M0.3.

## 16. Decisions

Approved in review on 2026-11-04.

| Review | Decision | Summary |
| --- | --- | --- |
| A1 | D45 | The data pipeline lives in its own `pipeline/` folder with its own `package.json`; hand-maintained files in `pipeline/manual/` |
| A2 | D46 | Generated data is committed to `frontend/public/data/` after each manual run |
| A3 | D47 | Every page is prerendered, including every Pokémon, move, ability and item |
| A4 | D48 | Domain logic lives in `frontend/src/app/domain/` and never imports Angular |
| A5 | D49 | UI built from our own components on Angular CDK; pages use only our components (closes Q2) |
| A6 | D50 | Translation files in XLIFF, with meaning and description for each text |
| A7 | D51 | A static root page redirects to the saved language, else the browser's, else Spanish (revised by D114: else English) |
| A8 | D52 | Zoneless change detection with OnPush (Angular 22 defaults) |
| A9 | D53 | Conventional Commits with feature IDs (revised by D92) |
| — | D92 | Commit message rules live only in section 12; `.github/commit-instructions.md` and Copilot's commit setting removed |
| — | D93 | `/commit-message` Claude Code skill, added in M0.1, drafts every commit message |
| A10 | D54 | Node 26 LTS, recorded in `.nvmrc` and `engines` |
| A11 | D56 | Keep GSAP (free, proprietary license) with PixiJS as the 2D animation stack; R7 reworded to allow explicitly approved free proprietary tools |
| A12 | D55 | Generate Angular's AI guidelines for Claude Code and Copilot; arrange them at the root as in section 12; root `CLAUDE.md` stays authoritative |
| — | D57 | Git practices for a solo developer (section 12) and `.gitattributes` with LF line endings; experiment branches optional |
| — | D79, D80 | `ImageService` with an original fallback and one switch for all official images; `AudioService` for free-licensed music |
| — | D76, D77 | Action scoring and playouts beside the battle engine wrapper, independent of screens; playouts in a Web Worker (section 4) |
| — | D85–D87 | FORUM reserved: `halls/forum/`, `/forum` routes whose content comes from the API, and forum data in the backend from Phase 7 (Q84, D157) |
| — | D68, D69 | Active team as shared state in `core/` (`ActiveTeamService`), its ID kept in preferences; calculations opened from other halls through `/calculator` query parameters (section 3) |
| — | D98 | Low-cost security: imported text never rendered as HTML (guideline 10), `npm audit` in CI, a Content Security Policy at deployment; account checklist in Q91 (section 14) |
| — | D99–D101 | Every item from PokéAPI, battle items completed from Showdown with their current-game availability (pipeline step 5); `/items` pages for every item, about 3,400 more prerendered pages (section 7) |
| — | D95 | `PasteService` in `core/` reads PokéPaste's `/json` view and exports through its public form; parsing stays in `domain/` (section 3) |
| — | D102–D105 | CIRCUS: `halls/tournaments/` and a prerendered `/tournaments` route; a hand-made tournaments file in `pipeline/manual/`, validated and written to `tournaments.json`; YouTube's player in privacy-enhanced mode, created only when the user presses play, and allowed by the Content Security Policy; the herald's notices live in `shell/` and read the same file (sections 3, 5, 7, 12) |
| — | D106, D107 | ATHENAEUM: `halls/strategy/` and prerendered `/strategy` routes (about 10 fundamentals pages per language at first); glossary and fundamentals texts in `pipeline/manual/`, validated for both languages and written to JSON; `ps-term` tooltip in `ui/` from Phase 1 |
| — | D108, D109 | PANTHEON: in `halls/pokedex/`, a prerendered `/legendaries` route; each Pokémon's category from Showdown's tags written into the Pokédex data; group texts and notes in `pipeline/manual/` |
| — | D110, D111 | Every BIBLIOTHECA section is a book: one book component set (`ps-book`, `ps-book-page`, `ps-thumb-index`, `ps-bookmark`) for all of them; HERBARIUM: a prerendered `/berries` route, berry pages at `/items/:id`, PokéAPI's berry data joined to items in the pipeline |
| — | D112 | Settings: `halls/settings/` and a `/settings` route; it reads and writes through `PreferencesService` and `TeamRepository`, never storage directly; the backup format gains the preferences |
| — | D114 | The root page's fallback language is English; Spanish stays the source language of the build |
| — | D115 | The list of halls in `core/` gives each hall's phase; one current-phase constant, updated at each release, lets the entrance place the crew and choose each closed door's line |
| — | D120 | `DraftService` in `core/` keeps the latest unsaved CIRCUS team as one localStorage entry with its opening date; LEGIO writes it, the ATRIUM reads it for the wax tablet (section 10) |
| — | D121–D123 | `MarksService` in `core/` (localStorage, in the backup); the books' navigation bar is one `ps-book-nav` component reusing the search index and the List view's URL filters; the comparison is a client-rendered `/pokedex/compare/:id/:otherId` route whose "Compare in battle" uses the `/calculator` query parameters (sections 3, 10) |
| — | D124–D126 | A `versions` table and `familyId`, `formation`, `gamePlan` on teams (schema migration, section 10); comparisons and the family core from the pure analysis functions; formation definitions as JSON from `pipeline/manual/` (Phase 3) |
| — | D127–D129 | The optimizer as pure functions in `domain/` over the `@smogon/calc` wrappers, run in a Web Worker so the page stays responsive; members' `benchmarks` in the team schema; "Copy result" from the library's own description |
| — | D130 | The match board in `halls/calculator/`: the 36 pairs computed by the `domain/` damage functions in the same Web Worker as the optimizer, under one second; `MatchService` for the current match; the `rival` tag and assumed markers in the team schema (section 10) |
| — | D131–D133 | `/strategy/start` and `/strategy/formations/:id` prerendered; the path's order as a list in `pipeline/manual/` beside the texts; read marks as one localStorage entry; formation pages read DAT-F21, the same file LEGIO uses; past regulations from the usage history files |
| — | D134–D136 | `WatchedService` in `halls/circus/` (localStorage, in the backup); the tournaments file gains upcoming events with check dates and each final's winner, validated by the pipeline |
| — | D137–D139 | Battle setup takes a team copy (any version or variant) from `TeamRepository`; "Replay with another variant" re-feeds the recorded actions and forced outcomes to the engine wrapper as a new branch; the battle summary is pure functions in `halls/colosseum/` over the turn history; "Play this match" passes the match board's opponent to the setup |
| — | D140–D142 | Replies sorted by votes per nesting level in the API; polls as their own table with per-option totals and a per-account vote record kept only to prevent double voting, never exposed; event threads opened by a scheduled job from the tournaments file's dates; replay attachments by replay ID; team import through the existing Showdown text parser |
| — | D143–D145 | AENIGMA's games as separate lazy-loaded routes under `halls/quiz/`; the daily answer from a seeded pure function of the date and the game (same for everyone, no server); a shared guessing input and scores service; scores, streaks and progress in localStorage |
| — | D146 | Voltorb Flip under `halls/quiz/`: board generation from the original level table and the rules as pure, tested functions; the level kept in memory only (leaving resets it); coins in the scores service; marks are display state only and never block a flip, and the browser's context menu is turned off on the board only (D180) |
| — | D182 | Who's That Pokémon?: the artwork painted black in the browser (a CSS filter for the whole silhouette); in hard mode a canvas reads its transparency, picks a starting spot where silhouette and background are balanced, and grows the window; the choice of spot is a pure, tested function. When official images are switched off (X-15) the game is unavailable and says so. |
| — | D184 | PokéConexión: the board generator as a pure, tested function over the catalogue (DAT-F28): one group per tier, four kinds, no species twice, every possible split checked, at least two traps, retried until a board passes; the daily uses the date as seed, so every trainer gets the same board. |
| — | D185 | The mosaic: a pure, tested generator (a finished board first, each joint assigned one link its two Pokémon share, eight pieces shuffled) and a solver that counts solutions and stops at the fifth; boards outside D185's rules are discarded; the daily uses the date as seed. |
| — | D186 | The Grand Quiz: the run (questions, blocks, lifelines, quitting, the drop after a miss) as a pure, tested state machine; the run lives in memory only and leaving the route ends it with the score reached; the identifiers of the questions seen lately are kept in the browser. |
| — | D187 | The oracle's riddles: the choice of the seven other options as a pure, tested function over the close Pokémon the pipeline computed (DAT-F26) and the traits already in the data; the daily uses the date as seed, options and their order included. |
| — | D188 | The games' search list as one shared component with its matching in a pure, tested function (normalised names, starts-with first, contains from three letters); each game says which Pokémon it offers and whether images are shown. Pokédex Memory draws only the boxes in view. |
| — | D189 | The detective and the wall on one engine over the type chart: a pure, tested function that picks clues until exactly one of the 171 typings fits, and another that ranks a round's options by D189's rule and rejects ties. |
| — | D190 | The daily's date is computed in the `Europe/Madrid` time zone (`Intl.DateTimeFormat`), never the device's own, by one pure, tested function every daily uses, summer time included; each game gives its rules text and a pure function for its hint to a shared component. |
| — | D191 | PokéConexión's generator (D184's row) runs in the pipeline, with the same pure, tested functions, and the browser only reads the prepared boards; the steps of the wall and Higher or Lower are plain tables of settings, easy to tune. |
| — | D193 | Connections as one typed list and a `ConnectionsService` in `core/`; what is selected published as a signal; hall state services that outlive their pages, in memory only (section 3) |
| — | D194 | Each hall's arrival remark is chosen by a pure, tested function in `domain/` from the data already loaded, which returns a text's key and its values, never a sentence; the texts go through the normal translations; the hall of origin travels with the connection |
| — | D195 | `ps-conversation` in `ui/`, placed once by the shell, which gives it the hall's presenter; each hall supplies its options as a typed list whose pure, tested functions in `domain/` return a text's key and its values, or nothing when there is no answer (then the option isn't shown). Dimming is one signal, on when the options or the whole conversation are open. Each presenter's conversation is part of its hall's state, in memory only (D193). The AI's chat adds messages to the same conversation |
| — | D196 | The presenters' answers reuse the functions that already exist in `domain/`: Falinks compares the team's analyses with and without the member; Metagross repeats the calculation in the Web Worker with each assumed value replaced, and a pure function decides whether the result crossed a line. Mew reads the facts the pipeline prepared (DAT-F29) |
| — | D197 | `ps-conversation` receives who is speaking (name, subtitle, image, options) and doesn't assume a hall's presenter, so Conkeldurr uses it at the ATRIUM; his answers read the list of halls with their phases and the current phase (D115) |
| — | D151, D152 | The previous team's ID kept beside the active team's in preferences, held by `ActiveTeamService` (cleared when that team is deleted; never the rival); tags on team records with a multi-entry index in schema version 1, renames in one transaction; library filters, search and sort as query parameters |
| — | D154 | The damage wrappers in `domain/` own the lookup: Champions mode first, generation 9 only for what is missing, and a list of filled entries returned with every result so the page can label it; no format-specific code paths. The `@pkmn/sim` wrapper follows the same rule if the spike (Q75) confirms it |
| — | D155, D156 | Backup import as a parse-validate-then-replace step in `core/`, one transaction, older formats migrated, sample files per version in the tests; the regulation file gains its end date, compared with today's date in the browser (never at build time); a scheduled GitHub Actions workflow for the weekly regulation check |
| — | D157, D158 | Phase 6 is the AI assistant and AENIGMA, Phase 7 the FORUM (last, optional); nothing in the structure changes: `halls/forum/` stays reserved, and the assistant still calls analyses, calculations and the action scoring without the user interface |
| — | D150 | Competitive filters as pure functions in `domain/`, used by LEGIO's picker; an analysis opens the picker with a filter value, never a computed suggestion |
| — | D167 | The Smogon tier filter is one more predicate beside D150's, with Smogon's tier order kept in `domain/`; nothing about it is stored with the team |
| — | D177 | The ability filter is one more predicate beside D150's; type and ability conditions are evaluated together for each ability of a Pokémon, and the ability that passes is returned with the result |
| — | D176 | «Sugerir equipo» as pure functions in `domain/` that return separate facts per candidate; the picker sorts by one of them; Falinks (Phase 6) calls the same functions without the user interface |
| — | D147–D149 | Real match mode and the rule-based rival leave Phase 4's code; the action scoring stays in `domain/` for testing mode; one rival like the active team (`isRival`, a fixed copy when the team had versions); formation pages read a hand-written list of sample games per formation |
| — | D162 | The World Champions file in `pipeline/manual/`, validated and written to a small `champions.json`; the entry reads it for the laurel, and the World Champion page is one more extra `ps-book-page` of the entry, like the competitive page; the List view's filter reads the same file; from Phase 3 the CIRCUS reads its World Championships winners from it |

## Sources

Checked on 2026-11-04.

- npm registry: `@angular/cli` 22.2.5, `@angular/core` 22.2.4 (Node `^22.22.3 || ^24.15.0 || >=26.0.0`), `@angular/ssr` 22.2.5, `@angular/localize` 22.2.4, `@angular/cdk` 22.2.6, `vitest` 5.1.0, `@playwright/test` 1.64.1, `pixi.js` 8.22.0 (MIT), `gsap` 3.15.1, `dexie` 4.4.7, `@fontsource/*` (OFL-1.1)
- [Angular repository](https://github.com/angular/angular) (commit `78b6c53`): guides `adev/src/content/guide/ssr.md`, `i18n/deploy.md`, `testing/`
- [Angular CLI repository](https://github.com/angular/angular-cli) (commit `12a7d2a`): `ng new` and application schematics (defaults: standalone, zoneless, Vitest, SCSS option, `--ssr`, `--ai-config`)
- [What's new in Angular v22 — Code with Ahsan](https://blog.codewithahsan.dev/whats-new-angular-v22/) and [Angular 22 key features — Angular.love](https://angular.love/angular-22-key-features-and-changes): zoneless and OnPush defaults, Signal Forms stable
- [Node.js 26.13.0 "Lithium" reaches LTS — LinuxCompatible](https://www.linuxcompatible.org/story/nodejs-26130-lithium-reaches-lts-support-through-april-2029/)
- npm registry: `three` 0.187.0 (MIT), `motion` 14.9.1 (MIT), `animejs` 4.5.0 (MIT), compared as alternatives
- [GSAP Standard "No Charge" license — ScanCode LicenseDB](https://scancode-licensedb.aboutcode.org/gsap-standard-no-charge-2025.html)
- Angular's best practices for AI tools: `packages/core/resources/best-practices.md` in the [Angular repository](https://github.com/angular/angular), and the `ai-config` schematic in the [Angular CLI repository](https://github.com/angular/angular-cli)
- [Custom instructions in VS Code — VS Code blog](https://code.visualstudio.com/blogs/2025/03/26/custom-instructions)
- Pokémon Showdown data (commit `62597d9`): entity counts and learnset size estimate
