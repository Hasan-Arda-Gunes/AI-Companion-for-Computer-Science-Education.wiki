``` mermaid
graph LR
    subgraph AI_Mentor_System [AI Mentor]
        UC1([View Problem Feed])
        UC2([Submit Code for Evolution])
        UC3([Request Socratic Hint])
        UC4([View Skill Tree & Progress])
        UC5([Manage Question Bank])
        UC6([Manage Classes & Students])
        UC7([View Class Analytics])
    end

    Student((Student))
    Instructor((Instructor))

    %% Student Actions
    Student --- UC1
    Student --- UC2
    Student --- UC3
    Student --- UC4

    %% Instructor Actions
    Instructor --- UC5
    Instructor --- UC6
    Instructor --- UC7