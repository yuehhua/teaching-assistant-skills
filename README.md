# teaching-assistant-skills

Two [Agent Skills](https://agentskills.io/specification) that turn any coding agent into a **textbook-grounded virtual teaching assistant** — it explains concepts from first principles, coaches homework **without revealing answers**, and quizzes adaptively, always citing your textbooks with page numbers.

| Skill | Role | What it does |
|---|---|---|
| **ingest-textbooks** | 📚 The librarian | Indexes the PDFs in `textbooks/` into an `AGENTS.md` study index: resource inventory, **verified** printed→PDF page offsets, tables of contents, and a topic→best-source map. Run once per course. |
| **teaching-assistant** | 🎓 The tutor | Three modes matched to intent: **EXPLAIN** (first-principles explanation with citations), **COACH** (Socratic homework guidance, never the answer), **QUIZ** (10 questions, drilling down on every miss until mastered). Reads `AGENTS.md` first, every session. |

Works with **Codex, Claude Code, Antigravity**, and any agent supporting the Agent Skills `SKILL.md` convention.

```
textbooks/ (your PDFs) ──▶ ingest-textbooks ──▶ AGENTS.md (knowledge base)
                                                    │
                                     teaching-assistant: EXPLAIN │ COACH │ QUIZ
```

## Requirements

- **PDF text extraction** (used by `ingest-textbooks`) — the skill auto-detects whatever is available, in this order:
  1. **OpenAI `pdf` skill** (Codex users, no Python needed to start) — install from [`openai/skills`](https://github.com/openai/skills), path `skills/.curated/pdf`; it sets up its own extraction toolchain (pypdf/pdfplumber) when needed
  2. **PDF Utilities** VS Code extension (GitHub Copilot users) — [marketplace](https://marketplace.visualstudio.com/items?itemName=GleidsonFerSanP.pdf-utilities); self-contained JavaScript MCP tools (`read_pdf`, `get_pdf_info`) — **no Python, no poppler**
  3. **poppler** (best layout fidelity, if present) — Windows: `winget install oschwartz10612.Poppler` *(then open a new terminal)* · macOS: `brew install poppler` · Debian/Ubuntu: `sudo apt install poppler-utils` — verify with `pdftotext -v`
  4. **PyMuPDF** (if Python is present) — `pip install pymupdf`
- **GitHub CLI** (`gh`) for the one-line installs below — see [cli/cli](https://cli.github.com/)

## Install (recommended: `gh skill`)

### Codex

```bash
gh skill install yuehhua/teaching-assistant-skills ingest-textbooks  --agent codex --scope user
gh skill install yuehhua/teaching-assistant-skills teaching-assistant --agent codex --scope user
```

Lands in `~/.codex/skills/` (= `C:\Users\<you>\.codex\skills\` on Windows).

### Claude Code

```bash
gh skill install yuehhua/teaching-assistant-skills ingest-textbooks  --agent claude-code --scope user
gh skill install yuehhua/teaching-assistant-skills teaching-assistant --agent claude-code --scope user
```

Lands in `~/.claude/skills/` (available in all projects). Use `--scope project` inside a repo to install into `.claude/skills/` for your whole teaching team.

### Antigravity

```bash
gh skill install yuehhua/teaching-assistant-skills ingest-textbooks  --agent antigravity --scope user
gh skill install yuehhua/teaching-assistant-skills teaching-assistant --agent antigravity --scope user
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

Copy the two skill folders (`ingest-textbooks/`, `teaching-assistant/`) into your agent's skills directory:

| Agent | User scope | Project scope |
|---|---|---|
| Codex | `~/.codex/skills/` | `.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Antigravity | via `gh skill install` | `.agents/skills/` |

## Usage — the two-stage pipeline

1. **Prepare** — in your course workspace, create `textbooks/` and drop in your PDFs (textbook, lecture notes; you may also add Jupyter-notebook repos).
2. **Index (once per course)** — ask the agent:

   > 請執行 ingest-textbooks，教材在 textbooks/，科目是「藥理學」。
   > *(Run ingest-textbooks; the materials are in textbooks/. The subject is Pharmacology.)*

   This writes `AGENTS.md`. Review it: check the inferred book identities, the verified page-offset anchors, and add your tutoring conventions (tone, citation format, topics to skip). Regeneration preserves your notes.
3. **Tutor (all semester)** — the three modes trigger from natural intent:

   | You say | Mode | What you get |
   |---|---|---|
   | 「解釋迪摩根定律」 / "explain De Morgan's laws" | EXPLAIN | First-principles explanation, worked example, citations like `[Rosen §1.3, p.27]` |
   | bring a homework problem | COACH | Diagnosis → minimal hints → you solve it yourself; it never reveals the answer |
   | 「考我命題邏輯」 / "quiz me on propositional logic" | QUIZ | 10 mixed questions, graded against the textbook, every miss drilled down until solid |

## 中文快速上手

一套把 coding agent 變成**虛擬助教**的兩個 skills：`ingest-textbooks` 把 `textbooks/` 裡的 PDF 整理成 `AGENTS.md` 知識索引（含驗證過的頁碼偏移與主題→最佳來源地圖）；`teaching-assistant` 依意識切換三模式——**講解**（第一原理＋引用頁碼）、**引導作業**（蘇格拉底式提問，不給答案）、**測驗**（十題適應式深挖）。安裝一行：

```bash
gh skill install yuehhua/teaching-assistant-skills --all --agent codex --scope user
```

詳細研習教材（繁體中文投影片）見本倉庫關聯課程。

## Attribution

Built for the TMU (Taipei Medical University) teacher workshop *智慧助教新時代：用 VS Code、Codex 與 Skills 打造 AI 虛擬助教*.
