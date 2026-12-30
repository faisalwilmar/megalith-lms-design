# Essay Examination: User Flows and Data Model

| Item | Value |
|---|---|
| Version | 0.5 |
| Scope | Phase 1A |
| Source | PRD version 1.1 |
| Writing style | Based on ASD-STE100 |

Items with the mark **(A)** are design proposals that are not in the PRD.

## 1. Actors

| Actor | Main work in Phase 1A |
|---|---|
| Moderator | Manages users, subjects, teachers, and assignments of answers. |
| Administrator | Sets email and AI providers. |
| Maker | Creates questions, scoring guides, and quizzes. |
| Assessor | Scores answers and releases AI feedback. |
| Student | Takes the quiz and reads the result. |

## 2. User flows

### 2.1 Full flow

```mermaid
flowchart LR
  A["Set up users, subjects, AI provider"] --> B["Create questions and guides"]
  B --> C["Create, finalize, and publish quiz"]
  C --> D["Enroll students"]
  D --> E["Students take the quiz"]
  E --> F{"Assignment mode?"}
  F -- Automatic --> F1["System assigns answers"]
  F -- Manual --> F2["Moderator assigns answers"]
  F1 --> G["Assessors score"]
  F2 --> G
  G --> H["Maker releases results"]
  H --> I["Students read results"]
```

### 2.2 Create, finalize, and publish a quiz

```mermaid
flowchart TD
  A["Maker creates a draft, or clones a quiz"] --> B["Set name, times, duration, pass mark, result rule"]
  B --> C["Add questions, weights, bonus, penalty"]
  C --> D["Create a scoring guide for each manual question"]
  D --> E["Select subject (optional) and assessor policy"]
  E --> S{"Quiz has a subject?"}
  S -- Yes --> S1["Select automatic or manual assignment"]
  S -- No --> S2["Assignment is manual, except Maker only"]
  S1 --> F{"AI feedback on?"}
  S2 --> F
  F -- Yes --> G["Select an AI provider"]
  F -- No --> H["Finalize"]
  G --> H
  H --> I{"All checks pass?"}
  I -- No --> J["Show the errors"]
  J --> B
  I -- Yes --> K["Finalized: locked, teachers can see it"]
  K --> L["Publish: enrolled students can see it"]
  L --> M["Hide, if the quiz is wrong or old"]
```

Checks at finalization:

- The quiz name is unique.
- The close time is after the open time.
- The duration is more than 0.
- At least one question has a weight more than 0.
- Each manual question has a valid guide.
- At least one teacher is eligible.
- "Same subject" has a subject.
- If AI feedback is on, a provider is selected.

### 2.3 Take the quiz

```mermaid
sequenceDiagram
  actor S as Student
  participant W as Web app
  participant API as LMS server
  participant DB as Database
  S->>W: Start the quiz
  W->>API: Start attempt
  API->>API: Check status, enrollment, time window, attempts
  API->>DB: Create attempt with question order
  API-->>W: Questions and end time
  loop Each change of an answer
    W->>API: Save answer
    API->>DB: Store answer
    API-->>W: Saved
  end
  alt Student submits
    S->>W: Submit
    W->>API: Submit attempt
  else End time occurs
    API->>API: Submit the saved answers
  end
  API->>DB: Score automatic questions
  API-->>W: Score and correct answers, only if the quiz settings are on
  opt Automatic mode
    API->>DB: Assign manual answers
  end
```

A page refresh loads the same attempt again. The end time does not change.

### 2.4 Assign manual answers

```mermaid
flowchart TD
  A["Attempt is submitted"] --> B{"Quiz has a subject?"}
  B -- No --> K{"Policy is Maker only?"}
  K -- Yes --> D2["System assigns to the maker"]
  D2 --> P
  K -- No --> M["Answers stay unassigned"]
  B -- Yes --> C{"Assignment mode?"}
  C -- Manual --> M
  C -- Automatic --> D["System selects the eligible teacher with the fewest answers"]
  M --> N["System notifies Moderators (A)"]
  N --> O["Moderator selects answers and an eligible teacher"]
  O --> P["Answers go to the teacher queue"]
  D --> P
  P --> Q{"Change necessary?"}
  Q -- Yes --> R["Moderator moves the answer"]
  R --> P
  Q -- No --> T["Assessor scores the answer"]
```

Rules:

- One answer has a maximum of one assessor at a time.
- A teacher never gets their own answer.
- The assessor policy limits the list of eligible teachers.
- A Moderator can assign an answer in any subject, but can score only in their own subject.
- In automatic mode, the system counts the assigned answers of this quiz **(A: method)**.

### 2.5 Score answers

```mermaid
sequenceDiagram
  actor T as Assessor
  participant API as LMS server
  participant Q as Message queue
  participant AI as AI provider
  API->>Q: Request AI feedback, if on
  Q->>AI: Question, answer text, guide, no identity
  AI-->>Q: Suggestion
  Q->>API: Result
  API->>API: Reject text with a score, grade, or level
  T->>API: Open assigned answer
  API-->>T: Question, answer, guide, AI suggestion
  T->>API: Save levels, rules, score, feedback
  API->>API: Check assignment and guide limits
  opt Assessor releases AI feedback
    T->>API: Release AI feedback
  end
```

The assessor can score although the AI result is not available.

### 2.6 Release results

```mermaid
flowchart TD
  Z{"Quiz has manual questions?"} -- No --> Y{"Show score automatically?"}
  Y -- Yes --> E
  Y -- No --> C
  Z -- Yes --> A
  A{"All manual answers scored?"} -- No --> B["Result is Pending"]
  B --> A
  A -- Yes --> C["Calculate final percentage"]
  C --> C3["Use the highest or latest attempt, as the quiz sets"]
  C3 --> D["Maker releases results"]
  D --> E["Student sees result and assessor feedback"]
  D --> F["Gradebook shows the result"]
  D --> G["System sends a notification"]
```

The student sees AI feedback only if the assessor released it.
The student never sees the scoring guide.

### 2.7 Corrections and changes

```mermaid
flowchart TD
  A{"Which correction?"}
  A -- "Extra time" --> B["Staff enter minutes and reason"]
  B --> B2["Change the end time, or open the attempt again"]
  A -- "Wrong quiz" --> C["Maker clones the quiz and corrects it"]
  C --> C2["Maker hides the old quiz"]
  A -- "Change the times" --> E{"Any attempt started?"}
  E -- No --> E2["Maker changes open and close times"]
  E -- Yes --> E3["Refuse the change"]
  E2 --> H
  A -- "Exclude a hidden quiz" --> G["Maker excludes it from the gradebook"]
  G --> H
  A -- "Move an answer" --> D["Moderator selects an eligible assessor"]
  D --> D2["End the old assignment, start a new one"]
  B2 --> H["Add a history record"]
  C2 --> H
  D2 --> H
```

## 3. State models

### 3.0 Quiz

```mermaid
stateDiagram-v2
  [*] --> Draft : create or clone
  Draft --> Draft : edit
  Draft --> Finalized : finalize
  Finalized --> Published : publish
  Published --> Hidden : hide
  Hidden --> [*]
```

A finalized, published, or hidden quiz cannot change. Any of them can be cloned.
There is one exception: the maker can change the open and close times before the first attempt.

### 3.1 Attempt

```mermaid
stateDiagram-v2
  [*] --> InProgress : start
  InProgress --> Submitted : student submits or time ends
  Submitted --> InProgress : staff give extra time
  Submitted --> Pending : manual answers exist
  Submitted --> Scored : no manual answers
  Pending --> Scored : last answer scored
  Pending --> InProgress : staff give extra time
  Scored --> Released : results released
  Released --> [*]
```

Extra time opens an attempt again only if the system submitted it at the end time.
Then, the system cancels the assignments without a score **(A)**.

### 3.2 Manual answer

```mermaid
stateDiagram-v2
  [*] --> Unassigned : submitted, manual mode
  [*] --> Assigned : submitted, automatic mode
  Unassigned --> Assigned : Moderator assigns it
  Assigned --> Assigned : Moderator moves it
  Assigned --> Scored : assessor saves score
  Scored --> Scored : assessor changes score
  Scored --> Assigned : Moderator moves it with a reason
```

After a move of a scored answer, keep the old score in the history.

## 4. Data model

### 4.1 Users and quiz setup

```mermaid
erDiagram
  USER ||--o{ USER_ROLE : has
  USER ||--o{ TEACHER_SUBJECT : teaches
  SUBJECT ||--o{ TEACHER_SUBJECT : has
  SUBJECT o|--o{ QUIZ : groups
  QUIZ o|--o{ QUIZ : "cloned to"
  USER ||--o{ QUIZ : makes
  AI_PROVIDER o|--o{ QUIZ : serves
  USER ||--o{ QUESTION : makes
  QUESTION ||--o{ CHOICE_OPTION : offers
  QUESTION ||--o{ ACCEPTED_ANSWER : accepts
  QUESTION ||--o{ SCORE_LEVEL : has
  QUESTION ||--o{ ADDITIVE_RULE : has
  QUIZ ||--o{ QUESTION : contains

  USER {
    uuid id PK
    string external_id UK
    string email UK
    string full_name
    boolean active
  }
  USER_ROLE {
    uuid user_id FK
    string role
  }
  TEACHER_SUBJECT {
    uuid user_id FK
    uuid subject_id FK
  }
  SUBJECT {
    uuid id PK
    string name UK
    boolean active
  }
  AI_PROVIDER {
    uuid id PK
    string name
    string model
    string secret_encrypted
    boolean active
  }
  QUIZ {
    uuid id PK
    uuid maker_id FK
    uuid subject_id FK
    uuid ai_provider_id FK
    uuid cloned_from_id FK
    string assignment_mode
    string title UK
    string status
    string result_rule
    timestamptz open_at
    timestamptz close_at
    string time_zone
    int duration_minutes
    int max_attempts
    decimal passing_percent
    string assessor_policy
    boolean ai_enabled
    boolean show_assessor_name
    boolean submit_on_close
    boolean show_score_auto
    boolean show_answers_auto
    boolean exclude_from_gradebook
    timestamptz released_at
  }
  QUESTION {
    uuid id PK
    uuid quiz_id FK
    uuid maker_id FK
    string type
    string guide_kind
    text body
    int position
    decimal weight
    boolean is_bonus
    decimal bonus_value
    decimal penalty_percent
  }
  CHOICE_OPTION {
    uuid id PK
    uuid question_id FK
    text label
    boolean correct
    text explanation
  }
  ACCEPTED_ANSWER {
    uuid id PK
    uuid question_id FK
    string value
  }
  SCORE_LEVEL {
    uuid id PK
    uuid question_id FK
    int min_score
    int max_score
    text description
  }
  ADDITIVE_RULE {
    uuid id PK
    uuid question_id FK
    int points
    text description
  }
```

### 4.2 Attempts, scores, and feedback

```mermaid
erDiagram
  QUIZ ||--o{ ENROLLMENT : has
  USER ||--o{ ENROLLMENT : "enrolled by"
  ENROLLMENT ||--o{ ATTEMPT : has
  ENROLLMENT ||--o{ TIME_EXTENSION : receives
  ATTEMPT ||--|{ ATTEMPT_ANSWER : contains
  QUESTION ||--o{ ATTEMPT_ANSWER : "answered in"
  ATTEMPT_ANSWER ||--o{ ASSIGNMENT : "assigned as"
  USER ||--o{ ASSIGNMENT : assesses
  ATTEMPT_ANSWER ||--o| SCORE : receives
  USER ||--o{ SCORE : writes
  SCORE ||--|{ SCORE_ITEM : contains
  ATTEMPT_ANSWER ||--o{ AI_FEEDBACK : gets
  AI_PROVIDER ||--o{ AI_FEEDBACK : produces
  USER ||--o{ AUDIT_LOG : causes

  ENROLLMENT {
    uuid id PK
    uuid quiz_id FK
    uuid student_id FK
  }
  TIME_EXTENSION {
    uuid id PK
    uuid enrollment_id FK
    uuid granted_by FK
    int minutes
    text reason
    timestamptz created_at
  }
  ATTEMPT {
    uuid id PK
    uuid enrollment_id FK
    int attempt_no
    string state
    string submit_type
    timestamptz started_at
    timestamptz ends_at
    timestamptz submitted_at
    decimal final_percent
  }
  ATTEMPT_ANSWER {
    uuid id PK
    uuid attempt_id FK
    uuid question_id FK
    int position
    text answer_text
    json selected_options
    decimal answer_percent
    timestamptz saved_at
  }
  ASSIGNMENT {
    uuid id PK
    uuid answer_id FK
    uuid assessor_id FK
    uuid assigned_by FK "empty if the system assigns"
    boolean active
    text reason
    timestamptz created_at
  }
  SCORE {
    uuid id PK
    uuid answer_id FK
    uuid assessor_id FK
    int total_score
    int highest_score
    text feedback
    timestamptz scored_at
  }
  SCORE_ITEM {
    uuid id PK
    uuid score_id FK
    uuid level_id FK
    uuid rule_id FK
    int points
  }
  AI_FEEDBACK {
    uuid id PK
    uuid answer_id FK
    uuid provider_id FK
    string model
    string status
    text body
    uuid released_by FK
    timestamptz released_at
    timestamptz created_at
  }
  AUDIT_LOG {
    uuid id PK
    uuid actor_id FK
    string entity_type
    uuid entity_id
    string action
    json old_value
    json new_value
    text reason
    timestamptz created_at
  }
```

`USER` and `QUIZ` in this diagram are the same entities as in section 4.1.

### 4.3 Data rules

| Rule | Method |
|---|---|
| Maximum one active assessor for each answer | Unique index on `ASSIGNMENT.answer_id` where `active` is true |
| One enrollment for each student and quiz | Unique key on `quiz_id` and `student_id` |
| One current score for each answer | Unique key on `SCORE.answer_id`. Old values go to `AUDIT_LOG`. |
| Fixed content | The server refuses changes to a quiz, question, or guide if the status is not draft. |
| Assignment mode | `assignment_mode` must be manual if `subject_id` is empty. With "Maker only", the system assigns to the maker. |
| Time change | Permit a change of `open_at` and `close_at` only if the quiz has no attempt. Write to `AUDIT_LOG`. |
| Unique quiz name | Unique key on `QUIZ.title` |
| Fixed history | The application cannot update or delete `AUDIT_LOG`. |
| Teachers stay traceable | Disable a teacher account. Do not delete it. |
| Weights | `weight` is 0 or more. |

The gradebook reads from `ENROLLMENT` and `ATTEMPT`. It uses `QUIZ.result_rule` to select the highest or latest attempt. It does not show a quiz that has `exclude_from_gradebook`. It needs no table of its own.

### 4.4 Calculation

1. Manual answer percentage = `total_score` / `highest_score` x 100.
2. Main result = sum of (weight x answer percentage) / sum of weights, for non-bonus questions.
3. Add (answer percentage / 100 x bonus value) for each bonus question.
4. Limit the result to the range 0 to 100.

A penalty is a negative answer percentage on an automatic question.
