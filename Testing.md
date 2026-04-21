# Testing

## 1. Testing Approach

Our testing was based on the personas and job stories we developed earlier, to ensure the system meets real user needs rather than just technical requirements.

We created a set of scenario-based tasks from key job stories and asked users to complete them, allowing us to evaluate how easy the system is to use (UX testing). This helped us understand whether users could complete important actions such as viewing crop health, using the scanner, and interacting with the community features.

In addition to this, we carried out functional and integration testing to check that the system behaves correctly and that different components, such as the frontend, backend, and APIs, work together as expected.

Overall, this combined approach allowed us to test both usability and system functionality, giving a more complete evaluation of the application.

---
## 2. Participants   

We conducted usability testing with a small group of participants to evaluate how well the system supports different user needs. Participants were selected to represent the key personas identified in the project.

### Participants

| ID | Role                     | Description                                      | Accessibility Considerations                      |
|----|--------------------------|--------------------------------------------------|--------------------------------------------------|
| P1 | Farmer                   | Familiar with farming tasks, basic tech skills   | None                                             |
| P2 | Farmer                   | limited technical experience         | Prefers simple UI and clear text                 |
| P3 | Researcher               | Experienced with data analysis tools             | None                                             |
| P4 | Researcher               | Familiar with visualisations and datasets        | None                                             |
| P5 | Public User              | Non-technical user exploring crop conditions     | Colour vision deficiency (tested colour contrast and readability) |                               |
| P6 | Farmer (Accessibility)   | User with limited motor control                  | Tested keyboard-only navigation                  |
| P7 | Researcher (Accessibility) | User using assistive technology                | Tested screen reader (voiceover) support         |
---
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
- Matrix

### 4. Functional & System Testing
- Test cases
- Test files

### 5. Accessibility Considerations   ← NEW

### 6. Summary
Actual result: