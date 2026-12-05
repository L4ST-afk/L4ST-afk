# L4ST-afk · Agent Skill Toolkit

[简体中文](README.md) · English

> East Dong'ou tales, between form and vessel; no trust in oral promises, only verifiable artifacts on record.
> *From Dong'ou wind and craft to deterministic agent harnesses — no self-reported success, only verifiable artifacts.*

A modular toolkit built around **agent engineering, deterministic delivery, and Eastern medium aesthetics**. Every tool takes its name from a southern Zhejiang place or an old book, and carries a cover inscription in a painting medium of its own; underneath, all of them obey one cold set of rules: **measure before changing, offline hard gates, no black-box runs, isolated work areas, and exit codes you can verify.**

> **In one line**: Eight open-sourced agent engineering skills plus one index — each with criteria, gates, and a cover.
> **When you need it**: You want a ready-made piece you can install, connect, read, or run — pick one here by purpose.
> **Start here**: The "By Purpose" table below; to get something running first, start with Viola Somnians.

---

## How to Read This Page

- **Just want to know what this is**: Read the overview table below — one row per project, one column for role, one for status. Eight open-sourced, two pending release.
- **Want to use one**: Jump to its section. Each section has four bullets — what it is, how to use it, hard gates, medium.
- **Want to know how the projects work together**: Read "Connected Tone Shifts" — when several are present, each adapts to its neighbours; the rule table lives upstream, not on this page.
- **Want to know why this calls itself an engineering baseline**: Read the last two sections, "Shared Invariants" and "Enhancement & Degradation".

---

## By Purpose

| I want to… | Go to |
| :--- | :--- |
| Get something running and see whether it is useful | Viola Somnians → `pipx install somnians && somnians demo` (offline, 30 s) |
| Audit my own engineering, or write a gate first | Zojuta Lite → `INDEX.md`, find by volume, do not read from page one |
| Let an agent run a series of changes overnight | Aurora (beta) → first run a full chain in a scratch repo |
| Turn one manuscript into a web page and an editable PPTX | Lesciotia → "three shells" in `SKILL.md` |
| Fix spacing between Chinese and Latin text | Rassarpa → four measured readings |
| Let an agent design an interface | Vudgio → command table in `SKILL.md` |
| Give an agent a speaking persona | Gesaine → bone / flesh / voice / hand, four layers |
| Diagnose a bug nobody can explain | Deducere → four questions, three ledgers |

## Open Source

| Title | Latin name / repository | Allusion and medium | Role | Status |
| :--- | :--- | :--- | :--- | :--- |
| **禅院塔・籁** | [*Zojuta Lite*](https://github.com/L4ST-afk/zojuta-lite) | East Pagoda on Jiangxin Island · ink-wash banyan | **Criteria snapshot**: 17 volumes, 460 machine-checkable questions of the form "did I violate something this time?" | Readable · CC BY 4.0 |
| **浮龟** | [*Vudgio*](https://github.com/L4ST-afk/vudgio) | Luofu turtle · scale-grid stone | **Interface design, end to end**: direction → comparisons → screens → imagery → motion → blind-review delivery | Connectable · MIT |
| **罗蛇** | [*Rassarpa*](https://github.com/L4ST-afk/rassarpa) | Luofu snake · winding with joints | **CJK–Latin typesetting rules and engine**: four spacing classes, punctuation squeeze, font-fallback red lines | Connectable · MIT |
| **蝶花半梦** | [*Viola Somnians*](https://github.com/L4ST-afk/somnians) | Butterfly on a flower · torn-paper collage watercolour | **Memory-store deduplication and safe merge**: pairwise re-judgement of synonym candidates, single-transaction soft delete, batch rollback with records | Installable · MIT |
| **来雪亭** | [*Lesciotia*](https://github.com/L4ST-afk/lesciotia) | Laixue Pavilion on Jiangxin Island · new woodblock snow scene | **Dual-output presentation engine**: one source, a self-contained HTML deck and a natively editable PPTX, fully offline | Connectable · MIT |
| **对鸟** | [*Deducere*](https://github.com/L4ST-afk/deducere) | "Dui Niao" from Yueqing · four engraved-gold bird plaques | **Evidence-chain root-cause locating**: four questions, three ledgers, red-before-green hard gate, 30 criteria | Readable · MIT |
| **天明渡** | [*Aurora*](https://github.com/L4ST-afk/aurora) | Wenzhou Maheng → Shanghai Shiliupu · copperplate night passage | **Cross-session long-run workbench**: implement / test / two independent reviews inside a worktree, stop at `ready_to_commit` for signature | Runnable · Apache-2.0 · **beta** |
| **竹青** | [*Gesaine*](https://github.com/L4ST-afk/gesaine) | Black-feathered bird under the eaves · iridescent ink plumage | **Speaking-persona criteria card**: clear-eyed detachment, protects without holding on, leaves the door open | Connectable · MIT |
| **照月桥** | *Cieyogium* (pending) | Moon over the river · constructivist moon-arch bridge | **Visual asset reverse-engineering and reuse**: break a finished image into a reusable JSON moon-score, then compose structured image prompts by intent | Pending |
| **教狮** | *Quosinus* (pending) | Wind-lion shield · two girls facing each other in a dusk corridor | **Learning-process orchestration**: set goals, probe level, teach in steps with immediate feedback, resume precisely after interruption | Pending |

**Four entry tiers**: **Installable** means one command produces readings after installation; **Connectable** means drop the whole directory into an agent's skills; **Readable** means pure documents and criteria; **Runnable** means you bring your own repository and credentials. For the first thing you can actually run, start with Viola Somnians.

**How to read the status column (one rule only)**: `entry tier · license`. Maturity is appended only when a project is **not** stable — currently only Aurora is marked `beta`; anything unmarked follows its latest released version in `CHANGELOG`. **Version numbers live inside the repository only** — the status line at the top of a repo's `README` and its GitHub About carry the same string, with the in-repo `VERSION` as the single source of truth; this page carries no version number, so there is one less copy to keep in sync.

**Enhancement status on this page (say what is missing)**: the overview table and all sections are plain Markdown; clone and read, works offline. Cover images are enabled (`assets/` has all ten, one per project name; the two pending projects have no remote repository yet, their images are filed here first). `Enhancement not enabled: no badges` — every repo already runs self-checks inside itself (`selfcheck.yml` / `tests.yml` / `docs.yml`), but a badge breaks the moment a repo or branch is renamed, so this page keeps plain text, no empty-shell badges, and no automatic table of contents. `Enhancement not enabled: no generator script` — the overview table is maintained by hand and does not fetch stars or update dates. ⛔ No empty-shell badges on this page.

---

## 禅院塔・籁 · Zojuta Lite

<img src="assets/zojuta-lite.jpg" alt="禅院塔・籁 — seven-storey hollow ink-wash brick pagoda with an old banyan crowning its top" width="640">

**A set of criteria you can use to audit your own engineering. It does not give you answers; it gives you the questions you should ask.**

[github.com/L4ST-afk/zojuta-lite](https://github.com/L4ST-afk/zojuta-lite) · CC BY 4.0

- **What it is**: a criteria snapshot — the 2026-11-24 snapshot, supplemented through 2026-12-05, 17 volumes, 460 items. Each item answers one question: "did I violate something this time?"
- **How to use it**: do not read from the beginning. Go by the work in front of you — just wrote a gate → `02b`; reconciling accounts → `01b`; accepting a delivery → `06`.
- **Boundary**: the main library is not open source. The runtime layer (gate implementations, self-check scripts, directory governance, release process) is not in this repository.
- **Medium**: East Pagoda on Jiangxin Island. Built in the tenth year of Xiantong in the Tang dynasty; its corridors were removed and the body left hollow; a banyan at the top takes no soil, its roots hang down the pagoda's belly and its shade becomes the crown.

## 浮龟 · Vudgio

<img src="assets/vudgio.jpg" alt="浮龟 Vudgio — Luofu turtle symbol, scale-grid stone" width="640">

**An interface-design skill for AI agents: set direction → produce screens → review the results → deliver.**

[github.com/L4ST-afk/vudgio](https://github.com/L4ST-afk/vudgio)

- **What it is**: an end-to-end interface-design skill. Not a component library, but a procedure that starts from "what should this feel like" and ends with "a deliverable that passes blind review".
- **How to use it**: first fix direction and comparison drafts, then write the interface, add imagery and motion, and finally review the captured screens. References load on demand.
- **Hard gates**: contrast, glyph advance width, token generation, reference authorisation, CI coverage — all runnable offline.
- **Medium**: the Luofu turtle, a scale-grid stone. Thirteen cells on its shell, one criterion per cell.

## 罗蛇 · Rassarpa

<img src="assets/rassarpa.jpg" alt="Rassarpa — Luofu snake symbol, winding with joints" width="640">

**Rules and execution for mixed Chinese–Latin typesetting: four spacing classes, punctuation squeeze, line-break avoidance.**

[github.com/L4ST-afk/rassarpa](https://github.com/L4ST-afk/rassarpa)

- **What it is**: a rule set and tooling for mixing Chinese with Latin letters and digits. It turns "this looks wrong" into numbers you can measure.
- **How to use it**: look up the rule in the criteria volume, then use the scripts under `tools/` to measure actual readings (including `text-autospace` measurements).
- **Hard gates**: eight claims C1–C8, each carrying an evidence tier (measured / engine report / implementation constraint) and an expiry condition; letter spacing, squeeze and line breaking are each recomputable.
- **Medium**: the Luofu snake, winding with joints. The snake moves in segments, and each joint is a gap.

## 蝶花半梦 · Viola Somnians

<img src="assets/somnians.jpg" alt="蝶花半梦 — butterfly on a flower, torn-paper collage watercolour" width="640">

**Agent memory deduplication: scan for near-duplicates, judge pairwise, soft-delete in one transaction, roll back by batch.**

[github.com/L4ST-afk/somnians](https://github.com/L4ST-afk/somnians)

- **What it is**: "nightly deduplication" for an existing memory store. It finds synonym candidates, has them re-judged across seats, and soft-deletes into the store only after a human signs off.
- **How to use it**: the `somnians` CLI, a Python package; install with `pip` or run from source. Batches can be rolled back; original fragments are untouched.
- **Hard gates**: single-transaction writes; `merge_map` / `change_log` / `events` three tables share the batch number; one SQL line rolls back a whole batch.
- **Boundary**: the mechanism is triggered manually; the sync timer and the adoption-rate ledger are not built.
- **Medium**: a butterfly on a flower, torn-paper collage watercolour. It borrows the two meanings of the flower juice in *A Midsummer Night's Dream* — the ass's head and the antidote — not its field design.

## 来雪亭 · Lesciotia

<img src="assets/lesciotia.jpg" alt="来雪亭 Lesciotia — Laixue Pavilion on Jiangxin Island, new woodblock snow scene" width="640">

**One spec, two outputs: a single-file HTML deck and an editable native PPTX.**

[github.com/L4ST-afk/lesciotia](https://github.com/L4ST-afk/lesciotia)

- **What it is**: a dual-output presentation engine. From one content source it produces a zero-dependency, self-contained HTML deck on one side, and a native PPTX you can really edit in PowerPoint on the other.
- **How to use it**: write the content to the spec, run the generator, get both outputs. Fully offline, no network.
- **Scale**: 17 frame families, 13 tile works, 5 full volumes.
- **Medium**: Laixue Pavilion on Jiangxin Island, a new woodblock snow scene. The pavilion has frames and tiles; one volume, one structure.

## 对鸟 · Deducere

<img src="assets/deducere.jpg" alt="对鸟 Deducere — four separated engraved-gold bird plaques on dark green felt, facing each other, eyes set with emerald, white diamond, ruby and sapphire, interspersed with trade beads" width="640">

**Evidence-chain root-cause locating: four questions and three ledgers. Only red-before-green earns the words "fixed".**

[github.com/L4ST-afk/deducere](https://github.com/L4ST-afk/deducere) · MIT

- **What it is**: a troubleshooting and fault-attribution skill. Four questions you can re-enter (identify the symptom / follow the chain / verify the truth / clean the traces) plus three ledgers that cannot replace one another (process / result / evidence). It separates "guessing and changing things" from "actually fixing it".
- **How to use it**: first pin the bug with one command that must go red, then list falsifiable hypotheses, locate with a single probe, and finally fix at the source, remove the probe and prevent recurrence. The 30 criteria (J1–J30) live in one place: `references/判据表.md`.
- **Hard gates**: `verify_red_green.py` requires the same command to fail first and pass later; `check_clean.py` checks for leftover traces; 24 unit tests plus an offline self-check, zero third-party dependencies.
- **Medium**: the Yueqing folk song "Dui Niao", one question and one answer; four birds paired with four treasures — kingfisher with emerald, white dove with white diamond, pheasant with ruby, long-tailed bird with sapphire. The cover borrows the layout of Moche engraved-gold bird plaques and trade beads.

---

## 天明渡 · Aurora

<img src="assets/aurora.jpg" alt="天明渡 Aurora — copperplate nautical print: a red moon and gold star rays in a nebular night sky, the white-painted passenger ship Minzhu flying a red flag across an ink-blue sea, a giant AURORA and 天明渡 shining underwater, a four-line poem at lower right" width="640">

**Cross-session long-night execution: keep working through the night, stop at dawn and wait for your signature.**

[github.com/L4ST-afk/aurora](https://github.com/L4ST-afk/aurora) · **beta (known defects, not stable)**

- **What it is**: a recoverable executor for controlled engineering tasks. One card, one job: implement, build and test inside a temporary worktree, then have two or three independent reviewers verify the acceptance result and the code separately. When it passes, it stops at `ready_to_commit`; only after signature does it commit and land into the local main tree.
- **How to use it**: write the card's acceptance commands → `aurora run --task <id>`; if it gets stuck, `--resume` continues, reusing only verified implementation, while build / test / goal / review / signature all run again. ⛔ No automatic commit, no push, no remote merge.
- **Hard gates**: exit-code evidence, path allowlists, chamber boundaries and budget ceilings are all judged offline; `selftest.py` runs a full self-check with zero third-party dependencies.
- **Status (plainly)**: **beta** — the main chain runs; edge cases are still being closed out: sparse checkout, and preemption between multiple night runs on one machine. When an entire review channel is unavailable, the receipt reports it separately as `review_unavailable` (quota exhausted / 403 paywall); the remedy is switching seats or waiting for the reset, ⛔ not treating the artifact as unqualified. ⛔ Do not treat it as stable; before pointing it at a real repository, run a full chain in a scratch repo.
- **Medium**: the old coastal route of eastern Zhejiang. The passenger ship Minzhu weighs anchor at Maheng, Wenzhou in the afternoon, leaves the Ou River mouth, crosses the night fog of the Zhoushan archipelago — 316 li — and berths at Shiliupu, Shanghai at dawn. The cover takes the ink blue and gold lines of a copperplate night passage.

---

## 竹青 · Gesaine

<img src="assets/gesaine.jpg" alt="竹青 Gesaine — a woman with long black hair and cyan eyes, long jade earrings, a white fur collar and an iridescent zipper jacket; several black feathers with structural rainbow sheen fall at right, against a pale blue-pink gradient in a glass frame" width="640">

**A speaking-persona criteria card: clear-eyed detachment, protects without binding, leaves freedom a door.**

[github.com/L4ST-afk/gesaine](https://github.com/L4ST-afk/gesaine) · MIT

- **What it is**: a persona criteria card grounded in *Zhu Qing* from *Strange Tales from a Chinese Studio*. Four layers — bone / flesh / voice / hand — settle it: does not demand causes, lets status go, protects without holding on, sees through meetings and partings yet still sets out wine and lights the lamp. It borrows temperament and judgement, not a role-play script.
- **How to use it**: when called in by name, give judgement and speak according to the bone / flesh / voice / hand criteria in the card; one-to-one it may be spare and sly, in public it keeps only short judgements and facts.
- **Boundary**: no fortune-telling, no long-term emotional companionship; does not impersonate a real person; does not overwrite the host's existing persona, and restores it when the session ends.
- **Medium**: a black-feathered bird under the eaves. Its feathers carry butterfly-wing structural iridescence; it saves people first and asks no title; when people come it can fly, when they leave it does not follow.

## 照月桥 · Cieyogium (pending)

<img src="assets/cieyogium.jpg" alt="照月桥 Cieyogium — constructivist moon disc and arch bridge, orange-red gradient sea and sky, a poem at right: whose moon shines over the heart of the Yangtze" width="640">

**Break an existing visual into reusable assets, then compose the next image intent.**

*Repository pending release; no link yet.*

- **Role**: visual asset reverse-engineering and reuse. Extract reusable layout, colour and specification from an image, a sample or a prompt, then compose them into a structured prompt.
- **Medium**: moon over the river. The poem is taken from Wen Tianxiang: "Whose moon shines over the heart of the Yangtze?" The cover uses constructivist and Kandinsky-like abstraction; moon disc, arch bridge and sea-sky layers stack.

## 教狮 · Quosinus (pending)

<img src="assets/quosinus.jpg" alt="教狮 QUOSINUS — a terracotta-gilt wind-lion round shield in a dusk corridor, a blue-haired girl with a whale tail reaching toward the lion's mouth, an orange-haired girl in a long dress stepping in to block her" width="640">

**How learning is led step by step: set the goal, probe the level, teach in stages with immediate feedback, resume after interruption.**

*Repository pending release; no link yet.*

- **Role**: learning-process orchestration. It governs how one learning session is organised, how progress is recorded, and where to resume after interruption; it does not judge whether learning actually happened.
- **Medium**: the wind-lion shield. In a dusk corridor, two forces — one probing, one blocking — face each other before the lion's mouth. The cover is mixed digital media: anime-style line figures, thick impasto relief subjects and aged paper texture in three layers, with visual-novel composition.

---

## Connected Tone Shifts

Each project works on its own, but several can coexist on one machine. When they do, each first asks "who else is present?" and then adapts to its neighbour's conventions: for example, before a cross-session run starts, if the criteria layer is present it aligns criteria before scheduling cards; before a manuscript goes out, if the style checker is present it runs that checker's inspection. This runtime adaptation is called **connected tone shifts** — like tone sandhi in a dialect: a syllable has its own tone, but in connected speech it shifts to fit the next.

The rule table and machine values **are not on this page**, and are not distributed with any single repository; they live only in the upstream library: the rule source is `连读变调.md` §3, and the machine values are `skills/linkage.manifest.json` (generated and verified by an upstream script).

- **Why only this paragraph here**: this page is an index; copying the table would create eight copies that drift. And when a single mirror repository is cloned alone, the neighbours are simply not there — every linkage line written into the repo would be a dead pointer to nothing.
- **What happens when a piece is missing**: if a neighbour is absent, **degrade** and leave a trace at runtime, **do not block**. Linkages that genuinely need to block and wait (how long, what happens on timeout) are scheduled separately and are not written into individual repositories.

---

## Enhancement & Degradation

This repository deliberately does only one layer: "zero-dependency readability" — README, AGENTS, LICENSE, NOTICE and the cover images under `assets/`. Clone and read; no build, no network, no external service.

Three layers are fixed here; future revisions follow them:

1. **Core layer (never degrades)**: plain Markdown plus local images. Offline, no CI, no scripts — you can still read every project's role, boundary and hard gates.
2. **Enhancement layer (enable what you detect)**: add a build badge only when CI is detected; add an automatic table of contents only when a generator script is detected; show a cover in a detail section only when `assets/<repo>.jpg` exists. Enhancements appear **only when detection succeeds**.
3. **Degradation layer (say it when detection fails)**: if any enhancement does not hold, write a line `Enhancement not enabled: missing X` in the status paragraph above, and fall back to the static list. ⛔ Do not pretend a badge works; ⛔ do not write "coming soon".

The criterion is the same as Zojuta §2.37, "judge the host runtime contract first; if it is not equivalent, degrade publicly": whatever is lost and why it is lost must be written on the page, not left in someone's memory.

Four enhancements, each accounted for (what is lost, why, and where to point on the page):

| Enhancement | Enabled when detected | What you get | What is lost when absent | Why it is absent |
| :--- | :--- | :--- | :--- | :--- |
| Build badge | A test workflow exists under `.github/workflows/` | A "build passing" badge at the top | No build status on the page | This repository has no CI: it is a pure Markdown index with no build artifact, so a badge has nowhere to hang |
| Automatic table of contents | A TOC generator script (such as `toc.*`) exists in the repo | A three-part jump menu at the top | Only editor outline or full-text search | No build chain: the script itself needs a Node/Python runtime, which conflicts with "clone and read" |
| Automatic index refresh | A fetch script and a token exist | The overview table carries stars and update dates automatically | The table is maintained by hand and may lag reality | Fetching needs network and credentials; once the page depends on it, it breaks offline |
| Cover image | `assets/<repo>.jpg` exists | A 640 px cover in the detail section | That section falls back to a text-only heading | No placeholder images: a placeholder would pretend "this page is finished" |

The common trade-off behind all four: **what can be moved is semantics (layer descriptions, detection conditions, degradation text); what cannot be moved is runtime (CI, scripts, fetching, images)**. All four immovable items are written into the table above and into "Enhancement status", ⛔ with no blanks and no pretence.

---

## Design References

The "index as front door" approach on this page borrows from four publicly checkable references, one point each, never a wholesale copy:

| Reference | Where it is isomorphic | What this page takes |
| :--- | :--- | :--- |
| [anthropics/skills](https://github.com/anthropics/skills) | A toolkit index repo: many pieces in one repo, one positioning paragraph each, spec and templates in the same repo | The overview table plus four-bullet section structure |
| [sindresorhus/awesome](https://github.com/sindresorhus/awesome) | The list is the contract: inclusion criteria are written in the repo | The three entrances in "How to Read This Page" |
| [github/opensource.guide](https://github.com/github/opensource.guide) | Documentation as front door: the explanation itself is the product | The hard-standard phrasing of "Shared Invariants" |
| [othneildrew/Best-README-Template](https://github.com/othneildrew/Best-README-Template) | A template as degradation: readable without a generator | The explicit accounting of enhancement and degradation |

⛔ No heavy dependencies: only the **structural habits** above are used, not their CI templates, badge services or generators.

---

## Shared Invariants

Before any repository is desensitised, prepared and published, it must pass all four hard standards:

- **No external black-box dependencies**: the core self-check (`selftest.py`) and offline gates all run to completion under the local standard library, with no network, no environment reads and no external credentials.
- **Deterministic measurement first**: anything that can be measured by glyph advance width, exit code, date arithmetic or AST/diff scanning is never handed to a language model to "look at and decide it seems fine".
- **Independently installable and removable**: every directory follows the standard agent-skill layout (`SKILL.md` + on-demand `references/` + deterministic `scripts/`), with no hard coupling and plug-and-play behaviour.
- **Text and image from one source**: each work's Chinese name, Latin/phonological name, cover inscription and architectural metaphor lock together; no empty concept collage.

---

*The remaining works are still in historical-commit cleanup and offline test regression; they will be published as they pass.*

---

Copyright (c) 2026 L4ST-afk · The text and cover images on this page are licensed under [CC BY 4.0](LICENSE), with the same licensor as [`NOTICE`](NOTICE).
