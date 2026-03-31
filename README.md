# test-case-designer

[中文文档](README.zh.md)

A Claude Code skill for systematic software test case design. Analyzes requirement documents or module descriptions and produces two structured deliverables using a layered combination of 7 proven test design techniques.

---

## Table of Contents

- [Background & Motivation](#background--motivation)
- [Design Philosophy](#design-philosophy)
- [Test Design Techniques](#test-design-techniques)
- [5-Phase Pipeline](#5-phase-pipeline)
- [Deliverable Format](#deliverable-format)
- [Installation](#installation)
- [Usage](#usage)
- [File Structure](#file-structure)
- [Design Standards](#design-standards)

---

## Background & Motivation

Writing test cases is one of the most judgment-intensive tasks in QA. Common failure modes:

- **Unsystematic coverage** — cases written from intuition, missing critical boundaries or logic branches
- **Wrong technique for the context** — applying equivalence partitioning where a decision table is needed, or vice versa
- **Analysis skipped** — jumping straight to case generation before fully understanding the requirements, then discovering misunderstandings late
- **No traceability** — test cases disconnected from requirements, making coverage impossible to prove

This skill encodes the methodology of a senior QA engineer: analyze first, select the right techniques, get the analysis reviewed, then generate cases systematically.

---

## Design Philosophy

### 1. Analysis Before Generation (Two-Stage Delivery)

The most expensive mistake in test design is generating hundreds of cases based on a misunderstood requirement. This skill enforces a mandatory gate:

```
Stage 1: Test Analysis Document  →  user reviews and approves
Stage 2: Test Case Set           →  generated only after approval
```

The analysis document surfaces all assumptions — equivalence classes, decision logic, state transitions — before a single test case is written. Corrections at this stage cost nothing.

### 2. Layered Strategy: Macro to Micro

Seven techniques are applied in a deliberate order, from the broadest coverage to the finest detail:

```
Layer 1  Scenario          →  Capture the full business picture first
Layer 2  Equivalence+BVA   →  Validate every input field precisely
Layer 3  Decision Table    →  Handle complex conditional logic
Layer 4  Orthogonal Array  →  Tame multi-parameter combination explosion
Layer 5  State Transition  →  Verify process continuity across states
Layer 6  Error Guessing    →  Fill gaps with experience-based intuition
```

This ordering ensures the most critical defects (broken core flows) are found first, and each layer has a non-overlapping purpose.

### 3. Risk-Driven Case Density

Not all areas of a module deserve equal test effort. The skill assigns risk levels during analysis and uses them to drive case density:

| Risk | P1 cases | P2 cases |
|---|---|---|
| 🔴 High (new feature, complex logic, security) | ≥3 | ≥2 |
| 🟡 Medium (modified feature, moderate complexity) | ≥2 | ≥1 |
| 🟢 Low (stable, display-only, low impact) | ≥1 | discretionary |

This makes prioritization explicit and defensible rather than intuitive.

### 4. Test Left Shift Support

Every test case includes a `Test Level` column (`UI` / `API` / `DB` / `Logic`). This enables automation engineers to immediately identify which cases can be automated at which layer — without re-reading the test steps. Aligned with Google Testing Blog and Spotify Squad Model practices.

### 5. Requirement Traceability (RTM)

Every test suite includes a Requirement Traceability Matrix mapping requirements → test cases. This proves coverage, prevents over-testing, and satisfies ISTQB and ISO 29119 audit requirements.

---

## Test Design Techniques

### Layer 1 — Scenario-Based Testing

**Core idea:** Simulate real user workflows end-to-end.

Scenario testing has the highest defect-detection probability for core business logic because it tests the system as a whole, not in isolated parts. Three flow types are identified:

| Flow Type | Description | Example |
|---|---|---|
| Main success path | All inputs valid, system behaves as designed | User logs in with correct credentials |
| Alternate path | Valid but non-default route | User logs in via SSO |
| Exception path | System handles errors gracefully | Wrong password 3× → account locked |

The main success path cases are automatically flagged as `Smoke ✓` — extracting a smoke test suite requires no extra work.

---

### Layer 2 — Equivalence Partitioning + Boundary Value Analysis

**Core idea:** Compress infinite inputs into a finite, representative set.

Equivalence partitioning divides the input domain into classes where all values behave identically. One representative per class is sufficient:

- Valid equivalence class
- Invalid class (below range)
- Invalid class (above range)
- Invalid class (wrong type/format)
- Invalid class (empty/null)

Boundary value analysis complements this — most defects cluster at the edges. For a range `[min, max]`, test 6 boundary points:

```
min-1  |  min  |  min+1  ...  max-1  |  max  |  max+1
```

---

### Layer 3 — Decision Table / Cause-Effect Graph

**Core idea:** Systematically cover all combinations of interdependent conditions.

When multiple conditions interact (e.g. "authenticated AND cart non-empty → allow checkout"), a decision table lists every combination and its expected outcome. Columns with identical outcomes are collapsed to reduce case count.

**Trigger:** 2 or more interdependent conditions.

---

### Layer 4 — Orthogonal Array (Pairwise Testing)

**Core idea:** Achieve maximum pairwise coverage with minimum test cases.

Cartesian product grows exponentially with parameters:

```
3 browsers × 3 OS × 2 languages = 18 combinations
```

The AllPairs algorithm reduces this to ~9 cases while guaranteeing every pair of parameter values appears at least once. This skill uses `scripts/allpairs.py` to compute the optimal set automatically — no manual orthogonal table construction needed.

**Trigger:** 3 or more parameters, each with 2 or more values.

---

### Layer 5 — Workflow / State Transition Testing

**Core idea:** Verify that state changes are correct, complete, and reject invalid transitions.

For features with explicit states (e.g. order: Draft → Pending → Approved → Published), three case types are required:

- Valid transitions (every arrow in the state diagram)
- Invalid transitions (jumps not shown in the diagram)
- Skip-step attempts (bypassing intermediate states)

**Trigger:** Module has explicit state changes.

---

### Layer 6 — Error Guessing

**Core idea:** Use experience and intuition to find defects that formal methods miss.

Applied last as a gap-fill pass. Standard checklist includes: null/empty inputs, extreme values, special characters (XSS, SQLi, path traversal), wrong data types, wrong sequences, concurrent operations, and business rule boundary violations.

---

## 5-Phase Pipeline

```
Input (requirements doc or module description)
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 1: ANALYZE & TAG                      │
│  Identify: flows, input fields, conditions, │
│  parameter sets, state transitions          │
│  (informal input → ask 2-3 questions first) │
└─────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 2: PROPOSE TECHNIQUE STACK            │
│  Recommend applicable layers, e.g.:         │
│  Layer 1 → Layer 2 → Layer 3 → Layer 6     │
│  User confirms or adjusts                   │
└─────────────────────────────────────────────┘
        │  confirmed
        ▼
┌─────────────────────────────────────────────┐
│ Phase 2.5: TEST ANALYSIS DOCUMENT           │  ← REVIEW GATE
│  Always: Module Overview, Scope Statement,  │
│           Risk Assessment, Coverage Targets,│
│           Error Guessing Analysis, RTM      │
│  Conditional (per selected layer):          │
│    Layer 1 → Scenario Analysis              │
│    Layer 2 → Equivalence & Boundary Tables  │
│    Layer 3 → Decision Table                 │
│    Layer 4 → Factor-Level Table + allpairs  │
│    Layer 5 → State Diagram (Mermaid)        │
│                                             │
│  ⛔ PAUSE — wait for user approval          │
│  User may request revisions before unlock   │
└─────────────────────────────────────────────┘
        │  approved
        ▼
┌─────────────────────────────────────────────┐
│ Phase 3: GENERATE IN LAYERS                 │
│  Apply each confirmed layer in order        │
│  Risk density rules drive P1/P2/P3 counts   │
│  Layer 4: run allpairs.py automatically     │
└─────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 4: OUTPUT UNIFIED TABLE               │
│  Merge all layers → {ModuleName}-test-cases │
│  Backfill RTM with generated TC-xxx IDs     │
└─────────────────────────────────────────────┘
```

---

## Deliverable Format

### Test Analysis Document (`{ModuleName}-test-analysis.md`)

| Section | Always / Conditional |
|---|---|
| 1. Module Overview | Always |
| 2. Test Scope Statement (In/Out of Scope) | Always |
| 3. Test Risk Assessment (🔴🟡🟢 per area) | Always |
| 4. Coverage Targets (P1/P2/P3 %) | Always |
| 5. Scenario Analysis | Layer 1 selected |
| 6. Equivalence & Boundary Analysis | Layer 2 selected |
| 7. Decision Table Analysis | Layer 3 selected |
| 8. Orthogonal Analysis + allpairs output | Layer 4 selected |
| 9. State Transition Diagram (Mermaid) | Layer 5 selected |
| 10. Error Guessing Analysis | Always |
| 11. Requirement Traceability Matrix (RTM) | Always |

### Test Case Table (`{ModuleName}-test-cases.md`) — 10 columns

| Column | Description |
|---|---|
| `ID` | Global sequential: `TC-001`, `TC-002` — never reset between layers |
| `Technique` | `Scenario` / `Equivalence` / `Boundary` / `Decision Table` / `Orthogonal` / `Workflow` / `Error Guessing` |
| `Test Level` | `UI` / `API` / `DB` / `Logic` — multiple allowed, `/`-separated |
| `Test Scenario` | One-line description of what is being tested |
| `Preconditions` | Required system state before execution |
| `Steps` | Numbered inline steps |
| `Expected Result` | Observable system response |
| `Priority` | `P1` / `P2` / `P3` |
| `Smoke` | `✓` for Layer 1 main success path cases only |
| `Requirement Ref` | `REQ-001` — auto-generated if source doc has no IDs |

Example rows:

| ID | Technique | Test Level | Test Scenario | Preconditions | Steps | Expected Result | Priority | Smoke | Requirement Ref |
|---|---|---|---|---|---|---|---|---|---|
| TC-001 | Scenario | UI | Valid login with correct credentials | Account exists, not locked | 1. Open /login 2. Enter valid username 3. Enter valid password 4. Click Login | Redirect to /dashboard; session cookie set | P1 | ✓ | REQ-001 |
| TC-002 | Boundary | API | Username at maximum length (32 chars) | Account not registered | 1. POST /register with 32-char username | 200 OK, account created | P2 | | REQ-003 |

---

## Installation

The skill files live in the `skill/` subfolder. Copy that folder to your AI tool's skills directory.

### Claude Code

**macOS / Linux:**
```bash
cp -r skill/ ~/.claude/skills/test-case-designer
```

**Windows:**
```powershell
xcopy /E /I skill %USERPROFILE%\.claude\skills\test-case-designer
```

### Trae

**macOS / Linux:**
```bash
cp -r test-case-designer/ ~/.trae-cn/skills/
```

**Windows:**
```powershell
xcopy /E /I test-case-designer %USERPROFILE%\.trae-cn\skills\test-case-designer
```

Then open Trae settings → **Rules & Skills** → **Skills** tab → click **Create**, upload `~/.trae-cn/skills/test-case-designer/skill/SKILL.md`. Trae will parse it automatically and the skill becomes available for prompting.

### Cursor

Add a rule in `.cursor/rules/test-case-designer.mdc` pointing to the skill:

```markdown
---
description: Use when designing software test cases
globs:
alwaysApply: false
---

Follow the workflow defined in the test-case-designer skill.
Skill file: @skill/SKILL.md
Technique reference: @skill/technique-reference.md
```

Then copy `skill/` into your project or a shared location accessible via `@` references.

### Python dependency (Layer 4 only)

```bash
pip install allpairspy
```

> Layer 4 (Orthogonal Array) requires Python 3 and `allpairspy`. All other layers work without Python.
> On Windows, if `python` is not in PATH, use `py` or the full path to `python.exe`.

---

## Usage

**Informal description (interactive mode):**
```
Write test cases for a login module. It has username and password fields,
and the account locks after 3 failed attempts.
```

**Formal requirements document (autonomous mode):**
```
Here is the PRD for our checkout flow: [paste document]
Design test cases for it.
```

Claude activates the skill automatically, walks through the 5-phase pipeline, outputs the Test Analysis Document for your review, then generates the full test case table after approval.

---

## Sample Output

Here is a complete example for a Login module demonstrating the skill's output:

| Document | Description |
|---|---|
| [Login-test-analysis.md](tests/sample/Login-test-analysis.md) | Test Analysis Document sample |
| [Login-test-cases.md](tests/sample/Login-test-cases.md) | Test Case Set sample |

---

## File Structure

```
test-case-designer/
  README.md
  README.zh.md
  skill/                   — Install this folder into your AI tool
    SKILL.md               — Main skill: 5-phase workflow, phase rules,
                             output format, common mistakes
    technique-reference.md — Technique mechanics: equivalence class tables,
                             boundary value formula, decision table template,
                             orthogonal array guide, state diagram format,
                             RTM template, risk/level definitions
    scripts/
      allpairs.py          — Pairwise combination generator (Layer 4)
                             Input: JSON parameter map
                             Output: Markdown table to stdout
  tests/                   — Sample outputs for reference
```

### allpairs.py interface

```bash
python scripts/allpairs.py --input '{"parameters": {"browser": ["Chrome","Firefox","Safari"], "os": ["Windows","macOS","Linux"]}}'
```

Output: Markdown table, each row is one pairwise test combination. Cartesian product of 3×3=9 reduced to ~6 rows with full pairwise coverage.

---

## Design Standards

| Standard / Practice | How it is applied in this skill |
|---|---|
| **ISO/IEC/IEEE 29119** | Test Analysis Document as mandatory pre-generation review gate |
| **ISTQB** | Requirement Traceability Matrix (RTM) in every test suite |
| **Google Testing Blog** | `Test Level` column enables test left shift — automation engineers can split by layer immediately |
| **Spotify Squad Model** | Risk-driven case density — high-risk areas get proportionally more P1/P2 cases |
| **Microsoft PICT** | AllPairs algorithm for pairwise testing — same mathematical foundation |
| **Alibaba / ByteDance / Tencent QA** | 🔴🟡🟢 risk annotation, coverage targets, two-deliverable structure |

---

## Star History

![Star History Chart](https://api.star-history.com/svg?repos=ll0v0ll/test-case-designer&type=Date)

