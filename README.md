# Data Science Projects

A collection of end-to-end data science notebooks: exploratory data analysis, visualization, and classical / deep-learning models on public datasets.

| Project | Task | Main tools |
|---|---|---|
| [Gender_classification](Gender_classification) | Classify gender from survey features (Logistic Regression and others) | pandas, seaborn, scikit-learn |
| [Energy-Efficiency-of-Buildings](Energy-Efficiency-of-Buildings) | Regress building heating/cooling load (Linear Regression, Decision Tree) | scikit-learn |
| [Health_condition](Health_condition) | EDA of health conditions among US children under 18 | pandas, seaborn |
| [Human-Development-Index](Human-Development-Index) | HDI components analysis and modelling | pandas, statsmodels, scikit-learn |
| [Jobs_Data_analysis](Jobs_Data_analysis) | Data-analyst job postings: salary/skills analysis | pandas, plotly, scikit-learn |
| [School_Conumption](School_Conumption) | Student alcohol consumption visualisation | pandas, seaborn |
| [TopBookList](TopBookList) | Amazon top-100 bestselling books 2009–2021 | pandas, plotly, statsmodels |
| [Hourly-Energy-Demand-Generation-and-Weather](Hourly-Energy-Demand-Generation-and-Weather) | Energy demand/generation vs. weather, forecasting | xgboost, tensorflow, statsmodels |
| [Depression-Status-Prediction](Depression-Status-Prediction) | Predict depression scores from motor-activity data | scikit-learn (SVR, Linear Regression) |
| [Identification-of-Leaf-Diseases](Identification-of-Leaf-Diseases) | Plant Pathology 2020 leaf-disease image classification | opencv, keras/tensorflow |

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows  (source .venv/bin/activate on Linux/macOS)
pip install -r requirements.txt
jupyter notebook
```

Each project folder contains its notebook and a `dataset/` (or `datasets/`) folder; notebooks read data via relative paths, so launch Jupyter from inside the project folder.

## Notes

Some projects (`Depression-Status-Prediction`, `Hourly-Energy-Demand-Generation-and-Weather`, `Identification-of-Leaf-Diseases`, `Energy-Efficiency-of-Buildings`) are also maintained as standalone repositories under the same GitHub account.

## License

Released under the [MIT License](LICENSE). Note that the datasets in each project keep their original sources' terms.
