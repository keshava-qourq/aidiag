# Data Model

<!-- sdlc:auto:start entities -->
### personas

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| persona_code | varchar | False | — | False |
| display_name | varchar | False | — | False |
| scripted_journey | varchar | False | — | False |
| ground_truth_label | varchar | False | — | True |
| is_cohort_member | boolean | False | — | False |
| generation_seed | bigint | False | — | True |

### patients

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| persona_id | uuid | False | personas.id | False |
| synthetic_identifier | varchar | False | — | False |
| ml_risk_score | numeric | False | — | True |
| created_at | timestamptz | False | — | False |

### sessions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| token | varchar | False | — | False |
| role | varchar | False | — | False |
| patient_id | uuid | False | patients.id | True |
| created_at | timestamptz | False | — | False |
| expires_at | timestamptz | False | — | False |
| revoked_at | timestamptz | False | — | True |

### source_records

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| patient_id | uuid | False | patients.id | False |
| kind | varchar | False | — | False |
| fhir_resource_type | varchar | False | — | True |
| raw | jsonb | False | — | False |
| created_at | timestamptz | False | — | False |

### timeline_events

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| patient_id | uuid | False | patients.id | False |
| source_record_id | uuid | False | source_records.id | False |
| event_date | date | False | — | False |
| event_type | varchar | False | — | False |
| title | varchar | False | — | False |
| description | text | False | — | True |
| provenance_tag | varchar | False | — | False |
| is_gap_marker | boolean | False | — | False |

### signals

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| timeline_event_id | uuid | False | timeline_events.id | False |
| source_record_id | uuid | False | source_records.id | False |
| signal_type | varchar | False | — | False |
| present | boolean | False | — | False |
| evidence_text | text | False | — | True |
| confidence | numeric | False | — | True |
| extracted_by | varchar | False | — | False |

### intake_answers

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| patient_id | uuid | False | patients.id | False |
| session_id | uuid | False | sessions.id | False |
| question_key | varchar | False | — | False |
| answer | jsonb | False | — | False |
| updated_at | timestamptz | False | — | False |

### condition_packs

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| code | varchar | False | — | False |
| name | varchar | False | — | False |
| version | varchar | False | — | False |
| config | jsonb | False | — | False |
| is_active | boolean | False | — | False |

### evaluations

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| patient_id | uuid | False | patients.id | False |
| condition_pack_id | uuid | False | condition_packs.id | False |
| risk_tier | varchar | False | — | False |
| one_line_reason | varchar | False | — | False |
| reachable_history_level | varchar | False | — | False |
| ml_risk_score_display | varchar | False | — | True |
| what_we_need | jsonb | False | — | True |
| lead_time_days | integer | False | — | True |
| created_at | timestamptz | False | — | False |

### criteria_results

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| evaluation_id | uuid | False | evaluations.id | False |
| criterion_code | varchar | False | — | False |
| status | varchar | False | — | False |
| source_record_ids | jsonb | False | — | True |

### evidence_items

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| evaluation_id | uuid | False | evaluations.id | False |
| direction | varchar | False | — | False |
| description | text | False | — | False |
| source_record_id | uuid | False | source_records.id | False |
| is_top_evidence | boolean | False | — | False |

### conflicting_labels

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| evaluation_id | uuid | False | evaluations.id | False |
| label | varchar | False | — | False |
| reason | text | False | — | False |
| source_record_id | uuid | False | source_records.id | True |

### suggested_workup

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| evaluation_id | uuid | False | evaluations.id | False |
| item | varchar | False | — | False |
| reason | text | False | — | False |

### clinician_decisions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| evaluation_id | uuid | False | evaluations.id | False |
| session_id | uuid | False | sessions.id | False |
| decision | varchar | False | — | False |
| reason | text | False | — | False |
| created_at | timestamptz | False | — | False |

### workup_outcomes

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| evaluation_id | uuid | False | evaluations.id | False |
| outcome | varchar | False | — | False |
| details | jsonb | False | — | True |
| lowered_tier | varchar | False | — | True |
| created_at | timestamptz | False | — | False |

### visit_prep_shares

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| patient_id | uuid | False | patients.id | False |
| share_token | varchar | False | — | False |
| sheet_object_key | varchar | False | — | True |
| qr_object_key | varchar | False | — | True |
| created_at | timestamptz | False | — | False |
| expires_at | timestamptz | False | — | True |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| personas | patients | one-to-many |
| patients | sessions | one-to-many |
| patients | source_records | one-to-many |
| patients | timeline_events | one-to-many |
| source_records | timeline_events | one-to-many |
| timeline_events | signals | one-to-many |
| source_records | signals | one-to-many |
| patients | intake_answers | one-to-many |
| patients | evaluations | one-to-many |
| condition_packs | evaluations | one-to-many |
| evaluations | criteria_results | one-to-many |
| evaluations | evidence_items | one-to-many |
| source_records | evidence_items | one-to-many |
| evaluations | conflicting_labels | one-to-many |
| evaluations | suggested_workup | one-to-many |
| evaluations | clinician_decisions | one-to-many |
| evaluations | workup_outcomes | one-to-many |
| patients | visit_prep_shares | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  personas {
    uuid id PK
    varchar persona_code
    varchar display_name
    varchar scripted_journey
    varchar ground_truth_label
    boolean is_cohort_member
    bigint generation_seed
  }
  patients {
    uuid id PK
    uuid persona_id FK
    varchar synthetic_identifier
    numeric ml_risk_score
    timestamptz created_at
  }
  sessions {
    uuid id PK
    varchar token
    varchar role
    uuid patient_id FK
    timestamptz created_at
    timestamptz expires_at
    timestamptz revoked_at
  }
  source_records {
    uuid id PK
    uuid patient_id FK
    varchar kind
    varchar fhir_resource_type
    jsonb raw
    timestamptz created_at
  }
  timeline_events {
    uuid id PK
    uuid patient_id FK
    uuid source_record_id FK
    date event_date
    varchar event_type
    varchar title
    text description
    varchar provenance_tag
    boolean is_gap_marker
  }
  signals {
    uuid id PK
    uuid timeline_event_id FK
    uuid source_record_id FK
    varchar signal_type
    boolean present
    text evidence_text
    numeric confidence
    varchar extracted_by
  }
  intake_answers {
    uuid id PK
    uuid patient_id FK
    uuid session_id FK
    varchar question_key
    jsonb answer
    timestamptz updated_at
  }
  condition_packs {
    uuid id PK
    varchar code
    varchar name
    varchar version
    jsonb config
    boolean is_active
  }
  evaluations {
    uuid id PK
    uuid patient_id FK
    uuid condition_pack_id FK
    varchar risk_tier
    varchar one_line_reason
    varchar reachable_history_level
    varchar ml_risk_score_display
    jsonb what_we_need
    integer lead_time_days
    timestamptz created_at
  }
  criteria_results {
    uuid id PK
    uuid evaluation_id FK
    varchar criterion_code
    varchar status
    jsonb source_record_ids
  }
  evidence_items {
    uuid id PK
    uuid evaluation_id FK
    varchar direction
    text description
    uuid source_record_id FK
    boolean is_top_evidence
  }
  conflicting_labels {
    uuid id PK
    uuid evaluation_id FK
    varchar label
    text reason
    uuid source_record_id FK
  }
  suggested_workup {
    uuid id PK
    uuid evaluation_id FK
    varchar item
    text reason
  }
  clinician_decisions {
    uuid id PK
    uuid evaluation_id FK
    uuid session_id FK
    varchar decision
    text reason
    timestamptz created_at
  }
  workup_outcomes {
    uuid id PK
    uuid evaluation_id FK
    varchar outcome
    jsonb details
    varchar lowered_tier
    timestamptz created_at
  }
  visit_prep_shares {
    uuid id PK
    uuid patient_id FK
    varchar share_token
    varchar sheet_object_key
    varchar qr_object_key
    timestamptz created_at
    timestamptz expires_at
  }
  personas ||--o{ patients : "one-to-many"
  patients ||--o{ sessions : "one-to-many"
  patients ||--o{ source_records : "one-to-many"
  patients ||--o{ timeline_events : "one-to-many"
  source_records ||--o{ timeline_events : "one-to-many"
  timeline_events ||--o{ signals : "one-to-many"
  source_records ||--o{ signals : "one-to-many"
  patients ||--o{ intake_answers : "one-to-many"
  patients ||--o{ evaluations : "one-to-many"
  condition_packs ||--o{ evaluations : "one-to-many"
  evaluations ||--o{ criteria_results : "one-to-many"
  evaluations ||--o{ evidence_items : "one-to-many"
  source_records ||--o{ evidence_items : "one-to-many"
  evaluations ||--o{ conflicting_labels : "one-to-many"
  evaluations ||--o{ suggested_workup : "one-to-many"
  evaluations ||--o{ clinician_decisions : "one-to-many"
  evaluations ||--o{ workup_outcomes : "one-to-many"
  patients ||--o{ visit_prep_shares : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
