# 🏠 House Price Prediction Using Machine Learning

## 📌 Project Overview

This project predicts house prices using Machine Learning techniques based on various housing characteristics such as location, median income, number of rooms, population, and proximity to the ocean. The goal is to build a regression model that accurately estimates house prices using historical California housing data.

The project demonstrates a complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, hyperparameter tuning, and model evaluation.

---

## 🎯 Objectives

- Predict house prices with high accuracy.
- Perform data cleaning and preprocessing.
- Analyze relationships between housing features.
- Compare different regression models.
- Select the best-performing model using evaluation metrics.

---

## 📂 Dataset

**Dataset:** California Housing Dataset

The dataset contains **20,640** housing records with the following features:

| Feature | Description |
|----------|-------------|
| Longitude | Geographic longitude |
| Latitude | Geographic latitude |
| Housing Median Age | Average age of houses |
| Total Rooms | Total number of rooms |
| Total Bedrooms | Total number of bedrooms |
| Population | Population in the block |
| Households | Number of households |
| Median Income | Median income of residents |
| Ocean Proximity | Distance from the ocean |
| Median House Value | Target variable |

---

## 🛠 Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📊 Project Workflow

### 1. Data Collection
- Loaded the California Housing Dataset.

### 2. Data Preprocessing
- Removed missing values.
- Checked data types.
- Handled categorical variables.
- Performed feature scaling.

### 3. Exploratory Data Analysis (EDA)
- Histograms
- Scatter plots
- Correlation heatmap
- Distribution analysis

### 4. Feature Engineering
Created additional features:
- Bedrooms per Room
- Rooms per Household
- Population per Household

### 5. Data Transformation
- Log Transformation
- One-Hot Encoding
- Standard Scaling

### 6. Model Training
Implemented:
- Linear Regression
- Random Forest Regressor

### 7. Hyperparameter Tuning
Used GridSearchCV to optimize Random Forest parameters.

### 8. Model Evaluation
Compared models using:
- R² Score
- MAE
- MSE
- RMSE

---

## 📈 Model Performance

| Metric | Value |
|----------|---------|
| R² Score | **0.8305** |
| Mean Absolute Error (MAE) | **31,392.50** |
| Mean Squared Error (MSE) | **2,268,654,052** |
| Root Mean Squared Error (RMSE) | **47,630.39** |

---

## 📷 Visualizations

The project includes:
- Feature Distribution Plots
- Correlation Heatmap
- Actual vs Predicted Price Plot
- Scatter Plots
- Histograms

---

## 📁 Project Structure

```
House_Price_Prediction_Using_ML/
│
├── House_price_training.ipynb
├── housing.csv
├── README.md
```

---

## 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/pardhasaradhi04/House_Price_Prediction_Using_ML.git
```

2. Navigate to the project directory

```bash
cd House_Price_Prediction_Using_ML
```

3. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

4. Launch Jupyter Notebook

```bash
jupyter notebook
```

5. Open

```
House_price_training.ipynb
```

Run all cells to reproduce the results.

---

## 📌 Key Learnings

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Transformation
- Regression Algorithms
- Hyperparameter Tuning
- Model Evaluation
- Machine Learning Pipeline

---

## 🔮 Future Enhancements

- Deploy the model using Streamlit or Flask.
- Experiment with XGBoost, LightGBM, and CatBoost.
- Incorporate additional housing-related features.
- Improve prediction accuracy with advanced feature engineering.

---

## 👨‍💻 Author

**Pardhasaradhi G**

GitHub: https://github.com/pardhasaradhi04

---

## ⭐ Acknowledgements

- Scikit-learn
- California Housing Dataset
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## 📜 License

This project is created for educational and learning purposes.
