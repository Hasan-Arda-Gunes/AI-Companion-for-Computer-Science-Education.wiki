

``` mermaid
classDiagram
    direction TB
    

    class User {
        +id: Integer PK
        +email: String UK
        +username: String UK
        +hashed_password: String
        +full_name: String
        +is_active: Boolean
        +is_superuser: Boolean
        +created_at: DateTime
        +updated_at: DateTime
    }

    class Problem {
        +id: Integer PK
        +title: String
        +description: Text
        +difficulty: DifficultyLevel FK
        +topic: String
        +constraints: JSON
        +examples: JSON
        +test_cases: JSON
        +starter_code: Text
        +solution_template: Text
        +evaluation_criteria: JSON
        +time_limit: Integer
        +memory_limit: Integer
        +hints: JSON
        +learning_objectives: JSON
        +related_concepts: JSON
        +created_by: Integer FK
        +created_at: DateTime
        +updated_at: DateTime
        +is_active: Boolean
    }

    class Submission {
        +id: Integer PK
        +user_id: Integer FK
        +problem_id: Integer FK
        +session_id: Integer FK
        +code: Text
        +language: String
        +status: SubmissionStatus
        +score: Float
        +test_results: JSON
        +execution_time: Float
        +memory_used: Float
        +ai_feedback: JSON
        +correctness_analysis: Text
        +quality_analysis: Text
        +suggestions: JSON
        +identified_issues: JSON
        +submitted_at: DateTime
        +evaluated_at: DateTime
    }

    class LearningSession {
        +id: Integer PK
        +user_id: Integer FK
        +problem_id: Integer FK
        +started_at: DateTime
        +completed_at: DateTime
        +is_completed: Boolean
        +hints_used: JSON
        +ai_interactions: JSON
        +attempts_count: Integer
        +time_spent: Integer
        +final_score: Float
    }

    class UserProgress {
        +id: Integer PK
        +user_id: Integer FK
        +problem_id: Integer FK
        +is_completed: Boolean
        +best_score: Float
        +attempts: Integer
        +first_attempt_at: DateTime
        +completed_at: DateTime
        +total_time_spent: Integer
        +hints_used_count: Integer
    }

    class AIInteraction {
        +id: Integer PK
        +user_id: Integer FK
        +session_id: Integer FK
        +interaction_type: String
        +user_message: Text
        +ai_response: Text
        +context: JSON
        +created_at: DateTime
        +tokens_used: Integer
        +response_time: Float
    }

    User "1" --> "*" Submission : submits
    User "1" --> "*" LearningSession : initiates
    User "1" --> "*" UserProgress : tracks
    User "1" --> "*" AIInteraction : generates
    
    Problem "1" --> "*" Submission : receives
    Problem "1" --> "*" LearningSession : teaches
    Problem "1" --> "*" UserProgress : monitored_by
    
    LearningSession "1" --> "*" Submission : contains
    LearningSession "1" --> "*" AIInteraction : logs