# SALES-PREDICTION-USING-LINEAR-REGRESSION-


## 1. Project Overview

Sales Prediction Using Linear Regression is a Machine Learning project that predicts retail sales based on historical sales data.

This project uses the Superstore Dataset to analyze sales-related information and build a predictive model using the Linear Regression algorithm.

The model learns the relationship between numerical features such as Quantity, Discount, Year and Month to estimate sales values.

The project demonstrates the basic workflow of a Machine Learning regression problem, including data preprocessing, feature selection, model training, prediction and performance evaluation.

## 2. Project Objectives

- To understand and analyze retail sales data.
- To perform data preprocessing using Python.
- To identify important numerical features.
- To build a Linear Regression model.
- To predict sales values using historical data.
- To evaluate model performance using MAE and R² Score.
- To visualize actual and predicted sales values.

## 3. Dataset Information

**Dataset Name:** Superstore Dataset Final

**Dataset Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

The dataset contains retail transaction details, including customer information, product categories, order dates, quantity, discount, sales and profit.

### Important Features

| Feature | Description |
|---|---|
| Row ID | Unique record identification |
| Order Date | Date of customer order |
| Region | Sales region |
| Category | Product category |
| Quantity | Number of products purchased |
| Discount | Discount offered |
| Profit | Profit earned |
| Sales | Target variable |

## 4. Technologies Used

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Linear Regression

## 5. Algorithm Used

**Linear Regression**

Linear Regression is a supervised Machine Learning algorithm used to predict continuous numerical values.

In this project, Linear Regression is used to estimate sales based on selected numerical input features.

The general equation is:

Y = b₀ + b₁X₁ + b₂X₂ + ... + bnXn

Where:
- Y = Predicted Sales
- X = Input Features
- b₀ = Intercept
- b = Model Coefficients

## 6. Project Workflow

The project follows these steps:

1. Import the required Python libraries.
2. Load the Superstore dataset.
3. Explore the dataset and understand its structure.
4. Check for missing values.
5. Convert Order Date into numerical Year and Month features.
6. Select suitable input features.
7. Select Sales as the target variable.
8. Split the dataset into training and testing sets.
9. Train the Linear Regression model.
10. Predict sales values.
11. Evaluate the model performance.
12. Visualize actual and predicted sales.

## 7. Model Evaluation

The model is evaluated using two performance metrics.

**Mean Absolute Error (MAE)**

MAE measures the average difference between actual sales and predicted sales. A lower MAE indicates smaller prediction errors.

**R² Score**

R² Score measures how well the model explains variations in sales values. A score closer to 1 indicates a better fit.

## 8. Project Results and Visualization

The project generates the following outputs:

- Actual vs Predicted Sales Comparison
- Linear Regression Predictions
- Mean Absolute Error (MAE)
- R² Score

The visualization helps understand the difference between actual sales values and predicted sales values.

## 9. Expected Outcome

The trained Linear Regression model predicts sales values using selected numerical features from the Superstore dataset.

The model performance is analyzed using MAE and R² Score. The visualization provides a comparison between actual and predicted sales.

## 10. Future Enhancements

- Include more relevant features for better predictions.
- Experiment with advanced regression algorithms.
- Improve feature engineering and data preprocessing.
- Develop an interactive sales prediction application.
- Analyze sales trends across different regions and categories.

## 11. Project Structure

```text
Sales-Prediction-Linear-Regression/
│
├── Sales_Prediction.ipynb
├── Sample - Superstore.csv
├── README.md
└── requirements.txt
```

## 12. Installation and Execution

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### Step 2: Install Required Libraries

```bash
pip install pandas numpy scikit-learn matplotlib
```

### Step 3: Open the Notebook

Open `Sales_Prediction.ipynb` using Google Colab or Jupyter Notebook.

### Step 4: Upload the Dataset

Download the Superstore dataset from Kaggle and upload the CSV file into your notebook environment.

### Step 5: Run the Notebook

Execute the notebook cells to perform data preprocessing, model training, prediction and evaluation.



## 13. Conclusion

This project provides practical experience in implementing a Machine Learning regression algorithm using Python.

By analyzing historical retail sales data, the Linear Regression model learns patterns between selected input features and sales values.

The project helps understand the basic concepts of supervised learning, data preprocessing, model training, prediction and evaluation.

It also demonstrates how Machine Learning can support sales analysis and business decision-making.

---

**Project Title:** Sales Prediction Using Linear Regression

**Domain:** Machine Learning

**Algorithm:** Linear Regression

**Dataset:** Superstore Dataset Final

**Programming Language:** Python
