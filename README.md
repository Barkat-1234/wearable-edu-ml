# wearable-edu-ml

Machine learning on wearable / biological signals (EDA, heart rate / HRV, skin temperature, motion)
to detect **stress / arousal / engagement-like states** relevant to **AI in Education**.

The project is built around one idea from the literature: reported accuracies in this field are often
inflated by within-subject evaluation. Models here are evaluated with **leave-one-subject-out (LOSO)**
cross-validation, so no learner appears in both training and test data. A random window split is
included only as a comparison.

> **Current status:** the results in this README come from synthetic data. This pipeline has not yet
> been evaluated on the real WESAD files.

## Features

- Loader for the public **WESAD** wearable dataset (Empatica E4 wrist signals), plus a **synthetic
  generator** so the full pipeline runs without downloading anything.
- Windowing and hand-crafted features: EDA (tonic/phasic split, SCR peaks), blood volume pulse / heart rate,
  HRV (time-domain), skin temperature, accelerometer magnitude.
- Models: Logistic Regression, Random Forest, Gradient Boosting (scikit-learn).
- Evaluation: LOSO CV with accuracy, macro-F1, per-subject scores, confusion matrix, and a
  within-subject (random split) baseline so you can see the optimism gap.
- Reproducible CLI and a small test suite.

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install -e .

# 1. Run end to end on synthetic data (no download needed)
python -m weduml.run --source synthetic --model rf

# 2. Run on real WESAD (see data/README.md for download steps)
python -m weduml.run --source wesad --data-dir data/WESAD --model rf
```

Results are written to `results/` as JSON plus a confusion-matrix PNG.

Useful flags: `--task binary` (stress vs not stress), `--model lr|rf|gb`, `--subject-norm`
(z-score features within each subject without using labels), `--window 30 --step 15`.

Note: `--subject-norm` uses the held-out subject's recording to compute the normalisation. This
would not be available at the start of a live session, so report these scores separately.

## What the synthetic run shows (sanity check only)

| Setting (12 synthetic subjects, RF, 3 classes) | Accuracy |
|---|---|
| Random window split (leaky) | 0.976 |
| Leave-one-subject-out | 0.537 |
| Leave-one-subject-out + `--subject-norm` | 1.000 |

The first two rows are the point of the project: in the synthetic data, individual baselines (resting
heart rate, tonic EDA) differ more between people than the condition effect does, so a leaky split
looks great and a cross-subject model does not. The last row is 1.000 because the synthetic generator
is clean. It is not a research result. Performance on real data still has to be measured.

## Status

- Tested: feature extraction, windowing, LOSO/baseline evaluation, per-subject normalization (`pytest`).
- **Not yet tested on real data:** the WESAD loader was written to the dataset's documented pickle layout
  but has not been run against the real files. Run it once on one subject and check the printed
  window counts before trusting results.

## Project layout

```
src/weduml/
  data.py        # WESAD loader + synthetic generator
  features.py    # windowing and feature extraction
  models.py      # model zoo
  evaluate.py    # LOSO and within-subject evaluation
  run.py         # CLI entry point
tests/           # pytest tests
data/README.md   # how to get WESAD
notebooks/       # add your exploration here
```

## Roadmap ideas

- Add the STEW / MAT EEG datasets for cognitive-load detection.
- Add a 1D-CNN / LSTM on raw windows and compare against handcrafted features.
- Collect a small classroom pilot with consent and ethics approval.
- Add SHAP explanations and a Streamlit dashboard.

## Related literature

- Ba et al. (2023), *Measuring emotions in education using wearable devices*, Computers & Education.
- Di Lascio et al. (2018), *Unobtrusive assessment of students' emotional engagement during lectures using EDA sensors*, IMWUT.
- Meini et al. (2025), *AI for the analysis of biometric data from wearables in education*, Sensors.

## Ethics

Physiological data from students is sensitive. Any real data collection needs informed consent, ethics
approval, data minimisation and secure storage. This repo ships only synthetic data and code.

## License

MIT
