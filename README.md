# adaptive-filter
# 📘 自適應濾波器 - NLMS 演算法

## 📌 簡介

本專案介紹 **NLMS（正規化最小均方）演算法**，常用於訊號處理領域。

---

## 🖼️ 演算法公式

![Algorithm](https://via.placeholder.com/400x200)

---

## 🔢 執行步驟

### 1. 初始化

* $\hat{h}(0) = 0$

### 2. 建立輸入向量

$$
x(n) = [x(n), x(n-1), ..., x(n-p+1)]^T
$$

### 3. 計算誤差

$$
e(n) = d(n) - \hat{h}^H(n)x(n)
$$

### 4. 更新係數

$$
\hat{h}(n+1) = \hat{h}(n) + \frac{\mu e^*(n)x(n)}{x^H(n)x(n)}
$$

---

## 📊 應用

* 雜訊消除
* 系統辨識
* 音訊處理

---

## ✅ 優點

* 收斂速度快
* 穩定性高於 LMS

---

## ⚠️ 缺點

* 計算較複雜

---

## 💻 範例程式碼

```python id="v6rf72"
import numpy as np
```

---

## 📚 參考資料

* Adaptive Signal Processing - Haykin

---

