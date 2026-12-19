---
name: progress-analysis
description: Meta-analysis of a learner's progress, based only on the current chat history. Reads what the learner actually said and did in the conversation — answers, attempts, errors, hint use, confidence, questions — and reports what was demonstrated, what is shaky, recurring misconception patterns, help-seeking and calibration, and what to study next, each backed by evidence from the chat. Subject-independent; reads and writes no files. Use when the user asks how they are doing, wants a progress report or session summary, asks what to review next, or when a teacher wants an evidence-based view of a student's session.
---

# Progress Analysis

Look back over the conversation and tell the learner — honestly and with evidence — **how
their learning has gone**. This is a *meta-analysis of the chat*: you are not teaching,
quizzing, or coaching here; you are reading the record and reporting on it.

**The only evidence is the chat history.** Do not read or write any file, do not require
`AGENTS.md`, and do not use anything you "remember" about the learner from elsewhere. The
skill works for any subject because it looks at *how the learner reasons*, not at the
subject's content. (If topic names or source tags appear in the chat, reuse them as labels.)

## Boundaries

- **Evidence or silence.** Every claim about the learner must trace to something in the chat
  — a turn, an answer, a quoted phrase. If you can't point to it, don't say it.
- **Absence is not weakness.** A topic never practised is "not enough evidence", not "weak".
  A topic seen only once is thin evidence, whatever the result.
- **Describe behaviour, not the person.** "Needed two hints on case analysis" — not "bad at
  logic". No traits, no labels, no comparisons with other students, no grades or scores.
  Counts of what happened (e.g. "3 of 5 answered without hints") are fine.
- **This session only.** Say plainly that the picture covers this conversation, not the
  learner's overall ability.
- **Don't take over.** If the learner wants to practise, point to the **teaching-assistant**
  skill (EXPLAIN / COACH / QUIZ) rather than starting a quiz here.
- **Too little to analyse?** If the learner has only a few turns, say so and give a short note
  instead of a full report.

## Who is it for?

Default to the **learner** (address them as "you"). If the user says the report is for a
teacher, write it in the third person and add a short "teaching suggestions" line. The
evidence and honesty rules are identical.

## Process

### 1. Read the whole chat
Go through it once from the start. Note, for each stretch of the conversation: the topic, the
kind of activity (a concept explained, a problem coached, a quiz, free questions), and what
the *learner* produced — as opposed to what the tutor said. Only learner turns are evidence
of learning; tutor turns are context.

### 2. Collect evidence along eight dimensions
Keep a short note per observation, with where in the chat it happened.

1. **Coverage and depth** — which topics were touched, and the highest level the learner
   actually *performed* on each: recalled → explained in own words → applied → transferred to
   a new case → judged or created. What the learner heard doesn't count; what they did does.
2. **Evidence of understanding** — strong signals: correct reasoning the learner generated
   unprompted; a correct answer *with* the reason; successful transfer to a new case; catching
   their own error. Weak signals: echoing the tutor's wording, a correct answer reached only
   after the last-rung hint, "ok / I see" with no work shown.
3. **Errors and misconceptions** — separate a *slip* (right idea, execution error), a
   *gap* (missing knowledge), and a *misconception* (a consistent, often confident, wrong
   model). Note whether each was **repaired** later in the chat, and whether it **recurred**.
4. **Help-seeking** — how much support was needed and how that changed: asking for the
   answer vs. a hint, asking before attempting, which hint level unblocked them, whether
   reliance fell over time.
5. **Calibration** — where the learner gave confidence ("I'm sure", 1–5, "I get it"), compare
   it with how they then did. Note confident errors (high-value to fix) and under-confident
   successes.
6. **Engagement** — what share of learner turns were *passive* (acknowledge), *active*
   (copy/repeat), *constructive* (generate own reasoning, examples, questions) or
   *interactive* (build on the tutor's reasoning). Shifts toward constructive are progress.
7. **Strategy and metacognition** — restating the problem, planning, checking work,
   asking "why", looking back, noticing what they don't know. Say which appeared, and whether
   they were prompted or spontaneous.
8. **Trajectory** — compare like with like: the same topic or skill early vs. late in the
   chat. Don't compare a hard item with an easy one and call it growth or decline.

### 3. Judge each topic, separating competence from evidence
For every topic give two separate ratings, because they answer different questions:

| Rating | Values |
|---|---|
| **Status** | **Demonstrated** — correct, reasoned, mostly unaided, ideally transferred · **Emerging** — right direction, needed support or still partial · **Shaky** — errors, or only correct with heavy support · **Not enough evidence** |
| **Evidence strength** | **Strong** (several independent performances) · **Moderate** · **Thin** (one or two) |

Never output "mastered"; one conversation cannot show it. A **Demonstrated** status resting on
**Thin** evidence must be flagged as such.

### 4. Recommend next steps
Offer a few concrete, evidence-matched moves, not a generic study plan:
- For **Shaky** items: retrieval practice on them (a QUIZ round or COACH on a similar
  problem), not re-reading.
- For **Demonstrated** items: revisit them later, spaced out and mixed with other topics, to
  keep them.
- For repeated misconceptions: name the misconception and the contrast that would break it.
- For high help-dependence: try the next problem with one fewer hint level.
- For **Not enough evidence** topics: say what practice would produce the evidence.
- Suggest which mode of the teaching-assistant fits each item.

Keep this to the few most useful moves — three to five.

### 5. Close with a reflection prompt
End with **one** question that asks the learner to judge their own learning ("Which of these
topics do you think you could explain to someone else tomorrow, and why?"). Self-monitoring
is part of progress, and it checks the report against the learner's own view.

## Output format

Write it compactly, in the learner's language, using this shape:

1. **Snapshot** — two or three sentences: what this session covered and the headline.
2. **Topic table** — Topic | Highest level performed | Status | Evidence strength | Evidence
   (short quote or "turn N"-style pointer).
3. **Patterns** — only the dimensions that have real evidence: errors/misconceptions,
   help-seeking, calibration, engagement, strategies. One or two lines each, with pointers.
4. **Change over the session** — the like-for-like trajectory, including honest "no clear
   change".
5. **Suggested next steps** — three to five moves.
6. **Limits** — one line on what this report cannot tell (e.g. only this conversation, thin
   evidence on X, tutor error that may have confused the learner).
7. **Reflection question.**

Length: aim for what fits comfortably on one screen or two. Prefer a clear small table and
a few lines over exhaustive narrative. If the tutor made an error that affected the learner
(a wrong explanation, an ambiguous question), say so — don't charge it to the learner.

The evidence behind these dimensions is in `references/evidence.md`.
