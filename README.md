

# Multi-Company Stock Price Prediction

## Project Overview
This project builds a generalised stock closing price predictor that works for all 501 S&P 500 companies in the dataset. Instead of creating individual models for each company, a single unified model is trained on the entire market simultaneously to learn broad patterns and market-wide generalisations.

## Key Features
* **Market-Wide Generalisation**: One model trained on ALL 501 companies simultaneously.
* **Rich Feature Engineering**: Includes technical indicators calculated per-company, such as:
    * Moving Averages (MA 5, 10, 20, 50)
    * Exponential Moving Averages (EMA 12, 26)
    * Technical indicators like RSI, MACD, and Volatility
    * Lag features to capture historical price movements
* **Model Comparison**: Evaluation and comparison of multiple models: Linear Regression, Ridge, Random Forest, Decision Tree, and Gradient Boosting.
* **Interactive Interface**: A prediction interface allowing users to select a company from a dropdown list for instant price visualization and prediction.

## Dataset Overview
The dataset contains historical stock data for 501 companies from 2010-01-04 to 2016-12-30.
* **Total Rows**: 851,264
* **Columns**: Date, Symbol, Open, Close, Low, High, Volume
* **Company Coverage**: All 501 S&P 500 companies (e.g., AAPL, AMZN, GOOGL, MSFT)

## Pipeline
1.  **Load & Explore Data**: Importing the raw dataset and performing initial analysis.
2.  **Feature Engineering**: Computing technical indicators per-company using groupby to ensure no data leakage.
3.  **EDA**: Market-wide exploratory data analysis.
4.  **Prepare Data**: Splitting data and scaling features for modelling.
5.  **Train & Compare Models**: Testing various regression algorithms.
6.  **Detailed Evaluation**: Analysing performance using R², MAPE, and RMSE.
7.  **Feature Importance**: Identifying which indicators most influence price movements.
8.  **Prediction Interface**: Building an interactive tool for user-driven analysis.

## Results (Best Model)
The Ridge Regression model emerged as the top performer:
* **R² Score**: 0.9995 (explaining 99.95% of variance)
* **MAPE**: 1.28% (average error percentage)
* **Per-Company Analysis**: 500 out of 501 companies achieved an R² score greater than 0.80.

## Requirements
To run this project, you will need the following libraries:
* numpy
* pandas
* matplotlib
* seaborn
* scikit-learn
* scipy

## Usage & Implementation
To replicate this project or use the model for inference, follow these steps:

### 1. Data Preparation
Ensure the `prices.csv` file is located in the root directory. The script uses `pandas` to group data by the `symbol` column to ensure that rolling technical indicators (like Moving Averages) are calculated independently for each ticker.

### 2. Environment Setup
Install the dependencies using pip:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy
```

### 3. Training the Model
Open `MLProject (3.ipynb)` in Jupyter Notebook or Google Colab. The training section utilizes a `StandardScaler` to normalize features before feeding them into the **Ridge Regression** algorithm. 

### 4. Running Inference
The final cell of the notebook contains an interactive `ipywidgets` dashboard. 
* Execute all cells in the notebook.
* Use the **Dropdown Menu** to select a specific stock symbol (e.g., 'AAPL').
* The model will generate a real-time plot comparing **Actual Prices** vs **Predicted Prices** for that specific company.

