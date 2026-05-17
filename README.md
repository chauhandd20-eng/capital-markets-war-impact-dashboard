# 📊 Indian Capital Markets — Geopolitical Risk Dashboard
### How the Iran-Israel-US War of 2026 Impacted Indian Markets

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Data Sources](https://img.shields.io/badge/Data%20Sources-NSE%20%7C%20RBI%20%7C%20Investing.com-blue?style=for-the-badge)

---

## 🎯 Project Overview

This project is an end-to-end **Capital Markets Analytics Dashboard** built in Power BI, analyzing the real-world impact of the 2026 Iran-Israel-US geopolitical conflict on Indian financial markets across four asset classes — **Equity, Foreign Exchange, Commodities and Fixed Income**.

The dashboard tells a data-driven story of how a Middle East war triggered a chain reaction that shook Indian markets — from crude oil spikes to rupee depreciation to sector-level winners and losers.

**Built by:** AVP Business Analyst | Capital Markets | Barclays  
**Tools:** Microsoft Power BI Desktop, Microsoft Excel  
**Data Period:** May 2024 – May 2026  
**Last Updated:** May 2026

---

## 🌍 The Story Behind the Data

On **28 February 2026**, the United States and Israel launched coordinated airstrikes on Iran (Operation Epic Fury). What followed was a cascade of events that reverberated across global financial markets:

| Date | Event | Market Impact |
|------|-------|--------------|
| 07 Oct 2023 | Hamas attacks Israel | Moderate — -1% |
| 14 Apr 2024 | Iran's first direct missile attack on Israel | Negative — -1.5% |
| 01 Oct 2024 | Iran launches 180 ballistic missiles at Israel | Very Negative — -1.8% |
| 28 Feb 2026 | US & Israel launch Operation Epic Fury on Iran | Severe — -4.2% |
| 04 Mar 2026 | Iran closes Strait of Hormuz | Severe — -3.8% |
| 10 Mar 2026 | Brent Crude crosses $120 per barrel | Severe — -2.9% |
| 15 Mar 2026 | UAE refineries attacked, force majeure declared | Severe — -3.1% |
| 25 Mar 2026 | FII outflows cross ₹1 lakh crore | Severe — -2.1% |
| 08 Apr 2026 | US-Iran ceasefire announced | Positive — +3.4% |
| 15 Apr 2026 | Strait of Hormuz partially reopened | Positive — +2.8% |

---

## 📈 Dashboard Pages

### Page 1 — Nifty Story
**Nifty 50 price trend (May 2024 – May 2026) with war event timeline**

- Line chart showing Nifty 50's complete 2-year journey from 22,000 to 26,000 peak and back
- Complete war events table with dates, categories and market impact
- Key Finding: Nifty fell over 10% in March 2026. FII outflows crossed ₹1.61 lakh crore — the worst monthly sell-off on record. Strong domestic mutual fund buying cushioned the fall, limiting losses to ~3% by April 2026.

### Page 2 — Oil & Rupee Connection
**Brent Crude vs USD/INR — Proving the correlation**

- Brent Crude line chart: flat at $80 → dramatic spike to $120+ in March 2026
- USD/INR line chart: gradual rise from ₹83 → sharp spike to ₹95 during the war
- Both lines spike at exactly the same point — visual proof of the oil-rupee correlation
- Key Finding: India imports 89% of its oil, making it uniquely vulnerable to Middle East conflicts. Every $10 rise in crude costs India approximately $15 billion more annually in import bills.

### Page 3 — Sector Scorecard
**Winners vs Losers — Same industry, opposite impact**

| Stock | Sector | War Impact | Why |
|-------|--------|-----------|-----|
| 🔴 IndiGo | Aviation | Loser | Jet fuel costs surged with crude |
| 🔴 HPCL | Oil Marketing | Loser | Buys crude at $120, sells at controlled prices |
| 🟢 ONGC | Upstream Oil | Winner | Sells crude at $120 — revenue surges |
| 🟢 Infosys | IT | Relative Winner | Rupee depreciation boosts export revenue |
| 🟡 Sun Pharma | Pharma | Defensive | People don't stop buying medicines — stable |

- Key Finding: War created opposite impacts in the same sector. ONGC (upstream) gained as crude hit $120+, while HPCL (downstream) was squeezed by high input costs and government-controlled selling prices.

---

## 🗂️ Data Sources

All data is publicly available and free to download:

| File | Source | Description |
|------|--------|-------------|
| nifty50.xlsx | [Investing.com](https://in.investing.com) | Nifty 50 daily prices |
| brent_crude.xlsx | [Investing.com](https://in.investing.com) | Brent Crude daily prices |
| usd_inr.xlsx | [Investing.com](https://in.investing.com) | USD/INR daily exchange rate |
| eur_inr.xlsx | [Investing.com](https://in.investing.com) | EUR/INR daily exchange rate |
| gbp_inr.xlsx | [Investing.com](https://in.investing.com) | GBP/INR daily exchange rate |
| gsec_yield.xlsx | [Investing.com](https://in.investing.com) | India 10-Year G-Sec yield |
| repo_rate.xlsx | Manual | RBI Repo Rate policy decisions |
| indigo.xlsx | [Investing.com](https://in.investing.com) | IndiGo stock price history |
| hpcl.xlsx | [Investing.com](https://in.investing.com) | HPCL stock price history |
| ongc.xlsx | [Investing.com](https://in.investing.com) | ONGC stock price history |
| infosys.xlsx | [Investing.com](https://in.investing.com) | Infosys stock price history |
| sun_pharma.xlsx | [Investing.com](https://in.investing.com) | Sun Pharma stock price history |
| events_table.xlsx | Manual | Key war events and market impact |

---

## 🏗️ How to Reproduce This Project

### Prerequisites
- Microsoft Power BI Desktop (free download from powerbi.microsoft.com)
- Microsoft Excel

### Steps
1. Clone this repository
2. Download all Excel data files from the sources listed above (May 2024 – May 2026)
3. Open Power BI Desktop
4. Click **Get Data → Excel Workbook** and load each file
5. In Power Query, keep only **Date, Price, Change%** columns for market data files
6. Load all 13 tables and build the 3 dashboard pages as described above
7. Apply the **Innovate** dark theme from View → Themes

---

## 💡 Key Learnings & Insights

### The Oil-Rupee-Market Chain Reaction
```
War escalates in Middle East
    → Strait of Hormuz closes
        → Brent Crude spikes to $120+
            → India's import bill surges
                → Rupee weakens (₹84 → ₹95)
                    → Inflation rises
                        → FIIs exit India
                            → Nifty falls 10%+
```

### Why India is Uniquely Vulnerable
- India imports **89% of its crude oil** — highest dependency among major economies
- The Middle East supplies over **65% of India's oil imports**
- Every $10 rise in crude costs India approximately **$15 billion** more annually
- Rupee weakness compounds the problem — India pays more dollars AND each dollar costs more rupees

### The Upstream vs Downstream Divide
The most interesting finding: **same commodity, opposite stock movements**
- ONGC (extracts oil) → Higher crude price = higher revenue = **stock rises**
- HPCL (refines oil) → Higher crude price = higher costs, controlled selling price = **stock falls**
- This is the classic upstream vs downstream divide in Capital Markets analysis

---

## 📊 Skills Demonstrated

- **Power BI** — Data loading, Power Query transformation, DAX, visualizations, themes
- **Data Analysis** — Multi-source data integration, trend analysis, correlation analysis
- **Capital Markets Domain** — Equity, FX, Commodities, Fixed Income analysis
- **Geopolitical Risk Analysis** — Understanding macro-market linkages
- **Data Storytelling** — Converting raw data into a narrative with business insights

---

## 👤 About the Author

**AVP Business Analyst | Capital Markets | 13 Years Experience**  
Domain: Capital Markets & Trading | Barclays  
Currently upskilling in Data Analytics & Power BI

Connect on LinkedIn: *[Your LinkedIn URL]*

---

## 📄 License

This project uses publicly available market data for educational and portfolio purposes only. All data belongs to their respective sources (NSE, RBI, Investing.com).

---

*If you found this project useful, please ⭐ star this repository!*
