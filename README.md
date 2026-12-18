# Global Sustainability Progress: UN SDG Data Analysis (2015–Present)

*Which United Nations Sustainable Development Goals are moving fastest since 2015, which are falling behind, and how does digital infrastructure drive progress?*

## The Problem / Context
Tracking global progress toward the UN Sustainable Development Goals (SDGs) is challenging because official datasets are massive, messy, and measured in incompatible units—ranging from percentages and gigawatts to tonnes of waste. In this collaborative project, our team combined four SDG datasets (over 766,000 raw rows) to build a clean, unified database that allows fair, side-by-side comparisons across countries and goals. My primary focus was **SDG 9 (Industry, Innovation, and Infrastructure)**.

## Tools & Methods Used
* **Languages & Libraries:** `Python`, `Pandas`, `SQL`
* **Data Engineering:** Data cleaning, deduplication, filtering regional aggregates, and schema normalization (`countries`, `indicators`, `series`, and `SDG_Data` fact table)
* **Analysis:** Normalized percentage-change calculations (relative to each series' mean) to compare trends across disparate units

## Key Findings
* **Data Standardization:** Cleaned and reduced over **766,000 raw rows** down to **65,781 country-level observations** across 71 distinct series in a normalized SQL database.
* **SDG 9 Digital Growth:** Technological infrastructure metrics led all four goals in annual growth, with **5G network coverage up +33.6%** and **4G coverage up +6.7%**, alongside steady growth in manufacturing value added per capita (**+1.8%**).
* **Policy & Waste Shifts:** Sustainable consumption policies (**+30.2%**) and per-capita e-waste recycling (**+7.5%**) saw strong gains, while traditional waste metrics declined alongside tightening regulations.
* **Key Gaps:** Physical infrastructure volumes and reporting in developing regions lagged behind digital gains, while labor metrics in SDG 8 showed concerning rises in fatal occupational injuries and informal employment.

## Visuals
#### Plot representing the country progress across each SDG with the number of observations for each
<img width="1189" height="590" alt="image" src="https://github.com/user-attachments/assets/21fc7bb3-d300-4022-825f-6df5a16b750d" />

#### An overview of the performance of SDG 9
<img width="1100" height="600" alt="SDG 9 plot" src="https://github.com/user-attachments/assets/60d8b7c8-8953-48de-9777-9a8b1459acb6" />


## Files in This Repo
*  — Jupyter Notebook containing the Python data cleaning, SQL database setup, and trend analysis code.
* `[your_report_name.pdf]` — Final written report summarizing methodology and cross-goal findings *(remove this line if you aren't uploading a PDF)*.
