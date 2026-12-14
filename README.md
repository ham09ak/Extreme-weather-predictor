# Extreme Weather Predictor

An exploratory notebook comparing machine-learning and deep-learning approaches
for identifying heavy-rainfall and heatwave events from weather forecasts.

## Repository layout

```text
notebooks/Extreme_weather_prediction.ipynb  Main analysis and model notebook
LICENSE                                      Project license
```

## Running the notebook

Open `notebooks/Extreme_weather_prediction.ipynb` in Jupyter or Google Colab.
The notebook uses the OpenWeather 5-day forecast API and requires an API key;
create one through [OpenWeather](https://openweathermap.org/forecast5) and
configure it in the notebook's API request.

The notebook uses Python, pandas, NumPy, Matplotlib, scikit-learn, PyTorch, and
requests. Install the packages in the environment used to run the notebook.

The notebook defines an extreme event as rainfall above 20 mm in three hours
or temperature above 35 °C, then compares a random forest classifier with a
multilayer perceptron.
