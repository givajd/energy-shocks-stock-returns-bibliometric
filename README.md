# Energy Price Shocks & Stock Returns: A Bibliometric Analysis

How have researchers studied the link between energy price shocks and company share prices, and how has the field changed?
I searched Scopus, mapped **783 documents (1988–2026)** and analysed growth, leading countries, authors and topic clusters with VOSviewer.

![Scopus](https://img.shields.io/badge/Data-Scopus-E9711C?style=flat) ![VOSviewer](https://img.shields.io/badge/Tool-VOSviewer-2E7D32?style=flat) ![Documents](https://img.shields.io/badge/Documents-783-0A66C2?style=flat)

---

## Key findings

| Metric | Result |
|---|---|
| Documents found | **783** |
| Peak year | **2021** (90 papers) |
| Growth 2009 → 2021 | 18 → 90 papers, about **14% per year** |
| Top countries | USA 124 · China 105 · India 69 |
| Keyword clusters | **9** (244 keywords) |
| Most productive author's share | about **1.5%** of all papers |

- **Growth:** before 2008 the field produced only 0–7 papers a year. After the financial crisis it grew steadily, and output more than doubled from 2018 (40) to 2021 (90), in the years of the COVID-19 oil crash and Europe's gas price spike.
- **Who publishes:** large energy importers, exporters and energy-sensitive economies lead (USA, China, India, Australia, Turkey, UK).
- **How the topics changed:** older work (around 2016–2018) centres on oil supply and linear models such as VAR. Recent work (around 2021–2022) focuses on COVID-19, geopolitics, policy uncertainty and climate policy, using methods such as quantile regression and NARDL that capture uneven effects.
- **A spread-out field:** no single author dominates; the top author (A.A. Salisu, 12 papers) holds about 1.5% of output. R.A. Ratti's 10 papers are the most cited (2,361 citations).

> Note: 2026 shows only 27 papers because the data was collected on 21 Nov 2026, so the drop at the end of the chart is not a real decline.

---

## Figures

**1. Publications per year**
![Publications per year](figures/01_publications_per_year.webp)

**2. Top 10 countries**
![Top countries](figures/02_top_countries.jpg)

**3. Keyword co-occurrence network (9 clusters)**
![Keyword network](figures/03_keyword_network.jpg)

**4. Keyword overlay by average publication year**
![Keyword overlay](figures/04_keyword_overlay_by_year.jpg)

---

## Method

**Database:** Scopus · **Search date:** 21 Nov 2026 · **Field:** title, abstract, keywords · **Filters:** none

```
TITLE-ABS-KEY("Energy price Shock*" OR "Oil Price*" OR "Electricity price volatility")
AND TITLE-ABS-KEY("share price*" OR "stock return*")
```

**VOSviewer settings:** bibliographic data from the Scopus CSV export · co-occurrence · all keywords · full counting · minimum 5 occurrences · 244 keywords selected · none removed.

**Steps**
1. Built the search query in two keyword blocks (energy shock terms AND stock market terms).
2. Used Scopus "Analyze results" for publications per year, countries and authors.
3. Exported all 783 records and built the keyword network and overlay maps in VOSviewer.
4. Interpreted the clusters and the shift in topics over time.

---

## Why it matters for business

Energy-intensive companies (manufacturing, logistics, chemicals) face energy cost shocks directly in their operating costs and supply chains. The research shift from "what does an oil price change do?" to "what happens when a crisis and a policy shift hit together?" is much closer to the risk these companies manage today, and it is the part of this field I find most interesting to research further.

---

*Author: [Givaj Dilshan](https://www.linkedin.com/in/givaj-dilshan-92b17b190/) · Supply Chain & Logistics Professional · MBA Candidate, Riga*
