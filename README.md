# codex-collab Skill

A cross-platform (macOS / Linux / Windows) Agent Skill for **Antigravity / Gemini** to autonomously collaborate with **OpenAI Codex CLI** (`@openai/codex`) in a single-entry workflow.

## Features
- **Single-Entry Director Pattern**: Talk only to Gemini; Gemini autonomously decides when to delegate to Codex CLI for complex backend/algorithms, stubborn bugs, independent code review, long-form fact-checking, or high-quality image generation.
- **Dynamic Model & Effort Tiering**: Reads `~/.codex/models_cache.json` so it never guesses model slugs, enforces a `medium` reasoning floor, defaults to `gpt-6.2-sol` (`medium`/`high`), and reserves top-tier models (`gpt-6.2-astra` + `xhigh`) strictly for major/stubborn tasks.
- **Clean Context & Multi-Turn Relay**: Captures final output via `-o`, supports clarification relays and cwd-filtered `codex exec resume`.
- **Quota Protection**: Includes a `.disabled` quick pause/resume toggle and automatic fallback on `429` / quota-exhausted errors.

## Prerequisites
1. Install OpenAI Codex CLI:
   ```bash
   npm install -g @openai/codex
   ```
2. Verify login (shares `~/.codex/auth.json` with Codex App automatically; run `codex login` if not yet logged in):
   ```bash
   codex login status
   ```

## Installation

### macOS / Linux
```bash
mkdir -p ~/.gemini/config/skills/codex-collab
cp codex-collab/SKILL.md ~/.gemini/config/skills/codex-collab/SKILL.md
```

### Windows (PowerShell)
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills\codex-collab" | Out-Null
Copy-Item ".\codex-collab\SKILL.md" "$env:USERPROFILE\.gemini\config\skills\codex-collab\SKILL.md" -Force
```

## Updating Codex CLI
```bash
npm update -g @openai/codex
codex --version
```
