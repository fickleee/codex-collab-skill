# codex-collab

一套跨平台（macOS / Linux / Windows）的 **Antigravity (Gemini) + OpenAI Codex CLI** 单入口协作 Skill。

你平时只需要跟 **Gemini** 沟通需求，Gemini 会按任务性质自主判断何时调用本地 **Codex CLI** 执行复杂后端实现、顽固 Bug 排查、盲写双方案对比、代码对抗审查、长文事实核查或高质量生图，并在验收后统一用人话向你汇报。

---

## 核心特性

- **单入口自主调度**：日常无需主动提“Codex”，配合下方推荐的 `GEMINI.md` 双门禁规则，遇到后端核心逻辑、财务/统计、疑难 Bug、生图或大改动部署前自动触发协作。
- **动态模型与推理分档**：从本地 `~/.codex/models_cache.json` 动态读取可用模型，推理档位不低于 `medium`，常规走主力模型（`medium` / `high`），仅在重大生产审计或顽固 Bug 时才保守升档到旗舰模型（如 `xhigh`）。
- **结构化输出与防吵架上限**：审改动和看方案强制按 **高 / 中 / 低** 分级，二轮复核最多 2 轮且已保留设计直接结案不再争；派活强制带「已排除的做法」「Harness 红线」和固定交卷格式。
- **干净上下文 & 跨平台安全**：统一用 `-o` 隔离日志、通过 stdin (`-`) 传长中文提示词（避开 Windows `.cmd` 截断），调用前净化宿主环境变量防串台。
- **额度保护熔断**：支持一句话暂停/恢复（`.disabled` 开关），遇到 `429` / 额度耗尽自动回退由 Gemini 兜底。

---

## 最快安装方式（推荐：直接让 Antigravity 帮你配好）

打开你的 **Antigravity**，把下面这段话直接复制发给它即可（Mac / Windows 通用，不会覆盖你原有的其他规则）：

```text
请帮我按 https://github.com/fickleee/codex-collab-skill 的 README 配置「Gemini + Codex CLI」协作流程：
1. 检查本机是否安装了 `@openai/codex` CLI（未安装则执行 `npm install -g @openai/codex`），并执行 `codex login status` 确认登录态（如未登录，提醒我运行 `codex login` 完成浏览器授权；已有 Codex App 登录态会自动共享）。
2. 将该仓库的 `codex-collab/SKILL.md` 安装到我的 Antigravity 全局 Skills 目录（macOS/Linux 为 `~/.gemini/config/skills/codex-collab/SKILL.md`，Windows 为 `%USERPROFILE%\.gemini\config\skills\codex-collab\SKILL.md`）。
3. 读取 README 中的「推荐配套 `GEMINI.md` 片段」，在不覆盖我原有规则的前提下，合并写入我本机的 `~/.gemini/GEMINI.md`（Windows 为 `%USERPROFILE%\.gemini\GEMINI.md`）。
4. 跑一次只读非交互测试验证 `codex exec` 连通性并清理临时文件，完成后向我汇报结果。
```

---

## 手动安装方式

### 1. 安装并登录 Codex CLI
```bash
npm install -g @openai/codex
codex login status   # 若未登录，执行 codex login 用 ChatGPT 账号登录（与 Codex App 共享登录态）
```

### 2. 安装 Skill 文件

**macOS / Linux：**
```bash
git clone https://github.com/fickleee/codex-collab-skill.git
mkdir -p ~/.gemini/config/skills/codex-collab
cp codex-collab-skill/codex-collab/SKILL.md ~/.gemini/config/skills/codex-collab/SKILL.md
```

**Windows (PowerShell)：**
```powershell
git clone https://github.com/fickleee/codex-collab-skill.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills\codex-collab" | Out-Null
Copy-Item ".\codex-collab-skill\codex-collab\SKILL.md" "$env:USERPROFILE\.gemini\config\skills\codex-collab\SKILL.md" -Force
```

### 3. 推荐配套 `GEMINI.md` 片段（让 Gemini 自主触发协作）

把下面这段追加到 `~/.gemini/GEMINI.md`（Windows 为 `%USERPROFILE%\.gemini\GEMINI.md`），新开 Antigravity 对话即可自动生效：

```markdown
## Gemini / Antigravity 协作习惯

- 干活时边做边说：动手前一句话说要做什么；之后不用每步都说，有发现、换方向、卡住或连干四五步时，再说一句。
- **Codex 协作硬门禁（无需用户提及 Codex，默认自主执行）**：除非用户明确要求跳过、`~/.gemini/config/skills/codex-collab/.disabled` 存在或遇到 Codex 限流/额度耗尽（此时由自己或内置 `image-generator` 兜底并简要说明），严格执行以下双门禁：
  1. **开工前路由门禁**：任务命中以下任一项时，动手前必须先读 `codex-collab` Skill 并决定委派施工还是独立审查，禁止跳过判断——① 涉及后端核心逻辑、算法/实验脚本、性能优化或架构重构；② 排查线上偶发或难以复现的 Bug；③ 需要生成/编辑高质量图片；④ 完成长文/调研报告需要事实核查。
  2. **交付/部署前强制 Review 门禁**：只要本次改动触碰了**后端代码、金额/财务/统计口径、数据库迁移，或修改超过 3 个非纯样式的代码文件**，在推送部署或向用户汇报“完成”前，必须先通过 `codex-collab` 跑一轮只读 `codex review`（或 `codex exec -s read-only`），按任务难度从 `~/.codex/models_cache.json` 选择合适模型与推理档位。
  3. 几十行内的小改动、日常调研、规划、文案和纯前端样式/UI 联调直接由自己完成，不盲目派活。
- 防粗心兜底：无论自己改完还是 Codex 改完，汇报“完成”前必须亲自核对真实 Diff、命令输出或测试结果，绝不凭印象宣称已通过。
```

---

## 日常使用与维护

- **暂停 / 恢复 Codex 调用**：额度紧张时，直接在 Antigravity 对话里说「暂停调用 Codex」或「恢复调用 Codex」（通过 `.disabled` 标记文件切换）。
- **更新 Codex CLI**：`npm update -g @openai/codex`
- **更新本 Skill**：在本地克隆目录执行 `git pull`，重新复制 `codex-collab/SKILL.md` 到全局 Skills 目录即可。
