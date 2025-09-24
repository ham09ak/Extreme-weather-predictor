# Extreme-weather-predictor
## 🌍 Project Overview
This project demonstrates the use of **Machine Learning (ML)** and **Deep Learning (DL)** techniques to predict extreme weather events (heavy rainfall or heatwaves) using meteorological data. The goal is to build a reproducible pipeline that fetches weather data, preprocesses it, trains models, and evaluates their performance.
---

## 🔑 Key Features
- Fetches 5-day / 3-hour interval weather forecast data from **OpenWeather API**
- Preprocesses data into a structured format using **Pandas**
- Defines an **extreme event** as:
- Rainfall > 20 mm in 3 hours **OR** Temperature > 35°C
- Builds and compares:
- A **RandomForestClassifier**  ML approach
- A simple **Deep Learning MLP model** using **PyTorch**
- Evaluates model performance with classification metrics (precision, recall, F1-score)
- Visualizes temperature and rainfall evolution over time


---


## 🛠️ Tech Stack
- **Python**
- **Pandas, Numpy, Matplotlib** → Data handling & visualization
- **scikit-learn** → RandomForest model & metrics
- **PyTorch** → Deep Learning model (MLP)
- **Requests** → API calls to OpenWeather


---


## 📊 Data Source
Weather data is collected from the **[OpenWeather 5-day/3-hour forecast API](https://openweathermap.org/forecast5)**.


You need to generate a free API key from OpenWeather to run this project.


---

## 👨‍💻 Author
- **Hamza AK**
