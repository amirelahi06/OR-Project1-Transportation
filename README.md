# OR Project 1 — Optimal Transportation
## Amirhosein Roohollahi — 810102458

## Contents
- `OR_Project1.ipynb` — complete notebook (Parts A–E), already executed (outputs included).
- `results/` — CSV tables (`nominal_validation`, `scalability_raw`, `scalability_summary`, `scalability_slopes`, `operational_sensitivity`) and `summary.json`.
- `figures/` — PNG figures used in the report.
- `report/` — `report.tex` / `report.pdf` (English report, no code) + generated tables and figures.
- `AI_prompts.txt` — exact prompts used.

## Run
```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute OR_Project1.ipynb --output OR_Project1_executed.ipynb
```
(takes ~30 s; the notebook writes `results/` and `figures/` next to itself).

## Seeds
Scalability study: `Q = 458`, seeds `458, 459, 460, 461, 462`; instances generated with `numpy.random.default_rng(seed)`.

## Reference solver
CVXPY + HiGHS (`highspy`), primal/dual feasibility tolerance 1e-9. Own algorithms: tolerance 1e-9.

## Report
`cd report && pdflatex report.tex` (run twice). Replace the GitHub placeholder in the footnote of the Overview by the real repository URL.
