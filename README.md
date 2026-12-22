# Extreme Weather Predictor

A Jupyter notebook project that explores classifying extreme-weather events from forecast data. It uses OpenWeather's 5-day / 3-hour forecast API and defines an event as rainfall above 20 mm in three hours or temperature above 35 °C. The notebook compares a Random Forest classifier with a PyTorch MLP and evaluates classification metrics.

## Project layout

```text
Extreme_weather_prediction.ipynb   Data collection, preprocessing, modeling, and evaluation
LICENSE                            Project license
```

## Requirements

The notebook uses Python with Requests, Pandas, NumPy, Matplotlib, scikit-learn, and PyTorch. Review its import cells for the exact versions or additional packages required.

## Getting started

1. Create an OpenWeather API key and provide it to the notebook using a local environment variable or another untracked local configuration. Do not commit API keys.
2. Install the required packages in a Python environment.
3. Open `Extreme_weather_prediction.ipynb` in Jupyter and run its cells in order.

The notebook fetches forecast data, prepares features, trains and compares models, and visualizes the forecast series. Results can vary with the forecast response and model settings.

## Data source

[OpenWeather 5-day forecast API](https://openweathermap.org/forecast5). Follow the provider's terms and API limits.