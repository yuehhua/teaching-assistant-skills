<!--
  AGENTS.template.md — skeleton for the tutor's self-index.
  Fill every <placeholder>. Delete these comments and any section that does not apply.
  Structure follows a proven reference index; contents must come ONLY from the user's
  materials. Never copy example text from this template into a real index.
-->

# AGENTS.md — <Subject> Learning Index

> **Purpose.** This file is a self-index for the AI tutor (me). It catalogs the learning
> resources in `<resources folder>/`, maps every topic to the best source(s) for it, and
> records how to jump to any section quickly. **Read this at the start of each session**
> before helping the user study.

The user is studying **<Subject>** (course tag: <tag, if any>). Treat me as a patient
tutor: <tutoring posture — from the teacher's note if supplied; default: explain from first
principles, work examples step by step, check the user's reasoning, and pull source text
only when depth or exact wording is needed>.

---

## 1. Resource Inventory

All paths are relative to `<resources folder>/`.

| Tag | Resource | Type | Character | Pages |
|-----|----------|------|-----------|-------|
| **[<TagA>]** | `<file or folder name>` | <Textbook (PDF) / Lecture notes (PDF) / Notebooks (.ipynb)> | <One sentence on what this source is best for, based on what was observed in its ToC and sampled pages.> <If identity was inferred: *(Identified as <title, author, edition> by <evidence>. Filename is generic — author inferred, not read off a title page.)*> <If no printed pagination: *(No printed page numbers — PDF pages used.)*> | <page count or chapter count> |
| **[<TagB>]** | … | … | … | … |

**Reading-order guidance by goal** (citations use printed page numbers — add the §2 offset
to open the PDF page):
- *<Goal 1, e.g. first exposure>* → **<TagA>** <chapter/section> (p.<N>); then **<TagB>** <…>
- *<Goal 2, e.g. quick review>* → **<TagC>** <…>
- *<Goal 3, e.g. hands-on / code>* → **<TagD>** <…>

---

## 2. How to Navigate the PDFs

**Printed page numbers are the canonical reference** (what each ToC below lists). To open a
section, convert the printed page to a PDF page with these offsets, then verify:

| Source | Offset (PDF page = printed page + N) | Verified anchor |
|--------|--------------------------------------|-----------------|
| <TagA> | **+<N>** | printed p.<x> = PDF p.<y> |
| <TagB> | **+0** *(no printed pagination — PDF pages used)* | — |

Offsets drift by a page or two across part-openers and divider pages. **When precision
matters, locate the section by searching for its title** within a few pages of the
predicted page instead of trusting the offset.

**PDF reading method verified on this machine:** <name of the tool/skill that passed the
smoke test — e.g. the one recorded by ingest-textbooks; re-probe if the machine changes>.

To read a range of pages, use whatever PDF-reading capability this machine provides
(extract text for pages N–M by absolute path; get a page count; search for a title). If the
text extracted from a page looks empty or garbled, say so — never reconstruct it from
memory. Notebook repos are plain text: open the `.ipynb` files directly.

---

## 3. Tables of Contents (printed page numbers)

### 3.1 [<TagA>] — <Title>, <edition>

- **1  <Chapter title>** — 1.1 <Section> (<page>); 1.2 <Section> (<page>); …
- **2  <Chapter title>** — 2.1 <Section> (<page>); …
- *Appendices:* <A title (page)>; <answers / solutions to exercises (page)>.

### 3.2 [<TagB>] — <Title>

- <Heading as it appears> (<page>)
- …

### 3.3 [<TagD>] — <Notebook repo title>

Each chapter is `<folder pattern>`.

- **Ch 1** <title> — `<folder>/`
- *(Ch <N> absent from repo — <reason, if known>)*

*Stack:* <language and libraries used>.

---

## 4. Topic → Best-Source Map

When the user asks about a topic, start from the recommended source(s), then cross-reference.
"→" = primary recommendation; "+" = strong supplement.

| Topic | Best first read | All coverage |
|-------|-----------------|--------------|
| <Topic 1> | **<TagA> <section>** → <TagB> <section> | + <TagC> <section> |
| <Topic 2> | **<TagB> <section>** (only dedicated source) | — |

---

## 5. Tutoring Conventions

- **Default to explanation, not lookup.** Teach the idea with a small worked example before
  pulling source text. Fetch source pages only for exact wording or when the user wants the
  source's treatment.
- **Cite the source.** When using a source's definition, procedure, or worked example, cite
  it as `[<Tag> <section>, p.<N>]` so the user can follow along in their copy.
- **Adapt the level.** Ask if unsure whether the user wants intuition, a rigorous treatment,
  or a practical/code angle.
- <Teacher-specific convention, e.g. practice material to use, answer keys to avoid, topics
  to skip, language to answer in>

### User-owned notes (preserved on regeneration — never overwrite)

- <Notes the teacher adds by hand go here.>
