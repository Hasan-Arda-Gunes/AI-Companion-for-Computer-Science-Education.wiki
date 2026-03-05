## Meeting 1
**Date:** 05/02/2026

### 🗣️ Discussions
* **Literature Research:** Discussed the need to prepare a comparative report on existing apps and sites with similar functions.
* **UI/UX Ideas:** Agreed to compile a report of UI ideas and screenshots from similar apps, and to create a basic (non-final) Figma design.
* **Requirements Specification:** Noted that the project is in the idea-gathering phase. Focus will be on enumerating functional requirements and feature ideas. Non-functional requirements will be prepared but remain open for advisor discussion.
* **Demo Preparation (Evaluation & Execution):** Discussed implementing code execution and using an API for code evaluation to analyze test cases, identify errors, suggest corrections, and provide general topic hints.
* **Demo Preparation (Question Generation):** Evaluated generating questions using an LLM (categorized by difficulty and subject) versus using hard-coded questions as a fallback if LLM generation fails.



### ✅ Action Items

| Status | Task Description | Related Issue |
| :---: | :--- | :--- |
| [+] | Prepare literature research report on similar apps/sites. | [1](https://github.com/Hasan-Arda-Gunes/AI-Companion-for-Computer-Science-Education/issues/1) |
| [+] | Compile UI/UX report (ideas, screenshots) and create a basic Figma design. | [2](https://github.com/Hasan-Arda-Gunes/AI-Companion-for-Computer-Science-Education/issues/2) |
| [+] | Draft enumerated functional requirements and feature ideas. | [3](https://github.com/Hasan-Arda-Gunes/AI-Companion-for-Computer-Science-Education/issues/3) |
| [+] | Integrate an API for code evaluation | [4](https://github.com/Hasan-Arda-Gunes/AI-Companion-for-Computer-Science-Education/issues/4) |
| [+] | Implement LLM question generation or prepare hard-coded fallback questions. | [4](https://github.com/Hasan-Arda-Gunes/AI-Companion-for-Computer-Science-Education/issues/4)|
| [+] | Research web code editor implementations (e.g., LeetCode). | [4](https://github.com/Hasan-Arda-Gunes/AI-Companion-for-Computer-Science-Education/issues/4) |

---
## Meeting 2
**Date:** 19/02/2026

### 🗣️ Discussions
* **Question Bank Strategy:** Discussed the source of problems. Agreed that a hybrid approach is necessary: the system must support both AI-generated questions and manual uploads by teachers.
* **Teacher Interface:** Identified the need for a dedicated user interface for instructors to manage the question bank (e.g., adding new questions).
* **User Authentication & Persistence:** Discussed the requirement for user login/authentication. Confirmed that the system must store a history of completed questions so students can track their progress.
* **Feature Benchmarking:** Noted that **AlgoCademy** contains features similar to the project's goals. Agreed to analyze and incorporate the successful design elements from their platform.


### ✅ Action Items

| Status | Task Description | Related Issue |
| :---: | :--- | :--- |
| [+] | Design system architecture for hybrid question bank (AI + Manual). | [5](https://github.com/Hasan-Arda-Gunes/AI-Companion-for-Computer-Science-Education/issues/5)|
| [+] | Draft UI wireframes for the Teacher/Admin portal. | [6](https://github.com/Hasan-Arda-Gunes/AI-Companion-for-Computer-Science-Education/issues/6)|
| [+] | Implement user authentication and database schema for student progress. | [7](https://github.com/Hasan-Arda-Gunes/AI-Companion-for-Computer-Science-Education/issues/7) |
| [+] | Analyze AlgoCademy features and document specific elements to adopt. | [8](https://github.com/Hasan-Arda-Gunes/AI-Companion-for-Computer-Science-Education/issues/8) |

---
## Meeting 3
**Date:** 05/03/2026  


### 🗣️ Discussions
#### **Instructor & Class Management (Proposed Concepts)**
The following features were discussed as potential additions to the instructor's workflow to reduce administrative overhead:

* **Automated Test Case Generation:** Exploring the feasibility of the system automatically generating edge-case test suites for teacher-uploaded questions.
* **Instructor Feedback Loop:** Investigating if the system can provide direct feedback to the instructor regarding the quality or difficulty of their uploaded questions.
* **Advanced Class Overview:** A proposed dashboard to manage multiple classes, allowing instructors to monitor aggregated performance metrics.
* **Hierarchical Class Structure:** Discussion on a system where instructors can manually add students to specific classes, and students may belong to multiple classes simultaneously.



#### **Intelligent Student Feedback & Navigation (Research Topics)**
We brainstormed how to make the AI's role more "fine-grained" to improve long-term learning outcomes:

* **Talent & Topic Mapping:** Exploring whether the LLM can analyze a student's submission history to identify general patterns in mistakes.
* **Skill Deficiency Feedback:** A proposal for the AI to provide feedback on specific "missing talents" or conceptual topics (e.g., recursion, memory management) rather than just code-level hints.
* **Adaptive "Next Question" Logic:** Ongoing discussion on how the platform should decide the next problem for a student:
    * **Predetermined Collections:** Fixed curricula designed by instructors.
    * **Dynamic AI Generation:** Problems generated on-the-fly based on student performance.
    * **Instructor-Defined Sets:** Allowing instructors to curate specific collections for their students.


#### **System Configuration & Architecture (Discussion)**
* **Selectable LLM Permissions:** A key question was raised regarding who holds the permission to change the underlying LLM model (e.g., Qwen 2.5 vs. others) within the system settings.
* **Figma Workflow:** The current UI/UX design, created using the "Make" plugin for Figma, was presented. Further research is needed to determine the best method for exporting these components into the project’s design system.


## ✅ Updated Action Items

| Status | Task Description | Related Issue |
| :---: | :--- | :--- |
| [ ] | Research Figma export methods for "Make" generated designs. | - |
| [ ] | Draft a logic flow for "Fine-Grained" talent/topic mapping. | - |
| [ ] | Design a database schema supporting multiple classes and student-class relations. | - |
| [ ] | Evaluate the feasibility of AI-generated test cases for instructors. | - |