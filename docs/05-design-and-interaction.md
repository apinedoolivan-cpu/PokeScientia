# Pokescientia — Design and Interaction

**Version 1.77 — approved 2027-01-02** · Owner: @Alex

## Document status

Version 1.77, approved. Defines how Pokescientia looks, reads, moves and speaks. It applies the approved functional spec (`02`) and architecture (`04`); it does not add features.

- **Approved decisions** from the design exploration are recorded as **D58–D64** (section 15) and in the vision document.
- Items marked **Proposal DP-n** are still open: each is decided at its review point in the roadmap (D67) and then becomes a `D` entry. Approving this document does not approve them.
- The visual reference is the **"Pokescientia — Style Exploration"** design canvas (claude.ai artifact, private to the owner), row 8 "Pokescientia, Roman academy — consolidated set". When this document and the canvas disagree, this document wins.

## 1. Identity: a Roman academy of natural science

Pokescientia is a **Roman academy** (D58): a place of learning, strategy and spectacle, built of marble and travertine, lit by day and by torchlight at night.

Why Roman (decided 2026-11-06):

- **The name is Latin.** *Scientia* means knowledge.
- **The book is Roman.** The codex (a book with pages) took over from the scroll in the Roman era, which matches the Pokédex-as-a-book concept (D61).
- **It covers both halves of the project.** Rome had great libraries (knowledge) and the amphitheater (competition), the platform's main lens (R4).
- **Spanish comes from Latin**, so hall names feel natural in the primary language (R9).

Greek learning appears as **content, not as a second style**. Rome preserved and built on it, as Trajan's library did with its Greek and Latin halls. The Pokédex's model is Pliny the Elder's *Naturalis Historia*, which itself drew on Aristotle.

**What the identity avoids:** imperial political symbols (eagle standards, fasces) that have been appropriated by extremist movements; official Pokémon logos and Poké Ball imagery; anything that would make the site look official.

## 2. Brand and voice

| Element | Definition |
| --- | --- |
| Wordmark | `POKESCIENTIA` in Cinzel, letter-spaced, as a carved inscription |
| Tagline | *Academia de ciencias Pokémon* / *Academy of Pokémon sciences* |
| Emblem | An original laurel wreath around a five-pointed star, drawn as line art in the ornament color. Never a Poké Ball, never official marks. |
| Disclaimer | Visible in the footer of the entrance and on About (Constraints) |

**Voice:**

- Spanish uses **`tú`**: close and friendly, never formal. English is equally friendly.
- Texts are **informative and short**. The academy's elegance comes from the visuals, not from formal wording.
- **Presenters speak in the first person** ("Te doy la bienvenida a la Biblioteca…").
- **Latin appears only** in inscriptions, book titles and running heads (BIBLIOTHECA, LIBER I). Every Latin word is next to a plain explanation: the menu, a description, or the context.
- Competitive jargon (2HKO, spread) is used where players expect it, with a short explanation the first time it appears in a hall.

## 3. Halls and navigation

### Naming rule (D59)

**Function in the menu, theme in the world.** The navigation uses plain, instantly recognizable names in the active language. The Latin inscription appears in the hall itself: over the entrance doors, as the hall heading, and in the presenter's words. The Colosseum is the one exception: "Coliseo" is clear enough to be its own menu label.

### Hall map (D60)

| Menu (es) | Menu (en) | Inscription | Purpose | Wing | Module | Phase | Route (D17) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Inicio | Home | **ATRIUM** | Entrance, the doors to every hall | — | M0 | 0 | `/` |
| Pokédex | Pokédex | **BIBLIOTHECA** | The *Historia Naturalis*: every species, move and ability; with the ARMAMENTARIUM (items), the HERBARIUM (berries) and the PANTHEON (legendary and similar Pokémon) as books on its shelves (D110) | Knowledge | M2 | 1 | `/pokedex`… |
| Equipos | Teams | **LEGIO** | Build a team of six and study its strengths and weaknesses | Strategy | M3 | 2 | `/teams` |
| Calculadora | Calculator | **ABACUS** | Damage, rolls and KO probabilities | Strategy | M4 | 3 | `/calculator` |
| Estrategia | Strategy | **ATHENAEUM** | How competitive play works and what is used: fundamentals, glossary, common sets, partners, trends | Strategy and knowledge | M4 | 3 | `/strategy` |
| Torneos | Tournaments | **CIRCUS** | Watch the big official VGC tournaments, with both teams beside each game, and the season's best players | Spectacle | M10 | 3 | `/tournaments` |
| Coliseo | Colosseum | **COLOSSEUM** | Turn-by-turn doubles battle testing, with an animated stage | Strategy and spectacle | M5 | 4 | `/colosseum` |
| Foro | Forum | **FORUM** | The public square: open a topic and discuss it, with teams, calculations and battles attached | Community | M9 | 7 | `/forum` |
| Quiz | Quiz | **AENIGMA** | Riddles and challenges | Knowledge | M7 | 6 | `/quiz` |

Strategy and information get more halls than spectacle, on purpose: battles are one part of the academy, not its center. The FORUM is the one community hall (D85): the Roman forum was where citizens met and argued, so the name says what the hall does in both languages. *Forum* is the Latin word; *foro* is its Spanish descendant. The CIRCUS is the spectacle of other people's battles (D102): the Circus Maximus held Rome's chariot races, a different building and show from the Colosseum's gladiators, so the COLOSSEUM is where you fight and the CIRCUS is where you watch the champions. *Circus* appears only as the inscription, with the racetrack in its imagery; the menu says Torneos / Tournaments (D59).

**Halls that don't exist yet** appear at the entrance as **closed doors** with their phase ("Fase 3"), and are not navigable (resolves the open point in SHL rules).

**The builders (D115).** The closed doors are the academy's building site. **Conkeldurr**, the foreman, and a few **Timburrs** work together at the door of the hall being built now, the next to open; when it opens they move on. Every closed door carries a short line from Conkeldurr, warm and a little proud, whose tone shows how close the hall is:

| Distance | Example (es) | Example (en) |
| --- | --- | --- |
| Being built now | «¡Casi está! Los Timburr colocan las últimas columnas. Abrimos en la Fase 2.» | "Almost there! The Timburr are setting the last columns. We open in Phase 2." |
| The next one | «Ya tenemos los planos y la madera. Pronto empezamos.» | "We've got the plans and the timber. We start soon." |
| Further away | «De momento, aquí solo hay terreno. Paciencia.» | "For now, there's only ground here. Be patient." |

The lines are drafts, written in full when the ATRIUM is built. No Gurdurr: its steel beam is industrial, and timber and concrete are the Roman materials. From Phase 2, clicking Conkeldurr opens the conversation box (D195) with his subtitle and two options (D197). The crew is not a presenter; when every hall is built it leaves the doors, and About may credit it.

**The wax tablet (D120).** When a team from the CIRCUS was opened in LEGIO and left unsaved, a small wax tablet (*tabula cerata*, the Romans' notebook, written with a stylus and wiped to reuse) appears at the entrance. It never competes with the doors, which stay the page's main content; its exact place is settled when it is built (M3.9). It holds one line, framed by Arcanine:

| Part | Example (es) | Example (en) |
| --- | --- | --- |
| The line | «Te dejaste algo en la puerta: el equipo de [jugador] en [torneo], sin guardar.» | "You left something at the door: [player]'s team from [event], unsaved." |
| Actions | «Abrir en Equipos» · «Borrar» | "Open in Teams" · "Wipe" |

The texts are drafts, written in full when it is built. The tablet is only shown while the draft exists (the latest one, for a week). The line is plain text for screen readers; the tablet is its decorative surface. Wiping it plays a short smoothing of the wax, or nothing with reduced motion.

### Navigation pattern (Proposal DP-1)

- **Desktop:** a top bar with the wordmark, the menu, the language switch, the theme switch (Solrock or Lunatone, D113) and, at the far right, a gear icon for **Settings** (D112), followed by the ornament band. From Phase 5 the gear becomes the account menu.
- **Phone:** the menu collapses into a "Salas" button that opens a full-screen list of halls, each with its inscription and one-line description.
- **Utility pages stay plain (D112):** Settings, About and the not-found page use the academy's fonts, colors and ornament band, but no Latin inscription, no presenter and no lore. Settings is a simple page of sections (Preferences, Your data, and later Account), with plain labels. **«Tu Pokémon» / "Your Pokémon" (D160)** sits in Preferences: the chosen portrait large, a search box for the Pokémon, then a row of forms, a shiny toggle and a strip of the expressions the set has for it; nothing else themed. Once AENIGMA is open, one plain line links to Delphox's reading.
- **Within a hall:** the hall header shows the presenter, the inscription and a short introduction. A breadcrumb in small capitals (BIBLIOTHECA · HISTORIA NATURALIS · LIBER I) shows depth.
- **Between halls (D193, from the owner's sketch):** the top bar's hall names are the manual switch. On the right of the hall's content, a narrow **side menu** lists its connections, each with the destination's name and one line. A live one takes the text color and names what it carries; one that isn't is dimmed, still readable, with what it needs in words. When one comes alive it changes with a short fade, once, or at once with reduced motion. «Limpiar la sala» sits among the hall controls on the right of the hall header. On phones the menu folds into one button showing how many connections are alive. Its width beside wide content (the open book, ABACUS's three columns) is judged on real pages in M2.8b.

## 4. Color

### Day and night (D62)

The light theme is **Día** (the forum in daylight); the dark theme is **Noche** (the forum by torchlight).

Which one shows:

1. The visitor's **manual choice**, if they made one (remembered, D43).
2. Otherwise, if they turned on **"Seguir la hora del día"**: Día from 07:00 to 20:00 local time, Noche otherwise.
3. Otherwise, the **device or browser setting** (`prefers-color-scheme`). This is the default.

### Palettes (D63)

**Travertino is the provisional palette** (named Foro until D88, same values). Pompeya, Mosaico and Púrpura imperial remain as alternatives; the final choice is made once real pages exist. Changing it means editing one tokens file (section 4, "Tokens").

**Travertino** — travertine, porphyry, bronze:

| Semantic token | Día | Noche | Used for |
| --- | --- | --- | --- |
| `--color-bg` | `#F4EFE6` | `#16120F` | Page background |
| `--color-desk` | `#EAE3D7` | `#0F0C0A` | Background behind the book |
| `--color-surface` | `#FFFFFF` | `#211B16` | Cards, header, panels |
| `--color-page` | `#FDFAF4` | `#241D17` | Book pages |
| `--color-niche` | `#EEE7DD` | `#2A221B` | Presenter niches, inset areas |
| `--color-text` | `#221B17` | `#F1E8DC` | Body text |
| `--color-text-muted` | `#625850` | `#B3A696` | Secondary text, labels |
| `--color-accent` | `#7A1F2B` | `#E39A8E` | Links, active states, bars |
| `--color-on-accent` | `#FFFFFF` | `#16120F` | Text on accent |
| `--color-ornament` | `#A8812E` | `#D9B05E` | Laurel, dentils, plinth borders (decoration only) |
| `--color-ornament-text` | `#7E5F1E` | `#D9B05E` | Ornament-colored text that must be readable |
| `--color-line` | `#E2D9CC` | `#3A3028` | Borders, dividers, bar tracks |
| `--color-warning-bg` / `-line` / `-text` | `#FBEFD9` / `#D9B76E` / `#7A4A0E` | `#3A2C14` / `#7A5E24` / `#F2C77A` | Rule warnings (STR-F04) |
| `--color-success` | `#3C6B3E` | `#8FC79A` | Checks in "doubles essentials" |

**Alternatives** (main values; full token sets are on the canvas):

| Palette | Día: bg / text / accent / ornament | Noche: bg / text / accent / ornament | Character |
| --- | --- | --- | --- |
| Pompeya | `#F6EEDF` / `#261A14` / `#9B2D20` / `#B7832B` | `#141010` / `#F3E6D6` / `#E8826C` / `#E0B25A` | Fresco red and ochre: warm and distinctive |
| Mosaico | `#F3F1EC` / `#1E2228` / `#1E5A74` / `#B5482E` | `#0F1518` / `#E6EEF0` / `#6DB7CC` / `#E0866A` | Teal tesserae and terracotta: calm and scientific |
| Púrpura imperial | `#F5F2EE` / `#211A1E` / `#5E2750` / `#A8812E` | `#170F14` / `#F1E6EA` / `#C79BD0` / `#D9B45A` | Tyrian purple and gold: luxurious |

### Type colors

The 18 type colors keep their familiar hues but are **adjusted to the theme**, so they stay recognizable and readable:

- Each type has a fixed hue and saturation (for example Fuego 18°/72%, Agua 212°/62%, Acero 208°/18%).
- **Día:** background at 87% lightness, text at 21%, border at 70%.
- **Noche:** background at 24% lightness, text at 86%, border at 38%, with reduced saturation.
- Type badges always show the **type name**, never color alone (D20).

The exact hue table lives with the tokens and is generated, not hand-picked per palette.

### Rules

- Components use **semantic tokens only**, never raw colors (architecture §8). A lint rule enforces it.
- Every text/background pair meets **WCAG AA** (4.5:1 for text, 3:1 for large text and UI shapes) in both modes and every palette. axe checks it in CI.
- `--color-ornament` is for decoration; text in ornament color uses `--color-ornament-text`.

## 5. Typography (Proposal DP-2)

| Role | Font | Rules |
| --- | --- | --- |
| **Inscriptions and names** | **Cinzel** (Roman inscriptional capitals), weights 400 and 600 | Wordmark, hall inscriptions, plinths, Pokémon names, book titles, running heads. Short texts only (about 40 characters at most). Letter-spaced for inscriptions. |
| **Text and data** | **Alegreya Sans**, weights 400, 500 and 700 | Everything else: menu, body text, buttons, tables, numbers. Numbers use tabular figures in stats and tables. |

- Both fonts are **SIL Open Font License**, self-hosted through Fontsource (architecture §8, R18).
- **Scale** (desktop; phones step down one level): 56 / 44 / 32 / 24 / 20 / 17 (body) / 15 / 13 px.
- **Line height:** 1.5 for body text, 1.05–1.2 for headings.
- Body text never goes below 15 px; labels never below 12 px.

## 6. Ornament and texture

| Motif | Where | Notes |
| --- | --- | --- |
| **Dentil band** | Under the header on every page | The signature divider |
| **Arch** | Entrance doors, presenter niches | Round top, flat base |
| **Plinth** | Under presenters and on door inscriptions | Cinzel text, ornament-colored border |
| **Laurel** | Emblem; optional accents (completed analyses, results) | Line art |
| **Roman numerals** | Book numbers (LIBER I), thumb index, page numbers, the FORUM's rule tablets (TABULA I) | Arabic numerals for all data (stats, IDs, damage) |
| **Abacus beads** | ABACUS hall header | A small decorative abacus |

**Rules:**

- All ornaments are **original SVG line art drawn with tokens** (`currentColor` or semantic variables), so they follow palette and theme.
- Textures (marble, travertine, paper) are **optional and subtle**. Any texture file must be free-licensed, for example CC0 (R18). Sources are chosen when needed (Q29).
- Ornament never carries information.

## 7. Presenters

### Frame (Proposal DP-3)

The same frame in every hall: the presenter stands **under a Roman arch**, on a **plinth** with its name inscribed in Cinzel. It combines the "statue in a niche" and "bust and inscription" patterns explored on the canvas. The arch and plinth are the setting only: the Pokémon in it is shown alive, never as a statue (D91).

### Behavior

- **Phase 0–2 (D14):** the presenter appears in the hall header with a short introduction (one or two sentences). The introduction can be dismissed and stays dismissed.
- **From Phase 2, talking to the presenter (D195):** clicking the presenter opens the **conversation box** across the bottom of the hall: the presenter's official artwork large on the left, under its arch; beside it, its name in Cinzel, its subtitle in small text below, and its words. It has its own space, so it covers nothing, and it sits away from the connections menu on the right. The options are buttons under the words.
  - **Light:** while the options or the whole conversation are open, the hall behind dims but can still be made out, and the box stays fully lit. An answer folds the options into one button and lights the hall. Clicking the hall, moving the keyboard's focus into it or typing also lights it, and the click still counts. In Noche, where the hall is already dark, the dimming has to be checked on the real page.
  - **With the AI (Phase 6):** a text field under the words. Only the last answer is shown, with the trainer's question above it in one small line. An arrow pointing up opens the whole conversation and points down to fold it. A long answer grows the box to about a third of the screen, then scrolls inside. Before the AI there is no arrow: the answers are fixed and can be asked again.
  - **On phones and small screens** everything goes in one column, the presenter smaller; designed when it is built.
  - **Keyboard and screen readers:** the box takes the focus only when the trainer opens it; answers are announced politely; Esc folds what is open, then closes the box and returns to where the trainer was.
- **From Phase 2 (D194, D195):** the presenter **receives what a connection brings**, in one or two sentences in the conversation box, which is already open on arrival, with the hall lit and the options folded. It names who sent the trainer and points out one thing; the values it mentions are the ones on screen. It is announced politely to screen readers without taking the focus, and goes when the trainer closes it or something new arrives. The voice is the presenter's (table below), the facts are the hall's. No remark after a manual switch.
- **Later:** an optional **companion** mode (a small portrait in a corner offering tips, which can be hidden) may be added. Not in the MVP.
- **Phase 6 (D82, D158):** each presenter becomes the AI assistant's voice in its hall, the project's distinguishing feature, as the hall's *genius loci*, and can hand a question to another presenter. All presenters are peers. It is reached through the conversation box (D195); details are open (Q82).
- **The user's portrait (D160):** the user's Pokémon Mystery Dungeon portrait stands beside their own messages when they talk to a presenter (Phase 6), and beside their posts in the FORUM (Phase 7). The idea of the presenters speaking through their own PMD portraits, in a chat in PMD's dialogue style with expressions that fit what they say, is liked by the owner and open until a real execution is seen (Q103).
- **Portraits are pixel art:** 40×40, always scaled by whole multiples (2×, 3×) with pixelated rendering, never smoothed; in the same family as the pixel Solrock and Lunatone of the theme switch (D113).
- **Image treatment (Proposal DP-4):** official artwork in **original color** by default. A duotone or "statue" treatment of presenters is ruled out (D91): they will speak for the assistant, so they look alive. **One exception: Noctowl is shown shiny** (D166), the only shiny presenter and the only shiny Pokémon the academy features; its gold is the shiny's own colouring, never a statue.

### Cast (D84)

Four rules (D82, D84, D91, D94): a presenter's **lore or a clear symbol must tell what its hall does**, so it is believable as that hall's teacher; it has **a clear personality that matches that function**; that personality is **vivid and its own**, so that in Phase 6 talking to the assistant feels like talking to that presenter; and it has **a responsibility only when it does a real job** that passes the three tests below. Presenters are shown alive, in original color. The personality sets the tone of its introductions and, in Phase 6, of its assistant voice; it never changes facts or numbers (D76). Each voice is an original academy role, not an imitation of the Pokémon's official personality (Q82). Any presenter may be swapped before its hall is built.

**Five disciplines, one Pokémon (D196).** Five presenters can speak about the same Pokémon, and each asks a different question: Mew **discovers** what makes it interesting, Noctowl **understands** how it is used, Falinks **applies** it to the trainer's team, Metagross **measures** it and Incineroar **tests** it. Mew is never a strategist, Noctowl doesn't judge a team, and Falinks is not an encyclopedia. Whatever a presenter says, before the AI or with it, tells the trainer something the screen doesn't already make obvious.

**Presenters are not meant to be Roman** (D105): no Pokémon is. Each fits through its lore, personality and role in the hall; a Roman link (Arcanine's *cave canem*, Braviary's *aquila*, Rillaboom's *praeco*) is a bonus, never a requirement.

**Which Pokémon the academy features (D116).** A Pokémon is featured when it does something in the project: a presenter, a duty, a game piece or an aesthetic touch (D180). It then meets four conditions: it **doesn't clearly belong to another culture**; it **isn't based on modern technology** (which rules out Rotom, Porygon and Kanto's Voltorb); it **connects with an aspect of the academy through its role**, not its origin; and **there is a place for it**. In data (every hall's pages, teams, games' answers, quizzes and users' portraits) every Pokémon appears and can be chosen. Presenters also meet the stricter rule above. Featured so far beyond the presenters: Conkeldurr and his Timburrs (D115), Solrock and Lunatone (D113), Aegislash (D117), Hisuian Voltorb (D146). Waiting for a place: Smeargle (P5), Milotic (P6).

| Hall | Presenter | Why |
| --- | --- | --- |
| ATRIUM | **Arcanine** (Kanto form) | The guardian dog at the door, as in the *cave canem* mosaics of Pompeian entrances; noble, loyal and honorable, once thought a legendary Pokémon |
| BIBLIOTHECA | **Mew** | Said to carry the DNA of every Pokémon: the natural keeper of a book about all of them |
| LEGIO | **Falinks** | Designed after a military formation, and literally a group of six |
| ABACUS | **Metagross** | Its Pokédex entries describe four brains that solve complex calculations faster than a supercomputer and analyze opponents precisely |
| ATHENAEUM | **Noctowl** (shiny, D166) | The owl of Minerva, symbol of wisdom (D197; our association, not Game Freak's); turns its head to think, and in lore sees several futures and chooses one after weighing them. The real Athenaeum, founded by Hadrian in Rome, was a school, so the owl presides over a hall that teaches (D106). Shown **shiny**, the only shiny presenter: the golden plumage marks it as rare and makes it memorable, and it is the Noctowl players remember, Ash's (the first Shiny in the anime, small and unusually intelligent). Its introduction or a «¿Sabías que…?» from Mew may mention the rare golden owl of Ilex Forest, never retelling the anime |
| CIRCUS | **Rillaboom** | The herald of the games, like the Roman *praeco*: a drummer whose troop is led by whoever wins a drumming battle, and a face competitive players know (the most used Pokémon on the Champions VGC ladder in Regulation M-C) |
| COLOSSEUM | **Incineroar** | A wrestler for the arena, and a face of competitive play |
| FORUM | **Braviary** (Unova form) | The Roman *aquila*, the eagle that carried **SPQR**, "the Senate and People of Rome": the emblem of the people who met in the forum. Its lore calls it a motif for emblems, and the "soldiers of the sky" that fight tirelessly to protect their friends. Jupiter's eagle carried his will, and any bird links to messages |
| AENIGMA | **Delphox** | Named after Delphi and its oracle, famous for answering in riddles; in lore, its burn marks were read for divination |

**The upcoming-generation page (D118, D119).** Not a hall, so it is not in the table: **Gothitelle** presents it and announces it at the ATRIUM. Its Pokédex says it predicts the future from the positions and movements of the stars, as the Roman augurs read the sky. **Personality (draft, reviewed when the page is designed):** the stargazer. Calm, quiet and unhurried; silent for long stretches and speaks when the stars show something coming. Reads only real signs: it shares what has been officially revealed and never rumours. Never says which new Pokémon will be good; after the release it sends you to the halls, and to Noctowl for the metagame. **Responsibility:** announcing the next generation at the ATRIUM (SHL-F13), by code. Rillaboom's announcements stay for competitive events.

### Subtitles (D197)

Under the name in the conversation box, always with the article. Most are a role and its domain; Mew's and Noctowl's are references (Darwin; the owl of Minerva).

| Who | Spanish | English |
| --- | --- | --- |
| Arcanine | El guía de la academia | The Guide of the Academy |
| Mew | El origen de las especies | The Origin of Species |
| Falinks | Los instructores de la legión | The Instructors of the Legion |
| Metagross | El maestro del cálculo | The Master of Calculation |
| Noctowl | El búho de Minerva | The Owl of Minerva |
| Rillaboom | El heraldo de los juegos | The Herald of the Games |
| Incineroar | El veterano de la arena | The Veteran of the Arena |
| Delphox | El oráculo de las llamas | The Oracle of the Flames |
| Braviary | El guardián del foro | The Guardian of the Forum |
| Gothitelle | La vidente de las estrellas | The Seer of the Stars |
| Conkeldurr | El capataz de las obras | The Foreman of the Works |

Gothitelle and Conkeldurr are not hall presenters, but have a job in the academy. Conkeldurr speaks in the same box, at the ATRIUM.

### Personalities and responsibilities (D94)

Every presenter has a **personality**. A presenter has a **responsibility** only when it does a real job in the academy, beyond answering questions about its hall. Every presenter answers questions, and the way it answers (in words, by opening a tool already set up, by telling a story) is part of its personality, not a responsibility. A job counts as a responsibility only if it passes **all three tests**:

1. **It acts or produces something** that stays on the site after the conversation: a hidden post, a published thread, a changed team, a score.
2. **It owns a process:** it does the work at its own moment (every report, every week, every turn, every round), not only when asked.
3. **Without it, something stops happening:** removing the presenter leaves part of the academy with no one doing it. Removing only its answers leaves the hall working.

Like every voice, a responsibility follows D76: code produces every fact and number; the presenter decides how to say it and, where allowed, proposes actions. Responsibilities arrive with the assistant in Phase 6 unless stated otherwise; Braviary's arrives with the FORUM in Phase 7 (D157). Future presenters are cast with the same test.

| Presenter | Personality | Responsibility | Way of answering (not a responsibility) |
| --- | --- | --- | --- |
| **Arcanine** (ATRIUM) | The old guard dog of the house. Warm, noble and unhurried; has greeted every visitor since the academy opened and is proud of the house. Talks about the other presenters like family ("Falinks will shout at you, but it means well"). Knows a little of every hall, never pretends to be an expert, and never lets anyone leave lost: every answer ends at a door | **None.** Guiding is giving information, and every presenter can already hand a question on (D82); making Arcanine the place every question goes through would make it the head, which D82 rules out | Points the way to the right hall |
| **Mew** (BIBLIOTHECA) | The naturalist who has met them all. Curious, playful and easily delighted; treats every species as a favorite, the obscure ones included, and always has one odd detail to share ("Did you know…?"). Wanders into trivia but always lands on the fact. Refuses to say which Pokémon is "best" and sends you to Noctowl | **None.** Its hall is pure knowledge | Tells the origin and inspiration of a Pokémon |
| **Falinks** (LEGIO) | The drill sergeant, a squad of six. Short, clipped orders, and it speaks as "we". Reports as an inspection: "Formation: … Weak flank: … Orders: …". Blunt about the team, never about the trainer. A well-covered team earns a salute, rare and meant | **Inspecting and fixing formations:** team critique (AIA-F01) plus proposed fixes the trainer accepts or rejects one by one, and an inspection offered when a team enters the COLOSSEUM or is attached to a FORUM post (AIA-F05); for an unfinished team, two or three directions with partners accepted one by one (AIA-F13, D176). It warns and proposes; it never blocks (D27) | — |
| **Metagross** (ABACUS) | The reckoner. Calm, exact, never in a hurry. States its assumptions before its result ("Assuming Adamant, 32 SP in Attack…"), never rounds without saying so, and replaces "probably" with a percentage. Not cold, only precise; closes a result with one word: "Calculated." | **None.** Its hall is answered by the calculator itself | Sets up a calculation from a plain question ("Does my Flutter Mane knock out Incineroar in the sun?") and opens ABACUS with it loaded, assumptions shown |
| **Noctowl** (ATHENAEUM) | The night strategist. Measured and patient; pauses before answering, sets out options ("Two paths…") and explains why one wins. Unlike Metagross, at ease with uncertainty: the metagame is likelihoods, not certainties. Remembers how past regulations went and likes to point out patterns. Also the patient teacher (D106): no question is too basic, it answers a beginner as seriously as an expert, and points to the right fundamentals page | **Preparing the trainer:** writes a briefing in the ATHENAEUM when a new regulation arrives (AIA-F06) and a matchup briefing for the rival, kept with it and rewritten when either team changes (AIA-F09, D159); explains how each Pokémon is played on its usage page, from its most common set (AIA-F10, D165); with the FORUM (Phase 7), the weekly "metagame of the week" thread (FOR-F13) | — |
| **Incineroar** (COLOSSEUM) | The showman in your corner. Loud and theatrical while a battle plays: narrates big plays, hypes a good read, loves a comeback. Between turns it drops the act and gives straight advice like a coach. Owns mistakes ("That one's on us") and never sugarcoats a losing position | **Coaching the battle:** the turn advisor (AIA-F03, D76) and a review after each battle that points out the two or three turns that decided it (AIA-F07) | — |
| **Rillaboom** (CIRCUS) | The herald of the games. Warm, rhythmic and generous with praise; opens every event with a drum roll, builds the tension before a final and celebrates the winner, whoever it is. Never takes sides: it respects whoever performs best, as its troop follows its best drummer. Gentle off the stage, values harmony, and loves telling you which match not to miss | **Announcing the big events** (CIR-F07, D105), from Phase 3 and by code, without the assistant: its door at the ATRIUM shows the next or current event and when it airs, and while one is live a small notice appears in every hall | — |
| **Braviary** (FORUM) | A proud, brave standard-bearer and the guardian of the square. Welcomes newcomers loudly, raises the best discussions high, and as a bird of prey swoops on abusive posts. Moderation first, messages second | **Reporting and moderation** (AIA-F04, D90): handles every report, may hide a post while it is reviewed, proposes the penalty; a moderator confirms | — |
| **Delphox** (AENIGMA) | The oracle. Enigmatic and playful; speaks in riddles while you play and explains plainly once you answer. Never mocks a wrong answer. Reads the future in the flames ("The embers say… a Water type?") | **Hosting the games** (AIA-F08, D143): words the riddles, explains every game and gives its one hint (QUZ-F03), hosts the Grand Quiz and its lifelines, accepts answers in your own words and keeps the score | — |

The daily riddle is now one of AENIGMA's daily puzzles (D143). Idea kept open: a **hint mode** in every hall, where each presenter gives a nudge in its own voice instead of the answer (Q90). Hints stay in each hall's own voice: Delphox does not give hints outside AENIGMA (D82).

**Braviary in detail (D89).** No Pokémon stands for public discussion itself, so, as with Arcanine at the ATRIUM, the cast follows a clearly Roman symbol given a fitting role.

- **The eagle of the people, not of war.** The *aquila* led the legions, but its standard also bore SPQR. In the FORUM it stands for the community the hall exists for, so it does not compete with LEGIO's Falinks: LEGIO forms the team, the eagle is the standard everyone gathers under.
- **The American look.** Braviary is a bald eagle in red, white and blue. The answer is the framing: the idea of an eagle as a state's emblem comes from Rome's *aquila*, so a national eagle is Rome's symbol reused; it is shown alive, in its own colors, like every presenter (D91).
- **The voice of moderation (Phase 7, D90).** With the FORUM, Braviary is the main way to report a post and to moderate. Users report by talking to it; it reads the post against the rules, says what it will do and why, may hide the post while it is reviewed, and proposes the penalty, which a moderator confirms. Its brave, protective temper suits the job: firm with abuse, warm with the people it guards.
- **Forum lore for its introductions** (texts present these as the academy's stories):
  - **Pliny's phoenix.** The *Natural History* reports a phoenix brought to Rome under Claudius in 47 CE and shown in the Comitium, the forum's place of assembly, which Pliny judged a fake: Rome's first viral hoax, and a good opening for the rules on false information.
  - **Pliny's pigeons.** During the siege of Mutina, Decimus Brutus sent letters tied to pigeons' feet (*Natural History*, book X): messages carried by air, fitting for reply notices.
  - ***Fama*,** the Roman goddess of rumor, who in Virgil flies about with countless eyes, ears and tongues: material for the voice, as what the guardian keeps in check.
  - **The Twelve Tables.** Rome's first written law, put up in the Forum so every citizen could read it: the origin of the LEX FORI (D96), and Braviary's way of introducing the rules.
  - **The *provocatio*.** A Roman citizen could appeal a magistrate's punishment to the people: the guardian swoops, but never has the last word.

**Rillaboom in detail (D105).** No Pokémon is a herald, so, as with every hall, the cast follows a fitting role.

- **The announcer, not a competitor.** A drum marks the start, builds the tension and celebrates the win, which is a herald's job. Charizard and the other stars of competitive play would be competitors standing in the stands; Incineroar already holds that spirit in the COLOSSEUM.
- **Spectacle and competition in one.** Its troop chooses its leader through a drumming battle, a contest won by performance, which is the analogy the CIRCUS rests on: watching competitive play as a show. Gigantamax gives it a forest of drums for the big moments.
- **A face players know.** It led usage on the Champions VGC ladder in Regulation M-C and has been a VGC staple for years, often beside Incineroar: the fighter in the COLOSSEUM and the announcer in the CIRCUS reflect real competitive history.
- **The Roman role.** The *praeco* announced the games, the races and the winners to the crowd; texts can use the word in introductions, never in buttons (D59).

**Civic framing of the FORUM (D96, D97).** The hall carries Roman civic life through parts it already has, never through new mechanics:

- **LEX FORI:** the rules page shows twelve bronze tablets, *TABULA I* to *TABULA XII*: a Cinzel heading with the Roman numeral, the rule in plain language beneath in Alegreya Sans. Tablets I–VI say what is expected, VII–IX the penalty ladder, X–XII the user's rights. Moderation messages cite a tablet ("TABULA IV") next to its plain title.
- **ACTA:** the public log, styled as a posted notice: date, tablet, action, reason.
- ***Provocatio*:** the appeal button keeps a plain label ("Apelar" / "Appeal"); the Latin word appears in its explanation.
- ***Suffragium*:** only in introductions and help texts; vote buttons stay plain icons and words (D59).
- **One kind of user (D97):** no badges, titles, ranks or level marks on posts or profiles. Every author is shown the same way.

**Considered and set aside:** Pikachu (fame, not meaning), Klefki (keys only), Girafarig/Farigiraf (a Janus link few would read) and Hisuian Arcanine (rock and statue, less alive) for ATRIUM; Alakazam (psychic and magic, not calculation) for ABACUS; Xatu (a passive seer, drawn from specific living cultures) for ATHENAEUM; Zoroark (illusion, not riddles) and Unown (no individual mind) for AENIGMA. For the FORUM: Chatot (mimics sounds, and tropical), Mr. Mime (the minstrel bringing news is not a Roman image), Smeargle (artistic painting more than messages), Grafaiai (a signature tag repeated for life, solitary and poisonous), Primarina (Greek sirens lure sailors to their death), Unfezant (one-to-one messages, kept as lore), Conkeldurr (its Roman concrete builds the square but says nothing about talking in it), Farigiraf (the Janus link again), Lycanroc (no lore of the Roman she-wolf), Exploud (a herald announces but doesn't discuss), Pidgeot, Talonflame, Hawlucha, Staraptor and Swellow (not eagles), Corviknight (a raven, steel rather than bronze, British in theme), Hisuian Braviary (loses the eagle's look), Yveltal (death), Tornadus in Therian Forme (not clearly an eagle; its other form is the wind god Fūjin; storms destroy), Zapdos (Jupiter's eagle holds thunderbolts, but it doesn't look like an eagle) and Moltres (Pliny's phoenix is an anecdote, not the hall's function, and a fourth fire-type presenter). For the CIRCUS: Rapidash (the one horse with competitive lore, "very competitive… in the hopes of racing", but racing is not the analogy and it is unknown in competitive play), Mudsdale (labour, not speed), Zebstrika and Cyclizar (speed without competition), Glastrier, Spectrier and Keldeo (a king's steeds and justice), Meowscarada (a stage magician and a trickster: the modern circus), Hawlucha (a showman, but wrestling is Incineroar's), Quaquaval, Primarina and Meloetta (dancers and singers), Mr. Mime, Mr. Rime, Chatot and Blacephalon (mimicry or clowns), Victini (victory itself, but absent from current games and no spectacle), Greninja (a bond with its trainer, but a ninja hides), Charizard (a fierce competitor, not an announcer), and Kingambit, Garchomp, Urshifu and Salamence (meta Pokémon with nothing to present). For the upcoming-generation page (D119): Xatu (drawn from totem poles, another culture's sacred figure) and Gardevoir (the alternative: it foresees the future to protect its trainer, a link of loyalty more than of announcing).

## 8. The Pokédex as a book: *Historia Naturalis* (D61)

### Structure

- The **BIBLIOTHECA** keeps one work, the ***Historia Naturalis***, divided into **nine books (*libri*)**, one per region: LIBER I · KANTO … LIBER IX · PALDEA.
- **Appendix books** hold moves, abilities, types and an A–Z index (D26 detail pages).
- **The other books** (D110): the **ARMAMENTARIUM** (items), the **HERBARIUM** (berries), the **PANTHEON** (Legendary, Mythical, Ultra Beast and Paradox Pokémon), below, and from Phase 6 the **book of curiosities** (D173; Latin title at the names review): short pages of facts about the games, the anime and the franchise, each with its source at the foot.
- **One bookcase, three shelves** (D110): the *Historia Naturalis* on the top shelf, the appendices below it, the other books on the third. Every section is a book, opened the same way: codex, chapters, thumb index, page turns, and the List view always available. There are no rooms or doors in the library.
- **The bookend (D117):** at the end of the third shelf, **Aegislash** in Shield Forme holds up the ARMAMENTARIUM. When the book is taken, it switches to Blade Forme for a moment, as if standing guard, then back (a swap without movement with reduced motion). Decorative only: no text, empty alt text. No other book has a bookend.
- **Bookmarks** are the labels, in every book: ribbons on the page edge with a short word ("Restringido", "Resistencia"…), never color alone. Which bookmarks each book carries is settled when it is built.
- **Your marks (D121)** are different: the **ribbon sewn into the spine**, hanging over the marked page in one colour, private to you. A short note, if you wrote one, opens from the ribbon. Interface words: «Marcar» / "Mark", «Mis marcas» / "My marks" (a filter of the List view).
- **Scrolls** appear only as ornament (shelf details, chapter title pages), never as the reading format.

### Views

| View | What it shows | Feature |
| --- | --- | --- |
| **Shelf** | The bookcase (D110): the *Historia Naturalis*'s nine books, the appendices, and the ARMAMENTARIUM, HERBARIUM and PANTHEON; choosing a book offers "Abrir el libro" or "Ver lista" | ARC-F01 entry point |
| **Codex** | One Pokémon per two-page spread (below) | ARC-F03, ARC-F04 |
| **List** | The fast grid with filters and sorting, across all books | ARC-F01, ARC-F02 |

A **"Libros / Lista"** switch is always available. The book is for reading; the list is for finding. Both show the same data and use the same URLs (D17).

### The spread

| Left page: identity | Right page: science |
| --- | --- |
| Running head (HISTORIA NATURALIS · LIBER I · KANTO), name, number, form tabs, artwork, types, height and weight | Base stats, abilities, type effectiveness, evolution chain, links to moves and to "Añadir a una legión" (ARC-F11) |

New sections (R16) are added as **extra pages** after the spread, reached by ribbons or links. The first is the **competitive page** (ARC-F14, D83): VGC, then Doubles, then Singles. In the List view the same section appears below the others.

### Two books open (D123)

**"Comparar" / "Compare"** on an entry asks for a second Pokémon. Each one is then condensed from its two pages into **one**, and the two stand side by side, as two books open on the desk:

| Left page | Right page |
| --- | --- |
| First Pokémon: image, name, number, types and tier, base stats, type effectiveness, abilities, form selector | Second Pokémon: the same, in the same order |

Each difference is marked on the side it favours ("+15" beside a stat bar; a matchup only one of them resists or is weak to), in words and numbers, never colour alone. No verdict: Mew compares, never ranks. **"Comparar en combate" / "Compare in battle"** (from Phase 3) opens ABACUS's matchup grid with both. On phones the two pages stack. Closing returns to the first Pokémon's spread.

### The laurel (D162)

- **A Roman victor's wreath** on the entry's left page, beside the name, for each form that won the VGC World Championships (Masters). Drawn as an original line ornament in the ornament colour, about the size of a bookmark's icon; **one wreath per win**, in a row beside the name, never a «×3» count; on the form tab a single small wreath is enough. Each wreath's accessible name and tooltip say «Campeón del mundo · 2017», never the icon alone. Not a star (players read it as shiny) and not a ribbon (labels and marks are ribbons).
- **On the form, never the species:** a winning form's tab carries a small laurel, so Marowak's page shows it only on the Alolan tab. A battle-only form shares its win with the form it comes from (D163): Dragonite and its Mega tab both carry it, with the same wreaths and page.
- **The laurel is a button:** choosing it turns the page (DP-5) to the **World Champion page**, after the spread and the competitive page, titled «Campeón del mundo» / "World Champion". Each win is a section, newest first: the year and place as a running head, the game and regulation, the champion and country, the team of six as small portraits in a row with this form framed, its set below where known, the source in small type. From Phase 3, «Abrir en LEGIO» and «Ver la final»; for a year whose final has no official video, «Sin vídeo oficial» in small plain text where the button would be, never a disabled button (D169).
- **Facts only:** Mew compares and records, never ranks; no "best" on the page.
- **On a phone:** the laurel opens the page as a third page after "I · Identidad" and "II · Ciencia"; swiping between Pokémon is unchanged.
- **In the List view:** the «Campeones del mundo» filter; each winning form shows a small laurel beside its name.

### Navigation

- **Thumb index:** tabs cut into the page edge, one per book, labelled with Roman numerals and named for screen readers.
- **The navigation bar (D122):** above the spread, `← #005 Charmeleon` · a search box («Buscar en el libro» / "Search the book": name or number) · the filters (type, generation, category), which open the List view already filtered · `#007 Squirtle →`. On phones one row: previous, a search icon that opens the box and the filters, next.
- **Previous / next** in National Pokédex order, from the bar, keyboard ← →, and swipe on touch screens.
- **Every page has its own URL** (`/es/pokedex/charizard`), so the book never hides shareable links.

### Page turn (Proposal DP-5)

| Context | Animation |
| --- | --- |
| Desktop | The page **turns on the spine** in 3D (GSAP) |
| Phone | The page **slides** sideways, following the finger |
| Reduced motion | A **crossfade**, always |

### On a phone

One page at a time: two tabs, "I · Identidad" and "II · Ciencia", with swipe between Pokémon.

### The ARMAMENTARIUM (D99, D100, D110)

- **A book on the third shelf,** titled ARMAMENTARIUM (the Roman armoury) with "Objetos" / "Items" beside it. Roman libraries kept their books in cabinets (*armaria*), which the title recalls; the book itself opens like any other. Reached from the shelf, the global search and any link to an item. Mew presents it as part of the BIBLIOTHECA.
- **Chapters by category** (Poké Balls, medicine, held items, Mega Stones, evolution items and so on), in the thumb index. Berries are not here: they have the HERBARIUM.
- **The list** opens on items available in the current game, with "Ver todos" for every item (ARC-F09).
- **Item pages are book pages.** Battle items get a two-page spread: icon, names, category and description on the left; the current-game mark and their links (Mega form, the Pokémon it works for) on the right. Other items get a single page.
- Designed in M1.7 (section 14).

### The HERBARIUM (D111)

- **The book of plants,** titled HERBARIUM with "Bayas" / "Berries" beside it, after the herbals of the Roman era (Pliny's books on plants, Dioscorides's herbal). On the third shelf, beside the ARMAMENTARIUM.
- **Chapters by battle use** (a draft, settled when built): resistance (the berries that halve a super-effective hit), healing (HP), cures (status), pinch (a stat raised at low HP), retaliation (hurting or reacting to the attacker), and training and others.
- **Each berry is a two-page spread:** names, flavours, firmness and size on the left; battle effect, Natural Gift type and power, Fling and availability in the current game on the right. Availability is a fact on the page, not a bookmark.
- **Bookmarks:** the berry's functions (several where they apply) and, from Phase 3, "commonly used".
- **Opens on all berries.** Botanical illustration fits the book: line drawings in the ornament color, original, never copied from the games.
- Designed in M1.13 (section 14).

### The PANTHEON (D108, D109, D110)

- **A book on the third shelf,** titled PANTHEON, with "Legendarios y singulares" / "Legendaries and Mythicals" beside it. Reached from the shelf, the global search, the category bookmark on every entry and the glossary. Mew presents it, a Mythical among its own kind.
- **The temple to all the gods.** Rome took in gods from other peoples, so Pokémon of any mythology belong here; the dome can appear as the book's frontispiece, as ornament only.
- **Four chapters:** Legendary (with two parts, Sub-legendary and Restricted), Mythical, Ultra Beast and Paradox. The last two carry the line "No son legendarios, aunque a menudo se confunden con ellos" / "Not legendaries, though often taken for them".
- **Each chapter** opens with its short text and whether it is allowed in the current regulation (an allowed/not-allowed mark with words, never color alone); its pages list the members as small portraits that open their *Historia Naturalis* entries.
- **The category bookmark** (`ps-bookmark`) on every entry's codex page: "Legendario · Restringido", "Singular", "Ultraente", "Paradoja", linking to its chapter.
- Designed in M1.12 (section 14).

## 9. Layout and page templates (Proposal DP-6)

- **Grid:** 12 columns, maximum content width 1440 px, outer margin 48 px on desktop and 16 px on phones.
- **Spacing scale:** 4, 8, 12, 16, 24, 32, 48 px.
- **Corners:** 2 px (stone-cut, almost square). Arches are the only round shapes.
- **Breakpoints:** phone below 640 px, tablet 640–1024 px, desktop above 1024 px. Everything works from 360 px (X-07).

| Template | Used by | Structure |
| --- | --- | --- |
| **Entrance** | ATRIUM | Title, row of hall doors (arch, presenter, plinth, label, description, phase) |
| **Hall header** | Every hall | Presenter niche, Latin inscription, one or two lines of introduction, hall controls on the right |
| **Shelf** | BIBLIOTHECA | Hall header, bookcase with books and appendices, selected-book panel |
| **Book** | Every BIBLIOTHECA book: Pokédex entries, appendix pages, the ARMAMENTARIUM, HERBARIUM and PANTHEON (D110) | Two-page spread, thumb index, bookmarks, previous/next |
| **List** | Pokédex list, moves, abilities, items | Filters, sortable grid or table |
| **Tool** | LEGIO, ABACUS, ATHENAEUM, CIRCUS | Hall header, main work area (8 columns), analysis panels (4 columns); stacked on phones. In ABACUS the work area is the calculator in three columns and the panels sit below it (D153). In the CIRCUS the player is the main area, with the event panel and the two teams at the side and the row of replays and the top players below |
| **Stage** | COLOSSEUM | Full-width PixiJS stage with playback controls, the turn matrix and the turn history with its branches (Phase 4); laid out when Phase 4 is specified |

### ABACUS: the calculator and its field (D153)

Three columns: the attacker on the left, the defender on the right, the field in the middle, the result across the bottom of all three. The middle column, top to bottom: **whole field** (weather and terrain as short selects, Trick Room as a toggle), then **one side only**, each row an effect's name in the centre with a toggle on each side of it («◀ Viento Afín ▶» / "◀ Tailwind ▶"), each toggle belonging to the side it faces: Tailwind, Reflect, Light Screen, Aurora Veil, Helping Hand, Friend Guard. That is the short list, always visible and small enough to read at a glance. «Más» / "More" opens the rest in the same column, in the same two groups (whole field: Gravity, Magic Room, Wonder Room, Ruin abilities, auras; one side: Battery, Power Spot, Steely Spirit, Flower Gift, Protect, Stealth Rock, Spikes); closed, it reads «Más (2)» when two of them are on. A Ruin ability or aura that comes from the attacker or defender shows «de Chi-Yu» / "from Chi-Yu" beside it. Every state is shown by the toggle's position and a word, never by colour alone. On phones: attacker, field, defender stacked, the result fixed at the bottom.

### ABACUS: benchmarks and the optimizer (D127–D129)

Below the calculator (D153), a panel «Objetivos» / "Benchmarks": the list in priority order, each a plain line with its opponent («Aguantar Fuerza Lunar de Flutter Mane · ≥ 94 %»), editable and reorderable; «Añadir como objetivo» / "Add as benchmark" under every result. «Optimizar» / "Optimize" shows, in Metagross's order, the assumptions first, then the spread and nature, then each benchmark with its rolls, and the leftover points. When not all can be met, the met ones are ticked and each missing one says what it needs, in words and numbers. «Aplicar al miembro» / "Apply to member" asks first. «Copiar resultado» / "Copy result" sits beside every result. The member's spread reasons (D128) appear in LEGIO under its spread, one line each.

### ATHENAEUM: the path, formations and past regulations (D131–D133)

| How it works | What is used |
| --- | --- |
| «Empieza aquí» / "Start here": the learning path | Usage overview, with past regulations in its selector |
| Fundamentals | Common sets and roles |
| Formations | Trends |
| Glossary | Your team in the metagame |

The path's start shows its lessons in order and «Saltar a los fundamentos» / "Skip to the fundamentals". Each lesson ends with «Lección anterior» / «Siguiente lección» and «Lección 4 de 15»; a read lesson shows a small mark in the list, nothing more. A formation page ends with «Verlo en juego» / "See it played": its two or three sample games, each with its line and season (D149). A past regulation is labelled «Regulación anterior» / "Past regulation" wherever it is shown.

### AENIGMA: the games room (D143–D145)

The hall opens on **«Hoy» / "Today"**: Delphox and the day's puzzles as cards (Deduction, Who's That Pokémon?, PokéConexión, the mosaic, the riddle and the detective, as each game opens), each marked solved or not, with the streak; then **«Sin límite» / "Unlimited"**: the endless versions of the dailies, plus the Grand Quiz, Voltorb Flip, Higher or Lower, Pokédex Memory and the wall (D178, D179, D189). Each game is one calm screen: the board, the guessing input (keyboard first, with suggestions of Pokémon names), and the result with «Compartir» / "Share". Clues use a symbol and a colour (✓ match, ~ partial, ↑ ↓ higher or lower, · miss), never colour alone. The Grand Quiz is the only staged game: Delphox as host, the question, four answers, the ladder of rising difficulty and the three lifelines. No TV-show look-alikes.

**The Roman theme in the games (D180):** used where it comes naturally, as in the mosaic, and never forced; a game with nothing that fits gets a clean, plain screen.

**Voltorb Flip (D146, D180)** has its own board: **a wooden table** that matches Hisuian Voltorb, the 5×5 tiles carved in wood, the row and column clues engraved at the edges (points above, Voltorbs below, in numerals large enough to read at a glance). Flipped tiles show 1, 2 or 3 carved, or Hisuian Voltorb by its official artwork. Marks (Voltorb, 2, 3) are small engraved symbols in a tile's corners; a tile may carry several. Level, round coins and total coins sit above the board. **Mouse:** left click flips, right click marks a Voltorb; with «Marcas» / "Marks" on, left click marks 2 and right click 3, and the board's frame and the cursor change so the mode is never in doubt. Marks are only a guide: a marked tile still flips. **Shortcuts:** 2, 3 or V on the tile under the pointer. **Keyboard alone:** arrows to move, Enter to flip, 2, 3 and V to mark. **Touch:** four buttons (flip, Voltorb, 2, 3) choose what a tap does. With reduced motion the flip is a crossfade. Nothing copies the original's screens.

**Delphox's reading (D161)** is a conversation, not a form: Delphox beside her flames, her line in a dialogue box, the answers as three or four buttons below, and a quiet count of the questions (no score, no timer). The flames grow as the reading goes on; with reduced motion they stay still. The result: the nature in Cinzel with its battle effect in plain words, then one large portrait, the Pokémon the flames show (D180), with its one-line reason, «Usar como mi Pokémon» / "Use as my Pokémon" and «Repetir» / "Read again". Keyboard first; the answers are numbered.

**Pokémon Deduction (D181)** is a table that grows: the guessing input on top, one row per guess with the Pokémon's image and a cell per clue (Type 1, Type 2, Generation, Evolution stage, Height, Weight; Habitat when it applies), under fixed headings. Each cell shows the guessed Pokémon's value on green (✓), yellow (~) or red (·), with ↑ or ↓ on the numeric ones, so colour is never the only sign. In Unlimited, the mode (normal or hard) and the generations are chosen before the first guess; hard mode shows the guesses left, normal mode a quiet «Rendirse» / "Give up". On phones the headings stay visible and the row fits by using type icons and short values. Our own look: nothing copies Pokédle's.

**Who's That Pokémon? (D182)** gives the stage to one image: the black silhouette on a background of our own, the guessing input below. Solving it brings the colours back in one short reveal, the game's best moment (a plain crossfade with reduced motion). In hard mode the hidden part is covered, a window opens on the outline and widens after each miss, with the guesses left beside it. The silhouette stays black on a light panel in both themes, so it is always readable; its text alternative says only that a Pokémon is hidden.

**Higher or Lower (D183)** puts two Pokémon side by side with the question between them, in full words («¿La Defensa de Snorlax es mayor o menor que el Ataque de Gengar?»), and two large buttons, «Mayor» / "Higher" and «Menor» / "Lower" (arrow up and arrow down by keyboard). In Only Speed the words are «Más rápido» / "Faster" and «Más lento» / "Slower". The answer shows both values, then the second Pokémon moves to the first place (a crossfade with reduced motion). The run and the best run sit above; the mode is chosen before starting. Opened from the ATHENAEUM, a line says that only the current regulation's Pokémon appear and leads back to the page.

**PokéConexión (D184)** is a 4×4 board of Pokémon, each with its image and name. Clicking picks up to four; «Comprobar» / "Check" confirms and «Mezclar» / "Shuffle" rearranges. A solved group leaves the board and becomes a band above it with its name, its four Pokémon and its tier, written in words and shown by one to four pips as well as a colour of our own palette. Hard mode shows the mistakes left; normal mode a quiet «Rendirse» / "Give up". Fully playable by keyboard; on phones the board stays 4×4. Neither the colours nor the look of The New York Times' game are used.

**The mosaic (D185)** is the one game with a Roman look of its own: the pieces are tiles set in a mosaic floor of our design, the fixed one framed. Between tiles, each joint carries a small word or icon, «Tipo» / "Type" or «Generación» / "Generation". In normal mode the joint becomes a solid green line when right and a broken red one when wrong, so colour is never the only sign. Tiles are dragged, or picked with a click and placed with another; placing on an occupied spot swaps them; fully playable by keyboard. Hard mode has «Validar» / "Validate", active when the board is full, with the attempts left and the last count («9 de 12») beside it.

**The Grand Quiz (D186)**, the hall's staged game, shows the fifteen steps in three blocks at one side, with the marks at 5 and 10, and what is at stake in words beside the answers: «Si te retiras: 9 · Si fallas: 5» / "If you quit: 9 · If you miss: 5". «Retirarse» / "Quit" is always in sight. An answer is picked and then confirmed, so a slip never ends a run. The three lifelines sit together, dimmed once spent: Mew's seal, 50/50, and «Llama Embrujada» / "Mystical Fire", Delphox's flame that burns the question away (a crossfade with reduced motion). Leaving in the middle asks first, and says the run will end.

**The oracle's riddles (D187)** give the stage to the text: Delphox by her fire and the entry in large, quiet type, each hidden name a small flame with the text alternative «nombre oculto» / "hidden name". In normal mode, eight Pokémon with image and name below, in two rows of four; a miss is dimmed and crossed out. In hard mode, the guessing input with the guesses left. Solved, the flames give way to the name.

**Pokédex Memory (D188, D191)** opens on the collection of boxes of a generation, finished ones marked, with «Caja al azar» / "Random box"; a game is one box. It looks like a collection being completed: boxes of thirty, titled with their numbers (001–030), a landmark or a solved slot with its image, number and name, a gap with only its number, never a faded image. Choosing a gap opens the search list beside it; once filled, the next gap is selected, so a whole box can be done from the keyboard. A finished box gets a mark. Progress shows in words («43 de 151»).

**The games' search list (D188)** is the same everywhere: it opens under the input from the first letter, results in one column with image and name (name only in Who's That Pokémon?), arrows and Enter to choose, and the letters that match in bold.

**The detective (D189)** shows its clues as a short list, each a type icon with its name and multiplier in words and figures («×4 de Planta»), and two selectors for the answer, first and second type, the second with «Ninguno» / "None". A wrong answer is said in a line and dimmed below. Solved, each clue opens into its multiplication.

**The wall (D189)** is one question and its options on a calm screen. The side is always said first, in words and with an icon (a shield, «Defiende» / "Defend"; a sword, «Ataca» / "Attack"), since rounds are mixed. Options are large buttons: Pokémon with image, name and types when defending, type icons with names when attacking. The answer shows the multiplication of every option, the best one marked. Opened from the ATHENAEUM, a line says that only the current regulation's Pokémon appear and leads back to the page.

**Rules, hint and dailies, the same in every game (D190).** «Cómo se juega» / "How to play" and «Pista» / "Hint" sit together beside the title, with Delphox's portrait: the first opens a short panel (goal, controls, an example), shown by itself the first time; the second gives one line in her voice and is then dimmed; hard mode doesn't show it. A solved daily offers «Compartir» / "Share" and «Siguiente reto» / "Next daily"; after the last, a line says that all are done and when the next ones arrive, in the trainer's own time.

**Meeting the Pokémon (D192).** When a game ends, the Pokémon on the screen become links to their BIBLIOTHECA entries: each gains the site's usual link look on hover and focus, and one line says it, the same in every game: «Pulsa un Pokémon para conocerlo» / "Choose a Pokémon to learn about it". Nothing shows it during the game.

### ABACUS: the match board (D130)

A second view of ABACUS, «Tablero» / "Match board", built for speed: everything on one screen, keyboard first (Tab between the six fields, Enter to confirm, arrows across the board, Enter to open a pair, Esc to return), no page loads. Your six as rows, the opponent's six as columns; each cell shows the best attack each way as a range and KO chance, and an arrow for who moves first. The field bar sits above the board. Assumed values are marked «supuesto» / "assumed" with their source on hover or focus, never by colour alone. On phones the board becomes one list per member of your team, opened one at a time. «Guardar como equipo» / "Save as team" and «Hacer rival» / "Make rival" (D148); «Limpiar» / "Clear" ends the match. «Resumen» / "Summary" (D159) opens as a panel beside the board, or above the list on phones: the speed order of both teams with its Tailwind and Trick Room tabs, the quick knockouts each way, the two sides' doubles tools in two columns, and the unanswered Pokémon; each line highlights its pairs on the board. From Phase 6 the panel ends with «Informe de Noctowl» / "Noctowl's briefing", which opens the briefing in the ATHENAEUM; each point there has a link back to its calculation.

### LEGIO: the family tree, the formation and the game plan (D124–D126)

The editor keeps its Tool layout; three panels join the analysis:

- **Family tree** (D124): the team's versions in date order, each with its name and note, and its variants beside it. «Guardar versión» / "Save version", «Crear variante» / "Create variant", «Comparar» / "Compare", «Restaurar» / "Restore". The library shows a family as one group: the **core** members first, the flexible slots marked «flexible». A comparison is the six of each side by side, then each changed member, then the analysis differences as plain lines ("Debilidad compartida a Tierra: 3 → 1"), in words and numbers, never colour alone.
- **Formation** (D125, Phase 3): the label under the team name and its checklist, each premise ticked or not with the member that covers it, and a link to the fundamentals page. Plain names only (D59); *testudo* and *cuneus* are Falinks's words.
- **Game plan** (D126): «Aperturas» / "Openings", each a card with two leads, two in the back, when to use it and turn 1, and the four's facts below; «Enfrentamientos» / "Matchups", each a Pokémon or formation with its note and recommended opening.

### LEGIO: the library and the way back (D151, D152)

**The strip** (D151): beside the team name, a small link «Volver a [nombre]» / "Back to [name]" with the previous team's name, shown only when there is one; on phones it folds into the switch menu.

**The library** (D152): a toolbar on top with the search box, «Filtros» / "Filters" (tags, Pokémon, format, «Con avisos» / "With warnings", and from Phase 3 the formation) and «Ordenar» / "Sort"; active filters as removable chips with the count. Each team is a row (a card on phones): the six sprites, the name, its tags as text chips, the format, a «Activo» / "Active" or «Rival» mark, and, when there are any, the warning count with the warning icon. A family is grouped as D124 says. Tags are written in a field with suggestions, from the editor or the row's menu; «Gestionar etiquetas» / "Manage tags" renames or deletes a tag everywhere, after a confirmation that says how many teams it touches.

### LEGIO: the competitive filters (D150)

The Pokémon picker of a slot opens as a panel: the name search on top, «Filtros» / "Filters" below it, folded on phones. Six groups: «Velocidad base» / "Base Speed" (more or less than, and a number, a member or a Pokémon), «Aprende» / "Learns" (moves), «Habilidad» / "Ability" (one or more, with «cualquiera de estas» / "any of these" when there are several), «Tipo y resistencia» / "Type and resistance" (several types, each its own chip; a result that relies on an ability names it, D177), «Aporta» / "Provides" (Viento Afín / Tailwind, Espacio Raro / Trick Room, Frena al rival / Slows the opponent, Sorpresa / Fake Out, Intimidación / Intimidate, Redirección / Redirection, Ataque múltiple / Spread move, Prioridad / Priority; Spanish names checked against the official ones when built), «Tier de Smogon» / "Smogon tier" (a list and a tier, read «Permitido en NU» / "Allowed in NU"; each result shows its tier as a small plain label; one line of help says tiers come from Smogon's formats, whose rules differ from Champions). Active filters show as removable chips above the results, with the count. Pokémon with the same base Speed sit under a line «Misma velocidad base» / "Same base Speed". Each row of the defensive analysis, each missing essential and each member of the speed tiers carries a small «Buscar» / "Find" that opens the picker with its filter set, on the first empty slot, or asking which member to replace when the team is full. No scores, stars or "recommended" marks.

### LEGIO: «Sugerir equipo» (D176, Phase 3)

A button «Sugerir equipo» / "Suggest teammates" beside the team's empty slots, shown with one to five members. It opens the same picker panel on the first empty slot, with the team's open weaknesses and missing essentials as a line on top. Each partner is a row with its facts in words and icons, never colour alone: «Cubre» / "Covers" (types), «Repite» / "Repeats" (types), «Aporta» / "Provides" (essentials) and «Se usa con» / "Used with" (each member's sprite and its percentage, or «Sin datos de uso» / "No usage data"). «Ordenar por» / "Sort by" always names the fact in use. On phones each row becomes a card. No total, stars or "best" mark. From Phase 6, Falinks's directions sit above the list, each partner with «Aceptar» / "Accept" and «Descartar» / "Dismiss".

## 10. Components (`ui/`, D49)

Built on Angular CDK, styled with tokens, prefixed `ps-`. Pages use only these.

| Component | Purpose |
| --- | --- |
| `ps-button`, `ps-toggle-group` | Actions; segmented choices (Libros/Lista, format, stat system) |
| `ps-search` | Search field with results list (global and per hall) |
| `ps-type-badge` | Type name with its color (never color alone) |
| `ps-bookmark` | A label as a ribbon on the page edge with a short word ("Legendario · Restringido", "Resistencia"), linking to its chapter; used by every BIBLIOTHECA book (D110) |
| `ps-tier-badge` | Type tier letter (S to F) with an accessible label ("Rango de tipos: B"); its color supports the letter, never replaces it |
| `ps-stat-bar` | Labelled stat with value and bar |
| `ps-inscription` | Cinzel heading for halls, plinths and running heads |
| `ps-presenter` | Arch, artwork, plinth and dismissible introduction; clicking it opens the conversation (from Phase 2) |
| `ps-conversation` | The conversation box (SHL-F19, D195): presenter, name, subtitle, words and options; from Phase 6, the text field and the whole conversation |
| `ps-term` | A competitive term with its glossary definition on hover, focus or tap, a dotted underline in the text color, never color alone (X-16, D107) |
| `ps-pokemon-image` | Every Pokémon image: official image or the original fallback (a silhouette or type emblem drawn in the academy's line style), chosen by the image service (X-15) |
| `ps-theme-switch` | The Día/Noche switch in the header: Solrock or Lunatone as a pixel sprite for the current theme (whole-step scaling, pixelated rendering), a plain sun or moon when official images are off; spoken label and tooltip with the action and the Pokémon's name (SHL-F05, D113) |
| `ps-music-control` | Play or pause, volume and track name in the header; off by default (SHL-F09) |
| `ps-hall-door` | Entrance door (open or closed); a closed door carries its phase and Conkeldurr's line, and the door being built carries the crew (D115) |
| `ps-book`, `ps-book-page`, `ps-thumb-index` | The codex and its navigation |
| `ps-card` | Surfaces such as team slots and panels |
| `ps-team-strip` | The active team (X-12): six small sprites with the team name, a switch and an import action; compact on phones. Placed by the shell in the halls that use teams; exact placement decided when built (M2.9) |
| `ps-connections` | A hall's side menu of connections, live or dimmed with what each needs; one button on phones (SHL-F16, D193) |
| `ps-team-sheet` | The read-only team sheet (STR-F24): one card per member with image, types, item, ability, nature, spread, stats and moves, under the team name, author and notes; columns on wide screens, a print style without navigation. Built in M2.10 |
| `ps-notice` | Rule warnings and information (non-blocking, D27) |
| `ps-tabs`, `ps-dialog`, `ps-menu` | CDK-based tabs, dialogs, menus |
| `ps-roll-strip`, `ps-probability-bars` | ABACUS results (16 rolls, KO chances) |

## 11. Motion (Proposal DP-7)

**Character:** ceremonial and steady, like a heavy book or a procession. Nothing bounces or flashes.

| Animation | Description | Duration |
| --- | --- | --- |
| Hall entrance | Header fades in; presenter rises slightly into the niche | 400–600 ms |
| Conversation box (D195) | The box fades in with the presenter rising slightly; the hall dims and lights up with a short fade | 200–300 ms |
| Door hover / focus | Door lifts a few pixels; plinth border brightens | 150 ms |
| Page turn | See section 8 | 500–700 ms |
| Aegislash bookend | Shield Forme to Blade Forme and back when the ARMAMENTARIUM is taken (D117); a swap only with reduced motion | About 400 ms each way |
| Stat bars | Fill from zero on first view | 400 ms, staggered |
| Team analysis update | Changed values highlight briefly | 300 ms |
| Theme switch | Colors crossfade; Solrock and Lunatone swap with a short spin (a fade only with reduced motion) | 200 ms |

- Easing: smooth deceleration (GSAP `power2.out`); no elastic or bounce easings.
- Animate only `transform` and `opacity` for performance.
- **Reduced motion (D20):** every animation above becomes a fade under 200 ms or is skipped. Nothing essential depends on motion.

## 12. Accessibility (visual rules)

- Focus is always visible: a 2 px outline in `--color-accent` with a 2 px offset.
- Touch targets are at least 44 × 44 px.
- Type, warnings and status always use text or icons as well as color. Bars (HP, stats) always show their value; coverage cells show their multiplier (D78).
- Every new screen is checked with the browser's color-blindness simulation (protanopia, deuteranopia, tritanopia, achromatopsia).
- Effects never flash more than three times per second (X-13); sound is never essential (X-14).
- Inscriptions in Latin are real text (not images), so screen readers read them, followed by their plain meaning where needed (for example with an accessible label).
- Contrast and focus are checked by axe in both modes (architecture §11).

## 13. Effect on other documents

- **Module names:** M2 is the Pokédex (BIBLIOTHECA), M3 Teams (LEGIO), M4 Calculator and strategy (ABACUS, ATHENAEUM), M5 the **battle stage** (COLOSSEUM), formerly "Animation Lab". Feature IDs (`ARC-`, `STR-`, `CMP-`, `LAB-`) do not change.
- **Routes and folders** in the architecture use the English menu words: `/teams`, `/calculator`, `/strategy`, `/tournaments`, `/colosseum`, `/forum`, `/quiz`.
- **D5** (even Greek–museum blend) is superseded by **D58**.

## 14. Open items

| Item | Decide by | Notes |
| --- | --- | --- |
| Final palette (D63) | After the first real pages (Phase 0–1) | Travertino is provisional (D88) |
| Presenter swaps (D84) | Before each hall is built | Cast decided; any presenter may still change |
| Texture sources (Q29) | When textures are needed | Free-licensed only |
| The builders (D115) | M0.7 | The crew's scene at the door being built, how several Timburrs sit together, the place of Conkeldurr's line, the scene on phones |
| Theme switch (D113) | M0.6–M0.7 | The sprite's size and scale beside the header's fonts; whether the pixel style sits well with the academy; the place on phones |
| Bookcase and bookmarks (D110) | M1.5 | The three shelves, how a book is taken and opened, the bookmark ribbon; reused by every book; Aegislash's bookend and its Stance Change moment, and whether it shows on phones (D117) |
| ARMAMENTARIUM design (D99) | M1.7 | Its chapters and the item page as a book page (spread or single page) |
| PANTHEON design (D108) | M1.12 | Its four chapters, the allowed mark, the frontispiece, the category bookmark on the entry |
| HERBARIUM design (D111) | M1.13 | Its chapters, the berry spread, the bookmarks, the botanical line drawings |
| COLOSSEUM design | Phase 4 specification | Includes Three.js exploration (Q63); the setup's version or variant choice and "Restart with the current team" (D137); comparing two variants' branches turn by turn (D137); the battle summary at the end, result first, then the key moments as plain lines (D139), then «Claves del combate» under Incineroar's frame with «Ver en el Ateneo» and «Guardar en las notas del equipo» on each deciding Pokémon (D170, D172) |
| CIRCUS design | M3.9 | The player area, the team lists beside it, the replay row with round, players and watched marks, the «Finales del Mundial» playlist (D169) («Visto» / "Watched", undoable), the "Champion" label after a watched final (D134), the season calendar with «comprobado el [fecha]» (D136), Rillaboom's frame and the herald's notice; the racetrack imagery |
| ATHENAEUM design | M3.4–M3.5 | The two sides, what is used and how it works; the fundamentals page with its written part and live part; roles on usage pages; the glossary page; the learning path's start, lesson navigation and read marks (D131); formation pages (D132); the past-regulations selector (D133). The term tooltip (`ps-term`) is designed earlier, in M1.10 (D106, D107) |
| FORUM design | Phase 7 specification | Thread list, thread page, attachment cards, votes, report and moderation screens; Braviary's frame and the report conversation (D89, D90); the LEX FORI tablets, the ACTA and the appeal (D96); no visible ranks (D97); reply sorting «Mejores» / «Nuevas» (D140); the poll card with anonymous totals (D141); event threads with «Contiene resultados» / "Contains results", the replay card, and «Importar a mis equipos» / «Copiar como texto de Showdown» on every team (D142) |
| Your Pokémon (D160) | M1.11 | The picker's layout, the preview's scale, the expression strip, the fallback when official images are off |
| Delphox's reading (D161) | AENIGMA's specification (Phase 6) | The conversation screen, the flames, the result's portrait |
| The laurel (D162) | M1.14b | The wreath's drawing and size beside the name and on form tabs; how the wreaths sit: a row beside the name, or a column below it if three are too many for a row; the World Champion page's team row; the page on phones |
| Presenters as PMD portraits (Q103) | Phase 6 specification | Judged on a real chat; how it sits with the arch and plinth (DP-3) |
| The conversation box (D195) | M2.8c | The size of the artwork, and how wide presenters (Falinks, Metagross) fit; how dark the hall gets, in Día and in Noche; the single column on phones; how the subtitle looks under the name. Whether Delphox's reading (D161) uses the same box is seen when AENIGMA is built |
| Companion presenters | After the MVP | Optional; no longer needed to reach the assistant, which has the conversation box (D195) |

## 15. Decisions and proposals

### Approved (2026-11-06)

| ID | Decision |
| --- | --- |
| D58 | Visual identity: a Roman academy of natural science. Greek learning appears as content, not as a second style. Supersedes D5. |
| D59 | Naming: the menu uses plain names in the active language; halls carry Latin inscriptions. "Coliseo" is also its own menu label. |
| D60 | Hall map: ATRIUM, BIBLIOTHECA, LEGIO, ABACUS, ATHENAEUM, COLOSSEUM, AENIGMA (section 3). |
| D61 | The Pokédex is the *Historia Naturalis*: nine books plus appendices, read as a codex with thumb index and page turns; a List view is always available; scrolls are ornament only. |
| D62 | Themes are Día (light) and Noche (dark); the default follows the device; a manual choice is remembered; an optional mode follows the time of day. |
| D63 | Foro is the provisional palette; Pompeya, Mosaico and Púrpura imperial remain alternatives until real pages exist. (Renamed Travertino by D88.) |
| D64 | The battle stage is the COLOSSEUM (module M5, formerly "Animation Lab"); strategy and information halls outnumber spectacle. |

### Approved (2026-11-14)

| ID | Decision |
| --- | --- |
| D82 | Each hall's presenter is the AI assistant's voice in that hall (its *genius loci*); presenters are peers and can hand questions to each other. Details in Q82 (Phase 6). Supersedes the separate assistant figure (Q74). |

### Approved (2026-11-16)

| ID | Decision |
| --- | --- |
| D84 | Presenter cast (section 7): Arcanine, Mew, Falinks, Metagross, Noctowl, Incineroar, Delphox. Each fits its hall through lore or symbolism and has a personality that matches its function. Closes Q3. |
| D85 | The FORUM (menu Foro / Forum, route `/forum`), the community hall: Reddit-style topics, replies and votes, with attachments from the other halls (section 3). Presenter open (Q85), cast by D89. |
| D88 | The provisional palette Foro is renamed Travertino, with the same values (section 4). |
| D89 | FORUM presenter: Braviary, the *aquila* of SPQR, a proud guardian of the square with moderation as its role (section 7). Closes Q85. |
| D90 | In Phase 7 Braviary is the AI face of reporting and moderation; it proposes, a moderator confirms penalties, appeals go to a person (section 7). |
| D91 | Presenters are shown alive, in original color, each with a vivid personality of its own; no statue treatment for Braviary (section 7). Revises the image part of D89. |

### Approved (2026-11-19)

| ID | Decision |
| --- | --- |
| D94 | Every presenter has a personality; a responsibility only when it passes three tests (acts, owns a process, missed if removed). Responsibilities: Falinks inspects and fixes teams, Noctowl writes the metagame report, Incineroar coaches the battle, Delphox runs the quiz, Braviary moderates (D90). None for Arcanine, Mew and Metagross; their ways of answering are noted (section 7). |

### Approved (2026-11-20)

| ID | Decision |
| --- | --- |
| D96 | Roman civic life frames the FORUM: the rules as the LEX FORI in twelve tablets, appeals as *provocatio*, the public ACTA log, *suffragium* in texts only; real-world politics is off-topic (section 7). |
| D97 | Every user looks the same: trust levels are internal, with no badges, titles or ranks on posts or profiles (section 7). Revises D87 in visibility only. |

### Approved (2026-11-21)

| ID | Decision |
| --- | --- |
| D99 | The ARMAMENTARIUM: the BIBLIOTHECA's room for items, with cabinets by category; no menu entry and no presenter of its own (Mew presents it) (section 8). Revised by D110: a book, not a room. |
| D100 | Every item is shown: battle items with the full page, the rest with encyclopedic data; the list opens on items available in the current game (section 8). Revises D31. |

### Approved (2026-11-24 to 2026-12-03)

| ID | Decision |
| --- | --- |
| D102 | The CIRCUS (menu Torneos / Tournaments, route `/tournaments`), a Spectacle hall for watching official VGC competition, one page with no rooms (section 3). |
| D105 | CIRCUS presenter: Rillaboom, the herald (*praeco*), with announcing the big events as its responsibility from Phase 3. Presenters are not meant to be Roman (section 7). |
| D106 | The ATHENAEUM teaches as well as showing the metagame: menu Estrategia / Strategy, route `/strategy`, two sides (what is used, how it works); Noctowl as the patient teacher (sections 3, 7). Revises the label in D60. |
| D107 | Teaching content: fundamentals pages written once with a live part from data, roles on usage pages, a glossary with the `ps-term` tooltip from Phase 1 (sections 9, 10, 14). |
| D108 | The PANTHEON: the BIBLIOTHECA's room for Legendary, Mythical, Ultra Beast and Paradox Pokémon, a rotunda of niches; no menu entry and no presenter of its own (Mew presents it) (section 8). Revised by D110: a book, not a room. |
| D109 | Category labels: Legendary (Sub-legendary or Restricted), Mythical, Ultra Beast, Paradox, shown as bookmarks (sections 8, 10). |
| D110 | The BIBLIOTHECA is one bookcase of three shelves and every section is a book, opened the same way; labels are bookmarks (`ps-bookmark`). Revises the cabinets of D99, the item card and the PANTHEON's rotunda (section 8). |
| D111 | The HERBARIUM, the book of berries: chapters by battle use (draft), berry spreads, bookmarks for functions; opens on all berries (section 8). |
| D112 | Settings: a plain page at `/settings` from a gear icon at the right of the header; utility pages (Settings, About, not-found) stay plain, without inscription or presenter (section 3). |
| D113 | The theme switch shows Solrock (Día) or Lunatone (Noche) as pixel sprites for the current theme, with a plain sun and moon fallback (sections 3, 10, 11). Solgaleo and Lunala preferred if a way is found (P5). |
| D115 | The builders: Conkeldurr and his Timburrs work together at the door of the hall being built now; every closed door has Conkeldurr's line showing how close it is; no Gurdurr (section 3). |
| D116 | Which Pokémon the academy features: no clear other culture, a connection through role, a place for it (section 7). |
| D117 | Aegislash as the ARMAMENTARIUM's bookend, switching to Blade Forme when the book is taken (section 8). |
| D118 | The upcoming-generation page: shown only before a new generation releases, reached through an announcement at the ATRIUM; not a hall (section 7). |
| D119 | Gothitelle presents and announces the upcoming-generation page, with a draft personality; Rillaboom announces only competitive events (section 7). |
| D120 | The wax tablet: one line at the ATRIUM for the latest CIRCUS team left unsaved, framed by Arcanine, expiring after a week (section 3). |
| D121 | Your marks: the ribbon sewn into the spine, with an optional note; never a label tab (section 8). |
| D122 | The books' navigation bar: previous and next with number and name, a search box inside the book, the List view's filters (section 8). |
| D123 | Two books open: comparing two Pokémon, one page each, differences marked, no verdict (section 8). |
| D124 | A team's family tree: versions by hand, variants with a core, comparisons as plain lines (section 9). |
| D125 | Starting from a formation: a label and a checklist of premises; Latin formation words only in Falinks's voice (section 9). |
| D126 | The game plan: openings and matchups in LEGIO's editor; optional on the team sheet (section 9). |
| D127 | Benchmarks and the optimizer in ABACUS: assumptions first, met and missing benchmarks in words and numbers (section 9). |
| D128 | A spread's reasons as plain lines under the spread in LEGIO and on the team sheet (section 9). |
| D129 | "Copy result" beside every result, as the standard result line (section 9). |
| D130 | The match board: one keyboard-first screen, your six against the opponent's six, assumed values marked, one list per member on phones (section 9). |
| D131 | The learning path: start, lessons in order, skippable, read marks only (section 9). |
| D132 | Formation pages in the ATHENAEUM, from the same definition as LEGIO's (section 9). |
| D133 | Past regulations in the usage overview's selector, labelled as past (section 9). |
| D134 | The CIRCUS shows no winner; "Champion" beside a watched final's winning team; replays labelled by round and players (section 14). |
| D135 | Watched marks on replays, undoable (section 14). |
| D136 | The season calendar, each date "checked on" against the official calendar (section 14). |
| D137 | "Test in the Colosseum" in LEGIO's editor; restart and replay with another variant in the COLOSSEUM (section 14). |
| D138 | Rivals first in the setup; "Play this match" on the match board (section 14). |
| D139 | The battle summary: result, then up to five key moments (section 14). |
| D140 | Replies sorted by votes by default (section 14). |
| D141 | Polls with anonymous totals (section 14). |
| D142 | Event threads with a results warning, replay attachments, teams importable from posts (section 14). |
| D143 | AENIGMA as a games room: «Hoy» and «Sin límite» (section 9). |
| D144 | The five games, each one calm screen; the Grand Quiz staged with Delphox as host (section 9). |
| D145 | A spoiler-free share grid and streaks (section 9). |
| D146 | Voltorb Flip on a Roman wooden board with Hisuian Voltorb; readability first (section 9). |
| D147 | The COLOSSEUM is practice: you choose both sides' four and leads (section 14). |
| D148 | One rival, loaded by default; "Make rival" (section 9). |
| D149 | Sample games on formation pages, one line each (section 9). |
| D151 | «Volver a» the previous team in the strip (section 9). |
| D152 | The library's toolbar, rows with tags and warnings, and «Gestionar etiquetas» (section 9). |
| D150 | LEGIO's competitive filters in the picker, opened from the analyses with «Buscar» (section 9). |
| D153 | ABACUS in three columns with the field in the middle; paired toggles, the short list and «Más (n)»; panels below (section 9). |
| D157, D158 | The AI assistant is the project's distinguishing feature and comes in Phase 6, so the presenters' personalities and voices (section 7) are its voice; the FORUM's design waits for Phase 7, last and optional. |
| D159 | The matchup summary as a panel of the match board; Noctowl's matchup briefing in the ATHENAEUM, linked both ways (sections 7, 9). |
| D160, D161 | «Tu Pokémon» in Settings and the user's PMD portrait as pixel art (sections 3, 7); Delphox's reading as a conversation in AENIGMA (section 9). |
| D162 | The laurel on the entry's left page and on the winning form's tab, and the World Champion page after the spread (section 8). |
| D163 | A battle-only form and the form it comes from both carry the laurel (section 8). |
| D166 | Noctowl is shown shiny, the only shiny presenter and featured Pokémon; alive, never a statue (section 7). Amends D91 and DP-4's default. |
| D167 | The «Tier de Smogon» group in LEGIO's filter panel, each result labelled with its tier (section 9). |
| D169 | The World Champion page's «Ver la final» or plain «Sin vídeo oficial» (section 8); the CIRCUS's «Finales del Mundial» playlist joins the CIRCUS design review (M3.9). |
| D170 | «Claves del combate» after the battle summary, under Incineroar's frame, facts only, with «Ver en el Ateneo» (COLOSSEUM design, Phase 4 specification). |
| D172 | «Guardar en las notas del equipo» beside «Ver en el Ateneo» on each key of the battle; the note opens pre-filled for confirmation (COLOSSEUM design, Phase 4 specification). |
| D173 | The book of curiosities on the shelf of other books; Mew's lifeline as a sealed letter, then from Phase 6 a call through Delphox's fire with a visible timer; «Repasar respuestas» at the end of a Grand Quiz run (AENIGMA design, Phase 6 specification). |
| D174 | The games card and the reading card (AENIGMA and FORUM designs, Phase 7 specification): spoiler-free grids, streaks and best results, or a PMD portrait and its nature; designed with the FORUM's attachment cards. |
| D175 | The type laboratory (AENIGMA design, Phase 6 specification): type icons with names, never colour alone; guesses as rows of per-type marks like Deduction; the explanation as a short multiplication under each answer. |
| D176 | «Sugerir equipo» in LEGIO's picker: partners with their facts in rows, one named sort, no score (section 9); Falinks's directions above it from Phase 6 (section 7). |
| D177 | The «Habilidad» group and several resistances in LEGIO's filter panel; the ability a result relies on is named (section 9). |
| D178 | «Hoy» gains the type laboratory's detective; «Sin límite» holds every daily's endless version plus the games of its own (section 9). |
| D179 | «Hoy» gains the mosaic; «Sin límite» gains Higher or Lower and Pokédex Memory; the riddle is a Pokédex entry read by Delphox with the names hidden (section 9). Each game's screen is designed when it is detailed (Q109); links in the mosaic never shown by colour alone. |
| D180 | One portrait in the reading's result; Voltorb Flip's mouse scheme, marks and wooden board; the Roman theme never forced on a game (section 9); featured Pokémon never based on modern technology (section 7). |
| D181 | Pokémon Deduction as a growing table of clues, green, yellow and red each with a symbol, arrows on the numeric ones (section 9). |
| D182 | Who's That Pokémon?: one silhouette on stage, the reveal in colour, the growing window of hard mode (section 9). |
| D183 | Higher or Lower: two Pokémon, the question in full words, two buttons; its Only Speed version opened from the ATHENAEUM (section 9). |
| D184 | PokéConexión: a 4×4 board, solved groups as bands with their tier in words and pips (section 9); it takes Wordle's card in «Hoy». |
| D185 | The mosaic: tiles in a Roman floor, joints that name their link, solid green or broken red lines in normal mode, a «Validar» button in hard mode (section 9). |
| D186 | The Grand Quiz's stage: three blocks of steps, what quitting and missing would give, answers confirmed, the three lifelines (section 9). |
| D187 | The riddles: the entry on stage, names hidden by flames, eight options in normal mode, the guessing input in hard mode (section 9). |
| D188 | Pokédex Memory as boxes of thirty with landmarks and gaps; one search list for every game (section 9). |
| D189 | The detective as a list of clues and two type selectors, with no row-by-row comparison (revises D175's row); the wall with its side always said (section 9). |
| D190 | «Cómo se juega» and one «Pista» in every game, «Siguiente reto» after each daily; no mode chosen in dailies; no colour clue in Deduction (section 9). |
| D191 | Pokédex Memory opens on the collection of boxes, one box per game; PokéConexión's rules say that the four groups use all sixteen Pokémon (section 9). |
| D192 | Once a game ends, every Pokémon on the screen links to its entry, with one line saying so (section 9). |
| D193 | Side menu of connections on the right of each hall, live or dimmed with what they need; hall names in the top bar as the manual switch; «Limpiar la sala» in the hall header (sections 3, 10). |
| D194 | The presenter receives what a connection brings, in one or two sentences (section 7); in the conversation box since D195. |
| D195 | Talking to a presenter: the conversation box at the bottom of the hall, which dims only while the options or the whole conversation are open (section 7). |
| D196 | What each presenter's options say: never what the screen already makes obvious; five questions, one per discipline (section 7). |
| D197 | The presenters' subtitles, always with the article, and Gothitelle's and Conkeldurr's; Conkeldurr speaks in the conversation box; Noctowl is the owl of Minerva (sections 3 and 7). |

### Proposals awaiting approval

Each proposal is decided on a real page at a fixed review point in the roadmap (D67): DP-2, DP-6 and DP-7 in M0.4; DP-1 in M0.6; DP-3 and DP-4 in M0.7; DP-5 in M1.5.

| ID | Proposal | Section |
| --- | --- | --- |
| DP-1 | Navigation: top bar on desktop, "Salas" full-screen menu on phones, hall header and breadcrumb | 3 |
| DP-2 | Typography: Cinzel for inscriptions and names, Alegreya Sans for everything else; scale and rules | 5 |
| DP-3 | Presenter frame: the presenter, shown alive, under a Roman arch on an inscribed plinth, same in every hall | 7 |
| DP-4 | Official artwork shown in original color by default (Noctowl shiny, D166) | 7 |
| DP-5 | Page turn: on the spine (desktop), slide (phone), crossfade (reduced motion) | 8 |
| DP-6 | Layout: 12-column grid, spacing scale, 2 px corners, breakpoints, page templates | 9 |
| DP-7 | Motion: ceremonial character, durations and easing | 11 |
