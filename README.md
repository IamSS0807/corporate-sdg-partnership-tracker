# Strategic Corporate Partnership & SDG Alignment Tracker

An end-to-end Business Development and ESG intelligence project built with **Python (Pandas)** and **Microsoft Power BI**. This tool benchmarks five major employers operating in Australia—**Deloitte, Atlassian, Microsoft, Thoughtworks, and Vocus**—against UN Sustainable Development Goals (**SDGs 4, 5, 8, 10, and 13**) to prioritize corporate outreach and tailor youth partnership proposals.

## Project Objective
**Business Question: How can youth-led organizations systematically evaluate corporate ESG and UN SDG commitments across major Australian employers to prioritize high-fit partnership targets and tailor mutually beneficial value propositions?**

Rather than approaching corporate partners with generic sponsorship requests, this project converts qualitative sustainability reports into a ranked Business Development pipeline—identifying where a company's published 2030/2040 social impact and workforce goals align with youth leadership and early-career talent initiatives.


## Methodology & Scoring Model
1. **Data Extraction:** Sourced verified Net-Zero timelines, renewable electricity percentages, female workforce representation, and local Australian community initiatives from 2025–2026 Corporate Impact & ESG Reports.
2. **Weighted Scoring Engine (`SDG_Scoring.ipynb`):** Standardized qualitative initiatives into a 1–5 rubric and computed a weighted **Partner Fit Score**:
   $$\text{Partner Fit Score} = (\text{Youth Program Score} \times 0.50) + (\text{Diversity Score} \times 0.30) + (\text{Climate Score} \times 0.20)$$
3. **Pipeline Segmentation:** Classified accounts into **Tier 1 (Immediate Flagship Pitch)**, **Tier 2 (High-Potential Target)**, and **Tier 3 (Niche / Pipeline Pitch)**, mapping each organization to a tailored youth partnership angle.
4. **Interactive Visualization (Power BI):** Built a single-view executive dashboard featuring cohort KPI benchmarks, tier rankings, SDG score breakdowns, and dynamic company filtering.

## Key Results Summary

| Rank | Company | Partner Fit Score | Priority Tier | Recommended Partnership Angle |
| :---: | :--- | :---: | :--- | :--- |
| **1** | **Deloitte** | **4.80** | Tier 1: Immediate Flagship Pitch | YouthSpeak Forum + Global Talent |
| **2** | **Atlassian** | **4.50** | Tier 1: Immediate Flagship Pitch | SDG 4 Event Sponsorship + Global Talent |
| **3** | **Microsoft** | **4.40** | Tier 2: High-Potential Target | AI/SDG Workshop Partner + Campus Brand |
| **4** | **Thoughtworks** | **4.00** | Tier 2: High-Potential Target | Global Talent (Tech/IT Internships) |
| **5** | **Vocus** | **3.00** | Tier 3: Niche / Pipeline Pitch | Diversity in Tech / Early Careers Pipeline |

## Repository Files
* `SDG_Scoring.ipynb` — Jupyter Notebook containing data cleaning, weighted scoring logic, and tier classification.
* `bd_sdg_analysis.csv` — Raw ESG & SDG metrics compiled from 2025–2026 corporate reports.
* `sdg_partnership_analysis_enriched.csv` — Processed dataset powering the Power BI dashboard.
* `Strategic_Corporate_Partnership_Tracker.pdf` — High-resolution export of the interactive Power BI dashboard.

## Tools & Skills
* **Python 3** (`pandas`) & **Jupyter Notebook**
* **Microsoft Power BI Desktop**
* **ESG & UN SDG Benchmarking** · **Business Development Strategy**
