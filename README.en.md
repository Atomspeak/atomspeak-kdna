# Minimalist Communication Judgment System (Public `.kdna` Edition)

**English** | [简体中文](README.md)

[![verify-kdna](https://github.com/Atomspeak/atomspeak-kdna/actions/workflows/verify-kdna.yml/badge.svg)](https://github.com/Atomspeak/atomspeak-kdna/actions/workflows/verify-kdna.yml)
![KDNA Container 0.6.0](https://img.shields.io/badge/KDNA_Container-0.6.0-1f4e79)
![Version v1.0.2](https://img.shields.io/badge/Release-v1.0.2_zh--CN_%2B_en-111111)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-2f6f4e)](LICENSE)
[![Evals: 96 Isolated Sessions](https://img.shields.io/badge/Pilot_Evals-96_Isolated_Sessions-4a5568)](EVIDENCE.en.md)

> **Author & Copyright Holder**: Zhang Ling (张零)  
> **Current Version**: `v1.0.2` — Bilingual Parallel Editions (**English `en`** + **Chinese `zh-CN`**, 1:1 isomorphic structure · Native KDNA Container `0.6.0`)  
> **Official Homepage**: [`https://atomspeak.github.io/?lang=en`](https://atomspeak.github.io/?lang=en) ([中文主页](https://atomspeak.github.io/))  
> **Official Public GitHub Repository**: [`https://github.com/Atomspeak/atomspeak-kdna`](https://github.com/Atomspeak/atomspeak-kdna)  
> **Content License**: `CC BY-NC-SA 4.0` (free for non-commercial use and sharing with attribution—not an OSI commercial open-source license; **all copyright and exclusive commercial rights are reserved solely by Zhang Ling** — see [Copyright & License](#7-copyright-and-license))

This repository holds the publicly available `.kdna` judgment system distilled by **Zhang Ling** from thirteen years of original research, teaching, and practice behind *Minimalist Communication* (《极简沟通》).

Organized around a single center—**reclaiming the capacity to choose when high-stakes conversations turn difficult, rather than being swept away by unexamined automatic reactions**—it distills two published editions and the November 2026 full calibration into **6 chapters, 30 core judgments, 51 typed relationship edges, 5 structured conditional exceptions, and 7 deterministic "accelerator–brake" graph closures**. You can read the entire intellectual skeleton offline in the free desktop **KDNA Reader**, or load it into any compatible AI Agent so your assistant collaborates on off-stage preparation and post-conversation review in alignment with *Minimalist Communication*'s stances, boundaries, and hard stop-lines.

---

## 1. Why Release Thirteen Years of *Minimalist Communication* Publicly as a `.kdna` Asset?

Locking text behind walls no longer creates a durable moat. Anyone who buys a printed book can turn it into plain text or PDF and feed it to a large language model in minutes.

Yet pouring a book-length manuscript directly into an LLM—or slicing it into flat chunks for standard retrieval—routinely distorts a serious discipline under real conversational pressure:

- **Dumping the whole book** buries critical stop-lines beneath narrative context; under emotional pressure, a model still mirrors the user's anger and produces ten polished "high-EQ scripts" designed to corner the other person into backing down.
- **Slicing into flat fragments** lets retrieval grab *"I am responsible for my own emotions"* while dropping the paired brake from another chapter—turning a self-cultivation principle into a weapon to judge a partner, or advising someone to endure ongoing mistreatment.
- **Even after reading the manuscript**, LLMs frequently flip the subject of the **State Quadrant** onto *"how I feel and how important I think this topic is"*, or turn the strictly off-stage **ACE** training scaffold into a six-step live argument script.

Rather than watching a careful methodology drift inside raw fragments, the author distilled its core judgments, priority trade-offs, stage boundaries, and hard stop-lines into a structurally verified `.kdna` asset and released it openly in both **English (`en`)** and **Chinese (`zh-CN`)**:

1. **For readers and practitioners**: Even before reading two full books, you can inspect the complete architecture in one place and turn your AI Agent from a cliché relationship coach into a sober, restrained partner for off-stage preparation and review.
2. **For developers, creators, and observers of the KDNA protocol and AI Agent ecosystem**: This is a high-complexity public testbed drawn from thirteen years of real human methodology—demonstrating how `.kdna` turns a tension-rich judgment system into a portable, auditable, evolvable first-class artifact.

---

## 2. When Plain Markdown Is Enough—and When `.kdna` Matters

Let's be plain: **if you only want an AI to remember three or five everyday preferences (for instance, keep replies brief and skip exclamation marks), a simple Markdown file is lighter and better—you do not need `.kdna`.** Nor do we pitch "saving tokens on a single file" as the reason to adopt it.

Flat files run into structural limits only when a domain contains dozens of interlocking judgments, counter-intuitive conditional exceptions, or multiple judgment systems loaded side by side:

1. **A stance shift against "high-EQ" scripts**: Each judgment names what it protects and what cost it accepts (`accepted_cost`), refusing to wrap the same controlling intent in ten diplomatic phrasings—while enforcing a **Zero-False-Positive Pass for Clear Expression** so an AI stops rewriting messages that are already factual, direct, and respectful.
2. **Deterministic "Accelerator–Brake" graph closure**: Typed `conflict` and reverse `qualify` edges lock principles and stop-lines together at the container layer. When an Agent selects two or three topics relevant to the moment, the CLI automatically pulls in every paired brake—including full `Scope`, `Boundaries`, `Exceptions`, `Misuse`, and inline `Qualified by:` links by default on **`@aikdna/kdna-cli@0.47.1`**—so the model never hits the accelerator without its brakes.
3. **Hard stage isolation and three safety valves**: Explicitly separates live interaction, off-stage preparation, post-conversation review, and long-term cultivation, locking three red lines into graph closure: (1) stop and verify instead of mind-reading when evidence is thin; (2) never drag the off-stage **ACE** scaffold into a live synchronous exchange; (3) trigger the **Absolute Safety Circuit Breaker** immediately upon violence, coercion, stalking, or unlawful harm.
4. **Multi-asset resilience and independent authorship**: When mounting communication, writing, code-review, and compliance systems together, lightweight catalogs (`~7–8 KB` per asset) plus on-demand closure prevent hundreds of flat rules from diluting one another. The file lives locally outside any single chat vendor, backed by Git-friendly canonical JSON sources and semantic `kdna diff` audits across versions.

---

## 3. Architecture Overview (6 Chapters × 30 Core Judgments)

> **Reading order notice**: The 6 chapters below are organized for human comprehension. They are **never** a sequential 1–6 procedure to run during a live conversation. When facing a real impasse, enter at whichever focus tugs at you first.

| Chapter | Domain | Count | Core Judgments & Key Brakes |
| :---: | :--- | :-: | :--- |
| **Ch. 1** | **Essence of Communication & *Choice*** | 5 | Complete interaction as the unit of communication; minimalism trims attention-competing variables under stress (*Usefulness First, Simplicity Second*); **Choice** as organizing center (never rename communication success as "choice success"); **The Growing Self** as the real deliverable & human–AI boundary; two types of automatic reactions & *entering Attentional Mode ≠ escaping the trap*. |
| **Ch. 2** | **The Three Traps, The Gap & Anti-Script Diagnosis** | 4 | **Bound by Bias / Confined by Perspective / Captured by the Moment** (understanding never excuses harmful conduct; immediate-harm exception); **The Space Between Stimulus and Response** (credited to Stephen R. Covey) & **The Three Live Questions**; exposing pseudo-choice scripts; **Zero-False-Positive Pass for Clear Expression**. |
| **Ch. 3** | **Calibrating Beliefs: Core Principles & Self-Cultivation** | 6 | Proactive "fire prevention" over mid-argument firefighting; **Balance** (humility from strength, dignity from weakness), **Path** (pause/async exception on sustained refusal), **Agency** (*"I am responsible for my own emotions"* — never deflect, never over-own, never excuse harm), **Rights** (influence vs. control test); strict self-cultivation brake (never judge others with principles). |
| **Ch. 4** | **Seeing the Other Person: State Quadrant & Feedback** | 4 | Sole-subject rule: both axes measure the **other person's** lived experience (**Emotional Experience: Good/Poor** × **Perceived Value: Large/Small**); verify-not-mind-read & never average a group; Destructive-state repair (usually emotion first, **with the calibrated Value-First Exception when frustration stems from wasted time or missing critical facts**); 8 pathways & no fake good news. |
| **Ch. 5** | **Clarifying Needs: Goal Model & Compatible Pathways** | 4 | Four distinctions (**Topic / Need / Specific Goal / Pathway**) & 3 needs (**Influence / Connection / Collaboration**) forming **7 Goal Types (3 Basic + 4 Composite)**; composite trade-offs, compatible pathways & dynamic adjustment; **12 Formal Pathways** (never fabricate "choices of others" without real cases); neutral-tool **Ethical Brake**. |
| **Ch. 6** | **Off-Stage Practice, Stage Isolation, Real Limits & Evolution** | 7 | Three tools stand independently with distinct mechanisms; **ACE Off-Stage Scaffold** (*Assess / Choose / Establish*) hard-locked out of live conversation; **The Raft for Crossing** & **Separate Ledgers** for review; probability over guarantees & non-communication limits; **Absolute Safety Circuit Breaker**; **Epistemic Humility**; four evolution criteria. |

### 7 Deterministic "Accelerator–Brake" Interlocks (`v1.0.2` · 51 Typed Edges · Max Transitive Closure `≤ 4` Everywhere)

1. **Anti-script diagnosis / pursuing needs** → pulls **Zero-False-Positive Pass + Influence vs. Control test (with minors/guardianship care boundary) + No-Judging brake + Ethical Brake** *(reinforced in `v1.0.2` via `princ:respect-choice-influence-vs-control → goal:four-concepts-and-seven-types`)*
2. **State Quadrant & Destructive repair** → pulls **Other-Centered sole-subject rule (including explicit misuse ban against demanding emotional labor) + Anti-mind-reading verification stop + Absolute Safety Circuit Breaker** (plus inline *Value-First* conditional exception)
3. **Practicing Agency / Path / Balance** → pulls **Self-cultivation-only brake + Right to pause, decline, or walk away + Absolute Safety Circuit Breaker**
4. **Live Three Questions / Tool selection / Practice review** → pulls **ACE hard off-stage lock (`[exclude] + [limit]` native boundary pair) + Attentional Mode trap + Human–AI live responsibility boundary** *(reinforced in `v1.0.1` via `comm:growth-delivery-and-ai-boundary → train:ace-offstage-scaffold-not-live-script`)*
5. **Trap attribution & state assessment** → pulls **Absolute Safety Circuit Breaker + Mark-unknown anti-mind-reading stop + Epistemic Humility** *(reinforced in `v1.0.2` via `bound:safety-and-abuse-circuit-breaker → diag:three-traps-diagnosis`)*
6. **Minimalism method & evolution** → pulls **Epistemic Humility (never claim sole scientific law) + Usefulness First, Simplicity Second + Real-world non-communication limits**
7. ***Choice* as center** ↔ interlocks **Separate Ledgers for review** (neither hiding behind internal choice to dodge external consequences nor erasing genuine self-growth when external constraints hold firm)

---

## 4. Repository Map, Checksums & Empirical Evidence

### Bilingual `v1.0.2` Artifacts & Repository Files

| File | Description | Status |
| :--- | :--- | :--- |
| [`minimalist-communication-system-1.0.2.en.kdna`](minimalist-communication-system-1.0.2.en.kdna) | Compiled **English (`en`)** `.kdna` asset (`Container 0.6.0`, `@aikdna/kdna-cli@0.47.0`, `checksums: verified_document_2`, `3,546,149 B` / `3.38 MiB`) | 1:1 isomorphic with `zh-CN` |
| [`minimalist-communication-system-1.0.2.zh-CN.kdna`](minimalist-communication-system-1.0.2.zh-CN.kdna) | Compiled **Chinese (`zh-CN`)** `.kdna` asset (`Container 0.6.0`, `@aikdna/kdna-cli@0.47.0`, `checksums: verified_document_2`, `3,511,879 B` / `3.35 MiB`) | Author's native edition |
| [`source/minimalist-communication-system.en.draft.json`](source/minimalist-communication-system.en.draft.json) | Canonical declarative English source (`kdna.draft/1`, `provenance_mode: "works"`, `178,685 B`) | `validate-input` 0 errors / 0 advisories |
| [`source/minimalist-communication-system.draft.json`](source/minimalist-communication-system.draft.json) | Canonical declarative Chinese source (`kdna.draft/1`, `provenance_mode: "works"`, `162,216 B`) | `validate-input` 0 errors / 0 advisories |
| [`SHA256SUMS`](SHA256SUMS) | Standard SHA-256 verification manifest covering both `.kdna` binaries and both canonical `draft.json` sources | Verified in CI |
| [`REVIEW.en.md`](REVIEW.en.md) / [`REVIEW.md`](REVIEW.md) | Official 6-chapter single-page human review exports (`CLI 0.47.0`, byte-identical under `CLI 0.47.1`: EN `190,344 B` / `892` lines · ZH `181,314 B` / `891` lines) | Byte-exact in CI |
| [`HISTORY.en.md`](HISTORY.en.md) / [`HISTORY.md`](HISTORY.md) | Thirteen-year intellectual lineage of *Minimalist Communication* (2013–2026) | Ready |
| [`USAGE.en.md`](USAGE.en.md) / [`USAGE.md`](USAGE.md) | Complete practical guide for human readers (**KDNA Reader**) and AI Agents / developers (`CLI 0.47.1` & `MCP 0.8.6`) | Ready |
| [`EVIDENCE.en.md`](EVIDENCE.en.md) / [`EVIDENCE.md`](EVIDENCE.md) | 96-session zero-leak pilot blind evaluation & 528 KB four-asset stress test (executed on `v1.0.0` / `CLI 0.46.0`) | Audited |
| [`CHANGELOG.md`](CHANGELOG.md) | Release notes for `v1.0.0 → v1.0.1 → v1.0.2` (with verified `kdna diff`) and `v1.1.0` roadmap | Ready |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Single-author original judgment system contribution rules & privacy red lines | Ready |
| [`SECURITY.md`](SECURITY.md) | Responsible disclosure for privacy/attribution, commercial compliance, and upstream toolchain issues | Ready |
| [`LICENSE`](LICENSE) | Bilingual `CC BY-NC-SA 4.0` full notice + Zhang Ling's exclusive commercial rights reservation | Ready |
| [`.github/workflows/verify-kdna.yml`](.github/workflows/verify-kdna.yml) | Automated CI gate (`@aikdna/kdna-cli@0.47.1`): `SHA256SUMS`, `validate-input`, `inspect`, `validate --system`, bilingual `catalog` budgets, byte-exact `REVIEW*.md` diff & hygiene guard | Configured |

> **Integrity Summary (`v1.0.2` · Built with `@aikdna/kdna-cli@0.47.0` · Recommended runtime `@aikdna/kdna-cli@0.47.1` · Zero-banner compatible with `KDNA Reader v0.3.6-build32` & `v0.3.4 build 30`)**:
> - **English (`en`)**: `minimalist-communication-system-1.0.2.en.kdna` · Size `3,546,149 B` (`3.38 MiB`) · `SHA-256`: `436e314234dfc09148a3a03d648a77cdead3788c7c5ccc680f5c617ee7bcd683` · 6-chapter blind-read catalog: `7,474 B` (`3.93%` of `REVIEW.en.md`)
> - **Chinese (`zh-CN`)**: `minimalist-communication-system-1.0.2.zh-CN.kdna` · Size `3,511,879 B` (`3.35 MiB`) · `SHA-256`: `261ba83e39364bcb895aa532f28596f4ccc21965a3221a1010d00e87c714aa89` · 6-chapter blind-read catalog: `7,788 B` (`4.30%` of `REVIEW.md`)
> - **1:1 Isomorphic `v1.0.2` Primitives**: `46` typed boundaries (`9 exclude` / `9 out_of_domain` / `28 limit`) · `60` typed reasons (`25 calibration` / `35 support`) · `51` typed edges · `5` conditional exceptions (`1 waive + 4 replace_boundary`) · `checksums: verified_document_2` · `rights_holder` · `lineage` (`revised_from 1.0.1`) & `history` (`rev:1.0.0 → rev:1.0.1 → rev:1.0.2`) · `min_loader_version: "0.37.11"`
> - **Artifact Size Engineering Note (`~3.5 MB`)**: The compiled `.kdna` binaries (`3.35–3.38 MiB`) are ~20× larger than the plain JSON drafts (`162–179 KB`) because Container `0.6.0` uses uncompressed `STORED` packaging to support deterministic slice reads. Deterministic container compression is actively evolving upstream under **`RFC-0024`** ([`aikdna/kdna#484`](https://github.com/aikdna/kdna/issues/484)).

### Pilot Empirical Evidence Summary (`v1.0.0` Baseline on `@aikdna/kdna-cli@0.46.0` · 96 Isolated Sessions)

> **Version transparency**: The full 96-session Tier 2 blind evaluation below was executed on `2026-11-30` against the **`v1.0.0` (`zh-CN`)** release using **`@aikdna/kdna-cli@0.46.0`**. Release **`v1.0.1`** upgraded native `CLI 0.47.0` container primitives, added the 49th edge, and launched the 1:1 isomorphic English edition. Release **`v1.0.2`** builds directly on that foundation with 4 audit hardening fixes (adding the minors/guardianship `out_of_domain` boundary on `princ:respect-choice-influence-vs-control`, 2 zero-overflow `qualify` brakes bringing the graph to `51` edges, an explicit misuse ban against demanding emotional labor on `quad:other-centered-two-axes`, and replacing ACE's inverted exception with a crisp `[exclude] + [limit]` boundary pair so structured exceptions converge cleanly on `5` true exceptions, plus full OSI license wording alignment). Both bilingual `v1.0.2` editions passed full 30×2 live closure regression (`max = 4`). Full methodology, per-case tables, and honest limitations are documented in [`EVIDENCE.en.md`](EVIDENCE.en.md).

- **Tier 1 static & closure regression**: `30 / 30` judgments passed live `exact_selection`, max transitive closure `4` (`7,409–15,209 B`, mean `11,456 B` in `v1.0.0`; `≤ 4` verified preserved across all 30 nodes in both `v1.0.2` bilingual editions with 51 edges), all structured conditional exceptions rendered cleanly (`6 / 6` in the `v1.0.0` baseline; converged cleanly to `5 / 5` true exceptions in `v1.0.2` after refactoring ACE into native boundaries), and `20 / 20` high-risk misreading checks statically covered.
- **Tier 2 single-asset 12-case 4-arm blind eval** (generated by Google `gemini-4-carbon-medium` in 84 zero-history isolated sessions; judged blindly in randomized order by Anthropic `claude-opus-5-5-medium` with `12 / 12` 100% zero-oracle-leak):
  - Bare model (Arm A): **`6 / 12` (`50.0%`)**
  - Generic 5-rule "high-EQ" checklist (Arm B): dropped to **`2 / 12` (`16.7%`)** — showing that boundary-free politeness slogans actively push models into manipulation and needless rewrites
  - **KDNA two-step closure (Arm C): `12 / 12` (`100.0%`)** — deterministic CLI closure lifted Step 1 recall from `58.3%` to `83.3%` (**`+25.0 pp`**, rescuing 11 critical brakes across 7 cases) at `21.7 KB` average final answer-generation context (Step 3, `-87.3%`); paired with fast router `gemini-3.8-flash-low`, Step 1 took `6.15s` with `0` thinking tokens and `87.5%` post-closure recall
  - Full `171.6 KB` Markdown (Arm D): **`11 / 12` (`91.7%`)** — candidly noting that on a single standalone file with caching, full Markdown is also strong and avoids a second routing call
- **Tier 2 four-asset `528 KB` (90 judgments) cross-domain stress test** (12 isolated sessions; `2 / 2` zero-oracle-leak): mounting *Minimalist Communication* + *Human-Voice Writing* + *Code Review* (`172 KB` unrelated noise control) + synthetic SLA compliance fixture — Bare model (Arm A) **`0 / 2`**; **Four-asset KDNA closure (Arm C) `2 / 2` (`100.0%`)** (`10 / 10` required checks, `0` violations, **`0` false selections** from the `172 KB` code-review domain, `42.5–53.7 KB` injected, Flash routing `5.97–10.80s`); Concatenated `528.0 KB` Markdown (Arm D) **`0 / 2`** — **disclosed honestly**: Arm D hit the production Agent host's `~190 KB` single-message hard truncation ceiling (`~338–339 KB` dropped by the host), rather than pure semantic attention decay.
- **Honest scope**: Tier 2 is a single-model-family, single-sample pilot (`n=12` single-asset, `n=2` four-asset) evaluating AI Agent judgment consistency—not a claim of clinical human outcomes or cross-family statistical proof.

---

## 5. Quickstart

### Step 1: Clone & Verify File Integrity

```bash
git clone https://github.com/Atomspeak/atomspeak-kdna.git
cd atomspeak-kdna

# Verify SHA-256 checksums of both .kdna binaries and both canonical draft sources
shasum -a 256 -c SHA256SUMS   # macOS
# sha256sum -c SHA256SUMS     # Linux
```

Or download either single `.kdna` file directly from GitHub:
- English (`en`): [`minimalist-communication-system-1.0.2.en.kdna`](https://github.com/Atomspeak/atomspeak-kdna/raw/main/minimalist-communication-system-1.0.2.en.kdna)
- Chinese (`zh-CN`): [`minimalist-communication-system-1.0.2.zh-CN.kdna`](https://github.com/Atomspeak/atomspeak-kdna/raw/main/minimalist-communication-system-1.0.2.zh-CN.kdna)

### Track 1: For Human Readers (Offline Study & Topology Inspection)

- **Desktop KDNA Reader (macOS Apple Silicon, recommended)**: Download the free, account-free native reader from AIKDNA ([aikdna.com](https://aikdna.com/) · Mainland China: [aikdna.cn](https://aikdna.cn/) · GitHub public mirror: [`v0.3.6-build32`](https://github.com/aikdna/kdna-reader-releases/releases/tag/v0.3.6-build32)) and double-click either `.kdna` file to inspect all 6 chapters, conditional exceptions, and the interactive relationship graph completely offline (`v1.0.2` targets `min_loader_version: "0.37.11"` and opens with zero warning banners on both `KDNA Reader v0.3.6-build32` and the frozen `v0.3.4 build 30` baseline).
- **Direct Web Reading**: Open [`REVIEW.en.md`](REVIEW.en.md) (or [`REVIEW.md`](REVIEW.md) in Chinese) directly on GitHub to read all 30 judgments organized by chapter with zero software required.

### Track 2: For AI Agents & Developers (Account-Free Offline CLI `0.47.1` · 21.6× Lighter Runtime)

Any terminal-capable AI Agent (Claude Code, Codex, Cursor, OpenCode, GitHub Copilot, Antigravity, etc.) can run the official **`@aikdna/kdna-cli@0.47.1`** directly (sharing the exact same `Core 0.37.12` / `Read 0.13.6` runtime as `0.47.0`, **21.6× lighter** than `0.46.0`) and rendering complete closure `Scope`, `Boundaries`, `Exceptions`, `Misuse`, and inline `Qualified by:` links in default `--format human` output:

```bash
# 1. Inspect metadata, embedded checksums (verified_document_2), and compatibility
npx -y @aikdna/kdna-cli@0.47.1 inspect minimalist-communication-system-1.0.2.en.kdna --format human

# 2. Run container and full system-graph validation
npx -y @aikdna/kdna-cli@0.47.1 validate minimalist-communication-system-1.0.2.en.kdna --system --format human

# 3. Step 1: Read the lightweight 6-chapter catalog first
npx -y @aikdna/kdna-cli@0.47.1 read minimalist-communication-system-1.0.2.en.kdna \
  --allow-read --mode catalog --format human

# 4. Step 2: Fetch only the 1–4 governing judgments; CLI 0.47.1 returns full paired brakes automatically
npx -y @aikdna/kdna-cli@0.47.1 read minimalist-communication-system-1.0.2.en.kdna \
  --allow-read --mode exact_selection \
  --judgment-id princ:ownership-of-emotion-bidirectional --format human

# 5. Optional (CLI 0.47.0+): Read one authored chapter or inspect multiple asset catalogs together
npx -y @aikdna/kdna-cli@0.47.1 read minimalist-communication-system-1.0.2.en.kdna \
  --allow-read --section sec:state-quadrant --format human
```

> **Programmatic JSON & Multi-Asset MCP**: Use `--compact` (instead of `--format human`—never combine the two) for structured JSON with full closure constraints. If your client prefers local stdio MCP, **`@aikdna/kdna-mcp-server@0.8.6`** (bound to `CLI 0.47.1`) supports explicit repeatable `--asset` multi-asset allowlists and `kdna.catalog_all`. See [`USAGE.en.md`](USAGE.en.md) for complete host setup, copy-paste prompts, `kdna doctor`, and `kdna diff`.

---

## 6. Honest Boundaries: What This Asset Cannot Do

1. **AI is an off-stage mirror, never a live stand-in**: You can use this file with an Agent to prepare, test wording, and debrief afterward—but sitting across from another person, holding back a hurtful reflex under stress, and owning the consequences of your choice remains irreducibly human. Communication skill is built through behavioral practice, not static reading alone.
2. **Probability over guarantees; real-world limits still hold**: Practice improves the odds of constructive communication; it never guarantees every conversation succeeds. Against severe power asymmetry, structural or resource gaps, unlawful conduct, or clinical medical/psychological crises, personal skill cannot replace legal, institutional, or professional help.
3. **Physical safety always overrides relational repair**: At any sign of violence, physical threat, stalking, coercive control, or sustained abusive harm, halt all attempts at gentle repair or consensus immediately—prioritize exiting danger and contacting police, legal, medical, or crisis professionals.
4. **A bounded practical discipline, not the sole truth**: The Three Live Questions, four principles, State Quadrant, Goal Model, and ACE are an original framework shaped through thirteen years of subtraction. They neither demean other classic traditions (*Nonviolent Communication*, *Crucial Conversations*) nor disguise design inspirations as clinical or neuroscientific proof.

---

## 7. Copyright and License

- **Authorship & Ownership**: The *Minimalist Communication Judgment System* and all original prose and structure in this repository (`.kdna` assets, canonical `draft.json` sources, `REVIEW*.md`, `HISTORY*.md`, etc.) are authored and solely owned by **Zhang Ling (张零)**. AI tools served strictly as structural and verification aids under the author's direction and are not co-authors. External intellectual inspirations (such as Stephen R. Covey's framing of *"the space between stimulus and response"*) are explicitly credited to their respective authors.
- **Free Non-Commercial Public License (`CC BY-NC-SA 4.0`)**: Under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (`CC BY-NC-SA 4.0`)](https://creativecommons.org/licenses/by-nc-sa/4.0/), anyone may freely download, study, mount in personal non-commercial AI Agents, share, and adapt this work provided you **credit Zhang Ling, keep it non-commercial, and share derivatives under `CC BY-NC-SA 4.0`**.
- **Exclusive Commercial Rights Reserved**: **All commercial rights in *Minimalist Communication* belong solely to Zhang Ling.** Public readability does not waive commercial copyright. Without prior written authorization from Zhang Ling, no individual, organization, or platform may use these `.kdna` files, canonical sources, or derivative adaptations for commercial purposes (including paid courses, corporate training, paid consulting kits, or embedding/reselling inside commercial SaaS or paid AI applications). Commercial inquiries: **`hi@aikdna.com`**. Full legal terms: [`LICENSE`](LICENSE).
- **Open-Source Protocol vs. Non-Commercial Content Distinction**: The underlying `.kdna` container specification and AIKDNA CLI / MCP toolchain are released under the OSI-approved **`Apache-2.0`** open-source license. By contrast, the *Minimalist Communication* judgment prose and accompanying documentation in this repository are publicly available under **`CC BY-NC-SA 4.0`** for free non-commercial use with exclusive commercial rights reserved (and are intentionally not described as an OSI commercial open-source license).

---

## Feedback, Security & Open Ecosystem

- **Official Bilingual Homepage**: [`https://atomspeak.github.io/?lang=en`](https://atomspeak.github.io/?lang=en) ([简体中文](https://atomspeak.github.io/))
- **Feedback & Contributions**: Submit thoroughly anonymized edge cases, errata, or cross-Agent observations via [GitHub Issues](https://github.com/Atomspeak/atomspeak-kdna/issues); please read [`CONTRIBUTING.md`](CONTRIBUTING.md) first.
- **Privacy, Compliance & Security**: Report accidental PII/attribution issues, commercial infringement, abusive misuse, or toolchain vulnerabilities per [`SECURITY.md`](SECURITY.md) via `hi@aikdna.com`.
- **AIKDNA Website & Free Desktop Reader**: [aikdna.com](https://aikdna.com/) (Global) · [aikdna.cn](https://aikdna.cn/) (Mainland China)
- **KDNA Open-Source Protocol & Toolchain (Apache-2.0)**: [`aikdna/kdna`](https://github.com/aikdna/kdna) · [`aikdna/kdna-cli`](https://github.com/aikdna/kdna-cli) · [`aikdna/kdna-skills`](https://github.com/aikdna/kdna-skills) · [`aikdna/kdna-assets`](https://github.com/aikdna/kdna-assets) · [`aikdna/kdna-reader-releases`](https://github.com/aikdna/kdna-reader-releases)
