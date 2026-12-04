# Electricity Consumption Prediction Using Linear Regression ⚡

## 1. Project Overview

This project aims to predict electricity consumption using Machine Learning. It uses a Linear Regression algorithm to estimate energy consumption based on electrical power and usage hours.

The project demonstrates how data analysis and predictive modelling can help understand electricity usage patterns and support better energy management.

## 2. Problem Statement

Electricity consumption is increasing due to the growing use of electrical appliances in homes, industries and commercial spaces.

Understanding and estimating electricity consumption can help users monitor energy usage and make informed decisions about electricity management.

This project develops a simple Machine Learning model to predict electricity consumption based on power and usage duration.

## 3. Objectives

- To understand electricity consumption patterns.
- To create and analyse an electricity consumption dataset.
- To perform data preprocessing.
- To implement a Linear Regression model.
- To predict energy consumption using power and usage hours.
- To evaluate model performance using regression metrics.
- To demonstrate the role of data-driven solutions in energy management.

## 4. SDG 17 – Partnerships for the Goals

This project is aligned with **United Nations Sustainable Development Goal 17 (SDG 17): Partnerships for the Goals**.

The project demonstrates how Machine Learning and data-driven insights can support collaboration among citizens, educational institutions, industries and other stakeholders.

The prediction model can provide a starting point for sharing energy usage insights and encouraging collaborative approaches to efficient energy management.

## 5. Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## 6. Dataset Description

The project uses a simulated electricity consumption dataset generated using Python, NumPy and Pandas.

The dataset contains 500 records and 3 columns.

| Feature | Description |
|---|---|
| Power_W | Electrical power in Watts |
| Usage_Hours | Duration of electricity usage |
| Energy_kWh | Energy consumption in kilowatt-hours |

The dataset is exported as `electricity_dataset.csv`.

**Note:** The dataset is simulated for educational and model-development purposes. It is not collected from real electricity meters or Kaggle.

## 7. Data Preprocessing

The following preprocessing steps were performed:

1. Created the dataset using NumPy.
2. Organized the data using a Pandas DataFrame.
3. Checked dataset dimensions and missing values.
4. Selected input features and target variable.
5. Divided the dataset into training and testing sets.

## 8. Machine Learning Algorithm

### Linear Regression

Linear Regression is a supervised Machine Learning algorithm used to predict continuous numerical values by identifying relationships between input variables and a target variable.

In this project:

- Input Features: Power_W and Usage_Hours
- Target Variable: Energy_kWh
- Algorithm: Linear Regression

The model learns relationships from training data and predicts electricity consumption for new inputs.

## 9. Project Workflow

1. Dataset Generation
2. Data Analysis
3. Data Preprocessing
4. Train-Test Splitting
5. Model Training
6. Electricity Consumption Prediction
7. Model Evaluation
8. Data Visualization

## 10. Model Training

The dataset was divided into:

- Training Data: 80% (400 records)
- Testing Data: 20% (100 records)

A Linear Regression model was trained using the training dataset. The trained model was then used to predict electricity consumption on the testing dataset.

## 11. Model Evaluation

The model was evaluated using the following metrics:

| Evaluation Metric | Result |
|---|---:|
| R² Score | 0.8627 (86.27%) |
| Mean Absolute Error (MAE) | Approximately 1.2913 kWh |

The R² score indicates how well the model explains variations in the target values. MAE represents the average absolute prediction error.

**Note:** These results are based on the simulated dataset and should not be interpreted as real-world performance.

## 12. Data Visualization

The project includes the following visualizations:

- Actual vs Predicted Electricity Consumption: Compares actual energy consumption values with model predictions.
- Usage Hours vs Energy Consumption: Displays the relationship between usage duration and energy consumption in the dataset.

## 13. Project Files

- `Electricity_Consumption_Prediction.ipynb` – Notebook containing dataset generation, model training, prediction and evaluation.
- `electricity_dataset.csv` – Simulated dataset containing 500 records.
- `Actual_vs_Predicted.png` – Actual and predicted values visualization.
- `Usage_Hours_vs_Energy.png` – Usage hours and energy consumption visualization.
- `electricity_model.pkl` – Saved trained Linear Regression model.
- `README.md` – Project documentation.

## 14. Future Scope

- Use real-world electricity consumption datasets.
- Include more electrical and environmental features.
- Explore advanced Machine Learning algorithms.
- Develop an interactive electricity prediction application.
- Support collaborative energy monitoring and awareness initiatives.

## 15. Conclusion

This project demonstrates the application of Linear Regression for predicting electricity consumption using power and usage hours.

It provides practical experience in dataset generation, data analysis, Machine Learning model training, prediction and evaluation.

The project also highlights how data-driven technologies can contribute to collaborative efforts for better energy management.

---

**Project Domain:** Machine Learning / Energy Consumption

**Algorithm:** Linear Regression

**SDG Alignment:** SDG 17 – Partnerships for the Goals

**Development Platform:** Google Colab
