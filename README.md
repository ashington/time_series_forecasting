# Time Series Forecasting

A comprehensive time series forecasting project implementing various machine learning and statistical models for predictive analysis.

## Overview

This project focuses on time series analysis and forecasting using multiple approaches including traditional statistical methods, machine learning algorithms, and deep learning models. The implementation includes exploratory data analysis, feature engineering, and model comparison.

## Datasets

The project includes several time series datasets:

- **Air Pollution Dataset** (`data/air_pollution.csv`): Daily air pollution measurements with meteorological features
  - Features: pollution levels, dew point, temperature, pressure, wind speed, snow, rain
  - Time period: Starting from 2010

- **International Airline Passengers** (`data/international_airline_passengers.csv`): Classic time series dataset
  - Monthly passenger counts from 1949 onwards

- **Training/Test Data** (`data/training.csv`, `data/test.csv`): Custom datasets for model training and evaluation

## Models & Libraries

This project implements multiple forecasting approaches:

### Statistical Models
- **ARIMA/SARIMA** (statsmodels, pmdarima)
- **Prophet** (fbprophet) - Facebook's forecasting tool

### Machine Learning Models
- **XGBoost** - Gradient boosting for time series
- **LightGBM** - Fast gradient boosting framework
- **Bayesian Optimization** - Hyperparameter tuning

### Deep Learning Models
- **GluonTS** (Amazon's toolkit) - Probabilistic time series models
- **TensorFlow** - Neural network architectures
- **MXNet** - Deep learning framework

### Analysis & Interpretation
- **SHAP** - Model interpretability and feature importance
- **Scikit-learn** - Preprocessing and evaluation metrics

## Installation

### Prerequisites
- Python 3.7+
- pip package manager

### Setup

1. Clone the repository:
```bash
git clone https://github.com/ashington/time_series_forecasting.git
cd time_series_forecasting
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Project Structure

```
TSF/
├── code/
│   └── 0_eds.ipynb          # Exploratory Data Analysis notebook
├── data/
│   ├── air_pollution.csv
│   ├── international_airline_passengers.csv
│   ├── training.csv
│   └── test.csv
├── requirements.txt          # Python dependencies
├── .gitignore
└── README.md
```

## Getting Started

1. Start with the exploratory data analysis notebook:
```bash
jupyter notebook code/0_eds.ipynb
```

2. The notebook contains:
   - Data loading and preprocessing
   - Exploratory data analysis
   - Feature engineering
   - Model training and evaluation

## Key Features

- Multiple forecasting models for comparison
- Automated hyperparameter tuning with Bayesian optimization
- Model interpretability with SHAP values
- Comprehensive data visualization with matplotlib
- Statistical analysis and diagnostics

## Dependencies

Key libraries used:
- pandas (1.2) - Data manipulation
- numpy - Numerical computing
- scikit-learn (0.24) - Machine learning utilities
- statsmodels (0.12.1) - Statistical models
- xgboost (1.1) - Gradient boosting
- lightgbm (3.2) - Fast gradient boosting
- fbprophet (0.7) - Time series forecasting
- gluonts (0.6) - Deep learning for time series
- tensorflow (2.7.2) - Neural networks
- shap (0.39) - Model interpretation
- matplotlib (3.4) - Visualization

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Contact

For questions or feedback, please open an issue on GitHub.
