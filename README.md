# Thesis Notebook v10

Code for the revised experiments of the master's thesis *Classification of Cybersecurity Attacks using Deep Learning* (Mansoura University, Faculty of Computers and Information Sciences) and the accompanying journal revision.

`Thesis_Notebook_v10.ipynb` trains and evaluates CNN, LSTM, Hybrid CNN-LSTM, a capacity-matched hybrid (HybridDeep), an MLP, Random Forest and XGBoost for multi-class intrusion detection, with and without PCA, under FGSM and PGD attacks, with FGSM/PGD/mixed adversarial training, and explains the models with SHAP and Integrated Gradients.

## Datasets (Kaggle inputs)

| Dataset | Kaggle source |
|---|---|
| UNSW-NB15 | `mrwellsdavid/unsw-nb15` (official training and testing partitions) |
| CIC-IDS2017 | GeneratedLabelledFlows (TrafficLabelling CSVs), `hgiabo2k5/generatedlabelledflows` |
| Power System (MSU/ORNL, Morris and Adhikari) | `triple.7z` from the UAH ICS datasets page, split by file |

## Protocol in brief

- Validation is split from the raw training data before scaling, PCA and SMOTE; validation and test keep their natural class distribution.
- Five seeds (42 to 46) for standard training and three seeds (42 to 44) for adversarial training and explainability, reported as mean, standard deviation and 95% confidence interval.
- Hypothesis thresholds fixed before running on real data: H2 material loss = more than 1 percentage point in accuracy or 0.01 in macro-F1; H3 uses the absolute 85% criterion at ε = 0.10 together with the relative criterion (≤ 10% accuracy drop and ≤ 5% macro-F1 drop).
- Source Port is dropped from CIC-IDS2017 as an ephemeral, identifier-like field.

## Running

Run on Kaggle with a T4 GPU and internet enabled (Save Version → Save & Run All). Set `RUN_PLAN` in §22 to one dataset per series of sessions. Each stage is checkpointed; a session stops cleanly after 10.5 hours, and the next version resumes when the previous version's output is attached as input.

## Results

`results/` holds the summary tables and figures produced by the runs. Large checkpoints and models stay in the Kaggle notebook outputs.
