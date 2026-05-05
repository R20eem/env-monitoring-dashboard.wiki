#  Wireframes
<img width="922" height="972" alt="image" src="https://github.com/user-attachments/assets/b51dd573-9442-4a7f-8ddf-bde9f22313aa" />


# Design Decisions

## 1.1 Overview
This section documents the key design decisions made during the development of the 
Eco Leaf interface. Each decision is linked to a specific user need identified 
through our personas and job stories, and where relevant, updated based on findings 
from UX testing.

---

## 1.2 Role-Based Dashboard Separation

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

### Change After Testing
Initially the farmer dashboard had one single view. During Phase 1 UX testing, 
[P1](Testing#t2-view-dashboard) and [P4](Testing#t2-view-dashboard) both struggled 
with the graphs and data in that view — P1 rated it 2 out of 5 and said 
*"not sure what that means"*, and P4 spent over a minute on the page before 
finding the health indicators. One view was clearly not working for all farmers.

So we split it into two:

- **Quick View** — clean, simple, just colour indicators and short alerts. 
  Built with [Azibo](Personas#azibo-farmer) in mind. The goal is to answer 
  "are my crops okay?" in a few seconds.
- **Detailed View** — still simple, but includes some trend data and more context 
  for farmers like [Enzokuhle](Personas#enzokuhle-farmer) who have some 
  agricultural background and want a bit more before making a decision.

Full test results are in the [Testing](Testing#t2-view-dashboard) page.

---

## 1.3 Colour-Coded Status Indicators

### Decision
We use a three-tier colour system across the dashboard — green for healthy, yellow 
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
high-contrast colours and large text for all status indicators — so the dashboard 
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

## 1.7 ML Scanner with Confidence Score and Explanation

### Decision
The ML scanner returns three things for every scan: a prediction, a confidence 
score, and a short plain-language explanation.

### Rationale
[Enzokuhle's](Personas#enzokuhle-farmer) job story says: *"When I upload an image 
and get an instant prediction, I want to understand the reasoning behind the result, 
so I can take action quickly."* Without the confidence score and explanation, that 
job story was not being met.

The prediction tells the farmer what the model thinks is wrong with the crop, 
for example "Early Blight detected" or "Healthy". The confidence score is a 
percentage that shows how certain the model is about that prediction. For example, 
a confidence of 91% means the model is fairly certain, while 45% would suggest 
the result is less reliable and the farmer should scan again with a clearer image 
or from a different angle. This gives farmers like [Enzokuhle](Personas#enzokuhle-farmer) 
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
Initially the scanner only returned a bare prediction label, for example 
"disease detected", with no additional context. We realised during development 
that this was not useful enough for farmers who needed to decide whether to act 
or wait. A label alone gave them no way to judge how reliable the result was.

We then added the confidence score and a short plain-language explanation to 
every scan result. Although the UX testing tasks did not specifically target the 
confidence score, we observed during testing that participants found the scanner 
straightforward to use and no participant raised confusion about the results. 
[P1](Testing#t3-use-ml-scanner), [P3](Testing#t3-use-ml-scanner), and 
[P4](Testing#t3-use-ml-scanner) all completed the scanner task successfully and 
rated it 5 out of 5, which gave us confidence that adding the explanation and 
score made the results clear enough for non-technical farmers to understand 
and act on.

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
not a full data log

<img width="640" height="341.5" alt="scanner-page" src="https://github.com/user-attachments/assets/fb0a81bc-a58d-493e-9931-e601e7fc8056" />



## 1.7 Data Analysis Approach
### Decision
The system captures temperature, soil quality, humidity, and wetness sensor data. The data model supports inferential statistics, specifically cross-category comparison on time ranges to detect when high temperature conditions correlate with increased soil pest activity and trigger farmer alerts.
### Rationale
As identified in the codesigning sessions, inferential statistics — comparing categories such as humidity over soil versus temperature — provide a more actionable insight than descriptive statistics alone. Predicting pest presence from environmental conditions enables proactive alerts rather than reactive responses.
### Trade-off
Predictive models require sufficient training data to be reliable. For the initial version, the system will use threshold-based rules as a proxy for predictive modelling, with the intent to incorporate machine learning features as the dataset grows.

# Wireframe & UX Testing
## 2.1 Wireframe Overview
The wireframes were hand-drawn to explore the core layout and user flows before committing to a high-fidelity implementation. They map out the primary screens of the Smart Pest Monitor application and the navigation between them.

## 2.2 Screens Designed

### Landing / Public Dashboard
The entry point for unauthenticated users. Displays three status cards (e.g. Soil, Humidity, Temperature), a multi-line environmental trend chart, a secondary trend graph, a list of plant/crop categories, and an information section at the bottom. Navigation includes Register and Sign In links. This screen establishes at a glance whether conditions are normal, at warning, or critical.

### Sign In Page
A simple form with role selection (Farmer or Researcher), a name or email field, password, and an optional organisation code field. The role selection at sign-in determines which dashboard the user is directed to after authentication.

### Registration Page
An extended form collecting: role selection (Farmer or Researcher), first and last name, email, organisation code (for researchers), years of experience, and password confirmation. On successful registration, the user is directed to the Community Blog.

### Researcher Dashboard (Authenticated)
Displays a welcome message, metric filter tabs (Temp, Humidity, pH, Soil), a primary multi-series line chart showing fluctuating environmental readings, a secondary table/list panel on the left, and a secondary comparison chart on the right. A Sign Out button is accessible at the bottom left. This dashboard is more data-dense than the farmer view.

### Community Blog
Accessible after sign-in or registration. Includes a post creation panel with a details field and a submit button, a chart showing Farmer posts vs. Researcher posts over time, and a list of community posts color-coded by role (blue for farmer, green for researcher). A Sign Out option is present.

### Profile Page
Displays the user's personal information and account details. Includes a Sign Out button at the bottom.

### About Us Page
A text-based informational page providing context on the project and its mission. Accessible via sidebar navigation. Includes a Sign Out option.

## 2.3 User Flow
The primary user flows identified from the wireframe are:
•	New user: Landing page → Sign In / Register → Role-based Dashboard or Blog
•	Returning farmer: Sign In → Farmer Dashboard → Blog or Profile
•	Returning researcher: Sign In → Researcher Dashboard → Blog, Profile, or About
•	Community member: Sign In → Blog → Post observation or read posts

## 2.4 Role-Based Routing
A key design decision visible in the wireframes is that the sign-in form includes a role selector (Farmer or Researcher). This value is used to route authenticated users to the appropriate dashboard view. Farmers see a simplified status-focused dashboard; researchers see a data-dense dashboard with charts and filtering tabs.

## 2.5 UX Design Principles Applied
•	Color-coded status indicators to make conditions immediately legible without text reading
•	Plain language throughout — no technical sensor jargon in farmer-facing screens
•	Mobile-first layout to support lower-end Android devices and rural connectivity
•	Minimal navigation structure: Dashboard, Blog, Profile, Sign Out — reducing cognitive load
•	Role-appropriate information density — farmers see summaries, researchers see raw data

## 2.6 Accessibility Considerations
Based on the Zanele persona and the accessibility task assigned in the project, the following considerations apply to the wireframe design:
•	Color alone is not used to convey status — icons or text labels accompany all color-coded indicators
•	Font sizes are sufficient for readability on small screens
•	Touch targets are sized appropriately for mobile interaction without requiring precision input
•	Image-based communication (icons) is supported alongside text, particularly for users with low English literacy
 
