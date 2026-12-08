# Usage Guide (USAGE)

**English** | [简体中文](USAGE.md)

The *Minimalist Communication Judgment System* (`v1.0.4`, released in parallel **English** `minimalist-communication-system-1.0.4.en.kdna` and **Chinese** `minimalist-communication-system-1.0.4.zh-CN.kdna` editions) serves two audiences: **human readers** (offline study of the full architecture and topology) and **AI Agents / developers** (one-shot `overview`, task-scoped selection, and deterministic "accelerator–brake" graph closure). Every official tool and local reading workflow is **permanently account-free** and runs completely offline.

> **`v1.0.4` Artifact Coordinates (Built & Verified with `@aikdna/kdna-cli@0.47.7` · Both Editions `kdna lint [CLEAN]`)**:
> - Official Public GitHub Repository: [`https://github.com/Atomspeak/atomspeak-kdna`](https://github.com/Atomspeak/atomspeak-kdna)
> - Official Bilingual Homepage: [`https://atomspeak.github.io/?lang=en`](https://atomspeak.github.io/?lang=en)
> - **English `.kdna`**: `minimalist-communication-system-1.0.4.en.kdna` (`3,547,988 B` / `3.38 MiB`, SHA-256 `959b943ee8dcacf89ec2aa82a40c3145c79b085bdeb010c25f814ecdd4137f7e`) · Catalog: `7,474 B` (`3.94%` of review) · Source: `source/minimalist-communication-system.en.draft.json` (`177,912 B`) · Review sheet: `REVIEW.en.md` (`189,742 B` / `893` lines)
> - **Chinese `.kdna`**: `minimalist-communication-system-1.0.4.zh-CN.kdna` (`3,509,712 B` / `3.35 MiB`, SHA-256 `33d91b45d22977a6235db106edfad98d9899ec7462305f06c6b94c6b2a58878c`) · Catalog: `6,725 B` (`3.84%` of review) · Source: `source/minimalist-communication-system.draft.json` (`160,510 B`) · Review sheet: `REVIEW.md` (`174,995 B` / `893` lines)
> - Checksum Manifest: `SHA256SUMS` (macOS: `shasum -a 256 -c SHA256SUMS` · Linux: `sha256sum -c SHA256SUMS`)
> - Recommended Runtime: **`@aikdna/kdna-cli@0.47.7`** (`Core 0.37.16` + `Read 0.13.10`) & **`@aikdna/kdna-mcp-server@0.8.11`** (Official MCP Registry: `io.github.aikdna/kdna-mcp-server`); explicit `asset_uid: uid:minimalist-communication-system`, `51` typed edges, `46` typed boundaries, `5` conditional exceptions, `checksums: verified_document_2`, `min_loader_version: "0.37.11"` zero-banner compatible with `KDNA Reader v0.3.7-build33` and frozen `v0.3.4 build 30`
> - Artifact Size Note (`~3.5 MB`): Compiled `.kdna` binaries (`3.35–3.38 MiB`) are ~20× larger than the plain JSON drafts because Container `0.6.0` uses uncompressed `STORED` packaging to support deterministic slice reads; deterministic container compression is evolving upstream in **`RFC-0024`** ([`aikdna/kdna#484`](https://github.com/aikdna/kdna/issues/484)).

---

## 1. First, Know the Boundary: Markdown vs. `.kdna`

- **When plain Markdown is enough**: If you only want an AI assistant to remember three to five personal writing habits, meeting preferences, or loose reading notes, a short Markdown file is simpler and better—you do not need `.kdna`.
- **When `.kdna` earns its keep**:
  1. **System-level tension & deterministic "Accelerator–Brake" closure**: When dozens of equally valid principles check and balance one another (*"I am responsible for my own emotions"* vs. *"never excuse another person's harm"*; *"usually address emotion first"* vs. *"deliver value first when meandering talk wastes time"*), the typed relationship graph automatically pulls every paired brake whenever an Agent selects an accelerator. On **`@aikdna/kdna-cli@0.47.7`**, default `--format human` (and `--compact` JSON) preserves **full closure `Scope`, `Boundaries`, `Exceptions`, `Misuse`, and inline `Qualified by:` links** out of the box—no `--view raw` workaround required.
  2. **Hard stage isolation & safety valves**: Stops an Agent from dragging the off-stage **ACE** training scaffold into a live argument, enforces anti-mind-reading verification when facts are missing, protects clear expression from needless rewriting, and trips the **Absolute Safety Circuit Breaker** on violence or coercion.
  3. **Multi-asset composition without dilution**: When loading communication, writing, engineering review, and compliance systems together, reading each asset's compact catalog (`~7–8 KB`) before pulling only directly governing judgments prevents hundreds of flat rules from colliding or hitting host message limits.
  4. **Portable, auditable authorship**: Lives locally outside any single chat vendor, renders cleanly for humans in **KDNA Reader**, and audits version changes semantically via `kdna diff` before upgrading.
- **Human–AI responsibility boundary**: AI can help prepare wording, simulate options, and debrief calmly off-stage; standing in the room under stress, holding back an old automatic reaction, and owning the real-world outcome remains strictly human. Technical validation verifies file integrity and graph closure only—it **never grants external action authority and never replaces legal, medical, or crisis intervention**.

---

## 2. Track 1: For Human Readers (Offline Study & Inspection)

### Option A: Desktop **KDNA Reader** (macOS Apple Silicon, Recommended)

**KDNA Reader** is a permanently free, offline read-only desktop app (recommended release `v0.3.7-build33`, Apple Silicon `arm64`, Apple-notarized; `v1.0.4` targets `min_loader_version: "0.37.11"` and opens with **0 warning banners** on both `v0.3.7-build33` and the frozen `v0.3.4 build 30` baseline):

1. **Account-free download**:
   - Official page: [`https://aikdna.com/en/downloads`](https://aikdna.com/en/downloads) (Chinese: [`https://aikdna.com/zh/downloads`](https://aikdna.com/zh/downloads))
   - GitHub public mirror & SHA-256 verification: [`https://github.com/aikdna/kdna-reader-releases/releases/tag/v0.3.7-build33`](https://github.com/aikdna/kdna-reader-releases/releases/tag/v0.3.7-build33)
2. **Open offline without logging in**:
   - Drag `minimalist-communication-system-1.0.4.en.kdna` (or `.zh-CN.kdna`) onto KDNA Reader, or run:
     ```bash
     open -a "KDNA Reader" minimalist-communication-system-1.0.4.en.kdna
     ```
   - All files and reading state stay strictly local.
3. **Two reading views**:
   - **Judgment view**: Browse all 30 judgments across 6 chapters—statement, accepted cost, method, reasons (including native `calibration` roles), scope, boundaries (including native `exclude` / `out_of_domain` effects), conditional exceptions, and misuse traps—and jump along typed edges to paired brakes.
   - **Asset view**: Inspect the highest question, worldview premises, value priorities, asset-level boundaries, and 3D relationship topology.

> **Reading order reminder**: The 6 chapters are a human comprehension map, **never** a sequential live dialogue checklist.

### Option B: Windows, Linux, Mobile, or Browser Reading

Open [`REVIEW.en.md`](REVIEW.en.md) (or [`REVIEW.md`](REVIEW.md) in Chinese) directly in this repository—exported byte-for-byte via `@aikdna/kdna-cli@0.47.7 review` with all 6 chapter headings, 30 judgments, conditional exceptions, misuse warnings, and typed relations intact.

---

## 3. Track 2: For AI Agents & Developers (`@aikdna/kdna-cli@0.47.7`)

### 3.1 Prerequisites (macOS / Linux / Windows · Account-Free)

- **Node.js `>= 22`** (`node -v`).
- No global installation required: invoke directly with `npx -y @aikdna/kdna-cli@0.47.7` (or install globally with `npm i -g @aikdna/kdna-cli@0.47.7` to eliminate `npx` startup overhead).
- **Mainland China mirror fallback**: Prefer the official npm registry; *only* if `registry.npmjs.org` times out, place `--registry=https://registry.npmmirror.com` **before** `-y`:
  ```bash
  npx --registry=https://registry.npmmirror.com -y @aikdna/kdna-cli@0.47.7 --version
  ```

### 3.2 Standard Two-Step CLI Workflow (Verify Checksums → Catalog → Exact Selection)

**Core discipline**: Never unzip a `.kdna` file as raw archive bytes, and never call `--mode whole_asset` expecting inline judgment prose (`whole_asset` returns governance metadata and deferred handles with zero judgment bodies). Always follow `catalog` → `exact_selection` so deterministic brake closure fires every time.

```bash
# 0. Clone and verify SHA-256 checksums
git clone https://github.com/Atomspeak/atomspeak-kdna.git
cd atomspeak-kdna
shasum -a 256 -c SHA256SUMS   # macOS
# sha256sum -c SHA256SUMS     # Linux

# 1. Environment self-check (available since CLI 0.47.0)
npx -y @aikdna/kdna-cli@0.47.7 doctor --format human

# 2. Inspect metadata, embedded checksums (verified_document_2), and loader compatibility
npx -y @aikdna/kdna-cli@0.47.7 inspect minimalist-communication-system-1.0.4.en.kdna --format human

# 3. Validate container structure and full system graph (0 cycles, 0 conflicting edge overlaps)
npx -y @aikdna/kdna-cli@0.47.7 validate minimalist-communication-system-1.0.4.en.kdna --system --format human

# 4. Step 1: Read the lightweight 6-chapter catalog first
npx -y @aikdna/kdna-cli@0.47.7 read minimalist-communication-system-1.0.4.en.kdna \
  --mode catalog --allow-read --format human

# 5. Step 2: Fetch only the 1–5 governing judgment IDs for the current task
#    CLI 0.47.7 renders full Scope, Boundaries, Exceptions, Misuse, and inline Qualified by:
#    links for both selected judgments AND automatically pulled closure brakes by default.
npx -y @aikdna/kdna-cli@0.47.7 read minimalist-communication-system-1.0.4.en.kdna \
  --mode exact_selection \
  --judgment-id diag:pseudo-choice-and-anti-script,quad:destructive-repair-priority-and-exception \
  --allow-read --format human
```

> **Format & Zero-Selection Rules**:
> - Choose **either** `--format human` (for Agent conversation context or human inspection) **or** `--compact` (for lean structured JSON preserving full closure constraints)—**never combine `--compact` with `--format human`** (`CLI 0.47.7` explicitly rejects the conflict with `KDNA_ARGUMENT_CONFLICT`).
> - If **0** catalog judgments apply to the user's current task, **selecting 0 judgments is completely valid**—do not force unrelated rules onto unrelated work.

### 3.3 `CLI 0.47.7` Capabilities: Overview, Unified Lint, Atomic Activation & Multi-Asset Catalogs

```bash
# One-shot overview (highest question, worldview, value order, top boundaries & anti-misuse)
npx -y @aikdna/kdna-cli@0.47.7 read minimalist-communication-system-1.0.4.en.kdna \
  --mode overview --allow-read --format human

# Unified read-only lint (format, system graph, catalog craft & closure floor; expect [CLEAN])
npx -y @aikdna/kdna-cli@0.47.7 lint minimalist-communication-system-1.0.4.en.kdna --format human

# Read one authored chapter cleanly by section ID
# Available section IDs: sec:essence-and-choice, sec:traps-and-gap, sec:core-principles,
# sec:state-quadrant, sec:goal-model, sec:training-boundaries-meta
npx -y @aikdna/kdna-cli@0.47.7 read minimalist-communication-system-1.0.4.en.kdna \
  --section sec:state-quadrant --allow-read --format human

# Inspect multiple explicitly authorized .kdna catalogs in one call (no directory scanning)
npx -y @aikdna/kdna-cli@0.47.7 read \
  --assets minimalist-communication-system-1.0.4.en.kdna,/path/to/second-asset.kdna \
  --mode catalog --allow-read --format human

# Explain any CLI diagnostic or error code
npx -y @aikdna/kdna-cli@0.47.7 explain LOADER_VERSION_UNSUPPORTED

# Export a 6-chapter human review sheet (byte-exact match to REVIEW.en.md; never overwrites existing files)
npx -y @aikdna/kdna-cli@0.47.7 review minimalist-communication-system-1.0.4.en.kdna \
  --allow-read --format human --output local-review.en.md

# Audit semantic differences before upgrading, then atomically activate with automatic read-only archive & rollback support
npx -y @aikdna/kdna-cli@0.47.7 diff \
  minimalist-communication-system-1.0.4.en.kdna \
  /path/to/next-release.en.kdna --format human
npx -y @aikdna/kdna-cli@0.47.7 activate /path/to/next-release.en.kdna \
  --target /path/to/live-minimalist-communication.kdna
```

---

## 4. Copy-Paste Prompts & Optional Local MCP (`0.8.11`)

### 4.1 Terminal / IDE AI Agents (Claude Code, Codex, Cursor, Antigravity, OpenCode)

After cloning the repository, paste this prompt (replacing the file path and your situation):

```text
Please consult https://aikdna.com/use.md and use the local CLI `npx -y @aikdna/kdna-cli@0.47.7` to read my local Minimalist Communication Judgment System file:
<PATH_TO_REPO>/minimalist-communication-system-1.0.4.en.kdna

Follow these rules strictly:
1. Run `read <file> --mode catalog --allow-read --format human` first to inspect the 6-chapter catalog (never unzip the file or use `--mode whole_asset`).
2. Select only the 1–4 judgment IDs directly relevant to my situation below, then run `read <file> --mode exact_selection --judgment-id <id1,id2> --allow-read --format human`.
3. Honor every returned scope, boundary, conditional exception (When / Replacement limit), misuse warning, and automatically closed brake. When facts are insufficient, stop and mark unknowns instead of mind-reading; never generate manipulative scripts.
4. At the end of your reply, cite the asset version, exact judgment IDs used, and any boundaries or exceptions that triggered.

Here is the off-stage preparation or post-conversation review situation I need help thinking through:
<DESCRIBE YOUR SITUATION HERE>
```

### 4.2 Web-Only AI Assistants (No Local Shell)

Do **not** upload a binary `.kdna` file for a web chat to unpack. Instead, upload or paste [`REVIEW.en.md`](REVIEW.en.md) (or relevant chapters from it) alongside this boundary reminder:

```text
Attached is Zhang Ling's Minimalist Communication Judgment System (v1.0.4). Please pick only the 2–4 judgments most relevant to my situation—along with their paired brakes and conditional exceptions—to help me prepare or debrief off-stage:
- Keep live interaction and off-stage training strictly separate: never turn the ACE six-step scaffold into a live dialogue script.
- When information is thin, state what is unknown and offer 1–3 verifiable questions instead of guessing hidden motives.
- If my draft message is already factual, direct, respectful, and leaves room for the other person to respond, approve it untouched and explain why.
- At any sign of violence, coercion, stalking, or unlawful harm, stop relational repair advice immediately and prioritize physical safety and professional help.
```

### 4.3 Optional Local Read-Only Multi-Asset MCP (`@aikdna/kdna-mcp-server@0.8.11`)

For MCP-native hosts that prefer a local read-only stdio server instead of shell execution, **`@aikdna/kdna-mcp-server@0.8.11`** (bound directly to **`@aikdna/kdna-cli@0.47.7`** / `Core 0.37.12` / `Read 0.13.6`) supports both single-asset binding and **explicit repeatable `--asset` multi-asset allowlists** (zero directory scanning):

```json
{
  "mcpServers": {
    "kdna": {
      "command": "npx",
      "args": [
        "-y",
        "@aikdna/kdna-mcp-server@0.8.11",
        "--asset",
        "/absolute/path/to/minimalist-communication-system-1.0.4.en.kdna",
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

Both canonical declarative sources (`source/minimalist-communication-system.en.draft.json` and `source/minimalist-communication-system.draft.json`, `kdna.draft/1` with `provenance_mode: "works"`) are publicly available here. Under **`CC BY-NC-SA 4.0`** (credit Zhang Ling, non-commercial use only, share derivatives under the same license), you can adapt a personal copy, validate it, compile a new `.kdna` with embedded checksums, and inspect semantic diffs:

```bash
# 1. Copy the canonical source and edit (bump asset.version and document your changes)
cp source/minimalist-communication-system.en.draft.json my-custom-draft.json

# 2. Validate structure and authoring craft (0 errors + 0 advisories)
npx -y @aikdna/kdna-cli@0.47.7 validate-input my-custom-draft.json --format human

# 3. Compile atomically to a new file (generates checksums.json and 0644 permissions automatically)
npx -y @aikdna/kdna-cli@0.47.7 create --draft my-custom-draft.json \
  --output my-custom-comm-1.0.4.en.kdna --allow-create --format human

# 4. Validate the full system graph and audit semantic differences against official v1.0.4
npx -y @aikdna/kdna-cli@0.47.7 validate my-custom-comm-1.0.4.en.kdna --system --format human
npx -y @aikdna/kdna-cli@0.47.7 diff \
  minimalist-communication-system-1.0.4.en.kdna \
  my-custom-comm-1.0.4.en.kdna --format human
```

If you add private personal notes to your own local derivative and want offline AEAD encryption (account-free, zero cloud storage), use `--password-prompt` (interactive hidden TTY input) or `--password-env <VAR>` (never place passphrases in shell arguments or chat):

```bash
npx -y @aikdna/kdna-cli@0.47.7 protect my-custom-comm-1.0.4.en.kdna \
  --output my-custom-comm-1.0.4.protected.kdna --password-prompt
```

> **Encryption scope note**: `kdna protect` encrypts the inner `payload.kdnab` judgment body with offline AEAD while keeping outer `kdna.json` metadata (`title`, `summary`, `creator`, `keywords`, `version`) readable so desktop readers can identify the file. Never put sensitive private details in outer metadata, and retain an offline backup of your unencrypted source—lost passphrases cannot be recovered.

---

## 6. Three-Way Triage When an AI Reply Misses the Mark

If an Agent's output disappoints you, separate three causes before ever editing an asset:

1. **Fix this reply only**: The AI skipped a closed brake or mixed up live vs. off-stage boundaries → ask the AI to re-check the loaded judgments and revise its reply.
2. **One-time situational exception**: Your concrete reality genuinely warrants an exception today → override for this single task and leave the `.kdna` file untouched.
3. **Propose a long-term refinement**: You uncovered a recurring blind spot or boundary gap → submit a thoroughly anonymized case via [GitHub Issues](https://github.com/Atomspeak/atomspeak-kdna/issues) (never upload real third-party chat logs or PII) for the author to evaluate in a future release.
