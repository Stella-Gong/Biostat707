# BIOSTAT707 — ICU Mortality Prediction

Siyu Gong


## 1. Data

Set A contains 4,000 ICU stays and 554 deaths (13.85%). I used it for model development. Set B contains 4,000 stays and 568 deaths (14.20%), and set C contains 4,000 stays and 585 deaths (14.63%). I used B and C to evaluate the saved model.

Place the extracted data in this structure:

```text
data/
├── set-a/
├── Outcomes-a.txt
├── set-b/
├── Outcomes-b.txt
├── set-c/
└── Outcomes-c.txt
```

Each set folder contains 4,000 patient files. The dataset uses the ODC-BY 1.0 license.

## 2. Checkpoint 1: Data cleaning and description

In `checkpoint1.ipynb`, I checked patient IDs, outcome records, and original value ranges. I treated negative values, nonfinite values, invalid category codes, and values outside the cleaning ranges as missing.

I summarized measurements within the first 48 hours using count, first, last, minimum, maximum, and mean values, together with missingness indicators. I then compared patient characteristics and mortality across outcome groups and examined missingness across variables and time.

The cleaned patient-level table is saved as `output/set-a_wide.csv` for Checkpoint 2.

## 3. Checkpoint 2: Model development

In `checkpoint2.ipynb`, I compared Ridge logistic regression, restricted cubic spline logistic regression, and random forest. Ridge and random forest used 222 predictors. The spline model used 15 inputs selected from Ridge coefficients within each training fold.

I used training-fold means for numerical imputation and modes for categorical imputation, followed by one-hot encoding and standardization. Five shared stratified folds were used to select parameters by mean log loss and report performance. The random seed was 707. Reusing these folds for tuning and evaluation introduces selection optimism.

Mean CV AUROC was 0.842 for Ridge, 0.823 for splines, and 0.845 for random forest. I selected Ridge with `C = 0.01` because its AUROC was within 0.01 of the best result and its coefficients were easier to interpret. I fitted the selected pipeline on all of set A and saved it for Checkpoint 3.

## 4. Checkpoint 3: Evaluation on sets B and C

In `Checkpoint3.ipynb`, I loaded the saved Ridge pipeline and applied it to sets B and C. Feature construction followed the same rules as set A. Imputation, encoding, scaling, and model parameters came from the saved set-A pipeline.

The analysis includes:

- AUROC with 1,000 patient-bootstrap confidence intervals and comparisons with SAPS-I and SOFA.
- A comparison of set-A CV performance with results on B and C.
- A precision–recall curve on set B, using mortality as the baseline.
- LOWESS calibration curves with 200-bootstrap confidence bands and risk distributions on B and C.
- Calibration intercept, calibration slope, Brier score, and scaled Brier score.
- Decision curves for Ridge, SOFA, reviewing all patients, and reviewing no patients.
- An illustrative 20% threshold for additional clinician review, followed by sensitivity, PPV, patients flagged per 100, Event 1 score, and net benefit.
- Set-B subgroup results by age, sex, and ICU type.
- Ridge coefficients and five highest-risk survivors plus five lowest-risk deaths, with patient-level prediction drivers.

I used set-A score means to fill missing benchmark scores. For decision curves, I converted SOFA scores into probabilities using a logistic regression fitted on set A.

The 20% threshold was informed by the B/C risk distributions and outcomes. I report it as an exploratory example for additional clinician review.

## 5. Main results

Ridge achieved an AUROC of 0.862 on set B and 0.865 on set C. Calibration intercepts were −0.029 and 0.016, and calibration slopes were 1.092 and 1.034. Brier scores were 0.088 and 0.092.

At the 20% threshold, the model flagged about 23 patients per 100 in set B and 22 in set C. Sensitivity was approximately 71% and 68%, and PPV was about 44% in both sets. These results describe the workload and detection rate of the proposed review strategy.

On set B, AUROC was 0.896 in the youngest age group and 0.828 in the oldest group. Male and female AUROCs were similar, at 0.864 and 0.861. Age and the last GCS value had the largest positive and negative standardized Ridge coefficients, respectively.

## 6. How to run

Run these commands from the project directory:

```bash
pixi install --locked
pixi run --locked lab
```

Open the notebook in JupyterLab and use the project Python kernel. For Checkpoint 3, run the cells in order with the saved CP2 files available in `output/`.

To execute the full workflow and export all three HTML reports:

```bash
pixi run --locked checkpoint3
```

This task runs Checkpoint 1, then Checkpoint 2, then Checkpoint 3. It rebuilds the set-A model before evaluating it on B and C.

To run Checkpoint 3 using the existing saved CP2 model:

```bash
pixi run --locked jupyter nbconvert --to html --execute Checkpoint3.ipynb --output checkpoint3 --output-dir output --ExecutePreprocessor.timeout=1800 --ExecutePreprocessor.kernel_name=python3
```

To export the currently saved Checkpoint 3 outputs:

```bash
pixi run --locked jupyter nbconvert --to html Checkpoint3.ipynb --output checkpoint3 --output-dir output
```

If you use Jupyter outside Pixi, register the project kernel:

```bash
pixi run --locked python -m ipykernel install --user --name biostat707-pixi --display-name "Python (BIOSTAT707 Pixi)"
```

Then select `Python (BIOSTAT707 Pixi)`. The saved CP2 model uses scikit-learn 1.9.1.

## 7. Files and outputs

| File | Contents |
|---|---|
| `checkpoint1.ipynb` | Cleaning, cohort description, and missingness |
| `checkpoint2.ipynb` | Model development, comparison, and selection |
| `Checkpoint3.ipynb` | Held-out evaluation, interpretation, and conclusions |
| `pixi.toml`, `pixi.lock` | Environment and task configuration |
| `output/checkpoint1.html` | Checkpoint 1 report |
| `output/checkpoint2.html` | Checkpoint 2 report |
| `output/checkpoint3.html` | Checkpoint 3 report |
| `output/cp2_final_model.joblib` | Saved Ridge pipeline |
| `output/cp2_metadata.json` | Input columns, model settings, and package version |
| `output/cp3_predictions_b.csv`, `output/cp3_predictions_c.csv` | Patient-level test predictions |
| `output/cp3_run_info.json` | Run settings and saved-model hash |

The output folder also contains analysis tables and figures. Commit the notebooks, README, environment files, and exported reports. Save the reports before stripping notebook outputs for submission.

## 8. Limitations

The analysis covers patients with ICU stays of at least 48 hours and uses the full first 48 hours for prediction. All three datasets come from the same source and reflect historical ICU care. Validation in other hospitals and current clinical settings is a next step.

Mean imputation leaves uncertainty about missing measurements, and summary features lose temporal detail. Testing frequency and treatment records reflect care practices as well as patient condition. Bootstrap intervals describe evaluation-sample uncertainty with the model held fixed. The exploratory threshold and subgroup findings need independent assessment.

## 9. AI use statement

I used AI across the three checkpoints to help check data quality, identify implausible values, organize a reporting checklist, and implement parts of the code for preprocessing, model fitting, evaluation, and plotting. I made the analytical decisions, including cleaning rules, model selection, subgroup definitions, and the threshold to examine, and reviewed the results and their interpretation.

AI reduced my coding workload and helped me organize the analyses. As the tasks became more complex, I found its suggested workflows harder to follow and sometimes unnecessarily complicated. Decisions about meaningful comparisons, clinical thresholds, and the interpretation of results required my own judgment.