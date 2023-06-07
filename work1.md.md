### 複製藉由ChatGPT改編自老師的範例
```python
import matplotlib.pyplot as plt
import numpy as np
from scipy.optimize import minimize

x = np.array([0, 1, 2, 3, 4], dtype=np.float32)
y = np.array([1.9, 3.1, 3.9, 5.0, 6.2], dtype=np.float32)

def predict(a, xt):
    return a[0] + a[1] * xt

def MSE(a, x, y):
    total = 0
    for i in range(len(x)):
        total += (y[i] - predict(a, x[i])) ** 2
    return total / len(x)  # 將總和除以樣本數求平均

def optimize():
    p0 = [0, 0]  # 初始的 p 值
    result = minimize(MSE, p0, args=(x, y))
    p_optimal = result.x
    return p_optimal

p = optimize()
print('Optimal p:', p)

# 繪製圖形
y_predicted = list(map(lambda t: p[0] + p[1] * t, x))
print('y_predicted:', y_predicted)
plt.plot(x, y, 'ro', label='原始數據')
plt.plot(x, y_predicted, label='回歸線')
plt.legend()
plt.show()
```
輸出結果:
```python
Optimal p: [1.74000018 1.04000025]
y_predicted: [1.7400001802444458, 2.780000425338745, 3.8200006704330444, 4.860000915527344, 5.900001160621643]

```