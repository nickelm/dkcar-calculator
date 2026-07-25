# Bilvalg — buying and leasing cars in Denmark

Two dashboards working the same question at two points in 2026, plus a landing page comparing them.

**Live:** [https://nickelm.github.io/dkcar-calculator/](https://nickelm.github.io/dkcar-calculator/)

| Page | What it does |
|---|---|
| `index.html` | Landing page — navigation and a summary of what changed between February and summer |
| `feb2026.html` | Private lease calculator. 8 family EVs, lease only, mileage-surcharge model |
| `summer2026.html` | Buy or lease. 7 small EVs, full purchase financing, resale value and true cost over four years |

Each page is a single self-contained HTML file with no build step and no dependencies beyond Google Fonts — open one directly in a browser, or serve the folder. Car data and quotes are edited in the `<script>` block near the top of each dashboard.
