# PDF toolchain hints

Hints for which PDF reader to use, so the agent doesn't have to guess. These are
**recommendations, not requirements**: any tool that provides the three abilities in
`SKILL.md` ("Capabilities needed") is fine. This file lists names only — read each tool's own
instructions for how to call it.

## Probe order — stop at the first that works

| # | Look for | Provides | Notes |
|---|---|---|---|
| 1 | A PDF tool **already available in this session** (an MCP tool, or an installed PDF skill) that gives page count + page-range text | all three abilities, or two plus "extract a range and look in it" | Check your own tool list first; installing nothing is the best outcome. |
| 2 | **Codex** → the official OpenAI **`pdf` skill** (repo `openai/skills`, path `skills/.curated/pdf`; lands in `~/.codex/skills/pdf`) | page count, text extraction | It sets up its own pure-Python extractors (pypdf / pdfplumber) when needed. |
| 3 | **GitHub Copilot / VS Code** → the **PDF Utilities** extension (`GleidsonFerSanP.pdf-utilities`) | MCP tools `get_pdf_info` (page count) and `read_pdf` (text) | Self-contained JavaScript — no Python needed. Check the extension is the verified (blue-check) publisher before installing. |
| 4 | **Python already on the machine** with a pure-Python PDF library (pypdf or pdfplumber) | page count, text extraction | Use only if present; don't install system packages for it. |
| 5 | Nothing above | — | **Stop.** Tell the user to install option 2 (Codex) or 3 (Copilot), then retry. Never read the PDF "from memory". |

Not recommended for this project: **poppler** (poor downloads / PATH problems on bare Windows)
and **PyMuPDF** (extra install). Don't suggest them as a fix.

Scanned PDFs (page images with no text layer) are **outside** this toolchain: they need OCR
first. Follow the "Stop rule — unusable text" in `SKILL.md`.

## Smoke test — do this once after picking a method

On one real file from the resources folder, confirm all of:
1. the page count comes back and looks plausible;
2. text from a range of front-matter pages is readable (not empty, not garbled);
3. you can find a known title by searching a short page range.

If any step fails, move to the next row in the table rather than working around it.

## Recording the result

Once the smoke test passes, write the method that worked into `AGENTS.md` (section 2, "PDF
reading method verified on this machine") — e.g. "OpenAI `pdf` skill" or "PDF Utilities
`read_pdf`". The tutor then uses the same method without re-probing. If the machine changes,
re-run the probe.

## Adding a tool

Add one row to the table: where it comes from, which of the three abilities it provides, and
one line of caveats. Keep names and sources only — no shell commands.
