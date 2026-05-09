# ✈️ Flight Price Prediction Analysis – EDA

## 🔍 Project Overview
This project focuses on performing Exploratory Data Analysis (EDA) on Indian domestic flight data to understand the key factors affecting airline ticket prices.

The analysis explores how airline brands, flight duration, stops, routes, and departure timing influence pricing trends.

---

## 📁 Dataset Information
- Source: Kaggle – flight_price.xlsx  
- Total Raw Records: 10,683 flights  
- Records After Cleaning: 10,682 flights  
- Features: 11 Original Columns  

### Original Features
- Airline  
- Date_of_Journey  
- Source  
- Destination  
- Route  
- Dep_Time  
- Arrival_Time  
- Duration  
- Total_Stops  
- Additional_Info  
- Price  

### Engineered Features
- day  
- month  
- year  
- Arrival_hour  
- Arrival_mins  
- Dept_hour  
- Dept_mins  
- duration_hours  
- duration_mins  
- Stops_num  

- Dataset Type: Mixed (Numerical + Categorical)  
- Nature: Real-world airline pricing dataset  

---

## 🧹 Data Cleaning & Feature Engineering

### 📅 Date Parsing
Extracted:
```python
day, month, year
```
from Date_of_Journey column.

### 🕐 Time Parsing
Converted:
- Departure Time  
- Arrival Time  

into separate hour & minute features.

### ⏱️ Duration Parsing
Converted duration strings:
```python
2h 30m
```
into:
```python
duration_hours
duration_mins
```

Handled edge cases such as minute-only durations.

### 🛑 Stop Encoding
Mapped:
```python
non-stop → 0
1 stop → 1
2 stops → 2
```

### 🗑️ Removed Redundant Features
Dropped:
- Route column  
- Original datetime columns after feature extraction  

💡 Route was redundant because it already represented:
```python
Source + Destination + Stops
```

---

## 📊 Exploratory Data Analysis

### 🔹 Univariate Analysis
- Flight price distribution  
- Airline frequency distribution  
- Flight duration analysis  

### 🔹 Bivariate Analysis
- Stops vs Price  
- Airline vs Price  
- Duration vs Price  

### 🔹 Multivariate Analysis
- Correlation heatmap  
- Airline + Stops + Duration vs Price analysis  
- Route-based pricing trends  

---

## 📌 Key Insights

### 💰 Flight Price Distribution
- Average Price:
```python
₹9,087
```

- Maximum Price:
```python
₹79,512
```

→ Price distribution is highly right-skewed.

### ✈️ Airline Pricing Impact
- Jet Business average:
```python
₹58,359
```

- SpiceJet average:
```python
₹4,338
```

➡️ Airline category strongly impacts flight prices.

### 🛑 Stops vs Price
Surprisingly:
```python
Non-stop flights = Cheapest
```

Average prices:
- Non-stop → ₹5,025  
- 1 Stop → ₹10,594  
- 2 Stops → ₹12,716  

### 🔗 Strongest Predictors of Price
```python
Total_Stops → r = 0.604
Duration → r = 0.506
```

These two variables explained most of the price variation.

### 📅 Seasonal Trends
- March showed the highest average prices  
- Morning departures were most common  
- Afternoon flights were slightly more expensive  

### 🗺️ Route Insights
Most expensive route:
```python
Banglore → New Delhi
```

Delhi emerged as the costliest source and destination hub.

---

## 💡 Key Learnings

- Datetime parsing is a critical real-world data skill  
- Flight pricing is heavily influenced by stops and duration  
- Redundant features should be removed before modeling  
- Right-skewed data may require log transformation  
- EDA helps uncover hidden business pricing strategies  

---

## 🛠️ Tools & Technologies Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Plotly  
- Scikit-learn  

Examples:
- Price Distribution Histogram  
- Stops vs Price Analysis  
- Airline Pricing Comparison  
- Correlation Heatmap  
- Monthly Trend Charts  

---

## 🚀 How to Run the Project

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/flight-price-eda.git
```

### 2️⃣ Install Required Libraries
```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn
```

### 3️⃣ Run Jupyter Notebook
```bash
jupyter notebook
```

---

## 📌 Project Status
✅ Completed  
🔄 Open for improvements and feedback  

---

## 🤝 Connect With Me
I’m currently learning Data Analytics and building real-world projects.


## ⭐ If You Found This Useful
Give this repository a star ⭐ and share your feedback!
