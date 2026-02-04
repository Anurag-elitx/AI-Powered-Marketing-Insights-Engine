# Marketing Analytics ML Project

A machine learning project that predicts customer response to marketing campaigns using classification algorithms.

## Overview

This project analyzes marketing campaign data to predict whether customers will accept marketing offers. It uses customer demographics, purchasing behavior, and previous campaign responses to build a predictive model.

## Features

- **Data Analysis**: Exploratory data analysis with visualizations
- **Machine Learning Models**: Multiple algorithms tested (Logistic Regression, Random Forest, XGBoost, SVM, KNN)
- **Web Interface**: Flask-based API for real-time predictions
- **Model Persistence**: Trained model saved for production use

## Project Structure

```
MarketingAnalytics_ML_Project/
├── data/                    # JSON files for data encoding
├── documentation/           # Dataset and presentation files
├── models/                  # Saved ML model
├── reports/                 # Generated visualizations
├── resources/               # Project resources
└── src/
    ├── api/                 # Flask web server
    │   ├── server.py        # Main API server
    │   └── templates/       # HTML templates
    ├── utils/               # Utility modules
    │   ├── apis_tb.py       # Prediction API functions
    │   ├── mining_data_tb.py    # Data processing utilities
    │   ├── models.py        # Model utilities
    │   └── visualization_tb.py  # Visualization functions
    └── main.ipynb           # Main analysis notebook
```

## Requirements

**Software:**
- Python 3.8+
- Visual Studio Code (recommended)

**Hardware:**
- Processor: Intel i5 or equivalent
- RAM: 16GB recommended

**Python Libraries:**
```
pandas
numpy
matplotlib
seaborn
scikit-learn
xgboost
flask
plotly
```

## Usage

### Running the Prediction Server

1. Navigate to the API directory:
   ```bash
   cd src/api
   ```

2. Start the Flask server:
   ```bash
   python server.py
   ```

3. Open your browser and go to `http://localhost:6060`

4. Fill in the customer data form and submit to get predictions:
   - **1**: Customer will accept the campaign
   - **0**: Customer will not accept the campaign

## Model Performance

The project tests multiple classification algorithms and selects the best performing model based on accuracy and other metrics. The final model achieves over 80% prediction accuracy.
