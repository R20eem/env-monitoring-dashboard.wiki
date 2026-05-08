## System Architecture

The system is organised into three main parts:

- **Frontend**: Built using HTML, CSS, and JavaScript. It is responsible for displaying dashboards, scanner results, and blog interactions to users.

- **Backend**: Built using FastAPI (Python). We chose Python because, as a group, we were more experienced with it, which made development faster and easier. Python also has a large number of libraries and online resources, which helped when working with APIs and machine learning. FastAPI was selected because it is lightweight, fast, and simple to use for building APIs. It also integrates well with Python-based tools and supports asynchronous requests, which can improve performance (FastAPI, no date).

- **Database**: A relational database (SQLite for development) is used to store users, sensor readings, alerts, scan results, and blog data. SQLite was used because it is simple to set up, does not require a separate server, and is suitable for small to medium applications while still supporting structured queries and relationships (SQLite, no date).

This structure makes the system easier to manage, as each part has a clear role. It also makes it easier to update or extend the system without affecting other components.

## Data Flow 

### Sensor data flow

When new sensor data is loaded into the system from the dataset, it is first validated to make sure the values are realistic. For example:

- temperature must be between -20°C and 60°C  

These limits were chosen as general safe bounds to catch unrealistic or corrupted data, rather than representing exact local conditions. In practice, temperatures in regions like South Africa would fall within a much smaller range, but wider limits help ensure that extreme or faulty readings are filtered out.

- humidity must be between 0% and 100%  
- leaf wetness must be between 0 and 1  
- pest count and rainfall cannot be negative  

If any value is outside these ranges, the entire row is skipped and not stored in the database. Duplicate readings (same site and timestamp) are also ignored.

After validation, the system applies predefined rules to calculate alerts and status.

For pest_risk alerts:
- pest count ≥ 5 → warning (pest action needed)  
- pest count ≥ 20 → critical (pest outbreak)  

For disease_risk alerts:
- warning:  
  - temperature between 10°C and 25°C  
  - humidity ≥ 90%  
  - leaf wetness ≥ 0.6  

- critical:  
  - temperature between 10°C and 25°C  
  - humidity ≥ 95%  
  - leaf wetness ≥ 0.85  

Based on these conditions, the system assigns a status such as healthy, warning, or critical. It also sets alert flags and records any triggered alerts with a message and severity.

These calculated values are then stored in the `sensor_readings` table, and alert events are stored in the `alert_log` table. This means the system keeps both the original readings and the processed results for later use.

### Why this flow was used

This flow separates data processing from data display. The system calculates status and alerts once when data is loaded, and the dashboard simply retrieves and shows the stored results. This makes the system more efficient and easier to maintain.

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

One field that may not be obvious is the researcher connection end date. We added this because our researcher personas (e.g.[Dr. Emily Carter](Personas#dr-emily-carter-researcher) & [Dr. Wei Chen](Personas#dr-wei-chen-researcher)) are linked to organisations. In real-world scenarios, access often depends on being part of an organisation, so if a researcher leaves, their access should expire.

Scan results also include a confidence value and a reason, which helps users understand the prediction instead of just seeing a label. This was important because we wanted farmers like [Enzokuhle](Personas#enzokuhle-farmer) and [Azibo](Personas#azibo-farmer) to be part of the decision-making process, not just rely on the system or researchers. The dashboard plays a key role in this, as it shows current conditions, alerts, and scan results in a simple way. Farmers can use this information directly to decide whether to take action, such as checking crops, applying treatment, or monitoring a risk.

Since they often need to act quickly, showing confidence levels, clear status indicators, and short explanations helps them understand the situation at a glance and make decisions without always waiting for a researcher to respond.

The confidence score also encourages users to upload multiple images over time. By comparing results, farmers can see if the confidence increases, which may indicate that the model is becoming more certain about a potential issue. This helps them confirm whether action is needed and supports more informed decision-making in the field.

---

### Class Diagram


The following diagram shows the main classes in the system and how they relate 
to each other. Unlike the ER diagram which focuses on database tables, this 
diagram reflects the Python model classes used in the backend.

```mermaid
classDiagram

class Farmer {
    +int id
    +string first_name
    +string last_name
    +string email
    +string experience
    +string location
    +string hashed_password
}

class Researcher {
    +int id
    +string email
    +string first_name
    +string last_name
    +string org_code
    +string connection_end
    +string hashed_password
}

class SensorReading {
    +int id
    +string site_id
    +string timestamp
    +float air_temperature_c
    +float relative_humidity_pct
    +float leaf_wetness_0_1
    +float pest_trap_count
    +float wx_rain_mm_hr
    +string status
    +float alert_triggered
}

class SiteMetadata {
    +string site_id
    +string location
    +string crop_type
    +string sensor_status
}

class AlertLog {
    +int id
    +string site_id
    +string timestamp
    +string alert_type
    +string severity
    +string message
}

class ScanResult {
    +int id
    +int farmer_id
    +string site_id
    +string crop_type
    +string prediction
    +float confidence
    +string reason
    +datetime created_at
}

class Post {
    +int id
    +string title
    +string content
    +int author_id
    +string author_role
    +datetime created_at
}

class PostComment {
    +int id
    +int post_id
    +int author_id
    +string author_role
    +string content
    +datetime created_at
}

class PostLike {
    +int id
    +int post_id
    +int user_id
    +string user_role
    +datetime created_at
}

Farmer "1" --> "many" ScanResult : creates
SiteMetadata "1" --> "many" SensorReading : has
SiteMetadata "1" --> "many" AlertLog : generates
Post "1" --> "many" PostComment : has
Post "1" --> "many" PostLike : has
Farmer "1" --> "many" Post : authors
Researcher "1" --> "many" Post : authors
```

----
## Data Structure

Each part of the data structure was designed around the needs of a specific
user group. Farmer and scanner data support [Enzokuhle](Personas#enzokuhle-farmer)
and [Azibo](Personas#azibo-farmer), researcher and alert data support
[Dr. Emily Carter](Personas#dr-emily-carter-researcher) and
[Dr. Wei Chen](Personas#dr-wei-chen-researcher), and community data supports
the blog used by both groups. The system data is organised based on the different features in the project.

### User Data
User data is split into two tables:
- farmers  
- researchers  

We did this because they have different roles and different information, so keeping them separate makes things clearer.

### Monitoring Data
Environmental data is stored in:
- `sensor_readings`
- `site_metadata`

This is the data used in the dashboards, like temperature, humidity, and other readings for each site.

### Alert Data
Alerts are stored in:
- `alert_log`

This keeps a record of when something goes wrong, including what happened, when it happened, and how serious it is.

### Scanner Data
Scanner results are stored in:
- `scan_results`

This includes the prediction, confidence, and reason, and allows farmers to go back and check their previous scans.

### Community Data
The blog feature uses:
- `posts`
- `post_comments`
- `post_likes`

This allows users to share posts, comment, and interact with each other.

### Why this structure was used
We organised the data this way to keep things simple and not mix everything together. Each feature has its own data, which makes it easier to work with and avoids confusion when adding new features or making changes.

### Changes After Testing

The data structure did not require major changes after testing. Most of the issues identified were related to validation and user interaction rather than how the data was organised.

The existing structure was already suitable for supporting features such as dashboards, alerts, scanner results, and the blog system. Therefore, testing mainly confirmed that the structure works as expected rather than requiring redesign.

The main change made was to the scanner results after developing the frontend. A confidence score and short explanation were added to each prediction to improve how results are presented to users.

This change was influenced by personas such as [Azibo](Personas#azibo-farmer), who requires quick and simple information when making decisions in the field.

By including a confidence value and explanation, the system allows farmers to understand the result more easily without needing detailed technical knowledge, supporting faster and more practical decision-making.

This demonstrates how design decisions were continuously refined based on testing and user needs throughout the project.
---
## Machine Learning Approach


We used a hybrid approach to balance performance and practicality. During testing, Random Forest did not perform well with brassica crops, especially for more complex patterns like disease detection, so we used MobileNetV2 for those cases.

Since farmers like [Enzokuhle](Personas#enzokuhle-farmer) and [Azibo](Personas#azibo-farmer) may have unstable or limited internet connection, the system needs to be fast and reliable. Random Forest was kept for maize and orchard crops because it is lightweight and quick to run, while MobileNetV2 is used only where higher accuracy is needed.

This is why a hybrid model was used, combining both speed and accuracy based on the crop type and user needs.

This decision is documented in more detail in the [Design Decisions](Design-Decisions#17-ml-scanner-with-confidence-score-and-explanation) page.
---
## Data & Alerts

The system determines whether conditions are healthy, warning, or critical based on environmental sensor data and predefined thresholds.

As described in the [Data-Flow](#Data-Flow) section, rules are applied to values such as temperature, humidity, leaf wetness, and pest count to detect potential risks. These rules allow the system to identify conditions such as pest outbreaks or disease risk.

Rather than showing raw data, the system simplifies the results into clear statuses (healthy, warning, critical). This makes it easier for users to quickly understand the situation.

Alerts are displayed on the dashboard using colour-coded indicators (green, yellow, red) and short messages. This design was chosen to support quick decision-making, especially for farmers who may not have technical knowledge.

This approach ensures that complex environmental data is translated into simple and actionable information.
References

---- 
FastAPI (n.d.) *FastAPI Documentation*. Available at: https://fastapi.tiangolo.com/ (Accessed: 27 April 2026).

SQLite (n.d.) *SQLite Documentation*. Available at: https://www.sqlite.org/docs.html (Accessed: 27 April 2026).

ClaudeAI was used to generate the database diagram and the class diagram used in this page.
