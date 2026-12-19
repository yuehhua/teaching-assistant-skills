# teaching-assistant-skills

Three [Agent Skills](https://agentskills.io/specification) that turn any coding agent into a **textbook-grounded virtual teaching assistant** for *any subject* — it explains concepts from first principles, coaches homework **without revealing answers**, and quizzes adaptively, always citing your materials with page numbers. The teaching moves are grounded in learning-science evidence (scaffolding, retrieval practice, spacing; see `teaching-assistant/references/evidence.md`).

| Skill | Role | What it does |
|---|---|---|
| **ingest-textbooks** | 📚 The librarian | Indexes the PDFs in `textbooks/` into an `AGENTS.md` study index: resource inventory, **verified** printed→PDF page offsets, tables of contents, and a topic→best-source map. Run once per course. |
| **teaching-assistant** | 🎓 The tutor | Three modes matched to intent: **EXPLAIN** (first-principles explanation with citations), **COACH** (scaffolded homework guidance, never the answer; open-ended), **QUIZ** (rounds of 10 retrieval-practice questions, drilling down on every miss; open-ended). Reads `AGENTS.md` first, every session; if it is missing, sends you to `ingest-textbooks`. |
| **progress-analysis** | 📈 The reviewer | Meta-analysis of a learner's progress from the **chat history alone** — no files, no `AGENTS.md`. Reports what was demonstrated vs. shaky (status and evidence strength separately), misconception patterns, help-seeking, calibration, and next steps, each pointing to evidence in the chat. Use any time, in any subject. |

Works with **Codex, Claude Code, Antigravity**, and any agent supporting the Agent Skills `SKILL.md` convention.

```
textbooks/ (your PDFs) ──▶ ingest-textbooks ──▶ AGENTS.md (knowledge base)
                                                    │
                                     teaching-assistant: EXPLAIN │ COACH │ QUIZ
```

## Requirements

- **PDF text extraction** (used by `ingest-textbooks`; probe order and smoke test in `ingest-textbooks/references/pdf-toolchain.md`; the skill needs only the abilities *page count*, *extract page range*, *search*, and works with any tool that provides them) — two tested options:
  1. **OpenAI `pdf` skill** (Codex users) — install from [`openai/skills`](https://github.com/openai/skills), path `skills/.curated/pdf`; it sets up its own extraction toolchain (pypdf/pdfplumber) when needed
  2. **PDF Utilities** VS Code extension (GitHub Copilot users) — [marketplace](https://marketplace.visualstudio.com/items?itemName=GleidsonFerSanP.pdf-utilities); self-contained JavaScript MCP tools (`read_pdf`, `get_pdf_info`) — **no Python, no poppler**
- **GitHub CLI** (`gh`) for the one-line installs below — see [cli/cli](https://cli.github.com/)

## Install (recommended: `gh skill`)

### Codex

```bash
gh skill install yuehhua/teaching-assistant-skills ingest-textbooks  --agent codex --scope user
gh skill install yuehhua/teaching-assistant-skills teaching-assistant --agent codex --scope user
gh skill install yuehhua/teaching-assistant-skills progress-analysis  --agent codex --scope user
```

Lands in `~/.codex/skills/` (= `C:\Users\<you>\.codex\skills\` on Windows).

### Claude Code

```bash
gh skill install yuehhua/teaching-assistant-skills ingest-textbooks  --agent claude-code --scope user
gh skill install yuehhua/teaching-assistant-skills teaching-assistant --agent claude-code --scope user
gh skill install yuehhua/teaching-assistant-skills progress-analysis  --agent claude-code --scope user
```

Lands in `~/.claude/skills/` (available in all projects). Use `--scope project` inside a repo to install into `.claude/skills/` for your whole teaching team.

### Antigravity

```bash
gh skill install yuehhua/teaching-assistant-skills ingest-textbooks  --agent antigravity --scope user
gh skill install yuehhua/teaching-assistant-skills teaching-assistant --agent antigravity --scope user
gh skill install yuehhua/teaching-assistant-skills progress-analysis  --agent antigravity --scope user
```

At `--scope project`, Antigravity (like Codex, Copilot, Cursor, and others) reads skills from the shared `.agents/skills/` directory inside the repo.

### Install everything at once

```bash
gh skill install yuehhua/teaching-assistant-skills --all --agent <codex|claude-code|antigravity> --scope user
```

Update later with `gh skill update --all`.

## Install (manual)

```bash
git clone https://github.com/yuehhua/teaching-assistant-skills.git
```

Copy the three skill folders (`ingest-textbooks/`, `teaching-assistant/`, `progress-analysis/`) into your agent's skills directory:

| Agent | User scope | Project scope |
|---|---|---|
| Codex | `~/.codex/skills/` | `.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Antigravity | via `gh skill install` | `.agents/skills/` |

## Usage — the two-stage pipeline

1. **Prepare** — in your course workspace, create `textbooks/` and drop in your PDFs (textbook, lecture notes; you may also add Jupyter-notebook repos).
2. **Index (once per course)** — ask the agent:

   > 請執行 ingest-textbooks，教材在 textbooks/，科目是「<你的科目>」。
   > *(Run ingest-textbooks; the materials are in textbooks/. The subject is <your subject>.)*

   This writes `AGENTS.md` from the skill's `AGENTS.template.md`. Review it: check the inferred book identities, the verified page-offset anchors, and add your tutoring conventions (tone, citation format, topics to skip). Files whose text can't be extracted (e.g. scanned images) are reported and left out, never guessed. Regeneration preserves your notes.
3. **Tutor (all semester)** — the three modes trigger from natural intent:

   | You say | Mode | What you get |
   |---|---|---|
   | 「解釋〈某個概念〉」 / "explain <a concept>" | EXPLAIN | First-principles explanation, worked example, citations like `[Tag §x.y, p.N]` |
   | bring a homework problem | COACH | Diagnosis → scaffolded hints that fade → you solve it yourself; it never reveals the answer, and keeps coaching as long as you like |
   | 「考我〈某個主題〉」 / "quiz me on <a topic>" | QUIZ | Rounds of 10 mixed questions, graded against your materials, misses drilled down and re-asked later; keeps going until you stop |

4. **Review (any time)** — ask 「請做學習進度分析」 / "analyse my progress so far". `progress-analysis` reads only the current chat and reports what you have shown, what is still shaky, and what to study next. It writes nothing and never says "mastered" from one session.

## 中文快速上手

一套把 coding agent 變成**虛擬助教**的三個 skills：`ingest-textbooks` 把 `textbooks/` 裡的 PDF 整理成 `AGENTS.md` 知識索引（含驗證過的頁碼偏移與主題→最佳來源地圖）；`teaching-assistant` 依意識切換三模式——**講解**（第一原理＋引用頁碼）、**引導作業**（COACH：鷹架式提問與提示，不給答案，無終點）、**測驗**（QUIZ：每輪十題的提取練習，錯題深挖與間隔重考，無終點）。與科目無關，找不到 `AGENTS.md` 時會導向 `ingest-textbooks`。第三個 `progress-analysis` 只憑對話紀錄做學習進度的後設分析（不讀寫任何檔案）。安裝一行：

```bash
gh skill install yuehhua/teaching-assistant-skills --all --agent codex --scope user
```

詳細研習教材（繁體中文投影片）見本倉庫關聯課程。

## Attribution

Built for the TMU (Taipei Medical University) teacher workshop *智慧助教新時代：用 VS Code、Codex 與 Skills 打造 AI 虛擬助教*.
