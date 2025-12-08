<!--
Sync Impact Report:
Version change: N/A → 1.0.0
Modified principles: N/A (new constitution)
Added sections: All principles and sections (new constitution)
Removed sections: N/A
Templates requiring updates: ⚠ pending review of .specify/templates/plan-template.md, .specify/templates/spec-template.md, .specify/templates/tasks-template.md
Follow-up TODOs: None
-->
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