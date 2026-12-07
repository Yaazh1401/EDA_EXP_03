**EXP 3 - Delhi Air Quality Analysis**

**Aim**


To compare air quality parameters in Delhi across different stations and analyze the relationship between pollutants (e.g., PM2.5 and NO₂) using scatter plots and correlation analysis.


**Procedure / Algorithm**

1)Load the dataset using pandas.

2)Preprocess the data:

3)Convert the date column (period.datetimeFrom.utc) to datetime format.

4)Drop missing or invalid values.

5)Pivot the dataset so each pollutant (parameter) becomes a separate column.

6)Plot scatter plot between PM2.5 and NO₂ to study their relationship.

7)Plot correlation heatmap between all pollutants to identify relationships.

8)Interpret the results — identify which pollutants are correlated and which stations are most polluted.


**Program**

**Name :Yaazhini S**

**Reg No:212224230308**

## program
### Q1. Load the dataset and perform preprocessing
```
# Import libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.preprocessing import MinMaxScaler, StandardScaler

# Load data
df = pd.read_csv("del-sirifort-cpcb-2024-25 (1).csv")

# Select columns
cols = ['PM2.5 (µg/m³)', 'PM10 (µg/m³)', 'NO2 (µg/m³)', 'Ozone (µg/m³)']
data = df[cols].apply(pd.to_numeric, errors='coerce').fillna(0)

# 1. Preprocessing
print(data.head())
print("Shape:", data.shape)
print("Missing values:\n", data.isnull().sum())
```
### Q2. Distribution analysis using histograms
```
# 2. Distribution - Histogram
data.hist(figsize=(10,7))
plt.show()
```
### Q3. Calculate numerical summary
```
# 3. Numerical Summary
print("\nNumerical Summary:")
print(data.describe().T[['mean', 'min', '25%', '50%', '75%', 'max']])
print("\nMode:")
print(data.mode().iloc[0])
```
### Q4. Calculate measures of spread
```
# 4. Measures of Spread
print("\nMeasures of Spread:")
print("Range:\n", data.max() - data.min())
print("Variance:\n", data.var())
print("Standard Deviation:\n", data.std())
print("CV (%):\n", (data.std()/data.mean())*100)
```
### Q5. Construct box plots and detect outliers using IQR
```
# 5. Boxplot + Outliers
data.plot(kind='box', figsize=(10,6))
plt.show()

for c in cols:
    Q1 = data[c].quantile(.25)
    Q3 = data[c].quantile(.75)
    IQR = Q3 - Q1
    out = data[(data[c] < Q1-1.5*IQR) | (data[c] > Q3+1.5*IQR)]
    print(c, "Outliers:", len(out))
```
### Q6. Perform Min-Max scaling
```
# 6. Min-Max Scaling
mm = MinMaxScaler()
print("\nMin-Max Scaling:")
print(pd.DataFrame(mm.fit_transform(data), columns=cols).head())
```
### Q7. Perform Z-score standardization using StandardScaler
```
# 7. Z-Score Standardization
ss = StandardScaler()
print("\nZ-Score:")
print(pd.DataFrame(ss.fit_transform(data), columns=cols).head())
```
### Q8. Calculate Gini coefficient
```
# 8. Gini Coefficient

def gini(x):
    x = np.sort(x)
    n = len(x)
    return (2 * np.sum((np.arange(1, n+1)) * x)) / (n * np.sum(x)) - (n+1)/n

print("\nGini Coefficient:")

for c in cols:
    print(c, ":", round(gini(data[c].values), 4))
```



**Output**

<img width="710" height="287" alt="image" src="https://github.com/user-attachments/assets/9d4774f6-62c8-4052-9904-977fd5def178" />
<img width="1266" height="845" alt="image" src="https://github.com/user-attachments/assets/40658a16-f02c-4bc3-ac79-a60c96b2ab00" />
<img width="765" height="338" alt="image" src="https://github.com/user-attachments/assets/044285b2-3e1d-4c67-aa42-17bf78298460" />
<img width="532" height="577" alt="image" src="https://github.com/user-attachments/assets/7779892b-1f97-4f61-9337-b363400bb02d" />
<img width="1325" height="747" alt="image" src="https://github.com/user-attachments/assets/bd44999d-e6ba-4e11-8fef-1492697cf9ed" />
<img width="727" height="200" alt="image" src="https://github.com/user-attachments/assets/dfa22b80-a59e-47e4-9f64-d80aac8b6171" />
<img width="698" height="192" alt="image" src="https://github.com/user-attachments/assets/3bceec2d-7daf-4499-a3cf-c20473b20968" />
<img width="362" height="187" alt="image" src="https://github.com/user-attachments/assets/b5190beb-9730-4487-927a-612f994fe9aa" />

**Interpretation**

1)PM2.5 and NO₂ show a strong positive correlation, suggesting that both pollutants increase together, likely due to vehicle and industrial emissions.

2) write other insights

**Result**

The dataset was successfully loaded and processed to extract pollutant-wise and station-wise air quality data for Delhi.


