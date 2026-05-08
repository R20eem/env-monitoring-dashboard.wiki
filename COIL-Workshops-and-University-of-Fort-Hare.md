# COIL Workshops

## Overview

During the first two weeks of the project we took part in COIL (Collaborative 
Online International Learning) workshops with students and staff from the 
University of Fort Hare in South Africa. These sessions were not just an 
introduction to the project, they directly shaped the direction of our system 
and influenced almost every major design decision we made.

---

## What We Learned from the Workshops

### Farmers act too late

One of the clearest things that came out of the workshops was that farmers 
typically do not notice crop problems until the damage is already visible. By 
that point, the opportunity to intervene early has already passed. Crop loss 
is not just a financial problem for these farmers, farming is often their 
primary or only source of income, meaning a single bad season can have serious 
consequences for the entire family. This made early detection the most important 
requirement for our system from the very beginning, and it is why the dashboard 
prioritises immediate health status over detailed data.

### Most farmers are older with limited technical experience

The workshops helped us understand that the majority of smallholder farmers in 
South Africa are over 50 years old. Many of them have spent their lives farming 
using traditional knowledge passed down through generations, not using digital 
tools. This meant we could not assume any level of digital literacy. Complex 
interfaces, graphs, or technical terminology would simply not work for this 
group. This directly shaped our decision to use plain-language alerts, 
colour-coded status indicators, and large readable cards rather than data tables 
or charts on the farmer-facing dashboard.

### Farmers work outdoors in direct sunlight

Something we had not initially considered was the physical environment in which 
farmers would actually be using the system. Through the workshops we realised 
that farmers check their phones while working in the field, often in direct 
sunlight where screen glare makes low-contrast interfaces very hard to read. 
This influenced our colour contrast decisions and the choice to use bold, 
high-contrast status indicators that are readable outdoors, not just at a desk.

### No platform connects global researchers with local South African farmers

During our research following the workshops, we found that there was no existing 
platform that offered a direct connection between agricultural researchers from 
around the world and smallholder farmers in South Africa. Researchers like 
Dr. Emily Carter and Dr. Wei Chen have access to environmental data and academic 
knowledge, but no reliable way to connect it with real field conditions. Farmers 
have practical experience, but no access to expert advice. This 
gap was a key driver behind our decision to build the community blog as a core 
feature of the system, creating a space where researchers can respond directly 
to farmer posts with evidence-based advice.

### Accessibility for older users and local languages

The workshops also made us aware early on that building an accessible system 
for this group would be genuinely challenging. Older users with limited 
technology experience would need an interface that required almost no learning 
curve. We also recognised the language barrier, many South African farmers 
speak Afrikaans or local indigenous languages and do not communicate in English. 
This led to our decision to add Afrikaans language support as a core feature, 
and to use visual icons and plain language throughout so that the system could 
be understood even by users with limited English literacy.

### Farming communities are closely connected

One of the most important things we learned from the South African students and 
staff was that smallholder farming communities in South Africa are tightly 
connected, often through shared tribal and community ties. This means that a 
mistake made by one farmer, whether following bad advice or misreading a crop 
alert, can affect their standing and relationships within the community. Getting 
information right matters socially as well as practically. This reinforced our 
decision to include a confidence score on every scanner result, so farmers can 
judge how reliable a prediction is before acting on it, and it shaped our 
approach to plain-language explanations that give farmers the context they need 
to make informed decisions rather than just following a label blindly.

---

## How the COIL Workshops Influenced Our System

| Insight from Workshops | Design Decision |
|---|---|
| Farmers act too late on crop problems | Dashboard shows immediate health status as the first thing farmers see |
| Most farmers are 50+ with limited digital experience | Plain-language alerts, no raw data, large readable cards |
| Farmers use phones outdoors in sunlight | High-contrast colours, WCAG AA verified, outdoor-readable design |
| No platform connects global researchers with local farmers | Community blog with researcher-farmer connection as a core feature |
| Language barriers for Afrikaans and local language speakers | Afrikaans toggle added, plain language and icons used throughout |
| Farming mistakes affect community and social life | Confidence score added so farmers can judge reliability before acting |
