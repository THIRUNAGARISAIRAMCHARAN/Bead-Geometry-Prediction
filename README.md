# Welding Bead Geometry Prediction

This project uses Machine Learning to predict the geometry of welding beads based on process parameters. The study utilizes a Taguchi L27 Orthogonal Array dataset to model the relationships between input parameters and the resulting bead characteristics.

## Project Overview

The goal is to predict three key bead dimensions:
1. **Bead Height (mm)**
2. **Bead Width (mm)**
3. **Bead Depth (mm)**

Based on four input parameters:
* **Weld Speed (mm/s)**
* **Torch Angle (TA) (deg)**
* **Wire Feed (m/min)**
* **Voltage (V)**

## Repository Structure

* `l27.ipynb`: Main Jupyter notebook containing data preprocessing, model training, and evaluation.
* `L27.xlsx`: The experimental dataset (Taguchi L27 array).
* `README.md`: Project documentation.

## Models Implemented

We compared several regression techniques to find the most accurate model:
* **Artificial Neural Network (ANN)**
* **K-Nearest Neighbors (KNN)**
* **Support Vector Regression (SVR)**
* **Random Forest (RF)**
* **Hybrid Model**: A stacked ensemble combining XGBoost and Random Forest with a Linear Regression meta-model.

## Results

The models were evaluated using R², MSE, RMSE, and MAE. The **Hybrid Stacking Model** (XGBoost + Random Forest) provided the best performance.

### Visualizations

#### 1. Correlation Heatmap
![Correlation Heatmap](plots/correlation_heatmap.png)
*This heatmap shows the relationship between input parameters (Speed, TA, Wire Feed, Voltage) and the output bead geometry.*

#### 2. Model Performance Comparison
![Model Comparison](plots/model_comparison.png)
*Comparison of R² scores across different machine learning models.*

#### 3. Actual vs. Predicted (Hybrid Model)
![Actual vs Predicted](plots/actual_vs_predicted.png)
*Scatter plots showing the high accuracy of the Hybrid model in predicting Bead Height, Width, and Depth.*

## How to Use

1. Ensure you have the following libraries installed:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn tensorflow xgboost
   ```
2. Open `l27.ipynb` in Jupyter Notebook or Google Colab.
3. Run the cells to reproduce the analysis and results.
