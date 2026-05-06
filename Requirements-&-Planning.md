## 1. Problem 

### 1.1 Overview
Small-scale farmers and agricultural researchers in South Africa face significant challenges in detecting, tracking, and responding to pest activity and crop disease. This project addresses those challenges through a smart, sensor-driven environmental monitoring system.

------

### 1.2 Problem Definition
South Africa's smallholder farming sector is a critical component of food security, yet it remains highly vulnerable to crop losses from pests and disease outbreaks. These farmers typically operate with limited access to professional agricultural advisory services, and existing digital tools are either too complex, too data-heavy for rural connectivity conditions, or not contextually relevant to the South African environment.

Simultaneously, agricultural researchers lack access to distributed, real-time sensor data that spans multiple community farming sites. Useful monitoring data is siloed in local records, lacks timestamps or geolocation, and cannot be used for cross-site comparative analysis.

----

### 1.3 Problem Statement

How might we design a smart pest and crop disease monitoring system that provides early, plain-language alerts for small-scale farmers in South Africa, particularly those with low digital literacy and unreliable internet access, while simultaneously giving agricultural researchers a structured, exportable dataset for cross-site analysis?

This framing emerged directly from our [personas](personas). [Enzokuhle](Personas#enzokuhle-farmer) and [Azibo](Personas#azibo-farmer) represent the farmer side: both need speed and simplicity, but for different reasons. Enzokuhle is short on time and needs fast answers between teaching shifts. [Azibo](Personas#azibo-farmer) has low digital literacy and struggles with English language tools. On the researcher side, [Dr. Emily Carter](Personas#dr-emily-carter-researcher) needs to connect NASA environmental data with real field conditions, and [Dr. Wei Chen](Personas#dr-wei-chen-researcher) needs exportable, structured data from South African farms specifically. These four personas shape every design decision in the system.

---

### 1.4 Core Problem Areas

#### 1.4.1 Pest damage is often identified too late

Small-scale farmers have no reliable way to detect crop issues early enough to act. [Enzokuhle](Personas#enzokuhle-farmer) currently relies on guessing or informal advice by the time visible damage appears, the opportunity for early intervention has already passed.

This made early alert detection a core requirement from the start, which is why the dashboard prioritises clear, immediate health status over detailed data.


---


#### 1.4.2 Existing tools are too complex

Most available agricultural apps assume a level of digital literacy that many farmers do not have. [Azibo](Personas#azibo-farmer) finds technology difficult to trust and would struggle with dashboards built around graphs or technical terminology.

This directly shaped our decision to use colour-coded status indicators (green / yellow / red) and plain-language alerts rather than displaying raw sensor values.

---


#### 1.4.3 Internet connectivity is unreliable in rural South Africa

Both [Enzokuhle](Personas#enzokuhle-farmer) and [Azibo](Personas#azibo-farmer) experience slow or unstable internet connections, and Enzokuhle relies on a mobile device only.

This influenced the use of a lightweight backend (FastAPI + SQLite) and the decision to preprocess alerts server-side. As a result, the dashboard retrieves already processed data rather than performing heavy calculations at runtime.

---


#### 1.4.4 Professional agricultural advice is expensive and hard to access

Farmers like [Enzokuhle](Personas#enzokuhle-farmer) cannot afford regular consultations with agricultural experts.

This is why the community blog was prioritised as a core feature — it creates a direct channel for researchers like [Dr. Emily Carter](Personas#dr-emily-carter-researcher) to respond to farmer posts with evidence-based advice.


---


#### 1.4.5 Research-grade data from South African farms is difficult to access

[Dr. Wei Chen](Personas#dr-wei-chen-researcher) struggles to find consistent, real-world data from the region, as it is often scattered across local records and difficult to compare across sites.

The researcher dashboard and CSV export feature were built to address this, providing structured, downloadable data from multiple monitored sites.


---


#### 1.4.6 Public users need accessible information without registration

[Omphile](Personas#omphile-public-user) requires high-level crop condition data to make sourcing decisions but has no reason to register on the platform.

This informed the decision to make key dashboard status information publicly accessible without requiring login.

---

### 1.5 Opportunity
There is a clear opportunity to build a sensor-integrated web application that:

- Delivers real-time pest and environmental condition alerts in plain, accessible language
- Provides a simplified dashboard view for farmers focused on actionable status indicators
- Offers a dedicated researcher dashboard with detailed data views, filters, and CSV export functionality
- Captures community observations through an integrated blog and reporting feature
- Operates efficiently under low-bandwidth conditions common in rural South Africa

This directly influenced the design of our system, including simplified dashboards for farmers and advanced data tools for researchers.

---


### 1.6 Impact
A well-designed solution has the potential to reduce crop losses through early detection, lower the cost of pest management through targeted intervention, and contribute to agricultural research that improves regional early warning systems for seasonal pest outbreaks.

These challenges informed the development of [user personas](Personas), which were used to guide system design and feature prioritisation in later stages of the project.

---

### 2. Stakeholders

The Smart Pest Monitor system serves a range of direct and indirect stakeholders across the agricultural and research landscape of South Africa. Understanding each group's needs, level of influence, and interest is essential to prioritising features and communication strategies throughout development.


#### 2.1 Stakeholder Analysis

| Stakeholder                         | Role                                      | Level of Interest | Level of Influence |
|------------------------------------|-------------------------------------------|-------------------|--------------------|
| Small-scale Farmers                | Primary end user                          | High              | High               |
| Agricultural Researchers           | Secondary end user / data consumer        | High              | Medium             |
| Community Members & Home Gardeners | Tertiary user / blog contributors         | Medium            | Low                |
| NGOs & Government Extension Services | Indirect beneficiary / data partners   | Medium            | Medium             |
| Development Team (Students)        | Builders and maintainers of the system    | High              | High               |
| Academic Supervisors / Lecturers   | Project oversight and evaluation          | Medium            | High               |

#### Small-Scale Farmers
The primary users of the system. They are typically first-generation farmers with basic smartphone access and limited formal agricultural training. They need actionable, plain-language alerts and a mobile-friendly interface that works on low data. Their involvement shapes the entire farmer-facing dashboard design.

#### Agricultural Researchers
Secondary power users who require granular, cross-site data analysis capabilities. They are data-literate and need features such as date range filters, CSV export, and multi-location trend comparison. They are likely to be the group that validates sensor accuracy and publishes findings from the system.

#### Community Members & Home Gardeners
Users who contribute community observations through the blog feature. They benefit from accessible, plain-language status information and need a mobile-friendly blog submission interface. Their contributions create a distributed human-sensor layer complementing the hardware sensors.

#### NGOs & Government Extension Services
Indirect stakeholders who may use aggregated data from the platform to inform agricultural policy, extension advice, or early-warning communications. Not direct users of the application, but potential downstream consumers of research outputs generated from it.

#### Development Team
The student team responsible for designing, building, and maintaining the system. As a stakeholder group, the team must balance technical feasibility with user needs while meeting academic project requirements.

#### Academic Supervisors / Lecturers
Responsible for evaluating the project against the COMP2850 course criteria. They have high influence over the scope and quality standards of the deliverables, though they are not end users of the system itself.


#### 2.2 Prioritisation Rationale

Features were prioritised based on the needs of our two highest-interest and 
highest-influence stakeholder groups: small-scale farmers and agricultural 
researchers. Farmers were given priority in the initial sprint because their 
dashboard and authentication requirements are prerequisites for everything else 
in the system. Researcher features such as advanced filters and CSV export were 
treated as the primary extension, developed once the core farmer-facing system 
was stable. Community members and public users influenced design decisions around 
accessibility and public visibility of status information without owning specific 
features. NGOs and extension services were acknowledged as downstream beneficiaries 
but were not directly designed for in this iteration.

-----


To see how these problems shaped our user research, see the [Personas](Personas) page. The job stories and feature priorities that followed are documented in [User Stories](User-Stories).
