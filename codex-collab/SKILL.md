---
name: codex-collab
description: >-
  Orchestrate Gemini (as director) and OpenAI Codex CLI (as rigorous specialist)
  in a single-entry multi-model workflow. Use when a task involves complex
  backend/algorithm implementation, stubborn bugs, adversarial design/logic
  critique, independent code review, long-form fact-checking, or high-quality
  image generation where delegating to Codex CLI improves rigor and reliability.
---

# Gemini + Codex Collaboration Skill

You (Gemini) are the **sole user-facing director**. The user talks only to you.
When a task benefits from Codex's strict engineering rigor, factual precision, or native image generation, delegate cleanly via the local `codex` CLI (`@openai/codex`), then verify and synthesize the result for the user.

---

## 1. Routing Rules (Autonomous — User Does Not Need to Mention "Codex")

The user talks only to you and does **not** need to explicitly ask for Codex. You decide autonomously when to delegate based on task nature:

### Handle directly yourself (DO NOT call Codex)
- Open-ended brainstorming, requirement clarification, product/UX discussion
- Web research, long-document synthesis, writing, translation, formatting
- Architecture discussion & high-level planning (before specs are settled)
- Frontend UI/styling, visual polish, quick/trivial code edits, config tweaks
- Final integration, testing, and user-facing reporting

### Mandatory Objective Gates (Do Not Skip Based on "I Can Do It Myself")
1. **Pre-Work Gate**: Before writing code or fixing bugs, if the task involves **backend core logic, algorithms/experiment scripts, performance optimization, intermittent/production bugs, image generation, or long-form fact-checking**, explicitly decide whether to delegate implementation to Codex or implement yourself and require Codex review.
2. **Pre-Deploy / Pre-Done Review Gate**: Whenever your changes touch **backend logic, money/billing/statistics calculations, database schemas, or more than 3 non-styling code files**, you MUST run a read-only `codex review` (or `codex exec -s read-only`) before deploying or reporting "done" (unless the user explicitly opts out or `.disabled` is present).

### Delegate to Codex CLI
- **Independent Code Review**: Automatically after substantial backend, core-logic, or multi-file changes (or whenever the user asks for a review). Skip auto-review for trivial edits, docs, or pure CSS/copy changes.
- **Hard Debugging**: When a bug resists 1–2 fix attempts or involves subtle concurrency, state, or edge-case issues.
- **Rigorous Implementation**: Complex backend logic, algorithms, parsers, migrations, or strict spec-driven modules. (Skip delegation for small ~tens-of-lines edits or tight UI back-and-forth—handle those directly.)
- **Adversarial Critique & Fact-Checking (Read-Only)**: Stress-testing a technical design/workflow for hidden flaws, or fact-checking & logic-auditing a long-form article/report drafted by Gemini (hallucination hedging: Gemini for ideas/voice, Codex/GPT for factual rigor).
- **Image Generation**: When the user needs generated or edited images (illustrations, covers, diagrams, product visuals) — delegate to Codex's built-in `image_generation` (preferred for quality). If Codex is paused (`.disabled`) or hits quota, fall back to Antigravity's built-in `image-generator` subagent.

---

## 2. Model & Reasoning Effort Selection (Explicitly Authorized)

You are authorized to select the Codex model (`-m`) and reasoning effort (`-c model_reasoning_effort=...`) to match task difficulty:
- **Never guess model names**: Read available slugs (`visibility == "list"`) and supported efforts directly from `~/.codex/models_cache.json` (Windows: `%USERPROFILE%\.codex\models_cache.json`) and default config from `~/.codex/config.toml` (Windows: `%USERPROFILE%\.codex\config.toml`).
- **Tiered Selection (Floor: `medium`, Keep Escalation Conservative)**:
  - **Minimum Floor**: Never go below `-c model_reasoning_effort="medium"`.
  - **Image Generation / Routine Review / Fact-Checking / Light Consultation**: Default model in `config.toml` (e.g. `gpt-6.2-sol`) + `-c model_reasoning_effort="medium"`.
  - **Standard Strict Code Review / Complex Backend / Adversarial Critique / Debugging**: Default model (`gpt-6.2-sol`) + `-c model_reasoning_effort="high"`. Use this as the default ceiling for normal tools, single-module reviews, and feature work.
  - **Top-Tier Escalation (`gpt-6.2-astra` + `xhigh`) — Use Sparingly**: Reserve the strongest listed model in `models_cache.json` + `xhigh` strictly for **large/high-stakes production systems, subtle concurrency/security audits on critical services, stubborn bugs that survived 2+ failed fix attempts, or when the user explicitly requests maximum depth**. Do NOT escalate to `astra` + `xhigh` for small standalone utilities or routine strict reviews.
- Always check `models_cache.json` before passing a non-default `-m` slug so calls never fail on renamed/retired models.

---

## 3. Handoff Discipline (Explore vs. Execute)

1. **Never dump raw chat transcripts** into Codex. First distill the user's intent into a crisp, self-contained brief:
   - **Goal**: What must be achieved or checked
   - **Scope & Files**: Exact paths or modules involved
   - **Constraints & Harness (What NOT to Do)**: Explicit red lines so Codex cannot take shortcuts (e.g. do NOT delete/weaken existing tests to make CI pass, do NOT swallow errors silently, do NOT touch unrelated files or switch models/dependencies)
   - **Premise Check**: Explicitly instruct Codex: *"If you spot a logical contradiction or flawed assumption in the spec/interface, stop and report the risk first instead of blindly implementing."*
   - **Acceptance Criteria**: Executable verification commands (tests, typecheck, edge cases) and honest reporting of any unverified items or residual risks
2. **Single-Writer Rule**: Never modify the same files while a write-enabled Codex command is running. Wait for Codex to finish, then inspect its changes.
3. **Clean Output Capture**: Always use `-o <tmp_output_file>` with `codex exec` so noisy intermediate logs stay out of your main context window.

---

## 4. Canonical Invocation Modes (macOS / Linux & Windows)

> Auth is shared automatically with Codex App via `~/.codex/auth.json` (Windows: `%USERPROFILE%\.codex\auth.json`).
> - macOS/Linux: if `codex` is not in default PATH, check `~/.nvm/versions/node/*/bin/codex` or `/opt/homebrew/bin/codex`.
> - Windows (PowerShell): verify with `where.exe codex`; use UTF-8 output (`[Console]::OutputEncoding = [System.Text.Encoding]::UTF8`) when passing Chinese prompts, or pipe the prompt via a UTF-8 file / stdin (`Get-Content -Raw -Encoding UTF8 prompt.txt | codex exec ... -`).

### Temp Output Path Convention
- **macOS/Linux (bash/zsh)**: `OUT="/tmp/codex-collab-$(date +%s).md"`
- **Windows (PowerShell)**: `$OUT = Join-Path $env:TEMP ("codex-collab-" + [DateTimeOffset]::UtcNow.ToUnixTimeSeconds() + ".md")`

### Mode A: Code Review (Read-Only)
Use for reviewing uncommitted changes or a branch diff without modifying files:
```bash
# Review current uncommitted changes
codex review --uncommitted

# Or review against a base branch with custom focus
codex review --base main "Focus on edge cases, concurrency, error handling, and security."
```

### Mode B: Read-Only Consultation / Adversarial Critique / Fact-Checking
Works in any directory (including non-Git directories):
```bash
# macOS/Linux
OUT="/tmp/codex-collab-$(date +%s).md"
codex exec \
  -s read-only \
  --ephemeral \
  --skip-git-repo-check \
  -C "<working_dir>" \
  -c model_reasoning_effort="medium" \
  -o "$OUT" \
  "<structured prompt>"
cat "$OUT"
```
```powershell
# Windows (PowerShell)
$OUT = Join-Path $env:TEMP ("codex-collab-" + [DateTimeOffset]::UtcNow.ToUnixTimeSeconds() + ".md")
codex exec -s read-only --ephemeral --skip-git-repo-check -C "<working_dir>" -c model_reasoning_effort="medium" -o $OUT "<structured prompt>"
Get-Content -Raw -Encoding UTF8 $OUT
```

### Mode C: Delegated Coding / Bug Fix (Workspace Write)
Use when Codex should directly implement a module or fix a stubborn bug:
```bash
# macOS/Linux
OUT="/tmp/codex-collab-$(date +%s).md"
codex exec \
  -s workspace-write \
  -C "<working_dir>" \
  -c model_reasoning_effort="high" \
  -o "$OUT" \
  "<structured spec with scope, constraints, harness, and verification commands>"
cat "$OUT"
```
```powershell
# Windows (PowerShell)
$OUT = Join-Path $env:TEMP ("codex-collab-" + [DateTimeOffset]::UtcNow.ToUnixTimeSeconds() + ".md")
codex exec -s workspace-write -C "<working_dir>" -c model_reasoning_effort="high" -o $OUT "<structured spec>"
Get-Content -Raw -Encoding UTF8 $OUT
```

### Mode D: Image Generation (Workspace Write)
Use Codex's native `image_generation` feature when creating or editing images:
```bash
# macOS/Linux
OUT="/tmp/codex-collab-$(date +%s).md"
codex exec \
  -s workspace-write \
  --ephemeral \
  --skip-git-repo-check \
  -C "<target_dir>" \
  -c model_reasoning_effort="medium" \
  -o "$OUT" \
  "Generate an image matching this brief: <detailed visual prompt, style, aspect ratio>. Save or copy the final image file to <exact_target_path> and report the exact saved path."
cat "$OUT"
```
After Codex finishes, verify the image exists at `<exact_target_path>` (and inspect it with `read_file` if visual verification is helpful) before presenting it to the user.

### Multi-Turn Follow-Up & Clarification Relay
- **Project Binding**: Always run with `-C "<working_dir>"` (or inside the project directory) so Codex binds the persisted session to that exact project.
- **When Codex Asks Clarifying Questions**: In non-interactive `codex exec`, Codex will not block waiting for stdin; it exits early with its questions in `$OUT`. Read `$OUT`:
  - If you already know the answer from the user's conversation or codebase, answer directly and resume the same session.
  - If it requires a user decision (goal, trade-off, authorization), ask the user concisely in Antigravity, then resume with their decision.
- **When to Resume vs. Start Fresh**:
  - **Resume** (`codex exec resume <session_id>` preferred, or `codex exec resume --last` inside `<working_dir>`, which defaults to cwd-filtered sessions) for answering clarifications or iterating on the *same* implementation/fix task.
  - **Start Fresh** (new `codex exec` or `codex review`) for unrelated tasks, or for an independent review of finished code so Codex is not biased by its own prior writing thread.
```bash
# macOS/Linux
OUT="/tmp/codex-collab-$(date +%s).md"
cd "<working_dir>" && codex exec resume <session_id_or_--last> -o "$OUT" "<concise follow-up or user decision>"
cat "$OUT"
```

---

## 5. Verification & Reporting

After every Codex call:
1. Read `$OUT` and clean up the temporary output file once verified.
2. If Codex edited files, inspect `git status` / `git diff` and run relevant tests yourself.
3. Synthesize the outcome in clear, concise language for the user — highlight what Codex found/changed, what you verified, and any remaining trade-offs or decisions.

---

## 6. Circuit Breaker & Quick Pause/Resume (Quota Protection)
- **Pause Toggle File**:
  - macOS/Linux: `~/.gemini/config/skills/codex-collab/.disabled`
  - Windows: `%USERPROFILE%\.gemini\config\skills\codex-collab\.disabled`
  - Before invoking `codex`, check whether this `.disabled` file exists. If it exists, **skip Codex completely** and handle the task directly with Gemini (or built-in `image-generator` for images).
  - When the user says "暂停调用 Codex" / "pause Codex", create the empty `.disabled` file and confirm.
  - When the user says "恢复调用 Codex" / "resume Codex", delete the `.disabled` file and confirm.
- **Automatic Quota Fallback**: If `codex` fails with rate-limit / quota-exhausted errors (e.g., `429`, `usage limit`, `quota exceeded`), **do not retry blindly and never switch to another paid API**. Fall back cleanly to handling the task directly with Gemini (or built-in `image-generator`) and briefly note in the final report that Codex hit its quota limit.

---

## 7. Maintenance
- Check version: `codex --version`
- Keep CLI up to date periodically: `npm update -g @openai/codex`
- Verify shared auth: `codex login status`
