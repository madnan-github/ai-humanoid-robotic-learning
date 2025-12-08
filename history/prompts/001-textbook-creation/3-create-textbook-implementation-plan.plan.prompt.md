---
id: 3
title: create-textbook-implementation-plan
stage: plan
date: 2025-12-09
surface: agent
model: claude-opus-4-5-20251101
feature: 001-textbook-creation
branch: 001-textbook-creation
user: ruser
command: /sp.plan
labels: [textbook, plan, ai, robotics, education, docusaurus]
links:
  spec: specs/001-textbook-creation/spec.md
  ticket: null
  adr: null
  pr: null
files:
  - specs/001-textbook-creation/plan.md
  - specs/001-textbook-creation/research.md
  - specs/001-textbook-creation/data-model.md
  - specs/001-textbook-creation/quickstart.md
  - specs/001-textbook-creation/contracts/textbook-content-contract.md
tests:
  - null
---

## Prompt

```
Textbook Project — Step 1 (Book Creation)

Create:
- Chapter architecture for the full textbook (modules → weeks → chapters)
- Content development plan: concepts, diagrams, non-executable code snippets, exercises
- Research-concurrent workflow for robotics topics (research while writing each section)
- Quality validation rules focused on clarity, pedagogy, and accuracy

Decisions needing documentation:
- Chapter ordering per 13-week structure
- Depth level for each module (ROS2, Gazebo, Isaac, VLA)
- What concepts get diagrams vs. code snippets
- Boundaries of allowed code (illustrative only; no robot-running programs)
- Format of hardware guidance (descriptive only)

Testing strategy:
- Textbook compiles cleanly in Docusaurus
- Chapters follow intended weekly learning progression
- Snippets remain non-executable and purely explanatory
- Hardware guidance stays conceptual and safe
- No Step 2 (RAG/backend) elements appear in Step 1

Technical details:
- Organize by phases: Foundation → Modules → Weekly Chapters → Assessments
- Use learning-first structure: Concept → Example → Exercise → Summary
```

You **MUST** consider the user input before proceeding (if not empty).

## Outline

1. **Setup**: Run `.specify/scripts/bash/setup-plan.sh --json` from repo root and parse JSON for FEATURE_SPEC, IMPL_PLAN, SPECS_DIR, BRANCH. For single quotes in args like "I'm Groot", use escape syntax: e.g 'I'\''m Groot' (or double-quote if possible: "I'm Groot").

2. **Load context**: Read FEATURE_SPEC and `.specify/memory/constitution.md`. Load IMPL_PLAN template (already copied).

3. **Execute plan workflow**: Follow the structure in IMPL_PLAN template to:
   - Fill Technical Context (mark unknowns as "NEEDS CLARIFICATION")
   - Fill Constitution Check section from constitution
   - Evaluate gates (ERROR if violations unjustified)
   - Phase 0: Generate research.md (resolve all NEEDS CLARIFICATION)
   - Phase 1: Generate data-model.md, contracts/, quickstart.md
   - Phase 1: Update agent context by running the agent script
   - Re-evaluate Constitution Check post-design

4. **Stop and report**: Command ends after Phase 2 planning. Report branch, IMPL_PLAN path, and generated artifacts.

## Phases

### Phase 0: Outline & Research

1. **Extract unknowns from Technical Context** above:
   - For each NEEDS CLARIFICATION → research task
   - For each dependency → best practices task
   - For each integration → patterns task

2. **Generate and dispatch research agents**:

   ```text
   For each unknown in Technical Context:
     Task: "Research {unknown} for {feature context}"
   For each technology choice:
     Task: "Find best practices for {tech} in {domain}"
   ```

3. **Consolidate findings** in `research.md` using format:
   - Decision: [what was chosen]
   - Rationale: [why chosen]
   - Alternatives considered: [what else evaluated]

**Output**: research.md with all NEEDS CLARIFICATION resolved

### Phase 1: Design & Contracts

**Prerequisites:** `research.md` complete

1. **Extract entities from feature spec** → `data-model.md`:
   - Entity name, fields, relationships
   - Validation rules from requirements
   - State transitions if applicable

2. **Generate API contracts** from functional requirements:
   - For each user action → endpoint
   - Use standard REST/GraphQL patterns
   - Output OpenAPI/GraphQL schema to `/contracts/`

3. **Agent context update**:
   - Run `.specify/scripts/bash/update-agent-context.sh claude`
   - These scripts detect which AI agent is in use
   - Update the appropriate agent-specific context file
   - Add only new technology from current plan
   - Preserve manual additions between markers

**Output**: data-model.md, /contracts/*, quickstart.md, agent-specific file

## Key rules

- Use absolute paths
- ERROR on gate failures or unresolved clarifications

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

Successfully completed the implementation plan for the Physical AI & Humanoid Robotics Learning Textbook. The plan includes:

1. **Implementation Plan** (plan.md): Detailed structure for the textbook with 13-week organization, module-based content, and Docusaurus integration
2. **Research** (research.md): Resolved key decisions about chapter ordering, depth levels, content formats, and boundaries
3. **Data Model** (data-model.md): Defined entities for textbook chapters, modules, assessments, and hardware guidance
4. **Quickstart Guide** (quickstart.md): Educational guide for using the textbook
5. **Contracts** (contracts/textbook-content-contract.md): Specifications for textbook content structure and requirements
6. **Agent Context Update**: Updated CLAUDE.md with relevant technologies for this project

The plan validates all constitution requirements and follows the two-phase implementation approach. All content will be educational and conceptual with no executable code for robot control.

## Outcome

- ✅ Impact: Created comprehensive implementation plan for textbook creation
- 🧪 Tests: null
- 📁 Files: specs/001-textbook-creation/plan.md, research.md, data-model.md, quickstart.md, contracts/textbook-content-contract.md
- 🔁 Next prompts: Ready for /sp.tasks to generate implementation tasks
- 🧠 Reflection: Plan properly structures textbook content following learning progression

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Generate tasks for implementation