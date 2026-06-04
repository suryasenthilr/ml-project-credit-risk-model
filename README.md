# Credit Risk Assessment Platform

A machine learning-powered web application for comprehensive credit risk assessment and loan eligibility evaluation. This platform leverages advanced ML algorithms to predict credit default probability, calculate credit scores, and provide risk ratings.

## 🎯 Overview

The **Credit Risk Assessment Platform** is an interactive Streamlit application that evaluates credit risk using machine learning models. It processes applicant financial information, credit history, and loan details to provide:

- **Default Probability**: Predicted likelihood of loan default
- **Credit Score**: Calculated score ranging from 300-900
- **Risk Rating**: Classification into Poor, Average, Good, or Excellent categories
- **Actionable Recommendations**: Personalized guidance based on risk assessment

## ✨ Features

### 📋 Comprehensive Input Forms
- **Personal Information**: Age, Annual Income, Residence Type
- **Loan Details**: Loan Amount, Tenure, Purpose, Type, Open Accounts
- **Credit History**: Average Days Past Due (DPD), Delinquency Ratio, Credit Utilization Ratio

### 📊 Calculated Metrics
- **Loan-to-Income Ratio**: Measures repayment capacity relative to income
- **Monthly EMI**: Estimated monthly installment based on 12% annual interest
- **EMI-to-Income Ratio**: Monthly payment burden as percentage of income
- **Risk Indicators**: Real-time risk scoring based on key factors

### 🎨 Enhanced UI
- Modern gradient design with purple/blue theme
- Responsive layout with intuitive sections
- Real-time metric calculations
- Color-coded risk indicators (Green/Yellow/Red)
- Professional styling with custom CSS

### 💡 Intelligent Recommendations
Automated suggestions based on:
- Default probability assessment
- Credit score range
- Risk factors and indicators
- Loan structure optimization

## 🛠️ Tech Stack

| Package | Version | Purpose |
|---------|---------|---------|
| **streamlit** | 1.46.0 | Web application framework |
| **scikit-learn** | 1.6.1 | Machine learning models |
| **pandas** | 2.2.3 | Data manipulation and preprocessing |
| **numpy** | 2.1.2 | Numerical computations |
| **joblib** | 1.5.1 | Model serialization |
| **xgboost** | 3.0.2 | Gradient boosting |

## 📁 Project Structure

```
ml-project-credit-risk-model/
├── main.py                    # Main Streamlit application
├── prediction_helper.py       # ML model loading and prediction logic
├── requirements.txt           # Python dependencies
├── artifacts/                 # Pre-trained model and scaler
│   └── model_data.joblib      # Serialized model, scaler, and feature info
└── README.md                  # Documentation
```

## 📖 Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/suryasenthilr/ml-project-credit-risk-model.git
   cd ml-project-credit-risk-model
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Ensure model artifacts exist**
   - The model_data.joblib should be present in artifacts/ directory
   - Contains: trained model, scaler, feature list

## 🚀 Usage

### Running the Application

```bash
streamlit run main.py
```

The application will open at `http://localhost:8501`

### Using the Interface

1. **Fill Personal Information**
   - Enter applicant age (18-100 years)
   - Input annual income in INR
   - Select residence type (Owned/Rented/Mortgage)

2. **Enter Loan Details**
   - Specify loan amount requested
   - Set loan tenure in months
   - Choose loan purpose (Education/Home/Auto/Personal)
   - Select loan type (Secured/Unsecured)
   - Indicate number of open accounts

3. **Provide Credit History**
   - Input average Days Past Due (DPD)
   - Enter delinquency ratio as percentage
   - Specify credit utilization ratio

4. **View Calculated Metrics**
   - Real-time loan-to-income ratio
   - Automatic EMI calculation
   - Dynamic risk indicator scoring

5. **Calculate Credit Risk**
   - Click "Calculate Credit Risk" button
   - View assessment results with recommendations

## 🧠 Model Architecture

### Prediction Logic

The `prediction_helper.py` implements:

1. **Input Preparation**
   - Accepts 11 input features
   - One-hot encodes categorical variables
   - Creates dummy values for training consistency
   - Normalizes numeric features using MinMaxScaler

2. **Feature Engineering**
   ```python
   loan_to_income = loan_amount / income
   # One-hot encoding for categorical features
   # Feature scaling applied selectively
   ```

3. **Credit Score Calculation**
   - Base Score: 300
   - Score Range: 300-900 (600 point scale)
   - Uses logistic function for probability
   - Formula: `credit_score = 300 + (1 - default_probability) * 600`

4. **Rating Classification**
   - **Poor**: 300-499
   - **Average**: 500-649
   - **Good**: 650-749
   - **Excellent**: 750-900

### Model Components

The joblib file contains:
- `model`: Trained sklearn logistic regression classifier
- `scaler`: MinMaxScaler for feature normalization
- `features`: List of feature names expected by model
- `cols_to_scale`: Columns requiring scaling

## 📊 Input Features

| Feature | Type | Range | Description |
|---------|------|-------|-------------|
| age | Integer | 18-100 | Applicant age in years |
| income | Numeric | >0 | Annual income in INR |
| loan_amount | Numeric | >0 | Requested loan amount in INR |
| loan_tenure_months | Integer | 1+ | Repayment period in months |
| avg_dpd_per_delinquency | Numeric | 0+ | Average Days Past Due |
| delinquency_ratio | Numeric | 0-100 | Percentage of late payments |
| credit_utilization_ratio | Numeric | 0-100 | Credit used as % of available |
| num_open_accounts | Integer | 1-4 | Active loan accounts |
| residence_type | Categorical | Owned/Rented/Mortgage | Housing status |
| loan_purpose | Categorical | Education/Home/Auto/Personal | Loan use |
| loan_type | Categorical | Secured/Unsecured | Collateral requirement |

## 💼 Risk Assessment Factors

### High-Risk Indicators
- **Loan-to-Income Ratio > 3**: Excessive debt relative to income
- **Delinquency Ratio > 20%**: Pattern of late payments
- **Credit Utilization > 70%**: Over-reliance on credit

### Recommendations Logic
- **Default Probability > 30%**: High risk - loan amount reduction advised
- **Default Probability 10-30%**: Moderate risk - additional documentation needed
- **Default Probability < 10%**: Low risk - competitive rates eligible
- **Credit Score < 600**: Focus on improving payment history
- **Credit Score > 750**: Eligible for premium loan products

## 🔐 Key Components

### main.py
- Streamlit UI configuration and layout
- Custom CSS styling for professional appearance
- Form input handling and validation
- Sidebar with application guide and risk factors
- Results display with recommendations

### prediction_helper.py
- `prepare_input()`: Converts user inputs to model-ready format
- `predict()`: Main prediction function
- `calculate_credit_score()`: Computes credit score and rating
- Feature encoding and scaling

## ⚙️ Configuration

### UI Customization
Edit `main.py` to modify:
- Theme colors (gradient hex codes)
- Page title and branding
- Input field ranges and defaults
- Recommendation thresholds

### Model Parameters
To retrain or update the model:
1. Replace `artifacts/model_data.joblib` with new trained model
2. Ensure feature names and scaler compatibility
3. Verify scaling columns match training

## 📝 Example Usage

```python
from prediction_helper import predict

# Sample input
probability, credit_score, rating = predict(
    age=28,
    income=1200000,
    loan_amount=2560000,
    loan_tenure_months=36,
    avg_dpd_per_delinquency=20,
    delinquency_ratio=30,
    credit_utilization_ratio=30,
    num_open_accounts=2,
    residence_type='Owned',
    loan_purpose='Home',
    loan_type='Secured'
)

print(f"Default Probability: {probability:.2%}")
print(f"Credit Score: {credit_score}")
print(f"Rating: {rating}")
```

## 📈 Performance Metrics

The model predictions include:
- **Default Probability**: Calibrated probability score (0-1)
- **Credit Score**: Standardized 300-900 scale
- **Rating**: Categorical assessment for decision-making

## ⚠️ Disclaimer

This platform is a **predictive model for assessment purposes only**. Actual credit decisions should consider:
- Regulatory compliance requirements
- Additional documentation and verification
- Institutional credit policies
- Legal and operational constraints

## 🤝 Contributing

To contribute improvements:
1. Create a new branch for your feature
2. Make your changes with clear commit messages
3. Test thoroughly before submitting
4. Submit a pull request with description

## 👨‍💼 Author

**Surya S** - [GitHub Profile](https://github.com/suryasenthilr)

Powered by Advanced Machine Learning

## 🔗 Related Resources

- [Streamlit Documentation](https://docs.streamlit.io/)
- [Scikit-learn Models](https://scikit-learn.org/)
- [Pandas Data Manipulation](https://pandas.pydata.org/)

---

**Last Updated**: June 2025
**Status**: Active Development
