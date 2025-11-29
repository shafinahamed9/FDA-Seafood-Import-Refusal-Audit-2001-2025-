# 🐟 FDA Seafood Import Safety Audit (2001–2025)

**Author:** Md Shafin Ahamed  
**Focus:** Aquaculture & Wild-Caught Fishery Risks  
**Data:** Filtered FDA Refusal Logs (Human Food)  
**Timeframe:** 25 Years (2001–2025)  
 
---

### 📋 Executive Summary
Seafood represents one of the most critical risk vectors in the global food supply chain due to its dependency on strict cold-chain management (to prevent histamine formation) and the intensive nature of aquaculture (raising concerns about veterinary drug residues).

This audit isolates the **Seafood category** from over 200,000 FDA refusal records to pinpoint specific origin hotspots and violation trends that Quality Assurance managers must monitor.

---

### 🔍 Key Findings

#### 1. The "Aquaculture" Risk Leaders
* **Insight:** A small group of nations accounts for the majority of refusals. This correlates with large-scale aquaculture (shrimp/fish farming) hubs.
* **The Data:** The chart below highlights the top offenders and their share of total rejections.
![Top 10 Seafood Refusals](Top10_Seafood_Refusals_with_Percentage.png)

#### 2. Critical Violation Types (The "Why")
My analysis decomposed the specific legal charges for rejection:
* **🥇 #1 Cause: "Filthy" (Section 402(a)(3)):** This is the dominant violation. In seafood, "Filthy" typically indicates decomposition (rotting) due to temperature abuse in the supply chain.
* **🥈 #2 Cause: Salmonella:** A persistent pathogen risk in processing.
* **⚠️ Special Risk: Veterinary Drugs:** A significant number of refusals are linked to antibiotic residues, which are banned in major markets but sometimes used in overseas farming.
![Refusal Reasons](10_Seafood_Refusal_Reasons_Vertical.png)

#### 3. Strategic Trend Analysis (The "Most Important" View)
* **Insight:** By isolating the **Top 5 Countries** and **Top 10 Reasons** over time, we can see specific volatility in enforcement. This graph reveals how specific issues (like antibiotic crackdowns or Salmonella outbreaks) drive spikes in refusals for key trading partners.
![Key Trend Analysis](Seafood_Top5_Countries_Top10_Reasons_LineGraph.png)

#### 4. The "Big 7" Historical Context
* **Global Context:** Tracking the top 7 exporting nations over 25 years reveals shifting enforcement patterns. Note the volatility in refusals from major Asian exporters compared to the relatively flat trend lines of others.
* **2020 Impact:** The data shows the characteristic "COVID Dip" where inspections—and thus refusals—dropped due to global lockdowns.
![Historical Trends](Top7_Countries_Refusals_Trend_2001_2025.png)

---

### 💻 How to Run This Analysis
1.  **Clone** this repository.
2.  **Install** dependencies: `pip install pandas seaborn matplotlib`
3.  **Run** the Jupyter Notebook: `FDA_Seafood_Import_Audit.ipynb` 
