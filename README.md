# Exoplanet Transit Hunter

End-to-end Python & Machine Learning pipeline that detects exoplanet transits from NASA Kepler light curves, classifies confirmed planets vs. false positives using **zero-leakage physical observables**, ranks unconfirmed NASA candidates, and runs follow-up vetting checks on the top-ranked candidate.

## Project Structure
- `phase1_detect_transit.py` — Downloads NASA Kepler-8 light curve, flattens stellar drift, and detects its orbital period via Box Least Squares (BLS).
- `phase2_train_classifier.py` — Trains Logistic Regression vs. Random Forest on 7,587 labeled Kepler Objects of Interest (KOI) without leakage flags.
- `phase3_score_candidates.py` — Scores 1,977 unconfirmed `CANDIDATE` signals and exports the top 20 to `top_candidates.csv`.
- `phase4_vet_k02449.py` — Stitches 14 Kepler quarters for the #1 ranked candidate (`K02449.01` / `KIC 12208631`) and runs odd/even transit and secondary eclipse checks.

## Phase 1: Transit Detection (`Kepler-8b`)
Detected **3.5239-day** repeating transit dip (~0.9% flux drop) directly from NASA MAST data via BLS periodogram.

[kepler8_transit.png]

## Phase 2: Zero-Leakage Classification
Queried **7,587** labeled KOI signals (`2,748 CONFIRMED`, `4,839 FALSE POSITIVE`) from the live NASA Exoplanet Archive TAP API. Human-vetting flags (`koi_fpflag_*`, `koi_score`) were explicitly excluded to prevent data leakage; the model trains strictly on 9 physical observables.

| Model | ROC-AUC | Accuracy |
| --- | :---: | :---: |
| Baseline Logistic Regression | 0.8375 | — |
| **Random Forest (300 trees)** | **0.9666** | **90%** |

- **Confirmed Exoplanet:** Precision `0.85` · Recall `0.89` · F1 `0.87`
- **False Positive:** Precision `0.94` · Recall `0.91` · F1 `0.92`
- **Top Features:** `koi_prad` (planet radius), `koi_period` (orbital period), `koi_insol` (insolation flux)

[exoplanet_ml_results.png]

## Phase 3: Scoring Unconfirmed Candidates
Scored **1,977** unconfirmed Kepler `CANDIDATE` signals; **284** scored `>= 80%` probability. The top 20 cluster cleanly in the sub-Neptune / super-Earth regime (~2.3–5.8 Earth radii, 16–59 day orbits) while rejecting oversized binary-like signals and ~1-year instrumental artifacts.

- **#1 Ranked Candidate:** `K02449.01` (`97.3%` predicted probability, `53.36 d`, `3.41 R_earth`)
- Full top-20 table saved in [`top_candidates.csv`](top_candidates.csv)

[candidate_scoring.png]

## Phase 4: Follow-Up Vetting (`K02449.01` / `KIC 12208631`)
Stitched **14 available Kepler long-cadence quarters** to inspect the folded signal directly:
- **Odd vs. Even Transit Check:** `677 ppm` (Odd) vs. `658 ppm` (Even) — only a **`19 ppm` (~2.8%) difference**, consistent with a single transiting object rather than an unequal eclipsing binary.
- **Secondary Eclipse Check (Phase = 0.5):** Flat noise baseline around `1.0000`, with no obvious secondary eclipse at this scale.

*Note: High model scores and passed light-curve checks indicate promising candidates—not officially confirmed planets. Full confirmation requires pixel centroid analysis, high-resolution imaging, and radial-velocity mass verification.*

[k02449_vetting.png]

## Run Locally
```bash
pip install -r requirements.txt
python phase1_detect_transit.py
python phase2_train_classifier.py
python phase3_score_candidates.py
python phase4_vet_k02449.py
