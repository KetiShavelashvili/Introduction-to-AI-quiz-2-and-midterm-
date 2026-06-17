# Academic Transfer Planner — Documentation

> **Course:** Design Patterns · Midterm Assignment  
> **Student:** Keti Shavelashvili  
> **Program:** Computer Science  
> **Repository:** [github.com/KetiShavelashvili/Itroduction-to-AI-quiz-2-and-midterm-](https://github.com/KetiShavelashvili/Introduction-to-AI-quiz-2-and-midterm-)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Features](#2-features)
3. [Course List](#3-course-list)
4. [Equivalency Algorithm](#4-equivalency-algorithm)
5. [Target Programs & Course Mappings](#5-target-programs--course-mappings)
6. [How to Use](#6-how-to-use)
7. [Improvement Plan — AI-Powered Syllabus Comparison](#7-improvement-plan--ai-powered-syllabus-comparison)

---

## 1. Project Overview

The **Academic Transfer Planner** is a single-file web application (HTML + CSS + JavaScript) that helps a Computer Science student evaluate a potential transfer to another engineering or mathematics program at Ilia State University.

It displays the student's completed and in-progress courses, lets the user select a target program from a dropdown, and — on clicking **Transfer** — generates an equivalency table showing which of the student's passed courses correspond to courses in the chosen program.

---

## 2. Features

| Feature           | Description                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------------------- |
| Course table      | Displays all transcript courses plus 5 additional CS courses, each with a Yes/No passed status |
| Program badge     | Clearly shows the current program: **Computer Science**                                        |
| Program dropdown  | Lets the user pick one of 3 target programs                                                    |
| Transfer button   | Triggers the equivalency calculation and renders the result table                              |
| Equivalency table | Maps each passed course to its best match in the target program, or marks it `N/A`             |

---

## 3. Course List

### Transcript courses (from Argus)

| Course                                                  | Passed |
| ------------------------------------------------------- | ------ |
| Academic Techniques (ENG)                               | Yes    |
| Basics of Physics I (including Lab) (ENG)               | Yes    |
| Calculus I (ENG)                                        | Yes    |
| Calculus II (ENG)                                       | No     |
| English Language Course C1-1 (ENG)                      | Yes    |
| English Language Course C1-2 (ENG)                      | Yes    |
| Introduction to General Chemistry (Including Lab) (ENG) | Yes    |
| Introduction to Linear Algebra (ENG)                    | Yes    |
| Introduction to Modern Thought I (ENG)                  | Yes    |

### Additional Computer Science courses (always Yes)

- Data Structures & Algorithms
- Database Systems
- Operating Systems
- Computer Networks
- Software Engineering

---

## 4. Equivalency Algorithm

### Overview

The algorithm uses **keyword-based Jaccard similarity** to compare a source course name against every course in the target program, then returns the best match if the similarity score is above a threshold.

### Step-by-step

**Step 1 — Normalize both names**

```javascript
function normalize(s) {
  return s
    .toLowerCase()
    .replace(/\(.*?\)/g, "") // remove parenthetical notes like (ENG) or (Lab)
    .replace(/[^a-z0-9 ]/g, " ") // strip punctuation
    .replace(/\s+/g, " ")
    .trim();
}
```

Examples:

- `"Basics of Physics I (including Lab) (ENG)"` → `"basics of physics i including lab"`
- `"Calculus I (ENG)"` → `"calculus i"`

**Step 2 — Tokenize into word sets**

```javascript
const srcWords = new Set(srcNorm.split(" ").filter((w) => w.length > 2));
```

Words shorter than 3 characters (e.g. `"i"`, `"of"`) are filtered out as stop-words to reduce noise.

**Step 3 — Compute Jaccard similarity**

```
score = |intersection(srcWords, targetWords)| / |union(srcWords, targetWords)|
```

This gives a value between 0 (no shared words) and 1 (identical word sets).

**Step 4 — Substring boost**

If one normalized name contains the other as a substring, the score is boosted by `+0.25` (capped at 1.0). This handles cases like:

- Source: `"Calculus I"` → target: `"Calculus I"` → exact substring match → boosted

**Step 5 — Apply threshold**

A match is accepted only if `score >= 0.25`. Below this threshold, the result is `N/A`, meaning no reasonable equivalent was found.

### Rules applied in practice

- **Calculus I** → matches `Calculus I` in Computer Engineering, EEE, Civil Engineering, and Mathematics.
- **Introduction to Linear Algebra** → matches `Linear Algebra` (substring match after normalization).
- **Basics of Physics I** → matches `Physics I` (keyword overlap).
- **Introduction to General Chemistry** → matches `Chemistry for Engineers` (keyword `chemistry` shared).
- **Data Structures & Algorithms** → matches `Data Structures & Algorithms` exactly in Computer Engineering.
- **Academic Techniques / Modern Thought** → match `N/A` in most programs (no keyword overlap with technical courses).

### Why Jaccard?

Jaccard similarity is a simple, transparent metric that works well for short course names without requiring any external libraries or AI calls. It is deterministic — the same input always produces the same result — which makes it easy to audit and explain.

---

## 5. Target Programs & Course Mappings

The dropdown offers three programs (all from [bte.iliauni.edu.ge](https://bte.iliauni.edu.ge/en/bachelor-programs/)):

- **Computer Engineering**
- **Electrical and Electronics Engineering**
- **Civil Engineering**
- **Mathematics**

Each program's course list is hard-coded based on its official curriculum document.

---

## 6. How to Use

1. Open `index.html` in any modern browser — no server or installation required.
2. The course table loads automatically on page load.
3. Select a **target program** from the dropdown.
4. Click the **🚀 Transfer** button.
5. The equivalency table appears below, showing which of your completed courses have recognized equivalents in the chosen program.

---

## 7. Improvement Plan — AI-Powered Syllabus Comparison

### Motivation

The current keyword-based algorithm is a practical starting point, but it has clear limitations:

- It cannot distinguish between courses that share words but differ in depth (e.g. _Introduction to Linear Algebra_ vs _Advanced Linear Algebra_).
- It ignores the actual content of courses — two courses with very different names might cover identical material, while two courses with similar names might diverge significantly.
- It requires manual maintenance of the course lists.

A robust solution would instead compare **syllabi** directly and use AI to assess content-level equivalency.

---

### Proposed Algorithm: Automatic Syllabus Comparison

#### High-level architecture

```
┌─────────────────────┐
│  Load syllabus PDFs │   ← from university website or uploaded by student
│  for both programs  │
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  Extract text from  │   ← PDF parsing (e.g. pdf.js, PyMuPDF)
│  each syllabus      │
└────────┬────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  Chunk syllabus into sections:      │
│  - course name                      │
│  - learning outcomes                │
│  - topics / weekly schedule         │
│  - assessment methods               │
└────────┬────────────────────────────┘
         │
         ▼
┌───────────────────────────────────────────────┐
│  Embed each course description with an        │
│  embedding model (e.g. text-embedding-3-small) │
│  → produces a vector per course               │
└────────┬──────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────┐
│  For each passed course, compute cosine          │
│  similarity against all target program courses   │
│  → top-k candidates                             │
└────────┬─────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────┐
│  Send top-k pairs to an LLM (e.g. Claude) with the  │
│  prompt:                                             │
│  "Given these two course syllabi, determine if they  │
│   are equivalent (>70% content overlap). Respond    │
│   with: match / partial / no match + 1-line reason"  │
└────────┬─────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────┐
│  Render equivalency table   │
│  with AI-generated verdicts │
│  and confidence scores      │
└─────────────────────────────┘
```

#### Detailed steps

**Step 1 — Syllabus ingestion**

The application would accept a URL to the university's bachelor program page (e.g. `bte.iliauni.edu.ge/en/bachelor-programs/`) and automatically crawl and download the PDF syllabi for each course in the source and target programs.

**Step 2 — Text extraction and structuring**

Each PDF is parsed to extract:

```
{
  "course_name": "Calculus I",
  "credits": 5,
  "learning_outcomes": ["Understand limits", "Compute derivatives", ...],
  "weekly_topics": ["Week 1: Real numbers", "Week 2: Limits", ...],
  "assessment": "Midterm 30%, Final 50%, Homework 20%"
}
```

**Step 3 — Semantic embedding**

Each structured course description is converted into a dense vector using an embedding model. This captures meaning rather than just keywords:

- _"Introduction to Linear Algebra"_ and _"Matrix Theory and Linear Maps"_ would produce similar vectors even though they share few exact words.

**Step 4 — Candidate shortlisting (cosine similarity)**

For each source course, the top 3 most similar target courses are retrieved using cosine similarity on their embeddings. This is fast and eliminates obviously unrelated courses before the expensive LLM step.

**Step 5 — LLM verdict**

The top candidates are sent to a language model with the two syllabus texts side by side. The model is prompted to produce a structured verdict:

```json
{
  "verdict": "match",
  "confidence": 0.91,
  "reason": "Both courses cover limits, derivatives, and integrals at the same depth with equivalent credit hours."
}
```

The LLM can detect subtle differences that embeddings miss — for example, distinguishing a calculus course for engineers (applied, numerical) from one for mathematics students (proof-based, theoretical).

**Step 6 — Result table**

The final table presents:

| Your course                      | Target course   | Verdict  | Confidence | Notes                                       |
| -------------------------------- | --------------- | -------- | ---------- | ------------------------------------------- |
| Calculus I                       | Calculus I      | ✅ Match | 91%        | Identical scope and credit hours            |
| Data Structures & Algorithms     | Data Structures | ✅ Match | 85%        | Minor difference in algorithm coverage      |
| Introduction to Modern Thought I | —               | ❌ N/A   | —          | No humanities requirement in target program |

#### Why AI is essential for this step

Keyword matching can tell you that _"Physics I"_ and _"Physics I"_ share the same words. What it cannot tell you is:

- whether the versions are equivalent in depth (3 credits vs 6 credits),
- whether one focuses on mechanics and the other on electromagnetism,
- whether laboratory hours count separately or are included.

A language model reading the actual syllabus text can reason about all of these dimensions simultaneously, producing a verdict that is both more accurate and more explainable than any rule-based system.

#### Future extensions

- **Automated credit hour negotiation**: if two courses match in content but differ in credits, the AI suggests a partial transfer credit.
- **Multi-language support**: syllabi at Georgian universities are often in Georgian; the LLM can compare them across languages.
- **Feedback loop**: students can flag incorrect equivalency decisions; the corrections are stored and used to fine-tune the prompts over time.
- **Regulatory compliance check**: the system can cross-reference the computed equivalencies against the official ministry transfer rules and flag any conflicts.
