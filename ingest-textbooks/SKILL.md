---
name: ingest-textbooks
description: Ingest a folder of teaching materials (PDF textbooks, lecture notes, handouts, and/or Jupyter-notebook repos) for any subject and generate an AGENTS.md study index — the AI tutor's self-index with a resource inventory, page-offset navigation table, per-source tables of contents cross-referenced to real PDF pages, a topic→best-source map, and tutoring conventions. Use when the user wants to set up a new subject for tutoring, add materials to an existing index, or regenerate/refresh AGENTS.md.
---

# Ingest Materials → AGENTS.md

Turn a directory of learning resources into a single `AGENTS.md` that an AI tutor reads
at the start of each session. The goal is an index that lets the tutor (a) name every
resource and its character, (b) jump to any section by real PDF page, and (c) pick the
best source for any topic.

This skill is **subject-independent**: the subject, the sources, and the teaching posture
all come from the user and the materials — never from this skill. Start the output from
`AGENTS.template.md`, which sits next to this file (e.g. `~/.codex/skills/ingest-textbooks/`).

## Inputs

- A resources folder (default `textbooks/`; may be a symlink). Ask the user if absent.
- The subject name and an optional course tag. Ask if not given.
- Optionally, a seed/intent note from the teacher (how they want students taught, topics to
  skip, citation style). Use it if present; do not require it.

If regenerating an existing `AGENTS.md`, read it first and **preserve** any notes and
conventions the user added — never discard them.

## Capabilities needed

This skill needs three abilities on PDFs. It does not care which tool provides them — use
whatever this environment offers, and probe before relying on one. `references/pdf-toolchain.md`
lists the recommended tools, the probe order, and a smoke test; read it before the first
extraction:

1. **Page count** of a PDF.
2. **Extract text** from a page range (absolute file path in, text out).
3. **Search** text for a title/keyword to find the page it appears on (extract a range and
   look in it, if no search tool exists).

Notebook repos need none of these: they are plain text files under chapter folders — list
directories and open the files as text.

If the environment offers **none** of the PDF abilities, stop and tell the user which
recommended tool to install (see `references/pdf-toolchain.md`). Never fabricate page
contents, titles, or page numbers. Once a method passes the smoke test, record it in
`AGENTS.md` so the tutor uses the same one.

Extractors do not preserve print layout: columns and ToC page numbers may reflow, so match
ToC titles to page numbers deliberately instead of trusting the text order.

## Stop rule — unusable text

After extracting the first front-matter pages of a file, check the text is real. Treat the
file as having **no usable text layer** if any of these holds:

- the text is empty or only a few characters per page (typical of scanned page images);
- the text is mostly garbage — replacement characters, random symbols, or unreadable
  CJK/Unicode caused by font-encoding problems;
- the ToC cannot be recognised at all in a range where a ToC should be.

When that happens: **stop work on that file**, tell the user which file and what you saw,
write **nothing** for it in `AGENTS.md` (no guessed title, ToC, or pages), and ask whether
to continue with the remaining files. The usual fix is to OCR the file first or supply a
text-based version. Do not "do your best" from the filename or from memory.

## Process

Work one resource at a time. Do **not** read whole books — only front matter, the ToC,
and a few verification pages.

### 1. Inventory the folder
List the resources folder. Classify each entry: PDF (textbook, lecture notes, handout),
notebook repo (a directory of `.ipynb` files), or data/archive to ignore. For each PDF get
the page count. Note filenames are often generic — identify the actual source in step 3.

### 2. Locate each PDF's table of contents
The ToC is usually a few pages into the front matter. Extract a generous front range
(about the first 40 pages) and look for "contents" / "目錄" or an equivalent. Then extract
the ToC pages themselves. Capture the section numbers and the **printed page numbers** the
source lists.

Not every source is a book. Lecture slides, handouts, and notes may have no ToC, no section
numbers, or no printed page numbers. In that case:
- list the headings/topics as they appear, in order;
- use the **PDF page** as the page number, with offset 0;
- cite by chapter or heading name where there is no section number;
- say so in the inventory ("no printed pagination — PDF pages used").

### 3. Identify the source (title, author, edition)
Read the title page if present. If the filename is generic and no clean title page exists,
**infer** author/edition from distinctive structure (signature chapter titles, special
features, ornaments) and **say so explicitly** in the inventory — mark it "author inferred,
not read off a title page." Never assert an identity you didn't verify; flag the inference.

### 4. Compute the printed→PDF page offset, then VERIFY it
Where the source has printed page numbers, they are the canonical reference, but the PDF is
shifted by front matter. Estimate the offset, then confirm by extracting the expected pages
and searching for a known section title (e.g. expecting printed p.1 at PDF p.25 → offset
+24: extract a few pages around PDF p.25 and check the first section actually starts there)
so the table is trustworthy. Record the **verified anchor** (e.g. "printed p.1 = PDF p.25")
and note that offsets drift ±1–2 pages around part-openers and divider pages, so precise
jumps should re-search by title rather than trust the offset blindly.

### 5. Transcribe tables of contents
For each source, list chapters with their sections and **printed** page numbers, exactly as
the source prints them. Keep it dense (one line per chapter, sections inline). Include
appendices and answer-key locations. For notebook repos, list chapter folders and the
language/stack used; flag any chapter missing from the repo.

### 6. Build the topic → best-source map
This is the highest-value section. For each major topic that appears across the sources,
recommend a **primary** source (the clearest/deepest for that topic) and **supplements**,
using "→" for primary and "+" for supplements. Base recommendations on each source's
observed character — what you saw in its ToC, front matter, and sampled pages (e.g. gentle
and scaffolded, encyclopedic reference, concise review, hands-on code). Do not import
opinions about a book from memory; if you cannot judge, say "character not assessed".
Cover every topic that appears across the sources.

### 7. Write AGENTS.md
Fill in `AGENTS.template.md` section by section (adapt headings to the subject):
1. **Header + Purpose**
2. **Resource Inventory** — Tag | Resource | Type | Character | Pages
3. **How to Navigate the PDFs** — offset table, plus the "verify by search" rule
4. **Tables of Contents**
5. **Topic → Best-Source Map**
6. **Tutoring Conventions** — carry over anything the teacher supplied; keep the
   user-owned notes block intact on regeneration

Use printed page numbers as the canonical citation where they exist; the offset table is
how the tutor turns those into PDF pages. In the navigation section, describe how to read a
page range and search for a title in terms of *capabilities*, not product names or shell
commands — the tutor will use whatever the machine offers.

## Quality bar

- Every offset has a **verified** anchor, not just an estimate.
- Every inferred identity is flagged as inferred.
- The topic map names a primary source for every topic and is consistent with each source's
  observed character.
- Page numbers are the source's printed numbers, transcribed accurately from the ToC.
- No file with unusable text appears in the index (see the stop rule).
- On regeneration, user notes and conventions survive.

## After writing

Tell the user what was indexed (N sources, page counts, any inferred identities, skipped
files with unusable text, or missing chapters) and offer to start tutoring or to spot-check
a couple of the verified anchors.
