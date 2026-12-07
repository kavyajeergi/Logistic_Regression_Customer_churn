# Logistic Regression Customer Churn

A machine learning project that predicts whether a customer is likely to churn using logistic regression. The trained model is deployed as an interactive Streamlit web application.

## Live Demo

Try the application here: [Customer Churn Prediction App](https://logisticregressioncustomerchurn-5pmfmoccnemqtjpr34u8rd.streamlit.app)

## Features

- Predict customer churn from tenure and monthly charges
- Provide customer account and service information
- Display the churn probability
- Interactive web interface built with Streamlit

## Model Inputs

### Numerical features

- Tenure (months)
- Monthly charges

### Categorical features

- Partner
- Dependents
- Multiple lines
- Online security
- Online backup
- Device protection
- Tech support
- Streaming TV
- Streaming movies
- Contract type
- Paperless billing
- Payment method

## Project Files

- `app.py` - Streamlit application
- `LogisticRegression_churn_model.pkl` - Trained logistic regression model pipeline
- `Customer Churn Preprocessed.csv` - Preprocessed customer churn dataset
- `requirements.txt` - Python dependencies

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/kavyajeergi/Logistic_Regression_Customer_churn.git
cd Logistic_Regression_Customer_churn
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Start the Streamlit app

```bash
streamlit run app.py
```

Open the local URL printed by Streamlit in your browser.

## Technologies

- Python
- Streamlit
- Logistic regression
- pandas
- scikit-learn
- joblib

## Author

[kavyajeergi](https://github.com/kavyajeergi)
