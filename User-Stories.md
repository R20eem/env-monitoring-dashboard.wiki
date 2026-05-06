Each job story follows the format: **When I [situation], I want to [motivation], so I can [outcome]**.
## Farmer Dashboard (Core Features)

1. **Field health overview** *([Enzokuhle](Personas#enzokuhle-farmer) & [Azibo](Personas#azibo-farmer) – Farmers)*  
   **When I** log into my dashboard, **I want to** quickly see the health of my crops, **so I can** understand if something needs attention immediately.

2. **Identify risk from trends** *([Enzokuhle](Personas#enzokuhle-farmer) – Farmer)*  
   **When I** notice changes in temperature, humidity, or pest levels, **I want to** understand how they affect my crops, **so I can** prevent disease early.

3. **Use ML scanner** *([Enzokuhle](Personas#enzokuhle-farmer) & [Azibo](Personas#azibo-farmer) – Farmers)*  
   **When I** see something wrong with a plant, **I want to** upload an image and get an instant prediction, **so I can** take action quickly.

4. **Track scan history** *([Enzokuhle](Personas#enzokuhle-farmer) & [Azibo](Personas#azibo-farmer) – Farmers)*  
   **When I** check previous scans, **I want to** see patterns over time, **so I can** understand if issues are getting worse or improving.

5. **Get simple explanations** *([Azibo](Personas#azibo-farmer) – Farmer)*  
   **When I** view my dashboard, **I want to** receive simple explanations instead of complex data, **so I can** understand what is happening without technical knowledge.


## Researcher Dashboard (Advanced Features)

6. **Analyse environmental and farm data together** *([Dr. Emily Carter](Personas#dr-emily-carter-researcher) – Researcher)*  
   **When I** explore the dashboard, **I want to** see NASA data alongside farm sensor data, **so I can** identify meaningful patterns.

7. **Explore correlations** *([Dr. Emily Carter](Personas#dr-emily-carter-researcher) & [Dr. Wei Chen](Personas#dr-wei-chen-researcher) – Researchers)*  
   **When I** analyse crop conditions, **I want to** view correlations between variables (e.g., humidity, pests), **so I can** validate research hypotheses.

8. **Use advanced visualisation tools** *([Dr. Emily Carter](Personas#dr-emily-carter-researcher) & [Dr. Wei Chen](Personas#dr-wei-chen-researcher) – Researchers)*  
   **When I** study behaviour over time, **I want to** use advanced visualisations, **so I can** detect trends not visible in basic charts.

9. **Export data** *([Dr. Wei Chen](Personas#dr-wei-chen-researcher) – Researcher)*  
   **When I** complete my analysis, **I want to** export structured datasets, **so I can** use them in external research or publications.


## Community Blog

10. **Use the community to exchange knowledge** *([Enzokuhle](Personas#enzokuhle-farmer) & [Azibo](Personas#azibo-farmer) – Farmers; [Dr. Emily Carter](Personas#dr-emily-carter-researcher) & [Dr. Wei Chen](Personas#dr-wei-chen-researcher) – Researchers)*  
    **When I** use the community blog, **I want to** share questions, experiences, or advice with other users, **so I can** learn from others and improve my decisions.

11. **Share field experience** *[Azibo](Personas#azibo-farmer)*  
    **When I** face an issue on my farm, **I want to** post it in the community, **so I can** ask for support and compare my situation with others.

12. **Respond with expert insight** *[Dr. Emily Carter](Personas#dr-emily-carter-researcher)*  
    **When I** see a farmer’s post, **I want to** respond with research-based advice, **so I can** support real-world farming decisions.

13. **Filter posts by user type** *([Enzokuhle](Personas#enzokuhle-farmer)*  
    **When I** browse the blog, **I want to** filter between farmer and researcher posts, **so I can** focus on the information I trust most.


## Cross-System Value

14. **Connect research with reality** *([Dr. Emily Carter](Personas#dr-emily-carter-researcher) & [Dr. Wei Chen](Personas#dr-wei-chen-researcher)*  
    **When I** conduct research, **I want to** interact with farmers, **so I can** validate my findings in real-world conditions.

15. **Understand environmental conditions across monitored sites** *([Dr. Emily Carter](Personas#dr-emily-carter-researcher)*  
    **When I** analyse data from different monitored sites, **I want to** understand climate and disease risk, **so I can** make informed decisions.


## Public User

16. **Check regional crop conditions (no login)** *([Omphile](Personas#omphile-public-user) – Public User)*  
    **When I** want to source produce, **I want to** see environmental conditions and disease risk, **so I can** choose reliable suppliers.


## Authentication

17. **Register an account** *([Enzokuhle](Personas#enzokuhle-farmer) & [Azibo](Personas#azibo-farmer) – Farmers; [Dr. Emily Carter](Personas#dr-emily-carter-researcher) & [Dr. Wei Chen](Personas#dr-wei-chen-researcher) – Researchers)*  
    **When I** start using the system for the first time, **I want to** create an account and select my role (farmer or researcher), **so I can** access features relevant to my needs.

18. **Log into my account** *([Enzokuhle](Personas#enzokuhle-farmer) & [Azibo](Personas#azibo-farmer) – Farmers; [Dr. Emily Carter](Personas#dr-emily-carter-researcher) & [Dr. Wei Chen](Personas#dr-wei-chen-researcher) – Researchers)*  
    **When I** return to the system, **I want to** log into my account securely, **so I can** access my personalised dashboard, data, and tools.

--------------


## Acceptance Criteria

Each job story has a defined acceptance criterion that was used to confirm the
feature was working correctly. These criteria directly informed both the automated
tests written for the system and the UX testing tasks carried out with participants.

| Job Story | Acceptance Criterion | How Tested |
|---|---|---|
| When I log into my dashboard, I want to quickly see the health of my crops | Dashboard loads and returns a health status per site with colour indicator and plain-language label | `test_farmer_summary_empty` + UX Task 2 ([P1](Testing#participants), [P4](Testing#participants), [P6](Testing#participants)) |
| When I see something wrong with a plant, I want to upload an image and get an instant prediction | Scanner returns a prediction, confidence score, and plain-language explanation | `test_upload_scan_success` + UX Task 3 ([P1](Testing#participants), [P3](Testing#participants), [P4](Testing#participants)) |
| When I check previous scans, I want to see patterns over time | Scanner page returns the last 5 scans for the logged in farmer in order | `test_get_my_scans_success` |
| When I view my dashboard, I want to receive simple explanations instead of complex data | Dashboard cards show plain-language text with no raw sensor values in farmer view | UX Task 2, validated with [P1](Testing#participants) and [P4](Testing#participants) |
| When I explore the dashboard, I want to see NASA data alongside farm sensor data | Researcher dashboard loads sensor data and NASA integration tab without errors | UX Task 6, validated with [P2](Testing#participants) and [P5](Testing#participants) |
| When I complete my analysis, I want to export structured datasets | CSV file downloads successfully with correct content type and filename header | `test_researcher_export` + `test_researcher_export_download_header` + `test_export_success` + UX Task 6 ([P2](Testing#participants), [P5](Testing#participants)) |
| When I use the community blog, I want to share questions and experiences | Authenticated user can create a post and it appears in the feed | `test_create_post_success` + UX Task 4 ([P1](Testing#participants), [P3](Testing#participants), [P4](Testing#participants)) |
| When I browse the blog, I want to filter between farmer and researcher posts | Feed updates to show only posts matching the selected role | UX Task 5, validated with [P1](Testing#participants) and [P3](Testing#participants) |
| When I start using the system for the first time, I want to create an account | Registration succeeds and returns correct id, email, and role | `test_register_farmer_success` + `test_register_researcher_success` + UX Task 1 ([P1](Testing#participants), [P2](Testing#participants), [P3](Testing#participants), [P4](Testing#participants), [P5](Testing#participants), [P6](Testing#participants)) |
| When I return to the system, I want to log into my account securely | Login returns a valid JWT token and invalid credentials are rejected with 401 | `test_login_farmer_success` + `test_login_farmer_wrong_password` + `test_login_researcher_expired_connection` + UX Task 1 ([P1](Testing#participants), [P2](Testing#participants), [P5](Testing#participants)) |
| When I want to source produce, I want to see environmental conditions without logging in | Public dashboard status is accessible without authentication | Verified during development, navigating to the public dashboard without logging in displays site health status correctly. Designed around [Omphile's](Personas#omphile-public-user) persona who has no account. |
| When I see a farmer's post, I want to respond with research-based advice | Authenticated researcher can comment on a farmer post and comment appears correctly | `test_add_comment_success` + `test_get_comments_after_add` + UX Task 4 ([P2](Testing#participants), [P5](Testing#participants)) |
| When I analyse crop conditions, I want to view correlations between variables | Researcher dashboard data endpoint returns filtered readings with optional site, date, and status filters | `test_researcher_data_basic` + `test_researcher_data_empty_for_unknown_site` + UX Task 6 ([P2](Testing#participants), [P5](Testing#participants)) |
| When I face an issue on my farm, I want to post it in the community | Authenticated farmer can create a post and unauthenticated users are rejected | `test_create_post_success` + `test_create_post_requires_auth` + UX Task 4 ([P1](Testing#participants), [P3](Testing#participants), [P4](Testing#participants)) |

---

### Security and Validation Criteria


Security was considered throughout the system, not just as a technical requirement
but as a real user concern. Farmers like [Azibo](Personas#azibo-farmer) and
[Enzokuhle](Personas#enzokuhle-farmer) need to trust that their data is safe,
and researchers like [Dr. Wei Chen](Personas#dr-wei-chen-researcher) need
confidence that only authorised users can access sensitive research data.
The following criteria were specifically tested to ensure the system handles
invalid input and unauthorised access correctly.



| Security Scenario | Expected Behaviour | Test |
|---|---|---|
| Register with duplicate email | Returns 400 with clear error message | `test_register_farmer_duplicate_email` + `test_register_researcher_duplicate_email` |
| Register with weak password | Returns 422 with specific message about missing requirement | `test_register_farmer_weak_password_no_uppercase` + 3 equivalent tests |
| Login with wrong password | Returns 401, does not reveal whether email exists | `test_login_farmer_wrong_password` + `test_login_researcher_wrong_password` |
| Login with expired researcher connection | Returns 401 with clear expiry message | `test_login_researcher_expired_connection` |
| Access protected endpoint without token | Returns 401 or 403 | `test_me_requires_token` + `test_get_my_scans_requires_auth` + `test_like_requires_auth` + `test_comment_requires_auth` |
| Access scanner as researcher (wrong role) | Returns 403 forbidden | `test_upload_scan_researcher_not_allowed` |
| Submit invalid token | Returns 401 with clear message | `test_me_rejects_invalid_token` + `test_upload_scan_invalid_token` |
| Like the same post twice | Returns 400 preventing duplicate likes | `test_like_post_twice` |
| Comment or like on non-existent post | Returns 400 or 404 with clear error | `test_comment_invalid_post` + `test_like_invalid_post` + `test_get_post_not_found` |
| Export with invalid status filter | Returns 400 with clear validation message | `test_researcher_data_invalid_status` |
| Export with invalid date format | Returns 400 with clear validation message | `test_researcher_data_invalid_date` |

---

### How Acceptance Criteria Were Used

These criteria were used in two ways. For backend features like authentication,
scanning, and export, they were translated directly into automated tests in the
test files, covering both the happy path and edge cases including invalid input,
wrong credentials, expired access, and role-based restrictions. For frontend and
UX features like plain-language display, filtering, and public access, they were
verified through UX testing tasks with real participants. The full UX test results
are documented in the [Testing](Testing) page.


---

**Task 1: Register and log into the system**  
Persona: [Enzokuhle](Personas#enzokuhle-farmer) / [Dr. Emily Carter](Personas#dr-emily-carter-researcher)  
**Priority: High (Core functionality)**  

Scenario: You are a new user who wants to start using the system.  
Action: Create an account, select your role, and log in.  
Success: You are able to access your dashboard without errors.  
Target Time: < 1 minute  

---

**Task 2: View dashboard and understand crop health**  
Persona: [Azibo](Personas#azibo-farmer) (Farmer)
**Priority: High (Core functionality)**  

Scenario: You want to quickly check the condition of your crops.  
Action: Open the dashboard and review the health indicators and alerts.  
Success: You can identify whether crops are healthy or at risk.  
Target Time: < 30 seconds  

---

**Task 3: Use the ML scanner**  
Persona: [Enzokuhle](Personas#enzokuhle-farmer) (Farmer)  
**Priority: High (Core functionality)**  

Scenario: You notice a problem with a plant and want to understand what is wrong.  
Action: Upload an image using the scanner and view the result.  
Success: A prediction is displayed and you understand what it means.  
Target Time: < 45 seconds  

---

**Task 4: Interact with the community blog**  
Persona: [Azibo](Personas#azibo-farmer) / [Dr. Emily Carter](Personas#dr-emily-carter-researcher) 
**Priority: Medium (Supporting feature)**  

Scenario: You want to share a farming issue or respond to another user.  
Action: Create a post or reply to an existing post.  
Success: Your post or response appears in the feed.  
Target Time: < 1 minute  

---

**Task 5: Filter posts by user type**  
Persona: [Enzokuhle](Personas#enzokuhle-farmer) (Farmer) 
**Priority: Medium (Usability feature)**  

Scenario: You prefer advice from researchers rather than other farmers.  
Action: Use the filter to view only researcher posts.  
Success: The feed updates and only shows researcher posts.  
Target Time: < 10 seconds  

---

**Task 6: Export data from researcher dashboard**  
Persona: [Dr. Wei Chen](Personas#dr-wei-chen-researcher) (Researcher)
**Priority: High (critical for researchers)**  

Scenario: You want to use system data for further analysis.  
Action: Export the dataset from the dashboard.  
Success: A file is downloaded successfully.  
Target Time: < 20 seconds  

---

## Link to Testing

Testing was prioritised based on these tasks. Core tasks such as authentication,
dashboard data retrieval, and export functionality were tested in detail, as
failures in these areas would prevent users from completing key actions.

Tasks that involved additional logic, such as filtering and export, were also
tested to ensure correct validation and handling of edge cases.

Blog interaction was tested with both automated tests covering post creation,
likes, and comments, and with UX Task 4 involving [P1](Testing#participants),
[P3](Testing#participants), [P4](Testing#participants), and
[P5](Testing#participants). It was treated as medium priority because failures
in the blog do not prevent farmers from accessing crop health information, which
is the core function of the system.

-----

## Evolution of Job Stories

Job stories and feature priorities changed at several points during the project
as we learned more about what users actually needed. This section documents the
key changes and the reasoning behind them.

---

### Sprint 1: Initial Requirements (COIL Phase, Weeks 1-2)

During the COIL workshops with University of Fort students in South Africa
our initial job stories were broad and focused on data display rather than user
action. The farmer dashboard job story was originally written as:

> "When I log in, I want to see my sensor readings."

After the COIL sessions, we refined this significantly based on feedback from
the workshops and further development of our personas. The story became:

> "When I log into my dashboard, I want to quickly see the health of my crops,
> so I can understand if something needs attention immediately."

This shift from data display to actionable understanding changed how the entire
farmer dashboard was designed. Instead of showing raw sensor values, we moved
to colour-coded status indicators with plain-language alerts. This decision is
documented in the [Design Decisions](Design-Decisions#13-colour-coded-status-indicators)
page.

---

### Sprint 2: Scanner Feature Evolution

The ML scanner was initially scoped to return a prediction label only, for
example "disease detected". During development we realised that returning a
bare label without context would not serve [Enzokuhle](Personas#enzokuhle-farmer)
or [Azibo](Personas#azibo-farmer) as they needed to know how confident the system
was before taking action that could cost them time or money.

The job story was updated from:

> "When I see something wrong with a plant, I want to upload an image and get
> an instant prediction."

To:

> "When I see something wrong with a plant, I want to upload an image and get
> an instant prediction, so I can take action quickly, and I want to understand
> the reasoning behind the result."

This led to adding the confidence score and plain-language explanation fields
to every scan result. The job story change also directly influenced the
`scan_results` database schema, which was extended to include `confidence` and
`reason` fields. This is documented in the
[Design Decisions](Design-Decisions#17-ml-scanner-with-confidence-score-and-explanation)
page.

---

### Sprint 2: Farmer Dashboard Split

Initially the farmer dashboard had a single view. During development it became
clear that [Enzokuhle](Personas#enzokuhle-farmer) and [Azibo](Personas#azibo-farmer)
had different needs even within the farmer group. Enzokuhle has an agricultural
science background and can handle slightly more detail, while Azibo needs the
simplest possible interface.

This was confirmed during Phase 1 UX testing when
[P1](Testing#t2-view-dashboard) rated the dashboard 2 out of 5 and said
"not sure what that means", and [P4](Testing#t2-view-dashboard) spent over a
minute trying to find the health indicators. As a result the farmer dashboard
job story was split into two:

- A Quick View job story for users like Azibo who need an instant answer
- A Detailed View job story for users like Enzokuhle who want slightly more
  context before making a decision

This split is documented in the
[Design Decisions](Design-Decisions#12-role-based-dashboard-separation) page.

---

### Sprint 3: Blog Filter Added

The blog filter feature was not in the original scope. It was added mid-project
after reviewing [Enzokuhle's](Personas#enzokuhle-farmer) persona more carefully.
Her persona described a preference for researcher-backed advice over general
community posts, which led to a new job story:

> "When I browse the blog, I want to filter between farmer and researcher posts,
> so I can focus on the information I trust most."

This was added to the backlog as a medium-priority item and implemented in
Sprint 3. It was treated as medium priority because it improves the experience
for farmers who distrust unverified advice, but does not affect core
functionality. This is documented in the
[Design Decisions](Design-Decisions#15-community-blog-with-role-filter) page.

---

### Sprint 3: Post-Testing Refinements

UX testing in Phase 1 led directly to several job story refinements:

[P1](Testing#participants) struggled to interpret the dashboard status without
text labels, which confirmed that the job story "receive simple explanations
instead of complex data" needed a stronger acceptance criterion — colour alone
was not sufficient. Text labels were added to all status indicators as a result.

[P2](Testing#participants) spent 27 seconds looking for the export button and
rated the task 3 out of 5. This confirmed that the researcher export job story
needed a more prominent UI placement, not just functional implementation. The
export button was moved to the top of the Data Tables page after this feedback.

[P5](Testing#participants) entered their birth date instead of the connection
end date during registration, which showed the registration job story needed
a clearer field label. A helper text "Access expiry date, must be a future date"
was added to address this.

Full Phase 1 and Phase 2 testing results are documented in the
[Testing](Testing) page.