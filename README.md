### TIG Welding Geometry Prediction using Machine Learning

### Project Overview

This project develops a Machine Learning model to predict TIG welding bead geometry based on welding process parameters. The model learns the relationship between welding power and travel speed to estimate important weld geometry characteristics.

The objective is to accurately predict welding geometry for unseen welding conditions, reducing the need for repeated simulations or experiments.

---

### Problem Statement

The training dataset contains both input parameters and corresponding welding geometry measurements.

The testing dataset contains only the input parameters. The task is to train a machine learning model using the training dataset and predict the missing welding geometry outputs for the hidden testing dataset.

---

## Dataset Information

### Training Dataset

**File:**
```
welding_retained_train_data.csv
```

**Total Samples:** 2142

### Testing Dataset

**File:**
```
welding_removed_clusters_3_12_10.csv
```

**Total Samples:** 358

The testing dataset contains only input parameters, while the output parameters are intentionally removed for prediction.

---

## Input Features

- Power_W
- Speed_m_s

---

## Output Features

- Melt_FZ_Width_mm
- Total_TZ_Width_mm
- One_Side_HAZ_Width_mm

---

## Project Workflow

1. Load training dataset
2. Perform data preprocessing
3. Select input and output features
4. Train multiple Machine Learning models
5. Compare model performance
6. Select the best-performing model
7. Train the final model
8. Predict outputs for the hidden testing dataset
9. Save predicted results into a CSV file

---

## Machine Learning Models Used

- Random Forest Regressor
- Extra Trees Regressor
- Gradient Boosting Regressor

---

## Final Selected Model

**Extra Trees Regressor**

The Extra Trees Regressor achieved the best performance among all tested models.

---

## Model Performance

| Model | R² Score | MAE | RMSE |
|--------|---------:|----:|------:|
| Random Forest | 0.996445 | 0.037812 | 0.058662 |
| **Extra Trees** | **0.996610** | **0.033797** | **0.056175** |
| Gradient Boosting | 0.995723 | 0.050817 | 0.065476 |

---

## Performance Metrics

- R² Score - 0.996610
- Mean Absolute Error (MAE) - 0.996610
- Root Mean Squared Error (RMSE) - 0.056175
- 5-Fold Cross Validation

---

## Results

The trained Extra Trees model successfully predicted:

- Melt_FZ_Width_mm
- Total_TZ_Width_mm
- One_Side_HAZ_Width_mm

for all **358 hidden testing samples**.

The prediction results are stored in:

```
pred_hidden_welding_output.csv
```

---

### Project Structure

```
TIG-Welding-Geometry-Prediction-ML/

│
├── data/
│   ├── welding_retained_train_data.csv
│   └── welding_removed_clusters_3_12_10.csv
│
├── notebooks/
│   └── TIG_Welding_Project.ipynb
│
├── models/
│   └── ExtraTrees_TIG_Welding_Model.pkl
│
├── outputs/
│   └── pred_hidden_welding_output.csv
│
├── Results/
│   ├── correlation_heatmap.png
│   ├── model_comparison.png
│   ├── feature_importance.png
│   ├── actual_vs_predicted.png
│   ├── residual_plot.png
│   ├── shap_beeswarm.png
│   ├── shap_bar.png
│   └── cross_validation_scores.png
│
├── requirements.txt
│
└── README.md
```

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- SHAP
- Joblib
- Jupyter Notebook

---

## Applications

- Welding Process Optimization
- Manufacturing Automation
- Digital Manufacturing
- Intelligent Welding Systems
- AI-Based Process Prediction

---

## Future Improvements

- Hyperparameter optimization using Bayesian Optimization
- Deep Learning-based regression models
- Streamlit web application for real-time prediction
- Integration with Digital Twin systems
- Real-time welding parameter optimization

---

---

### Additional Analysis Performed

To improve the quality and reliability of the machine learning model, the following additional analyses were carried out:

- Performed Exploratory Data Analysis (EDA) to understand the dataset.
- Checked for missing values and verified data quality.
- Generated statistical summaries of all features.
- Visualized feature distributions and relationships.
- Created a correlation heatmap to study feature correlations.
- Compared multiple regression models:
  - Random Forest Regressor
  - Extra Trees Regressor
  - Gradient Boosting Regressor
- Evaluated model performance using:
  - R² Score
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
- Selected the best-performing model (Extra Trees Regressor).
- Performed 5-Fold Cross Validation to verify model stability.
- Generated Feature Importance plots to identify influential input features.
- Applied SHAP (SHapley Additive Explanations) for model interpretability.
- Performed Residual Analysis to evaluate prediction errors.
- Saved the trained machine learning model using Joblib.
- Predicted welding geometry for all 358 hidden testing samples.
- Exported prediction results and evaluation files in CSV format.
- Saved all important visualizations for documentation and presentation.

---

## Generated Files

### Models

- ExtraTrees_TIG_Welding_Model.pkl
- final_model.pkl

### Prediction Outputs

- pred_hidden_welding_output.csv
- tig_welding_predictions.csv

### Evaluation Files

- residual_analysis.csv
- feature_imp.csv

### Result Figures

- correlation_heatmap.png
- model_comparison.png
- feature_importance.png
- actual_vs_predicted.png
- residual_plot.png
- shap_beeswarm.png
- shap_bar.png
- cross_validation_scores.png

---

## Author

**Vislavath Hathiram**

B.Tech Student

Indian Institute of Information Technology Design and Manufacturing (IIITDM) Kancheepuram

---

## Acknowledgement

This project was carried out as part of a research assignment on TIG welding process prediction using Machine Learning. The datasets used for training and evaluation were provided by the research team.
