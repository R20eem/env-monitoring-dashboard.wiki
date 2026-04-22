## System Architecture
frontend backend database 

## Data Flow 

What happens to the data step by step?
What happens when new data arrives?
How does dashboard get updated

## Database Design

### Database Diagram

```mermaid
erDiagram
    FARMERS {
        int id PK
        string first_name
        string last_name
        string email
        string experience
        string location
        string hashed_password
    }

    RESEARCHERS {
        int id PK
        string email
        string first_name
        string last_name
        string org_code
        string connection_end
        string hashed_password
    }

    SITE_METADATA {
        string site_id PK
        string location
        string crop_type
        string sensor_status
    }

    SENSOR_READINGS {
        int id PK
        string site_id
        string timestamp
        float air_temperature_c
        float relative_humidity_pct
        float leaf_wetness_0_1
        float pest_trap_count
        float wx_rain_mm_hr
        string status
        float alert_triggered
        float alert_pest_action
        float alert_pest_outbreak
        float alert_disease_moderate
        float alert_disease_high
    }

    ALERT_LOG {
        int id PK
        string site_id
        string timestamp
        string alert_type
        string severity
        string message
    }

    SCAN_RESULTS {
        int id PK
        int farmer_id
        string site_id
        string crop_type
        string image_path
        string prediction
        float confidence
        string reason
        datetime created_at
    }

    POSTS {
        int id PK
        string title
        string content
        int author_id
        string author_role
        datetime created_at
    }

    POST_COMMENTS {
        int id PK
        int post_id
        int author_id
        string author_role
        string content
        datetime created_at
    }

    POST_LIKES {
        int id PK
        int post_id
        int user_id
        string user_role
        datetime created_at
    }

    SITE_METADATA ||--o{ SENSOR_READINGS : has
    SITE_METADATA ||--o{ ALERT_LOG : generates
    FARMERS ||--o{ SCAN_RESULTS : creates
    POSTS ||--o{ POST_COMMENTS : has
    POSTS ||--o{ POST_LIKES : has

``` 
### Design Decisions
---
Posts, comments, and likes are linked to users using both an ID and a role. This is because farmers and researchers are stored in separate tables, so the system needs to know both who performed the action and what type of user they are.

We kept farmers and researchers separate because they have different data and requirements. For example, researchers have organisation codes and connection dates, while farmers have experience and location. Combining them into one table would make the system harder to manage. Because of this, these relationships are handled in the backend rather than through direct foreign keys.

One field that may not be obvious is the researcher connection end date. We added this because our researcher personas (e.g. Dr. Emily Carter and Dr. Wei Chen) are linked to organisations. In real-world scenarios, access often depends on being part of an organisation, so if a researcher leaves, their access should expire.

Scan results also include a confidence value and a reason, which helps users understand the prediction instead of just seeing a label.

This was important because we wanted farmers like Enzokuhle and Azibo to be part of the decision-making process. Since they often need to act quickly, showing confidence and a short explanation helps them understand the situation and make decisions without always waiting for a researcher.

---
## Data Structure 


## Data & Alerts
How does the system decide something is good or bad
What data you use:
* temperature
* humidity
* etc.
How alerts work:
* thresholds (normal / warning / critical)
How alerts are shown:
* colours
* messages

