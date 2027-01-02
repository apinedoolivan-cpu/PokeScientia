# CLAUDE.md — Pokescientia

Permanent instructions for Claude in this repository. Keep this file short; details live in `docs/`.

## Project

Pokescientia is a personal, non-commercial, bilingual (Spanish first, English second) Pokémon knowledge
platform styled as a classical academy of natural science. Competitive play, mainly official doubles (VGC),
is the main lens. Its distinguishing feature is the AI assistant, voiced by the halls' presenters: AI to learn and
prepare, never to play for the trainer (D158); the Roman academy is only a theme. It is also a learning project:
Angular i18n, GSAP/PixiJS animation, and later a Go backend.

## Current phase

**Phase 0 — Foundations.** Next milestone: **M0.1 Workspace and tooling** (`docs/06-roadmap-and-milestones.md`).
Documents 01–06 are approved and keep growing as ideas are explored. Code, installs and scaffolding are allowed
only within the scope of the current milestone. When a milestone is done, the owner ticks it and this line moves
to the next.

**Pace: open-ended exploration.** There is no deadline. The project is a hobby the owner enjoys thinking about,
and a way to learn the technologies and Claude itself. A session may only explore ideas or the tools, with no
coding at all. Don't push to start M0.1, and don't end sessions with reminders about it; the owner starts it
when they choose. Small throwaway experiments outside the repository are welcome when the owner asks for them.

## Source of truth

- `docs/01-vision-and-requirements.md` — requirements (R), approved decisions (D), assumptions (A), phases.
- `docs/00-decision-map.md` — every open question (Q), grouped by when it must be decided.
- `docs/02-functional-modules.md` — what each module does: feature IDs (`ARC-F03`…), rules, acceptance criteria.
- `docs/03-data-strategy.md` — data sources, licenses, images, regulation updates, calculator and storage choices.
- `docs/04-architecture.md` — repository and code structure, layer rules, pipeline, i18n, rendering, testing,
  CI, coding guidelines, Phase 0 setup.
- `docs/05-design-and-interaction.md` — identity, halls, colors and tokens, typography, presenters, the
  Pokédex book, layout, components, motion. Proposals DP-1 to DP-7 are decided at their roadmap review points.
- `docs/06-roadmap-and-milestones.md` — small milestones per phase, definition of done, recurring work. The
  checkboxes there are the task tracker (D65).
- `docs/progress.md` — session log.
- `frontend/CLAUDE.md` (from Phase 0): Angular's official best practices for code in `frontend/`. This root
  file and `docs/` win on any conflict (D55).
- If code, docs and this file disagree, stop and ask. Never resolve a conflict silently.

## Key decisions (summary — the docs are authoritative)

- Stack: Angular 22, TypeScript, npm, SCSS, standalone components, plain signal-based services for state.
  Prerendered pages. Angular default tooling (Vitest, ESLint, Prettier; Playwright for end-to-end).
- Layout (D9): monorepo. Angular in `frontend/`; Go API in `backend/` and OpenAPI contract in `api/` from Phase 5.
- i18n (D1, D17): `@angular/localize`, one build per language under `/es/` and `/en/`; Spanish is the source
  language. Path words are identical in both languages; resources use stable English IDs
  (`/es/pokedex/charizard`). Localized names are display-only. Default language (D114): saved choice, else the
  browser's first preferred language that is Spanish or English, else English. Theme (D62): browser setting until
  the user chooses.
- Data (D2, D18, D36–D44): built at build time into split static files, refreshed by hand. Showdown data
  (`@pkmn`) is master for mechanics; PokéAPI raw files for names, descriptions and encyclopedic data; one master
  per field. Public IDs are PokéAPI-style (`ninetales-alola`). Missing Spanish comes from an overrides file, else
  English, marked. Images are linked from PokéAPI's sprite repo, pinned to a commit; never stored, never from
  Showdown's sprite server. Users' avatars: PMDCollab's SpriteCollab portraits, linked the same way (D160).
- Current game (D35): Pokémon Champions; the current regulation is set in one regulation file. Teams choose
  Stat Points (default) or EVs/IVs (D38); damage always uses Champions mechanics via `@smogon/calc` (D42).
  Stat formulas are our own code, tested against `@smogon/calc`. One rulebook (D154): only two formats, Free and
  Current (no past regulations); both play by Champions rules, Free only widens what is allowed; what Champions
  lacks comes from generation 9 data, Champions winning, results labelled; no Tera, Dynamax or Z-Moves. Current
  regulation: M-D (to 2027-03-03). Noticing a new one (D156): a weekly CI check against `@pkmn/mods`, and the
  regulation's end date with a «data pending» notice once it has passed.
- Pokédex (D6, D10–D12): every Pokémon; a National Pokédex number defines a Pokémon and forms are grouped
  under it. Default view: fully evolved plus relevant middle evolutions. Entry sections are independent and
  extensible. Learnsets cover every game, marking current-game moves; teams choose a Free or Current
  regulation format (D32). Team rules only warn, never block (D27).
- Featured Pokémon (D116, D180): presenters, duties, game pieces, touches. No clear other culture, not based on modern
  technology (never Kanto's Voltorb), a connection through role, and a place for it. In data every Pokémon appears. Aegislash is the
  ARMAMENTARIUM's bookend (D117): Shield Forme, Blade Forme for a moment when the book is taken.
- Upcoming generation (D118, D119): a page shown only before a new generation releases (Gen 10 first), reached through
  Gothitelle's announcement at the ATRIUM; not a hall, no menu entry. Revealed Pokémon are Pokédex records with the status
  *revealed*; official reveals only. Rillaboom announces only competitive events. Name, phase and data source open (Q96).
- BIBLIOTHECA (D110): one bookcase of three shelves (*Historia Naturalis*, appendices, other books); every section is a
  book opened the same way (codex, chapters, thumb index, List view); no rooms or doors; labels are bookmarks.
  Your marks (D121): any page, optional note, the ribbon in the spine, a "My marks" List filter. Navigation bar
  (D122): previous/next in National order, a search box inside the book, the List filters. Two books open (D123,
  Phase 2): two Pokémon compared, one page each, facts only; "Compare in battle" opens ABACUS (Phase 3).
  The laurel (D162, Phase 1): a form that won the VGC World Championships (Masters, from 2011) carries a laurel on
  its entry and form tab, never the species; it opens the World Champion page (year, place, champion, team of six,
  source); a «Campeones del mundo» List filter; one hand-curated file, the CIRCUS's winner source from Phase 3.
  «Ver la final» opens the CIRCUS's finals playlist, or «Sin vídeo oficial» when there is none (D169).
  A battle-only form (Mega, Primal, Crowned Zacian) shares its win with the form it comes from (D163).
- Items (D99–D101): the ARMAMENTARIUM, a book of the BIBLIOTHECA (no menu entry, Mew presents it), shows every
  item from PokéAPI; battle items (those in Showdown's data) get the full page, with availability in the current game
  from the Champions mod. Opens on items available in the current game. LEGIO marks and warns about unavailable items.
- Builders (D115): Conkeldurr and his Timburrs work together at the door of the hall being built now; every closed
  door has Conkeldurr's line by distance (fixed texts); no Gurdurr. Update the current-phase value at each release.
- Wax tablet (D120, Phase 3): a CIRCUS team opened in LEGIO and left unsaved is kept as a draft (latest only, a week,
  wipeable) and shown as one line at the ATRIUM, framed by Arcanine; saved teams leave no reminder. Nothing else goes on it.
- LEGIO (D124–D126): a team's family tree (versions saved by hand, variants sharing a core, any two compared with the
  analysis differences); a formation chosen by the trainer with a checklist of plain premises, never recognized by code
  (Phase 3); the game plan: openings (four chosen by the trainer, described by code) and matchup notes; private.
  Competitive filters (D150): in the slot's Pokémon picker, also opened from the analyses: base Speed (base stat only),
  learns a move, ability (any of those chosen) and several resistances (all required, D177), type, provides a doubles
  role, Smogon tier («allowed in» a tier, D167: a search aid, never saved on the team or warned about); all apply at
  the same time, no either/or between filters; the trainer filters, the code never ranks or picks.
  «Sugerir equipo» (D176, STR-F38, Phase 3): from one to five members, partners for one empty slot at a time, with facts
  (open weaknesses covered or repeated, essentials provided, used with each member), one named sort, never a score or an
  automatic pick; from Phase 6 Falinks sets out two or three directions, partners accepted one by one (AIA-F13).
  One team at a time (D151): «Volver a» the previous team in the strip. Library (D152): personal tags with no behaviour
  («En construcción» ready-made), filters by tag, Pokémon, format and warnings, search, sort, warning count per team.
- ABACUS (D127–D129): the spread optimizer works on one Pokémon against benchmarks, each with its own opponent;
  smallest spread by exhaustive search, nature chosen unless fixed; shows what is met and what is missing, never drops
  one. Members keep their spread's reasons. "Copy result" gives the standard result line; no calculation links. Layout
  (D153): attacker left, defender right, the field in the middle (whole field on top, one-side effects as paired
  toggles); a short list always visible, «Más (n)» for the rest; the sides' Ruin abilities and auras set themselves;
  panels below the calculator. Match board (D130): active team against an opponent's six (quick fields, pasted text or
  a saved team), assumed values labelled, 6×6 board under one second, one field bar, optional match state. Matchup
  summary (D159, CMP-F27): speed order of both teams, quick knockouts, each side's tools, what the team can't answer;
  facts only, by code. One rival (D148): at most one team, loaded by default in the match board and the COLOSSEUM; a
  fixed copy, no versions or variants. A benchmark's cost (D168, CMP-F28): the optimizer again without it, both spreads
  side by side, and its opponent's facts against the member and the loaded team, by code; the metagame stays the
  ATHENAEUM's. From Phase 6 Metagross recommends which benchmarks seem worth their cost (AIA-F11), never decides.
- Theme switch (D113): Solrock (Día) or Lunatone (Noche) as pixel sprites for the current theme, through the image
  service with a plain sun and moon fallback. Solgaleo and Lunala preferred if a readable way is found (P5).
- Moving between halls (D193, from Phase 2): a **connection** (side menu, fixed list per hall in the modules document)
  comes alive when the one thing it needs is selected, and carries it; a **manual switch** (hall names on top) carries
  nothing. Every hall keeps what it had while the site is open, until something new replaces it: only what arrives is
  replaced, and the hall asks first if work would be lost. A clear button starts a hall afresh, never touching saved data.
- Presenters receive connections (D194, from Phase 2): on arrival, one or two sentences by code: who sent the trainer,
  with what, and the one thing worth noticing, from data on screen, within that hall's field. Silent after a manual
  switch; can be turned off. Said in the conversation box (D195). With the AI, presenters hand each other tasks and
  refer to each other (direction in Q82).
- Talking to a presenter (D195, SHL-F19, from Phase 2): clicking it opens a conversation box at the bottom of the hall,
  presenter large on the left with name and subtitle, covering nothing. Opens only by the trainer's click or a connection.
  At most four options that follow what is selected, answered by code with facts only. The hall dims only while the options
  or the whole conversation are open. Phase 6: the same box is the chat (last answer shown, an arrow opens the rest). Each
  presenter keeps its conversation until the hall is cleared. Texts are drafts.
- Subtitles (D197): decided, always with the article, in both languages (table in design §7), Gothitelle and Conkeldurr
  included. Noctowl is «El búho de Minerva»: the academy's goddess is Minerva, never Athena. Conkeldurr can be talked to
  in the same box from Phase 2, with two options; still not a presenter, and only for halls not built yet.
- Presenters' answers (D196): never what the screen already makes obvious. Five questions, one per discipline: Mew discovers
  (rarest fact, by how few share it; nothing competitive but the laurel), Noctowl understands (competitive role, VGC only),
  Falinks applies (what the team loses without the member), Metagross measures (names only the assumptions that change the
  result), Incineroar tests. Options per presenter in the modules document. Mew reading Pokédex entries: open (Q110).
- Settings (D112): a plain page at `/settings` from a gear in the header, private; Preferences (Phase 1), full backup
  (Phase 2), Account (Phase 5). Importing a backup replaces what the file holds, never merges, after a confirmation
  that counts it and offers to download the current data first (D155). Utility pages (Settings, About, not-found)
  stay plain: no inscription, presenter or lore.
- HERBARIUM (D111, Phase 1): the book of berries (route `/berries`, pages at `/items/:id`), chapters by battle use
  (draft), bookmarks for functions; opens on all berries. Berries are not in the ARMAMENTARIUM.
- PANTHEON (D108, D109, Phase 1): a book of the BIBLIOTHECA (route `/legendaries`, Mew presents it). Labels from
  Showdown's tags, one per Pokémon: Legendary (Sub-legendary or Restricted), Mythical (never a kind of Legendary),
  Ultra Beast, Paradox; each group's legality read from the regulation data.
- Book of curiosities (D173, Phase 6): facts about the games, anime and franchise, owner-written with sources; the
  same file holds the Grand Quiz's hand-written questions. Mew's lifeline: a letter, then a call via Delphox's fire.
- Competitive section (D83): every entry shows Smogon data only, VGC first (current usage, best usage ever in any
  VGC format, common sets; Phase 3), then Smogon Doubles and singles tiers (Phase 1), each with the best tier ever
  reached and its generation (D164). No hand-made Pokémon ranking, and no tier pools or formats of our own (P10).
  How a Pokémon is played (D165, Phase 6): Noctowl explains it on its ATHENAEUM usage page from the most common
  set, labelled as assembled; code gives the facts; no hand-written analyses. Opened from any entry (D193).
- Persistence (D3, D4): local-first in the browser; accounts and sync later via the Go backend.
- Architecture (D45–D54): `pipeline/` (own package; manual files in `pipeline/manual/`) writes committed JSON
  to `frontend/public/data/`. Every page prerendered (`outputMode: static`), Spanish source under `/es/`, English
  under `/en/`, XLIFF translations, root redirect page. Zoneless + OnPush: everything on screen is a signal.
  `domain/` never imports Angular; pages use only our `ui/` components on Angular CDK. Follow the layer rules and
  coding guidelines in `docs/04-architecture.md`. Node 26 LTS.
- Animation (D56): 2D stack. GSAP for interface motion and timelines; PixiJS for the COLOSSEUM's stage. Three.js is
  only a Phase 4 exploration option (Q63).
- COLOSSEUM (D73–D75): turn-by-turn battle testing in doubles. Turns are resolved by Showdown's engine (`@pkmn/sim`);
  never write battle rules ourselves. Analysis, not recreating the game. Joined to LEGIO (D137): "Test in the
  Colosseum", version or variant choice, restart with the current team, replay the same turns with another variant.
  "Play this match" from ABACUS's board (D138). Battle summary: result and key moments by fixed rules (D139);
  keys of the battle (D170): the opposing Pokémon that decided it, facts only, each opening its ATHENAEUM usage page,
  each savable to the team's matchup notes (D172); from Phase 6 Falinks proposes fixes from the notes, or a variant.
  Practice, not matches (D147): testing mode is the hall; you choose both sides' four; real match mode is Phase 6.
- AI assistant (D76, D77, D158, Phase 6, right after accounts): the project's distinguishing feature, a coach that
  never plays for the trainer or makes them win; its main use is the turn advisor. Code calculates, the AI explains and never
  invents numbers; a predictable tutor, not a perfect opponent. The rival and the advisor share one action scoring.
  Its voice is each hall's presenter, peers that can hand questions to each other (D82; details Q82).
- Presenters (D84): Arcanine (ATRIUM), Mew (BIBLIOTHECA), Falinks (LEGIO), Metagross (ABACUS), Noctowl (ATHENAEUM,
  shiny, D166: the only shiny presenter or featured Pokémon),
  Incineroar (COLOSSEUM), Delphox (AENIGMA), Braviary (FORUM, D89: the *aquila* of SPQR, a guardian with moderation as
  its role), Rillaboom (CIRCUS, D105: the herald). Presenters need not be Roman; each fits through lore, personality
  and role. Each has a vivid personality of its own matching its hall, and is shown alive, never as a statue (D91,
  design §7). They carry the assistant: its voice and its jobs (D158). With the FORUM (Phase 7) Braviary is the AI
  face of reporting and moderation; a moderator confirms penalties (D90). A presenter has a responsibility only when
  it acts, owns a process and would be missed (D94): Falinks inspects and fixes teams, Noctowl writes the metagame
  report and the matchup briefing for the rival (D159, AIA-F09, in the ATHENAEUM, from the match board), Incineroar
  coaches the battle, Delphox hosts the games, Rillaboom announces the big events (from Phase 3, by code); Arcanine,
  Mew and Metagross only answer, each in its own way.
- ATHENAEUM (D106, D107): menu Estrategia / Strategy, route `/strategy`; it teaches as well as showing the metagame.
  Fundamentals pages are written once (mechanics only) with a live part from usage data; roles on usage pages; a
  glossary with `ps-term` tooltips from Phase 1 (M1.10), the rest in Phase 3 (M3.5). No separate learning hall.
  Learning path (D131): beginner pages, then fundamentals, then formations; skippable, read marks only. Formation
  pages (D132) share LEGIO's definitions, live part by premise. Past regulations in the usage selector (D133).
- CIRCUS (D102–D105, Phase 3, after the ATHENAEUM): one page to watch official VGC competition, VGC and Masters
  only, Internationals and Worlds; YouTube player (embedded in privacy-enhanced mode, loaded on click; never
  downloaded or re-hosted, nothing over the player), event panel, past replays, both players' open team lists
  beside each replay opening in LEGIO, the season's top players by Championship Points. Hand-curated file in
  `pipeline/manual/`, a source for every fact; an event is covered only if every replay's teams are public. No
  hosting, standings, brackets, player pages or live game data. Finals playlist (D169): every Worlds Masters final from
  2011 with an official video, each covered on its own; sources for older teams open (Q107). No spreads in the
  CIRCUS (D171): a team opened in LEGIO gets assumed spreads, labelled; teams reach ABACUS only through LEGIO.
  No winner shown: "Champion" only on a watched final's team (D134); replays by round and players; watched marks,
  undoable (D135); season calendar from the official calendar only, each date with when it was checked (D136).
- FORUM (D85–D87, D157, Phase 7, the last phase): optional, it may stay a design; nothing else depends on it.
  Reddit-style topics,
  nested replies and votes; a post can attach a team, Pokémon, calculation or battle from another hall.
  Moderation in layers: limits by design (no
  private messages or image uploads at launch), entrance limits, trust levels, filters that only hold posts for
  review, reports, public rules with logged actions. Every user looks the same: trust levels are internal, never
  shown (D97). Roman civic framing (D96): rules as the LEX FORI in twelve tablets (real-world politics off-topic),
  appeals as *provocatio*, the public ACTA log. Personal mute only is the leaning (Q102). Replies sorted by votes,
  no accepted answer (D140); polls with anonymous totals (D141); event threads with a results warning, CIRCUS
  replays as attachments, every team in a post importable or copyable as Showdown text (D142).
- AENIGMA (D143–D145, Phase 6, after the assistant): a games room for fun, hosted by Delphox; Daily (one puzzle of each game a day, from the
  date, no server) and Unlimited. Games: the oracle's riddles, Pokémon Deduction, PokéConexión (D184, replaced Wordle), Who's That Pokémon?,
  Grand Quiz, the detective and the wall (D189, in place of the type laboratory: type chart only). Every daily is also in Unlimited (D178). Added by
  D179: Higher or Lower (base stats allowed), the mosaic (3×3, linked neighbours), Pokédex Memory; the riddles read a real
  Pokédex entry with the names hidden. Details game by game: Q109. For every game (D190):
  Delphox explains the rules and gives one hint, never the answer, none in hard mode, no AI needed; dailies are always normal
  mode and one puzzle, changing at 00:00 Madrid time; colour is never used. Once a game ends, every Pokémon on
  the screen opens its BIBLIOTHECA entry (D192); no links with LEGIO, ABACUS or the COLOSSEUM. Data is material, never competitive; original
  games on known formats; scores and streaks local only.
  World Championship history may be asked (D174). From Phase 7, games and reading cards shared in the FORUM, in posts
  and a daily thread, never a ranking; no profile page (D112).
  Delphox's reading (D161) is built first: about eight questions in her voice, scored by code over every Pokémon
  (nature by stat shape, type, shape), one Pokémon as the result (D180), repeatable, never imposed, answers never stored. Then Voltorb
  Flip (D146): the HGSS minigame recreated in its rules only, Unlimited, reset on leaving, coins only a score, Delphox
  explains but never solves (its hint may name a line, never a tile), Hisuian Voltorb on a wooden board; mouse first (D180): left flips,
  right marks Voltorb, number marks 2 and 3, marks never block. The Roman theme is never forced on a game. Deduction (D181): types,
  generation (habitat only in Gen 1–3 games), stage, height, weight; normal, or hard with an opening Pokémon
  plus five guesses. Who's That Pokémon? (D182): easy, whole silhouette, no limit; hard, a growing window on its edge,
  six guesses; painted from the linked artwork. Regional forms are answers in both. Games are open: no anti-cheating, no
  real scores. Higher or Lower (D183): All stats (hard: values hidden, different stats compared) or Only Speed; opened
  from the ATHENAEUM's speed control page, Only Speed with the current regulation's Pokémon, in that version only. PokéConexión (D184): 16 Pokémon,
  four hidden groups, one per tier set by the kind of group, one solution, two traps, no other
  group of four hidden (D191, boards prepared by the pipeline); hard mode, four mistakes. The mosaic (D185): joints name
  their link (type or generation, no colour); same board for both modes, lines in normal, six validations in hard. The Grand Quiz
  (D186): one mode, 15 questions in three blocks; quitting keeps the number, a miss drops to 0, 5 or 10; lifelines Mew, 50/50,
  «Llama Embrujada» (changes the question); competitive facts only if they don't expire. Riddles (D187):
  normal, a list of eight chosen by code, no limit; hard, typed, six guesses; no regional forms. Pokédex Memory
  (D188): one box of thirty per game, a landmark per evolution family, fill the gaps (D191); hard, empty and in order, first mistake ends it. Every game that
  asks for a Pokémon uses one search list (starts with; contains from three letters; no numbers), never spelling. The detective (D189):
  clues that fit one typing, a wrong answer only says so; hard, a streak. The wall (D189): a streak, defending and attacking
  mixed; from the ATHENAEUM, only the current regulation's Pokémon. Then, in order (D189): Deduction, Who's That
  Pokémon?, Higher or Lower, PokéConexión, the mosaic, the Grand Quiz, the riddles, Pokédex Memory, the detective, the wall.
- Your Pokémon (D160, Phase 1): the avatar is a Pokémon Mystery Dungeon portrait, never an upload; any Pokémon, form,
  shiny and expression, chosen freely in Settings, never earned (D97); shown in the account menu (Phase 5), beside
  the user's messages to presenters (Phase 6) and posts (Phase 7). Presenters as PMD portraits in chat: open (Q103).
- UI (D19, D20): light and dark themes on design tokens; WCAG 2.2 AA; always honor `prefers-reduced-motion`.
- Identity (D58–D64): a Roman academy. Menu labels are plain words (Inicio, Pokédex, Equipos, Calculadora,
  Estrategia, Torneos, Coliseo, Foro, Quiz); halls carry Latin inscriptions (ATRIUM, BIBLIOTHECA, LEGIO, ABACUS,
  ATHENAEUM, CIRCUS, COLOSSEUM, FORUM, AENIGMA). The Pokédex is the *Historia Naturalis* book with a List view.
  Themes Día/Noche follow the device by default. Travertino palette (D88, formerly Foro) is provisional; never
  hardcode colors, use tokens.
- Security (D98): low-cost measures only, built in as each phase arrives; the project's last priority. Imported
  text (Showdown, PokéPaste, backups) is never rendered as HTML and is validated; `npm audit` in CI; account checklist
  in Q91 (Phase 5).
- Budget (R7): free tools, data, assets and hosting only; open source preferred; free proprietary tools only
  when approved as a decision (GSAP, D56).

## Working rules

1. Never make a major product or architecture decision silently. Propose it, explain trade-offs, wait for approval.
2. Label statements as confirmed, decision, assumption, open question or recommendation when it matters.
3. Challenge scope creep; prefer the simplest design that meets the current phase.
4. Keep docs and this file consistent with approved decisions. When a decision is made or changed, update the
   vision doc, the decision map and the decision log together.
5. Pokémon artwork is never redrawn or imitated; use only credited sources the owner has chosen.
6. No monetization, official logos, or branding presented as our own.

## Git (D21)

- The owner makes every commit, straight to `main`. Claude never commits, pushes, or rewrites history;
  it prepares changes and the owner reviews and commits them.
- How changes are delivered: when Claude cannot write to the owner's copy (a chat session with read-only
  access), it sends **every changed file in full**, ready to replace in place, with its path. Never a patch or diff file.
  Before preparing any file, Claude fetches the latest `main` and builds from it, so no newer commit is overwritten;
  after the owner pushes, it checks the commit against what it sent. The commit message is written in the chat,
  never as a file.
- Commit the lockfile (`package-lock.json`). Never commit secrets or `.env` files.
- Git practices (D57, `docs/04-architecture.md` section 12): one logical change per commit, never force-push
  `main`, keep CI green, tag each phase. Experiment branches are optional.

## Language (D22)

- Code, comments, commit messages and `docs/`: English. Only the README is bilingual.
- Commit messages (D53, D92): **read `docs/04-architecture.md` §12 before writing one**; it is the only full
  set of rules. In short: Conventional Commits, `type(scope): summary`, IDs first (`feat(arc): ARC-F04 add form
  selector`, `docs: D90, D91 …`); a specific summary (never a vague "update/improve"); when several areas or any
  decision change, a bulleted body organized by what changed, not by file: one bullet per decision or change led
  by its ID, then the versions touched. Check where each ID lives (§12 table). Claude prepares messages; the
  owner commits. From M0.1, use the `/commit-message` skill, which loads §12 every time (D93).
- User-facing UI text: Spanish first, with English translations.

## Session routine

- Start: read this file, `docs/progress.md` (if present), the current milestone in
  `docs/06-roadmap-and-milestones.md`, `docs/00-decision-map.md`, and the docs that milestone references.
- Work on one milestone at a time; restate its scope and propose steps before building. New ideas go to the
  decision map, not into the current milestone.
- End: check the definition of done (roadmap section 2) and draft a short entry for `docs/progress.md`:
  what was done, what is next, open issues. The owner ticks the milestone box and commits.
