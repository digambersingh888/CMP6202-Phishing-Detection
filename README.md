# CMP6202 — Phishing website classification

Binary classifier comparing Logistic Regression, Decision Tree and Random Forest with a majority-class baseline using UCI Phishing Websites dataset 327.

## Reproduce
1. Open `notebooks/Phishing_Websites_Classification.ipynb` in Google Colab, or Jupyter with Python 3.
2. Install the Python libraries listed in `requirements.txt`. The notebook also installs `ucimlrepo`.
3. Run all cells top to bottom with internet access to fetch the official UCI dataset.
4. The notebook creates `data/`, `figures/`, `results/` and `CMP6202_phishing_outputs.zip`.
5. Compare its generated CSV scores and figures against the provided `results/` and `figures/`.

## Dataset
Original file: 11,055 records, 30 features plus target Result; 5,206 exact duplicate records removed for modelling, leaving 5,849. Dataset CC BY 4.0: https://doi.org/10.24432/C51W2X. The model uses pre-extracted encoded indicators; it is **not** a real-time URL-checking application.

## Method and results
- Positive class: phishing (original `Result=-1`), encoded to `1`.
- Exact duplicates removed; `GroupShuffleSplit` hold-out of 1,167 examples (train 4,682), grouped on feature vectors to reduce leakage.
- Five-fold group-aware training CV compares baseline and three classifiers; three-fold group-aware grid search tunes Random Forest.
- Final test results: tuned Random Forest accuracy 96.74%, phishing precision 97.30%, recall 96.33%, F1 96.81%; 22 phishing false negatives and 16 legitimate false positives.
- Tuning and initial CV use different folds; scores should not be compared as a controlled matched CV experiment.

## Contents
- `notebooks/`: complete reproducible code and explanations.
- `data/`: original downloaded data snapshot.
- `figures/`: charts from the completed Colab run.
- `results/`: raw saved metrics, feature profiles and tuning results.

## Academic integrity
This notebook was developed with assistance from OpenAI ChatGPT. The coursework report must disclose the role of AI for project planning, code preparation, analysis interpretation and draft writing. Results here were taken from an executed Colab run; they should be reproduced and checked by the submitting student. Personal certificates and student identifiers are intentionally not included in this public repository.

## Further evidence charts
Two additional figures in `figures/` (`dataset_quality_audit.png` and `held_out_error_types.png`) are derived from the saved raw data and model summary. Their exact counts and interpretation are documented in `RESULTS_EXPLAINED.md`.

## Additional evaluation figure

`figures/08_train_test_f1_gap.png` compares F1 on the model-fitting data with F1 on the protected test partition. The tuned Random Forest is around 98.88% on training data versus 96.81% on test data, a difference of about 2.07 percentage points. This is not proof of deployment performance or proof of overfitting, but it helps explain why training metrics alone are insufficient.

**Reproduction:** run `notebooks/Phishing_Websites_Classification.ipynb` from the repository root. It first reads the included `data/phishing_websites_raw.csv`; when that file is absent, it obtains dataset 327 from UCI. The charts in `figures/` and tables in `results/` are the captured outputs of the recorded run, and may differ slightly with library versions.

## Additional evaluation figure

`figures/08_train_test_f1_gap.png` compares F1 on the model-fitting data with F1 on the protected test partition. The tuned Random Forest is around 98.88% on training data versus 96.81% on test data, a difference of about 2.07 percentage points. This is not proof of deployment performance or proof of overfitting, but it helps explain why training metrics alone are insufficient.

**Reproduction:** run `notebooks/Phishing_Websites_Classification.ipynb` from the repository root. It first reads the included `data/phishing_websites_raw.csv`; when that file is absent, it obtains dataset 327 from UCI. The charts in `figures/` and tables in `results/` are the captured outputs of the recorded run, and may differ slightly with library versions.
