<!--
Sync Impact Report:
Version change: 1.1.0 → 2.0.0 (MAJOR: Complete replacement of constitution for a new project: "AI/Spec-Driven Book + RAG Chatbot on Physical AI & Humanoid Robotics")
Modified principles: All principles replaced.
Added sections: None.
Removed sections: All old sections effectively removed and replaced.
Templates requiring updates:
  - .specify/templates/plan-template.md (⚠ pending)
  - .specify/templates/spec-template.md (⚠ pending)
  - .specify/templates/tasks-template.md (⚠ pending)
  - All command files in .specify/templates/commands/*.md likely need review. (⚠ pending)
  - README.md may need updates. (⚠ pending)
Follow-up TODOs: None.
-->
# Project Constitution: AI/Spec-Driven Book + RAG Chatbot on Physical AI & Humanoid Robotics

## 1. Core Principles

### 1.1. Technical Accuracy
- **Rule:** All content MUST be based on verified robotics/AI sources, including ROS 2, Gazebo, Unity, Isaac, and OpenAI documentation.
- **Rationale:** To ensure the material is credible and provides a solid educational foundation for CS/AI students.

### 1.2. Engineering Clarity
- **Rule:** Explanations MUST be clear, and targeted towards CS/AI students. Complex topics should be broken down into understandable components.
- **Rationale:** To make advanced engineering concepts accessible and facilitate learning.

### 1.3. Integrated System Design
- **Rule:** The project MUST demonstrate an integrated system design across ROS 2, simulation, perception, and Vision-Language-Action (VLA) models.
- **Rationale:** To provide a holistic view of modern robotics systems, showing how different components interact.

### 1.4. Reproducibility
- **Rule:** All code and tutorials MUST be reproducible and follow the Spec-Kit Plus structure.
- **Rationale:** To allow users to follow along, run the examples, and verify the results for themselves.

## 2. Key Standards

### 2.1. Source Authority
- **Rule:** All claims MUST link to authoritative documentation or academic papers. A minimum of 60% of sources must be high-quality (official docs or academic publications).
- **Rationale:** To maintain high standards of academic and technical rigor.

### 2.2. Code Correctness & Compatibility
- **Rule:** Code must be correct, runnable, and compatible with ROS 2 Humble and/or Isaac Sim.
- **Rationale:** To ensure the practical exercises are functional and relevant to current industry standards.

### 2.3. Deployment
- **Rule:** The book MUST be built with Docusaurus and be deployable to GitHub Pages.
- **Rationale:** To ensure the final output is a polished, accessible, and web-based book.

### 2.4. RAG Chatbot Functionality
- **Rule:** The RAG chatbot MUST answer questions based only on the book's content and selected user text.
- **Rationale:** To create a focused and accurate-to-the-text conversational agent for the book.

### 2.5. Technology Stack
- **Rule:** The project will use Spec-Kit Plus, Claude Code, FastAPI, Neon Postgres, Qdrant, and OpenAI Agents.
- **Rationale:** To standardize the tools and technologies used for development.

## 3. Constraints

### 3.1. Word Count
- **Constraint:** The final book should be between 40,000 and 60,000 words.
- **Rationale:** To ensure substantial depth while remaining a focused and manageable read.

### 3.2. Modular Structure
- **Constraint:** The content MUST be organized into 4 distinct modules: ROS 2, Digital Twin, Isaac AI Brain, and VLA.
- **Rationale:** To provide a clear and logical structure for readers to follow.

### 3.3. Deliverables
- **Constraint:** The final deliverables are a Docusaurus book and an embedded RAG chatbot.
- **Rationale:** To define the final products of the project.

## 4. Success Criteria

### 4.1. Deployment and Verification
- **Criterion:** The Docusaurus book is fully deployable with zero build errors. All technical claims are verified and correct.
- **Rationale:** This is the primary measure of the book's completion and quality.

### 4.2. RAG Chatbot Accuracy
- **Criterion:** The RAG chatbot accurately retrieves answers from the vectorized book text.
- **Rationale:** This measures the success of the AI-powered search and summarization feature.

### 4.3. End-to-End Capstone
- **Criterion:** The book must describe a capstone end-to-end humanoid pipeline (voice → plan → navigate → perceive → manipulate).
- **Rationale:** To demonstrate the integration of all concepts in a final, compelling example.

## 5. Governance

### Ratification Date
2025-12-07

### Last Amended Date
2025-12-07

### Constitution Version
2.0.0

### Amendment Procedure
Amendments to this constitution MUST follow a formal review process. Proposals must articulate the change, its rationale, and its impact.

### Versioning Policy
This constitution adheres to semantic versioning (MAJOR.MINOR.PATCH):
- **MAJOR:** Backward-incompatible governance/principle removals or redefinitions.
- **MINOR:** New principle/section added or materially expanded guidance.
- **PATCH:** Clarifications, wording, typo fixes, non-semantic refinements.

### Compliance Review
Project adherence to this constitution will be reviewed at key milestones.