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
    participant Student as 👤 Student<br/>(Frontend)
    participant FastAPI as 🚀 FastAPI<br/>Backend
    participant Auth as 🔐 Auth<br/>Service
    participant Endpoint as 📝 Submissions<br/>Endpoint
    participant CodeExec as ⚙️ Code<br/>Executor
    participant AIService as 🤖 AI<br/>Service
    participant LLM as 🔷 LLM<br/>Provider
    participant Database as 🗄️ Database

    Student->>FastAPI: 1. POST /submissions<br/>(code + token)
    FastAPI->>Auth: 2. Validate JWT Token
    Auth-->>FastAPI: ✅ Token Valid
    
    FastAPI->>Endpoint: 3. Process Submission
    Endpoint->>Database: 4. Save Submission<br/>(pending)
    Database-->>Endpoint: ✅ Saved
    
    Endpoint->>CodeExec: 5. Execute Code<br/>(test cases)
    CodeExec-->>Endpoint: 6. Execution Results
    
    Endpoint->>AIService: 7. Generate Feedback<br/>(code + results)
    AIService->>LLM: 8. Query LLM<br/>(code analysis prompt)
    LLM-->>AIService: 9. AI Feedback
    AIService-->>Endpoint: 10. Formatted Feedback
    
    Endpoint->>Database: 11. Update Submission<br/>(results + feedback)
    Database-->>Endpoint: ✅ Updated
    
    Endpoint-->>FastAPI: 12. Response Ready
    FastAPI-->>Student: 13. JSON Response<br/>(feedback + score)
    
    Student->>Student: 14. Display Feedback<br/>& AI Tips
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