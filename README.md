# 30-Day Hospital Readmission Risk Model

## Problem
Care teams can only follow up with some patients after discharge. This project ranks hospital stays by their risk of readmission within 30 days, to help decide who to contact first.

## Data
CMS DE-SynPUF, Sample 3: **synthetic** Medicare data (2008–2010 inpatient claims and yearly beneficiary summaries). The data is not included in this repository, and nothing here is a clinical finding.

Download from [CMS DE-SynPUF](https://www.cms.gov/Research-Statistics-Data-and-Systems/Downloadable-Public-Use-Files/SynPUFs/DE_Syn_PUF): choose Sample 3, then the inpatient claims file and the 2008, 2009 and 2010 beneficiary summary files.

## Method
- Target: another admission within 0–30 days of discharge.
- Stays discharged after December 1, 2010 are excluded, since they lack full follow-up.
- Patient profiles come from the year before admission, so 2008 admissions are excluded.
- Logistic regression, with an 80/20 train/test split grouped by patient.
- The threshold was chosen with 5-fold grouped cross-validation on training data, assuming capacity to follow up with about 10% of stays.

## Results (test set)
| Measure | Value |
|---|---|
| AUROC | 0.64 |
| Overall readmission rate | 6.2% |
| Stays flagged (threshold 0.104) | 9.6% |
| Readmission rate, flagged stays | 14.0% |
| Readmission rate, other stays | 5.4% |
| Readmissions caught | 21.6% |

The model has modest predictive power. Flagged stays were readmitted at about 2.3 times the overall rate, but most readmissions fall outside the flagged group.

## Limitations
- Synthetic data, so results may not carry over to real patients.
- Predictions assume discharge-time information. Claim payment and diagnosis codes may not be final that early.
- Race and sex are model inputs, and performance across groups has not been checked.
- Deaths after discharge are not accounted for.

## How to run
1. Download the data files listed under **Data**.
2. Install dependencies: `pip install -r requirements.txt`
3. Open `notebooks/Readmission_Risk_Model.ipynb`. It was written for Google Colab, so update the Google Drive paths to where you saved the data.
4. Run all cells.
