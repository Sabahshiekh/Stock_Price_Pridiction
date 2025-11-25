# Stock_Price_Pridiction
Predicting stock closing prices using historical data and Linear Regression. The project includes data cleaning, exploratory analysis, feature selection, model training, evaluation, and visualizations like trend plots and actual vs predicted charts. A simple and clear ML baseline model.
Stock Price Prediction Using Linear Regression

📌 Project Overview
This project aims to predict future stock closing prices using historical stock market data.
A simple and effective Linear Regression model is used to learn the relationship between past stock values and future prices.
The project demonstrates a complete machine learning workflow — including data cleaning, feature engineering, EDA, model training, evaluation, and visualization.

📊 Dataset Description
The dataset includes the following features:
Date – Timeline of stock data
Open – Opening price
High – Highest price of the day
Low – Lowest price of the day
Close – Closing price (Target Variable)
Volume – Number of shares traded
🎯 Target Variable: Close Price

🧹 Data Preprocessing
Steps performed before model building:
Converted date column to proper datetime format
Handled missing or invalid values
Selected relevant numeric features
Scaled/normalized features (optional)
Split dataset into train and test sets

📈 Exploratory Data Analysis (EDA)
Key visualizations included:
Close Price trend over time
OHLC (Open, High, Low, Close) line graph
Moving Averages (7-day, 30-day)
Volume chart
Correlation heatmap
Close price distribution
These graphs help understand stock movement, volatility, and feature relationships.

🤖 Model Used – Linear Regression
Only Linear Regression is used in this project as a baseline model.
It helps establish a simple but clear understanding of how stock features affect the closing price.

Model Steps:
Select features (Open, High, Low, Volume)
Assign Close Price as the target
Fit Linear Regression on training data
Predict values on test data
Compare actual vs predicted prices

📉 Model Evaluation
Metrics used:
MSE (Mean Squared Error)
RMSE (Root Mean Squared Error)
R² Score
Additionally, an Actual vs Predicted graph is plotted to visualize model performance.

📊 Visualizations
Close Price Time-Seriel
Moving Averages
Volume Trend
Correlation Heatmap
Actual vs Predicted Plot
These insights help understand both the dataset and model performance.

🗂 Project Structure
📁 Stock Price Prediction
│
├── 📄 StockPrice.ipynb        # Main project notebook
├── 📄 README.md               # Project documentation
└── 📁 dataset/                # Stock price CSV file

🛠 Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-Learn
Jupyter Notebook / Google Colab

🚀 How to Run the Project
Clone the repository
Install required libraries
Open the .ipynb noteboo
Run all cells step-by-step

📥 Future Improvements
Use advanced models like Random Forest, XGBoost, and LSTM
Add technical indicators (RSI, MACD, Bollinger Bands)
Deploy model using Flask or Streamlit

📢 Conclusion
This project provides a simple and clear approach to stock price prediction using Linear Regression.
It is ideal for beginners who want to understand financial forecasting using machine learning.
