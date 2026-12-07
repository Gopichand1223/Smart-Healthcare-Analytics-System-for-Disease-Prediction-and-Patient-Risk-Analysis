# Smart Healthcare Analytics System for Disease Prediction and Patient Risk Analysis

This project uses Python to classify recorded diabetes status and explore health profiles using the BRFSS 2015 Diabetes Health Indicators dataset. The analysis runs in Kaggle.

## Dataset

[Diabetes Health Indicators Dataset on Kaggle](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset)

The selected file is `diabetes_012_health_indicators_BRFSS2015.csv`. It contains 253,680 records, 21 predictors and three outcome classes:

- 0: No diabetes or pregnancy-only diabetes
- 1: Prediabetes
- 2: Diabetes

## Tools and Models

- Python, pandas and NumPy
- Matplotlib and Seaborn for visualisation
- Scikit-learn for preprocessing and modelling
- Logistic Regression, Decision Tree, Random Forest and calibrated Linear SVM
- A dummy baseline for comparison

## How to Run

1. Open the project notebook in Kaggle.
2. Add the dataset linked above.
3. Check that the notebook uses this input path:

```text
/kaggle/input/datasets/alexteboul/diabetes-health-indicators-dataset/diabetes_012_health_indicators_BRFSS2015.csv
```

4. Run all cells in order.
5. Download the generated results from `/kaggle/working/`.

## Outputs

The notebook produces data exploration charts, model comparisons, confusion matrices, ROC and precision–recall curves, descriptive score bands, exploratory health profiles and an aggregate HTML dashboard.

## Key Finding and Limitations

The selected SVM achieved 84.91% test accuracy, but detected no prediabetes cases and only 18.93% of recorded diabetes cases. Accuracy alone therefore gives an incomplete picture of performance.

This is an academic project using existing secondary survey data. No new participants were recruited. The results describe recorded health status and do not establish future disease risk or clinical suitability.

## Author

Gopichand Rajarapu — MSc Big Data Analytics, Sheffield Hallam University.
