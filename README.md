# Running Injury ML

This repository accompanies *Comparative Evaluation of Machine Learning Models and Feature Sets for Running Injury Prediction*. It compares three feature sets across daily and weekly training records from 74 competitive runners.

## Run the notebooks

Use Python 3.12. From the repository root, install the dependencies with `python -m pip install -r requirements.txt` and launch `jupyter lab`. Place the two source CSVs in `data/raw/` using [the dataset instructions](data/dataset_source.md). Run the numbered notebooks in order to rebuild the features, apply the saved athlete split, and train a new model. Step 3 trains one daily or weekly feature configuration per run. Set `INJURY_DATASET` to `day_approach` or `week_approach` and `INJURY_FEATURE_SET` to `raw_features`, `raw_plus_engineered`, or `all_features` to change it.

Step 4 runs on the archived predictions immediately. To score a fitted pipeline, run Steps 1 and 2 first and set `INJURY_MODEL_PATH` to the relative path of a trusted `.joblib` file. The four historical XGBoost files were serialized on Linux. Their native snapshots can require the original platform and compatible XGBoost version. Only load artifacts you trust.

## Results and model files

| Path | Contents |
| --- | --- |
| `splits/athlete_train_test_split.csv` | Original 59-train / 15-test athlete split. |
| `results/validation_results.csv` | The 24 recorded cross-validation values reported in manuscript Table I. The historical training code stored the stepwise scikit-learn metric under `cv_pr_auc`. |
| `results/test_results.csv` | Six verified held-out evaluations. Test PR-AUC is trapezoidal area under the precision–recall curve. Precision, recall, and F2 use the thresholds saved with each configuration. |
| `results/test_predictions.csv` | The corresponding 48,174 predictions, with masked athlete IDs, relative dates, ground-truth labels, and saved-threshold predictions. |
| `models/available_fitted_models/` | Six original fitted pipelines, named by dataset, feature set, and classifier. The weekly raw Random Forest artifact was recovered from its Drive shortcut and reproduced all 8,027 saved weekly probabilities and labels. |

Daily combined XGBoost had the highest observed test PR-AUC (0.1991) among the six configurations. Its saved validation fields are zero, so the available artifact cannot be linked to the historical validation winner. The predictions permit the held-out metrics to be checked independently of that provenance gap.

![Row-normalized confusion matrix of daily combined-feature XGBoost on the held-out test set](results/confusion_matrix.png)
