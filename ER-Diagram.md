```mermaid
erDiagram
    USER ||--o{ SUBMISSION : submits
    USER ||--o{ LEARNING_SESSION : initiates
    USER ||--o{ USER_PROGRESS : tracks
    USER ||--o{ AI_INTERACTION : generates
    
    PROBLEM ||--o{ SUBMISSION : receives
    PROBLEM ||--o{ LEARNING_SESSION : teaches
    PROBLEM ||--o{ USER_PROGRESS : monitored_by
    
    LEARNING_SESSION ||--o{ SUBMISSION : contains
    LEARNING_SESSION ||--o{ AI_INTERACTION : logs

    USER {
        int id PK
        string email UK
        string username UK
        string hashed_password
        string full_name
        boolean is_active
        boolean is_superuser
        timestamp created_at
        timestamp updated_at
    }

    PROBLEM {
        int id PK
        string title
        text description
        enum difficulty
        string topic
        json constraints
        json examples
        json test_cases
        text starter_code
        text solution_template
        json evaluation_criteria
        int time_limit
        int memory_limit
        json hints
        json learning_objectives
        json related_concepts
        int created_by FK
        timestamp created_at
        timestamp updated_at
        boolean is_active
    }

    SUBMISSION {
        int id PK
        int user_id FK
        int problem_id FK
        int session_id FK
        text code
        string language
        enum status
        float score
        json test_results
        float execution_time
        float memory_used
        json ai_feedback
        text correctness_analysis
        text quality_analysis
        json suggestions
        json identified_issues
        timestamp submitted_at
        timestamp evaluated_at
    }

    LEARNING_SESSION {
        int id PK
        int user_id FK
        int problem_id FK
        timestamp started_at
        timestamp completed_at
        boolean is_completed
        json hints_used
        json ai_interactions
        int attempts_count
        int time_spent
        float final_score
    }

    USER_PROGRESS {
        int id PK
        int user_id FK
        int problem_id FK
        boolean is_completed
        float best_score
        int attempts
        timestamp first_attempt_at
        timestamp completed_at
        int total_time_spent
        int hints_used_count
    }

    AI_INTERACTION {
        int id PK
        int user_id FK
        int session_id FK
        string interaction_type
        text user_message
        text ai_response
        json context
        timestamp created_at
        int tokens_used
        float response_time
    }