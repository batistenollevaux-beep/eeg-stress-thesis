# Stress detection from wearable EEG

Analysis code of my master's thesis (KU Leuven, M3-BIORES, 2026): detecting stress with a 14-channel consumer headset (Emotiv EPOC X, 128 Hz) at 22 °C and 34 °C, in 31 participants.

The experiment was designed and run by the research team. This repository covers the processing and analysis.

## Pipeline
| Section | Content |
|---|---|
| 2 | Alignment of EEG timestamps with event logs, phase labelling |
| 3 | Filtering and ICA with MNE-Python, 60 s windows, 515 features per window |
| 4 to 5 | Correction of the condition order, signal quality filtering |
| 6 to 7 | Six classification problems, leave-one-subject-out validation, bootstrap intervals and permutation tests |
| 8 to 9 | Wilcoxon tests, repeated-measures ANOVA with FDR correction, salivary cortisol |

Good places to start: `features_per_channel` and `run_loso_v11`. Scaling, removal of correlated features and feature selection are all fitted inside each training fold.

## Known limits
- The best configuration of each problem is chosen on the same folds used to report its score, so the best scores are optimistic.
- Compared with the version used for the thesis, only file paths and warning messages for skipped participants were changed. The computations are the same.
- This is research code: one notebook, Google Colab paths, comments partly in French, no unit tests.

## Credits and data
AI tools (ChatGPT and Claude) were used to generate some of the code, as declared in the thesis. Methodological choices, checks and interpretation are mine. Participant data are not included, so the notebook does not run end to end without them.
