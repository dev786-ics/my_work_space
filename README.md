# Weather Forecasting Using Machine Learning

This project focuses on analyzing historical weather data from a  kaggle CSV dataset and building machine learning models to forecast temperature.

## Dataset

* Location details (Country, City, Time Zone)
* Temperature and Feels-like Temperature
* Humidity, Cloud Cover, and Precipitation
* Wind and Pressure Measurements
* Air Quality Indicators
* Sunrise, Sunset, Moonrise, and Moonset Information
* Last Updated Timestamp


1. Data Loading

   * Loaded weather data from a CSV file using Pandas.

2. Data Preprocessing

   * Handled missing values and invalid entries.
   * Converted date and time columns into appropriate datetime formats.
   * Extracted features such as Year, Month, Day, Hour, Sunrise Hour, and Sunset Hour.
   * Encoded categorical variables into numerical representations.

3. Exploratory Data Analysis (EDA)

   * Analyzed daily temperature trends.
   * Examined precipitation patterns.
   * Generated correlation heatmaps.
   * Visualized temperature distributions.
   * Performed day vs night and city-wise temperature analysis.

4. Time-Series Analysis

   * Converted `last_updated` into a datetime index.
   * Resampled data to compute daily average temperatures and daily precipitation totals.

5. Model Building

   * Built and evaluated multiple regression models:

    * Linear Regression
    * Decision Tree Regressor

## Model Performance

Model                         ---   RMSE  ---- R² Score 
Linear Regression             --- 1.4953  ---   0.9787 
Decision Tree                 --- 1.0825 ---  0.9889 
Decision Tree (`max_depth=5`) --- 1.4442 ---  0.9802 

## Conclusion

The project successfully demonstrates machine learning workflow for weather forecasting. The Decision Tree Regressor achieved the best predictive performance with an RMSE of approximately 1.08°C and an R² score of approximately 98.89%, while the pruned Decision Tree provided better generalization with reduced overfitting.
