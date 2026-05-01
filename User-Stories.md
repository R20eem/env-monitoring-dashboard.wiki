Each job story follows the format: **When I [situation], I want to [motivation], so I can [outcome]**.
## Farmer Dashboard (Core Features)

1. **Field health overview** *(Enzokuhle & Azibo – Farmers)*  
   **When I** log into my dashboard, **I want to** quickly see the health of my crops, **so I can** understand if something needs attention immediately.

2. **Identify risk from trends** *(Enzokuhle – Farmer)*  
   **When I** notice changes in temperature, humidity, or pest levels, **I want to** understand how they affect my crops, **so I can** prevent disease early.

3. **Use ML scanner** *(Enzokuhle & Azibo – Farmers)*  
   **When I** see something wrong with a plant, **I want to** upload an image and get an instant prediction, **so I can** take action quickly.

4. **Track scan history** *(Enzokuhle & Azibo – Farmers)*  
   **When I** check previous scans, **I want to** see patterns over time, **so I can** understand if issues are getting worse or improving.

5. **Get simple explanations** *(Azibo – Farmer)*  
   **When I** view my dashboard, **I want to** receive simple explanations instead of complex data, **so I can** understand what is happening without technical knowledge.


## Researcher Dashboard (Advanced Features)

6. **Analyse environmental and farm data together** *(Dr. Emily Carter – Researcher)*  
   **When I** explore the dashboard, **I want to** see NASA data alongside farm sensor data, **so I can** identify meaningful patterns.

7. **Explore correlations** *(Dr. Emily Carter & Dr. Wei Chen – Researchers)*  
   **When I** analyse crop conditions, **I want to** view correlations between variables (e.g., humidity, pests), **so I can** validate research hypotheses.

8. **Use advanced visualisation tools** *(Dr. Emily Carter & Dr. Wei Chen – Researchers)*  
   **When I** study behaviour over time, **I want to** use advanced visualisations, **so I can** detect trends not visible in basic charts.

9. **Export data** *(Dr. Wei Chen – Researcher)*  
   **When I** complete my analysis, **I want to** export structured datasets, **so I can** use them in external research or publications.


## Community Blog

10. **Use the community to exchange knowledge** *(Enzokuhle & Azibo – Farmers; Dr. Emily Carter & Dr. Wei Chen – Researchers)*  
    **When I** use the community blog, **I want to** share questions, experiences, or advice with other users, **so I can** learn from others and improve my decisions.

11. **Share field experience** *(Azibo – Farmer)*  
    **When I** face an issue on my farm, **I want to** post it in the community, **so I can** ask for support and compare my situation with others.

12. **Respond with expert insight** *(Dr. Emily Carter – Researcher)*  
    **When I** see a farmer’s post, **I want to** respond with research-based advice, **so I can** support real-world farming decisions.

13. **Filter posts by user type** *(Enzokuhle – Farmer)*  
    **When I** browse the blog, **I want to** filter between farmer and researcher posts, **so I can** focus on the information I trust most.


## Cross-System Value

14. **Connect research with reality** *(Dr. Emily Carter & Dr. Wei Chen – Researchers)*  
    **When I** conduct research, **I want to** interact with farmers, **so I can** validate my findings in real-world conditions.

15. **Understand environmental conditions across monitored sites** *(Dr. Emily Carter – Researcher)*  
    **When I** analyse data from different monitored sites, **I want to** understand climate and disease risk, **so I can** make informed decisions.


## Public User

16. **Check regional crop conditions (no login)** *(Omphile – Public User)*  
    **When I** want to source produce, **I want to** see environmental conditions and disease risk, **so I can** choose reliable suppliers.


## Authentication

17. **Register an account** *(Enzokuhle & Azibo – Farmers; Dr. Emily Carter & Dr. Wei Chen – Researchers)*  
    **When I** start using the system for the first time, **I want to** create an account and select my role (farmer or researcher), **so I can** access features relevant to my needs.

18. **Log into my account** *(Enzokuhle & Azibo – Farmers; Dr. Emily Carter & Dr. Wei Chen – Researchers)*  
    **When I** return to the system, **I want to** log into my account securely, **so I can** access my personalised dashboard, data, and tools.
--------------
## Task Prioritisation 

The following tasks were prioritised based on their importance to core system functionality and were used to guide testing.

---

**Task 1: Register and log into the system**  
Persona: Enzokuhle / Dr. Emily Carter  
**Priority: High (Core functionality)**  

Scenario: You are a new user who wants to start using the system.  
Action: Create an account, select your role, and log in.  
Success: You are able to access your dashboard without errors.  
Target Time: < 1 minute  

---

**Task 2: View dashboard and understand crop health**  
Persona: Azibo (Farmer)  
**Priority: High (Core functionality)**  

Scenario: You want to quickly check the condition of your crops.  
Action: Open the dashboard and review the health indicators and alerts.  
Success: You can identify whether crops are healthy or at risk.  
Target Time: < 30 seconds  

---

**Task 3: Use the ML scanner**  
Persona: Enzokuhle (Farmer)  
**Priority: High (Core functionality)**  

Scenario: You notice a problem with a plant and want to understand what is wrong.  
Action: Upload an image using the scanner and view the result.  
Success: A prediction is displayed and you understand what it means.  
Target Time: < 45 seconds  

---

**Task 4: Interact with the community blog**  
Persona: Azibo / Dr. Emily Carter  
**Priority: Medium (Supporting feature)**  

Scenario: You want to share a farming issue or respond to another user.  
Action: Create a post or reply to an existing post.  
Success: Your post or response appears in the feed.  
Target Time: < 1 minute  

---

**Task 5: Filter posts by user type**  
Persona: Enzokuhle (Farmer)  
**Priority: Medium (Usability feature)**  

Scenario: You prefer advice from researchers rather than other farmers.  
Action: Use the filter to view only researcher posts.  
Success: The feed updates and only shows researcher posts.  
Target Time: < 10 seconds  

---

**Task 6: Export data from researcher dashboard**  
Persona: Dr. Wei Chen (Researcher)  
**Priority: High (critical for researchers)**  

Scenario: You want to use system data for further analysis.  
Action: Export the dataset from the dashboard.  
Success: A file is downloaded successfully.  
Target Time: < 20 seconds  

---

## Link to Testing

Testing was prioritised based on these tasks. Core tasks such as authentication, dashboard data retrieval, and export functionality were tested in detail, as failures in these areas would prevent users from completing key actions.

Tasks that involved additional logic, such as filtering and export, were also tested to ensure correct validation and handling of edge cases.

Less critical features, such as blog interaction, were tested more lightly, as they do not directly impact core system functionality.

## Evolution of Job Stories

Some job stories were refined during development as we gained a better understanding of user needs.

For example, the farmer dashboard job story was initially focused on displaying data, but was later updated to emphasise quick understanding and decision-making. This led to the use of simplified layouts and colour-coded alerts.

Similarly, the scanner feature was expanded to include confidence values and explanations, as early versions only returned predictions without context.

These changes show how the job stories evolved throughout the project and directly influenced system improvements.