
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: 
First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH)

## 1) Executive summary (≈150 words)
This report examines the environmental impacts of Google's data centres and the YouTube digital platform. Google reported that its data centres consumed approximately 42.4 million MWh of electricity in 2025, reflecting the growing energy demands of digital services and artificial intelligence. Its data centres also consumed approximately 10.5 billion US gallons of water. Although Google has invested in renewable energy and efficient cooling systems, increasing electricity and water consumption remain important environmental challenges.

YouTube also contributes to digital infrastructure demand through video streaming, data storage and content delivery. However, Google does not publish a separate complete environmental footprint for YouTube.

The main recommendation for Google is to increase hourly, region-specific clean electricity procurement to reduce actual grid-related emissions. For YouTube, the recommendation is to improve streaming efficiency and provide more transparent platform-level environmental reporting. These improvements could reduce resource consumption and improve accountability.

## 2) Case A — Data‑centre operator: Google

### 2.1 What they report (energy, carbon by scope, water)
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


Water consumption

-Google's data centres consumed approximately 10,523 million US gallons of water in 2025.
-This is approximately 39.8 billion litres.
-Data centres withdrew approximately 13,562 million gallons and discharged approximately 3,039 million gallons.
-Across Google's data centres and offices, total water consumption was approximately 10.9 billion gallons.
-Google replenished approximately 7.7 billion gallons of freshwater in 2025, equivalent to approximately 78% of its reported freshwater consumption.
-Approximately 13% of Google's freshwater withdrawals came from areas classified as having high water depletion or scarcity risk. [1]
Google therefore demonstrates significant investment in energy efficiency, renewable energy and water replenishment. However, its increasing energy and water consumption remain important environmental challenges.


### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*

---

## 3) Case B — Digital platform: <Platform name>

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*

---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider t(https://example.org)

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
