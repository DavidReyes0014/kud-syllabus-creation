---
name: gca-syllabus
description: Build quarterly Technology class syllabi for Great Commission Academy (GCA) using the KUD framework (Know-Understand-Do) and Standards-Based Grading. Use this skill whenever the user mentions creating, editing, or updating a GCA syllabus — including phrases like "syllabus", "quarterly plan", "KUD plan", "week-by-week plan", any GCA grade level (1st through 11th), any Technology class quarter (Q1-Q4), or whenever the user references Long Range Planning files, KUD standards, or the Mr. David Reyes Technology curriculum. Produces either a Word document (.docx) for editing or a minimalist formal PDF for distribution, both with the official GCA brand palette (navy + red + gray) and per-week KUD rubrics.
---

# GCA Syllabus Builder

This skill builds quarterly syllabi for the Great Commission Academy (GCA) Technology class. Each syllabus is a self-contained document for one grade × one quarter, with six standardized sections that combine the **KUD framework** (Know-Understand-Do, Carol Ann Tomlinson) with **Standards-Based Grading** (1-4 score scale).

The teacher using this skill is **Mr. David Reyes**, who teaches Technology at GCA for grades 1-11 in the 2025-2026 school year.

## When to use this skill

Use this skill whenever the user asks for any of:

- A new syllabus for a specific grade and quarter (e.g. "build the 9th grade Q2 syllabus")
- Edits to an existing syllabus (e.g. "update the week 5 KUD rubric for 8th grade Q1")
- Format conversions (docx → pdf or vice versa)
- Adapting the curriculum from the Long Range Planning xlsx files into formal syllabus documents
- Anything mentioning KUD standards, the "Wk · Chapter · Content · Standard · Target" week table, or GCA-specific terms like "Mr. David Reyes", "Great Commission Academy", or the 1-4 grading scale

If the request is ambiguous — for example "make a syllabus" without specifying a grade — ask which grade and quarter before proceeding.

## Two output formats

The same data produces two formats. Always ask which the user wants if it isn't clear from context.

| Format | When to choose it | Renderer |
|---|---|---|
| **Word (.docx)** | Editing, collaborating with other teachers, in-class versions that need tweaks | `docx` Node.js library |
| **Minimalist PDF** | Distribution to students/parents, archival, anything print-ready, formal presentation | HTML + CSS via Playwright + Chromium |

Both formats share the **same six sections**, the **same data shape**, and the **same color palette**. Only the rendering differs.

## Workflow

The build process always follows these steps in order:

1. **Confirm scope** — grade, quarter, and output format (docx, pdf, or both)
2. **Source the curriculum data** — week topics, chapters, and standards come from the Long Range Planning xlsx files (`Long_Range_Planning_20252026__Media.xlsx` for grades 7-11, `Long_Range_Planning_20252026__Basica.xlsx` for grades 1-6). Standards per grade come from the standards list (Technology class).
3. **Write the KUD rubric content** — for each week and each KUD standard, write the Know / Understand / Do descriptors calibrated to the target score level for that week. See `references/kud-writing-guide.md` for detailed writing guidance.
4. **Build the file** — use the appropriate format guide (see below)
5. **Validate and present** — copy the output to `/mnt/user-data/outputs/` and present it to the user

## Format build guides

Two complete build guides are bundled. **Read the relevant one before writing any code**:

- `references/docx-build-guide.md` — Word document format. Uses the `docx` Node.js library. Documents the full palette, all helper functions (`cell`, `hdr`, `secHead`, `kudBlock`, `weekTable`, etc.), data shape, and assembly pattern.
- `references/pdf-build-guide.md` — Minimalist formal PDF format. Uses HTML + CSS rendered through Playwright/Chromium. Documents the CSS palette, section CSS, week table HTML structure with `rowspan`+`colspan`, page-break control, and the logo base64 embedding flow.

Both guides reference the **same data shape**, so once a quarter's data object is defined, either format can be built from it.

## The six standardized sections

Every syllabus has exactly these sections after the cover page, always in this order:

| # | Title | Component |
|---|---|---|
| 01 | Learning Progression | Skills ladder — standards ordered by dependency |
| 02 | By the End of This Quarter, I Can... | I-Can checklist of observable skills |
| 03 | Week-by-Week Plan | Week table with per-week KUD rubric, on its own page in PDF |
| 04 | KUD Standards | One KUD block per standard for the quarter |
| 05 | Participation & Assessment Policy | Submission, late work, re-assessment rules |
| 06 | Grading Scale | 1-4 score scale with color-coded descriptions |

Do not add, remove, or reorder sections without explicit user confirmation.

## The GCA palette (always use these exact colors)

```
Structural — GCA brand
  Navy:   #1B3A8C    headers, section bars, Wk column
  Red:    #C0161C    accent rules, KUD code pill, dividers
  Gray:   #808080    muted text, secondary labels

KUD layer label colors
  Know       #1B3A8C  (navy — foundational layer)
  Understand #A8601A  (warm amber — distinct from red)
  Do         #2E7D32  (forest green — earned/achieved)

KUD row fills
  Know row       #E8EEF9  (light navy tint)
  Understand row #FDF3E3  (light amber tint)
  Do row         #E8F5E9  (light green tint)

Score pill fills (Target column in week table)
  Score 4 — Exceeds     #E8F5E9  (green)
  Score 3 — Meets       #E8EEF9  (navy)
  Score 2 — Approaching #FDF3E3  (amber)
  Score 1 — Beginning   #FDECEA  (red)
```

The palette is non-negotiable. If the user wants to change colors, push back gently — the colors carry meaning (KUD layers, score progression) and changing them weakens the document's coherence. Only change colors if the user is explicit and persistent.

## The data shape (used by both formats)

Every quarter is one JavaScript object:

```javascript
const q = {
  grade:       "8th Grade",
  num:         1,                        // 1-4
  topic:       "Research, Writing & Presentation Skills",
  weeks:       "1 - 10",
  description: "2-3 sentence course description for the cover.",

  // Cover standards strip + KUD blocks (Section 04)
  standards: [
    { code: "S1", fullName: "AI Usage",        fill: "E8EEF9", color: "1B3A8C", weeks: "1-2",
      know: "...", understand: "...", do: "..." },
    { code: "S2", fullName: "Writing Crafts",  fill: "FDF3E3", color: "A8601A", weeks: "3-7",
      know: "...", understand: "...", do: "..." },
    { code: "S3", fullName: "Office Software", fill: "E8F5E9", color: "2E7D32", weeks: "1-10",
      know: "...", understand: "...", do: "..." },
  ],

  // Skills ladder (Section 01)
  ladderSteps: [
    { label: "S1  Foundational Standard",   fill: "E8EEF9", color: "1B3A8C", note: "Why this comes first." },
    { label: "S2  Intermediate Standard",   fill: "FDF3E3", color: "A8601A", note: "Why this comes second." },
    { label: "S3  Capstone Standard",       fill: "E8F5E9", color: "2E7D32", note: "Why this is the capstone." },
  ],

  // I-Can checklist (Section 02)
  checklist: [
    "Observable skill statement 1.",
    "Observable skill statement 2.",
    // ... typically 8-12 items per quarter
  ],

  // Week-by-week plan with per-week KUD rubric (Section 03)
  weekData: [
    {
      week:    1,
      chapter: "Chapter Name",
      content: "Topic 1  |  Topic 2",
      std:     "S1, S3",
      score:   "2",                       // Target mastery: "1"-"4", or null for holiday weeks
      kud: {
        know:       "Facts and vocabulary for this specific week's topic.",
        understand: "The big idea behind this week's content.",
        do:         "The observable task at the target score level.",
      }
    },
    // Holiday week (KUD rows skip when know === "—"):
    { week: 31, chapter: "Semana Santa", content: "Holy Week — No Class", std: "—", score: null,
      kud: { know: "—", understand: "—", do: "—" } },
  ],

  // Participation & Assessment policy (Section 05) — usually shared across all quarters
  policyRows: [
    ["Submission Format",   "Work completed in class. Files shared via Google Classroom."],
    ["Late Work",           "Formative: feedback within one week. Summative: up to 5 days."],
    ["Re-Assessment",       "Scores of 1 or 2 are not final. One re-assessment per standard."],
    ["Re-Assessment Steps", "1. Review feedback. 2. Redo formative. 3. Submit. 4. Schedule within 2 weeks."],
    ["Score Rule",          "The higher score always replaces the original."],
  ],
};
```

## KUD writing rules (critical)

The KUD descriptors are the heart of the syllabus. Sloppy KUD writing produces a sloppy syllabus. Always follow these rules — `references/kud-writing-guide.md` has the detailed version.

**Know** — facts, vocabulary, definitions. Sentences typically start with "How to…", "What…", "The difference between…", "The components of…". Concrete and recallable.

**Understand** — the enduring insight, the "why". One sentence. Often starts with "Every…", "All…", or sets up a contrast like "X is not Y — it is Z." This is the layer students forget if you teach it shallowly.

**Do** — a specific, observable, measurable task. Must match the target score level for that week:
- **Score 2** (Approaching) → partial demonstration with scaffolding
- **Score 3** (Meets) → independent full mastery
- **Score 4** (Exceeds) → transfer or application in a new context

The progression of target scores across a quarter usually follows: weeks 1-3 at score 2, weeks 4-8 at score 3, weeks 9-10 at score 4. Adjust to fit the actual learning arc.

## Holiday and event weeks

Many weeks coincide with Honduran school events (Fiestas Patrias, Morazan Holiday, Encuentros, Father's Day, etc.) or have no class (Semana Santa, Teacher Training). For these:

- If there is still a regular class topic that week → keep the full KUD entry. Event names are tracked separately and are NOT shown in the syllabus (the Notes column has been removed by design).
- If the week is fully cancelled (e.g. Holy Week) → use `score: null` and `kud: { know: "—", understand: "—", do: "—" }`. The week table renders only the summary row for these weeks; KUD sub-rows are skipped.

## When to invoke the bundled scripts

The skill includes a logo preparation script for first-time setup of a build environment. After that the logo is reused.

- `scripts/prepare-logo.py` — One-time setup. Removes the black background from the GCA isotipo PNG using connected-component flood-fill from image borders (so internal black details like the book spine are preserved). Outputs both a transparent PNG (for docx) and a base64 text file (for PDF). Only run once per environment.

## Output presentation

Always save the final file to `/mnt/user-data/outputs/` and call `present_files` so the user can download it. Use this filename convention:

- docx: `Syllabus_[Grade]_Q[N].docx` (e.g. `Syllabus_8thGrade_Q1.docx`)
- pdf:  `Syllabus_[Grade]_Q[N].pdf`

Do not present intermediate files (data modules, scratch HTML, base64 text). Only the final deliverable.

## When in doubt

- **Ambiguous grade/quarter** → ask before building
- **Format not specified** → ask docx, pdf, or both
- **User wants to change palette/structure** → push back gently first; only proceed if they confirm
- **Unsure about KUD content** → reference `references/kud-writing-guide.md` for examples by subject
