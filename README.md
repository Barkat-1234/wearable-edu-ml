# Exam vs Baseline Classification from Wearable Signals

Can a model tell exam periods from non-exam periods using wearable signals from a student
it has never seen?

This project uses 29,448 signal windows from 10 students, with 18 features from electrodermal
activity (EDA), heart rate and heart rate variability (HR/HRV), skin temperature and movement (ACC).

**Note on the labels:** baseline means before and after the exam, and exam means the exam period.
There is no validated stress label, so these results are not evidence of stress detection.

## Data

- Source: [A Wearable Exam Stress Dataset for Predicting Cognitive Performance in Real-World Settings](https://physionet.org/content/wearable-exam-stress/1.0.0/),
  version 1.0.0, PhysioNet (Empatica E4 wristband)
- Licence: [ODC Attribution License (ODC-By)](https://opendatacommons.org/licenses/by/1-0/)
- Attribution: Contains information from the dataset above, which is made available under the
  [ODC Attribution License](https://opendatacommons.org/licenses/by/1-0/).
- Citation: Amin, M. R., Wickramasuriya, D., & Faghih, R. T. (2022). A Wearable Exam Stress Dataset
  for Predicting Cognitive Performance in Real-World Settings (version 1.0.0). PhysioNet.
  https://doi.org/10.13026/kvkb-aj90
- Original publication: Amin, M. R., Wickramasuriya, D. S., & Faghih, R. T. (2022). A Wearable Exam
  Stress Dataset for Predicting Grades using Physiological Signals. IEEE Healthcare Innovations and
  Point of Care Technologies (HI-POCT).
- PhysioNet citation: Pollard, T., Moody, B. E., Lehman, L., Gow, B., Fernandes, C., Xie, C.,
  Johnson, A., Mark, R. G., & Heldt, T. (2026). PhysioNet as a global platform for biomedical
  research. Nature Health. https://doi.org/10.1038/s44360-026-00096-z
- Recordings: 10 college students during two midterms (1.5 hours each) and a final exam (3 hours).
  According to the dataset page, all exams started at 9:00 AM US Central time, and the study was
  approved by the University of Houston Institutional Review Board.
- These are public recordings; I did not collect them.
- Input: a window-level feature table, `exam_stress_features_29448.csv`, derived from the raw files
- Exam windows: 48.8% of all windows

## Method

- Models: Logistic Regression, Random Forest (200 trees) and Gradient Boosting (scikit-learn)
- Evaluation: leave-one-student-out (LOSO) cross-validation
- Preprocessing: median imputation and standardisation, fitted on the training students only
- Uncertainty: 95% bootstrap confidence intervals over students and Wilcoxon signed-rank tests

## Results

| Model (LOSO) | Balanced accuracy, per-student mean (95% CI) | Macro-F1, pooled | AUC, per-student mean |
|---|---|---|---|
| Majority baseline | 0.500 (0.500–0.500) | 0.339 | 0.500 |
| Logistic Regression | 0.821 (0.796–0.843) | 0.825 | 0.888 |
| Random Forest | 0.836 (0.815–0.855) | 0.839 | 0.885 |
| Gradient Boosting | 0.815 (0.770–0.851) | 0.820 | 0.885 |

All three models beat the majority baseline for all 10 students (Wilcoxon p = 0.002).

### Random split vs unseen students

| Random Forest evaluation | Balanced accuracy, pooled |
|---|---|
| Random window split (same students in train and test) | 0.936 |
| Leave-one-student-out | 0.840 |

The random split is 9.6 points higher, so it overstates performance on new students.

### Which signals matter (Random Forest, LOSO)

| Features | Number | Balanced accuracy, per-student mean |
|---|---|---|
| All | 18 | 0.836 |
| No movement | 16 | 0.834 |
| EDA + HR/HRV | 14 | 0.825 |
| EDA only | 9 | 0.806 |
| Temperature only | 2 | 0.797 |
| Movement only | 2 | 0.730 |
| HR/HRV only | 5 | 0.723 |

In permutation tests on held-out students, shuffling EDA features reduced balanced accuracy by
0.298, compared with 0.033 for temperature, 0.018 for movement and 0.004 for HR/HRV.

### Per-student normalisation

No tested normalisation improved on the unnormalised Random Forest (0.836).

## Limitations

- The sample is small (10 students), so intervals and p-values should be read with caution.
- Temperature alone and movement alone also separate the two periods well above the baseline.
  Differences in activity, setting or time may contribute to the scores.
- The labels rely on timing assumptions from the first processing step (a fixed 30-minute offset
  and fixed exam durations). These still need checking against the documented 9:00 AM start times.
- The dataset authors note that the recordings contain motion artifacts.

## How to run

1. Install: `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`, `jupyter`.
2. Set the `EXAM_CSV` environment variable to the path of the feature table.
3. Open `exam_stress_analysis_from_csv.ipynb` and run all cells. In Google Colab, mount Drive
   first; outside Colab, skip the Drive cell.

Tables, a figure and a summary are saved to `results_from_csv/`. A full run takes a long time.

## Next steps

- Check exam start and end times against the raw data.
- Compare heart rate derived from blood volume pulse with the dataset's own `HR.csv`.
- Flag windows with large movement.
