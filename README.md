# Predicting Machine Failure with the AI4I 2020 Predictive Maintenance Dataset

A plant manager whose job is to run milling machines needs to determine what machines to inspect before they break down. Going through each machine to inspect its parts is a lengthy process, so what should the manager do to optimize their workload?

Machine failure is an expensive and inconvenient aspect of everyday industrial processes. A missed failure is far costlier than a false alarm. In this project, we want to ask:
1. Can machine failure be predicted from process sensor readings?
2. What framing is more useful: binary framing (fail/ no fail) or multi-class framing (what failure mode)?
3. What model(s) surpass a naive baseline on a rare-event problem, and at what cost?

In doing this, the plant manager in an alternate scenario can be equipped with a guidance computer that triggers an alert for a scheduled inspection before the milling machine runs again. 

# Related Work
Matzka (2020) introduced the dataset and an explainable model with an explanation interface. This project will differ by using a cost-sensitive threshold selection, binary vs. failure-type framing comparison, features based on the physical failure rules, a small demo app.

# Data
Source: AI4I 2020 Predictive Maintenance Dataset, UCI Machine Learning Repository
Size: 10,000 rows, 14 columns, no missing values
Nature: Synthetic, modeled on an industrial milling machine. See Limitations.
License: CC BY 4.0
File: data/ai4i2020.csv (or run python src/download_data.py)

# Key Terms
Type ->	Product quality variant (L / M / H)
Air temperature [K] -> 	Ambient temperature
Process temperature [K] ->	Process temperature
Rotational speed [rpm] ->	Spindle speed
Torque [Nm]	-> Torque
Tool wear [min] ->	Cumulative tool wear
Machine failure	-> Target (1 = failure)
TWF, HDF, PWF, OSF, RNF	Five main individual failure modes (not used as features, see below)
TWF (tool wear failure): the tool fails or is replaced at a random point between 200 and 240 minutes of wear.
HDF (heat dissipation failure): the air/process temperature difference is below 8.6 K and rotation is below 1380 rpm.
PWF (power failure): power (torque × rotational speed) falls below 3,500 W or above 9,000 W.
OSF (overstrain failure): tool wear × torque exceeds 11,000 minNm for L, 12,000 for M, or 13,000 for H.
RNF (random failure): each row has a 0.1% chance of failing regardless of its readings.
***NOTE*** : Machine failure is the OR logical operatior of the five failure-mode columns, so those columns are excluded from the features. UDI and Product ID are identifiers and are also eliminated. All scaling, resampling, and other preprocessing is fit after the train/test split (inside cross-validation folds).

# Repository Structure (Draft)
.
├── README.md
├── requirements.txt
├── data/                 # raw data or download script
├── notebooks/
│   ├── machine_failure.ipynb
│   ├── machine_baseline_and_models.ipynb
│   └── results.ipynb
├── src/                  # reusable code (loading, features, evaluation)
├── figures/              # saved plots used in the presentation
└── results/              # metrics tables, saved output(s)

# Setup
git clone https://github.com/dbirabil/AI_for_machine_failure.git
cd AI_for_machine_failure
python -m venv .venv && source .venv\Scripts\activate
pip install -r requirements.txt

# Limitations
This dataset is synthetic, and its failure rules are simple and deterministic, so performance may not reflect real machines. Random failures (RNF) are noisy and stochastic by construction; thus they cannot be predicted. Rows are treated as independent, however real machines have time-ordered histories.


# Refrences
S. Matzka, "Explainable Artificial Intelligence for Predictive Maintenance Applications," 2020 Third International Conference on Artificial Intelligence for Industries (AI4I), 2020, pp. 69-74. doi: 10.1109/AI4I49448.2020.00023
AI4I 2020 Predictive Maintenance Dataset. (2020). UCI Machine Learning Repository. https://doi.org/10.24432/C5HS5C

# AI Use
Claude by Anthropic is used for planning project structure, troubleshooting and debugging.
