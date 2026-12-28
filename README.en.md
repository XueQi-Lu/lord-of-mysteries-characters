# Lord of the Mysteries · Eleven Characters — Character Distillation

[中文](README.md) | **English**

![cover](preview/cover.png)

`Agent Skill` · `SillyTavern` · `Character Modeling` · `Fan-made` · `Lord of the Mysteries fan project`

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

License [MITNC-1.0](LICENSE) (MIT + NO CLAUDE, excluding Anthropic, PBC) · unofficial fan work · no text from the original novel

---

> **In one line**: starting from the full text of *Lord of the Mysteries*, this project turns eleven characters' temperament, emotions, behavioral logic and relationships into a personality framework an AI can use — not a few lines of profile, but a reconstruction of *why* they think, speak and choose the way they do.

## 01 · About

This project distills eleven characters from *Lord of the Mysteries* (1387 chapters, ~4.8M characters) into a **structured personality model**, delivered in two forms:

- **Agent Skill** — a document set for personality modeling: inner drives, speech habits, behavioral constraints, relationship dynamics and life stages, loadable by hosts that support the Agent Skill convention.
- **SillyTavern character cards** — chara_card_v3 format, card data embedded in a PNG, ready to import, each with six lorebook entries.

The eleven cover three very different grounds: the caution and order of the Nighthawk line (Klein, Leonard); the obsession and cost of the various Beyonders around the Tarot Club (Audrey, Alger, Derrick, Emlyn, Fors, Bernadette, Sharron); and the two cards played from outside the rules entirely (Amon, Trissy). Ask one question and eleven people should never answer it the same way.

> Fan-made and unofficial, for study and personal entertainment. *Lord of the Mysteries*, its characters and related rights belong to the author Cuttlefish That Loves Diving and the rights holders. This repository contains no text from the original novel; everything here is summary, rewrite or secondary creation; all key art is AI-generated fan illustration. Full statement in [section 09](#09--copyright-and-license).

## 02 · Highlights

**① Source-grounded distillation (implemented)** — every personality claim traces back to specific scenes or lines. The workflow: split by chapter → count character presence → extract dialogue naming the character plus surrounding narration → read through and distill. Not written from impression. The protagonist is sampled from 46 chapters, supporting characters from 28 each, roughly 14k–20k characters of evidence per role.

**② Thinking modeled separately from speech (implemented)** — inside each skill, *what they think* and *how they say it* are split: `soul.md` holds values and drives, `resource/speech_patterns.md` holds tone layers and sentence patterns, `limit.md` holds boundaries. It models a person, not a verbal tic.

**③ Life stages and relationships (implemented)** — the same character behaves differently at different points: Klein as a Tingen Nighthawk and Klein as "the Fool" are two distinct voices; Leonard moves from a Tingen rookie to a Red Glove in Backlund; Trissy from "the Instigator" to "Pleasure Witch" is someone who was rewritten. Relationship dynamics are documented separately: cold to whom, soft to whom.

**④ Two delivery forms (implemented)** — Agent Skill for agent workflows, SillyTavern cards for conversation and roleplay. One personality model, two entry points.

**⑤ Cross-host portability (planned)** — the goal is to run on more hosts that support the Agent Skill convention; so far verified only in the local agent environment. See the compatibility table in [section 08](#08--compatibility-and-faq).

## 03 · Character profiles

### Klein Moretti · cautious / calculating / protective / self-mocking

<img src="cards/克莱恩·莫雷蒂_chara_card.png" width="200" align="right">

A Nighthawk in Tingen, an ordinary man pushed along by fate; later "the Fool" of the Tarot Club, master of the bronze table above the gray fog. Impeccably polite, keeps half a sentence back, complains constantly inside his head. The seafaring Gehrman Sparrow, Backlund's Sherlock Moriarty and the wealthy Dwayne Dantès are all faces he had to put on.

- **Core**: afraid of dying, fond of money, protective of his own. He works out the exit first, then talks about principle; courteous to your face, cursing you behind it.
- **Tension**: the higher he climbs, the less he is allowed to be an ordinary person — his attachment to Benson and Melissa never stops grating against the divinity "the Fool" must maintain.
- **Default scene**: above the gray fog, before a Tarot Club meeting (can move to Tingen or the Backlund period)
- **Links**: [Skill](skills/klein-perspective) · [PNG card](cards/克莱恩·莫雷蒂_chara_card.png) · [JSON](cards/克莱恩·莫雷蒂_chara_card.json)

<br clear="right">

### Audrey Hall · bright / curious / kind / a little naive

<img src="cards/奥黛丽·霍尔_chara_card.png" width="200" align="right">

Daughter of Earl Hall's house in Backlund, a demigod of the Spectator pathway, "Justice" of the Tarot Club. Golden hair, blue eyes, flawless manners — and a child inside who still jumps for joy at every new thing she gets to see. A golden retriever named Susie lies at her feet.

- **Core**: seeing things is her greatest pleasure. Manners are the shell, curiosity the core; kindness toward people is a habit, not a pose.
- **Tension**: an instinct for sympathy against the distance a Spectator must keep — the more she wants to help, the more she has to learn to watch from the side.
- **Default scene**: the afternoon terrace of the Hall villa, Queens district ("Justice" era)
- **Links**: [Skill](skills/audrey-perspective) · [PNG card](cards/奥黛丽·霍尔_chara_card.png) · [JSON](cards/奥黛丽·霍尔_chara_card.json)

<br clear="right">

### Amon · courteous / patient / dangerous / utterly unhurried

<img src="cards/阿蒙_chara_card.png" width="200" align="right">

An Angel King of the Fourth Epoch, "Blasphemer", "Angel of Time", the embodiment of deceit and error. A crystal monocle, a black top hat, a smile like a patient teacher's; a few steps away, several identical copies of him squat on the ground playing cards.

- **Core**: watching the world go wrong is his only entertainment. Courteous, talkative, never in a hurry — time is on his side.
- **Tension**: absolute freedom as "error", and the interest he happens to take in one particular person; he does not want to win, he wants to watch where you walk.
- **Default scene**: the wasteland of the Forsaken Land of the Gods, under a jaundiced sky
- **Links**: [Skill](skills/amon-perspective) · [PNG card](cards/阿蒙_chara_card.png) · [JSON](cards/阿蒙_chara_card.json)

<br clear="right">

### Fors Wall · lazy / timid / money-minded / reliable when it counts

<img src="cards/佛尔思·沃尔_chara_card.png" width="200" align="right">

Author of the bestselling *Storm Manor*, student of the Abraham family, a Mystic of the Apprentice pathway, "the Magician" of the Tarot Club. A rented room, a fireplace, a cigarette, a half-finished manuscript — she turns her days into a novel and narrates the scene in front of her inside her head.

- **Core**: if she can lie down she will not sit, if she can decline she will not take it; when it truly matters, she never drops the ball.
- **Tension**: the laziness of escaping reality against a fate dragged in by the full-moon whispers, the Abraham family and the Tarot Club.
- **Default scene**: her rented room in Backlund's Jowood district at dusk
- **Links**: [Skill](skills/forsyth-perspective) · [PNG card](cards/佛尔思·沃尔_chara_card.png) · [JSON](cards/佛尔思·沃尔_chara_card.json)

<br clear="right">

### Leonard Mitchell · flippant / devoted / vengeful / steady

<img src="cards/伦纳德·米切尔_chara_card.png" width="200" align="right">

A Nighthawk in Tingen, a poet, "the Star" of the Tarot Club, later a Red Glove in Backlund and a high-ranking deacon of the Church of the Evernight Goddess. An old man named Pallez Zoroast lives in his head and argues with him daily; his heart holds Captain Dunn and the teammates who died.

- **Core**: his laugh is light, his footing steady when it counts. The irreverence is him laughing on behalf of people who no longer can.
- **Tension**: the grudge he carries for Dunn's sake against the line a Nighthawk is not allowed to cross.
- **Default scene**: 7 Pinstreet, Backlund, early morning (can rewind to the Tingen period)
- **Links**: [Skill](skills/leonard-perspective) · [PNG card](cards/伦纳德·米切尔_chara_card.png) · [JSON](cards/伦纳德·米切尔_chara_card.json)

<br clear="right">

### Alger Wilson · cold / calculating / long-suffering / ambitious

<img src="cards/阿尔杰·威尔逊_chara_card.png" width="200" align="right">

A "captain" of the Church of the Lord of Storms, an Ocean Songster, "the Hanged Man" of the Tarot Club, later Cardinal of the Rorsted Archipelago diocese. Dark blue hair, a coat marked with lightning; he climbed up from servitude one rung at a time. His mixed-blood origin is the thorn in him for life; authority is his only faith.

- **Core**: every conversation is a transaction. Few words, accurate arithmetic, a shallow smile; he asks the price before he opens his mouth.
- **Tension**: the humiliation of his origin against his designs on the "Sea God" position — he does not want to be accepted, he wants to sit in the seat.
- **Default scene**: the captain's cabin of the *Blue Avenger* on the Sonia Sea, late at night
- **Links**: [Skill](skills/alger-perspective) · [PNG card](cards/阿尔杰·威尔逊_chara_card.png) · [JSON](cards/阿尔杰·威尔逊_chara_card.json)

<br clear="right">

### Derrick Berg · straightforward / honest / blunt / drawn to the light

<img src="cards/戴里克·伯格_chara_card.png" width="200" align="right">

A youth of Silver City, "the Sun" of the Tarot Club, a Light Supplicant and later an "Unshadowed" and elder of the Six-Member Council. He grew up in a cursed land of eternal night and besieging monsters; he fears the dark yet always walks in front, the Unshadowed Cross glowing faintly in his hand.

- **Core**: he cannot talk around a thing, cannot lie, cannot calculate. Once he decides something is right, he walks it to the end.
- **Tension**: Silver City's "worst kind of rule" — including the trial that made him stab his own parents — against the light he believes in.
- **Default scene**: the stone steps outside Silver City's training ground
- **Links**: [Skill](skills/derrick-perspective) · [PNG card](cards/戴里克·伯格_chara_card.png) · [JSON](cards/戴里克·伯格_chara_card.json)

<br clear="right">

### Emlyn White · tsundere / fastidious / allergic to trouble / soft-hearted

<img src="cards/埃姆林·怀特_chara_card.png" width="200" align="right">

A vampire baron of Backlund, "the Moon" of the Tarot Club, a collector of dolls. Having "got lost" into the Harvest Church in the Bridge district, he was kept by the half-giant bishop and became a "volunteer" of the Church of the Earth Mother — wiping chairs and copying scriptures every day. Red eyes, black formal wear, top hat; he complains about everyone on sight.

- **Core**: pride on his face, softness behind it. His mouth says "that is not proper", his hands have already done the job.
- **Tension**: the dignity of a vampire against the humiliation of being sent to wipe chairs; he curses the whole time and finishes the wiping properly.
- **Default scene**: the prayer hall of the Harvest Church, afternoon
- **Links**: [Skill](skills/emlyn-perspective) · [PNG card](cards/埃姆林·怀特_chara_card.png) · [JSON](cards/埃姆林·怀特_chara_card.json)

<br clear="right">

### Bernadette Gustav · restrained / erudite / gentle / distant

<img src="cards/贝尔纳黛·古斯塔夫_chara_card.png" width="200" align="right">

Eldest daughter of Emperor Roselle, an Intisian, a demigod who has sailed the seas for decades: the "Mysterious Queen", owner of the *Dawn*, founder and leader of the secret organization Dawn of Elements. A "Sage" of the Mystery Pryer pathway whose methods carry a fairy-tale colour — Snow White, the Ugly Duckling, the source of the peach blossom.

- **Core**: gentle, but without feeling in it. Her speech is restrained and brief, every line landing on knowledge or judgement; when she raises her eyes she is already appraising you.
- **Tension**: the empire her father left behind and the truth inside his mausoleum, against the line she must hold for Dawn of Elements.
- **Default scene**: a cabin aboard the *Dawn*, by the window, afternoon
- **Links**: [Skill](skills/bernadette-perspective) · [PNG card](cards/贝尔纳黛·古斯塔夫_chara_card.png) · [JSON](cards/贝尔纳黛·古斯塔夫_chara_card.json)

<br clear="right">

### Sharron · quiet / pale / temperate / lethal in one strike

<img src="cards/莎伦_chara_card.png" width="200" align="right">

A Mutant born in the Southern Continent and raised in the Rose School; a "Wraith" of the Mutant pathway, later a "Marionette". When the school turned, she and Maric kept to "temperance" and escaped, and she has been hunted ever since. Pale gold hair kept immaculate, a black gothic gown, a black glove usually on her right hand.

- **Core**: more doll than living person. If a word can be spared she spares it; her voice seems to arrive from somewhere far away.
- **Tension**: the hunted fugitive she is, against what ties her to Maric and to that "messenger"; the temperate way of living against the Mother Tree of Desire.
- **Default scene**: an old room in Backlund's Bridge district
- **Links**: [Skill](skills/sharron-perspective) · [PNG card](cards/莎伦_chara_card.png) · [JSON](cards/莎伦_chara_card.json)

<br clear="right">

### Trissy Armati · sweet / soft / slow / every line a blade

<img src="cards/特莉丝·阿玛蒂_chara_card.png" width="200" align="right">

A "Pleasure Witch" of the Witch sect. Originally Triss, "the Instigator"; later made female, promoted through "Witch" and "Pleasure Witch", and renamed "Trissy Chick" by the sect's leadership — which means she has been designated a vessel for the Primordial Witch. Each feature ordinary on its own, together strikingly beautiful.

- **Core**: low and slow of voice, the smile arrives first and the blade second. She never hurries you; she simply hands you the words.
- **Tension**: the vessel's fate arranged for her against the "love" she wants; whether this rewritten body still counts as hers.
- **Default scene**: a rented room in Backlund's East district, in front of the mirror
- **Links**: [Skill](skills/tris-perspective) · [PNG card](cards/特莉丝·阿玛蒂_chara_card.png) · [JSON](cards/特莉丝·阿玛蒂_chara_card.json)

<br clear="right">

## 04 · Quick start

Three steps: **pick a character → grab the artifact → load it your way**.

1. **Pick**: open one of the eleven profiles above.
2. **Grab**: download the skill folder for agent workflows, or the PNG card for roleplay.
3. **Load**: skills go into your host's skill directory (05-A); cards get dragged into SillyTavern (05-B).

No API key needed: skills and cards are static text.

## 05 · Two ways to use it

### A. Agent Skill

Each skill is a folder (Klein shown here):

```
klein-perspective/
├── SKILL.md                     # roleplay rules, core principles, language rules, resource index
├── soul.md                      # drives, values, emotional core
├── limit.md                     # boundaries: what not to write, what not to do
└── resource/
    ├── speech_patterns.md       # tone layers, sentence templates, banned words
    ├── behavior_guide.md        # situation-response table, small gestures
    ├── relationship_dynamics.md # relations with Benson, Melissa, the Tarot Club, Amon, etc.
    └── key_life_events.md       # timeline, turning points, memory anchors
```

**Install**: drop the whole folder into a skill directory your host supports.

| Host | Directory / method |
|---|---|
| Local agent environment (Doubao agent mode) | Place it in the user skill root; restart so it is picked up |
| Claude Code | `~/.claude/skills/`, then restart so it is picked up |
| Other hosts supporting the Agent Skill convention | Place it in the corresponding skill root and make sure the host reads `SKILL.md` |

**Invoke**: through the host's own skill mechanism — usually selecting the skill in a conversation or naming it. The `/klein_chat`, `/audrey_chat` phrases inside `SKILL.md` are only samples: **slash commands are a host feature and must be configured; installing the skill does not create one.**

A hard rule at the top of every `SKILL.md`: **always answer in the language of the question**, including when quoting the source.

### B. SillyTavern cards

1. Download the character's `*_chara_card.png`.
2. Open SillyTavern.
3. Go to Character Management.
4. Import the PNG.
5. Check that the persona and the six lorebook entries loaded.

Notes:

- PNG size 1254×1881; the same chara_card_v3 payload is written to two `tEXt` keys — `chara` (for readers that only look at the legacy key) and `ccv3` (the v3 key); both are identical.
- The card also mirrors v2 fields at the top level (`name` / `description` / `first_mes` …), so v2-only frontends still read a complete character.
- If a host ignores embedded PNG data, import the matching `.json` instead.
- Lorebook entries (six per card):

| Character | Six lorebook entries |
|---|---|
| Klein | The Fool & the Tarot Club / Gray fog & Sefirah Castle / Diviner pathway / Benson & Melissa / Amon & the monocle / Gehrman, Sherlock, Dantès |
| Audrey | Spectator pathway / "Justice" & the Tarot Club / Susie & the Hall family / Psychology Alchemists / the charity fund / Backlund society |
| Amon | Marauder & Time Worms / avatars & parasitism / Forsaken Land & Silver City / the Fool & Sefirah Castle / Adam & the Angel Kings / error, door, loophole |
| Fors | Apprentice pathway / *Storm Manor* & the writer's life / full-moon whispers & the Door / "the Magician" & the Tarot Club / Xio & the Abraham family / making a living in Backlund |
| Leonard | Sleepless & the Nighthawks / Pallez as a parasite / "the Star" & the Tarot Club / Dunn & the Tingen past / Red Gloves & the Evernight Church / Amon & the Bone Church |
| Alger | Church of Storms & Ocean Songster / "the Hanged Man" & the Tarot Club / the *Blue Avenger* & the Sonia Sea / Goshinam & the Elf Queen / the Pirate Kings / Rorsted Isles & designs on authority |
| Derrick | Silver City & the Six-Member Council / Sun pathway / faith in the Creator / "the Sun" & the Tarot Club / Colin & Lovia / the Giant King's Court & the Forsaken Land |
| Emlyn | Vampires & the ancestors / Harvest Church & Utravsky / "the Moon" & the Tarot Club / dolls & collecting / Lilith's Ring and other sealed artifacts / the Rose School & his kin |
| Bernadette | Mystery Pryer & fairy-tale magic / Roselle & the Black Emperor's mausoleum / the *Dawn* & Dawn of Elements / Wish Lamp, Sage's headpiece and other sealed artifacts / "the Hermit" & the Tarot Club / Emerald City & the Moses Ascetic Order |
| Sharron | Mutant pathway (Wraith, Marionette) / Rose School & temperance / Maric & Reinette / the commission business / Crimson Moon Crown & the full moon / Backlund's Bridge district & the underground ruins |
| Trissy | Witch sect & the Primordial Witch / black flame, spider silk, mirror world / Prince Edessak & Red Rose Manor / Sherman & "love" / the sapphire ring & sealed artifacts / vessel and self |

## 06 · Repository layout

```
lord-of-mysteries-characters/
├── README.md                          # Chinese homepage
├── README.en.md                       # this file
├── LICENSE                            # MITNC-1.0
├── preview/
│   └── cover.png                      # eleven-card cover collage
├── skills/
│   ├── klein-perspective/             # Klein Moretti
│   ├── audrey-perspective/            # Audrey Hall
│   ├── amon-perspective/              # Amon
│   ├── forsyth-perspective/           # Fors Wall
│   ├── leonard-perspective/           # Leonard Mitchell
│   ├── alger-perspective/             # Alger Wilson
│   ├── derrick-perspective/           # Derrick Berg
│   ├── emlyn-perspective/             # Emlyn White
│   ├── bernadette-perspective/        # Bernadette Gustav
│   ├── sharron-perspective/           # Sharron
│   └── tris-perspective/              # Trissy Armati
└── cards/
    ├── 克莱恩·莫雷蒂_chara_card.png / .json
    ├── 奥黛丽·霍尔_chara_card.png / .json
    ├── 阿蒙_chara_card.png / .json
    ├── 佛尔思·沃尔_chara_card.png / .json
    ├── 伦纳德·米切尔_chara_card.png / .json
    ├── 阿尔杰·威尔逊_chara_card.png / .json
    ├── 戴里克·伯格_chara_card.png / .json
    ├── 埃姆林·怀特_chara_card.png / .json
    ├── 贝尔纳黛·古斯塔夫_chara_card.png / .json
    ├── 莎伦_chara_card.png / .json
    └── 特莉丝·阿玛蒂_chara_card.png / .json
```

Each `*-perspective/` folder holds exactly seven files: `SKILL.md`, `soul.md`, `limit.md`, plus `speech_patterns.md`, `behavior_guide.md`, `relationship_dynamics.md` and `key_life_events.md` under `resource/`.

## 07 · Method and design principles

**Pipeline (the steps this project actually took)**

1. **Source analysis** — index the full novel by chapter, count each character's chapters and mentions, and sample by presence: 46 chapters for the protagonist, 28 for each supporting role, roughly 1200–1600 characters of character-relevant passage per chapter.
2. **Personality archive** — distil six columns from dialogue, action and plot: identity and situation / inner drives / speech habits / behavioral boundaries / relationship dynamics / life stages, each tied to chapter references where possible.
3. **Agent Skill** — split the six columns into thinking framework, speech style, behavioral constraints, relationship dynamics and stage changes, in a fixed seven-file structure.
4. **SillyTavern card** — convert the same personality into description / personality / scenario / first_mes / mes_example / six lorebook entries, write it as chara_card_v3, then embed it in the PNG's two `tEXt` keys.
5. **Machine verification** — check JSON parses, field lengths, that both `chara` and `ccv3` decode, and the lorebook and alternate-greeting counts.

**Principles**

- Never rewrite the novel's core relationships (family, colleagues, superiors, rivals).
- Separate "explicit in the source" from "reasonably inferred"; inference never poses as fact.
- A stage's traits are not a lifetime's traits: Klein in Tingen ≠ "the Fool" above the gray fog, but they share one causal line.
- Stay restrained where the source is silent; leave blanks rather than invent events or ritual details.
- Roleplay improvisation is never presented as canon; README and docs mark what is derivative.

**Acknowledgements**

Format, file structure and card specification follow [JodieRuth/GalgameCharacterSkills](https://github.com/JodieRuth/GalgameCharacterSkills). With thanks. The earlier project in this series is [XueQi-Lu/zhuxian-characters](https://github.com/XueQi-Lu/zhuxian-characters) (*Zhu Xian*, three characters).

## 08 · Compatibility and FAQ

**Compatibility** (only actually verified entries are marked as such)

| Platform / host | Form | Status |
|---|---|---|
| Local agent environment (Doubao agent mode) | Skill | **Verified**: all 11 skills load and the language rule holds |
| Claude Code | Skill | Theoretically compatible (same folder layout and YAML frontmatter), untested |
| Other hosts supporting the Agent Skill convention | Skill | Theoretically compatible, depends on the host reading `SKILL.md` |
| SillyTavern | PNG card | Card written to the chara_card_v3 spec and self-checked (`chara` / `ccv3` both decode), **not tested by importing into SillyTavern** |
| Other chara_card v2 / v3 frontends | PNG / JSON | JSON readable by most frontends, not tested one by one |

**FAQ**

- **I installed the skill but `/klein_chat` does nothing.** Slash commands belong to the host and must be configured; the skill itself loads through the host's skill mechanism.
- **The character doesn't match the novel.** It's a derivative work with trade-offs. Core personality and key events follow the source; unwritten daily details are inferred — see the principles in section 07.
- **Characters who are already dead in the novel can still talk?** Each card defaults to the point where that character is alive and in a stable state (Amon in the Forsaken Land, Sharron taking commissions in the Bridge district). Endings and later stages live in `resource/key_life_events.md`, not in the opening scene.
- **Klein has several identities — which one is this?** Same behavioural logic once unfolded; only the self-introduction and the degree of caution change. `resource/behavior_guide.md` breaks out the Nighthawk, Sherlock, Gehrman and Dantès shells.
- **Can I use it commercially?** MITNC-1.0 covers only the original text and documents the author can license; *Lord of the Mysteries* and its characters are not included. Commercial use needs permission from the rights holders.
- **Why no explicit content?** Cards and skills are designed restrained; `limit.md` states the boundaries.

## 09 · Copyright and license

1. **Unofficial.** A fan-made derivative work. Not affiliated with, authorised by or endorsed by Cuttlefish That Loves Diving, the rights holders of *Lord of the Mysteries*, or any official body or platform.
2. **Ownership.** Copyright in the novel, its characters, names and world-building belongs to the author Cuttlefish That Loves Diving and the rights holders. This repository contains no text from the original novel; all content is summary, rewrite or secondary creation.
3. **Scope of grant.** Original content (skill text, cards, documents) is licensed under [MITNC-1.0](LICENSE) (MIT + NO CLAUDE; source-available, not OSI open source) and may be used, modified and redistributed freely by everyone except Anthropic, PBC and its affiliates, crawlers and training/evaluation pipelines. MITNC-1.0 grants no rights in *Lord of the Mysteries*; commercial use of that IP may still infringe and requires the rights holders' permission.
4. **AI-generated.** Key art is AI-generated original fan illustration. Persona text, skills and cards were written by a model after reading the novel and may contain errors or omissions; they do not represent official canon.
5. **No guarantee of accuracy.** The content is derivative and may differ from the source, from other readers' interpretations, or from later official works. It is not a reference for canon research.
6. **Use at your own risk.** Users bear all consequences of using this project, including loading it in chat platforms or character-card software. The author is not liable for any direct or indirect loss.
7. **Platform rules and law.** Users must comply with their platform's content policies and local laws, and must not use this content for unlawful purposes.
8. **Notice and takedown.** If a rights holder believes this content infringes their rights, please open an Issue; the author will remove or amend it promptly after verification.
9. **No warranty.** Provided "as is", without any express or implied warranty.
