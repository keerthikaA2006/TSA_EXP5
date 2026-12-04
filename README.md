# Ex.No: 05  IMPLEMENTATION OF TIME SERIES ANALYSIS AND DECOMPOSITION

### AIM:
To Illustrates how to perform time series analysis and decomposition on the monthly average temperature of a city/country and for airline passengers.

### ALGORITHM:
1. Import the required packages like pandas and numpy
2. Read the data using the pandas
3. Perform the decomposition process for the required data.
4. Plot the data according to need, either seasonal_decomposition or trend plot.
5. Display the overall results.

### PROGRAM:
```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from statsmodels.tsa.seasonal import seasonal_decompose

# Step 1: Load the dataset, Convert Date column to datetime format, Set it as index

data = pd.read_csv('/content/gld_price_data.csv', parse_dates=['Date'], index_col='Date')

# Step 2: Perform seasonal decomposition

decomposition = seasonal_decompose(data['GLD'], model='additive', period=252)

# Step 3: Plot the decomposition

plt.figure(figsize=(10, 12))

# Original Data
plt.subplot(411)
plt.plot(data['GLD'], label='Gold Price')
plt.legend(loc='upper left')
plt.title('Original Gold Price Data')

# Trend Plot
plt.subplot(412)
plt.plot(decomposition.trend, label='Trend', color='orange')
plt.legend(loc='upper left')
plt.title('Linear Trend Plot')

# Seasonal Plot
plt.subplot(413)
plt.plot(decomposition.seasonal, label='Seasonal', color='green')
plt.legend(loc='upper left')
plt.title('Seasonality Plot')

# Residual Plot
plt.subplot(414)
plt.plot(decomposition.resid, label='Residual', color='red')
plt.legend(loc='upper left')
plt.title('Residual Plot')

plt.tight_layout()

plt.show()
```

### OUTPUT:
## Original Time series data:
<img width="997" height="297" alt="image" src="https://github.com/user-attachments/assets/a3601027-337e-4d0a-9bfc-9247795c299e" />

## Linear Trend plot:
<img width="988" height="297" alt="image" src="https://github.com/user-attachments/assets/e2b544ec-a696-40c1-95b8-3d9dba3cc197" />

## Seasonality plot:
<img width="992" height="297" alt="image" src="https://github.com/user-attachments/assets/51e7e11a-dd77-4004-a4f8-1bf50936305e" />

## Residual plot:
<img width="991" height="302" alt="image" src="https://github.com/user-attachments/assets/4d18d419-b802-4654-8cdb-53416e514d8a" />


### RESULT:
Thus we have created the python code for the time series analysis and decomposition.

# Ex.No:06- Implement Holt Winters method in Python.

### AIM:
To implement the Holt Winters Method Model using Python.

### ALGORITHM:
1. You import the necessary libraries
2. You load a CSV file containing daily sales data into a DataFrame, parse the 'date' column as
datetime, set it as index, and perform some initial data exploration
3. Resample it to a monthly frequency beginning of the month
4. You plot the time series data, and determine whether it has additive/multiplicative
trend/seasonality
5. Split test,train data,create a model using Holt-Winters method, train with train data and
Evaluate the model predictions against test data
6. Create teh final model and predict future data and plot i

### PROGRAM:
```
# EXPERIMENT 6: HOLT-WINTERS METHOD

import zipfile
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

from statsmodels.tsa.holtwinters import ExponentialSmoothing
from statsmodels.tsa.seasonal import seasonal_decompose
from sklearn.metrics import mean_squared_error, mean_absolute_error

# Load dataset
with zipfile.ZipFile("ml-100k.zip", "r") as z:
    data = pd.read_csv(
        z.open("ml-100k/u.data"),
        sep="\t",
        names=["user_id", "movie_id", "rating", "timestamp"]
    )

data["date"] = pd.to_datetime(
    data["timestamp"], unit="s", utc=True
).dt.tz_convert(None).dt.normalize()

# Count daily ratings
daily_data = data.groupby("date").size().asfreq("D", fill_value=0)

print(daily_data.head())

# Plot daily data
daily_data.plot(figsize=(10, 4))
plt.title("Daily Movie Ratings")
plt.xlabel("Date")
plt.ylabel("Number of Ratings")
plt.show()

# Decomposition
decomposition = seasonal_decompose(
    daily_data, model="additive", period=7
)
decomposition.plot()
plt.show()

# Split training and testing data
split = int(len(daily_data) * 0.8)

train_data = daily_data[:split]
test_data = daily_data[split:]

# Create Holt-Winters model
model = ExponentialSmoothing(
    train_data,
    trend="add",
    seasonal="add",
    seasonal_periods=7,
    initialization_method="estimated"
).fit()

# Test prediction
test_predictions = model.forecast(steps=len(test_data))

# Plot test prediction
ax = train_data.plot(figsize=(10, 4))
test_predictions.plot(ax=ax)
test_data.plot(ax=ax)

ax.legend([
    "train_data",
    "test_predictions",
    "test_data"
])

ax.set_title("Visual Evaluation")
ax.set_xlabel("Date")
ax.set_ylabel("Number of Ratings")
plt.show()

# Model performance
rmse = np.sqrt(
    mean_squared_error(test_data, test_predictions)
)

mae = mean_absolute_error(test_data, test_predictions)

print("RMSE:", rmse)
print("MAE:", mae)

print("Standard Deviation:", daily_data.std())
print("Mean:", daily_data.mean())

# Final model
final_model = ExponentialSmoothing(
    daily_data,
    trend="add",
    seasonal="add",
    seasonal_periods=7,
    initialization_method="estimated"
).fit()

# Predict next 30 days
final_predictions = final_model.forecast(steps=30)

# Plot final prediction
ax = daily_data.plot(figsize=(10, 4))
final_predictions.plot(ax=ax)

ax.legend([
    "daily_ratings",
    "final_predictions"
])

ax.set_title("Prediction")
ax.set_xlabel("Date")
ax.set_ylabel("Number of Ratings")
plt.show()

print("Final Prediction:")
print(final_predictions)

print("RESULT:")
print("Thus, the Holt-Winters Method was implemented successfully.")
```
### OUTPUT:
## Scaled_data plot:
<img width="1127" height="495" alt="image" src="https://github.com/user-attachments/assets/8d0f3c49-bee9-4ea4-8f17-5ddb4ce998dd" />

## Decomposed plot:
<img width="792" height="613" alt="image" src="https://github.com/user-attachments/assets/7dbb9831-aa1c-4b5c-985b-c34bacf4e15b" />
<img width="1083" height="527" alt="image" src="https://github.com/user-attachments/assets/b811a41f-8820-4207-b1bd-ca506d3625a7" />


## Test prediction:
<img width="1085" height="542" alt="image" src="https://github.com/user-attachments/assets/e20de3b6-cfdd-4af6-a082-9b1d1446f57d" />



### RESULT:
Thus the program run successfully based on the Holt Winters Method model.






