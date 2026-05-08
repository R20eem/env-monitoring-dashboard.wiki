# Testing

## 1. Testing Approach

Our testing was based on the personas and job stories we developed earlier, to ensure the system meets real user needs rather than just technical requirements.

We created a set of scenario-based tasks from key job stories and asked users to complete them, allowing us to evaluate how easy the system is to use (UX testing). This helped us understand whether users could complete important actions such as viewing crop health, using the scanner, and interacting with the community features.

In addition to this, we carried out functional and integration testing to check that the system behaves correctly and that different components, such as the frontend, backend, and APIs, work together as expected.

Overall, this combined approach allowed us to test both usability and system functionality, giving a more complete evaluation of the application.

---
## 2. Participants   
---

We conducted usability testing with a small group of participants to evaluate how well the system supports different user needs. Participants were selected to represent the key personas identified in the project.
### Consent Script (They Read Verbatim)

**Introduction**:
"Thank you for participating in our Software engineering project. This will take about 15 minutes. I'm testing my task management interface, not you. There are no right or wrong answers."

**Rights**:
- [ ] "Your participation is voluntary. You can stop at any time without giving a reason."
- [ ] "Your data will be anonymous. I'll use a code (like P1) instead of your name."
- [ ] "I may take screenshots and notes. I'll remove any identifying information."
- [ ] "Do you consent to participate?" [Wait for verbal yes]

**Recorded consent timestamp**:
[P1 consented 24/04/2026 12:40"], [P2 consented 24/04/2026 13:10"], [P3 consented 01/04/2026 23:14"], [P4 consented 02/04/2026 00:10"], [P5 consented 02/04/2026 00:45"], [P6 consented 02/04/2026 01:10"]

---

### Participants

Testing was conducted in two phases to evaluate and improve the system.

**Phase 1 (Initial Testing):**  
Participants P1–P6 completed tasks based on their roles to identify usability and accessibility issues. This phase focused on observing how different types of users interacted with the system, including farmers, researchers, public users, and accessibility-focused users.

**Phase 2 (Post-Improvement Testing):**  
After making improvements based on findings from Phase 1, selected tasks were re-tested to evaluate whether usability and accessibility had improved. This phase focused particularly on areas where users previously experienced difficulty.

The same participant groups were used to ensure consistency and allow comparison between the two phases.

| ID | Role | Description | Accessibility Considerations | Test Phase |
|----|------|------------|------------------------------|------------|
| P1 | Farmer | Limited technical experience | Prefers simple UI and clear text | Phase 1|
| P2 | Researcher | not experienced with data analysis tools | None | Phase 1 |
| P3 | farmer | Limited technical experience | None | Phase 1 |
| P4 | farmer| Has some technical experience | None | phase 1 |
| P5 | Researcher | Experienced with data analysis tools | None | Phase 1 |
| P6 | Farmer| Has some technical experience | Colour vision deficiency (tested colour contrast and readability) | Phase 1 |



## 3. UX Testing (Persona-Based)

### Testing Tasks 

The following tasks were created based on key job stories and tested using different personas to evaluate usability.

---

### Task 1: Register and log into the system  
**Persona:** Enzokuhle / Dr. Emily Carter  

- **Scenario:** You are a new user who wants to start using the system.  
- **Action:** Create an account, select your role, and log in.  
- **Success:** You are able to access your dashboard without errors.  
- **Target Time:** < 1 minute  

---

### Task 2: View dashboard and understand crop health  
**Persona:** Azibo (Farmer)  

- **Scenario:** You want to quickly check the condition of your crops.  
- **Action:** Open the dashboard and review the health indicators and alerts.  
- **Success:** You can identify whether crops are healthy or at risk.  
- **Target Time:** < 30 seconds  

---

### Task 3: Use the ML scanner  
**Persona:** Enzokuhle (Farmer)  

- **Scenario:** You notice a problem with a plant and want to understand what is wrong.  
- **Action:** Upload an image using the scanner and view the result.  
- **Success:** A prediction is displayed and you understand what it means.  
- **Target Time:** < 45 seconds  

---

### Task 4: Interact with the community blog  
**Persona:** Azibo / Dr. Emily Carter  

- **Scenario:** You want to share a farming issue or respond to another user.  
- **Action:** Create a post or reply to an existing post.  
- **Success:** Your post or response appears in the feed.  
- **Target Time:** < 1 minute  

---

### Task 5: Filter posts by user type  
**Persona:** Enzokuhle (Farmer)  

- **Scenario:** You prefer advice from researchers rather than other farmers.  
- **Action:** Use the filter to view only researcher posts.  
- **Success:** The feed updates and only shows researcher posts.  
- **Target Time:** < 10 seconds  

---

### Task 6: Export data from researcher dashboard  
**Persona:** Dr. Wei Chen (Researcher)  

- **Scenario:** You want to use system data for further analysis.  
- **Action:** Export the dataset from the dashboard.  
- **Success:** A file is downloaded successfully.  
- **Target Time:** < 20 seconds  
---
** NOTE! put ✔ for task you tested with your particpent**
### UX Testing Matrix

### UX Testing Matrix

| Task | P1 | P2 | P3 | P4 | P5 | P6 | P7 |
|------|----|----|----|----|----|----|----|
| **T1: Register & Login** | ✔ | - | - | ✔ | ✔ | ✔ | - |
| **T2: View Dashboard** | ✔ | - | - | ✔ | - | ✔ | - |
| **T3: ML Scanner** | ✔ | - | ✔ | ✔ | - | ✔ | - |
| **T4: Community Interaction** | ✔ | - | - | ✔ | ✔ | ✔ | - |
| **T5: Filter Posts** | ✔ | ✔ | - | - | ✔ | ✔ | - |
| **T6: Export Data** | - | ✔ | - | - | ✔ | - | - |

---

### Column Explanation

- **Task**: The task being tested (e.g. login, dashboard, scanner)  
- **Participant**: The participant ID (P1–P7)  
- **Success (✔/✖)**: Whether the participant completed the task successfully  
- **Time (s)**: Time taken to complete the task in seconds
- **Rating (1–5)**: How easy the participant found the task  
  - 1 = Very difficult  
  - 3 = Neutral  
  - 5 = Very easy  
- **Comments**: What the participant said (short quotes or feedback)  
- **Issues Observed**: Problems noticed during the task (e.g. confusion, navigation issues)
**NOTE:** If a participant did not complete a specific task, remove their row from that task’s table. Do not leave empty rows.
## UX Testing Matrix **PHASE 1**

### T1.1: Register

| Participant | Success (✔/✖) | Time (s) | Rating (1–5) | Comments | Issues Observed |
|------------|--------------|----------|--------------|----------|-----------------|
| P1 | ✔ |  1:07 | 3 | "Password should appear after I type it" | Participant struggled to track what they had typed, which increased completion time. |
| P4 | ✔ | 55s | 3 | - | had the same issue as P1, making the password appear seems like a must |
| P5 | ✔ | 36s | 5 | "What does the connection date mean?" | Participant entered incorrect data (birth date instead of organisation date), indicating unclear field meaning |
| P6 | ✔ | 40s | 5 | - | - |


### T1.2 Login

| Participant | Success (✔/✖) | Time (s) | Rating (1–5) | Comments | Issues Observed |
|------------|--------------|----------|--------------|----------|-----------------|
| P1 | ✔ | 1:07 | 4 | "Password should appear after I type it" | Most of the time was spent entering the password, as participants were unsure what they had already typed. |
| P4 | ✔ | 16s | 5 | No comments | No issue |
| P5 | ✔ | 13s | 5 | No comments | No issue |
| P6 | ✔ | 10s | No comments | No issue |

---

### T2: View Dashboard

| Participant | Success (✔/✖) | Time (s) | Rating (1–5) | Comments | Issues Observed |
|------------|--------------|----------|--------------|----------|-----------------|
| P1 | ✔ | 55s | 2 | "not sure what that means.  it's red so i guess it's bad, right?" | They were unsure what the crop health indicated. Although they recognised that red suggests something negative, this highlights the need for a clearer and more intuitive UI |
| P4 | ✔ | 1:15 | 4 | no comments | Focused on scan results instead of dashboard could be a layout issue. |
| P6 | ✔ | 34.3s | 5 | “Use clearer colours like green for healthy and red for disease.” | - |


---

### T3: Use ML Scanner

| Participant | Success (✔/✖) | Time (s) | Rating (1–5) | Comments | Issues Observed |
|------------|--------------|----------|--------------|----------|-----------------|
| P1 | ✔ | 10s | 5 | - | - |
| P3 | ✔ | 16.93s | 5 | - | - |
| P4 | ✔ | 43s | 5 | “Change the site ID field to clearer text, as I did not know what to enter since I did not provide a site ID during registration.” | No issues |
| P6 | ✔ | 24s | 5 | - | - |



---

### T4: Community Interaction

| Participant | Success (✔/✖) | Time (s) | Rating (1–5) | Comments | Issues Observed |
|------------|--------------|----------|--------------|----------|-----------------|
| P1 | ✔ | 27s | 5 | - | - |
| P4 | ✔ | 44s | 5 | “It would be useful to upload images in posts.” | - |
| P5 | ✔ | 25.79s | 5 | - | - |
| P6 | ✔ | 33.52s | 5 | - | - |


---

### T5: Filter Posts

| Participant | Success (✔/✖) | Time (s) | Rating (1–5) | Comments | Issues Observed |
|------------|--------------|----------|--------------|----------|-----------------|
| P1 | ✔ | 3s | 5 | - | - |
| P2 | ✔ | 2.4 | 5 | - | - |
| P4 | ✔ | 2.58s | 5 | - | - |
| P5 | ✔ | 2s | 5 | - | - |
| P6 | ✔ | 2.7s | 5 | - | - |


---

### T6: Export Data

| Participant | Success (✔/✖) | Time (s) | Rating (1–5) | Comments | Issues Observed |
|------------|--------------|----------|--------------|----------|-----------------|
| P2 | ✔ | 27s | 3 | "Button should be more obvious" | The participant moved down the dashboard to find the export button, even though it’s usually expected to be at the top. This might mean the button isn’t very noticeable, so it could be made more visible or clearer. |
| P5 | ✔ | 6.71s | 5 | - | - |


---

## Findings Table (Based on UX Testing)

### How to Fill This Table

- **Finding**: A clear issue or positive observation (e.g. “ML scanner unclear”, “Dashboard easy to use”)  
- **Related Task**: Link the finding to one of your tasks (T1–T6)  
- **Persona(s) Affected**: Which users experienced this (farmers, researchers, accessibility users)  
- **Data Source**: Where the evidence comes from (UX matrix, comments, observations)  
- **Observation (Evidence)**: What users actually did or said (short note or quote)  
- **Impact (1–5)**: How serious the issue is (5 = very important)  
- **Inclusion (1–5)**: How many users were affected (5 = many users)  
- **Effort (1–5)**: How hard it is to fix (5 = very difficult)  
- **Priority**: (Impact + Inclusion) - Effort  


## Findings Table (Based on UX Testing)

| Finding | Related Task | Persona(s) Affected | Data Source | Observation (Evidence) | Impact (1–5) | Inclusion (1–5) | Effort (1–5) | Priority |
|--------|--------------|---------------------|-------------|------------------------|--------------|-----------------|--------------|----------|
| Password visibility issue | T1: Register/Login | All users (P1, P4) | UX Matrix + Comments | “Password should appear after I type it” | 4 | 4 | 2 | 6 |
| Connection date unclear | T1: Register | Researchers (P5) | UX Matrix + Comments | User entered birth date instead of organisation date | 3 | 2 | 2 | 3 |
| Dashboard meaning unclear | T2: Dashboard | Farmers (P1) | UX Matrix + Comments | “Not sure what that means, it’s red so I guess it’s bad” | 5 | 3 | 3 | 5 |
| Dashboard layout confusion | T2: Dashboard | Farmers (P4) | UX Matrix + Observation | User focused on scan results instead of dashboard | 3 | 2 | 2 | 3 |
| Colour clarity issue | T2: Dashboard | Farmers (P6) | UX Matrix + Comments | Suggested clearer colours (green = healthy, red = disease) | 4 | 3 | 2 | 5 |
| Site ID input unclear | T3: ML Scanner | Farmers (P4) | UX Matrix + Comments | User unsure what to enter for site ID | 3 | 2 | 2 | 3 |
| Missing image upload in blog | T4: Community | Farmers & Researchers (P4) | UX Matrix + Comments | Suggested adding image upload feature | 3 | 2 | 3 | 2 |
| Export button not visible | T6: Export Data | Researchers (P2) | UX Matrix + Comments | “Button should be more obvious” | 4 | 2 | 2 | 4 |

-------

### Top Priorities for Improvement

1. Improve dashboard clarity (labels + status explanation)  
2. Add clearer colour indicators for crop health  
3. Improve password visibility in authentication  
4. Make export button more visible and easier to find  
5. Clarify input fields (e.g. site ID, connection date)  

---

## Improvements Implemented After Phase 1 Testing

The following improvements were made directly in response to findings from 
Phase 1 UX testing. Each one is linked to a specific finding in the findings 
table above and documented in more detail on the 
[Design Decisions](Design-Decisions) page.

---

### 1. Dashboard Card Redesign
**Finding addressed:** Dashboard meaning unclear (Priority 5) + Colour clarity issue (Priority 5)
**Participants affected:** [P1](Testing#participants), [P6](Testing#participants)

The original dashboard showed numerical scores (e.g. 74/100) with plain "Attention" 
labels and technical descriptions. [P1](Testing#participants) had to scroll down 
the page to find other visuals before understanding what the status meant, and 
[P6](Testing#participants) flagged that colours needed to be more distinct.

We redesigned the cards to show plain-language status badges ("Needs Attention", 
"Act Now"), crop icons, simple explanations, and a direct "What to do" instruction. 
Text labels were added alongside all colour indicators so the meaning is never 
conveyed by colour alone.

| Before | After |
|---|---|
| <img width="400" alt="farmer-dash-before" src="https://github.com/user-attachments/assets/f7fdeb75-f84c-4386-914b-0dcf0f3b4eea" /> | <img width="400" alt="farmer-dash-after" src="https://github.com/user-attachments/assets/51029721-f868-4df8-acaf-36b1e93ef6f9" /> |

Full rationale in [Design Decisions — Colour-Coded Status Indicators](Design-Decisions#12-colour-coded-status-indicators).

---

### 2. Password Visibility Toggle and Connection Date Clarification
**Finding addressed:** Password visibility issue (Priority 6) + Connection date unclear (Priority 3)
**Participants affected:** [P1](Testing#participants), [P4](Testing#participants), [P5](Testing#participants)

[P1](Testing#participants) and [P4](Testing#participants) both struggled to 
complete the login task because they could not see what they were typing in the 
password field. [P5](Testing#participants) entered their birth date instead of 
their organisation access expiry date because the field label was not clear enough.

We added a show/hide toggle to the password field on both login and registration 
pages, and added helper text below the connection date field reading 
"Access expiry date, must be a future date".

| Login Before | Login After |
|---|---|
| <img width="350" alt="farmer-login-before" src="https://github.com/user-attachments/assets/52034c42-6699-4e88-b3b3-af28824b769b" /> | <img width="350" alt="farmer-login-after" src="https://github.com/user-attachments/assets/2da5b143-9b51-404a-8f50-cccc155cdbaa" /> |

| Register Before | Register After |
|---|---|
| <img width="350" alt="register-before" src="https://github.com/user-attachments/assets/50b75fab-366d-4fed-87f9-95443f75267b" /> | <img width="350" alt="register-after" src="https://github.com/user-attachments/assets/64ed566e-e567-455e-b082-aa22d4e219dc" /> |

Full rationale in [Design Decisions — Password Visibility Toggle](Design-Decisions#19-password-visibility-toggle-and-input-field-clarity).

---

### 3. Export Button Moved to Data Tables Page
**Finding addressed:** Export button not visible (Priority 4)
**Participants affected:** [P2](Testing#participants)

[P2](Testing#participants) spent 27 seconds searching for the export button 
and rated the task 3 out of 5, saying "the button should be more obvious." 
The button was previously positioned in the top right corner of the overview 
page alongside other navigation buttons, making it easy to miss.

We moved the export feature to the top of the Data Tables page and gave it a 
dedicated bar with site filters, status filters, and date range pickers alongside 
a clearly labelled green "Download CSV" button.

| Before | After |
|---|---|
| <img width="400" alt="before-export-overview" src="https://github.com/user-attachments/assets/6ccf7a81-0ab3-44e7-adb1-77b903a05eaa" /> | <img width="400" alt="after-export-overview" src="https://github.com/user-attachments/assets/0c4a9e34-b99d-416f-b089-e152ec6f8922" /> |

| Data Tables Before | Data Tables After |
|---|---|
| <img width="400" alt="before-export-data-tables" src="https://github.com/user-attachments/assets/25beb92b-6125-493b-b8e9-6dab1fc19594" /> | <img width="400" alt="after-export-data-tables" src="https://github.com/user-attachments/assets/4a0b1313-015f-4c0f-ba9f-afd22d40a51a" /> |

Full rationale in [Design Decisions — Export Button Placement](Design-Decisions#110-export-button-placement-and-visibility).



---


## UX Testing Matrix **PHASE 2, Post-improvments**

### T1: Register

| Participant | Success (✔/✖) | Time (s) | Rating (1–5) | Comments | Issues Observed |
|------------|--------------|----------|--------------|----------|-----------------|
| P1 | ✔ | 66.9s | 5 | Everything was good but the user was slow in typing | - |
| P2 | ✔ | 34.23s | 5 | -  | - |

---
### T2: Login

| Participant | Success (✔/✖) | Time (s) | Rating (1–5) | Comments | Issues Observed |
|------------|--------------|----------|--------------|----------|-----------------|
| P1 | ✔ | 27.3s | 4 | - | - |
| P2 | ✔ | 19.79 | 5 | - | - |


### T3: View Dashboard

| Participant | Success (✔/✖) | Time (s) | Rating (1–5) | Comments | Issues Observed |
|------------|--------------|----------|--------------|----------|-----------------|
| P1 | ✔ | 5.2s | 5 | User mention it is clear how to view the dashboard | - |
| P2 | ✔ | 9.1s | 4 | - | - |
| P3 | ✔ | 7.05s | 4 | - | - |

---

### T4: Community Interaction

| Participant | Success (✔/✖) | Time (s) | Rating (1–5) | Comments | Issues Observed |
|------------|--------------|----------|--------------|----------|-----------------|
| P1 | ✔ | 27s | 3 |  | user did not notice but nav bar in researcher page shows the farmers pages  |
| P2 | ✔  | 26s | 5 | - |  |

---

### T5: Filter Posts

| Participant | Success (✔/✖) | Time (s) | Rating (1–5) | Comments | Issues Observed |
|------------|--------------|----------|--------------|----------|-----------------|
| P1 | ✔ | 1.86s | 5 | user comment"one of the esaist task" | - |
| P2 | ✔ | 2.33s | 5 | - | - |
---

### T6: Export Data

| Participant | Success (✔/✖) | Time (s) | Rating (1–5) | Comments | Issues Observed |
|------------|--------------|----------|--------------|----------|-----------------|
| P3 | ✔ | 5.75s | 5 | - | - |
| P4 | ✔ | 5.26 | 5 | - | - |

---
### T7: Use ML Scanner

| Participant | Success (✔/✖) | Time (s) | Rating (1–5) | Comments | Issues Observed |
|------------|--------------|----------|--------------|----------|-----------------|
| P1 | ✔ | 17.52s | 5 | - | - |
| P2 | ✔ | 14.78s | 5 | - | - |

---


## UX Testing Phase 2 — Summary

Phase 2 testing was carried out after implementing the improvements identified 
in Phase 1. Overall the results showed a clear improvement across all tasks. 
Registration time dropped significantly for P1 from over a minute to 66.9 
seconds, and login improved from 1:07 to 27.3 seconds, directly reflecting 
the impact of the password visibility toggle. The dashboard task was completed 
in under 10 seconds by all three participants and rated 4 or 5 out of 5, 
compared to P1's rating of 2 out of 5 in Phase 1. The scanner task improved 
from 10 to 43 seconds in Phase 1 to 14 to 17 seconds in Phase 2, and the 
export task dropped from 27 seconds to under 6 seconds following the button 
relocation. The only issue observed was that the researcher navigation bar 
showed farmer page links, which was noted for a future fix. Filter posts 
remained the fastest task with P1 completing it in 1.86 seconds and commenting 
it was "one of the easiest tasks".


---

## 4.5 Authentication Testing

We tested the authentication part of the system using automated tests written with **pytest**. The goal was to check that both farmers and researchers can register and log in properly, and that protected routes only work when a valid token is provided.

In total, **34 authentication tests were run and all passed successfully**.

### Test File Structure

The tests were organised inside the backend `tests` folder like this:

tests/  
└── auth/  
  ├── test_farmer_auth.py  
  ├── test_researcher_auth.py  
  ├── test_me_router.py  
  └── test_token_endpoint.py  

Each file focuses on a specific part of authentication, which made it easier to keep the tests organised.

### What was tested

We tested the main authentication features, including:

- Farmer registration and login  
- Researcher registration and login (including organisation code)  
- Password rules (uppercase, lowercase, number, special character)  
- Preventing duplicate accounts  
- Handling incorrect login details  
- Researcher-specific checks like expired organisation access  
- Token generation and validation  
- Access to protected routes like `/auth/me`  

### Edge cases

- Invalid email formats  
- Weak passwords  
- Missing or incorrect organisation codes  
- Expired researcher accounts  
- Missing or invalid tokens  
- Trying to access protected routes without permission  

These tests helped make sure the system does not allow invalid actions and gives the correct error messages.

### Results

All tests passed:
<img width="1196" height="373" alt="Pytest results showing all 34 authentication tests passed with minor warnings" src="https://github.com/user-attachments/assets/94930e6b-26bd-410f-ba3c-fdadd82d07d5" />

- **34 tests passed**  
- No major issues were found  
- Some warnings appeared from external libraries, but they did not affect the results  

### Summary 
----
Overall, authentication worked as expected. Users could register and log in without problems, and invalid inputs were handled correctly. The system also correctly restricted access to protected routes and handled both farmer and researcher roles properly.
---
### 4.6 Scanner Testing

We tested the scanner feature using automated tests with pytest. Since the scanner uses machine learning models, we used mock data for the predictions so the tests don’t depend on the actual model files. This made the tests faster and easier to run.

In total, **16 scanner tests were run and all passed**.

### Test File Structure

tests/  
└── scanner/  
  └── test_scanner.py  

### What was tested

We tested the main parts of the scanner, including:

- uploading an image with valid data  
- handling invalid crop types  
- missing file uploads  
- authentication (making sure user is logged in)  
- making sure only farmers can use the scanner  
- getting recent scans  
- getting a user’s own scans  
- getting summary data  

#### Edge cases

- missing crop type or site id  
- invalid or missing tokens  
- wrong auth headers  
- no scans in the system  
- summary when no data exists  


### Results
<img width="1174" height="744" alt="Pytest results showing all 16 scanner tests passed with 21 warnings"  src="https://github.com/user-attachments/assets/45cf5742-05e7-4eed-8019-0682b94bf262" />
- **16 tests passed**  
- no major issues were found  
- there were some warnings from libraries but they didn’t affect the functionality of the system  

### Improvements after testing
<img width="1178" height="536" alt="Pytest results showing all 16 scanner tests passed with 13 warnings" src="https://github.com/user-attachments/assets/ba940d2f-7ddb-4821-8652-f15fe73a64aa" />

After writing and running the tests, no major issues were found in the scanner feature, as it was already working correctly.

However, a few small adjustments were made:

- updated time handling from `utcnow()` to `datetime.now(UTC)` to remove deprecation warnings  
- confirmed that validation and authentication checks were working as expected  

The testing mainly helped verify that the scanner was stable and behaved correctly under different scenarios, rather than requiring significant changes.

## 4.8 Dashboard Testing

We tested both farmer and researcher dashboards using pytest.

-tests/  
└── dashboard/  
  ├── test_farmer_dashboard.py  
  ├── test_researcher_dashboard.py

### What was tested

- farmer summary  
- latest temperature  
- researcher summary  
- data endpoint  
- export (CSV)  
- alert history  


### Edge cases

- invalid status  
- invalid dates  
- invalid severity  

### Note on Test Selection

When testing the dashboard, we followed the idea that it is not practical to test every possible case. Many endpoints use similar logic, so instead of repeating tests, we focused on a few representative ones.

For example, the latest temperature endpoint was tested as a representative case for other similar endpoints, such as humidity and rainfall. Since these endpoints follow the same structure and logic, testing one provides confidence that the others behave correctly.

This approach is supported by testing principles (GeeksforGeeks, n.d.), which state that testing should focus on important and representative cases rather than attempting exhaustive coverage.

We also prioritised endpoints with additional logic, such as filtering and export functionality, as these are more likely to contain errors.

### Improvements after testing

<img width="1100" height="730" alt="Pytest results showing all 12 dashboard tests passed with only 1 warning" src=<img width="1581" height="722"  src="https://github.com/user-attachments/assets/b6416d22-0899-45f9-ba91-0e2806e6188f" />

No major issues were found. Testing confirmed that:

- data is returned correctly  
- validation works  
- export functions correctly  

---
## 4.9 Blog Testing

We tested the blog feature using automated tests written with **pytest**. The aim was to check that users can create posts, like and unlike posts, and add comments, while also making sure the system handles errors properly and only allows authorised actions.

In total, **16 blog tests were run and all passed successfully**.

### Test File Structure

The tests were organised inside the backend `tests` folder like this:

```
tests/
└── auth/
    ├── test_farmer_auth.py
    ├── test_researcher_auth.py
    ├── test_me_router.py
    └── test_token_endpoint.py
```



Each file focuses on a different part of the blog system, which made the tests easier to manage and understand.

### What was tested

We tested the main blog features, including:

- creating a new post  
- retrieving all posts (feed)  
- retrieving a single post  
- liking and unliking posts  
- preventing duplicate likes  
- adding comments to posts  
- retrieving comments for a post  
- checking like and comment counts  

### Edge cases

- creating a post without being logged in  
- liking or commenting without a valid token  
- liking the same post more than once  
- unliking a post that hasn’t been liked  
- adding a comment to a post that does not exist  
- retrieving posts or comments that do not exist  

These tests helped make sure the system behaves correctly and does not allow invalid actions.

### Results

<img width="906" height="178" alt="Pytest results showing all 16 dashboard tests passed with 19 warning" src="https://github.com/user-attachments/assets/c8f25456-b3ef-4f8e-9330-562247855ad3" />

- **16 tests passed**  
- no major issues were found  
- a few warnings appeared from external libraries, but they did not affect the results  

### Improvements after testing

No major changes were needed after testing, as the blog feature was already working correctly.

However, testing helped confirm that:

- duplicate likes are properly prevented  
- errors are returned when interacting with invalid posts  
- authentication is correctly enforced for actions like posting, liking, and commenting  

### Summary

Overall, the blog feature worked as expected. Users were able to create posts, interact with them, and view comments without issues. The system also handled invalid inputs correctly and restricted to authenticated users only.

This shows that the blog functionality is stable and supports user interaction as intended.
-------------

## References

GeeksforGeeks (n.d.) Software Testing Principles. Available at: https://www.geeksforgeeks.org/software-testing-principles/ (Accessed: 20 April 2026).