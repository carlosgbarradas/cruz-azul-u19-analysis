# Ball Recoveries by Position – Cruz Azul F.C. U19

Statistical analysis for Cruz Azul F.C. (Tec de Monterrey, MA1001B). Our team was selected as a finalist and presented the results to the club.

**Question:** Do center backs, defensive midfielders and forwards differ in ball recoveries per 90 minutes?

**Main results (181 eligible players):**
- Center backs 7.25, defensive midfielders 6.25, forwards 1.71 recoveries per 90
- All three positions differ (Welch 95% CIs); robust to team-level bootstrap and a 360-minute threshold
- Negative binomial fits match counts much better than Poisson
- One tournament is not enough to reliably judge an individual player

**Files:**
- [`cruz_azul_analysis.ipynb`](cruz_azul_analysis.ipynb) – full analysis (in Spanish)
- [`PechaKucha_equipo_05_cruz_azul_FINAL.pdf`](PechaKucha_equipo_05_cruz_azul_FINAL.pdf) – final presentation (in Spanish)

**Tools:** Python, Pandas, NumPy, SciPy, Matplotlib, Jupyter

**Team:** Carlos García Barradas, José Carlos Rivero Paredes, Valeria Alexandra Cruz Velásquez

*The dataset (synthetic, provided by Cruz Azul for teaching) is not included.*
