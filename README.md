# Exoplanet Transit Hunter

End-to-end Python pipeline that detects exoplanet transits directly from NASA Kepler light curves and classifies confirmed exoplanets vs. false positives using **zero-leakage physical observables**.

## Phase 1: Transit Detection (`phase1_detect_transit.py`)
- Pulls live brightness data for **Kepler-8** via `lightkurve` from NASA's MAST archive.
- Flattens stellar drift and runs a **Box Least Squares (BLS)** periodogram, detecting the orbital period at **3.5239 days** (~0.9% transit depth).

[kepler8_transit.png]

## Phase 2: Planet vs. False Positive Classifier (`phase2_train_classifier.py`)
- Queries **7,587** labeled Kepler Objects of Interest (2,748 `CONFIRMED`, 4,839 `FALSE POSITIVE`) live from the NASA Exoplanet Archive TAP API.
- **Anti-leakage design:** Explicitly excludes human-vetting columns (`koi_fpflag_*`, `koi_score`) and trains strictly on 9 physical observables (`koi_period`, `koi_impact`, `koi_duration`, `koi_depth`, `koi_prad`, `koi_insol`, `koi_steff`, `koi_slogg`, `koi_srad`).

### Results (Held-out Test Set: 1,518 signals)
| Model | ROC-AUC | Accuracy |
| --- | :---: | :---: |
| Baseline Logistic Regression | 0.8375 | — |
| **Random Forest (300 trees)** | **0.9666** | **90%** |

- **Confirmed Exoplanet:** Precision `0.85` · Recall `0.89` · F1 `0.87`
- **False Positive:** Precision `0.94` · Recall `0.91` · F1 `0.92`
- **Top Features:** `koi_prad`, `koi_period`, `koi_insol`

[exoplanet_ml_results.png]

## Run Locally
```bash
pip install lightkurve numpy matplotlib scikit-learn pandas
python phase1_detect_transit.py
python phase2_train_classifier.py
