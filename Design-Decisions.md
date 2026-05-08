# Wireframes

## Overview

Our wireframing process ran across five meetings and changed quite a bit as we 
got a better understanding of what our users actually needed. Each wireframe is 
documented below alongside the reasoning behind the decisions we made at that 
stage. Where designs changed, we have explained why and linked the decision back 
to our [personas](Personas) and [job stories](User-Stories).

---

## Gemini Reference Sketches

Before our first team meeting we used Gemini to generate some interface inspiration 
to get a feel for what an environmental monitoring dashboard could look like. This 
helped us go into the first meeting with a shared visual reference point rather 
than starting from scratch.

This was research, not a design decision. The actual design decisions started once we had developed our personas.

<img width="740" alt="Gemini inspiration reference" src="https://github.com/user-attachments/assets/64f3c69c-09fa-4b29-a169-94a056bc188a" />

We took the idea of separate dashboards for different user types and the concept 
of an alert panel as useful starting points. However the output was far too 
data heavy for farmers like [Azibo](Personas#azibo-farmer) and did not account 
for low literacy or language barriers at all. Everything needed 
to be redesigned around our actual personas.

---

## First Sketches: Farmer Dashboard, Login, and Researcher Concept

In our first meeting we agreed on three core things to build: a farmer dashboard, 
a researcher dashboard, and a community blog. We decided our immediate focus 
should be on the farmer dashboard and the community blog since these directly 
served our highest-priority personas; [Enzokuhle](Personas#enzokuhle-farmer) 
and [Azibo](Personas#azibo-farmer).

The researcher dashboard was agreed as a secondary priority because 
[Dr. Wei Chen](Personas#dr-wei-chen-researcher) and 
[Dr. Emily Carter](Personas#dr-emily-carter-researcher) had lower urgency needs 
compared to farmers who needed crop health alerts immediately.

The first sketch shows a basic farmer dashboard layout with a sidebar navigation, 
status cards, and a large content area. Below it we sketched the login page with 
role selection and a registration page. At the bottom of the same page we 
sketched the first concept for the researcher dashboard, 
with multiple view tabs (view 1, view 2, view 3...).

|<img width="470" alt="First meeting wireframe sketch" src="https://github.com/user-attachments/assets/18d35e71-91cf-4298-ba4c-8d0502aba821" />|<img width="430" height="440" alt="dasboards-wireframe" src="https://github.com/user-attachments/assets/7c3210f5-aa74-4f87-8367-bc84f94017b1" /> |



Key decisions from this sketch:

- Role selection at registration, farmer or researcher
- Sidebar navigation consistent across all pages
- Login and register as separate pages
- Researcher dashboard to have multiple advanced view tabs
- Farmer dashboard kept simple with large cards and no data tables

Compared to the Gemini reference, we removed the top navigation bar in favour 
of a sidebar and introduced role separation at login so farmers and researchers land on 
completely different interfaces.

---

## Full System Sketch: All Pages and User Flow

In our third meeting we produced more detailed sketches covering every page in 
the system including login, register, profile, dashboard, community blog, and 
about us. This was also when we made one of the most important design decisions 
of the project.

At this stage we had been planning to add a warning and alert banner to both 
the farmer and researcher dashboards. During discussion we realised this did not 
make sense for the researcher dashboard. Researchers like 
[Dr. Wei Chen](Personas#dr-wei-chen-researcher) and 
[Dr. Emily Carter](Personas#dr-emily-carter-researcher) are not physically 
present on the farm and cannot act on a real-time warning the way a farmer can. 
Their job stories are centred on historical analysis, trend comparisons, and 
data export rather than immediate intervention.

For [Enzokuhle](Personas#enzokuhle-farmer) and [Azibo](Personas#azibo-farmer) 
the warning section was essential. Both need to know immediately if something 
needs attention so they can act before crop loss occurs.

Decision: warning and alert section kept for the farmer dashboard only. The 
researcher dashboard focuses on historical data, charts, and export.

<img width="780" alt="Full system user journey wireframe" src="https://github.com/user-attachments/assets/6d09b47d-93e7-43fa-b56b-0ba670da3a8e" />

Compared to the first sketch, these layouts became much more detailed. We 
confirmed the researcher dashboard would have a prominent export button and 
multiple chart views. We also confirmed every page in the system and how they 
connected to each other.


---

## User Journey Sketche: Close to Final Implementation

In our fourth meeting we zoomed out and focused on the system as a whole, mapping 
how all the pages connected and how role-based routing would work in practice. 
We produced a detailed sketche that ended up being very close to the final 
implementation.

[Omphile](Personas#omphile-public-user) was specifically considered here. The 
public dashboard needed to be accessible without login, which is visible in the 
sketches as the entry point before sign in. This was the first time we mapped 
the full user journey visually which helped us confirm the navigation structure 
was correct and that each persona could reach what they needed in the fewest steps.


<img width="772" height="688" alt="final-wireframe-userflow" src="https://github.com/user-attachments/assets/6ddb23f7-7165-4da5-821f-a235f90a3364" />


Key decisions confirmed in these sketches:

- Public dashboard visible without login, for [Omphile](Personas#omphile-public-user)
- Role-based routing after login, farmer goes to farmer dashboard, researcher 
  goes to researcher dashboard
- Community blog accessible to both roles after login
- Profile page consistent for both roles
- About Us accessible from the sidebar

---

## Scanner and Alert Page Sketches

In our fifth meeting we focused on the ML scanner and alert pages. We followed 
the structural layout we had already agreed on but added several features that 
came directly from our personas and job stories and were not in the original 
concept.

[Enzokuhle's](Personas#enzokuhle-farmer) job story says: *"When I see something 
wrong with a plant, I want to upload an image and get an instant prediction, so 
I can take action quickly."* This made it clear that just returning a label was 
not enough. We added:

- Crop type selector, because the system uses different ML models per crop type
- Plain-language explanation, so [Azibo](Personas#azibo-farmer) could understand 
  the result without technical knowledge
- Confidence score, so farmers could judge how reliable the result was before 
  deciding whether to act
- Recent scan history, so farmers could track results over time and see if an 
  issue was getting worse, though this was not in the original sketch and was 
  added later in development after revisiting 
  [Enzokuhle's](Personas#enzokuhle-farmer) job story about tracking scan results 
  over time

The alert page was designed as a table showing date, crop type, and prediction 
result, colour coded orange for pest, red for disease, and green for healthy. 
This colour coding was carried through into the final implementation.

<img width="560" alt="Scanner and alert page wireframes" src="https://github.com/user-attachments/assets/0d13a850-514e-4391-ab5c-3c8bf315ed6e" />

The colour coding visible in this sketch was carried directly into the final system. This was one of our earliest accessibility decisions, ensuring status was communicated visually and not just through text. This directly addressed [Azibo's](Personas#azibo-farmer) low literacy needs and was later confirmed necessary by [P6's](Testing#participants) colour vision deficiency feedback during UX testing.

---

## Summary of Design Evolution

| Wireframe | Key Decision | What Changed | Persona Behind It |
|---|---|---|---|
| Gemini reference | Research only, not used as design | Too data-heavy for farmers | — |
| First sketches | Simple cards for farmers, tabs for researcher | Removed data table from farmer view | [Enzokuhle](Personas#enzokuhle-farmer), [Azibo](Personas#azibo-farmer) |
| Full system sketches | Warning section removed from researcher view | Researcher focuses on history and export | [Dr. Wei Chen](Personas#dr-wei-chen-researcher), [Dr. Emily Carter](Personas#dr-emily-carter-researcher) |
| User journey sketches | Public access confirmed | Complete flow mapped for all personas | [Omphile](Personas#omphile-public-user), all personas |
| Scanner sketches | Crop selector, confidence score, explanation, history added | Scanner grew from basic tool to full feature | [Enzokuhle](Personas#enzokuhle-farmer), [Azibo](Personas#azibo-farmer) |

For how these decisions translated into the final system and what changed after 
UX testing, see the [Design Decisions](Design-Decisions) page.

-------
## 1.1 Overview
This section documents the key design decisions made during the development of the 
Eco Leaf interface. Each decision is linked to a specific user need identified 
through our personas and job stories, and where relevant, updated based on findings 
from UX testing.

---

## 1.1 Role-Based Dashboard Separation

### Decision
We built two separate dashboard views, one for farmers and one for researchers. 
When a user registers they select their role, and that determines which dashboard 
they see when they log in.

### Rationale
This came directly from our personas. [Enzokuhle](Personas#enzokuhle-farmer) and 
[Azibo](Personas#azibo-farmer) both need quick, simple crop health updates, but 
for different reasons. Enzokuhle studied Agricultural Science at university so she 
is not completely unfamiliar with data, but her main constraint is time as she is a 
full-time teacher, and she needs answers fast, without analysing graphs. Azibo on 
the other hand has very low digital literacy and finds technology difficult to trust, 
so even basic charts can feel overwhelming for him. Neither of them needs the level 
of detail that researchers require, but Enzokuhle sits somewhere in the middle,
she can handle slightly more information than Azibo, but not the full researcher view.

[Dr. Emily Carter](Personas#dr-emily-carter-researcher) and 
[Dr. Wei Chen](Personas#dr-wei-chen-researcher) need filters, trend data, and CSV 
export to support their research. One dashboard could not serve all of these users 
without making it worse for at least one of them, so we built two separate views.

### Trade-off
Maintaining two dashboards did add extra development effort, bug fixes sometimes had to be applied to both views separately. That said, merging them into one would have meant either exposing farmers to filters and data tables they do not need, or removing the CSV export and trend analysis that researchers depend on. Neither was an acceptable trade-off given the needs of our user groups.

| Farmer Dashboard | Researcher Dachboard |
|--------|-------|
| <img width="480" alt="Farmer's Dashboard" src="https://github.com/user-attachments/assets/c4b7dcf1-f423-473d-bcc5-783b4fed07d8" /> | <img width="480" alt="Researcher's's Dashboard" src="https://github.com/user-attachments/assets/30de5668-748f-48f6-b712-85a48444b6b8" /> 






### Change After Testing
Initially the farmer dashboard had one single view. During Phase 1 UX testing, 
[P1](Testing#t2-view-dashboard) and [P4](Testing#t2-view-dashboard) both struggled 
with the graphs and data in that view P1 rated it 2 out of 5 and said 
*"not sure what that means"*, and P4 spent over a minute on the page before 
finding the health indicators. One view was clearly not working for all farmers.

So we split it into two:

- **Simple View** — clean, simple, just colour indicators and short alerts. 
  Built with [Azibo](Personas#azibo-farmer) in mind. The goal is to answer 
  "are my crops okay?" in a few seconds.
- **Detailed View** — still simple, but includes some trend data and more context 
  for farmers like [Enzokuhle](Personas#enzokuhle-farmer) who have some 
  agricultural background and want a bit more before making a decision.


Farmers Dashboard
| Before | After |
|--------|-------|
| <img width="480" alt="Dashboard with one view" src="https://github.com/user-attachments/assets/9a7507bb-9191-4c0b-9c86-f3bb1de1afa7" /> | <img width="480" alt="Dashboard with two views" src="https://github.com/user-attachments/assets/c4b7dcf1-f423-473d-bcc5-783b4fed07d8" /> 

| Simple | Detailed |
|--------|-------|
| <img width="480" alt="Dashboard with one view" src="https://github.com/user-attachments/assets/c4b7dcf1-f423-473d-bcc5-783b4fed07d8" /> | <img width="480" alt="Dashboard with two views" src="https://github.com/user-attachments/assets/21fa4a7a-2f19-48eb-8c78-29b7640cb051" /> 



Full test results are in the [Testing](Testing#t2-view-dashboard) page.

---

## 1.2 Colour-Coded Status Indicators

### Decision
We use a three-tier colour system across the dashboard green for healthy, yellow 
for warning, and red for critical. Every colour indicator also has a text label 
next to it.

### Rationale
Neither [Azibo](Personas#azibo-farmer) nor [Enzokuhle](Personas#enzokuhle-farmer) 
should have to read through numbers or technical values to know if something is 
wrong. A colour indicator lets them check the situation at a glance, which matters 
especially for Enzokuhle who is often checking between other tasks, and for Azibo 
who does not have the technical background to interpret raw data.

We also thought about the environment these farmers are actually using the app in. 
Enzokuhle and Azibo are likely standing in a field in direct sunlight, where screen 
glare makes anything low-contrast very hard to read. This is why we used bold, 
high-contrast colours and large text for all status indicators so the dashboard 
is readable outdoors, not just on a desk.

### Trade-off
Colour alone does not work for everyone. A user with colour vision deficiency would 
not be able to rely on green vs red without the text labels. We were aware of this 
from early on, which is why text labels were always part of the plan, not something 
added later as an afterthought.

### Change After Testing
This came up directly in testing. [P1](Testing#t2-view-dashboard) looked at the 
dashboard and said *"it's red so I guess it's bad, right?"* but they had to scroll 
down the dashboard to find other visuals before they could work out what the 
status actually meant. The original design showed a numerical score (74/100) 
with a plain "Attention" label and technical descriptions like "Leaf wetness 
sustained 3+ days", which was not immediately clear to a non-technical farmer. 
[P6](Testing#participants) has colour vision deficiency and also flagged that 
status needed to be more distinct.

Based on this feedback we redesigned the cards to show plain-language status 
badges ("Needs Attention", "Act Now"), crop icons, simple explanations of what 
is happening, and a direct "What to do" instruction, so farmers know exactly 
what action to take without having to interpret the data themselves. We also 
checked our colour contrast against 
[WCAG AA standards](https://www.w3.org/WAI/standards-guidelines/wcag/) to make 
sure the combinations passed the minimum contrast ratio requirements.

**Before — colour indicators only, no text labels:**  &nbsp;&nbsp;&nbsp;&nbsp; **After — text labels added following P1 and P6 feedback:**

| Before | After |
|--------|-------|
| <img width="400" alt="farmer-dash-before" src="https://github.com/user-attachments/assets/f7fdeb75-f84c-4386-914b-0dcf0f3b4eea" /> | <img width="400" alt="farmer-dash-after-with-clear-colours" src="https://github.com/user-attachments/assets/51029721-f868-4df8-acaf-36b1e93ef6f9" /> |


----

## 1.3 Plain Language and Visual Communication

### Decision
All farmer-facing screens use plain-language descriptions and visual icons. 
Raw sensor values are hidden behind simplified status labels in the farmer view. 
This applies to both the simple view and the detailed view of the farmer dashboard.

### Rationale
[Azibo](Personas#azibo-farmer) speaks Afrikaans and local languages only and 
does not understand English well. Even for [Enzokuhle](Personas#enzokuhle-farmer), 
terms like "relative humidity percentage" or "leaf wetness index" are not 
immediately useful when she needs to decide whether to act. The system translates 
these into plain descriptions like "Disease risk detected" or "Pest activity 
warning" so farmers can act without needing to understand the underlying data.

This principle was applied across both farmer views. The simple view, built 
primarily for [Azibo](Personas#azibo-farmer), shows only a status badge and a 
short one-line explanation. The detailed view, built for farmers like 
[Enzokuhle](Personas#enzokuhle-farmer) who have some agricultural background, 
includes slightly more context but still avoids raw sensor values entirely. 
In both views the language is kept plain and the focus is always on what the 
farmer should do, not on the underlying data.

This also links to our accessibility approach. Language and literacy are forms 
of accessibility that are just as important as visual accessibility, and we kept 
this in mind throughout the farmer dashboard design. This is documented further 
in the [accessibility section](Design-Decisions#24-accessibility-considerations).

### Trade-off
Simplifying data means some detail is lost in the farmer view. This was a 
deliberate choice. Farmers who want more context can ask through the blog, 
and researchers have full access to the raw data through their own dashboard. 
The two dashboards working together means no information is actually lost from 
the system, it is just shown to the right people in the right format.

### Change After Testing
This decision was reinforced during testing. [P1](Testing#t2-view-dashboard) 
struggled with the initial dashboard which showed numerical scores and technical 
descriptions. After the card redesign described in the 
[colour indicator section](Design-Decisions#12-colour-coded-status-indicators), 
plain language descriptions like "Your maize field has high humidity right now. 
This can cause disease to spread. Check your plants soon." replaced the technical 
labels. No participant raised confusion about what the alerts meant after this 
change was made.

| Before | After |
|--------|-------|
| <img width="480" alt="Dashboard with one view" src="https://github.com/user-attachments/assets/9a7507bb-9191-4c0b-9c86-f3bb1de1afa7" /> | <img width="480" alt="Dashboard with two views" src="https://github.com/user-attachments/assets/c4b7dcf1-f423-473d-bcc5-783b4fed07d8" /> |

------


## 1.4 Sidebar Navigation Structure

### Decision
A persistent left-side navigation bar with links to Dashboard, Scanner, Blog, 
and Profile was implemented for larger screens. On mobile, the navigation moves 
to the bottom of the screen.

### Rationale
This decision was directly shaped by our personas. [Azibo](Personas#azibo-farmer) 
does not use technology regularly and does not trust it easily, if the navigation 
changed between pages or felt unpredictable, that would likely confuse him and 
make the system feel unreliable. Keeping navigation always visible and in the same 
place means he never has to think about how to get around.

For [Enzokuhle](Personas#enzokuhle-farmer), speed matters. She needs to be able 
to open the app, go straight to the scanner, upload an image, and get a result 
as quickly as possible. Having the scanner always one tap away in the navigation 
bar, whether she is on desktop or mobile, reduces the time spent navigating and 
gets her to the information she needs faster.

The bottom navigation bar on mobile was chosen specifically because farmers are 
likely using the app one-handed in the field. A bottom bar is much easier to 
reach with a thumb than a sidebar, which would require stretching across the screen.

We also noticed that most popular social media apps that are widely used on mobile like Instagram and TikTok use a bottom navigation bar. If farmers like 
[Azibo](Personas#azibo-farmer) and [Enzokuhle](Personas#enzokuhle-farmer) already 
use apps like these, a bottom nav bar would feel familiar and natural to them 
without any learning curve. We felt that if it works for apps used by billions 
of people on mobile, it was likely a good pattern to follow for our use case too.

### Trade-off
Maintaining two navigation layouts sidebar for desktop and bottom bar for mobile added some extra development effort. However, a sidebar on mobile would have taken up too much screen space and been awkward to use in the field, so the 
trade-off was worth it for the improved usability on the devices our farmers 
are most likely to be using.

### Change After Testing
Although the navigation bar was not a core focus of our UX testing and no task 
was designed specifically to evaluate it, we observed during sessions that 
participants moved between pages smoothly and did not face any issues finding 
where they needed to go. No participant raised any concerns about navigation 
during any of the tasks, which gave us confidence that the layout was working 
as intended.

----



## 1.5 Community Blog with Role Filter

### Decision
We built a community blog where farmers and researchers can post, comment, and 
like each other's content. We also added a filter so users can choose to see only 
farmer posts or only researcher posts.

### Rationale
[Enzokuhle](Personas#enzokuhle-farmer) has no affordable access to agricultural 
experts. Right now she relies on guessing or her mother's advice when something 
goes wrong. The blog creates a space where researchers like 
[Dr. Emily Carter](Personas#dr-emily-carter-researcher) can respond to farmer 
posts directly with proper evidence-based advice. Dr. Carter's job story 
*"When I see a farmer's post, I want to respond with research-based advice, so 
I can support real-world farming decisions"* was the main reason this feature 
was prioritised.

The filter came from [Enzokuhle's](Personas#enzokuhle-farmer) job story: 
*"When I browse the blog, I want to filter between farmer and researcher posts, 
so I can focus on the information I trust most."* Not every farmer wants to read 
general community posts, some specifically want expert-backed advice, and the 
filter gives them that option without removing anything from other users.

### Trade-off
User generated content is hard to moderate. For this version of the system, 
only authenticated users can post, which provides a basic level of control. 
A production version would need a more robust moderation system, which we noted 
as a future improvement in the [project overview](Project-Overview#future-improvements).

### Change After Testing
[P4](Testing#t4-community-interaction) suggested adding image uploads to posts 
so farmers could share photos of crop issues directly in the blog. We did not 
implement this in the current version due to time, but the scanner's confidence 
score and explanation partially addresses this, farmers can run a scan and 
reference the result in a post instead.

<img width="640" height="319" alt="blog-page" src="https://github.com/user-attachments/assets/65c4b50c-0856-4cd3-b510-b7d8334479d6" />

---

## 1.6 ML Scanner with Confidence Score and Explanation

### Decision
The ML scanner returns three things for every scan: a prediction, a confidence 
score, and a short plain-language explanation.

### Rationale
[Enzokuhle's](Personas#enzokuhle-farmer) job story says: *"When I upload an image 
and get an instant prediction, I want to understand the reasoning behind the result, 
so I can take action quickly."* Without the confidence score and explanation, that 
job story was not being met.

The prediction tells the farmer what the model thinks is wrong with the crop, 
for example "pest_risk" or "healthy". The confidence score is a percentage that 
shows how certain the model is about that prediction. For example, a confidence 
of 91% means the model is fairly certain, while 45% would suggest the result is 
less reliable and the farmer should scan again with a clearer image or from a 
different angle. This gives farmers like [Enzokuhle](Personas#enzokuhle-farmer) 
the context they need to decide whether to act immediately or wait and check again, 
without needing a researcher to interpret the result for them.

The confidence score also encourages farmers to upload multiple images over time. 
If confidence increases across scans, that gives them more certainty that something 
is actually wrong and action is needed, which supports better decision-making 
without always relying on expert input.

### Trade-off
We used a hybrid ML model, Random Forest for maize and orchard crops and 
MobileNetV2 for brassica crops. Random Forest is lighter and faster, which matters 
for users like [Enzokuhle](Personas#enzokuhle-farmer) and 
[Azibo](Personas#azibo-farmer) who may have slow connections. MobileNetV2 gives 
better accuracy for brassica crops but is heavier to run. The full reasoning 
behind this is in the [System Design](System-Design#machine-learning-approach) page.

### Change After Testing
Initially the scanner only returned a bare prediction label with no additional 
context, and the explanation text read like "model matched pest damage patterns", 
which we felt was too technical and too model-focused for a farmer who just needs 
to know what to do. It described what the model did rather than what the farmer 
should do, which did not meet [Azibo's](Personas#azibo-farmer) need for simple, 
actionable information.

We replaced this with plain-language descriptions written specifically for farmers. 
For example the explanation became "The image shows signs that may indicate pest 
activity. Check your crops closely and consider setting more traps." This tells 
the farmer exactly what action to take rather than describing the model's internal 
reasoning.

We also added the confidence score to every result. The confidence score is 
calculated by the ML model as the probability assigned to the top prediction. 
A higher score means the model saw stronger evidence for that result in the image. 
This gives farmers a way to judge how reliable the result is before deciding 
whether to act.

After Phase 1 UX testing we refined the explanation text further, making the 
wording more direct and action-focused. The image below shows the difference 
between the original explanation and the updated version. The older result 
reads "model matched pest damage patterns" and the updated result reads "The 
image shows signs that may indicate pest activity. Check your crops closely 
and consider setting more traps."


Although the UX testing tasks did not specifically target the confidence score 
or explanation text, we observed that participants found the scanner 
straightforward to use and no participant raised confusion about the results. 
[P1](Testing#t3-use-ml-scanner), [P3](Testing#t3-use-ml-scanner), and 
[P4](Testing#t3-use-ml-scanner) all completed the scanner task successfully and 
rated it 5 out of 5.

| Before | After |
|--------|---------|
| <img width="317" height="353" alt="scanner-result-before" src="https://github.com/user-attachments/assets/524adee2-7652-400d-be72-7e3eeb6747ea" /> | <img width="312" height="377" alt="scanner-result-after" src="https://github.com/user-attachments/assets/3698986f-f1ae-40c9-81f7-45ed6d1ef4b7" /> |


### Recent Scan History

We also added a recent scan history section to the scanner page, which displays 
the last 5 scans a farmer has submitted. This was added so that farmers like 
[Enzokuhle](Personas#enzokuhle-farmer) can compare results over time without 
having to remember previous outcomes. For example, if a farmer scans the same 
crop three times over a week and the confidence score for a disease prediction 
keeps increasing, that is a strong signal that the issue is getting worse and 
action is needed.

We limited it to 5 scans to keep the page simple and uncluttered, which was 
important for users like [Azibo](Personas#azibo-farmer) who can find too much 
information on one page overwhelming. Showing the full scan history would have 
added unnecessary complexity for a farmer who just needs a quick comparison, 
not a full data log.

We also considered the emotional impact of showing too many scans. Farmers 
typically use the scanner when they notice something wrong with their crops, 
which is often their most important source of income and livelihood. We felt 
that showing 20 or more images of a deteriorating crop could be overwhelming 
and discouraging rather than helpful. Keeping it to the last 5 scans gives 
enough context to spot a trend without confronting the farmer with the full 
history of a problem that may have been getting worse over time.

<img width="640" height="341.5" alt="scanner-page" src="https://github.com/user-attachments/assets/fb0a81bc-a58d-493e-9931-e601e7fc8056" />

---------

## 1.7 Export Button Placement and Visibility

### Decision
We moved the export functionality from a button in the top right corner of the 
overview page to a dedicated export bar at the top of the Data Tables page, with 
filters for site, status, and date range alongside a clear "Download CSV" button.

### Rationale
[Dr. Wei Chen](Personas#dr-wei-chen-researcher) needs to export structured datasets 
to use in his research. Having the export as a standalone green button in the top 
right of the overview page meant it was easy to miss, especially for a researcher 
who lands on the page and immediately starts looking at the data. The export 
function is closely tied to the data tables, so it made more sense to place it 
directly above the data the researcher is trying to export, alongside filters so 
they can narrow down exactly what they want before downloading.

### Change After Testing
This came directly from Phase 1 UX testing. [P2](Testing#t6-export-data) spent 
27 seconds looking for the export button and rated the task 3 out of 5, commenting 
*"the button should be more obvious."* Looking at the before screenshot, the export 
button was sitting in the top right corner of the overview page alongside other 
navigation buttons, which made it easy to overlook.

After testing we moved the export feature entirely to the Data Tables page and 
gave it a prominent bar at the top of the page with site filters, status filters, 
and date range, followed by a clearly labelled green "Download CSV" button. 
This means researchers can filter exactly what they need and export in one place, 
rather than having to find a button on a different page.

| Before | After |
|---|---|
| <img width="400" alt="before-export-overview" src="https://github.com/user-attachments/assets/6ccf7a81-0ab3-44e7-adb1-77b903a05eaa" /> | <img width="400" alt="after-export-overview" src="https://github.com/user-attachments/assets/0c4a9e34-b99d-416f-b089-e152ec6f8922" /> |

| Data Tables Before | Data Tables After |
|---|---|
| <img width="400" alt="before-export-data-tables" src="https://github.com/user-attachments/assets/25beb92b-6125-493b-b8e9-6dab1fc19594" /> | <img width="400" alt="after-export-data-tables" src="https://github.com/user-attachments/assets/4a0b1313-015f-4c0f-ba9f-afd22d40a51a" /> |




----



## 1.8 Password Visibility Toggle and Input Field Clarity

### Decision
We added a password visibility toggle to both the login and registration forms, 
and added a helper text below the connection end date field on the registration 
form to clarify what it is asking for.

### Rationale
Both changes came directly from user needs identified through our personas. 
[Enzokuhle](Personas#enzokuhle-farmer) and [Azibo](Personas#azibo-farmer) are 
not frequent app users, so small friction points like not being able to see what 
they are typing in a password field can slow them down significantly or cause 
login failures. For the connection date field, [Dr. Emily Carter](Personas#dr-emily-carter-researcher) 
is linked to a university organisation, and the field asking for a date was not 
clear enough about what date was actually needed.

### Change After Testing
Both of these changes came directly from Phase 1 UX testing findings.

[P1](Testing#t1-register-and-login) took over a minute to complete the login 
task and specifically said *"password should appear after I type it"*. 
[P4](Testing#t1-register-and-login) had the same issue and noted it felt like 
a must-have fix. As a result we added a show/hide toggle to the password field 
on both the login and registration pages.

[P5](Testing#t11-register) entered their birth date instead of their organisation 
access expiry date and asked *"what does the connection date mean?"* This showed 
the field label alone was not enough context. We added a helper text below the 
field reading "Access expiry date, must be a future date" to make it clear what 
was expected.


| Login Before | Login After |
|---|---|
| <img width="350" alt="farmer-login-before" src="https://github.com/user-attachments/assets/52034c42-6699-4e88-b3b3-af28824b769b" /> | <img width="350" alt="farmer-login-after" src="https://github.com/user-attachments/assets/2da5b143-9b51-404a-8f50-cccc155cdbaa" /> |

| Register Before | Register After |
|---|---|
| <img width="350" alt="register-before" src="https://github.com/user-attachments/assets/50b75fab-366d-4fed-87f9-95443f75267b" /> | <img width="350" alt="register-after" src="https://github.com/user-attachments/assets/64ed566e-e567-455e-b082-aa22d4e219dc" /> |


## 1.9 Alert Threshold Logic and Data Analysis

### Decision
Rather than showing farmers raw sensor values, the system applies predefined 
threshold rules to the data and converts the results into simple statuses: 
healthy, warning, or critical. These are calculated when data is loaded, not 
when the dashboard is opened.

### Rationale
[Enzokuhle](Personas#enzokuhle-farmer) and [Azibo](Personas#azibo-farmer) cannot 
be expected to look at a humidity reading of 92% and know whether that is 
dangerous for their crops. The threshold logic does that interpretation for them. 
This means farmers get a direct answer rather than having to figure it out 
themselves.

For researchers like [Dr. Emily Carter](Personas#dr-emily-carter-researcher) and 
[Dr. Wei Chen](Personas#dr-wei-chen-researcher), the raw data is still accessible 
through the researcher dashboard so they can do their own analysis on top of 
what the system already calculates.

The full threshold rules are documented in the [System Design](System-Design#data-flow) page.

### Trade-off
Threshold-based rules are simpler and more predictable than machine learning 
models, but they are also less flexible. A rule that works well for one region 
or crop type might not be accurate for another. For this version of the system 
we used fixed thresholds based on the dataset provided, with the intention of 
moving towards more adaptive logic as more data becomes available. This is noted 
as a future improvement in the [project overview](Project-Overview#future-improvements).

### Change After Testing
The alert logic itself did not change after testing. However, how alerts are 
presented to farmers did change significantly, as documented in the colour 
indicator section above. The thresholds were already producing correct results 
during testing, but participants could not always interpret what the alerts 
meant, which is why the card redesign was needed.

### Validation Rules

Before any threshold logic runs, each row is checked against these validation 
rules. Rows with values outside these ranges are skipped entirely and not stored 
in the database, as they are likely corrupted or unrealistic sensor readings.

| Sensor | Valid Range | Reason |
|---|---|---|
| Air temperature | -20°C to 60°C | Catches corrupted or physically impossible readings |
| Relative humidity | 0% to 100% | Humidity cannot exceed these bounds by definition |
| Leaf wetness | 0 to 1 | Normalised scale, values outside this are invalid |
| Pest trap count | 0 or above | Cannot be negative |
| Rainfall | 0 or above | Cannot be negative |

Duplicate rows with the same site and timestamp are also skipped to avoid 
double-counting readings from the same sensor at the same time.

### Alert Threshold Rules

Once a row passes validation, the following rules are applied to compute the 
alert status stored alongside each reading.

**Pest alerts:**

| Condition | Threshold | Alert Type | Status |
|---|---|---|---|
| Pest trap count | 5 or more | pest_action | Warning |
| Pest trap count | 20 or more | pest_outbreak | Critical |

**Disease alerts** (all three conditions must be met together):

| Condition | Temperature | Humidity | Leaf Wetness | Alert Type | Status |
|---|---|---|---|---|---|
| Disease moderate | 10°C to 25°C | 90% or above | 0.6 or above | disease_moderate | Warning |
| Disease high | 10°C to 25°C | 95% or above | 0.85 or above | disease_high | Critical |

**Status priority:** If both a pest and a disease alert trigger on the same 
reading, the critical status takes priority over warning. A reading is only 
marked normal if none of the above conditions are met.

**Note:** Rainfall and temperature are stored and used for trend analysis on 
the researcher dashboard but do not trigger alerts on their own. Rainfall was 
excluded from alert rules because short heavy rain events are common and not 
directly indicative of crop risk without additional context.


---------


## 1.10 Language Support (Afrikaans)

### Decision
We added Afrikaans as the only additional language option in the system, 
accessible through a language toggle on the researcher dashboard and public 
facing pages.

### Rationale
[Azibo](Personas#azibo-farmer) speaks Afrikaans and local languages only and 
does not understand English well. This made language support a real accessibility 
concern, not just a nice to have feature. We chose Afrikaans specifically because 
it is one of the most widely spoken and well documented languages in South Africa, 
which meant translation resources were more reliable and accurate compared to 
other local languages.

We are aware that South Africa has 11 official languages and that many farmers 
may only speak indigenous local languages such as Zulu, Xhosa, or Sotho. 
Ideally the system would support all of these. However, we made a deliberate 
decision not to add languages that are less well documented in translation tools, 
because an inaccurate translation of an alert or health status could be more 
harmful than no translation at all. If a farmer misreads a critical alert because 
the translation was wrong, that defeats the entire purpose of the feature.

Afrikaans was the most practical and responsible starting point given these 
constraints.


<img width="700" height="359" alt="afrikaans" src="https://github.com/user-attachments/assets/9f3fe1de-78d2-4578-ad2c-1c96530a54d0" />


### Trade-off
Supporting only Afrikaans means a large portion of the farmers we designed for 
may still not be able to use the system in their first language. This is a 
limitation we acknowledge. The system still uses plain language and visual 
indicators throughout to reduce reliance on English text, as documented in the 
[Plain Language and Visual Communication](Design#13-plain-language-and-visual-communication) section.

### Future Improvement
As noted in the [project overview](Project-Overview#future-improvements), 
multi-language support is a planned future improvement. As more reliable 
translation resources become available for South African indigenous languages, 
the system could be extended to support them. A community-driven translation 
approach, where fluent speakers contribute and verify translations, would be 
one way to ensure accuracy without relying solely on automated tools.

------------------

## 1.11 User Flow

Before we started building, we mapped out the main user journeys to make sure 
the navigation made sense for each type of user. These flows were based directly 
on our [personas](Personas) and [job stories](User-Stories).

- **New user**: Landing page → Register → Select role → Role-based dashboard
- **Returning farmer**: Login → Farmer dashboard → Scanner, Blog, or Profile
- **Returning researcher**: Login → Researcher dashboard → Blog, Profile, or About
- **Public user (no account)** : Landing page → View public dashboard status only

[Omphile](Personas#omphile-public-user) sits in the last category. She does not 
need to register and should be able to get the information she needs from the 
public dashboard without any extra steps. The other flows were designed around 
minimising the number of steps between login and the information each user 
actually needs. For [Enzokuhle](Personas#enzokuhle-farmer) that means getting 
to the farmer dashboard or scanner as fast as possible, and for 
[Dr. Wei Chen](Personas#dr-wei-chen-researcher) that means reaching the 
researcher dashboard with filters and export ready to use.

---

## 1.12 Role-Based Routing

### Decision
When a user registers they select either Farmer or Researcher. This role is 
stored and used every time they log in to route them to the correct dashboard 
automatically.

### Rationale
Without role-based routing, every user would land on the same page after login 
and would have to navigate manually to find their dashboard. For 
[Azibo](Personas#azibo-farmer) who is not confident with technology, having 
to figure out where to go after logging in adds unnecessary friction. For 
[Dr. Emily Carter](Personas#dr-emily-carter-researcher) who is time-poor due 
to her research workload, landing directly on her dashboard with data already 
loaded is much more efficient than navigating there manually every time.

Role-based routing also prevents farmers from accidentally landing on the 
researcher dashboard, which would show them data tables and filters they do 
not need and would likely confuse them.

### Trade-off
The role is set at registration and cannot currently be changed without creating 
a new account. This is a minor limitation, but for the scope of this project it 
was not a priority since farmers and researchers are distinct user groups with 
no overlap in our personas. A future version could allow role switching or 
multiple roles per account if needed.
# Wireframe & UX Testing
## 2.1 Wireframe Overview
The wireframes were hand-drawn to explore the core layout and user flows before committing to a high-fidelity implementation. They map out the primary screens of the Smart Pest Monitor application and the navigation between them.

----

## 2.1 Accessibility Considerations

We tested our system using two tools: WAVE for automated accessibility scanning 
and the WebAIM Contrast Checker for colour contrast verification. Testing was 
carried out in two rounds, before and after fixes, to confirm that issues were 
fully resolved. We also completed a manual regression checklist covering 20 
WCAG criteria across keyboard, forms, dynamic content, visual, and semantic 
categories.

---

### Colour Contrast

We used the WebAIM Contrast Checker to verify our colour contrast. The primary 
foreground colour (#3A5A1C) against the background (#F5F0E8) gives a contrast 
ratio of 6.96:1. This passes WCAG AA for normal text, large text, and graphical 
objects. It also passes WCAG AAA for large text. The only thing it does not reach 
is WCAG AAA for normal text, which requires 7:1.2

<img width="500" alt="Colour contrast check showing 6.96:1 ratio" src="https://github.com/user-attachments/assets/ec7658fc-5a03-4c71-9f13-54c686d7b2cd" />



We chose these colours with [P6](Testing#participants) in mind, who has colour 
vision deficiency, and also with [Enzokuhle](Personas#enzokuhle-farmer) and 
[Azibo](Personas#azibo-farmer) in mind who are likely using the app outdoors 
in direct sunlight where low contrast is very hard to read.

---

### WAVE Testing: Scanner Page

Before fixes, WAVE reported 12 contrast errors and an AIM Score of 6 out of 10. 
The main issue was very low contrast (3.71:1) between text and background colours, 
which is below the WCAG AA minimum of 4.5:1.

After fixes, we got 0 errors, 0 contrast errors, and an AIM Score of 9.7 out 
of 10. The remaining 11 alerts were minor warnings such as suspicious alternative 
text and redundant links, none of which affect core usability.

| Before | After |
|---|---|
| <img width="380" alt="Scanner WAVE before" src="https://github.com/user-attachments/assets/475fdcf3-d189-41f3-8f9b-864b3d227174" /> | <img width="380" alt="Scanner WAVE after" src="https://github.com/user-attachments/assets/04ff23d1-c377-43d7-8bfe-51b905e5cdc3" /> |


---

### WAVE Testing: Alerts Page

Before fixes, WAVE reported 145 contrast errors and an AIM Score of 1.1 out 
of 10. This was the most problematic page in the system. The contrast errors 
came from the alert table rows where the text colour against the background was 
far below the WCAG AA threshold.

After fixes, we got 0 errors, 0 contrast errors, and an AIM Score of 10 out 
of 10. Only 1 minor alert remained about very small text, which did not affect 
core functionality.

| Before | After |
|---|---|
| <img width="380" alt="Alerts WAVE before" src="https://github.com/user-attachments/assets/ab200c62-3a75-4667-8f6c-cdfb623ead99" /> | <img width="380" alt="Alerts WAVE after" src="https://github.com/user-attachments/assets/66bdae3b-7edc-4708-ab41-4cf140de09e0" /> |


---

### WAVE Testing: Profile Page

Before fixes, WAVE reported 3 errors, 2 contrast errors, and an AIM Score of 
7.4 out of 10. The 3 errors were missing form labels on the edit profile inputs, 
which meant screen readers could not identify what each field was asking for. 
This was a real accessibility issue, not just a warning.

After fixes, we got 0 errors, 0 contrast errors, and an AIM Score of 10 out 
of 10.

| Before | After |
|---|---|
| <img width="380" alt="Profile WAVE before" src="https://github.com/user-attachments/assets/a00a1688-0fe1-4a8b-ae0c-c5a5508ffb00" /> | <img width="380" alt="Profile WAVE after" src="https://github.com/user-attachments/assets/124e4e66-a109-4a74-b805-d07fee9b25da" /> |


---

### WAVE Testing: Farmer Dashboard

The farmer dashboard had 0 errors and 0 contrast errors with an AIM Score of 
9.5 out of 10. The page correctly identifies the language as English and includes the Afrikaans toggle, which 
WAVE picked up as a positive accessibility feature.

<img width="560" alt="Farmer dashboard WAVE results" src="https://github.com/user-attachments/assets/99d9e486-5197-445a-a0c1-bcc554530817" />


---

### Overall Results

| Page | Before Score | After Score | Main Issue Fixed |
|---|---|---|---|
| Plant Scanner | 6.0 / 10 | 9.7 / 10 | 12 contrast errors resolved |
| Alerts | 1.1 / 10 | 10 / 10 | 145 contrast errors resolved |
| Profile | 7.4 / 10 | 10 / 10 | Missing form labels and contrast fixed |
| Farmer Dashboard | — | 9.5 / 10 | No errors found |

Our colour contrast ratio of 6.96:1 passes WCAG AA across all categories:

| Standard | Normal Text | Large Text | UI Components |
|---|---|---|---|
| WCAG A | Pass | Pass | Pass |
| WCAG AA | Pass | Pass | Pass |
| WCAG AAA | Fail (requires 7:1) | Pass | Not applicable |

No Level A or Level AA failures remain in the final system.

---

### Manual and Automated Accessibility Checklist

The following checks were carried out using WAVE, the WebAIM Contrast Checker, 
and manual browser testing during development.

| Check | Criterion | Level | Result | Evidence |
|-------|-----------|-------|--------|----------|
| **Visual** | | | | |
| V1 | 1.4.3 Contrast minimum | AA | Pass | WebAIM Contrast Checker: 6.96:1, exceeds 4.5:1 minimum |
| V2 | 1.4.11 Non-text contrast | AA | Pass | WAVE reported 0 contrast errors after fixes on all pages |
| V3 | 1.4.4 Resize text | AA | Pass | Tested manually during development at 200% zoom, no content loss or overlap observed |
| **Semantic** | | | | |
| S1 | 1.3.1 Headings hierarchy | A | Pass | WAVE structure tab confirmed h1 present on each page |
| S2 | 1.1.1 Alt text | A | Pass | WAVE features section confirmed alt text on all images |
| **Forms** | | | | |
| F1 | 3.3.2 Labels present | A | Pass | WAVE confirmed aria-label on all inputs including crop selector and site ID |
| F2 | 4.1.2 Name/role/value | A | Pass | WAVE reported 4 ARIA attributes across scanner page |
| **Keyboard** | | | | |
| K1 | 2.1.1 All actions keyboard accessible | A | Pass | Tested manually during development, all buttons and nav links reachable via Tab and Enter |
| K2 | 2.4.7 Focus visible | AA | Pass | Tested manually during development, focus indicators visible on all interactive elements |
| K3 | No keyboard traps | A | Pass | Tested manually during development, Tab moves freely through all pages without getting stuck |
| K4 | Logical tab order | A | Pass | Tested manually during development, tab order follows top to bottom left to right |
| **Dynamic** | | | | |
| D1 | Focus management | A | Pass | Tested manually during development, focus returns to correct element after form submission |
| **Language** | | | | |
| L1 | 3.1.1 Language of page | A | Pass | WAVE confirmed lang="en" declared on all pages |
| L2 | Multi-language support | AA | Pass | Afrikaans toggle confirmed working, WAVE flagged as positive feature |

**Summary**: 14/14 pass, 0 fail

**Critical failures**: None. All tested Level A and Level AA criteria pass.