# Requirements Specification: AI-Powered CS Education Platform

## Table of Contents
1. [Revision History](#revision-history)
2. [Introduction](#introduction)
3. [Functional Requirements](#1-functional-requirements)
    - [1.1 User Requirements](#11-user-requirements)
    - [1.2 System Requirements](#12-system-requirements)
4. [Non-Functional Requirements](#2-non-functional-requirements)
    - [2.1 Performance & Availability](#21-performance--availability)
    - [2.2 Security & Integrity](#22-security--integrity)
    - [2.3 Usability & Accessibility](#23-usability--accessibility)
5. [Glossary](#glossary)

---

## Revision History
| Date | Description | Author |
| :--- | :--- | :--- |
| 2026-02-17 | Initial draft with Hierarchical Numbering & Code Evolution focus | Ahmet Eren Aslan |

---

## Introduction
This project aims to develop a web-based AI companion designed to educate students in computer science, specifically focusing on programming and data structures. The system acts as an automated mentor that evaluates code not just for correctness, but for quality and suitability, guiding students through a "Code Evolution" process to reach professional engineering standards.

---

## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 Workspace Interaction
* **1.1.1.1** The user shall be able to write, edit, and save code within a web-based integrated development environment (IDE).
* **1.1.1.2** The user shall be able to select their preferred programming language (e.g., Python, Java, C++) from a dropdown menu.
* **1.1.1.3** The user may toggle between different editor themes (e.g., Dark Mode) to suit their preference.

#### 1.1.2 Learning and Feedback
* **1.1.2.1** The user shall be able to request a "Socratic Hint" from the AI when they are unable to progress.
* **1.1.2.2** The user shall be able to view their "Evolution Path," comparing their initial working solution to the optimized version.
* **1.1.2.3** The user may access a dashboard to track their progress across different subjects (e.g., Arrays, Linked Lists, Graphs).

---

### 1.2 System Requirements

#### 1.2.1 Execution & Validation
* **1.2.1.1** The system shall compile and execute user-submitted code in an isolated sandbox environment.
* **1.2.1.2** The system shall validate the code against hidden test cases to determine functional correctness.
* **1.2.1.3** The system shall terminate any execution that exceeds a 2-second threshold to prevent infinite loops.

#### 1.2.2 AI Evaluator & Evolution Engine
* **1.2.2.1** The system shall utilize an LLM to analyze the algorithmic complexity ($O(n)$ notation) of correct submissions.
* **1.2.2.2** The system shall generate a "Refactor Challenge" if the user's code is functionally correct but computationally sub-optimal.
* **1.2.2.3** The system shall evaluate code quality metrics, such as variable naming and modularity, using pre-defined "Clean Code" criteria.
* **1.2.2.4** The system shall provide feedback in a Socratic manner, ensuring the student is guided toward the answer rather than being given the solution directly.

---

## 2. Non-Functional Requirements

### 2.1 Performance & Availability
* **2.1.1** The system shall deliver AI-generated feedback within 5 seconds of the user's request.
* **2.1.2** The system shall maintain 99.9% availability during the academic semester.

### 2.2 Security & Integrity
* **2.2.1** The system shall prevent user-submitted code from accessing the host server’s network or file system.
* **2.2.2** The system shall encrypt all user data and project history in accordance with GDPR/KVKK standards.

### 2.3 Usability & Accessibility
* **2.3.1** The interface shall be responsive and functional across all major web browsers (Chrome, Firefox, Safari).
* **2.3.2** The system may support high-contrast modes and screen-reader compatibility (WCAG 2.1 Level AA) for inclusive learning.

---

## Glossary
* **Code Evolution:** The multi-stage process of refining code from a brute-force working state to an optimized, clean, and professional state.
* **Socratic Feedback:** A pedagogical method where the AI asks probing questions to encourage independent problem-solving.
* **Sandbox:** A secure, virtualized environment used to run untrusted code without risking the integrity of the main system.