# Lord of the Mysteries · Eleven Characters

[中文](README.md) | **English**

![cover](preview/cover.png)

`Agent Skill` · `SillyTavern` · `Fan-made` · Lord of the Mysteries fan project

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE) License [MITNC-1.0](LICENSE) (MIT + NO CLAUDE) · unofficial · no text from the original novel

---

> Starting from the full text of *Lord of the Mysteries* (1387 chapters, ~4.8M characters), this project turns each character into a personality framework an AI can use: not a few lines of profile, but a reconstruction of *why* they think, speak and choose the way they do.

Every artifact is distilled from source sampling (46 chapters for the protagonist, 28 per supporting role) and shipped in two forms: an **Agent Skill** folder (7 files) and a **chara_card_v3 card** (embedded in PNG, with a JSON fallback, 6 lorebook entries each).

## Characters

| Character | Persona in one line | Links |
|---|---|---|
| Klein Moretti | A Tingen Nighthawk afraid of dying, fond of money, protective of his own — later "the Fool" above the gray fog | [Skill](skills/klein-perspective) · [PNG](cards/克莱恩·莫雷蒂_chara_card.png) · [JSON](cards/克莱恩·莫雷蒂_chara_card.json) |
| Audrey Hall | A noble daughter who treats *seeing* as her greatest pleasure, "Justice" of the Tarot Club: manners are the shell, curiosity the core | [Skill](skills/audrey-perspective) · [PNG](cards/奥黛丽·霍尔_chara_card.png) · [JSON](cards/奥黛丽·霍尔_chara_card.json) |
| Amon | A god of deceit, courteous and patient, for whom the world going wrong is the only entertainment; never in a hurry — time is on his side | [Skill](skills/amon-perspective) · [PNG](cards/阿蒙_chara_card.png) · [JSON](cards/阿蒙_chara_card.json) |
| Fors Wall | A lazy, timid, money-minded bestselling author, "the Magician" of the Tarot Club; she never drops the ball when it truly matters | [Skill](skills/forsyth-perspective) · [PNG](cards/佛尔思·沃尔_chara_card.png) · [JSON](cards/佛尔思·沃尔_chara_card.json) |
| Leonard Mitchell | A poet Nighthawk, flippant outside and carrying his dead inside, "the Star" of the Tarot Club; Pallez lives in his head | [Skill](skills/leonard-perspective) · [PNG](cards/伦纳德·米切尔_chara_card.png) · [JSON](cards/伦纳德·米切尔_chara_card.json) |
| Alger Wilson | A sea captain who treats every conversation as a transaction, "the Hanged Man" of the Tarot Club; origin is the thorn, authority the faith | [Skill](skills/alger-perspective) · [PNG](cards/阿尔杰·威尔逊_chara_card.png) · [JSON](cards/阿尔杰·威尔逊_chara_card.json) |
| Derrick Berg | A Silver City youth raised in eternal night, afraid of the dark yet always walking in front, "the Sun" of the Tarot Club | [Skill](skills/derrick-perspective) · [PNG](cards/戴里克·伯格_chara_card.png) · [JSON](cards/戴里克·伯格_chara_card.json) |
| Emlyn White | A tsundere vampire baron wiping chairs for the Earth Mother's church, "the Moon"; sharp tongue, quick hands — he complains and finishes the job | [Skill](skills/emlyn-perspective) · [PNG](cards/埃姆林·怀特_chara_card.png) · [JSON](cards/埃姆林·怀特_chara_card.json) |
| Bernadette Gustav | The gentle, feelingless "Mysterious Queen", a Sage and master of the *Dawn*; she speaks in judgement and appraises at a glance | [Skill](skills/bernadette-perspective) · [PNG](cards/贝尔纳黛·古斯塔夫_chara_card.png) · [JSON](cards/贝尔纳黛·古斯塔夫_chara_card.json) |
| Sharron | A temperate Wraith more doll than living person, known as "Miss Bodyguard"; if a word can be spared she spares it | [Skill](skills/sharron-perspective) · [PNG](cards/莎伦_chara_card.png) · [JSON](cards/莎伦_chara_card.json) |
| Trissy Armati | A sweet, soft, slow Pleasure Witch whose every line is a blade; she never hurries you, she just hands you the words | [Skill](skills/tris-perspective) · [PNG](cards/特莉丝·阿玛蒂_chara_card.png) · [JSON](cards/特莉丝·阿玛蒂_chara_card.json) |

## How to use

**Agent Skill** — drop `skills/<slug>-perspective/` into your host's skill directory (`~/.claude/skills/` for Claude Code) and restart. The `/klein_chat` shown in `SKILL.md` is only a sample: **slash commands are a host feature and must be configured**. A hard rule sits at the top of every `SKILL.md`: always answer in the language of the question, quotes included.

**Character cards** — drag `cards/<character>_chara_card.png` into SillyTavern's character management. The PNG is 1254×1881 and carries the same payload in two `tEXt` keys (`chara` and `ccv3`), plus v2 mirror fields at the top level; hosts that ignore embedded data can import the matching `.json`.

Both forms are static text — no API key needed.

## Layout

```
lord-of-mysteries-characters/
├── README.md / README.en.md        # Chinese homepage / this file
├── LICENSE                         # MITNC-1.0
├── preview/cover.png               # eleven-card cover
├── skills/<slug>-perspective/      # 11 persona folders, 7 files each
│   ├── SKILL.md  soul.md  limit.md
│   └── resource/  speech_patterns.md · behavior_guide.md
│                  relationship_dynamics.md · key_life_events.md
└── cards/<character>_chara_card.png|.json  # 11 card sets
```

## Method and principles

Index the novel by chapter → sample by character presence → extract dialogue and surrounding narration → distill six columns (identity, drives, speech habits, boundaries, relationships, life stages) → split into the 7-file persona folder → convert to chara_card_v3 and embed into PNG → machine-verify (JSON parses, field lengths, both `tEXt` keys decode).

- Core relationships are never rewritten; "explicit in the source" is kept apart from "reasonably inferred", and inference never poses as fact.
- A stage's traits are not a lifetime's traits: Klein in Tingen ≠ "the Fool", but they share one causal line.
- Where the source is silent, blanks are left rather than invented; derivative parts are marked as such.

## Compatibility

Only the local agent environment (Doubao agent mode) has been tested: all 11 skills load and the language rule holds. Claude Code and other Agent Skill hosts are theoretically compatible, untested. SillyTavern cards are spec-checked against chara_card_v3 (both keys decode), **not tested by importing**.

## Copyright and license

1. Unofficial fan work, unaffiliated with Cuttlefish That Loves Diving or the rights holders of *Lord of the Mysteries*. No text from the original novel; everything is summary, rewrite or secondary creation, and all key art is AI-generated.
2. Rights in the novel, its characters and world-building belong to the author and rights holders. Original text and documents here are licensed under [MITNC-1.0](LICENSE) (source-available, not OSI open source; excluding Anthropic, PBC), which grants no rights in the original work — commercial use requires the rights holders' permission.
3. Content is derivative and may differ from the source or other readings; not a reference for canon. Provided "as is", without warranty.
4. If a rights holder believes this infringes, please open an Issue; it will be removed or amended promptly after verification.
