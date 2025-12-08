---
id: 5
title: analyze-spec-plan-tasks
stage: explainer
date: 2025-12-09
surface: agent
model: claude-opus-4-5-20251101
feature: 001-textbook-creation
branch: 001-textbook-creation
user: ruser
command: /sp.analyze
labels: [analysis, textbook, consistency, ai, robotics]
links:
  spec: specs/001-textbook-creation/spec.md
  ticket: null
  adr: null
  pr: null
files:
  - specs/001-textbook-creation/spec.md
  - specs/001-textbook-creation/plan.md
  - specs/001-textbook-creation/tasks.md
tests:
  - null
---

## Prompt

```
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Goal

Identify inconsistencies, duplications, ambiguities, and underspecified items across the three core artifacts (`spec.md`, `plan.md`, `tasks.md`) before implementation. This command MUST run only after `/sp.tasks` has successfully produced a complete `tasks.md`.

## Operating Constraints

**STRICTLY READ-ONLY**: Do **not** modify any files. Output a structured analysis report. Offer an optional remediation plan (user must explicitly approve before any follow-up editing commands would be invoked manually).

**Constitution Authority**: The project constitution (`.specify/memory/constitution.md`) is **non-negotiable** within this analysis scope. Constitution conflicts are automatically CRITICAL and require adjustment of the spec, plan, or tasks—not dilution, reinterpretation, or silent ignoring of the principle. If a principle itself needs to change, that must occur in a separate, explicit constitution update outside `/sp.analyze`.

## Execution Steps

### 1. Initialize Analysis Context

Run `.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks` once from repo root and parse JSON for FEATURE_DIR and AVAILABLE_DOCS. Derive absolute paths:

- SPEC = FEATURE_DIR/spec.md
- PLAN = FEATURE_DIR/plan.md
- TASKS = FEATURE_DIR/tasks.md

Abort with an error message if any required file is missing (instruct the user to run missing prerequisite command).
For single quotes in args like "I'm Groot", use escape syntax: e.g 'I'\''m Groot' (or double-quote if possible: "I'm Groot").

### 2. Load Artifacts (Progressive Disclosure)

Load only the minimal necessary context from each artifact:

**From spec.md:**

- Overview/Context
- Functional Requirements
- Non-Functional Requirements
- User Stories
- Edge Cases (if present)

**From plan.md:**

- Architecture/stack choices
- Data Model references
- Phases
- Technical constraints

**From tasks.md:**

- Task IDs
- Descriptions
- Phase grouping
- Parallel markers [P]
- Referenced file paths

**From constitution:**

- Load `.specify/memory/constitution.md` for principle validation

### 3. Build Semantic Models

Create internal representations (do not include raw artifacts in output):

- **Requirements inventory**: Each functional + non-functional requirement with a stable key (derive slug based on imperative phrase; e.g., "User can upload file" → `user-can-upload-file`)
- **User story/action inventory**: Discrete user actions with acceptance criteria
- **Task coverage mapping**: Map each task to one or more requirements or stories (inference by keyword / explicit reference patterns like IDs or key phrases)
- **Constitution rule set**: Extract principle names and MUST/SHOULD normative statements

### 4. Detection Passes (Token-Efficient Analysis)

Focus on high-signal findings. Limit to 50 findings total; aggregate remainder in overflow summary.

#### A. Duplication Detection

- Identify near-duplicate requirements
- Mark lower-quality phrasing for consolidation

#### B. Ambiguity Detection

- Flag vague adjectives (fast, scalable, secure, intuitive, robust) lacking measurable criteria
- Flag unresolved placeholders (TODO, TKTK, ???, `<placeholder>`, etc.)

#### C. Underspecification

- Requirements with verbs but missing object or measurable outcome
- User stories missing acceptance criteria alignment
- Tasks referencing files or components not defined in spec/plan

#### D. Constitution Alignment

- Any requirement or plan element conflicting with a MUST principle
- Missing mandated sections or quality gates from constitution

#### E. Coverage Gaps

- Requirements with zero associated tasks
- Tasks with no mapped requirement/story
- Non-functional requirements not reflected in tasks (e.g., performance, security)

#### F. Inconsistency

- Terminology drift (same concept named differently across files)
- Data entities referenced in plan but absent in spec (or vice versa)
- Task ordering contradictions (e.g., integration tasks before foundational setup tasks without dependency note)
- Conflicting requirements (e.g., one requires Next.js while other specifies Vue)

### 5. Severity Assignment

Use this heuristic to prioritize findings:

- **CRITICAL**: Violates constitution MUST, missing core spec artifact, or requirement with zero coverage that blocks baseline functionality
- **HIGH**: Duplicate or conflicting requirement, ambiguous security/performance attribute, untestable acceptance criterion
- **MEDIUM**: Terminology drift, missing non-functional task coverage, underspecified edge case
- **LOW**: Style/wording improvements, minor redundancy not affecting execution order

### 6. Produce Compact Analysis Report

Output a Markdown report (no file writes) with the following structure:

## Specification Analysis Report

| ID | Category | Severity | Location(s) | Summary | Recommendation |
|----|----------|----------|-------------|---------|----------------|
| A1 | Duplication | HIGH | spec.md:L120-134 | Two similar requirements ... | Merge phrasing; keep clearer version |

(Add one row per finding; generate stable IDs prefixed by category initial.)

**Coverage Summary Table:**

| Requirement Key | Has Task? | Task IDs | Notes |
|-----------------|-----------|----------|-------|

**Constitution Alignment Issues:** (if any)

**Unmapped Tasks:** (if any)

**Metrics:**

- Total Requirements
- Total Tasks
- Coverage % (requirements with >=1 task)
- Ambiguity Count
- Duplication Count
- Critical Issues Count

### 7. Provide Next Actions

At end of report, output a concise Next Actions block:

- If CRITICAL issues exist: Recommend resolving before `/sp.implement`
- If only LOW/MEDIUM: User may proceed, but provide improvement suggestions
- Provide explicit command suggestions: e.g., "Run /sp.specify with refinement", "Run /sp.plan to adjust architecture", "Manually edit tasks.md to add coverage for 'performance-metrics'"

### 8. Offer Remediation

Ask the user: "Would you like me to suggest concrete remediation edits for the top N issues?" (Do NOT apply them automatically.)

## Operating Principles

### Context Efficiency

- **Minimal high-signal tokens**: Focus on actionable findings, not exhaustive documentation
- **Progressive disclosure**: Load artifacts incrementally; don't dump all content into analysis
- **Token-efficient output**: Limit findings table to 50 rows; summarize overflow
- **Deterministic results**: Rerunning without changes should produce consistent IDs and counts

### Analysis Guidelines

- **NEVER modify files** (this is read-only analysis)
- **NEVER hallucinate missing sections** (if absent, report them accurately)
- **Prioritize constitution violations** (these are always CRITICAL)
- **Use examples over exhaustive rules** (cite specific instances, not generic patterns)
- **Report zero issues gracefully** (emit success report with coverage statistics)

## Context

$ARGUMENTS

---

As the main request completes, you MUST create and complete a PHR (Prompt History Record) using agent‑native tools when possible.

1) Determine Stage
   - Stage: constitution | spec | plan | tasks | red | green | refactor | explainer | misc | general

2) Generate Title and Determine Routing:
   - Generate Title: 3–7 words (slug for filename)
   - Route is automatically determined by stage:
     - `constitution` → `history/prompts/constitution/`
     - Feature stages → `history/prompts/<feature-name>/` (spec, plan, tasks, red, green, refactor, explainer, misc)
     - `general` → `history/prompts/general/`

3) Create and Fill PHR (Shell first; fallback agent‑native)
   - Run: `.specify/scripts/bash/create-phr.sh --title "<title>" --stage <stage> [--feature <name>] --json`
   - Open the file and fill remaining placeholders (YAML + body), embedding full PROMPT_TEXT (verbatim) and concise RESPONSE_TEXT.
   - If the script fails:
     - Read `.specify/templates/phr-template.prompt.md` (or `templates/…`)
     - Allocate an ID; compute the output path based on stage from step 2; write the file
     - Fill placeholders and embed full PROMPT_TEXT and concise RESPONSE_TEXT

4) Validate + report
   - No unresolved placeholders; path under `history/prompts/` and matches stage; stage/title/date coherent; print ID + path + stage + title.
   - On failure: warn, don't block. Skip only for `/sp.phr`.

## Response snapshot

## Specification Analysis Report

| ID | Category | Severity | Location(s) | Summary | Recommendation |
|----|----------|----------|-------------|---------|----------------|
| D1 | Duplication | MEDIUM | spec.md:FR-003, plan.md:Summary | Both spec and plan mention conceptual code snippets requirement | Consolidate to avoid redundancy in requirements |
| C1 | Constitution Alignment | CRITICAL | tasks.md:T057, spec.md:FR-004 | Hardware guidance task creates content that might be instructional rather than descriptive only | Ensure hardware guidance strictly follows "descriptive and educational only" requirement |
| U1 | Underspecification | HIGH | tasks.md:T018, T029, T040, T050 | Tasks for adding code snippets lack specific content requirements | Add specific requirements for non-executable, conceptual code examples |
| I1 | Inconsistency | MEDIUM | plan.md:Structure Decision vs tasks.md:File paths | Plan shows "..." for weekly plans but tasks create all 13 weeks explicitly | Align plan structure with actual task implementation |
| A1 | Ambiguity | MEDIUM | plan.md:Performance Goals | "Fast page load times" lacks measurable criteria | Define specific performance metrics (e.g., <2s load time) |
| E1 | Coverage Gap | MEDIUM | spec.md:Edge Cases, tasks.md | Edge cases from spec not covered in tasks | Add tasks to address edge cases like students with no programming background |
| C2 | Constitution Alignment | HIGH | tasks.md:T018, T029, T040, T050 | Code snippet tasks need validation against non-executable requirement | Ensure all code snippets follow "non-executable" principle from constitution |

**Coverage Summary Table:**

| Requirement Key | Has Task? | Task IDs | Notes |
|-----------------|-----------|----------|-------|
| textbook-structured-13-weekly-chapters | Yes | T056 | Weekly plans created for weeks 1-13 |
| textbook-cover-four-core-modules | Yes | T012-T049 | All modules covered across user stories 1-4 |
| textbook-include-conceptual-explanations | Yes | T013-T049 | Covered in all content creation tasks |
| textbook-include-diagrams | Yes | T019, T030, T041, T051, T009 | Diagram creation tasks exist |
| textbook-include-non-executable-code | Yes | T018, T029, T040, T050 | Code snippet tasks exist |
| textbook-provide-hardware-guidance | Yes | T057 | Hardware guidance task exists |
| textbook-include-learning-assessments | Yes | T021, T032, T043, T055 | All assessments covered |
| textbook-formatted-docusaurus | Yes | T002, T008, T062 | Docusaurus setup tasks exist |
| textbook-suitable-students | Yes | All content tasks | Target audience considered in all content |
| textbook-not-include-executable-applications | Yes | T018, T029, T040, T050 | Non-executable requirement enforced |

**Constitution Alignment Issues:**
- CRITICAL: Task T057 (Create hardware guidance) must ensure content is "descriptive and educational only" as required by constitution, not instructional for controlling robots
- HIGH: Multiple tasks adding code snippets (T018, T029, T040, T050) must ensure snippets are non-executable as required by constitution

**Unmapped Tasks:**
- T001, T003: Setup tasks without direct functional requirements mapping (foundational)
- T060-T066: Polish tasks map to non-functional requirements

**Metrics:**
- Total Requirements: 10 functional requirements from spec
- Total Tasks: 66 tasks
- Coverage %: 100% (all requirements have >=1 task)
- Ambiguity Count: 1 (performance metrics)
- Duplication Count: 1 (conceptual code snippets mentioned in both spec and plan)
- Critical Issues Count: 1 (constitution alignment issue with hardware guidance)

## Next Actions

CRITICAL issues must be resolved before `/sp.implement`. The hardware guidance task (T057) must be validated to ensure it strictly follows the constitutional requirement that all hardware guidance must be "descriptive and educational only — NOT instructions for controlling or deploying robots."

Run `/sp.tasks` to adjust the hardware guidance task to ensure it aligns with constitutional requirements, or manually review task T057 to ensure it doesn't include any robot control instructions.

## Remediation

Would you like me to suggest concrete remediation edits for the top issues? I can provide specific recommendations for:
1. The hardware guidance constitutional alignment issue
2. The code snippet requirements clarification
3. The edge cases coverage gap

## Outcome

- ✅ Impact: Completed comprehensive analysis of spec, plan, and tasks
- 🧪 Tests: null
- 📁 Files: Analysis of specs/001-textbook-creation/spec.md, plan.md, tasks.md
- 🔁 Next prompts: Address critical constitution alignment issues before implementation
- 🧠 Reflection: Identified 1 critical issue requiring immediate attention

## Evaluation notes (flywheel)

- Failure modes observed: Constitution alignment issues with hardware guidance
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Review and adjust hardware guidance task