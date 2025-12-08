# Textbook Content Contract

## Purpose
This contract defines the structure and requirements for textbook content files in the Physical AI & Humanoid Robotics Learning project.

## Content Structure Requirements

### Chapter Document Structure
Each chapter markdown file must include:

```yaml
---
title: "Chapter Title"
module: "Module Name"  # One of: "ROS2", "Digital Twin", "Isaac", "VLA"
week: 0  # Week number 1-13
learning_outcomes:
  - "Outcome 1"
  - "Outcome 2"
prerequisites:
  - "Prerequisite 1"
estimated_duration: "X hours Y minutes"
---
```

### Content Sections
Each chapter must contain:
1. Introduction to the topic
2. Core concepts explanation
3. Conceptual code snippets (with clear non-executable disclaimer)
4. Diagrams or visual aids
5. Practice tasks
6. Summary of key points

### Code Snippet Requirements
- Must be labeled as "Conceptual Example" or "Illustrative Code"
- Must not contain executable instructions
- Should demonstrate concepts without implementation details
- Must include explanation of what the code illustrates

### Diagram References
- All diagrams must be referenced appropriately
- Diagrams should enhance understanding of concepts
- Each diagram should have an accompanying explanation

## Validation Rules
- All learning outcomes must be specific and measurable
- Content must align with the target audience (students, early-career learners)
- No executable robotics applications or robot control code allowed
- All content must be educational and conceptual
- Must follow Docusaurus markdown format requirements

## Assessment Structure
Each module assessment must include:
- Clear task descriptions
- Learning objectives alignment
- Difficulty level indication
- Suggested conceptual solution approach