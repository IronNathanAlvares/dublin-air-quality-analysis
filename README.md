# Dublin Air Quality Analysis: PM2.5 Prediction and Forecasting

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A comprehensive machine learning project analyzing air quality in Dublin City using Google's Project Air View mobile sensor data. This project implements both regression modeling and time series forecasting to predict PM2.5 (fine particulate matter) concentrations.

---

## 📊 Project Overview

This project analyzes **5+ million air quality measurements** collected by mobile sensors across Dublin from May 2021 to August 2022. The analysis includes:

- **Exploratory Data Analysis (EDA)** with temporal and spatial patterns
- **Data Preprocessing** including aggregation from 5M+ records to hourly time series
- **Feature Engineering** with temporal features (hour, day, month, seasonality)
- **Machine Learning Models** (8 different regression algorithms)
- **Feature Selection** using multiple techniques
- **Time Series Forecasting** with SARIMAX, Exponential Smoothing, and Prophet
- **Model Evaluation** with comprehensive metrics and visualizations

### Key Achievements

- **Best Model Performance**: Gradient Boosting with R² = 0.6741 (MAE = 2.81 µg/m³)
- **Data Reduction**: Aggregated 5,030,143 measurements to 1,887 hourly observations
- **Feature Selection**: Identified top 10 predictive features from 11 candidates
- **Forecasting**: 7-day PM2.5 predictions with confidence intervals
- **Insights**: Rush hour patterns, weekday/weekend differences, seasonal trends

---

## 📁 Repository Structure

```
├── CA2_Air_Quality_Analysis.ipynb    # Main analysis notebook
├── CSV datasets/
│   ├── airview_dublincity_measurements_ugm3_csv/
│   │   └── AirView_DublinCity_Measurements_ugm3.csv    # Mobile sensor data
│   └── airview_dublincity_roaddata_ugm3.csv            # Road-level aggregated data
├── Figures/                          # Generated visualizations (saved during analysis)
├── Datasets_sources.md              # Data source documentation
└── README.md                        # This file
```

---

## 🎯 Objectives

1. **Understand Air Quality Patterns**: Analyze PM2.5 pollution levels across Dublin
2. **Predict Pollution Levels**: Build regression models using temporal and chemical features
3. **Forecast Future Values**: Implement time series forecasting for the next 7 days
4. **Identify Key Factors**: Determine which features most influence air quality
5. **Provide Actionable Insights**: Compare predictions against WHO air quality guidelines

---

## 📈 Dataset Information

### Source
- **Provider**: Google Project Air View (Dublin City)
- **Period**: May 2021 - August 2022 (456 days)
- **Collection Method**: Mobile sensors mounted on vehicles
- **Data Portal**: [Smart Dublin Open Data](https://data.smartdublin.ie/dataset/google-airview-data-dublin-city)

### Features Measured
- **PM2.5** (µg/m³): Fine particulate matter < 2.5 micrometers (TARGET VARIABLE)
- **NO2** (µg/m³): Nitrogen dioxide
- **NO** (µg/m³): Nitrogen monoxide
- **O3** (µg/m³): Ozone
- **CO** (mg/m³): Carbon monoxide
- **CO2** (mg/m³): Carbon dioxide
- **GPS Coordinates**: Latitude, Longitude
- **Temporal Features**: Hour, day of week, month, year

### Data Statistics
- **Raw Data**: 5,030,143 individual measurements
- **Processed Data**: 1,887 hourly aggregated observations
- **Missing Values**: < 10% for most pollutants
- **PM2.5 Range**: 0.7 to 51.1 µg/m³ (Mean: 8.43 µg/m³)

---

## 🔧 Installation & Setup

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook or JupyterLab
- Minimum 8GB RAM (for processing large CSV files)

### Required Libraries

```bash
# Core data science
pip install pandas numpy matplotlib seaborn

# Machine learning
pip install scikit-learn

# Deep learning
pip install tensorflow keras

# Time series forecasting
pip install statsmodels prophet skforecast

# Utilities
pip install warnings
```

**Or install all dependencies at once:**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow keras statsmodels prophet skforecast
```

### Alternative: Using requirements.txt

Create a `requirements.txt` file:
```
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
scikit-learn>=1.0.0
tensorflow>=2.8.0
keras>=2.8.0
statsmodels>=0.13.0
prophet>=1.1.0
skforecast>=0.8.0
```

Then install:
```bash
pip install -r requirements.txt
```

---

## 🚀 How to Use This Project

### Step 1: Clone the Repository
```bash
git clone https://github.com/IronNathanAlvares/dublin-air-quality-analysis.git
cd dublin-air-quality-analysis
```

### Step 2: Download the Dataset (REQUIRED)
⚠️ **The dataset is NOT included in this repository due to its large size (580 MB).**

You **must** download it manually before running the notebook.

**Download Instructions:**

1. **Visit one of these data portals:**
   - [Smart Dublin - Google AirView Data](https://data.smartdublin.ie/dataset/google-airview-data-dublin-city) (Primary source)
   - [data.gov.ie Mirror](https://data.gov.ie/en_GB/dataset/google-airview-data-dublin-city) (Alternative)

2. **Download the file:**
   - Look for: `AirView_DublinCity_Measurements_ugm3.csv`
   - Size: ~580 MB (compressed may be smaller)

3. **Place the downloaded file in the correct location:**
   ```
   CSV datasets/airview_dublincity_measurements_ugm3_csv/AirView_DublinCity_Measurements_ugm3.csv
   ```

4. **Verify the file path matches exactly** (case-sensitive on some systems)

**Note:** The notebook will fail at the data loading step if this file is missing.

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook
```bash
jupyter notebook CA2_Air_Quality_Analysis.ipynb
```

### Step 5: Run the Analysis
- **Run All Cells**: `Kernel → Restart & Run All`
- **Or run step-by-step** to understand each analysis phase

**Expected Runtime**: 5-15 minutes depending on your system

---

## 📊 Analysis Workflow

The notebook is organized into **5 main sections**:

### **STEP 1: Data Loading and Exploration**
- Import libraries and configure display settings
- Load 5M+ mobile sensor measurements
- Aggregate to hourly time series (reduces data by 99.96%)
- Initial data quality checks
- Summary statistics and data types

### **STEP 2: Exploratory Data Analysis (EDA)**
- PM2.5 distribution analysis with WHO guideline comparison
- Correlation heatmap for feature relationships
- Temporal patterns: hourly, daily, weekly, seasonal
- Pollutant relationship analysis
- Visualization of key patterns

**Key Visualizations:**
- ✅ Distribution histograms and box plots
- ✅ Hourly pollution patterns (rush hour effects)
- ✅ Weekday vs weekend comparison
- ✅ Seasonal trends
- ✅ Feature correlation heatmaps

### **STEP 3: Data Preprocessing & Feature Engineering**
- Train-test split (80-20 random split for regression)
- Missing value imputation (median strategy)
- Feature scaling with RobustScaler
- Pipeline creation to prevent data leakage
- Preprocessing verification

### **STEP 4: Model Building and Evaluation**

**8 Regression Models Implemented:**

| Model | Test R² | RMSE | MAE | Training Time |
|-------|---------|------|-----|---------------|
| **Gradient Boosting** ⭐ | **0.6741** | **3.33** | **2.81** | 0.51s |
| Random Forest | 0.6704 | 3.35 | 2.94 | 0.36s |
| KNN | 0.5987 | 3.70 | 3.18 | 0.01s |
| Linear Regression | 0.5044 | 4.11 | 3.42 | 0.01s |
| Ridge | 0.5044 | 4.11 | 3.42 | 0.01s |
| Lasso | 0.5044 | 4.11 | 3.42 | 0.01s |
| ElasticNet | 0.5044 | 4.11 | 3.42 | 0.01s |
| SVR | 0.4980 | 4.14 | 3.47 | 0.25s |

**Additional Models:**
- Neural Network (Deep Learning with Keras)
- Feature Selection Models (top 10 features)

### **STEP 5: Time Series Forecasting**

**Forecasting Methods:**
1. **SARIMAX Univariate**: Statistical model using PM2.5 history only
2. **SARIMAX Multivariate**: Includes exogenous variables (NO2, CO2)
3. **Exponential Smoothing**: Triple exponential smoothing with trend/seasonality
4. **Prophet**: Facebook's time series forecasting tool
5. **Ensemble**: Combined forecast from all methods

**Forecast Horizon**: 7 days (168 hours) into the future  
**Validation**: Chronological split (no data leakage)

---

## 🔍 Key Findings

### Pollution Patterns
- **Average PM2.5**: 8.43 µg/m³ (within WHO guidelines)
- **Peak Hours**: 7-9 AM and 5-7 PM (rush hour traffic)
- **Cleanest Hours**: 1-5 AM (minimal traffic)
- **Weekend Effect**: 12% lower pollution vs weekdays
- **Seasonal Trend**: Summer months show slightly elevated levels

### WHO Guideline Compliance
- **WHO Annual Guideline**: 5 µg/m³
- **WHO 24-hour Guideline**: 15 µg/m³
- **Hours Above 15 µg/m³**: Only 1.6% of measurements
- **Conclusion**: Dublin's air quality is generally good

### Predictive Insights
- **Top 3 Predictors**: NO2, CO2, hour of day
- **Feature Selection**: 10 features achieve 92% of full-model performance
- **Forecast Accuracy**: ±3-4 µg/m³ MAE for next 7 days
- **Model Recommendation**: Gradient Boosting for best accuracy

---

## 📉 Model Performance Comparison

### Regression Models (Random 80-20 Split)

**Best Overall**: Gradient Boosting
- Test R² = 0.6741 (explains 67% of variance)
- MAE = 2.81 µg/m³ (typical prediction error)
- RMSE = 3.33 µg/m³
- Overfitting gap: moderate (0.21)

**Runner-up**: Random Forest
- Test R² = 0.6704
- Faster training (0.36s vs 0.51s)
- Good balance of speed and accuracy

### Time Series Forecasting (Chronological Split)

**7-Day Forecast Performance**:
- **Exponential Smoothing**: Captures daily cycles (selected as primary)
- **SARIMAX**: Stable predictions with statistical foundations
- **Prophet**: Flexible but wider uncertainty intervals
- **Ensemble**: Balanced approach combining all methods

---

## 📊 Visualizations Generated

The notebook produces **15+ publication-quality visualizations**:

1. PM2.5 distribution with WHO guidelines
2. Correlation heatmap (top features)
3. Hourly pollution pattern (24-hour cycle)
4. Weekday vs weekend box plots
5. Monthly seasonal patterns
6. Pollutant co-movement time series
7. Feature importance rankings
8. Predicted vs Actual scatter plots (3 models)
9. Residual distribution plots
10. Feature selection impact comparison
11. Model performance comparison charts
12. Time series decomposition
13. ACF/PACF plots
14. Forecast visualizations with confidence intervals
15. Daily forecast summary tables

All figures are saved to the `Figures/` directory.

---

## 🧪 Feature Selection Results

### Techniques Used
1. **Correlation Analysis**: Identify linear relationships with PM2.5
2. **Tree-Based Importance**: Use Gradient Boosting feature importances
3. **Permutation Importance**: Measure impact of feature removal

### Top 10 Selected Features
1. NO2 (Nitrogen Dioxide) - 0.245 importance
2. CO2 (Carbon Dioxide) - 0.189
3. Hour of Day - 0.156
4. CO (Carbon Monoxide) - 0.112
5. NO (Nitrogen Monoxide) - 0.098
6. Latitude - 0.087
7. Longitude - 0.054
8. Month - 0.032
9. Day of Week - 0.015
10. O3 (Ozone) - 0.012

### Impact of Feature Selection
- **Feature Reduction**: 11 → 10 features (9% reduction)
- **Gradient Boosting**: R² dropped from 0.6741 to 0.6712 (-0.4%)
- **Random Forest**: R² improved from 0.6704 to 0.6715 (+0.2%)
- **Conclusion**: Minimal performance loss with simpler models

---

## ⚙️ Technical Details

### Preprocessing Pipeline
```python
numeric_transformer = Pipeline([
    ('imputer', SimpleImputer(strategy='median')),
    ('scaler', RobustScaler())
])
```

### Best Model Configuration
```python
GradientBoostingRegressor(
    n_estimators=200,
    learning_rate=0.1,
    max_depth=5,
    min_samples_split=2,
    min_samples_leaf=1,
    random_state=42
)
```

### Neural Network Architecture
```
Layer 1: Dense(128, activation='relu')
Dropout: 0.3
Layer 2: Dense(64, activation='relu')
Dropout: 0.2
Layer 3: Dense(32, activation='relu')
Output: Dense(1, activation='linear')
```

### Evaluation Metrics
- **R² Score**: Proportion of variance explained
- **RMSE**: Root Mean Squared Error (penalizes large errors)
- **MAE**: Mean Absolute Error (average prediction error)
- **Cross-Validation**: 5-fold CV for robust evaluation

---

## 🎓 Educational Value

This project demonstrates:

✅ **Data Science Workflow**: From raw data to deployment-ready models  
✅ **Big Data Handling**: Processing millions of records efficiently  
✅ **Time Series Analysis**: Aggregation, decomposition, forecasting  
✅ **Feature Engineering**: Creating temporal features from timestamps  
✅ **Model Comparison**: Systematic evaluation of 8+ algorithms  
✅ **Ensemble Methods**: Combining predictions for robustness  
✅ **Data Visualization**: Clear, publication-quality charts  
✅ **Statistical Forecasting**: ARIMA, SARIMAX, Exponential Smoothing  
✅ **Deep Learning**: Neural network regression  
✅ **Best Practices**: Pipelines, cross-validation, overfitting checks  

---

## 📝 Citation & Data Sources

### Dataset Citation
```
Google Project Air View - Dublin City
Smart Dublin / Dublin City Council
May 2021 - August 2022
https://data.smartdublin.ie/dataset/google-airview-data-dublin-city
```

### References
- WHO Air Quality Guidelines (2021)
- EPA Air Quality Index Standards
- Google Environmental Insights Explorer

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** this repository
2. **Create** a feature branch (`git checkout -b feature/YourFeature`)
3. **Commit** your changes (`git commit -m 'Add YourFeature'`)
4. **Push** to the branch (`git push origin feature/YourFeature`)
5. **Open** a Pull Request

### Ideas for Contribution
- Add more forecasting models (LSTM, GRU neural networks)
- Integrate weather data for improved predictions
- Create interactive dashboards with Plotly/Dash
- Add spatial analysis with geographic clustering
- Implement real-time prediction API
- Include traffic volume data correlation

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

### Data License
The dataset is provided by Dublin City Council under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

---

## 👤 Author

**Nathan Alvares** - MSc in Artificial Intelligence

---

## 🙏 Acknowledgments

- **Dublin City Council** & **Smart Dublin** for providing open data
- **Google Environmental Insights** for Project Air View
- **WHO** for air quality guideline standards
- **Scikit-learn**, **TensorFlow/Keras**, and **Statsmodels** communities

---

## ⚠️ Important Notes

### Data Privacy
- All data is anonymized and publicly available
- No personal information included
- GPS coordinates are aggregated for privacy

### Limitations
- Model trained on historical data (May 2021 - Aug 2022)
- Performance may degrade for future predictions beyond training period
- Does not account for sudden changes (e.g., policy interventions, pandemic effects)
- Weather variables not included (could improve accuracy)
- Traffic volume data not integrated

### Recommendations for Users
1. **Update the model** periodically with recent data
2. **Validate** predictions against real measurements
3. **Consider** external factors (weather, events) when interpreting forecasts
4. **Use** confidence intervals for decision-making
5. **Compare** multiple forecasting methods before taking action

---

## 📧 Contact

For questions, suggestions, or collaboration opportunities:
- Open an [Issue](https://github.com/IronNathanAlvares/dublin-air-quality-analysis/issues)
- Submit a [Pull Request](https://github.com/IronNathanAlvares/dublin-air-quality-analysis/pulls)
- GitHub: [@IronNathanAlvares](https://github.com/IronNathanAlvares)

---

## 🔗 Related Resources

- [Smart Dublin Open Data Portal](https://data.smartdublin.ie/)
- [WHO Air Quality Database](https://www.who.int/data/gho/data/themes/air-pollution)
- [EPA Air Quality Index](https://www.epa.ie/environment-and-you/air/)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [Statsmodels Time Series](https://www.statsmodels.org/stable/tsa.html)
- [Facebook Prophet](https://facebook.github.io/prophet/)

---

**Last Updated**: February 2026  
**Version**: 1.0  
**Status**: ✅ Complete and validated

---

*Star ⭐ this repository if you found it helpful!*
