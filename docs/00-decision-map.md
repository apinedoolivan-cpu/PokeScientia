# Pokescientia — Decision Map

Last updated: 2027-01-02

Every product and technical decision, grouped by when it must be made. This file is the only place open questions are tracked. When a question is decided, its approved text goes into [`01-vision-and-requirements.md`](01-vision-and-requirements.md) (or the relevant doc) as a `D` entry, and its row here changes to **Decided**.

**Kind:** Product = only the owner decides · Technical = Claude proposes, owner approves · Research = facts must be checked first.

## Summary

| Stage | Decided | Open |
| --- | --- | --- |
| A. Discovery and module spec | 32 | 0 |
| B. Architecture (before `ng new`) | 19 | 0 |
| C. Data strategy | 8 | 0 |
| D. Design spec | 8 | 3 |
| E. Later phases | 10 | 26 |
| F. Working process | 5 | 0 |

Parked ideas (section G) are not counted: they are out of scope until the owner reopens them.

## A. Discovery and module spec

| ID | Decision | Kind | Status |
| --- | --- | --- | --- |
| V1 | Approve the vision document | Product | Decided (v1, 2026-11-02) |
| Q10 | Pokédex entry content in the MVP | Product | Decided → D10 |
| Q11 | Alternate forms: grouped or separate | Product | Decided → D11 |
| Q12 | Default "competitive view" filter | Product | Decided → D12 |
| Q13 | Team analyses in the MVP | Product | Decided → D13 |
| Q14 | Presenter behavior | Product | Decided → D14 |
| Q4 | Quiz section scope and phase | Product | Decided → D15 |
| Q9 | Repository layout | Technical | Decided → D9 |
| Q40 | Phase order of competitive data and the battle stage | Product | Decided → D23 |
| Q41 | Home page | Product | Decided → D24 |
| Q42 | Global search and list filters | Product | Decided → D25 |
| Q43 | Detail pages for moves, abilities and items | Product | Decided → D26 |
| Q44 | Team rule validation | Product | Decided → D27 |
| Q45 | "Add to team" from the Pokédex | Product | Decided → D28 |
| Q46 | Battle stage layout and first version | Product | Decided → D29 |
| Q47 | Bilingual search | Product | Decided → D30 |
| Q48 | Which items the Pokédex shows | Product | Decided → D31, revised by D100 (every item, battle items in full) |
| Q49 | Learnset scope and team formats | Product | Decided → D32 |
| Q50 | Competitive middle evolutions list | Product | Decided → D33 |
| Q51 | Team saving | Product | Decided → D34 |
| Q70 | Teams across halls and calculations with one's own team | Product | Decided → D68, D69 |
| Q71 | PokéPaste links | Product | Decided → D95 (parked as P2 by D70, reopened 2026-11-19) |
| Q72 | Ranking type combinations | Product | Decided → D71 |
| Q73 | Team coverage: team or member view | Product | Decided → D72 |
| Q5 | Battle stage: real or scripted damage | Product | Decided → D73, LAB-F04 (always real) |
| Q76 | What the COLOSSEUM is for, and how turns are resolved | Product | Decided → D73, D74, D75 |
| Q77 | What the AI assistant is mainly for, and how it relates to the rival | Product | Decided → D76, D77 |
| Q78 | Accessibility for color blindness, deafness and blindness | Product | Decided → D78 (low-cost measures only; costlier ones parked as P3) |
| Q79 | Using official Pokémon images without permission | Product | Decided → D79 (fan-content stance with safeguards, X-15) |
| Q80 | Music | Product | Decided → D80 (free-licensed tracks only, SHL-F09) |
| Q81 | Ranking Pokémon | Product | Decided → D81 (Smogon's official tiers, plus the VGC usage rank; no hand-made list), revised by D83 |
| Q83 | Rankings that fit the VGC focus and the full Pokédex | Product | Decided → D83 (competitive section: VGC usage now and best ever, then Doubles, then singles) |

## B. Architecture (before `ng new`)

| ID | Decision | Kind | Status |
| --- | --- | --- | --- |
| Q15 | Angular version | Technical | Decided → D16 (Angular 22) |
| Q16 | Package manager | Technical | Decided → D16 (npm) |
| Q17 | Rendering strategy | Technical | Decided → D16 (prerendering) |
| Q18 | Stylesheet format | Technical | Decided → D16 (SCSS) |
| Q19 | State management | Technical | Decided → D16 (plain signal services) |
| Q20 | URL design | Technical | Decided → D17 |
| Q21 | Testing, lint and format tooling | Technical | Decided → D16 (Angular defaults) |
| Q52 | Location of the data pipeline | Technical | Decided → D45 |
| Q53 | Generated data committed or generated in CI | Technical | Decided → D46 |
| Q54 | Which pages are prerendered | Technical | Decided → D47 |
| Q55 | Location of domain logic | Technical | Decided → D48 |
| Q56 | Translation file format | Technical | Decided → D50 |
| Q57 | Root address and language redirect | Technical | Decided → D51 |
| Q58 | Change detection | Technical | Decided → D52 |
| Q59 | Commit message convention | Technical | Decided → D53 (revised by D92: rules in architecture §12) |
| Q60 | Node version | Technical | Decided → D54 |
| Q61 | GSAP's proprietary license versus R7 ("open-source material only") | Product | Decided → D56 (keep GSAP; R7 reworded) |
| Q62 | Angular's AI configuration files (`--ai-config`) | Technical | Decided → D55 |
| Q2 | UI approach: Material + CDK, custom, or Tailwind | Technical + design | Decided → D49 (CDK plus our own components) |

## C. Data strategy (Phase 0)

| ID | Decision | Kind | Status |
| --- | --- | --- | --- |
| Q1 | Specific data sources, which is master for what, and their licenses | Research | Decided → D36 (sources), D37 (IDs), D44 (Spanish overrides) |
| Q22 | Current official VGC game, its mechanics, and how regulation updates are applied | Research | Decided → D35 (Pokémon Champions), D38 (stat systems), D39 (learnsets) |
| Q23 | Image sources and whether linking to them is reliable and allowed | Research | Decided → D40 |
| Q24 | Data refresh process | Technical | Decided → D18 (by hand) |
| Q25 | Static file layout | Technical | Decided → D18 (split files) |
| Q26 | Browser storage | Technical | Decided → D43 |
| Q32 | Usage statistics source and its license (common sets, D13) | Research | Decided → D41 |
| Q33 | Damage calculator library | Research | Decided → D42 |

## D. Design spec (before the Phase 0 shell)

| ID | Decision | Kind | Status |
| --- | --- | --- | --- |
| Q3 | Presenter cast per section | Product | Decided → D84 (Arcanine, Mew, Falinks, Metagross, Noctowl, Incineroar, Delphox; each with a personality that matches its hall). Still open to swaps before each hall is built. FORUM: Braviary (D89, closes Q85). |
| Q27 | Hall names and navigation structure | Product | Decided → D59, D60 |
| Q28 | Typography and color palette | Design | **Open.** Palette: Travertino provisional (D63; named Foro until D88), final choice after the first real pages. Typography: proposed as DP-2. |
| Q29 | Source of the academy artwork | Design + research | **Open.** Free-licensed only (R18). |
| Q30 | Themes | Product | Decided → D19 (light and dark) |
| Q31 | Accessibility target | Technical | Decided → D20 (WCAG 2.2 AA, reduced motion) |
| Q64 | Visual direction | Product | Decided → D58 (Roman academy) |
| Q65 | Pokédex presentation | Product | Decided → D61 (*Historia Naturalis* book) |
| Q66 | Day and night theme behavior | Product | Decided → D62 |
| Q67 | Battle hall | Product | Decided → D64 (COLOSSEUM) |
| Q68 | Design proposals DP-1 to DP-7 (navigation, typography, presenter frame, artwork treatment, page turn, layout, motion) | Design | **Open.** Reviewed at fixed points in Phase 0 and Phase 1 (D67, [`06-roadmap-and-milestones.md`](06-roadmap-and-milestones.md)). |

## E. Later phases

| ID | Decision | When |
| --- | --- | --- |
| Q63 | Three.js 3D experiments (3D academy entrance, 2.5D COLOSSEUM effects), original content only | Phase 4 |
| Q75 | **Battle engine check** (D74): confirm that `@pkmn/sim` supports Champions and its doubles rules, and that a Free team with Pokémon, moves or items outside Champions can battle under Champions rules, filled from generation 9 as in the calculator (D154), that outcomes can be forced (rolls, critical hits, accuracy, secondary effects, speed ties), that battle states can be saved and restored for branching, and **how fast it simulates**: turns per second in the browser and the time to copy a battle state, which decide how many playouts the win estimates can afford (AIA-F03, Phase 6). Done as a spike, like M0.3; the fallback for anything unsupported is decided then. **Spike done on 2026-12-10, outside the repository (`@pkmn/sim` 0.11.2, `@pkmn/mods` 0.11.2, `@smogon/calc` 0.12.0); nothing decided.** Confirmed: Champions comes from `@pkmn/mods/champions` (rules and data: Stat Points, damage, 66 changed moves, statuses, 20 abilities, Megas), loaded at runtime, not from `@pkmn/sim` itself; Charizard's Flamethrower on Blastoise gave the same stats and the same 16 rolls in the engine and in `@smogon/calc`; a Free team (Kyogre with Choice Specs, Arctozolt's Glacial Lance, Mega Mewtwo X) battles under Champions rules, the mod filling what Champions lacks from generation 9 by itself; the engine never validates teams, so Free and Current can share one battle format; damage roll, critical hit, hit or miss, secondary effects and speed ties were forced through runtime hooks, without changing the engine; states save (about 27 KB) and restore (about 0.3 ms) into independent, deterministic branches; about 2 ms a turn in a Web Worker in Chrome. Found: `Battle.fromJSON` looks the format up in the default Dex, so Champions formats must be registered there too; the hooks are lost on restore and must be reattached; one random stream drives the battle, so changing an action changes later luck in that branch (branches are compared with forced outcomes); identifier minification breaks the engine, and Angular's production build minifies identifiers (`ng serve` works). **Still open**, for a small prototype at Phase 4's start: the other random sources (multi-hit counts, full paralysis, sleep and freeze turns, confusion, Quick Claw, random targets); saving in the middle of a turn (a replacement after a faint, U-turn, Eject Button); the calculator and the engine agreeing beyond one case; a real `ng build` with the engine in a worker; the bundle size (about 1.07 MB gzipped, mostly learnsets) and speed on phones. | Phase 4 start |
| Q6 | Login method | Phase 5 |
| Q34 | Go web framework and database | Phase 5 |
| Q7 | Hosting for frontend and backend, on free tiers | First deployment |
| Q35 | Address: free subdomain (a paid domain breaks R7) | First deployment |
| Q84 | **Build or adopt the FORUM** (D85). Our own forum on the Go API and Angular fits the academy and the backend learning goal (R12), but trust levels, filters and moderation tools must be built. Discourse (open source) includes all of them, but needs its own server (R7: free hosting) and would look and behave like a separate site. | Phase 7 start |
| Q85 | FORUM presenter, cast with D84's two rules. Reviewed on 2026-11-17: Chatot, Mr. Mime, Smeargle, Grafaiai, Primarina, Unfezant, Conkeldurr, the eagles and other birds of prey, and the legendary birds (Tornadus in Therian Forme, Zapdos, Moltres). | Decided → D89 (Braviary, the *aquila* of SPQR) |
| Q86 | **Legal requirements for user content** (research): EU data protection (GDPR) and the duties of a hosting service under the Digital Services Act (reporting illegal content, giving reasons for removals); the minimum age to sign up in Spain; terms of use and privacy policy; what happens to posts when an account is deleted (ACC-F04); whether the public ACTA names the user (D96). | Phase 7 specification |
| Q87 | **Free tools for the CAPTCHA and the automatic filters** (R7), and how filtered posts reach the review queue (D87). | Phase 7 specification |
| Q88 | **Braviary acting alone on clear cases** (D90, option B of the review). Once its moderation runs, measure how often moderators agree with its proposals; if it proves reliable, let it remove obvious spam and flagrant abuse and apply the penalty by itself, with every decision open to appeal to a person. Revises D87 for those cases only. Prompt injection (a post written to make Braviary approve it or punish someone else) is part of that measurement (Q91). | After Braviary's moderation has run (Phase 7) |
| Q89 | **Daily riddle** (D94). Decided → **D143**: the daily riddle is one of AENIGMA's daily puzzles. | Decided |
| Q90 | **Hint mode in every hall** (D94). A "give me a hint, not the answer" option, where each presenter gives a nudge in its own voice (for example Incineroar in the COLOSSEUM), useful for learning. Never Delphox outside AENIGMA (D82). | Phase 6 specification (assistant) |
| Q91 | **Account security checklist** (D98), part of the accounts specification. Proposed, not decided: prefer a sign-in that stores no passwords (Google or GitHub sign-in, or email links; tied to Q6), otherwise hash with Argon2id or bcrypt; store only email, display name, teams and the avatar choice (D160); sessions in HttpOnly, Secure, SameSite cookies, never tokens in localStorage; the server checks that every team or post belongs to the signed-in user, with a test per endpoint; parameterised SQL only (tied to Q34); secrets in the host's environment variables (`.env` is never committed); rate limits on sign-in; account deletion really deletes (ACC-F04). **From Phase 7 (the FORUM):** posts rendered from a small Markdown subset and sanitised on the server. **From Phase 6 (the assistant):** a user's own AI key (Q8) stays in their browser and never reaches our server; post text is treated as data, never as instructions (prompt injection, Q88). | Phase 5 specification |
| Q92 | **Item usage** (D99, D100). Proposed, not decided: on each battle item's page, the Pokémon that hold it most and how often; in the ATHENAEUM, a ranking of the most used items in the regulation, each with its top holders; in LEGIO, the team's six items at a glance. All from the Smogon statistics already planned (D41). | Phase 3 specification |
| Q93 | **When each item entered Champions** (research, D101). Showdown's data says whether an item is available now, not since when. Options: compare Showdown's per-regulation Champions data (a mod for the previous regulation exists), or a small hand-written file with the items each regulation added. Also check, at each data refresh, Showdown's list of available items against the official regulation list. | M2.5 (regulation data) |
| Q94 | **A hall for official VGC competition**, proposed by the owner on 2026-11-22 and explored until 2026-11-24: first a hall of four rooms (PULVINAR, SPINA, AURIGAE, FASTI), then one simple page for watching. Names considered: LUDI, CIRCUS, FASTI. Presenters reviewed: Rapidash and the other horses, Meowscarada and other showmen, Victini, Charizard, Greninja and meta Pokémon. Live game data (picks, HP) looked at and set aside: none is published, and reading it from video needs the video downloaded. | Decided → D102–D105 (the CIRCUS, Phase 3; Rillaboom) |
| Q95 | **Other tournaments** (research, D104). Regionals, Special Events, big online events, and official events before the 2023 season, enter the CIRCUS only if their data is complete and every replay's teams are public. Check, when wanted, which ones meet that rule and where their team lists are published. | Open, no deadline |
| Q96 | **The upcoming-generation page** (D118, D119). Open: its **name** (AUGURIUM, after the augurs, and ACTA DIURNA, the Roman gazette, were suggested; neither is chosen); its **phase** (Gen 10 is due in 2027, late in the year by leaks, not confirmed; if development isn't there by then, the page can open with Gen 11); **where revealed data comes from**, since Showdown and PokéAPI add a generation only around its release (likely a hand-written file in `pipeline/manual/` with a source for every fact, as for the CIRCUS, D104); what the page shows **between generations** (a plain "no new generation announced" or an archive of past reveals); Gothitelle's **personality** (draft in design §7; her subtitle is decided, D197), her options in the conversation box and whether it is the page's assistant voice in Phase 6 (D82). | Before the page's phase |
| Q97 | **Weighing benchmarks with the assistant** (D127). The optimizer meets the benchmarks it is given; whether a benchmark is worth its cost (bulk or Speed bought at the price of damage) is a judgment. Proposed, not decided: in Phase 6, the assistant compares a few benchmark sets for a member, using the optimizer's exact results, and explains the trade-off in Metagross's voice. | Decided → D168 (the cost by code in ABACUS, Phase 3; Metagross's reading in Phase 6, the metagame view in the ATHENAEUM) |
| Q98 | **Tournament teams on formation pages** (D132). Decided → **D149**: two or three fixed sample games per formation instead of labelling every tournament team. | Decided |
| Q99 | **Standing luck rules in the COLOSSEUM** (D147). Battle-wide rules set once in the setup (never critical hits, secondary effects always or never, every move hits, a fixed damage roll), each overridable per turn by LAB-F10. Proposed, to be shaped in the COLOSSEUM's specification. | Phase 4 specification |
| Q100 | **A filter for offensive gaps** (D150). The offensive coverage analysis (STR-F09) shows types nothing in the team hits super-effectively; a filter "learns a damaging move of type X" (a move type instead of a named move, an extension of STR-F34's move filter) would let that analysis open the picker too, as the other analyses do. The owner wants to see the analyses working first. If it is adopted, offensive gaps could also become one more fact in «Sugerir equipo» (STR-F38, D176). | After LEGIO's analyses are built (Phase 2) |
| Q101 | **The social part's future** (D85–D87). Reviewing an outside report, the owner realised that a social space makes the project responsible for other people in a way no other hall does: every other hall works on the user's own data in their own browser. Options were keeping the FORUM as specified, shrinking it or dropping it. Decided → **D157**: the FORUM stays as specified but becomes the last phase (Phase 7) and optional, after the AI assistant and AENIGMA (Phase 6); accounts stay Phase 5. Personal mute continues as Q102. | Decided |
| Q102 | **Personal mute in the FORUM** (D87, from Q101). **Leaning, not decided:** a **personal mute** (hide a user's posts and replies for yourself only; the only data is the list of IDs you chose, stored with your account); no **blocking** (complex in public threads, little to protect without private messages, D87); no **softban or shadowban** (deceptive by design, and restricting visibility is the kind of decision users are expected to be told about under the Digital Services Act, Q86; the honest ladder of D87 and the ACTA stay). | Phase 7 specification |
| Q103 | **Presenters as PMD portraits in conversations** (D160). The owner likes the idea of the assistant as a chat in Pokémon Mystery Dungeon's dialogue style: each presenter's message with that presenter's PMD portrait and an expression that fits what it says, the user's messages with their own avatar; to be judged on a real execution before deciding. Open: whether the PMD portrait is used only in conversations (the hall header keeping the official artwork under the arch, DP-3, DP-4) or everywhere a presenter appears; how the expression is chosen (by code from the kind of reply, from a fixed list, never invented by the model, D76); how it sits with the conversation box, which shows the official artwork large on the left (D195), and Q82's switch that turns the personas off. | Phase 6 specification |
| Q104 | **The laurel and forms given by an item or taken in battle** (D162). Decided → **D163**: permanent forms win alone; a battle-only form (Mega Evolution, Primal Reversion, Zacian's Crowned forme) shares its win with the form it comes from, so both carry the laurel. | Decided |
| Q105 | **How a Pokémon is played** (proposed by the owner on 2026-12-15). In the BIBLIOTHECA a trainer wonders how a Pokémon is played (Azumarill: Belly Drum, Sitrus Berry, Aqua Jet). Common sets (CMP-F02) show the pieces but not how they fit, and Smogon's usage statistics count each field on its own. Considered: Smogon's written analyses (copyrighted, D41); grouping complete sets from CIRCUS team lists (few events, no spreads); a hand-written file of combos detected in the common sets (too many strategies to keep). | Decided → D165 (Noctowl explains it from the most common set, Phase 6) |
| Q106 | **From the BIBLIOTHECA to the ATHENAEUM** (D165). The entry shows the common sets in place (ARC-F12), but no link from the entry to the Pokémon's usage page was specified, and that page is where a trainer learns how it is played. | Decided → D193 (a connection in the side menu, alive on every entry; a Pokémon with no usage opens the page, which says so) |
| Q107 | **Reliable sources for finalists' teams** (D169, D162). Finals before the 2023 season have no open team lists, so the winner's and the runner-up's teams must come from sources that show them: Pokémon's official World Championships pages, which list both finalists' teams in recent years, then tournament reports. Checked on 2026-12-17: a community list (Abyssal Ruins) had the 2022 finalists' teams swapped and counted the 2009 and 2010 Senior Division champions as World Champions. Open: which sources count for each period, how a team is checked before it enters the file (two sources, as section 13 of the data strategy asks?), and how to record a team a source shows only in part. | Before M1.14b (the laurel's data) |
| Q108 | **How much further LEGIO's filters go** (D177). Two extensions the owner left for later. **Movesets:** the most common sets (CMP-F02) come first; then judge whether searching by movesets adds value, whether by a Pokémon's commonly used moves instead of every move it can learn, or by full four-move sets, which the usage statistics don't give (they count each move on its own, Q105). **Other base stats** (Attack, bulk…): easy to read (DAT-F01), but in a vacuum only Speed says something by itself; look at them again if a clear use appears. **Costs estimated on 2026-12-21:** the other base stats and their total, about 2–3 h and no new data, but six more controls in the panel (if added, folded under «Más» / "More"); commonly used moves, about 2–4 h once usage data exists; full four-move sets have no source yet beyond the CIRCUS's few team lists. Searching by any moves a Pokémon can learn is already in (D150). | After usage data and common sets are built (Phase 3) |
| Q109 | **AENIGMA's games, detailed one by one** (D179). D143–D179 say what each game is; the owner will detail them one at a time. Detailed so far: **Delphox's reading** and **Voltorb Flip** (D180), **Deduction** (D181, regional forms D182), **Who's That Pokémon?** (D182), **Higher or Lower** (D183), **PokéConexión** (D184, in place of Wordle), **the mosaic** (D185), **the Grand Quiz** (D186), **the riddles** (D187), **Pokédex Memory** (D188), **the detective** and **the wall** (D189, in place of the type laboratory). **The final review is done** (D190: rules, hints, dailies, regional forms, colour, the new day), and the open details an outside analysis found are settled (D191). Left for when they are built: **Grand Quiz:** where exactly a competitive fact stops being allowed, seen when the questions are written. **Steps and landmarks** (D191): tuned when played. | One game at a time; at the latest, each game's milestone (Phase 6) |
| Q110 | **Mew reading from the Pokédex** (D196, D179). For a Pokémon with nothing rare, a line of its official Pokédex entry would be livelier than a fact about its size or generation. But D179 keeps those texts for the riddles only (official game text, stored in our files, planned for Phase 6), and an entry Mew has read aloud could give a riddle away. Options: keep D179 and use data facts only (how D196 is written now); or let Mew read them too, which revises D179 and brings DAT-F26's texts to Phase 2. | M2.8d, once the facts of ordinary Pokémon are seen |
| Q8 | AI model source. Options noted, not decided: the owner's own API key entered in settings (never stored or paid by the site), a provider's free tier, or a small model running in the browser. Must respect R7 (free resources); the turn advisor's steps 1–3 work without any model (D76). | Phase 6 |
| Q74 | AI assistant presenter. Magearna (the leaning) and Rotom were considered on 2026-11-09; neither fitted both the academy and an AI. | Decided → D82 (each hall's presenter is the assistant's voice) |
| Q82 | **AI assistant voices** (D82). Open, options noted: **hand-offs** between presenters (what passes along: a short structured summary of team, turn and question, not the whole conversation); **different models per presenter**, possible because only the voice depends on the model (tied to Q8); a **plain label** on every assistant panel saying it is an AI speaking through the character; a **switch that turns personas off** for a neutral academy voice, like D79's image fallback; **one shared core prompt** plus a short style card per presenter, in both languages; **how much character** the voice may show against D76's predictable tutor (numbers, evidence and assumptions drawn by code in neutral UI, never in character); each voice is an **original academy role**, not an imitation of the Pokémon's official personality; the way to reach the assistant is decided (D195): the conversation box, where the presenters already speak before the AI, becomes the chat. If a switch to turn the personas off is adopted, it lives in Settings (D112). **Direction agreed on 2027-01-01 for hand-offs (D194), details open:** the owner's aim is that presenters communicate with each other. **A connection is the hand-off** (D193): what passes is what was carried and where it came from, and the receiving presenter speaks as if the other had given it the task («Mew me ha pedido que te hable de Azumarill»). The conversation between them may be theatre; what they say was passed on must be real. **Beyond a connection**, each presenter knows what the others cover: asked something outside its hall, it offers the connection if it is live, says what to select if it isn't, or, with no connection, names who to ask and offers the door, carrying nothing; it can also teach the route (from the CIRCUS to ABACUS, through LEGIO, D171). Presenters never create new links. Four rules: answer what the hall knows first, then refer; no loops; each stays in its own hall (Mew's call, D173, is the only exception); they offer, the trainer decides. Still open: whether the trainer's question can travel to the next presenter, and when the AI adds to the short remark by code (by itself or when asked); both appear in the same conversation (D195). | Phase 6 |

## F. Working process

| ID | Decision | Status |
| --- | --- | --- |
| Q36 | Branching | Decided → D21 (owner commits straight to `main`) |
| Q37 | Continuous integration | Decided → D21 (lint, tests, build from Phase 0) |
| Q38 | Task tracking | Decided → D65 (milestone checkboxes in the roadmap and `docs/progress.md`; no GitHub Issues for now) |
| Q69 | Milestone size and scheduling | Decided → D66 (small milestones, hours not dates) |
| Q39 | Documentation language | Decided → D22 (English; README bilingual) |

## G. Parked ideas

Ideas discussed and deliberately set aside. Nothing is built for them now. A parked idea is reopened only by the owner; when reopened, it becomes a module or open questions above.

| ID | Idea | Parked on | Why parked | If reopened |
| --- | --- | --- | --- | --- |
| P1 | **Fakémon**: fan-made Pokémon shown in the platform, fully separated from official Pokémon (own section and IDs, always labelled fan-made). No competitive section. | 2026-11-04 | Copyright of fan creations made by others, and their artwork would have to be stored, unlike official images (D18). | Scope ceiling: official types and rules, plus at most custom moves and abilities. New types or rules are excluded. Estimated size: one milestone plus content work, mostly adding data. Kept cheap by the architecture guidelines: types read from data, IDs treated as opaque text, entry sections receive their data, image URLs come from data. |
| P2 | **PokéPaste links**: import a team by pasting a `pokepast.es` link, and export a team to a new paste. **Reopened by the owner on 2026-11-19 → D95** (STR-F23 to STR-F26). | 2026-11-08 | Less used than plain Showdown text, which is already imported and exported (STR-F05, STR-F06). | — |
| P3 | **Costlier accessibility options**: a color-blind-friendly palette (about 4–8 h, one more token set), a high-contrast theme (about 6–10 h), spoken announcements of battle events for screen readers (about 6–10 h), a battle fully playable by ear, AAA compliance, a professional audit. | 2026-11-11 | The owner applies only low-cost measures (D78). | Tokens keep the palette and contrast options cheap if ever wanted. |
| P4 | **Visible user ranks**, possibly named after Roman military ranks. Not designed yet. | 2026-11-20 | The owner wants every user seen as the same for now (D97); trust levels stay internal. | Design first what a rank means and how it is earned, and check it doesn't undo D97's reason (no classes of users). LEGIO already uses the military theme, and Roman ranks need a plain name next to them (D59). |
| P5 | **Official artwork as decoration and for the theme switch**: artwork beyond each Pokémon's standard image, such as TCG Pocket's official Solgaleo and Lunala painting, shown as a painting in a hall (the BIBLIOTHECA, for example); and **Solgaleo and Lunala for the theme switch** instead of Solrock and Lunatone (D113), which the owner prefers. If decorative art returns, **Smeargle** is the natural painter of the academy's frescoes (it meets D116). | 2026-11-26 | Decorative use of official art is a different use from a Pokémon's standard image (D79) and would need its own check of what is allowed; Solgaleo and Lunala are too detailed at icon size. | Check what decorative use of official art allows first. For the switch, any way that keeps Solgaleo and Lunala readable at about 28–32 px is preferred over Solrock and Lunatone. |
| P6 | **Milotic as a marginal aesthetic touch**: a Milotic resting in an *impluvium* (the atrium's rain pool of a Roman house) in the ATRIUM, through its official image. Its Roman links: Lucretius' *De rerum natura* opens with Venus calming Mars, as Milotic's Pokédex says it calms anger and hostility; the Pompeii fresco of Venus rising from the sea; Ovid's *Metamorphoses*, as Feebas becomes Milotic. No role and no feature. | 2026-11-27 | The link is real but not strong enough for a role, and beauty deities exist in almost every culture; the impluvium is hard to pull off. | Keep it marginal. When Mew's introductions are written, consider a brief mention of these links (without forcing Roman references); when Delphox's riddles are written, consider a riddle hiding Milotic behind Venus. |
| P7 | **Match record**: each real match saved with the team version or variant, the opening, the rival and the result, to compare how openings and variants do against a rival. | 2026-12-03 | Analysis is the COLOSSEUM's point, not results: every turn can be controlled and there is no real competition, so wins and losses are secondary. | Real match mode only; stored in the browser; shown beside the game plan's matchups (D126). |
| P8 | **Saving battles** in the browser, with their branches, to come back to a position. | 2026-12-03 | Not needed yet; a battle lasts while the site is open, waiting as it was left when another hall is visited (D193). | Local saving only; sharing would need the server. |
| P9 | **Cries** in Who's That Pokémon? (recognise a Pokémon by its sound). | 2026-12-04 | Cries are out of the BIBLIOTHECA's scope and no source for them has been chosen. | Choose a free, reliable source first; then an extra way to play Who's That Pokémon? (D144). |
| P10 | **Other Showdown formats** for teams (for example Doubles OU or National Dex), beyond Free and Current regulation (D154). Past official regulations are not formats: they can no longer be played in the game (Showdown keeps them only as challenges, off the ladder). | 2026-12-09 | Out of scope until long after the construction; Free already allows any team. | Only formats people actually play on Showdown (narrowed on 2026-12-14, D164): never pools made from tier labels or from the owner's own banlist (LEGIO's tier filter, D167, only helps find Pokémon; it is not a format). An optional extra check on a Free team, warnings only (D27), never replacing Free or Current. Formats on Champions mechanics (Champions Doubles OU, Champions National Dex) fit D154 at little cost; formats on other mechanics (Gen 9 Doubles UU: Terastallization, level 100, EVs) would be calculated by Champions rules and labelled. Past Smogon formats (Gen 8 Doubles UU) are like past regulations and stay out. Tier formats change with every tier shift, which D156's check does not watch. |
| P11 | **Importing Showdown replays** into the COLOSSEUM: read a battle log, rebuild the teams and the turns, and analyse luck and the matchup. | 2026-12-09 | A log shows results, not causes: damage comes as remaining HP (often a percentage), so rolls can only be narrowed down by assuming the opponent's spreads, which open team lists never show; it covers only Showdown games, never ranked games on console; and a log parser, name mapping and turn-by-turn rebuilding are hard to keep working. The match board (D130) and the COLOSSEUM already answer the matchup question. | The cheap version is no import at all: set up a remembered position by hand in the COLOSSEUM. If a real import is wanted, measure luck only (critical hits, misses and secondary effects are written in the log). |
