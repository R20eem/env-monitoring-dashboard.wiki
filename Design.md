#  Wireframes
<img width="922" height="972" alt="image" src="https://github.com/user-attachments/assets/b51dd573-9442-4a7f-8ddf-bde9f22313aa" />


#  Design Decisions

## 1.1 Overview
This section documents the key design decisions made during the development of the Smart Pest Monitor interface, including the rationale behind them and the trade-offs considered.

## 1.2 Role-Based Dashboard Separation
### Decision
Two distinct dashboard views were designed: one for farmers and one for researchers. Role is selected at sign-in and determines which dashboard the user is shown.
### Rationale
The farmer persona (Thabo) and the researcher persona (Dr. Naledi) have fundamentally different needs. A single unified dashboard would either overwhelm farmers with complexity or deprive researchers of the data depth they require. Separation allows each view to be optimised for its user type.
### Trade-off
Maintaining two dashboard views increases development and maintenance effort. However, this cost is justified by the significant improvement in usability for both primary user groups.

## 1.3 Use of Color-Coded Status Indicators
### Decision
Status across the dashboard is communicated through a three-tier color system: green (normal), amber/yellow (warning), and red (critical).
### Rationale
Users like Thabo and Zanele are not expected to interpret numerical sensor values. A color-coded indicator allows them to assess crop risk at a glance, reducing the cognitive load and time-to-action for early pest intervention.
### Trade-off
Color alone is not accessible for users with color vision deficiency. To address this, the design incorporates text labels and iconography alongside color indicators.

## 1.4 Sidebar Navigation Structure
### Decision
A persistent left-side navigation bar with links to Dashboard, Blog, and Profile was implemented as the primary navigation model, consistent with the about.html reference standard used across the site.
### Rationale
A consistent sidebar layout across all pages reduces the learning curve for users who are not frequent app users. It also ensures navigation is always visible and accessible, which is particularly important on mobile.
### Trade-off
On small mobile screens, a persistent sidebar can take up valuable content space. This was addressed by ensuring the layout is responsive and collapses appropriately on smaller viewports.

## 1.5 Blog Feature for Community Observations
### Decision
A community blog was included as a core feature, allowing users to post text observations and photos of pest activity.
### Rationale
Community members like Zanele provide a valuable distributed observation layer. Pest sightings reported through the blog complement sensor data and help researchers identify outbreaks in areas without full sensor coverage. Acknowledging community contributions also increases user engagement and trust.
### Trade-off
User-generated content introduces moderation challenges. For the scope of this project, moderation is handled at a basic level, with the expectation that more robust controls would be added in a production version.

## 1.6 Image and Icon-Based Communication
### Decision
The solution incorporates the use of images and visual icons rather than relying solely on text, particularly for status communication and blog posts.
### Rationale
As noted in the solutions ideation phase, a significant portion of the target user base in South Africa may not be fluent in English or may have limited reading ability. Visual communication is more universally accessible and reduces reliance on language proficiency.
### Trade-off
Icons must be carefully chosen and tested with users to ensure they are culturally appropriate and universally understood. Misinterpreted icons can cause more confusion than plain text.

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
 
