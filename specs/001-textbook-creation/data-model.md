# Data Model: Physical AI & Humanoid Robotics Learning Textbook

## Entity: Textbook Chapter
- **Fields**:
  - id: string (unique identifier for the chapter)
  - title: string (chapter title)
  - module: string (parent module: ROS2, Digital Twin, Isaac, VLA)
  - week: integer (week number 1-13)
  - learning_outcomes: array of strings (what students should understand)
  - content: string (Markdown content of the chapter)
  - diagrams: array of strings (references to diagram files)
  - code_snippets: array of objects (conceptual code examples with explanations)
  - practice_tasks: array of strings (exercises for students)
  - prerequisites: array of strings (required prior knowledge)
  - estimated_time: string (time needed to complete)

- **Validation Rules**:
  - id must be unique across all chapters
  - week must be between 1-13
  - module must be one of: "ROS2", "Digital Twin", "Isaac", "VLA"
  - learning_outcomes must have at least 1 item
  - estimated_time must follow format: "X hours Y minutes"

## Entity: Learning Module
- **Fields**:
  - id: string (unique identifier for the module)
  - name: string (module name: ROS2, Digital Twin, Isaac, VLA)
  - description: string (overview of the module content)
  - chapters: array of strings (references to chapter IDs in this module)
  - duration: string (total time to complete the module)
  - assessment_id: string (reference to the assessment for this module)

- **Validation Rules**:
  - id must be unique across all modules
  - name must be one of: "ROS2", "Digital Twin", "Isaac", "VLA"
  - chapters must contain valid chapter IDs
  - assessment_id must reference an existing assessment

## Entity: Assessment Exercise
- **Fields**:
  - id: string (unique identifier for the assessment)
  - title: string (title of the assessment)
  - module: string (module this assessment covers, or "capstone" for capstone)
  - description: string (what the assessment covers)
  - tasks: array of strings (specific tasks students must complete)
  - learning_objectives: array of strings (what skills are tested)
  - difficulty_level: string (beginner, intermediate, advanced)
  - suggested_solution: string (conceptual solution approach)

- **Validation Rules**:
  - id must be unique across all assessments
  - module must be one of: "ROS2", "Digital Twin", "Isaac", "VLA", "capstone"
  - difficulty_level must be one of: "beginner", "intermediate", "advanced"

## Entity: Hardware Guidance
- **Fields**:
  - id: string (unique identifier for the hardware guidance)
  - category: string (workstation, robot_platform, sensors, etc.)
  - name: string (name of the hardware component)
  - description: string (what the hardware does and why it's needed)
  - specifications: object (key-value pairs of technical specifications)
  - use_case: string (how this hardware fits in robotics learning)
  - alternatives: array of strings (other options with comparative notes)

- **Validation Rules**:
  - id must be unique across all hardware guidance entries
  - category must be descriptive (not instructional)

## Entity: Code Snippet (Conceptual)
- **Fields**:
  - id: string (unique identifier for the snippet)
  - module: string (module this snippet belongs to)
  - purpose: string (what concept this snippet illustrates)
  - code: string (the illustrative code)
  - explanation: string (what the code demonstrates conceptually)
  - related_concepts: array of strings (other concepts this connects to)

- **Validation Rules**:
  - code must not contain executable instructions
  - explanation must clearly state this is conceptual only
  - related_concepts must reference valid concepts

## Entity: Diagram Reference
- **Fields**:
  - id: string (unique identifier for the diagram)
  - title: string (title of the diagram)
  - module: string (module this diagram belongs to)
  - file_path: string (path to the diagram file)
  - description: string (what the diagram illustrates)
  - usage_context: string (where and why this diagram is used)

- **Validation Rules**:
  - file_path must reference an existing diagram file
  - usage_context must align with the educational content