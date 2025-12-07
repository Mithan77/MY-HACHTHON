---
id: 0002
title: update-project-constitution-for-robotics-book
stage: constitution
date: 2025-12-07
surface: cli
model: gemini-pro
feature: 
branch: 
user: 
command: /sp.constitution
labels: []
links:
  spec: 
  ticket: 
  adr: 
  pr: 
files:
  - .specify/memory/constitution.md
tests:
  -
---

## Prompt

/sp.constitution

Project:
AI/Spec-Driven Book + RAG Chatbot on Physical AI & Humanoid Robotics

Core principles:
- Technical accuracy based on verified robotics/AI sources (ROS 2, Gazebo, Unity, Isaac, OpenAI docs).
- Clear engineering explanations for CS/AI students.
- Integrated system design across ROS 2, simulation, perception, and VLA.
- Reproducible code and tutorials following Spec-Kit Plus structure.

Key standards:
- All claims must link to authoritative documentation or papers.
- 60%+ high-quality sources (official docs or academic).
- Code must be correct, runnable, and ROS 2 Humble/Isaac compatible.
- Book must build with Docusaurus and deploy to GitHub Pages.
- RAG chatbot must answer from book content and selected user text only.
- Tech stack: Spec-Kit Plus, Claude Code, FastAPI, Neon Postgres, Qdrant, OpenAI Agents.

Constraints:
- 40k–60k words.
- 4 modules (ROS 2, Digital Twin, Isaac AI Brain, VLA).
- Deliverables: Docusaurus book + embedded RAG chatbot.

Success criteria:
- Fully deployable book with zero build errors.
- All claims verified and technically correct.
- RAG chatbot retrieves accurate answers from vectorized book text.
- Capstone humanoid pipeline described end-to-end (voice → plan → navigate → perceive → manipulate).

## Response snapshot

I have updated the project constitution in `.specify/memory/constitution.md` to version 2.0.0, reflecting the new project focus on the "AI/Spec-Driven Book + RAG Chatbot on Physical AI & Humanoid Robotics". This was a major revision, replacing all previous content.

I also verified that the existing templates and command files are generic and do not require modification.

A new PHR record has been created.

## Outcome

- ✅ Impact: The project constitution was completely overhauled to align with the new project definition.
- 🧪 Tests: No tests were run.
- 📁 Files: 
  - Modified: `.specify/memory/constitution.md`
  - Created: `history/prompts/constitution/0002-update-project-constitution-for-robotics-book.constitution.prompt.md`
- 🔁 Next prompts: The user can now proceed with generating a spec for a feature using `/sp.specify`.
- 🧠 Reflection: The process of updating the constitution and checking dependent files was successful. The fallback mechanism for PHR creation worked as expected.

## Evaluation notes (flywheel)

- Failure modes observed: The PHR creation script was not found, requiring the use of the fallback manual creation method.
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): N/A
