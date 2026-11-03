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
