# Implementation of Univariate Linear Regression
## AIM:
To implement univariate Linear Regression to fit a straight line using least squares.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm
1. Get the independent variable X and dependent variable Y.
2. Calculate the mean of the X -values and the mean of the Y -values.
3. Find the slope m of the line of best fit using the formula. 
<img width="231" alt="image" src="https://user-images.githubusercontent.com/93026020/192078527-b3b5ee3e-992f-46c4-865b-3b7ce4ac54ad.png">
4. Compute the y -intercept of the line by using the formula:
<img width="148" alt="image" src="https://user-images.githubusercontent.com/93026020/192078545-79d70b90-7e9d-4b85-9f8b-9d7548a4c5a4.png">
5. Use the slope m and the y -intercept to form the equation of the line.
6. Obtain the straight line equation Y=mX+b and plot the scatterplot.

## Program:
```
/*
Program to implement univariate Linear Regression to fit a straight line using least squares.
Developed by: P SHERIL
RegisterNumber: 212225230262
*/
```
```
import numpy as np
from sklearn.linear_model import LinearRegression
import matplotlib.pyplot as plt

x=np.array([10,20,30,50,52]).reshape(-1,1)
y=np.array ([12, 14,16,18, 20])

model=LinearRegression()
model.fit(x,y)
y_=model.predict(x)

print("Slope:", model.coef_[0])
print("Intercept:", model.intercept_)

plt.scatter(x,y, color='purple', label="actual_Data")
plt.plot(x,y_, color='green', label="Regression_Line")
plt.xlabel("X") plt.ylabel("Y")
plt.legend()
plt.show()
```


## Output:

<img width="770" height="616" alt="image" src="https://github.com/user-attachments/assets/73eeea33-f0a9-4fc3-8f2e-21fecee7f42c" />




## Result:
Thus the univariate Linear Regression was implemented to fit a straight line using least squares using python programming.
