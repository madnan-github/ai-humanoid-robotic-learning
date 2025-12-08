---
id: 1
title: update-constitution-two-step-ai-textbook
stage: constitution
date: 2025-12-09
surface: agent
model: claude-opus-4-5-20251101
feature: none
branch: master
user: ruser
command: /sp.constitution
labels: [constitution, textbook, rag, ai, humanoid-robotics]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .specify/memory/constitution.md
tests:
  - null
---

## Prompt

```
Project: Two-Step AI-Native Textbook + RAG System for "Physical AI & Humanoid Robotics Learning"
Note: A Docusaurus project is ALREADY initialized with its default settings for reference.

------------------------------------------------------------
STEP 1 — BOOK CREATION (Write the Complete Textbook First)
------------------------------------------------------------
Principles:
• Accuracy, clarity, and structure based on the provided course outline
• Book written entirely using Spec-Kit Plus (sp.book → chapters → pages)
• Output must fit directly into the existing Docusaurus project

Book Requirements:
• Full coverage of 4 modules:
  – ROS 2 (nodes, topics, URDF, rclpy)
  – Digital Twin (Gazebo, Unity, sensors)
  – NVIDIA Isaac (Isaac Sim, Isaac ROS, VSLAM, Nav2)
  – VLA (Whisper, LLM planning, multimodal robotics)
• Include weekly plan (Weeks 1–13), assessments, and hardware specs
• Provide diagrams, examples, sample code (ROS2, Gazebo, Isaac, Whisper)
• Must be fully deployable to GitHub Pages once Step 1 is completed

Success Criteria (Step 1):
• A complete, organized Docusaurus textbook
• No dependency on Step 2 features
• Content aligns 100% with course outline and hardware requirements

------------------------------------------------------------
STEP 2 — RAG CHATBOT + ADVANCED FEATURES (After Step 1)
------------------------------------------------------------
RAG Requirements:
• Embedded chatbot using:
  – OpenAI Agents / ChatKit SDKs
  – FastAPI backend
  – Neon Serverless Postgres
  – Qdrant Cloud (vector store)
• Must answer using full book OR user-selected text

Advanced Features:
• Claude Code Subagents + Skills
• Signup/Signin with better-auth
• Personalized chapter button
• "Translate to Urdu" button

Success Criteria (Step 2):
• Fully functional RAG chatbot integrated in the Docusaurus site
• Optional personalization + translation features working seamlessly

------------------------------------------------------------
Global Standards:
• Two-phase workflow:
  1) Write the book → 2) Add RAG + features
• Keep steps fully separate
• All output must be reproducible and Spec-Kit Plus compliant
------------------------------------------------------------
```

You **MUST** consider the user input before proceeding (if not empty).

## Outline

You are updating the project constitution at `.specify/memory/constitution.md`. This file is a TEMPLATE containing placeholder tokens in square brackets (e.g. `[PROJECT_NAME]`, `[PRINCIPLE_1_NAME]`). Your job is to (a) collect/derive concrete values, (b) fill the template precisely, and (c) propagate any amendments across dependent artifacts.

Follow this execution flow:

1. Load the existing constitution template at `.specify/memory/constitution.md`.
   - Identify every placeholder token of the form `[ALL_CAPS_IDENTIFIER]`.
   **IMPORTANT**: The user might require less or more principles than the ones used in the template. If a number is specified, respect that - follow the general template. You will update the doc accordingly.

2. Collect/derive values for placeholders:
   - If user input (conversation) supplies a value, use it.
   - Otherwise infer from existing repo context (README, docs, prior constitution versions if embedded).
   - For governance dates: `RATIFICATION_DATE` is the original adoption date (if unknown ask or mark TODO), `LAST_AMENDED_DATE` is today if changes are made, otherwise keep previous.
   - `CONSTITUTION_VERSION` must increment according to semantic versioning rules:
     - MAJOR: Backward incompatible governance/principle removals or redefinitions.
     - MINOR: New principle/section added or materially expanded guidance.
     - PATCH: Clarifications, wording, typo fixes, non-semantic refinements.
   - If version bump type ambiguous, propose reasoning before finalizing.

3. Draft the updated constitution content:
   - Replace every placeholder with concrete text (no bracketed tokens left except intentionally retained template slots that the project has chosen not to define yet—explicitly justify any left).
   - Preserve heading hierarchy and comments can be removed once replaced unless they still add clarifying guidance.
   - Ensure each Principle section: succinct name line, paragraph (or bullet list) capturing non‑negotiable rules, explicit rationale if not obvious.
   - Ensure Governance section lists amendment procedure, versioning policy, and compliance review expectations.

4. Consistency propagation checklist (convert prior checklist into active validations):
   - Read `.specify/templates/plan-template.md` and ensure any "Constitution Check" or rules align with updated principles.
   - Read `.specify/templates/spec-template.md` for scope/requirements alignment—update if constitution adds/removes mandatory sections or constraints.
   - Read `.specify/templates/tasks-template.md` and ensure task categorization reflects new or removed principle-driven task types (e.g., observability, versioning, testing discipline).
   - Read each command file in `.specify/templates/commands/*.md` (including this one) to verify no outdated references (agent-specific names like CLAUDE only) remain when generic guidance is required.
   - Read any runtime guidance docs (e.g., `README.md`, `docs/quickstart.md`, or agent-specific guidance files if present). Update references to principles changed.

5. Produce a Sync Impact Report (prepend as an HTML comment at top of the constitution file after update):
   - Version change: old → new
   - List of modified principles (old title → new title if renamed)
   - Added sections
   - Removed sections
   - Templates requiring updates (✅ updated / ⚠ pending) with file paths
   - Follow-up TODOs if any placeholders intentionally deferred.

6. Validation before final output:
   - No remaining unexplained bracket tokens.
   - Version line matches report.
   - Dates ISO format YYYY-MM-DD.
   - Principles are declarative, testable, and free of vague language ("should" → replace with MUST/SHOULD rationale where appropriate).

7. Write the completed constitution back to `.specify/memory/constitution.md` (overwrite).

8. Output a final summary to the user with:
   - New version and bump rationale.
   - Any files flagged for manual follow-up.
   - Suggested commit message (e.g., `docs: amend constitution to vX.Y.Z (principle additions + governance update)`).

Formatting & Style Requirements:

- Use Markdown headings exactly as in the template (do not demote/promote levels).
- Wrap long rationale lines to keep readability (<100 chars ideally) but do not hard enforce with awkward breaks.
- Keep a single blank line between sections.
- Avoid trailing whitespace.

If the user supplies partial updates (e.g., only one principle revision), still perform validation and version decision steps.

If critical info missing (e.g., ratification date truly unknown), insert `TODO(<FIELD_NAME>): explanation` and include in the Sync Impact Report under deferred items.

Do not create a new template; always operate on the existing `.specify/memory/constitution.md` file.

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

# Two-Step AI-Native Textbook + RAG System for Physical AI & Humanoid Robotics Learning Constitution

## Core Principles

### Content-First Approach
All textbook content must be accurate, clear, and structured according to the course outline; Each module (ROS 2, Digital Twin, NVIDIA Isaac, VLA) must be complete with diagrams, examples, and sample code before moving to RAG implementation

### Spec-Driven Development
All development follows Spec-Kit Plus methodology with book creation (sp.book → chapters → pages) as the primary workflow; Content must fit directly into the existing Docusaurus project structure

### Two-Phase Implementation (NON-NEGOTIABLE)
Phase 1: Complete textbook creation with all 4 modules before any RAG features; Phase 2: Only after Step 1 completion, implement RAG chatbot and advanced features; Phases must remain completely separate

### Quality and Accuracy
All technical content must be factually accurate with proper code examples for ROS2, Gazebo, Isaac, and Whisper; Weekly plans, assessments, and hardware specifications must align with course requirements

### Reproducible and Deployable
All outputs must be reproducible and Spec-Kit Plus compliant; Content must be fully deployable to GitHub Pages once Step 1 is completed

### Technology Integration
Integration of OpenAI Agents/ChatKit SDKs, FastAPI backend, Neon Serverless Postgres, and Qdrant Cloud for RAG functionality in Phase 2; Claude Code Subagents and Skills must be incorporated where appropriate

## Technical Requirements
Support for ROS 2 (nodes, topics, URDF, rclpy), Digital Twin (Gazebo, Unity, sensors), NVIDIA Isaac (Isaac Sim, Isaac ROS, VSLAM, Nav2), and VLA (Whisper, LLM planning, multimodal robotics); Hardware specifications must be clearly documented; Weekly plan covering Weeks 1-13 with assessments

## Development Workflow
Two-phase workflow: 1) Write the complete book using Spec-Kit Plus tools, 2) Add RAG + features; All output must be reproducible and Spec-Kit Plus compliant; Content aligns 100% with course outline and hardware requirements

## Governance
Constitution supersedes all other practices; All development must follow the two-phase approach strictly; Amendments require documentation and approval; All PRs/reviews must verify compliance with Spec-Kit Plus methodology

**Version**: 1.0.0 | **Ratified**: 2025-12-09 | **Last Amended**: 2025-12-09

## Outcome

- ✅ Impact: Created project constitution for AI-Native Textbook + RAG System project
- 🧪 Tests: null
- 📁 Files: Updated .specify/memory/constitution.md
- 🔁 Next prompts: Continue with project implementation following the two-phase approach
- 🧠 Reflection: Constitution now properly defines the core principles and workflow for the Physical AI & Humanoid Robotics Learning project

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Begin with Step 1 - Book Creation using Spec-Kit Plus tools