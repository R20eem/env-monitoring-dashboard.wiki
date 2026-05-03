### 1.1 Overview
Small-scale farmers and agricultural researchers in South Africa face significant challenges in detecting, tracking, and responding to pest activity and crop disease. This project addresses those challenges through a smart, sensor-driven environmental monitoring system.

### 1.2 Problem Definition
South Africa's smallholder farming sector is a critical component of food security, yet it remains highly vulnerable to crop losses from pests and disease outbreaks. These farmers typically operate with limited access to professional agricultural advisory services, and existing digital tools are either too complex, too data-heavy for rural connectivity conditions, or not contextually relevant to the South African environment.

Simultaneously, agricultural researchers lack access to distributed, real-time sensor data that spans multiple community farming sites. Useful monitoring data is siloed in local records, lacks timestamps or geolocation, and cannot be used for cross-site comparative analysis.

### 1.3 Problem Statement
How might we design a smart pest and crop disease monitoring system that provides early pest detection alerts for small-scale farmers in South Africa while also giving agricultural researchers access to granular, multi-site sensor data for analysis and publication?

### 1.4 Core Problem Areas

- Pest damage is often identified too late, after significant crop loss has already occurred  
- Existing agricultural apps are too complex for users with limited digital literacy  
- Unreliable internet connectivity in rural South Africa makes data-heavy applications impractical  
- Professional agricultural advice is expensive and geographically inaccessible  
- Research-grade data is siloed and lacks cross-site comparison capability  
- Community reports lack timestamps and geolocation  

### 1.5 Opportunity
There is a clear opportunity to build a sensor-integrated web application that:
•	Delivers real-time pest and environmental condition alerts in plain, accessible language
•	Provides a simplified dashboard view for farmers focused on actionable status indicators
•	Offers a dedicated researcher dashboard with detailed data views, filters, and CSV export functionality
•	Captures community observations through an integrated blog and reporting feature
•	Operates efficiently under low-bandwidth and low-end device conditions common in rural South Africa

This directly influenced the design of our system, including simplified dashboards for farmers and advanced data tools for researchers.

### 1.6 Impact
A well-designed solution has the potential to reduce crop losses through early detection, lower the cost of pest management through targeted intervention, and contribute to agricultural research that improves regional early warning systems for seasonal pest outbreaks.

These challenges informed the development of [user personas](Personas), which were used to guide system design and feature prioritisation in later stages of the project.

# Stakeholders

The Smart Pest Monitor system serves a range of direct and indirect stakeholders across the agricultural and research landscape of South Africa. Understanding each group's needs, level of influence, and interest is essential to prioritising features and communication strategies throughout development.

## Stakeholder Analysis

| Stakeholder                         | Role                                      | Level of Interest | Level of Influence |
|------------------------------------|-------------------------------------------|-------------------|--------------------|
| Small-scale Farmers                | Primary end user                          | High              | High               |
| Agricultural Researchers           | Secondary end user / data consumer        | High              | Medium             |
| Community Members & Home Gardeners | Tertiary user / blog contributors         | Medium            | Low                |
| NGOs & Government Extension Services | Indirect beneficiary / data partners   | Medium            | Medium             |
| Development Team (Students)        | Builders and maintainers of the system    | High              | High               |
| Academic Supervisors / Lecturers   | Project oversight and evaluation          | Medium            | High               |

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
[personas](personas)

## User/ Job stories 
[User-Stories](User-Stories)

