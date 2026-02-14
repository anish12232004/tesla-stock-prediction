📈 Tesla Stock Price Prediction using LSTM

🔍 Project Overview

This project implements a Deep Learning-based time series forecasting model using Long Short-Term Memory (LSTM) networks to predict stock prices of Tesla, Inc.

The model is trained on historical stock data and is capable of:

Predicting future stock prices

Forecasting the next 30 days

Visualizing actual vs predicted values

Saving and reloading trained models

This project demonstrates practical application of deep learning in financial time-series forecasting.

📊 Dataset Information

Dataset Source:
Historical stock price data was collected from Kaggle Website.

Features Used:

Date, Open, High, Low, Close, Volume

For prediction, the Closing Price was used.

🧹 Data Preprocessing Steps

-> Loaded dataset using Pandas.

-> Selected the Close price column.

-> Converted data into NumPy array format.

-> Applied MinMaxScaler to normalize values between 0 and 1.

-> Created sequences of 60 time steps (previous 60 days) to predict next day.

-> Split dataset into:

    80% Training Data

    20% Testing Data

Normalization improves neural network convergence and stability.

🧠 LSTM Model Architecture

The LSTM architecture used:

- Input Layer (60 time steps)

- First LSTM Layer (50 units, return_sequences=True)

- Second LSTM Layer (50 units)

- Dense Layer (25 neurons)

- Output Dense Layer (1 neuron for stock price)

Why LSTM?

LSTM is suitable for time-series forecasting because:

- It captures long-term dependencies

- Handles sequential data efficiently

- Avoids vanishing gradient problem

Steps to Run the Project:

1️⃣ Install Dependencies: pip install numpy pandas matplotlib scikit-learn tensorflow

2️⃣ Run Notebook

- Data loading

- Data preprocessing

- Model building

- Model training

- Evaluation

- Visualization

- Future forecasting

3️⃣ Save Model

4️⃣ Load Saved Model

📈 Model Performance Summary

Evaluation Metrics:

RMSE: 12.048869102627922

MAE: 9.572939064963805

MSE: 145.1752466522618

Interpretation:

The RMSE value of ~12 indicates an average prediction error of approximately $12 per stock price.

Considering Tesla’s stock price range, this corresponds to approximately 4–5% relative error, which indicates strong predictive performance for financial time-series forecasting.

📌 Conclusion

This project demonstrates the practical application of LSTM networks for stock price prediction.

The model achieved strong predictive performance with low error rates and successfully forecasted future stock prices.

The trained model was saved and reloaded for reproducibility, making the project production-ready.

📁 Project Structure

Tesla-Stock-Prediction/
│
├── dataset.csv
├── tesla_lstm_model.h5
├── Tesla_Stock_Prediction.ipynb
└── README.md

🏁 Final Result

✔ Deep Learning Project
✔ Time-Series Forecasting
✔ Model Evaluation
✔ Visualization
✔ Future Prediction
✔ Model Saving & Loading
