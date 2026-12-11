# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH)

## 1) Executive summary (≈150 words)

This report examines the environmental impacts of Google's data centres and the YouTube digital platform. Google reported that its data centres consumed approximately 42.4 million MWh of electricity in 2025, reflecting the growing energy demands of digital services and artificial intelligence. Its data centres also consumed approximately 10.5 billion US gallons of water. Although Google has invested in renewable energy and efficient cooling systems, increasing electricity and water consumption remain important environmental challenges.

YouTube also contributes to digital infrastructure demand through video streaming, data storage and content delivery. However, Google does not publish a separate complete environmental footprint for YouTube.

The main recommendation for Google is to increase hourly, region-specific clean electricity procurement to reduce actual grid-related emissions. For YouTube, the recommendation is to improve streaming efficiency and provide more transparent platform-level environmental reporting. These improvements could reduce resource consumption and improve accountability.


## 2) Case A — Data‑centre operator: Google

### 2.1 What they report (energy, carbon by scope, water)
*Bullet the most recent **quantitative** facts the operator discloses. Include any notes on Scope 1/2/3, renewable/clean‑power strategy, and **water** (e.g., WUE or water‑reduction initiatives). Each item should end with an inline citation link.*
The following figures are taken from Google's 2026 Environmental Report, which reports performance for 2025.

Energy consumption

-Google's data centres consumed approximately 42,415,800 MWh (42.4 TWh) of electricity in 2025.
-Google's total electricity consumption across data centres, offices and other facilities was approximately 43,586,600 MWh.
-Total energy consumption across its operations was approximately 44,046,500 MWh.
-Google's fleet-wide average Power Usage Effectiveness (PUE) was 1.09 in 2025. A lower PUE indicates that less additional energy is required for cooling and other infrastructure compared with IT equipment energy consumption. [1]

Carbon emissions

Google reported the following 2025 emissions:

Emissions category---------------	2025 emissions

Scope 1---------------	86,100 tCO₂e

Scope 2--------------- (location-based)	15,148,700 tCO₂e

Scope 2 ---------------(market-based)	2,815,000 tCO₂e

Scope 3---------------- (ambition-based)	Approximately 11.6 million tCO₂e

-Scope 1 emissions increased by 20% compared with 2024, partly because of increased fuel consumption associated with backup generators.

-Scope 2 market-based emissions decreased by 3%, despite a 37% increase in electricity consumption.

-Scope 3 ambition-based emissions increased by 25% compared with 2024.

-Google signed agreements for more than 12 GW of new clean energy in 2025.

-Google matched 100% of its annual global electricity consumption with renewable energy purchases for the ninth consecutive year. This is an annual matching claim, not proof that every data centre uses renewable electricity every hour. [1]


### Water consumption

-Google's data centres consumed approximately 10,523 million US gallons of water in 2025.
-This is approximately 39.8 billion litres.
-Data centres withdrew approximately 13,562 million gallons and discharged approximately 3,039 million gallons.
-Across Google's data centres and offices, total water consumption was approximately 10.9 billion gallons.
-Google replenished approximately 7.7 billion gallons of freshwater in 2025, equivalent to approximately 78% of its reported freshwater consumption.
-Approximately 13% of Google's freshwater withdrawals came from areas classified as having high water depletion or scarcity risk. [1]
Google therefore demonstrates significant investment in energy efficiency, renewable energy and water replenishment. However, its increasing energy and water consumption remain important environmental challenges.


### 2.2 LB vs MB in practice (2–4 sentences)

Location-based (LB) emissions calculate electricity-related emissions using the average carbon intensity of the electricity grid where a data centre operates. Market-based (MB) emissions account for contractual electricity purchases, renewable energy certificates and other qualifying energy agreements. Therefore, LB emissions show the environmental impact associated with the physical electricity grid, whereas MB emissions reflect the impact of an organisation's electricity purchasing arrangements.

LB is particularly important for engineering decisions because electricity carbon intensity varies between geographical regions and throughout the day. Engineers can use regional and hourly grid information to select lower-carbon locations and schedule flexible workloads when electricity is cleaner. Google's Cloud Carbon Footprint tool provides both LB and MB emissions information, with reporting by project, product and region. [1][2]

### 2.3 Risks and trade-offs (grid and water)
Google faces important trade-offs when selecting data-centre locations. Building facilities near users can reduce network latency, improve service reliability and support faster data delivery. However, some locations may have electricity grids with higher carbon intensity or limited renewable-energy availability. Choosing a region with cleaner electricity may reduce emissions but could increase latency or network costs. Therefore, Google must balance operational performance, electricity availability and environmental impact. Water consumption creates another challenge. Evaporative cooling can reduce electricity consumption because it uses water to remove heat, but it increases freshwater consumption through evaporation. In contrast, air-based cooling can reduce direct water consumption but may require more electricity, particularly in hot climates. The International Energy Agency identifies this as an important energy-water trade-off for data centres. [3] Additionally, water consumption can increase during hot weather when cooling demand is highest. This creates potential peak-day pressure on local water supplies, particularly in water-stressed regions. Google's reported 13% of freshwater withdrawals from high-risk areas makes local water management particularly important. [1][4]


## References (numbered list with links)

1. (https://sustainability.google/files/google-2026-environmental-report.pdf?utm_source=chatgpt.com)  
2. (https://docs.cloud.google.com/carbon-footprint/docs/methodology?utm_source=chatgpt.com)
3. (https://www.iea.org/reports/world-energy-outlook-2026?utm_source=chatgpt.com)
4. Congressional Research Service (2026). Data Centers and Water: Frequently Asked Questions. Explains water consumption, evaporative cooling and water-related challenges.(https://www.everycrsreport.com/files/2026-07-31_R49057_4a50e254c90c58d8e40dffcc548456c43087020e.pdf?utm_source=chatgpt.com)
5. Google Research (2023). HALP: Heuristic Aided Learned Preference Eviction Policy for YouTube Content Delivery Network. Examines improvements in YouTube's CDN caching efficiency.(https://research.google/pubs/halp-heuristic-aided-learned-preference-eviction-policy-for-youtube-content-delivery-network/?utm_source=chatgpt.com)


