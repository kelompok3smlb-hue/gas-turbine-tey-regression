# Gas Turbine TEY Regression

**Code and analysis for a comparative regression study of gas turbine energy yield.**

This repository contains the data, code, and figures for a study on predicting turbine energy yield (TEY) using ambient, operational, and emission variables. Six regression methods were tuned using 5-fold cross-validation and evaluated on a common test set. The study also investigates the relative contribution of each predictor to model predictions.
> [!IMPORTANT]
> The results are based on a random 80:20 train-test split of data collected during 2011–2015. Therefore, the findings reflect model performance under the operating conditions represented in the dataset and should not be interpreted as forecasts for future periods.
## 📌 What It Does

- Combines five years of hourly gas turbine data into one dataset
- Explores distributions, correlations, multicollinearity, and nonlinear patterns
- Tunes five base models with 5-fold cross-validation and combines them into a Stacking ensemble
- Compares all six models using RMSE, MAE, R², and the Wilcoxon signed-rank test
- Identifies the most important variables using permutation importance
## 📊 Dataset

This project uses the [Gas Turbine CO and NOx Emission Data Set](https://archive.ics.uci.edu/dataset/551/gas+turbine+co+and+nox+emission+data+set) from the UCI Machine Learning Repository (CC BY 4.0). It contains **36,733 hourly observations** from 2011 to 2015, with no missing values. Seven duplicate rows were removed before modeling.

| Group | Variables |
|---|---|
| Ambient | AT (ambient temperature, °C), AP (ambient pressure, mbar), AH (ambient humidity, %) |
| Operational | AFDP (air filter difference pressure, mbar), GTEP (gas turbine exhaust pressure, mbar), TIT (turbine inlet temperature, °C), TAT (turbine after temperature, °C), CDP (compressor discharge pressure, mbar) |
| Emission | CO (carbon monoxide, mg/m³), NOx (nitrogen oxides, mg/m³) |
| **Target** | **TEY (turbine energy yield, MWh)** |

Descriptive statistics are available in Section 2.1 of the notebook.

## 🔄 Workflow

The diagram below summarizes the research process, from raw data to the final report.

<p align="center">
  <img src="workflow.png" alt="Research workflow" width="500">
</p>

1. **Data collection:** combine five yearly files (2011–2015) from the UCI Machine Learning Repository.
2. **Exploratory data analysis:** examine distributions, correlations, multicollinearity, and nonlinear patterns.
3. **Preprocessing:** remove duplicate rows, split the data into 80% training and 20% test sets, and standardize the variables.
4. **Hyperparameter tuning:** tune Elastic Net, MARS, SVR, MLP, and Gradient Boosting with 5-fold cross-validation.
5. **Stacking:** combine the five tuned models into a Stacking ensemble.
6. **Model evaluation:** compare all six models on the test set using RMSE, MAE, and R².
7. **Best model analysis:** examine the predictions, residuals, and permutation importance of the best model.
8. **Conclusion:** summarize the findings in the final report.
## ⚙️ Modeling Decisions

- **Outliers were retained** because all values remain within physically reasonable ranges.
- **TEY was not transformed.** Its skewness is only 0.12, and a log transformation did not improve symmetry.
- **Standardization was done inside the pipeline**, using training data only, to prevent data leakage.
- **The test set was not used for tuning.** It was used only for the final evaluation.
- **Stacking was trained on out-of-fold predictions** with non-negative weights, so the base models do not predict data they have already seen.
- **MARS was implemented directly in the notebook** because of limitations of the `py-earth` library.
## 🏆 Results

### Model comparison

**Stacking performed best**, with the lowest errors in cross-validation and on the test set.

| Rank | Model | CV RMSE | Test RMSE | Test MAE | Test R² |
|:---:|---|:---:|:---:|:---:|:---:|
| 🥇 | **Stacking** | **0.645** | **0.575** | **0.426** | **0.9986** |
| 🥈 | MLP | 0.724 | 0.614 | 0.448 | 0.9985 |
| 🥉 | Gradient Boosting | 0.755 | 0.654 | 0.484 | 0.9983 |
| 4 | SVR | 0.706 | 0.672 | 0.510 | 0.9982 |
| 5 | MARS | 0.834 | 0.855 | 0.675 | 0.9970 |
| 6 | Elastic Net | 0.931 | 0.957 | 0.753 | 0.9963 |

*RMSE and MAE are in MWh. Models are ranked by test RMSE on 7,346 observations.*

### Variable importance

<p align="center">
  <img src="permutation_importance_stacking.png" alt="Permutation importance of the Stacking model" width="600">
</p>

CDP, TIT, GTEP, and AT contribute most to the predictions, while CO and NOx add very little.
## 💡 Key Findings

- **TEY is largely captured by linear relationships.** Elastic Net alone achieves an R² of 99.6%.
- **Combining models still improves accuracy.** Stacking lowers the RMSE by about 40% compared with Elastic Net.
- **Not every base model adds value.** The Stacking ensemble relies on MLP, Gradient Boosting, and SVR, while MARS and Elastic Net receive zero weight.
- **MLP is a practical alternative.** Its RMSE is only 0.039 MWh higher than Stacking, with a much shorter training time.
## ⚠️ Limitations

- **Random split.** Hourly observations are correlated over time, so the test errors may be optimistic. Performance on future periods has not been evaluated.
- **Subsample tuning.** Hyperparameters were tuned on 8,000 training observations because of the computational cost of SVR.
- **Correlated predictors.** CDP, TIT, and GTEP are highly correlated, so their individual importance should be interpreted together.
- **Association, not causation.** Variable importance shows contribution to the predictions, not cause and effect. CO and NOx are products of combustion rather than drivers of TEY.
## 🔭 Future Work

1. **Test on future periods.** Train on 2011–2013 and test on 2014–2015 to measure how well the models handle new operating conditions.
2. **Tune with time-based validation** so that model selection also reflects changes over time.
3. **Predict TEY from ambient variables only** to support forecasting before turbine operating data are available.
4. **Add prediction intervals** to show the uncertainty of each prediction.
## 🚀 Quick Start

The notebook was run on Google Colab with Python 3.13. A GPU is not required. Running all cells takes about 40 minutes or more.

### Option 1: Google Colab (recommended)

1. Download the notebook and the five data files (`gt_2011.csv` to `gt_2015.csv`) from this repository.
2. Open [Google Colab](https://colab.research.google.com) and upload the notebook.
3. Upload the five data files to the **Files** panel.
4. Select **Runtime → Run all**.

### Option 2: Run locally

```bash
# 1. Clone this repository
git clone https://github.com/USERNAME/gas-turbine-tey-regression.git
cd gas-turbine-tey-regression

# 2. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate        # macOS/Linux
# .\.venv\Scripts\Activate.ps1   # Windows PowerShell

# 3. Install the required libraries
pip install numpy pandas matplotlib seaborn scipy statsmodels scikit-learn notebook

# 4. Open the notebook and run all cells
jupyter notebook FP_SML_Kel3_TEY.ipynb
```

> [!IMPORTANT]
> Keep the five CSV files in the same folder as the notebook. Otherwise, the data will not be found.
## 📁 Project Structure 
eh ini kasarannya aja gahh nanti kalo udah dimasukin yg lain tinggal di ganti"

```text
gas-turbine-tey-regression/
├── README.md                             # Project overview
├── FP_SML_Kel3_TEY.ipynb                 # Full analysis with outputs
├── gt_2011.csv ... gt_2015.csv           # Hourly gas turbine data by year
├── workflow.png                          # Research workflow diagram
└── permutation_importance_stacking.png   # Variable importance figure
```

## 📄 License

The code is released under the MIT License. The dataset is provided by the UCI Machine Learning Repository under the CC BY 4.0 license.

## 👥 Authors

Group 3, Statistical Machine Learning
- [Nama anggota]




