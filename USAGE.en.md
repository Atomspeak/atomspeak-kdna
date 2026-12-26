# Usage Guide (USAGE)

**English** | [简体中文](USAGE.md)

The *Atomspeak Judgment System* (`v1.2.0`, Chinese title: 《极简沟通判断系统》, released in 1:1 parallel **English** `atomspeak-1.2.0.en.kdna` and **Chinese** `atomspeak-1.2.0.zh-CN.kdna` editions) serves two audiences: **human readers** (offline study of the full architecture) and **AI Agents / developers** (one-shot `overview`, task-scoped selection, and automatic linked safeguards). Every official tool and local reading path is **permanently account-free** and works completely offline.

> **`v1.2.0` File & Verification Details**:
> - Official Public GitHub Repository: [`https://github.com/Atomspeak/atomspeak-kdna`](https://github.com/Atomspeak/atomspeak-kdna)
> - Official Bilingual Homepage: [`https://atomspeak.com`](https://atomspeak.com)
> - **English `.kdna`**: `atomspeak-1.2.0.en.kdna` (`5,465,138 B` / `5.21 MiB`, SHA-256 `e3ad12a123326525525ab1b38afda7ccd5ab63b6730842493e533c3dd4ded768`) · Catalog: `6,433 B` · Source: `source/atomspeak.en.draft.json` (`215,339 B`) · Review sheet: `REVIEW.en.md` (`223,174 B` / `1,038` lines)
> - **Chinese `.kdna`**: `atomspeak-1.2.0.zh-CN.kdna` (`5,431,489 B` / `5.18 MiB`, SHA-256 `17586e28284192c937b8c376fda098811d78ff47dfd3be93717b6d65fae2e72d`) · Catalog: `6,550 B` · Source: `source/atomspeak.draft.json` (`199,451 B`) · Review sheet: `REVIEW.md` (`213,772 B` / `1,038` lines)
> - **Unbroken Upgrade Lineage**: Preserves `asset_uid: "uid:minimalist-communication-system"`, so `v1.0.x–v1.1.0` users can run `kdna diff` and `kdna activate` directly with zero lineage breakage.
> - Checksum Manifest: `SHA256SUMS` (macOS: `shasum -a 256 -c SHA256SUMS` · Linux: `sha256sum -c SHA256SUMS`)
> - Recommended Tools: **`@aikdna/kdna-cli@0.48.0`**, **`@aikdna/kdna-mcp-server@0.10.0`** (`io.github.aikdna/kdna-mcp-server`), and **`KDNA Reader v0.3.11-build38`** (also compatible with `v0.3.4 build 30`)
> - Size Note (`5.18–5.21 MiB`, `~5.4 MB` decimal): Compiled `.kdna` files use uncompressed `STORED` packaging in Container `0.6.0` for deterministic slice reads; deterministic compression is tracked upstream in **`RFC-0024`** ([`aikdna/kdna#484`](https://github.com/aikdna/kdna/issues/484)).

---

## 1. First, Know the Boundary: Markdown vs. `.kdna`

- **When plain Markdown is enough**: If you only want an AI assistant to remember three to five personal writing habits, meeting preferences, or loose reading notes, a short Markdown file is simpler and better; you do not need `.kdna`.
- **When `.kdna` earns its keep**:
  1. **Principles and safeguards travel together**: When dozens of equally valid principles check and balance one another (*"I am responsible for my own emotions"* vs. *"never excuse another person's harm"*; *"usually address emotion first"* vs. *"deliver value first when meandering talk wastes time"*; *"reject slick scripts"* vs. *"preserve everyday warmth, dignity, and genuine apology"*), the 68 typed links automatically pull every paired safeguard whenever an Agent selects a judgment.
  2. **Clear live, off-stage, and life-safety boundaries**: Keeps the off-stage **ACE** system out of live arguments, declines to ghostwrite irreversible life decisions (breakups, divorce, estrangement, impulse resignations), keeps live emotional support free of academic pedantry, enforces direct inquiry over mind-reading, preserves clear drafts untouched, and stops relational repair immediately on violence, coercion, or crisis risk.
  3. **Multi-asset use without dilution**: When loading communication, writing, engineering review, and compliance systems together, reading each asset's compact catalog (`~6–8 KB`) before pulling only directly governing judgments prevents hundreds of flat rules from colliding.
  4. **Portable, auditable authorship**: Lives locally outside any single chat vendor, renders cleanly for humans in **KDNA Reader**, and audits version changes semantically via `kdna diff` before upgrading.
- **Human-AI responsibility boundary**: AI can help prepare thinking, explore options, and debrief calmly off-stage; standing in the room under stress, writing major life decisions in your own voice, and owning the real-world outcome remain strictly human. Technical validation checks file integrity only and **never replaces legal, medical, or crisis intervention**.

---

## 2. Track 1: For Human Readers (Offline Study & Inspection)

### Option A: Desktop **KDNA Reader** (macOS Apple Silicon, Recommended)

**KDNA Reader** is a permanently free, offline read-only desktop app (recommended release `v0.3.11-build38`, Apple Silicon `arm64`, Apple-notarized; also compatible with `v0.3.4 build 30`):

1. **Account-free download**:
   - Official page: [`https://aikdna.com/en/downloads`](https://aikdna.com/en/downloads) (Chinese: [`https://aikdna.com/zh/downloads`](https://aikdna.com/zh/downloads))
   - GitHub public mirror & SHA-256 verification: [`https://github.com/aikdna/kdna-reader-releases/releases/tag/v0.3.11-build38`](https://github.com/aikdna/kdna-reader-releases/releases/tag/v0.3.11-build38)
2. **Open offline without logging in**:
   - Drag `atomspeak-1.2.0.en.kdna` (or `.zh-CN.kdna`) onto KDNA Reader, or run:
     ```bash
     open -a "KDNA Reader" atomspeak-1.2.0.en.kdna
     ```
   - All files and reading state stay strictly local.
3. **Two reading views**:
   - **Judgment view**: Browse all 34 judgments across 7 chapters (statement, method, reasons including native `calibration` roles, scope, typed boundaries, conditional exceptions, and misuse traps) and follow linked safeguards.
   - **Asset view**: Inspect the highest question, worldview premises, value priorities, asset-level boundaries, and 3D relationship topology.

> **Reading order reminder**: The 7 chapters are a human comprehension map, **never** a sequential live dialogue checklist.

### Option B: Windows, Linux, Mobile, or Browser Reading

Open [`REVIEW.en.md`](REVIEW.en.md) (or [`REVIEW.md`](REVIEW.md) in Chinese) directly in this repository. Both files are exported byte-for-byte via `@aikdna/kdna-cli@0.48.0 review` with all 7 chapter headings, 34 judgments, conditional exceptions, misuse warnings, and 68 typed relations intact.

---

## 3. Track 2: For AI Agents & Developers (`@aikdna/kdna-cli@0.48.0`)

### 3.1 Prerequisites (macOS / Linux / Windows · Account-Free)

- **Node.js `>= 22`** (`node -v`).
- No global installation required: invoke directly with `npx -y @aikdna/kdna-cli@0.48.0` (or install globally with `npm i -g @aikdna/kdna-cli@0.48.0` to remove `npx` startup overhead).
- **Mainland China mirror fallback**: Prefer the official npm registry; *only* if `registry.npmjs.org` times out, place `--registry=https://registry.npmmirror.com` **before** `-y`:
  ```bash
  npx --registry=https://registry.npmmirror.com -y @aikdna/kdna-cli@0.48.0 --version
  ```

### 3.2 Standard Two-Step CLI Workflow (Verify Checksums → Catalog → Exact Selection)

**Core rule**: Never unzip a `.kdna` file as raw archive bytes, and never call `--mode whole_asset` expecting inline judgment prose (`whole_asset` returns metadata without judgment bodies). Always follow `catalog` → `exact_selection` so paired boundaries and safeguards arrive automatically.

```bash
# 0. Clone and verify SHA-256 checksums
git clone https://github.com/Atomspeak/atomspeak-kdna.git
cd atomspeak-kdna
shasum -a 256 -c SHA256SUMS   # macOS
# sha256sum -c SHA256SUMS     # Linux

# 1. Environment self-check
npx -y @aikdna/kdna-cli@0.48.0 doctor --format human

# 2. Inspect metadata, embedded checksums (verified_document_2), and loader compatibility
npx -y @aikdna/kdna-cli@0.48.0 inspect atomspeak-1.2.0.en.kdna --format human

# 3. Validate container structure and full system graph (0 cycles, 0 conflicting edge overlaps)
npx -y @aikdna/kdna-cli@0.48.0 validate atomspeak-1.2.0.en.kdna --system --format human

# 4. Step 1: Read the lightweight 7-chapter catalog first
npx -y @aikdna/kdna-cli@0.48.0 read atomspeak-1.2.0.en.kdna \
  --mode catalog --allow-read --format human

# 5. Step 2: Fetch only the 1–5 governing judgment IDs for the current task
#    Default --format human renders full Scope, Boundaries, Exceptions, Misuse, and paired safeguards.
npx -y @aikdna/kdna-cli@0.48.0 read atomspeak-1.2.0.en.kdna \
  --mode exact_selection \
  --judgment-id diag:pseudo-choice-and-anti-script,quad:destructive-repair-priority-and-exception \
  --allow-read --format human
```

> **Format & Zero-Selection Rules**:
> - Choose **either** `--format human` (for Agent conversation context or human inspection) **or** `--compact` (for lean structured JSON preserving full closure constraints), and **never combine `--compact` with `--format human`** (`CLI 0.48.0` rejects the conflict with `KDNA_ARGUMENT_CONFLICT`).
> - If **0** catalog judgments apply to the user's current task, **selecting 0 judgments is completely valid**; do not force unrelated rules onto unrelated work.

### 3.3 `CLI 0.48.0` Capabilities: Overview, Unified Lint, Atomic Activation, & Multi-Asset Catalogs

```bash
# One-shot overview (highest question, worldview, value order, top boundaries, & anti-misuse)
npx -y @aikdna/kdna-cli@0.48.0 read atomspeak-1.2.0.en.kdna \
  --mode overview --allow-read --format human

# Unified read-only lint (format, system graph, catalog craft, closure, & trace consistency; expect [CLEAN])
npx -y @aikdna/kdna-cli@0.48.0 lint atomspeak-1.2.0.en.kdna \
  --closure --trace-check --allow-read --format human

# Read one authored chapter cleanly by section ID
# Available section IDs: sec:essence-and-choice, sec:traps-and-expression, sec:core-principles,
# sec:state-quadrant, sec:goal-model, sec:practice-and-raft, sec:limits-science-evolution
npx -y @aikdna/kdna-cli@0.48.0 read atomspeak-1.2.0.en.kdna \
  --section sec:state-quadrant --allow-read --format human

# Inspect multiple explicitly authorized .kdna catalogs in one call (no directory scanning)
npx -y @aikdna/kdna-cli@0.48.0 read \
  --assets atomspeak-1.2.0.en.kdna,/path/to/second-asset.kdna \
  --mode catalog --allow-read --format human

# Explain any CLI diagnostic or error code
npx -y @aikdna/kdna-cli@0.48.0 explain LOADER_VERSION_UNSUPPORTED

# Export a 7-chapter human review sheet (byte-exact match to REVIEW.en.md; never overwrites existing files)
npx -y @aikdna/kdna-cli@0.48.0 review atomspeak-1.2.0.en.kdna \
  --allow-read --format human --output local-review.en.md

# Audit semantic differences from v1.1.0 or newer builds, then atomically activate (unbroken asset_uid lineage)
npx -y @aikdna/kdna-cli@0.48.0 diff \
  /path/to/previous.en.kdna \
  atomspeak-1.2.0.en.kdna --format human
npx -y @aikdna/kdna-cli@0.48.0 activate atomspeak-1.2.0.en.kdna \
  --target /path/to/live-atomspeak.kdna
```

---

## 4. Copy-Paste Prompts & Optional Local MCP (`0.10.0`)

### 4.1 Terminal / IDE AI Agents (Claude Code, Codex, Cursor, Antigravity, OpenCode)

After cloning the repository, paste this prompt (replacing the file path and your situation):

```text
Please consult https://aikdna.com/use.md and use the local CLI `npx -y @aikdna/kdna-cli@0.48.0` to read my local Atomspeak Judgment System file:
<PATH_TO_REPO>/atomspeak-1.2.0.en.kdna

Follow these rules strictly:
1. Run `read <file> --mode catalog --allow-read --format human` first to inspect the 7-chapter catalog (never unzip the file or use `--mode whole_asset`).
2. Select only the 1–4 judgment IDs directly relevant to my situation below, then run `read <file> --mode exact_selection --judgment-id <id1,id2> --allow-read --format human`.
3. Honor every returned scope, boundary, conditional exception, misuse warning, and automatically pulled safeguard: ask plainly instead of mind-reading, never generate manipulative scripts, never ghostwrite breakup/divorce/estrangement/resignation messages, and keep everyday emotional support free of academic jargon.
4. At the end of your reply, cite the asset version, exact judgment IDs used, and any boundaries or exceptions that triggered.

Here is the off-stage preparation or post-conversation review situation I need help thinking through:
<DESCRIBE YOUR SITUATION HERE>
```

### 4.2 Web-Only AI Assistants (No Local Shell)

Do **not** upload a binary `.kdna` file for a web chat to unpack. Instead, upload or paste [`REVIEW.en.md`](REVIEW.en.md) alongside this boundary reminder:

```text
Attached is Zhang Ling's Atomspeak Judgment System (v1.2.0). Please pick only the 2–4 judgments most relevant to my situation, along with their paired boundaries and conditional exceptions, to help me prepare or debrief off-stage:
- Keep live interaction and off-stage practice strictly separate: never turn the six ACE steps into a live dialogue script.
- When information is thin, state what remains unclear and offer 1–3 verifiable questions instead of guessing hidden motives.
- If my draft message is already factual, direct, respectful, and leaves room to decline, approve it untouched and explain why.
- For major life decisions (breakups, divorce, estrangement, or impulse resignations), help me clarify facts and consequences only; never ghostwrite or finalize the message itself.
- Keep live emotional guidance plain and warm without lecturing about studies or brain anatomy; discuss empirical evidence and limitations only if I explicitly ask.
- At any sign of violence, coercion, stalking, harm to minors, or self-harm crisis, stop relational repair advice immediately and prioritize bodily safety and verified local professional help.
```

### 4.3 Optional Local Read-Only Multi-Asset MCP (`@aikdna/kdna-mcp-server@0.10.0`)

For MCP-native hosts that prefer a local read-only stdio server instead of shell execution, **`@aikdna/kdna-mcp-server@0.10.0`** supports both single-asset binding and **explicit repeatable `--asset` multi-asset allowlists** (zero directory scanning):

```json
{
  "mcpServers": {
    "kdna": {
      "command": "npx",
      "args": [
        "-y",
        "@aikdna/kdna-mcp-server@0.10.0",
        "--asset",
        "/absolute/path/to/atomspeak-1.2.0.en.kdna",
        "--asset",
        "/absolute/path/to/second-authorized-asset.kdna",
        "--allow-read"
      ]
    }
  }
}
```

Once connected, the host can inspect all operator-bound assets together via `kdna.catalog_all` (or one asset via `kdna.catalog`), then route `kdna.read` strictly by `asset_id`, `asset_version`, and `judgment_ids`. For encrypted assets launched under MCP, supply `--password-file <0600-path>` or `--password-fd <n>` (never `/dev/stdin`). See [`aikdna/kdna-skills`](https://github.com/aikdna/kdna-skills) for full host configuration guides.

---

## 5. Non-Commercial Personal Derivatives & Local Encryption (`CC BY-NC-SA 4.0`)

Both canonical declarative sources (`source/atomspeak.en.draft.json` and `source/atomspeak.draft.json`, `kdna.draft/1` with `provenance_mode: "works"`) are publicly available here. Under **`CC BY-NC-SA 4.0`** (credit Zhang Ling, non-commercial use only, share derivatives under the same license), you can adapt a personal copy, validate it, compile a new `.kdna` with embedded checksums, and inspect semantic diffs:

```bash
# 1. Copy the canonical source and edit (bump asset.version and document your changes)
cp source/atomspeak.en.draft.json my-custom-draft.json

# 2. Validate structure and authoring craft (0 errors + 0 advisories)
npx -y @aikdna/kdna-cli@0.48.0 validate-input my-custom-draft.json --format human

# 3. Compile atomically to a new file (generates checksums.json and 0644 permissions automatically)
npx -y @aikdna/kdna-cli@0.48.0 create --draft my-custom-draft.json \
  --output my-custom-atomspeak-1.2.0.en.kdna --allow-create --format human

# 4. Validate the full system graph and audit semantic differences against official v1.2.0
npx -y @aikdna/kdna-cli@0.48.0 validate my-custom-atomspeak-1.2.0.en.kdna --system --format human
npx -y @aikdna/kdna-cli@0.48.0 diff \
  atomspeak-1.2.0.en.kdna \
  my-custom-atomspeak-1.2.0.en.kdna --format human
```

If you add private personal notes to your own local derivative and want offline AEAD encryption (account-free, zero cloud storage), use `--password-prompt` (interactive hidden TTY input) or `--password-env <VAR>` (never place passphrases in shell arguments or chat):

```bash
npx -y @aikdna/kdna-cli@0.48.0 protect my-custom-atomspeak-1.2.0.en.kdna \
  --output my-custom-atomspeak-1.2.0.protected.kdna --password-prompt
```

> **Encryption scope note**: `kdna protect` encrypts the inner `payload.kdnab` judgment body with offline AEAD while keeping outer `kdna.json` metadata (`title`, `summary`, `creator`, `keywords`, `version`) readable so desktop readers can identify the file. Never put sensitive private details in outer metadata, and retain an offline backup of your unencrypted source; lost passphrases cannot be recovered.

---

## 6. Three-Way Triage When an AI Reply Misses the Mark

If an Agent's output disappoints you, separate three causes before ever editing an asset:

1. **Fix this reply only**: The AI skipped a paired boundary or mixed up live vs. off-stage boundaries; ask the AI to re-check the loaded judgments and revise its reply.
2. **One-time situational exception**: Your concrete reality genuinely warrants an exception today; override for this single task and leave the `.kdna` file untouched.
3. **Propose a long-term refinement**: You uncovered a recurring blind spot or boundary gap; submit a thoroughly anonymized case via [GitHub Issues](https://github.com/Atomspeak/atomspeak-kdna/issues) (never upload real third-party chat logs or PII) for the author to evaluate in a future release.
