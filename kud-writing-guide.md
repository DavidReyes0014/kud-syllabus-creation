# KUD Writing Guide
### How to Write Know-Understand-Do Descriptors for the GCA Technology Syllabus

This guide is for Claude when populating the `kud` field for each week in `weekData`, and for the per-standard KUD blocks in `standards`. KUD writing is the most subjective and most consequential part of the syllabus — sloppy KUD content makes the entire document weaker, even when the format is perfect.

---

## The KUD framework in one paragraph

The KUD framework (developed by Carol Ann Tomlinson, *The Differentiated Classroom*) breaks any learning objective into three distinct layers. **Know** is the factual, recallable substrate — vocabulary, definitions, procedures, formulas. **Understand** is the enduring insight — the "why" or "so what" that survives long after the facts are forgotten. **Do** is the observable, measurable performance — what the student demonstrates that proves both prior layers are in place. Strong instruction always lands all three; weak instruction stops at Know.

The three layers are **not the same content rephrased**. They are three different *kinds* of cognitive demand:

| Layer | Cognitive demand | Test it like… |
|---|---|---|
| Know | Recall | A quiz — "What is X?" |
| Understand | Explanation, application | A short answer — "Why does X matter? What does it imply?" |
| Do | Performance | A task with a deliverable |

---

## Writing each layer

### Know

**Purpose:** capture the concrete facts the student must hold in mind to do the rest.

**Good sentence starters:**
- "What…" / "How to…" / "The difference between…"
- "The components of…" / "The steps for…" / "Types of…"
- "The function of…" / "Rules for…"

**Example (Q1 Week 1 — Investigation Skills, target 2):**
> What makes a source credible (author, date, evidence, bias). What AI tools are and how they assist research.

**Why this works:** Two concrete items. Both recallable. A student studying for a quiz would underline these.

**Common mistakes:**
- ❌ Too vague: "Information about sources." → no concrete fact to recall
- ❌ Mixed with Understand: "How AI tools matter to good research." → that's an insight, not a fact
- ❌ Too long: a 4-sentence paragraph with multiple ideas → split it or simplify

---

### Understand

**Purpose:** name the enduring insight. The thing the student should still be able to articulate a year later, even if they forgot every fact in the Know layer.

**Good sentence starters:**
- "Every…" / "All…" / "Not all…"
- "X is not Y — it is Z." (contrast)
- "X exists because…" (causation)
- "X requires Y." (dependency)

**Example (Q1 Week 1 — Investigation Skills, target 2):**
> AI speeds up research but can fabricate — the researcher is always responsible for verifying.

**Why this works:** A real conceptual tension (AI vs. responsibility). One sentence. Survives the specifics of any one source or AI tool.

**Common mistakes:**
- ❌ Just rephrasing Know: "Sources should be credible." → that's a directive, not an insight
- ❌ Too generic: "Research is important." → true of everything; teaches nothing
- ❌ Multiple sentences: pick the one most worth remembering and drop the rest

---

### Do

**Purpose:** specify the observable task the student must perform to demonstrate the layer. **The Do statement must match the target score level for that week** (see calibration table below).

**Good sentence starters:**
- "List three…" / "Write a…" / "Build a…" / "Identify…"
- "Apply X to…" / "Trace…" / "Construct…" / "Deliver…"
- "Choose the correct…" / "Justify in one sentence…"

**Example (Q1 Week 1 — Investigation Skills, target 2):**
> List three credible sources using a checklist and identify one AI output that needs fact-checking.

**Why this works:** Both verbs (list, identify) are observable. Both have specific quantities (three, one). The task could be graded blind by another teacher.

**Common mistakes:**
- ❌ Unmeasurable: "Understand sources better." → not observable
- ❌ No quantity: "List credible sources." → how many? what counts?
- ❌ Mismatched to target score: see the next section

---

## Calibrating "Do" to the target score

Each week in `weekData` has a `score` field (`"1"`, `"2"`, `"3"`, `"4"`, or `null`). The **Do** descriptor must match what that score level requires:

| Target score | Level name | "Do" requirement |
|---|---|---|
| `"2"` | Approaching | Partial demonstration. Scaffolded (e.g. provided checklist, given starting structure). Small quantity. |
| `"3"` | Meets | Independent full mastery. Standard quantity. Student completes the task without scaffolding. |
| `"4"` | Exceeds | Transfer or application to a new context. Larger quantity, or independent design, or solving a novel problem. |
| `"1"` | Beginning | Not used in normal week planning — score 1 is what students receive when they haven't yet met the standard, not a target the week is aiming for. |
| `null` | (Holiday) | Use `kud: { know: "—", understand: "—", do: "—" }`. The week table skips the KUD rows. |

### Progression example (same standard, three weeks, increasing target)

**Standard:** S2 Writing Crafts (Q1)

| Week | Target | Do descriptor |
|---|---|---|
| 3 | "2" | Set up a correctly formatted Google Doc using MLS or APA style with all required section headings. *(Scaffolded — given a template.)* |
| 5 | "3" | Write two body paragraphs, each making a distinct argument supported by at least one cited source. *(Independent — student composes from scratch.)* |
| 10 | "4" | Deliver the full presentation to an audience demonstrating clear pacing, eye contact, and a confident response to at least one question. *(Transfer — performance in front of an audience, not just on paper.)* |

The Do progression should feel like a real arc: scaffolding → independence → transfer. If every week's Do is at score 3, the quarter has no growth.

### Typical quarter progression

For a standard 10-week quarter the score progression usually follows:

```
Weeks 1-3:   target 2 (introducing, partial demonstration)
Weeks 4-8:   target 3 (full mastery expected)
Weeks 9-10:  target 4 (transfer / capstone task)
```

Adjust to fit the actual learning arc — if the content is review of a prior quarter, target 3 may start earlier. If a new very hard topic comes mid-quarter, drop back to target 2 for one week.

---

## Examples by subject area

### Programming / Coding Concepts

**Week:** Types of Variables — Operators and Commands (target 2)

```
Know:       Variable types: integer, float, string, boolean. Arithmetic operators (+, -, *, /, %).
            Assignment vs comparison operators.
Understand: Variables are containers — their type determines what can go inside and what
            operations make sense.
Do:         Declare five variables with correct types and write two expressions using different
            operators for each.
```

### Office Software / Spreadsheets

**Week:** Tables and Table Tools (target 3)

```
Know:       How to convert a range to a table. Sort, filter, and freeze panes. Table formatting:
            headers, banded rows, borders.
Understand: A table is not just formatting — it is a structured data object that enables sorting,
            filtering, and referencing.
Do:         Build a formatted data table with at least 10 rows, apply sorting and filtering to
            answer two specific data questions.
```

### Research / Writing

**Week:** Building Arguments — Writing the Report Content (target 3)

```
Know:       What an evidence-based argument looks like: claim + evidence + explanation. How to
            integrate source citations into body paragraphs.
Understand: Arguments without evidence are opinions. Each body paragraph must connect a claim to
            verified data.
Do:         Write two body paragraphs, each making a distinct argument supported by at least one
            cited source.
```

### Design Thinking / Computational Thinking

**Week:** Simplifying Complex Problems (target 3)

```
Know:       Abstraction: identifying what is essential and ignoring what is not. Pattern
            recognition: finding repeating structures in problems.
Understand: Abstraction is how humans manage complexity — by ignoring irrelevant details, we can
            see the structure of a problem clearly.
Do:         Apply abstraction to a given complex scenario: identify the three most essential
            variables and explain what you deliberately ignored and why.
```

### Pseudocode / Algorithm Logic

**Week:** Elements of Logical Structures (target 3)

```
Know:       Sequence: steps execute in order. Selection: IF/ELSE branches based on a condition.
            Iteration: WHILE/FOR repeats while a condition holds.
Understand: All programs — regardless of complexity — are combinations of just these three
            structures. Mastering them means you can design any algorithm.
Do:         Write three separate pseudocode snippets: one sequence, one IF/ELSE selection, and
            one WHILE loop — each solving a different mini-problem.
```

### Capstone Week (target 4)

**Week:** Solving Algorithms (target 4)

```
Know:       How to trace an algorithm step by step. How to identify and correct a logic error in
            an algorithm.
Understand: Solving an algorithm by hand before running it reveals whether the logic is correct
            — debugging starts before the computer does.
Do:         Trace two given algorithms with sample inputs, predict their outputs, identify any
            logic errors, and correct them.
```

Note: the Do has **two algorithms** (not one), and requires **identifying and correcting errors** — both signals that this is a transfer/exceed task, not a "meets" task.

---

## Per-standard KUD vs per-week KUD

Each quarter has both:

1. **Per-week KUD** (`weekData[N].kud`) — scoped to that one week's specific topic, calibrated to that week's target score.
2. **Per-standard KUD** (`standards[N].know/understand/do`) — broader, scoped to the entire standard across all the weeks it covers.

The per-standard KUD is the "summative" version — it should describe what mastery of the whole standard looks like, not any single week. It typically appears in Section 04 of the document.

**Example — same standard, two views:**

**Per-week (Week 3, target 2):**
```
Know: MLS and APA formatting rules: headings, spacing, font, in-text citations.
      The four sections of a formal report.
Do:   Set up a correctly formatted Google Doc using MLS or APA style with all required
      section headings.
```

**Per-standard (S2 Writing Crafts, Weeks 3-7):**
```
Know:  MLS and APA format conventions (headings, spacing, in-text citations, bibliography).
       Structure of a formal academic report: introduction with objectives, evidence-based
       body arguments, synthesizing conclusion, and bibliographic record.
Do:    Write a complete research report in Google Docs: formatted introduction with clear
       objectives, at least two evidence-based body arguments, a conclusion, and a properly
       formatted bibliography in MLS or APA style.
```

The per-standard version covers everything S2 demands across all 5 of its weeks. The per-week version focuses on just that week's slice.

---

## Quick self-check before submitting KUD content

Before locking in a week's KUD, run through this checklist mentally:

- [ ] **Know** has at least 2 concrete, recallable facts (not opinions or summaries)
- [ ] **Understand** is a single sentence stating an enduring insight (not a directive or restatement of Know)
- [ ] **Do** has an observable verb and a specific quantity
- [ ] **Do** matches the week's target score level (scaffolded for 2, independent for 3, transfer for 4)
- [ ] The three layers describe **three different kinds of cognitive work**, not the same thing rephrased
- [ ] No layer exceeds ~2 sentences. KUD descriptors must fit in a table cell — long paragraphs break the format.

If any box is unchecked, rewrite that layer before continuing.
