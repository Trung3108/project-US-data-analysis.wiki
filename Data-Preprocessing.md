
## 🚩 Step 1: Problem Statement
- In here, I act as **a Sale Analyst**, working for the **Sale-Manager Level **to identify **three main question:**  
1. **"How was the company performance over 3 year recorded?"** (including, growth, profit, and performance between categorical feature) 
2. **"Clarifying the customer segment, and identifying which is the most valuable one?"** 
3. **"How was the performance of each sale team over 3 year records?"**

***

## 🚩 Step 2: Data Preprocessing Using [Python](https://github.com/Trung3108/project-US-data-analysis/blob/c9d6f1ca0b9fc7cebf12d5dfa01d15724df8e27d/data-processing.ipynb)
>  **_This step including:_**
* **Inspect raw data**
* **Handle missing values**
* **Remove duplicate records**
* **Convert data formats**
* **Perform feature engineering (if necessary)**

![](https://github.com/Trung3108/project-US-data-analysis/blob/6c5bd9d3273bb4fb17126e0e7e212d014f2fa571/images/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202025-03-09%20172701.png)

1. After checking data in Google colab using Python, **there was no missing value, duplicates, or outliers.** However, **the date-type and Price columns have been wrong type** (original is object), then, I'm correcting by **change it into datetime and float** respectively. 
2. After that, I using **calculated syntax to generate necessary column**, including **Revenue, Season**, and **drop unnecessary one** (CurrencyCode since the dataset is in US, and all value in column is USD)  

![](https://github.com/Trung3108/project-US-data-analysis/blob/8c4a5a9de04922578bc2d7cb166c509bf67f0484/images/Data_Preprocessing.png)
***
