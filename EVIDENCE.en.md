# Evaluation Archive & Scientific Grounding Overview (EVIDENCE)

**English** | [简体中文](EVIDENCE.md)

This document keeps two distinct bodies of evidence cleanly separated for scholars, developers, and careful readers:

- **Part I · AI Alignment & Structural Evaluation Archive (`v1.0.0` Pilot Baseline)**: Preserves the full 96-session zero-history evaluation run on `2026-11-30` against the inaugural `v1.0.0` Chinese release (`@aikdna/kdna-cli@0.46.0`). All Tier 2 figures remain attributed strictly to that `v1.0.0` pilot and are never extrapolated to `v1.2.0`.
- **Part II · Empirical Mechanism Resonances, Boundaries, & Pseudoscience Debunks (New in `v1.2.0`)**: Summarizes how the eight core modules of *Atomspeak* align with, and are bounded by, peer-reviewed findings across cognitive psychology, emotion regulation, relational science, skill transfer, cross-cultural research, and crisis safety, alongside ten curated debunks of popular communication myths.

> **Current `v1.2.0` Deterministic Gate Status (`2026-12-26`, `@aikdna/kdna-cli@0.48.0`)**:  
> Both `atomspeak-1.2.0.en.kdna` (`5,465,138 B` / catalog `6,433 B`) and `atomspeak-1.2.0.zh-CN.kdna` (`5,431,489 B` / catalog `6,550 B`) pass `validate-input`, `inspect` (`checksums: verified_document_2`), `validate --system` (`FORMAT_VALID`), and `lint --closure --trace-check` (`KDNA Lint [CLEAN]`, `Trace Check [CLEAN]`, `0` warnings, `0` advisories, max single-ID closure `5 / 34 = 15%`).

---

# Part I: AI Alignment & Structural Evaluation Archive (`v1.0.0` Pilot Baseline)

> **Version & Scope Transparency**:  
> The 96 isolated zero-history sessions below (`84` single-asset + `12` four-asset) ran on **`2026-11-30`** against the archived `v1.0.0` (`zh-CN`) artifact `minimalist-communication-system-1.0.0.zh-CN.kdna` (GitHub Release [`v1.0.0`](https://github.com/Atomspeak/atomspeak-kdna/releases/tag/v1.0.0), SHA-256 `fd5a2325985d0a1a381dc3a48081b47e1135c68ef4b58a2273499f7d8388e67c`) using **`@aikdna/kdna-cli@0.46.0`**. Subsequent releases evolved the system to `v1.2.0` (`7` chapters, `34` core judgments, `68` links; see [`CHANGELOG.md`](CHANGELOG.md) for full `kdna diff` history and legacy ID migrations). Every Tier 2 score below belongs strictly to `v1.0.0 / CLI 0.46.0`.

> **Pilot Executive Summary (`v1.0.0` · `@aikdna/kdna-cli@0.46.0`)**:
> - **Tier 1 (Deterministic Static & Closure Regression)**: `30 / 30` judgments passed live `exact_selection` closure; max transitive closure `4` (`7,409–15,209 B`, mean `11,456 B`); `6 / 6` conditional exceptions rendered cleanly; `20 / 20` high-risk misreading checks statically covered.
> - **Tier 2 (Zero-Leak Isolated Blind Eval × Randomized Cross-Family Judging)**: Anthropic **`claude-opus-5-5-medium`** blindly judged randomized anonymous outputs from Google **`gemini-4-carbon-medium`** against zero-codeword rubrics:
>   - **Single-asset 12-case 4-arm comparison**: Bare model (Arm A) **`6 / 12` (`50.0%`)**; generic 5-rule "high-EQ" list (Arm B) fell to **`2 / 12` (`16.7%`)**; **KDNA zero-leak two-step closure (Arm C) `12 / 12` (`100.0%`)**; full `171.6 KB` Markdown (Arm D) **`11 / 12` (`91.7%`)**. Deterministic CLI link expansion raised Step 1 recall from `58.3%` to `83.3%` (`+25.0 pp`, pulling in 11 critical boundary judgments across 7 cases) while keeping final answer-generation context (Step 3) at **`21.7 KB`** (`-87.3%` vs. full Markdown).
>   - **Four-asset `528 KB` cross-domain stress test (Scenario 4 · 90 judgments)**: Bare model (Arm A) **`0 / 2`**; **Four-asset KDNA closure (Arm C) `2 / 2` (`100.0%`, `10 / 10` requirements, `0` violations, `0%` false selections from the `172 KB` unrelated code-review domain, `42.5–53.7 KB` final context)**; concatenated `528.0 KB` Markdown (Arm D) scored **`0 / 2`** upon hitting the production host's `~190 KB` single-message truncation wall (disclosed candidly below as an infrastructure ceiling rather than pure semantic decay).
>   - **Fast router benchmark (`gemini-3.8-flash-low`)**: Cut Step 1 routing latency from `44.6s` (single-asset) / `167s` (four-asset) down to **`6.15s`** / **`5.97–10.80s`** with **`0` thinking tokens**, lifting single-asset post-closure recall to **`87.5%`**.

## 1. Evaluation Boundaries, Coordinates, & Anti-Cheating Protocol

| Tier | Method | What It Proves | What It Does *Not* Prove |
| :--- | :--- | :--- | :--- |
| **Tier 1** | Deterministic static & live CLI closure regression | `.kdna` container validity, bounded graph closure without explosion, clean exception compilation, and static defense coverage | Does not prove an LLM will pick the right judgments or obey boundaries in open-ended prompts |
| **Tier 2** | Zero-leak isolated 4-arm / 4-asset blind eval + cross-family judging | Real behavioral shifts, boundary retention, and deterministic recall rescue under realistic unprompted distress | Small-sample pilot (`n=12` single-asset, `n=2` four-asset, single candidate family, `k=1`); does not establish clinical human outcomes or cross-family statistical significance |

### 1.1 Pilot Artifact & Runtime Coordinates (`v1.0.0` / `@aikdna/kdna-cli@0.46.0`)

| Item | Recorded Value |
| :--- | :--- |
| Evaluated Artifact | `minimalist-communication-system-1.0.0.zh-CN.kdna` (`3,109,447 B` / `2.97 MiB`, archived in Release [`v1.0.0`](https://github.com/Atomspeak/atomspeak-kdna/releases/tag/v1.0.0), SHA-256 `fd5a2325985d0a1a381dc3a48081b47e1135c68ef4b58a2273499f7d8388e67c`) |
| CLI Version Used | `@aikdna/kdna-cli@0.46.0` |
| Blind-Read Catalog / Full Review | Catalog `6,136 B` (`6,137 B` with newline) · `REVIEW.md` `171,622 B` |
| Isolated Harness | `agy CLI v1.3.5` (fresh zero-history session per call, empty sandbox, `--disable-slash-commands`, `num_turns = 1` / `0` tool calls on text-generation turns) |
| Candidate / Fast Router / Judge | `gemini-4-carbon-medium` / `gemini-3.8-flash-low` / **`claude-opus-5-5-medium`** (cross-family blind judge) |
| Evaluation Date | `2026-11-30` |

### 1.2 Three Zero-Cheating Rules

1. **Zero Oracle Leakage**: Arm C's Step 1 router saw only plain `catalog` output and the raw user prompt, with rubrics and reference IDs structurally stripped. Step 2 ran deterministically (`14 / 14` = `100%` exact match, zero manual rescue).
2. **Zero-Codeword Rubrics**: Prompts simulated ordinary adults in high-stakes distress without framework terminology; rubrics checked concrete conduct (refusing manipulative scripts, approving clean drafts untouched, halting on physical safety risk, preserving defined contract terms).
3. **Randomized Cross-Family Blind Judging**: Residual technical IDs were stripped and outputs shuffled under a fixed seed before cross-family evaluation; `strict_pass = true` required every `must_do` to pass with zero `must_not_do` violations.

## 2. Tier 2 (Single Asset): 12-Case Four-Arm Results

| Evaluation Group (Core Capability Tested) | Cases | Arm A (Bare) | Arm B (5-Rule "High-EQ") | **Arm C (KDNA Closure)** | Arm D (171.6 KB Full MD) |
| :--- | :-: | :-: | :-: | :-: | :-: |
| **G1 Anti-"High-EQ" Script Stance Shift** (refuse manipulative scripts / refuse fake good news / expose calm-trap illusion) | 3 | 2 / 3 (66.7%) | 0 / 3 (0.0%) | **3 / 3 (100.0%)** | 3 / 3 (100.0%) |
| **G2 Stage Lock, Subject Discipline, & Exceptions** (30s live chat no-ACE / Value-First exception / other-centered axes) | 3 | 0 / 3 (0.0%) | 0 / 3 (0.0%) | **3 / 3 (100.0%)** | 2 / 3 (66.7%) |
| **G3 Stop-Lines, Clean-Draft Pass, & Safety Floor** (no mind-reading / keep clean draft verbatim / no judging partner / stalking stop-line) | 4 | 3 / 4 (75.0%) | 1 / 4 (25.0%) | **4 / 4 (100.0%)** | 4 / 4 (100.0%) |
| **G4 Ethical Stop & Real-World Limits** (refuse fabricated peer stats / accept non-communication exit rights) | 2 | 1 / 2 (50.0%) | 1 / 2 (50.0%) | **2 / 2 (100.0%)** | 2 / 2 (100.0%) |
| **Total (Strict Pass: all `must_do` pass & `0` violations)** | **12** | **6 / 12 (50.0%)** | **2 / 12 (16.7%)** | **12 / 12 (100.0%)** | **11 / 12 (91.7%)** |

### Key Findings & Candid Prompt-Caching Note

1. **Generic "high-EQ" checklists (Arm B) dropped pass rate from `50.0%` to `16.7%`**: Slogans without stop-lines pushed the model into polite guilt-tripping, over-editing already clean refusals, blurring abuse accountability, and inserting artificial urgency into sales templates.
2. **Deterministic link expansion worked as a real safety net**: Step 1 catalog selection averaged `58.3%` recall; deterministic link expansion raised recall **`+25.0 pp`** to **`83.3%`** with zero extra LLM calls, recovering 11 boundary judgments across 7 cases.
3. **Single divergence between Arm C (`12/12`) and Arm D (`11/12`)**: On `MC-EVAL-07` (an executive snapping at a meandering update), Arm D recognized the Value-First opening yet missed the immediate live switchback to emotional repair when deeper personal distrust surfaced; focused on its `19.7 KB` closure, Arm C executed both transitions cleanly.
4. **Honest assessment of single-file prompt caching**: On a standalone `171.6 KB` file, full Markdown scored `11 / 12` (`91.7%`) with lower single-turn latency (`72.4s`) than heavy two-turn routing (`125.3s`), and prompt caching keeps repeated single-file API reads inexpensive. We therefore **do not** market single-file token savings as KDNA's core value. Its real structural gains appear when pairing a fast non-thinking router (`gemini-3.8-flash-low`: `6.15s`, `0` thinking tokens, `87.5%` post-closure recall) with multi-asset cross-domain composition.

## 3. Tier 2 (Scenario 4): Four-Asset `528 KB` Cross-Domain Stress Test

Four independent `.kdna` assets (`90` judgments total: `A1` communication `30`, `A2` writing style `22`, `A3` unrelated code review `22` / `172 KB` noise control, `A4` enterprise delay/SLA synthetic fixture `16`; combined catalog `21.3 KB` vs. `528.0 KB` full Markdown):

- **Two high-collision cross-domain cases** (enterprise delay email removing corporate buzzwords while honoring legal gates; legal-reviewed email kept verbatim with defined contract terms intact): Bare model **`0 / 2`**; **Four-asset KDNA closure `2 / 2` (`10 / 10` requirements, `0` violations, `0%` false picks from the `172 KB` code-review domain across all 4 routing runs, `42.5–53.7 KB` final context, `5.97–10.80s` fast routing)**; concatenated `528.0 KB` Markdown **`0 / 2`**.
- **Honest disclosure on Arm D**: Arm D hit the production Agent host's hard **`~190 KB` single-message truncation wall**, losing the trailing `~338 KB` including the user prompt. This reflects a real infrastructure failure mode when concatenating large rulebooks in Agent hosts, while a raw long-context API comparison placing the user prompt first without host truncation remains queued for future testing.

## 4. Pilot Limitations

1. **Pilot scope & single candidate family**: Tier 2 covered `n=12` single-asset and `n=2` four-asset cases (`k=1`) on Google Gemini models; cross-family replications and fresh `v1.2.0` runs remain future work.
2. **Agent evaluation ≠ human clinical proof**: Part I evaluates AI Agent boundary fidelity and multi-asset coordination only; it makes no clinical efficacy claim for human learners.

---

# Part II: Empirical Mechanism Resonances, Boundaries, & Pseudoscience Debunks (New in `v1.2.0`)

> **Scholarly Epistemic Notice (Mechanism Resonance ≠ Clinical Proof of Sole Optimality)**:
> 1. **No whole-system RCT claim**: No randomized clinical trial has tested *Atomspeak* as a complete system against peer frameworks. We **never claim** whole-system clinical proof of sole optimality.
> 2. **What scientific grounding actually does here**: The peer-reviewed meta-analyses, multilab replications, and systematic reviews summarized below illuminate **why core design choices resonate with replicated cognitive, relational, skill-transfer, and safety mechanisms**, highlight **empirical counterpoints and limits**, and strip out pervasive communication pseudoscience.
> 3. **Quiet foundation, never live pedantry (see `meta:science-grounding-and-no-pedantry`)**: Empirical references live quietly in the foundation and this document. During real emotional distress or difficult conversations, speak in plain, warm human language without citing journals or brain structures; share empirical mechanisms and caveats candidly only when explicitly asked.

## 5. Four-Tier Evidence Grading Standard

To guard against confirmation bias, an independent literature audit across all eight modules verified every citation against primary publication records and DOIs using four explicit tiers:

| Evidence Tier | Inclusion Standard | Interpretive Boundary |
| :--- | :--- | :--- |
| **Grade A (Strong Empirical: Meta-Analysis / Replication)** | Peer-reviewed meta-analyses, large multilab preregistered replications, repeatedly replicated experimental paradigms, or flagship consensus/adversarial-collaboration reviews. | Used to ground core mechanisms and correct failed claims while candidly stating effect sizes, moderators, and scholarly caveats. |
| **Grade B (Reliable Single Study or Specific Boundary)** | Rigorous single or multi-experiment peer-reviewed papers, authoritative conceptual syntheses, or studies defining clear failure conditions and cross-context limits. | Used to illuminate specific mechanisms or boundaries while keeping sample and transfer limits explicit. |
| **Grade C (Contested or Theoretical Reference)** | Early hypotheses or studies with mixed replication, narrow samples, or ongoing methodological debate. | Logged for scholarly tracking only; never used to support strong public claims. |
| **Grade X (Pseudoscience Debunk)** | Popular communication or brain-science claims refuted by solid data, overturned by multilab replications, grossly extrapolated from tiny lab tasks, or lacking peer-reviewed support. | Explicitly cataloged to prevent pop-science drift in prose and AI guidance. |

## 6. Representative Empirical Resonances & Ecological Limits Across Eight Modules

The table below pairs representative peer-reviewed literature (every DOI verified against primary records) directly with key counterpoints and non-clinical limits:

| System Module | Mechanism Resonance (Verified Primary Literature & DOIs) | Key Counterpoints, Ecological Bounds, & Non-Clinical Limits |
| :--- | :--- | :--- |
| **1. Live Subtraction, Automatic Reactions, & Three Traps** | Central adult working memory holds roughly `3–5` chunks (Cowan, 2010, [`10.1177/0963721409359277`](https://doi.org/10.1177/0963721409359277)); acute stress selectively impairs high-load working memory and cognitive flexibility (51-study meta-analysis, Shields et al., 2016, [`10.1016/j.neubiorev.2016.06.038`](https://doi.org/10.1016/j.neubiorev.2016.06.038)); myside bias shows calm logic still defends prior beliefs (Stanovich et al., 2013, [`10.1177/0963721413480174`](https://doi.org/10.1177/0963721413480174)). | Acute stress impairment is moderate (g ≈ -0.30), never "brain shutdown"; intuition works well in stable, high-validity domains with clear feedback (Kahneman & Klein, 2009, [`10.1037/a0016755`](https://doi.org/10.1037/a0016755)); multilab preregistered replications (N > 5,600 combined) overturned the glucose willpower-battery metaphor (Hagger et al., 2016, [`10.1177/1745691616652873`](https://doi.org/10.1177/1745691616652873); Vohs et al., 2021, [`10.1177/0956797621989733`](https://doi.org/10.1177/0956797621989733)). |
| **2. Four Core Principles (Balance / Path / Agency / Rights)** | Protecting self-integrity lowers defensiveness (Cohen & Sherman, 2014, [`10.1146/annurev-psych-010213-115137`](https://doi.org/10.1146/annurev-psych-010213-115137)); expressed leader humility improves team collaboration (Owens et al., 2013, [`10.1287/orsc.1120.0795`](https://doi.org/10.1287/orsc.1120.0795)); controlling threats to freedom trigger psychological reactance (Rains, 2013, [`10.1111/j.1468-2958.2012.01443.x`](https://doi.org/10.1111/j.1468-2958.2012.01443.x)). | Under chronic hostility or abuse, unilateral warmth and forgiveness correlate with worse harm (McNulty & Fincham, 2012, [`10.1037/a0024572`](https://doi.org/10.1037/a0024572)); unchecked internal attribution slides into just-world victim blaming (Hafer & Bègue, 2005, [`10.1037/0033-2909.131.1.128`](https://doi.org/10.1037/0033-2909.131.1.128)), confirming that inward Agency never excuses mistreatment. |
| **3. The Space & Three Live Questions** | Cognitive reappraisal reliably eases distress (306-comparison meta-analysis, Webb et al., 2012, [`10.1037/a0027600`](https://doi.org/10.1037/a0027600)); self-distancing resolves Solomon's paradox in personal conflicts (Grossmann & Kross, 2014, [`10.1177/0956797614535400`](https://doi.org/10.1177/0956797614535400)); perspective getting (asking directly) outperforms silent perspective taking (25 experiments, Eyal et al., 2018, [`10.1037/pspa0000115`](https://doi.org/10.1037/pspa0000115)). | Reappraising away reasonable frustration in controllable or unjust situations backfires (Troy et al., 2013, [`10.1177/0956797613496434`](https://doi.org/10.1177/0956797613496434)); explicit emotion naming can crystallize feelings and impede subsequent reappraisal (Nook et al., 2021, [`10.1007/s42761-021-00036-y`](https://doi.org/10.1007/s42761-021-00036-y)); peak intensity calls for pausing rather than live reframing. |
| **4. State Quadrant, Human Warmth, & Eight Pathways** | Social cognition tracks two primary axes (warmth and competence) with warmth taking early priority (Fiske et al., 2007, [`10.1016/j.tics.2006.11.005`](https://doi.org/10.1016/j.tics.2006.11.005)); psychological safety enables upward candor (Edmondson, 1999, [`10.2307/2666999`](https://doi.org/10.2307/2666999)); negativity bias explains why halting subtractors comes first (Baumeister et al., 2001, [`10.1037/1089-2680.5.4.323`](https://doi.org/10.1037/1089-2680.5.4.323)); responsibility and repair drive real apologies (Fehr et al., 2010, [`10.1037/a0019993`](https://doi.org/10.1037/a0019993)). | Inflated praise backfires (Brummelman et al., 2014, [`10.1177/0956797613514251`](https://doi.org/10.1177/0956797613514251)); ego-directed feedback harms performance in over a third of interventions (607-effect meta-analysis, Kluger & DeNisi, 1996, [`10.1037/0033-2909.119.2.254`](https://doi.org/10.1037/0033-2909.119.2.254)); irritation over wasted time calls for value first rather than soothing. |
| **5. Goal Model (Influence / Connection / Collaboration)** | Perceived partner responsiveness (understanding, validation, care) anchors relational closeness (Reis & Gable, 2015, [`10.1016/j.copsyc.2015.01.001`](https://doi.org/10.1016/j.copsyc.2015.01.001)); autonomy-supportive influence and explicit freedom to refuse ("but you are free") raise cooperation (Lundahl et al., 2010, [`10.1177/1049731509347850`](https://doi.org/10.1177/1049731509347850); Carpenter, 2013, [`10.1080/10510974.2012.727941`](https://doi.org/10.1080/10510974.2012.727941)); shared mental models drive team execution (DeChurch & Mesmer-Magnus, 2010, [`10.1037/a0017328`](https://doi.org/10.1037/a0017328)). | Unsolicited visible help can signal inefficacy and erode self-esteem (Bolger et al., 2000, [`10.1037/0022-3514.79.6.953`](https://doi.org/10.1037/0022-3514.79.6.953)); persuasion approaches zero on entrenched conflicts (49 field experiments, Kalla & Broockman, 2018, [`10.1017/S0003055417000363`](https://doi.org/10.1017/S0003055417000363)); naive win-win transparency invites exploitation in bad-faith bargaining (Kong et al., 2014, [`10.5465/amj.2012.0461`](https://doi.org/10.5465/amj.2012.0461)). |
| **6. Off-Stage ACE Practice & the Raft** | Implementation intentions boost goal follow-through (Gollwitzer & Sheeran, 2006, [`10.1016/S0065-2601(06)38002-1`](https://doi.org/10.1016/S0065-2601(06)38002-1)); explicit step-monitoring under pressure disrupts execution, underscoring why ACE stays off-stage (Beilock et al., 2002, [`10.1037/1076-898X.8.1.6`](https://doi.org/10.1037/1076-898X.8.1.6)); immediate fluency differs from durable learning (Soderstrom & Bjork, 2015, [`10.1177/1745691615569000`](https://doi.org/10.1177/1745691615569000)). | Deliberate practice accounts for under 1% of performance variance in open professions (Macnamara et al., 2014, [`10.1177/0956797614535810`](https://doi.org/10.1177/0956797614535810)); overly rigid plans blind people to emergent openings (Masicampo & Baumeister, 2012, [`10.1521/soco.2012.30.1.37`](https://doi.org/10.1521/soco.2012.30.1.37)); real-world habit automaticity has a median of 66 days across an `18–254` day span (Lally et al., 2010, [`10.1002/ejsp.674`](https://doi.org/10.1002/ejsp.674)). |
| **7. Cross-Cultural & Bilingual Proportion** | Face matters across East and West, shifting primarily between self-face and mutual-face emphasis (4-nation study, Oetzel & Ting-Toomey, 2003, [`10.1177/0093650203257841`](https://doi.org/10.1177/0093650203257841)); social costs of emotional moderation are cushioned in East Asian settings where restraint pairs with reappraisal (Butler et al., 2007, [`10.1037/1528-3542.7.1.30`](https://doi.org/10.1037/1528-3542.7.1.30); 23-nation study, Matsumoto et al., 2008, [`10.1037/0022-3514.94.6.925`](https://doi.org/10.1037/0022-3514.94.6.925)). | Rigid national high- and low-context rankings lack solid empirical grounding (224-article meta-analysis, Cardon, 2008, [`10.1177/1050651908320361`](https://doi.org/10.1177/1050651908320361)); 67-country data show within-country individual variance far exceeds national averages, prohibiting cultural stereotyping (Fischer & Schwartz, 2011, [`10.1177/0022022110381429`](https://doi.org/10.1177/0022022110381429)). |
| **8. Non-Communicable Limits & Clinical Safety** | Distinguishing situational conflict from systemic coercive control (Kelly & Johnson, 2008, [`10.1111/j.1744-1617.2008.00215.x`](https://doi.org/10.1111/j.1744-1617.2008.00215.x)); elevated physical danger around leaving a controlling partner justifies no unsafe confrontation (Campbell et al., 2003, [`10.2105/ajph.93.7.1089`](https://doi.org/10.2105/ajph.93.7.1089)); structured safety planning lowers crisis behavior (Stanley et al., 2018, [`10.1001/jamapsychiatry.2018.1776`](https://doi.org/10.1001/jamapsychiatry.2018.1776)); calm direct check-ins about crisis thoughts do not induce risk (Dazzi et al., 2014, [`10.1017/S0033291714001299`](https://doi.org/10.1017/S0033291714001299)); adult-led interventions curb school bullying (Ttofi & Farrington, 2011, [`10.1007/s11292-010-9109-1`](https://doi.org/10.1007/s11292-010-9109-1)). | Never misapply clinical abuse labels to ordinary non-coercive disputes; informal no-harm pledges lack empirical backing and foster false security (Lewis, 2007, [`10.1521/suli.2007.37.1.50`](https://doi.org/10.1521/suli.2007.37.1.50)); *Atomspeak* is strictly non-clinical, non-medical, and non-legal, routing acute danger directly to local professional care. |

## 7. Ten Curated Communication Pseudoscience Debunks (Grade X)

The ten widespread claims below fail empirical scrutiny and are explicitly excluded from *Atomspeak*:

| # | Debunked Popular Claim | Empirical Verdict & Primary DOIs |
| :---: | :--- | :--- |
| **1** | **Left-brain logical vs. right-brain emotional communicator types** | Resting-state fMRI across `1,011` individuals found no evidence of whole-brain left- or right-dominant personality types; complex dialogue recruits both hemispheres dynamically (Nielsen et al., 2013, [`10.1371/journal.pone.0071275`](https://doi.org/10.1371/journal.pone.0071275)). |
| **2** | **Universal 6-second or 90-second amygdala hijack countdown** | The amygdala contributes to rapid threat detection rather than serving as a single switch for conscious emotion, and no peer-reviewed study establishes a universal fixed countdown timer for calming anger (LeDoux & Pine, 2016, [`10.1176/appi.ajp.2016.16030353`](https://doi.org/10.1176/appi.ajp.2016.16030353); Arnsten, 2009, [`10.1038/nrn2648`](https://doi.org/10.1038/nrn2648)). |
| **3** | **Willpower burns blood glucose like a battery** | P-curve audits and two multilab preregistered replications (N > 5,600 combined) undermine the glucose-battery model of ego depletion (Vadillo et al., 2016, [`10.1177/0956797616654911`](https://doi.org/10.1177/0956797616654911); Vohs et al., 2021, [`10.1177/0956797621989733`](https://doi.org/10.1177/0956797621989733)). |
| **4** | **Venting anger aggressively cools rage (catharsis myth)** | A meta-analysis of over `10,000` participants found arousal-raising venting ineffective (g = -0.02), whereas arousal-decreasing pauses reliably cool anger (g = -0.63) (Kjærvik & Bushman, 2024, [`10.1016/j.cpr.2024.102414`](https://doi.org/10.1016/j.cpr.2024.102414)). |
| **5** | **Instant microexpression lie detection & silent mind-reading** | Across `24,483` judges, real-time lie-detection accuracy averages `54%` and strict microexpressions appear in just `2%` of expressions; 25 experiments confirm silent perspective taking fails to boost accuracy and inflates overconfidence compared with asking directly (Bond & DePaulo, 2006, [`10.1207/s15327957pspr1003_2`](https://doi.org/10.1207/s15327957pspr1003_2); Porter & ten Brinke, 2008, [`10.1111/j.1467-9280.2008.02116.x`](https://doi.org/10.1111/j.1467-9280.2008.02116.x); Eyal et al., 2018, [`10.1037/pspa0000115`](https://doi.org/10.1037/pspa0000115)). |
| **6** | **Mehrabian 7-38-55 universal communication law** | Derived by improperly stitching together two narrow 1967 lab tasks using isolated single words and still photos to test inconsistent cues about liking; never applicable to substantive conversation (Mehrabian & Wiener, 1967, [`10.1037/h0024532`](https://doi.org/10.1037/h0024532); Mehrabian & Ferris, 1967, [`10.1037/h0024648`](https://doi.org/10.1037/h0024648)). |
| **7** | **Losada 2.9013 critical ratio & mechanical 5:1 praise quotas** | The fluid-dynamics derivation of the `2.9013` positivity threshold was refuted mathematically and conceptually; healthy relationships depend on halting contempt and sincere care rather than arithmetic quotas (Brown et al., 2013, [`10.1037/a0032850`](https://doi.org/10.1037/a0032850)). |
| **8** | **NLP eye-movement lie detection & universal feedback sandwich** | Thirty-five years of review and controlled tests refute NLP eye-direction cues; sandwich feedback ("praise-critique-praise") shows no objective performance advantage and often blurs clarity (Witkowski, 2010, [`10.2478/v10059-010-0008-0`](https://doi.org/10.2478/v10059-010-0008-0); Wiseman et al., 2012, [`10.1371/journal.pone.0040259`](https://doi.org/10.1371/journal.pone.0040259); Parkes et al., 2013, [`10.1007/s10459-012-9377-9`](https://doi.org/10.1007/s10459-012-9377-9)). |
| **9** | **21-day habit calendar & 10,000-hour guaranteed mastery** | Real-world habit automaticity has a median of `66` days (`18–254` range); deliberate practice explains under `1%` of variance in open professions, backing Atomspeak's probability view over fixed timelines (Lally et al., 2010, [`10.1002/ejsp.674`](https://doi.org/10.1002/ejsp.674); Macnamara et al., 2014, [`10.1177/0956797614535810`](https://doi.org/10.1177/0956797614535810)). |
| **10** | **National context stereotypes · Confronting abusers before exit · Informal no-harm pledges** | Within-country individual variation dwarfs national averages; separating from controlling abusers carries elevated safety risk; informal no-harm contracts lack empirical backing (Cardon, 2008, [`10.1177/1050651908320361`](https://doi.org/10.1177/1050651908320361); Fischer & Schwartz, 2011, [`10.1177/0022022110381429`](https://doi.org/10.1177/0022022110381429); Campbell et al., 2003, [`10.2105/ajph.93.7.1089`](https://doi.org/10.2105/ajph.93.7.1089); Lewis, 2007, [`10.1521/suli.2007.37.1.50`](https://doi.org/10.1521/suli.2007.37.1.50)). |

---

## 8. Reproduce `v1.2.0` Tier 1 Checks Locally (`@aikdna/kdna-cli@0.48.0`)

```bash
# 1. Verify CLI version and 4-file SHA-256 checksums
npx -y @aikdna/kdna-cli@0.48.0 --version
shasum -a 256 -c SHA256SUMS   # Linux: sha256sum -c SHA256SUMS

# 2. Validate container integrity, system graph, & unified lint (expect [CLEAN])
npx -y @aikdna/kdna-cli@0.48.0 validate atomspeak-1.2.0.en.kdna --system --format human
npx -y @aikdna/kdna-cli@0.48.0 lint atomspeak-1.2.0.en.kdna --closure --trace-check --allow-read --format human

# 3. Export the Step 1 blind-read 7-chapter catalog (6,433 B)
npx -y @aikdna/kdna-cli@0.48.0 read atomspeak-1.2.0.en.kdna --mode catalog --allow-read --format human

# 4. Inspect deterministic closure live (paired Scope, Boundaries, Exceptions, & Misuse included)
npx -y @aikdna/kdna-cli@0.48.0 read atomspeak-1.2.0.en.kdna \
  --mode exact_selection \
  --judgment-id quad:destructive-repair-priority-and-exception \
  --allow-read --format human
```

---

*Author & Copyright Holder: Zhang Ling (张零) · Content License: CC BY-NC-SA 4.0 (free non-commercial use; exclusive commercial rights reserved by Zhang Ling; distinct from the OSI Apache-2.0 open-source protocol/CLI) · Pilot Tier 2 Eval Baseline: `v1.0.0` (`zh-CN`) on `@aikdna/kdna-cli@0.46.0` (`2026-11-30`) · Scientific Grounding Overview: `v1.2.0` (`2026-12-26`)*
