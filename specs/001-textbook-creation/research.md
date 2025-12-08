# Research: Physical AI & Humanoid Robotics Learning Textbook

## Chapter Ordering for 13-Week Structure

**Decision**: Organize chapters to follow a logical learning progression from foundational concepts to advanced applications.

**Rationale**: Students need to understand basic ROS 2 concepts before moving to simulation, then advanced frameworks, and finally multimodal AI systems.

**Week-by-Week Structure**:
- Week 1-3: ROS 2 fundamentals (nodes, topics, services, URDF, rclpy)
- Week 4-6: Digital Twin concepts (Gazebo physics, Unity visualization, sensor simulation)
- Week 7-9: NVIDIA Isaac (Isaac Sim, Isaac ROS, VSLAM, Nav2)
- Week 10-12: Vision-Language-Action systems (Whisper, LLM planning, multimodal robotics)
- Week 13: Capstone integration and review

**Alternatives considered**:
- Parallel approach: Teaching all modules simultaneously - rejected as it would overwhelm students
- Advanced-first approach: Starting with VLA concepts - rejected as it lacks necessary prerequisites

## Depth Level for Each Module

**Decision**: Provide conceptual understanding with practical examples appropriate for students and early-career learners.

**Rationale**: The target audience requires foundational knowledge before advanced applications. Each module should build on previous knowledge.

**Depth Guidelines**:
- ROS 2: High-level concepts with basic examples (nodes, topics, services, simple rclpy usage)
- Digital Twin: Simulation principles with practical Gazebo examples (physics, sensors, workflows)
- NVIDIA Isaac: Framework overview with perception/navigation concepts (VSLAM, Nav2)
- Vision-Language-Action: AI integration concepts with multimodal examples

**Alternatives considered**:
- Deep technical implementation - rejected as it violates the "no executable code" requirement
- Surface-level overview only - rejected as it doesn't provide sufficient learning value

## Diagrams vs. Code Snippets Decision

**Decision**: Use diagrams for conceptual understanding and non-executable code snippets for illustrative purposes only.

**Rationale**: Students learn better with visual representations of concepts, and simple code examples help illustrate principles without requiring execution.

**Guidelines**:
- Diagrams: Architecture, workflow, system interactions, process flows
- Code snippets: Conceptual examples only, marked as illustrative, not for execution
- All code will be educational pseudocode-style that demonstrates concepts

**Alternatives considered**:
- Detailed UML diagrams - rejected as potentially too complex for target audience
- More extensive code examples - rejected as it risks becoming executable code

## Boundaries of Allowed Code

**Decision**: Code snippets are purely illustrative and conceptual, with clear disclaimers about non-executability.

**Rationale**: The specification explicitly requires no robot-running code while still allowing educational examples.

**Boundaries**:
- Code snippets must be conceptual and educational only
- No imports, dependencies, or executable instructions
- Examples should demonstrate concepts, not implementations
- Clear labeling as "conceptual example" or "illustrative code"
- No complete functions or classes that could be run

**Alternatives considered**:
- Pseudocode only - rejected as real syntax helps understanding
- Complete but non-functional code - rejected as it could be modified to run

## Format of Hardware Guidance

**Decision**: Descriptive, educational content focusing on understanding requirements rather than setup instructions.

**Rationale**: The specification requires hardware guidance to be descriptive and educational only, not instructional for controlling robots.

**Format**:
- Descriptive explanations of hardware components and their purposes
- Comparative analysis of different hardware options
- Educational content about specifications and capabilities
- No step-by-step setup or connection instructions
- Focus on understanding rather than implementation

**Alternatives considered**:
- Step-by-step setup guides - rejected as it violates the specification
- Technical specifications only - rejected as it lacks educational context

## Docusaurus Integration Research

**Decision**: Use Docusaurus standard features for textbook organization and navigation.

**Rationale**: Docusaurus is already initialized and provides appropriate features for educational content.

**Features to use**:
- Sidebar navigation for module and weekly organization
- MDX for enhanced content features
- Versioning for content updates
- Search functionality for student reference
- Mobile-responsive design for accessibility

**Alternatives considered**:
- Custom documentation solution - rejected as Docusaurus is already available
- Static HTML generation - rejected as Docusaurus provides better features