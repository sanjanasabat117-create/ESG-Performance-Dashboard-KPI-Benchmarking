# 🌿 Nestlé ESG Performance Analysis (2018–2025)

> An independent ESG analysis of Nestlé S.A.'s sustainability KPIs across climate, water, biodiversity, packaging, and governance — built as a portfolio project using publicly disclosed corporate data.

**Analyst:** Sanjana Sabat | sanjanasabat078@gmail.com  
**Frameworks:** GRI | SASB (FB-PF) | SBTi | GHG Protocol | TCFD | TNFD  
**Data Source:** Nestlé Sustainability Report 2025 – Appendix 4 (Public Disclosure)  
**Tools:** Python · Pandas · Matplotlib · Seaborn · Jupyter Notebook

---

## 📁 Project Structure

```
nestle_esg_project/
├── data/
│   └── nestle_esg_kpis.csv          # Structured KPI dataset (80+ indicators, 2018–2025)
├── notebooks/
│   └── nestle_esg_analysis.ipynb    # Full analysis notebook (14 sections)
├── reports/
│   └── nestle_esg_report_2025.md    # Written analysis report
├── visualizations/
│   ├── 01_ghg_trend.png             # Scope 1/2/3 GHG trajectory
│   ├── 02_ghg_by_commodity.png      # Commodity-level GHG reduction waterfall
│   ├── 03_scope3_breakdown.png      # All 15 Scope 3 categories (2025)
│   ├── 04_energy_transition.png     # Renewable energy & fleet electrification
│   ├── 05_water_resources.png       # Water balance & stewardship metrics
│   ├── 06_deforestation_free.png    # Deforestation-free sourcing by commodity
│   ├── 07_responsible_sourcing.png  # Responsible sourcing KPI trends
│   ├── 08_packaging_circular.png    # Circular economy & plastic metrics
│   ├── 09_governance_speakup.png    # Speak Up system analysis
│   └── 10_esg_scorecard.png         # ESG performance scorecard dashboard
└── README.md
```

---

## 🔍 What This Project Covers

### 1. 🌡️ Climate Change & GHG Emissions
- Scope 1, 2 (market-based and location-based), and Scope 3 trajectory from 2018–2025
- All 15 GHG Protocol Scope 3 categories mapped for 2025
- SBTi FLAG vs. non-FLAG emissions breakdown
- Carbon removals growth analysis (0.25 → 3.31 MtCO2e)
- GHG reduction by commodity — identifying leaders (cocoa: −46.5%) and laggards (animal fats: −1.0%)

### 2. ⚡ Energy Transition
- Renewable energy share trend (30.6% → 40.6%)
- Renewable electricity at manufacturing sites (78.4% → 98.6%)
- Coal consumption decline (−41% YoY)
- Fleet electrification progress (41% → 60.3%)

### 3. 💧 Water Resources
- Water balance (withdrawn, consumed, discharged) 2022–2025
- High water-stress region exposure analysis (53.5% of consumption)
- AWS-certified sites growth (21 → 39)
- Nestlé Waters volumetric benefits (2.3M → 14.1M m³)

### 4. 🌱 Biodiversity & Responsible Sourcing
- Deforestation-free sourcing across 7 commodities (GRI 101-6)
- Cocoa supply chain improvement: 42.3% → 91.7% deforestation-free
- Regenerative agriculture adoption: 6.8% → 27.6%
- Responsible sourcing scorecard across 5 key metrics

### 5. ♻️ Circular Economy & Packaging
- Recycled content in plastic packaging: 7.7% → 20.6%
- Virgin plastic reduction: 28% vs. 2018 baseline
- Packaging recyclability, reusability, compostability trends
- Plastic type composition shifts (laminates decline: 17.2% → 11.6%)

### 6. 🏛️ Governance & Business Conduct
- Speak Up system: 3,753 reports, 759 substantiated cases (2025)
- Category-level misconduct analysis (abuse of power, bribery, harassment)
- Substantiation rate and closure rate trends
- Political contributions disclosure (GRI 415-1)

---

## 📊 Key Findings

| KPI | 2018 Baseline | 2025 | Change |
|-----|--------------|------|--------|
| Total Gross GHG | 87.09 MtCO2e | 69.04 MtCO2e | **−20.7%** |
| Net GHG Reduction | — | — | **−24.5% vs baseline** |
| Renewable Electricity (Sites) | 78.4% | 98.6% | **+20.2pp** |
| Recycled Content in Plastic | 7.7% | 20.6% | **+12.9pp** |
| Deforestation-Free Sourcing | — | 96.7% | — |
| Cocoa GHG Reduction | — | −46.5% | Best-performing commodity |
| Animal Fats GHG Reduction | — | −1.0% | Laggard category |
| Water Benefits (Nestlé Waters) | 2.3M m³ | 14.1M m³ | **+513%** |

---

## ⚠️ ESG Risk Flags Identified

1. **Animal Fats & Meat** — Only category with near-zero GHG reduction vs. 2018 baseline
2. **Water Stress Exposure** — 53.5% of consumption in high-stress regions
3. **Responsible Sourcing Gap** — Only 49.8% of key ingredients are responsibly sourced
4. **Governance** — 49% rise in Speak Up reports (2022–2025); abuse of power is the #1 category

---

## 🛠️ How to Run

```bash
# Clone the repository
git clone https://github.com/sanjanasabat117-create/nestle-esg-analysis.git
cd nestle-esg-analysis

# Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Launch the notebook
jupyter notebook notebooks/nestle_esg_analysis.ipynb
```

---

## 📋 Framework Mapping

| Framework | Indicators Covered |
|-----------|-------------------|
| GRI 302 | Energy consumption (factories) |
| GRI 303 | Water withdrawal, consumption, discharge |
| GRI 305 | Scope 1, 2, 3 GHG emissions + removals |
| GRI 306 | Waste and packaging |
| GRI 301 | Materials and recycled content |
| GRI 2-26 | Governance — Speak Up system |
| GRI 415 | Political contributions |
| SASB FB-PF | Food & Beverage sector-specific metrics |
| SBTi | FLAG and Net Zero trajectory |
| GHG Protocol | All 15 Scope 3 categories |

---

## 📌 Methodology Notes

- All data is sourced from Nestlé's publicly available 2025 Sustainability Report (Appendix 4)
- No proprietary or non-public data used
- Data structured from a tab-delimited KPI table into a clean CSV format
- Analysis uses Python (Pandas, Matplotlib, Seaborn) — no paid tools required
- This is an independent academic portfolio project — not affiliated with Nestlé S.A.

---

## 👤 About the Analyst

**Sanjana Sabat** — Data Analyst & ESG/Sustainability Analyst  
📧 sanjanasabat117@gmail.com  
📱 +91 7852980046  
🐙 GitHub: [sanjanasabat117-create](https://github.com/sanjanasabat117-create)

*Certifications: CFI Introduction to ESG | EY Climate Change Job Simulation*  
*Tools: Python · Power BI · Excel · GRI · BRSR · TCFD · CDP*

---

> *"ESG analysis is only as credible as the methodology behind it. Every data point in this project is traceable to a public corporate disclosure."*
