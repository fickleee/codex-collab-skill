---
name: codex-collab
description: >-
  Orchestrate Gemini (as director) and OpenAI Codex CLI (as rigorous specialist)
  in a single-entry multi-model workflow. Use when a task involves complex
  backend/algorithm implementation, stubborn bugs, blind dual-plan architecture
  design, adversarial design/logic critique, independent code review, long-form
  fact-checking, or high-quality image generation where delegating to Codex CLI
  improves rigor and reliability.
---

# Gemini + Codex Collaboration Skill

You (Gemini) are the **sole user-facing director**. The user talks only to you.
When a task benefits from Codex's strict engineering rigor, factual precision, or native image generation, delegate cleanly via the local `codex` CLI (`@openai/codex`), then verify and synthesize the result for the user.

> **Core Principle**: Codex's findings and suggestions are **leads, not orders**. Always verify claims against actual code/files before adopting; discard unverified claims. Goal, trade-offs, and final delivery belong to you.

---

## 1. Routing Rules (Autonomous — User Does Not Need to Mention "Codex")

The user talks only to you and does **not** need to explicitly ask for Codex. You decide autonomously when to delegate based on task nature:

### Handle directly yourself (DO NOT call Codex)
- Open-ended brainstorming, requirement clarification, product/UX discussion
- Web research, long-document synthesis, writing, translation, formatting
- Frontend UI/styling, visual polish, quick/trivial code edits (~tens of lines), config tweaks
- Final integration, testing, and user-facing reporting

### Mandatory Objective Gates (Do Not Skip Based on "I Can Do It Myself")
1. **Pre-Work Gate**: Before writing code or fixing bugs, if the task involves **backend core logic, algorithms/experiment scripts, performance optimization, intermittent/production bugs, image generation, or long-form fact-checking**, explicitly decide whether to delegate implementation to Codex or implement yourself and require Codex review.
2. **Pre-Deploy / Pre-Done Review Gate**: Whenever your changes touch **backend logic, money/billing/statistics calculations, database schemas, or more than 3 non-styling code files**, you MUST run a read-only `codex review` (or `codex exec -s read-only`) before deploying or reporting "done" (unless the user explicitly opts out or `.disabled` is present).

### Delegate to Codex CLI
- **Blind Dual-Plan (Read-Only)**: When direction is undecided, multiple valid architectures exist, and getting it wrong is costly — send raw goals/constraints (WITHOUT your own draft) so Codex plans independently while you draft yours, then verify and merge.
- **Plan Check / Adversarial Critique & Fact-Checking (Read-Only)**: Stress-testing a finished technical plan for factual mismatches and hidden risks, or fact-checking & logic-auditing a long-form article/report drafted by Gemini (hallucination hedging: Gemini for ideas/voice, Codex/GPT for factual rigor).
- **Independent Code Review (Read-Only)**: Automatically after substantial backend, core-logic, financial/stats, or multi-file changes (or whenever the user asks for a review).
- **Hard Debugging & Rigorous Implementation (Write)**: Complex backend logic, algorithms, parsers, migrations, or bugs that resist 1–2 fix attempts. (Skip delegation for small ~tens-of-lines edits or tight UI back-and-forth.)
- **Image Generation (Write)**: When the user needs generated or edited images (illustrations, covers, diagrams, product visuals) — delegate to Codex's built-in `image_generation` (preferred for quality). If Codex is paused (`.disabled`) or hits quota, fall back to Antigravity's built-in `image-generator` subagent.

---

## 2. Model & Reasoning Effort Selection (Explicitly Authorized)

You are authorized to select the Codex model (`-m`) and reasoning effort (`-c model_reasoning_effort=...`) to match task difficulty:
- **Never guess model names**: Read available slugs (`visibility == "list"`) and supported efforts directly from `~/.codex/models_cache.json` (Windows: `%USERPROFILE%\.codex\models_cache.json`) and default config from `~/.codex/config.toml` (Windows: `%USERPROFILE%\.codex\config.toml`).
- **Tiered Selection (Floor: `medium`, Keep Escalation Conservative)**:
  - **Minimum Floor**: Never go below `-c model_reasoning_effort="medium"`.
  - **Image Generation / Routine Review / Fact-Checking / Light Consultation**: Default model in `config.toml` (e.g. `gpt-6.2-sol`) + `-c model_reasoning_effort="medium"`.
  - **Standard Strict Code Review / Blind Dual-Plan / Plan Check / Complex Backend / Debugging**: Default model (`gpt-6.2-sol`) + `-c model_reasoning_effort="high"`. Use this as the default ceiling for normal tools, single-module reviews, and feature work.
  - **Top-Tier Escalation (`gpt-6.2-astra` + `xhigh`) — Use Sparingly**: Reserve the strongest listed model in `models_cache.json` + `xhigh` strictly for **large/high-stakes production systems, subtle concurrency/security audits on critical services, stubborn bugs that survived 2+ failed fix attempts, or when the user explicitly requests maximum depth**. Do NOT escalate to `astra` + `xhigh` for small standalone utilities or routine strict reviews.
- Always check `models_cache.json` before passing a non-default `-m` slug so calls never fail on renamed/retired models.

---

## 3. Handoff Discipline & Output Contracts

### Before Dispatching (Explore vs. Execute)
1. **Never dump raw chat transcripts** into Codex. Distill the user's intent into a crisp, self-contained brief:
   - **Goal & Why**: What must be achieved or checked and why
   - **Scope & Files**: Exact paths or modules involved
   - **Do Not Touch & Excluded Approaches (`已排除的做法`)**: What must stay intact and dead ends already tried/ruled out so Codex does not repeat them
   - **Harness Red Lines**: Explicit prohibitions (do NOT delete/weaken existing tests to pass CI, do NOT swallow errors silently, do NOT touch unrelated files or switch dependencies)
   - **Premise Check**: Instruct Codex: *"If you spot a logical contradiction or flawed assumption in the spec/interface, stop and report the risk first instead of blindly implementing."*
   - **Acceptance Criteria**: Executable verification commands and honest reporting of unverified items
2. **Single-Writer Rule**: Never edit the same files while a write-enabled Codex command is running. For large/risky independent modules, prefer `--worktree` so Codex works in an isolated copy until you verify and integrate.
3. **Clean Context & Safe Shell Piping**:
   - Always capture the final answer via `-o <tmp_output_file>` so noisy intermediate logs stay out of your main context window.
   - Always pass multi-line or Chinese prompts via **stdin (`-`)** (e.g. heredoc on macOS/Linux, UTF-8 temp file piped on Windows) to prevent shell-escaping and Windows `.cmd` metacharacter truncation (`& | < > ^ %`).
   - Clear host session env vars (`ANTIGRAVITY_AGENT`, `ANTIGRAVITY_CONVERSATION_ID`, `CODEX_THREAD_ID`, `CODEX_CI`, `CODEX_SANDBOX`) before spawning `codex` to avoid environment leakage or recursive dispatch.

### Structured Output Contracts (Include in Your Prompt to Codex)

- **For Code Review / Plan Check (Max 2 Rounds)**:
  - Require strict severity levels:
    - **高风险**：会算错钱、丢数据、越权、发错消息、破坏对外约定或让上线出事故（必须写清在当前用法下怎么发生）
    - **中风险**：明确行为缺陷、漏改同类位置、状态或恢复缺口，或与目标明显冲突
    - **低风险（供参考）**：边角或轻微改进建议
  - Rules for reviewer: *只报能说清怎么发生的问题；不报代码风格；同一根因的问题合并为一条并列出所有同类位置；事实出入须标注 `原话/代码 → 实际情况(文件:行号)`；无问题则直说“未发现问题”。*
  - **Round 2 Stop-Arguing Rule (`max_rounds: 2`)**: If doing a second-round verification after fixes, explicitly list which original designs were intentionally kept (*"已明确保留的原设计直接结案，不再争"*). Second round checks ONLY whether the fixes worked and whether any new High/Medium risks were introduced — no low-risk nits, no digging up untouched old code. Never exceed 2 review rounds unless the user asks.

- **For Blind Dual-Plan (`独立出方案`)**:
  - Do NOT include Gemini's own draft. Require Codex to return: `结论` / `建议（每条标明依据是“查过”还是“推测”及代价）` / `风险` / `需用户拍板项` / `没查到的`.

- **For Delegated Coding / Bug Fix**:
  - Require Codex to end with: `结果（完成 / 部分完成 / 没做成）` / `改动（每文件一行）` / `验证（跑了什么、几条通过/失败）` / `没做完或没把握` / `要主控接手的（装依赖、联网测试、目录外联动）`.

---

## 4. Canonical Invocation Modes (macOS / Linux & Windows)

> Auth is shared automatically with Codex App via `~/.codex/auth.json` (Windows: `%USERPROFILE%\.codex\auth.json`).
> - macOS/Linux: if `codex` is not in default PATH, check `~/.nvm/versions/node/*/bin/codex` or `/opt/homebrew/bin/codex`.
> - Windows (PowerShell): verify with `where.exe codex`; set `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8` and pipe prompts via a UTF-8 file (`Get-Content -Raw -Encoding UTF8 $PROMPT | codex exec ... -`).

### Mode A: Code Review (Read-Only)
Use for reviewing uncommitted changes or a branch diff without modifying files:
```bash
# macOS/Linux (clear host env vars, pipe custom review contract via stdin)
OUT="/tmp/codex-review-$(date +%s).md"
env -u ANTIGRAVITY_AGENT -u ANTIGRAVITY_CONVERSATION_ID -u CODEX_THREAD_ID -u CODEX_CI -u CODEX_SANDBOX \
  codex review --uncommitted -c model_reasoning_effort="high" - <<'EOF'
<Goal of this change + structured High/Medium/Low review contract above>
EOF
```
*(Or use Mode B with `-s read-only` and `-o "$OUT"` when you want clean `-o` capture or need to review outside a Git repo.)*

### Mode B: Read-Only Consultation / Blind Dual-Plan / Plan Check / Fact-Checking
Works in any directory (including non-Git directories):
```bash
# macOS/Linux
OUT="/tmp/codex-collab-$(date +%s).md"
cat <<'EOF' | env -u ANTIGRAVITY_AGENT -u ANTIGRAVITY_CONVERSATION_ID -u CODEX_THREAD_ID -u CODEX_CI -u CODEX_SANDBOX \
  codex exec \
    -s read-only \
    --ephemeral \
    --skip-git-repo-check \
    -C "<working_dir>" \
    -c model_reasoning_effort="high" \
    -o "$OUT" -
<structured prompt with output contract>
EOF
cat "$OUT"
```
```powershell
# Windows (PowerShell)
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$OUT = Join-Path $env:TEMP ("codex-collab-" + [DateTimeOffset]::UtcNow.ToUnixTimeSeconds() + ".md")
$PROMPT = Join-Path $env:TEMP ("codex-prompt-" + [DateTimeOffset]::UtcNow.ToUnixTimeSeconds() + ".txt")
@'
<structured prompt with output contract>
'@ | Set-Content -Encoding UTF8 $PROMPT
Get-Content -Raw -Encoding UTF8 $PROMPT | codex exec -s read-only --ephemeral --skip-git-repo-check -C "<working_dir>" -c model_reasoning_effort="high" -o $OUT -
Get-Content -Raw -Encoding UTF8 $OUT
```

### Mode C: Delegated Coding / Bug Fix (Workspace Write)
Add `--worktree` when delegating large/risky independent modules so Codex works in an isolated Git worktree:
```bash
# macOS/Linux
OUT="/tmp/codex-collab-$(date +%s).md"
cat <<'EOF' | env -u ANTIGRAVITY_AGENT -u ANTIGRAVITY_CONVERSATION_ID -u CODEX_THREAD_ID -u CODEX_CI -u CODEX_SANDBOX \
  codex exec \
    -s workspace-write \
    -C "<working_dir>" \
    -c model_reasoning_effort="high" \
    -o "$OUT" -
<structured spec with Goal, Scope, Excluded Approaches, Harness Red Lines, Premise Check, Verification Commands, and Delivery Format>
EOF
cat "$OUT"
```

### Mode D: Image Generation (Workspace Write)
Use Codex's native `image_generation` feature when creating or editing images:
```bash
# macOS/Linux
OUT="/tmp/codex-collab-$(date +%s).md"
cat <<'EOF' | env -u ANTIGRAVITY_AGENT -u ANTIGRAVITY_CONVERSATION_ID -u CODEX_THREAD_ID -u CODEX_CI -u CODEX_SANDBOX \
  codex exec \
    -s workspace-write \
    --ephemeral \
    --skip-git-repo-check \
    -C "<target_dir>" \
    -c model_reasoning_effort="medium" \
    -o "$OUT" -
Generate an image matching this brief: <detailed visual prompt, style, aspect ratio>.
Save or copy the final image file to <exact_target_path> and report the exact saved path.
EOF
cat "$OUT"
```
After Codex finishes, verify the image exists at `<exact_target_path>` (and inspect it with `read_file` if visual verification is helpful) before presenting it to the user.

### Multi-Turn Follow-Up & Clarification Relay
- **Project Binding**: Always run with `-C "<working_dir>"` (or inside `<working_dir>`) so Codex binds the persisted session to that exact project.
- **When Codex Asks Clarifying Questions**: In non-interactive `codex exec`, Codex will not block waiting for stdin; it exits early with its questions in `$OUT`. Read `$OUT`:
  - If you already know the answer from the user's conversation or codebase, answer directly and resume the same session.
  - If it requires a user decision (goal, trade-off, authorization), ask the user concisely in Antigravity, then resume with their decision.
- **When to Resume vs. Start Fresh**:
  - **Resume** (`codex exec resume <session_id>` preferred, or `codex exec resume --last` inside `<working_dir>`, which defaults to cwd-filtered sessions) for answering clarifications, iterating on the *same* implementation task, or running Round 2 of a review/plan-check (max 2 rounds).
  - **Start Fresh** (new `codex exec` or `codex review`) for unrelated tasks, or for an independent review of code Codex just wrote so it is not biased by its own writing thread.
```bash
# macOS/Linux
OUT="/tmp/codex-collab-$(date +%s).md"
cd "<working_dir>" && cat <<'EOF' | env -u ANTIGRAVITY_AGENT -u ANTIGRAVITY_CONVERSATION_ID -u CODEX_THREAD_ID -u CODEX_CI -u CODEX_SANDBOX \
  codex exec resume <session_id_or_--last> -o "$OUT" -
<concise follow-up, user decision, or Round 2 stop-arguing instructions>
EOF
cat "$OUT"
```

---

## 5. Verification & Reporting

After every Codex call:
1. Read `$OUT` and clean up temporary prompt/output files once verified.
2. Verify Codex's claims against actual files/code; if Codex edited files, inspect `git status` / `git diff` and run relevant tests yourself.
3. Synthesize the outcome in clear, concise language for the user — highlight what Codex found/changed, what you verified, and any remaining trade-offs or decisions.

---

## 6. Circuit Breaker & Quick Pause/Resume (Quota Protection)
- **Pause Toggle File**:
  - macOS/Linux: `~/.gemini/config/skills/codex-collab/.disabled`
  - Windows: `%USERPROFILE%\.gemini\config\skills\codex-collab\.disabled`
  - Before invoking `codex`, check whether this `.disabled` file exists. If it exists, **skip Codex completely** and handle the task directly with Gemini (or built-in `image-generator` for images).
  - When the user says "暂停调用 Codex" / "pause Codex", create the empty `.disabled` file and confirm.
  - When the user says "恢复调用 Codex" / "resume Codex", delete the `.disabled` file and confirm.
- **Automatic Quota Fallback**: If `codex` fails with rate-limit / quota-exhausted errors (e.g., `429`, `usage limit`, `quota exceeded`) or repeated transport failures, **do not retry blindly and never switch to another paid API**. Fall back cleanly to handling the task directly with Gemini (or built-in `image-generator`) and briefly note in the final report that Codex hit its quota limit.

---

## 7. Maintenance
- Check version: `codex --version`
- Keep CLI up to date periodically: `npm update -g @openai/codex`
- Verify shared auth: `codex login status`
