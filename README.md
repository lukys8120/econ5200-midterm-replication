# Replicating Card (1995) on the return to schooling

How much does an extra year of school raise wages? Card (1995) answered this by comparing men who grew up near a four-year college with men who did not. I rebuilt the result and tested it.

**Answer:** I matched the headline estimate, 0.1315 against the published 0.132. It holds up to some checks, but one casts doubt on a key assumption.

Midterm project, ECON 5200, Northeastern University, Fall 2026. The full report is in [`report/`](report/).

## What I found

| Check | Result |
|---|---|
| Is college proximity a strong enough predictor of schooling? | Moderately. F = 13.3, above the old rule of 10 but well below the stricter 104.7 |
| Does the result survive a method built for weak predictors? | Yes. The 95% interval is 0.025 to 0.284, which excludes zero |
| Does it hold with family background added? | Unclear. The estimate falls to 0.083 on a smaller sample, and the interval includes zero |
| Is proximity unrelated to ability? | Not fully. It does not predict IQ (p = 0.22), but it does predict a second test score, KWW (p = 0.019) |

The last check is a warning sign, not proof. Some men were already in college when the score was measured.

## Run it

Python 3.11 or newer:

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python reproduce.py
```

`reproduce.py` downloads the data, runs both notebooks and prints the headline table. It takes about 10 seconds once the packages are installed.

## Files

| Path | What it is |
|---|---|
| `notebooks/01_positioning_and_replication.ipynb` | The replication. No AI used |
| `notebooks/02_robustness.ipynb` | The four added checks |
| `output/` | Tables and figures, including `headline_table.csv` |
| `report/` | The report as a PDF |
| `ai-appendix.md` | Where and how AI was used, with transcripts |
| `AUDIT.md` | Course instructions for the peer audit |

## Data and paper

- **Data:** `card.dta` from Scott Cunningham's [Causal Inference: The Mixtape](https://github.com/scunning1975/mixtape), 3,010 men from the National Longitudinal Survey of Young Men. It is downloaded, not stored here.
- **Paper:** Card, D. (1995). "Using Geographic Variation in College Proximity to Estimate the Return to Schooling." In Christofides, Grant and Swidinsky (eds.), *Aspects of Labour Market Behaviour*, pp. 201–222. University of Toronto Press.

## Use of AI

The positioning and replication sections were done without AI. AI (Claude) helped with code and explanations for the added checks, and with setting up the repository. The interpretations of the checks are my own. Details are in [`ai-appendix.md`](ai-appendix.md).
