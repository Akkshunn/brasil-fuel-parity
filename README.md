# Brazil Fuel Parity Analysis — Is Ethanol Worth It? (1st Semester 2026)

## Background

India recently introduced E20 (20% ethanol-blended fuel), which got me curious about how ethanol pricing works in a country where it's already mainstream. Brazil runs largely on flex-fuel vehicles and ethanol is widely available, so I wanted to find out: **when and where was ethanol actually worth buying over gasoline in Brazil?**

The common rule of thumb in Brazil is that ethanol is worth it when its price is at or below **70% of gasoline's price** (the 70% rule). This comes from the energy content difference between the two fuels — ethanol has roughly 70% of the energy density of gasoline, so if ethanol costs more than 70% of gasoline's price per litre, you end up refuelling more often and spending more overall. Some analysts use a looser 72.5% cutoff.

---

## Data Source

**National Agency of Petroleum, Natural Gas and Biofuels (ANP)** : Ministry of Mines and Energy, Brazil [ANP historical fuel price data](https://www.gov.br/anp/pt-br/centrais-de-conteudo/dados-abertos/serie-historica-de-precos-de-combustiveis)

The raw data is not included in this repo because of its size. To rerun the notebook, download [1º semestre de 2026](https://www.gov.br/anp/pt-br/centrais-de-conteudo/dados-abertos/arquivos/shpc/dsas/ca/ca-2026-01.zip) under "Combustíveis automotivos", unzip it, and save the CSV as `data/anp_2026_h1.csv`.

- Dataset: Retail fuel prices, 1st semester 2026 (January–June)
- Products analysed: Ethanol (ETANOL) and Regular Gasoline (GASOLINA)
- Coverage: 26 Brazilian states and DF

---

## Questions Answered

| # | Sub-question |
|---|---|
| SQ1 | What was the national parity over the full semester? |
| SQ2 | Which states had semester parity at or below 70%? |
| SQ3 | How did parity move over time, nationally and by state? |
| SQ4 | Do conclusions change if the cutoff moves from 70% to 72.5%? |

---

## Key Findings

### SQ1 — National Parity
Median ethanol R$ 4.69/L, median gasoline R$ 6.54/L. National parity was **71.7%** : above the 70% line, so nationally ethanol was *not* worth buying over the full semester.

![Retail price distribution: ethanol vs gasoline](images/retail_price_distribution.png)

### SQ2 : Parity by State
Only **4 of 27 states** were at or below 70% on a semester median basis: MS (66.3%), SP (67.1%), MT (68.7%), PR (69.5%).

![Ethanol/gasoline parity by state](images/ethanol_gasoline_price_parity_by_state.png)

### SQ3 — Parity Over Time
Nationally, weekly parity peaked near 0.757 in mid-February, crossed below 0.70 in the week ending 17 May, and stayed below through June (~0.665) :  8 straight weeks with no rebound.

![Weekly parity fluctuation](images/weekly_parity_fluctuation.png)

By state, 7 states crossed below 0.70 at some point (MS all 6 months; SP from March; MT and PR from April; GO, DF, MG from May), with no rebounds after crossing.

![Parity by state and month](images/ethanol_gasoline_price_parity_by_state_and_month.png)

### SQ4 — Sensitivity to the Cutoff
Moving the cutoff to 72.5% flips the national result to ethanol-favorable and doubles the qualifying state count from 4 to 8 (adding RR, AC, GO, MG). The headline conclusion is sensitive to the exact threshold chosen.

| State | Valid months | Low months (0.70) | Low months (0.725) | Added |
|-------|:---:|:---:|:---:|:---:|
| MS | 6 | 6 | 6 | 0 |
| MT | 6 | 3 | 6 | +3 |
| PR | 6 | 3 | 6 | +3 |
| SP | 6 | 4 | 5 | +1 |
| AC | 5 | 0 | 4 | +4 |
| DF | 6 | 2 | 2 | 0 |
| GO | 6 | 2 | 2 | 0 |
| MG | 6 | 2 | 2 | 0 |
| BA | 6 | 0 | 2 | +2 |
| AM | 6 | 0 | 1 | +1 |
| PI | 6 | 0 | 1 | +1 |
| RR | 2 | 0 | 1 | +1 |
| SC | 6 | 0 | 1 | +1 |
| SE | 6 | 0 | 1 | +1 |

*All 14 states with at least one low month under either cutoff. AC gains the most (+4) — it sat just above 0.70 all along, so a small threshold change flips it.*


## Main Takeaway

> Nationally, ethanol was not worth buying in the first half of 2026 under the 70% rule. MS was ethanol-favorable in every month. SP joined from March, MT and PR from April, and GO, DF and MG from May. SP, MT and PR were below 0.70 on their semester median, but not in every month. And once parity crossed below 0.70, nationally or by state, it stayed there with no rebounds. The trend was moving in ethanol's favour as the semester ended.

---

## Limitations & Assumptions

- **Causes are not analysed.** This project reports *what* happened and *when*, not *why*. It does not explain price movements (harvest timing, taxes, local supply) or forecast future parity.
- **Low-sample states.** Some states have very few readings: AP had only 22 ethanol readings across the semester, so its figures are unreliable and treated with caution.
- **The 30-reading rule is a chosen threshold.** State-months with fewer than 30 readings per fuel were dropped (11 of 162). This is a judgement call to keep medians reliable, not an official standard.
- **Median, not mean.** Retail prices have outliers, so medians are used throughout. Semester medians and monthly medians answer different questions and are not directly comparable.
- **Scope is deliberately narrow.** Only ethanol and gasoline retail prices are analysed. Diesel, GNV, wholesale prices, and additized gasoline are excluded.

---

## Tools Used

`pandas` · `numpy` · `matplotlib` · `seaborn`

## Skills Demonstrated

- Data cleaning (mixed date formats, Portuguese headers, encoding, null handling)
- Filtering and aggregation with pandas (`groupby`, `unstack`, `agg`)
- Time series resampling (weekly and monthly)
- Data validation (30-reading minimum rule)
- Sensitivity analysis (threshold comparison)
- Visualization with seaborn and matplotlib (boxplot, bar chart, line chart, heatmap)

---

## Repository Contents

```
brasil-fuel-parity/
├── data/
│   └── Preços semestrais - AUTOMOTIVOS_2026.01.csv   # raw ANP data
├── images/
│   ├── retail_price_distribution.png
│   ├── ethanol_gasoline_price_parity_by_state.png
│   ├── weekly_parity_fluctuation.png
│   └── ethanol_gasoline_price_parity_by_state_and_month.png
├── ANP.ipynb                                          # analysis notebook
└── README.md
```
