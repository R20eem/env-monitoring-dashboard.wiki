### 1.1 Overview
Small-scale farmers and agricultural researchers in South Africa face significant challenges in detecting, tracking, and responding to pest activity and crop disease. This project addresses those challenges through a smart, sensor-driven environmental monitoring system.

### 1.2 Problem Definition
South Africa's smallholder farming sector is a critical component of food security, yet it remains highly vulnerable to crop losses from pests and disease outbreaks. These farmers typically operate with limited access to professional agricultural advisory services, and existing digital tools are either too complex, too data-heavy for rural connectivity conditions, or not contextually relevant to the South African environment.

Simultaneously, agricultural researchers lack access to distributed, real-time sensor data that spans multiple community farming sites. Useful monitoring data is siloed in local records, lacks timestamps or geolocation, and cannot be used for cross-site comparative analysis.

### 1.3 Problem Statement
How might we design a smart pest and crop disease monitoring system that provides early pest detection alerts for small-scale farmers in South Africa while also giving agricultural researchers access to granular, multi-site sensor data for analysis and publication?

### 1.4 Core Problem Areas
•	Pest damage is often identified too late, after significant crop loss has already occurred
•	Existing agricultural apps are too complex for users with limited digital literacy or formal agricultural training
•	Unreliable internet connectivity in rural South Africa makes data-heavy applications impractical
•	Professional agricultural advice is expensive and geographically inaccessible for many smallholder farmers
•	Research-grade data is siloed in community spreadsheets with no cross-site comparison capability
•	Community reports lack timestamps and geolocation, making them unsuitable for peer-reviewed analysis

### 1.5 Opportunity
There is a clear opportunity to build a sensor-integrated web application that:
•	Delivers real-time pest and environmental condition alerts in plain, accessible language
•	Provides a simplified dashboard view for farmers focused on actionable status indicators
•	Offers a dedicated researcher dashboard with detailed data views, filters, and CSV export functionality
•	Captures community observations through an integrated blog and reporting feature
•	Operates efficiently under low-bandwidth and low-end device conditions common in rural South Africa

### 1.6 Impact
A well-designed solution has the potential to reduce crop losses through early detection, lower the cost of pest management through targeted intervention, and contribute to agricultural research that improves regional early warning systems for seasonal pest outbreaks.


# Stakeholders

The Smart Pest Monitor system serves a range of direct and indirect stakeholders across the agricultural and research landscape of South Africa. Understanding each group's needs, level of influence, and interest is essential to prioritising features and communication strategies throughout development.

<img width="956" height="567" alt="Screenshot 2026-04-27 201300" src="https://github.com/user-attachments/assets/2ed92f65-f7df-4998-85cb-f0399bb6e982" />

### Small-Scale Farmers
The primary users of the system. They are typically first-generation farmers with basic smartphone access and limited formal agricultural training. They need actionable, plain-language alerts and a mobile-friendly interface that works on low data. Their involvement shapes the entire farmer-facing dashboard design.

### Agricultural Researchers
Secondary power users who require granular, cross-site data analysis capabilities. They are data-literate and need features such as date range filters, CSV export, and multi-location trend comparison. They are likely to be the group that validates sensor accuracy and publishes findings from the system.

### Community Members & Home Gardeners
Users who contribute community observations through the blog feature. They benefit from accessible, plain-language status information and need a mobile-friendly blog submission interface. Their contributions create a distributed human-sensor layer complementing the hardware sensors.

### NGOs & Government Extension Services
Indirect stakeholders who may use aggregated data from the platform to inform agricultural policy, extension advice, or early-warning communications. Not direct users of the application, but potential downstream consumers of research outputs generated from it.

### Development Team
The student team responsible for designing, building, and maintaining the system. As a stakeholder group, the team must balance technical feasibility with user needs while meeting academic project requirements.

### Academic Supervisors / Lecturers
Responsible for evaluating the project against the COMP2850 course criteria. They have high influence over the scope and quality standards of the deliverables, though they are not end users of the system itself.
 
# Personas 
## Persona 1: Thabo Mokoena — Small-Scale Farmer

### Background
Thabo is a first-generation farmer who recently transitioned from casual agricultural labor to managing his own 2-hectare plot. He has no formal agricultural training and relies on community elders and neighbors for farming knowledge. He is eager to adopt modern techniques but is easily overwhelmed by technical jargon.

### Goals
* 	Receive pest alerts early enough to act before crop damage spreads
* 	Reduce chemical costs by treating only when and where it is genuinely necessary
* 	Learn pest patterns over time through simple historical trend charts
* 	Improve his seasonal yield through data-informed decisions

### Frustrations
* 	Pest damage is typically discovered too late, after significant losses have already occurred
* 	Existing farming apps use unfamiliar technical language and complex navigation
* 	Unreliable internet in rural areas makes data-heavy applications impractical
* 	Professional agricultural advice is expensive and geographically difficult to access

### Needs from the System
* 	Simple, plain-language alerts that explain what is happening and recommend an action
* 	A visual dashboard with color-coded status indicators: normal / warning / critical
* 	Actionable "what to do now" guidance attached to every alert
* 	A mobile-friendly interface optimized for low data and older Android devices

## Persona 2: Dr. Naledi Dlamini — Agricultural Researcher

Background
Dr. Dlamini is an agricultural entomologist specialising in pest migration patterns and climate-driven outbreaks in sub-Saharan Africa. She collaborates regularly with NGOs and government extension services and sees the community monitoring network as a valuable distributed sensor grid with the potential to support peer-reviewed research.

### Goals
* 	Analyze pest spread patterns across multiple monitoring sites over time
* 	Validate sensor accuracy by comparing community data against field observations
* 	Publish community-sourced findings in peer-reviewed agricultural journals
* 	Identify seasonal outbreak trends to contribute to national early warning systems

### Frustrations
* 	Useful monitoring data is siloed in local spreadsheets with no cross-site access
* 	No cross-site comparison tools exist in current community monitoring platforms
* 	Community reports lack timestamps and geolocation, making them unusable for research
* 	Public-facing dashboards are oversimplified and hide the granular detail she requires

### Needs from the System
* 	A dedicated researcher dashboard with detailed and granular data views
* 	Filters by date range, location/site, and sensor or pest type
* 	CSV export of raw sensor readings for use in external analysis tools
* 	A complete alert history log with severity levels and trigger conditions
* 	Trend comparison charts across multiple locations on a single view

## Persona 3: Zanele Nkosi — Community Member & Home Gardener

Background
Zanele grows vegetables in her backyard to supplement household income and is deeply invested in food security in her local community. She is active in neighborhood WhatsApp groups and uses the blog feature to report unusual insects and read observations from others. She is not technically trained but is curious and motivated to contribute.

### Goals
* 	Quickly know whether her local area is at risk from pest activity
* 	Share observations and photos of unusual insects with the broader community
* 	Understand alerts and status messages in plain, everyday language
* 	Feel like an active and valued contributor to the community monitoring effort

### Frustrations
* 	Technical jargon in environmental apps makes it difficult to understand what is being communicated
* 	Receiving an alert without knowing what action to take next is confusing and unhelpful
* 	Feeling that her reports and observations go unacknowledged or are ignored
* 	Dashboards that are hard to navigate on a small, mid-range Android smartphone

### Needs from the System
* 	Simple, color-coded status indicators that are immediately understood at a glance
* 	An easy blog posting interface that supports both text and photo uploads
* 	A fully mobile-friendly layout optimised for mid-range Android devices
* 	Some form of confirmation or acknowledgement when her blog post is submitted and seen
 


## User/ Job stories 
what users want to do

## Key Features 
that we decided to build 