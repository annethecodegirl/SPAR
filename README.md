# The fiscal costs of AI-related job displacement in Germany

*A calibrated scenario analysis, 2026–2035*

**Anushka Mukherjee** · Halle Institute for Economic Research (IWH)  
[SPAR](https://sparai.org/) Fall 2026 · Mentor: Pavel Kocourek

[Read the final report (PDF)](final-report/Anushka_Mukherjee_SPAR_Fall_2026.pdf) · [Explore the dashboard](https://aifiscaldashboard.vercel.app/research-germany?scenario=iab-duration-baseline-v1#nx-study-comparison) · [Download the LaTeX source and replication files (ZIP)](https://raw.githubusercontent.com/annethecodegirl/SPAR/9f68dbb0a2caea827a269412074d49746de4a7a4/final-report/Anushka_Mukherjee_SPAR_Fall_2026_Source_and_Replication_v2.zip)

**How many workers could lose their jobs as AI spreads through German workplaces, and what would that mean for public finances?** In the main scenario, 1.61 million workers leave their starting jobs over ten years. Faster adoption brings that same number of displacements forward by five years, to the end of 2030.

![Cumulative displacement across three adoption paths. Under faster adoption, displacement reaches 1.61 million workers in 2030. The main path reaches that level in 2035.](final-report/displacement-by-adoption.svg)

## How the pace of adoption changes the results

The model follows 34.84 million employees covered by social insurance in 14 industries. It holds AI capabilities constant and compares three adoption paths with a reference case in which workplace AI adoption stays at its 2025 level. These are conditional simulations. The model excludes productivity gains and job creation elsewhere in the economy.

| Adoption path | Employees at AI-using workplaces in 2035 | Workers displaced over 2026–2035 | Additional fiscal cost |
|:---|---:|---:|---:|
| Slower | 64.1% | 971,227 | €29.86 billion |
| **Main** | **80.3%** | **1,611,176** | **€52.67 billion** |
| Faster | 93.6% | 2,121,943 | €75.80 billion |

*Source: Table 1 of the report. Costs include additional public spending and lost tax and social contribution receipts, in undiscounted 2024 euros.*

Manufacturing, trade and business services account for about **45% of displacement** on the main path. Each worker can lose their starting job only once. The model assumes half move directly to another job and half enter unemployment.

## Why unemployment duration matters

In the main scenario, €34.86 billion of the €50.83 billion in unemployment costs accrues after the first year of a spell. A further €1.84 billion in lost receipts comes from lower pay after re-employment. The model assumes a 15% pay cut for six months for workers returning from unemployment.

The [dashboard comparison](https://aifiscaldashboard.vercel.app/research-germany?scenario=iab-duration-baseline-v1#nx-study-comparison) holds monthly unemployment entries fixed. Raising the monthly job-finding rate from 5.65% to 6.65% during the first year of each spell lowers the ten-year total from **€52.67 billion to €47.79 billion**. Both scenarios assume a monthly rate of 1.30% from month 13 onward.

For budget planning, the employment gap in 2035 alone leaves three questions open. How many workers enter unemployment each year? How long do they stay out of work? What do they earn when they return?

## Reproduce the results

1. Download and extract the [source and replication ZIP](https://raw.githubusercontent.com/annethecodegirl/SPAR/9f68dbb0a2caea827a269412074d49746de4a7a4/final-report/Anushka_Mukherjee_SPAR_Fall_2026_Source_and_Replication_v2.zip).
2. Extract `SPAR_Germany_Replication_2026-12-14.zip` inside it. Open a terminal in the folder containing the two scripts.
3. Run the following commands with Node.js 20 or later. No additional packages or network access are required.

```sh
node reproduce.cjs
node reproduce-adoption.cjs
```

The first command verifies the seven archived model files and prints the job-finding comparison for Table 2. The second writes `verified-adoption-results.json` with the adoption scenarios for Table 1 and the industry ranking. Compare both outputs with the files in `results/`.

The chart above sums the annual displacements in `tmp/spar-figure-2-annual-displacement.json` from the outer ZIP. Figure 1 in the report shows the annual counts.

## Report source

The [final-report folder](final-report/) contains the PDF, chart and source archive. To edit the report, use `main.tex` in the outer ZIP with `germany-map.pdf` beside it. Compile twice with LuaLaTeX or XeLaTeX. The archive’s `README.txt` also explains how to reproduce the PDF layout with Python.

The root-level `report.tex`, `report.pdf` and example files belong to the original SPAR template.
