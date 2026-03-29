## 🎓 Student Use Cases

UC1: View Problem Feed
```mermaid
sequenceDiagram
    autonumber
    actor Student
    participant FE as Frontend
    participant BE as Backend
    participant DB as Database

    Student->>FE: Open Problem Feed
    FE->>BE: GET /api/problems (category/difficulty)
    BE->>DB: Query problems + user_completion_status
    DB-->>BE: Results
    BE-->>FE: JSON (Problem metadata & status)
    FE->>Student: Display categorized problem list
```

UC2: Submit Code for Evolution
```mermaid
sequenceDiagram
    autonumber
    actor Student
    participant FE as Frontend 
    participant BE as Backend 
    participant DB as Database 
    participant SB as Sandbox
    participant AI as LLM

    Student->>FE: Click "Run Evolution"
    FE->>BE: POST /api/evolve (code, problem_id)
    BE->>SB: Execute Code (Isolation)
    SB-->>BE: Test Results (Pass/Fail, Runtime)
    
    alt Code is Functionally Correct
        BE->>AI: Analyze Complexity (Code + Results)
        AI-->>BE: Big-O Analysis & Optimization Target
        BE->>DB: Save Submission (Stage: Optimized)
        BE-->>FE: Return Success + Optimization Goals
    else Code Fails Tests
        BE->>DB: Save Submission (Stage: Functional)
        BE-->>FE: Return Error & Test Failures
    end
    
    FE->>Student: Update UI (Evolution Stepper)
```

UC3: Request Socratic Hint
```mermaid
sequenceDiagram
    autonumber
    actor Student
    participant FE as Frontend
    participant BE as Backend 
    participant AI as LLM

    Student->>FE: Click "Request Hint"
    FE->>BE: POST /api/hint (code, logs, context)
    BE->>AI: Stream Prompt (System: Socratic Mentor)
    
    loop Streaming Response
        AI-->>BE: Token Chunk
        BE-->>FE: SSE / WebSocket Chunk
        FE->>Student: Display word-by-word hint
    end
```

UC4: View Skill Tree & Progress
```mermaid
sequenceDiagram
    autonumber
    actor Student
    participant FE as Frontend
    participant BE as Backend
    participant DB as Database

    Student->>FE: View Skill Tree
    FE->>BE: GET /api/user/progress
    BE->>DB: Fetch completed stages (Functional, Optimized, Clean)
    DB-->>BE: Progress records
    BE-->>FE: JSON (Aggregated skill metrics)
    FE->>Student: Render Skill Tree & Radar Chart
```
## 👨‍🏫 Instructor Use Cases
UC5: Manage Question Bank
```mermaid
sequenceDiagram
    autonumber
    actor Instructor
    participant FE as Frontend
    participant BE as Backend
    participant DB as Database
    participant AI as AI Provider

    Instructor->>FE: Input problem title & description
    FE->>BE: POST /api/admin/questions/generate-tests
    BE->>AI: Generate edge-case test suite
    AI-->>BE: JSON (Inputs/Outputs)
    BE-->>FE: Preview Test Cases
    Instructor->>FE: Confirm and Save
    FE->>BE: POST /api/admin/questions/confirm
    BE->>DB: Commit to Question Bank
    BE-->>FE: Success Notification
```

UC6: Manage Classes & Students
```mermaid
sequenceDiagram
    autonumber
    actor Instructor
    participant FE as Frontend
    participant BE as Backend
    participant DB as Database

    Instructor->>FE: Select Class -> "Add Student"
    FE->>BE: POST /api/admin/classes/enroll (student_id)
    BE->>DB: Create Student-Class relationship
    DB-->>BE: Success
    BE-->>FE: Update Roster View
    FE->>Instructor: Display updated student list
```

UC7: View Class Analytics
```mermaid
sequenceDiagram
    autonumber
    actor Instructor
    participant FE as Frontend
    participant BE as Backend
    participant DB as Database

    Instructor->>FE: Open Class Insights
    FE->>BE: GET /api/admin/analytics/{class_id}
    BE->>DB: Query aggregated failure types & evolution stages
    DB-->>BE: Raw data
    BE-->>FE: JSON (Top blockers & skill distribution)
    FE->>Instructor: Render Class Health Dashboard
```