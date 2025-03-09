## 📌 For those who might read this, I'm Trung, soon graduated student from Vietnam, here is my first personal project about **US Regional Sales** from Kaggle the link is down below.

* Main goal for this project is to showcase my ability and take the first step in to real-life task, down below is the roadmap of how i have done this project from the statement to generate insight. 

---

## 🚩 About this dataset: 
Dataset: [us-regional-sale](https://www.kaggle.com/datasets/talhabu/us-regional-sales-data)
- This dataset provides comprehensive insights into **US regional sales data** across different sales channels, including In-Store, Online, Distributor, and Wholesale. **With a total of 17,992 rows and 15 columns**, this dataset encompasses a wide range of information, from order and product details to sales performance metrics. It offers a comprehensive overview of sales transactions and customer interactions, enabling deep analysis of sales patterns, trends, and potential opportunities.
 
 > _**Columns in the dataset:**_

**OrderNumber:** A unique identifier for each order.

**Sales Channel:** The channel through which the sale was made (In-Store, Online, Distributor, Wholesale).

**WarehouseCode:** Code representing the warehouse involved in the order.

**ProcuredDate:** Date when the products were procured.

**OrderDate:** Date when the order was placed.

**ShipDate:** Date when the order was shipped.

**DeliveryDate:** Date when the order was delivered.

**SalesTeamID:** Identifier for the sales team involved.

**CustomerID:** Identifier for the customer.

**StoreID:** Identifier for the store.

**ProductID:** Identifier for the product.

**Order Quantity:** Quantity of products ordered.

**Discount Applied:** Applied discount for the order.

**Unit Cost:** Cost of a single unit of the product.

**Unit Price:** Price at which the product was sold.

***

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

## 🚩 Step 4: Exploration Data Analysis

> **Branch 1: Sales**

* **Gross Sales** increase in 2018 and 2019 but virtually unchanged in 2020 
* **COSG**: Increase similar trend with sale (including discount-cost/ promotion and unit-cost/ production) 
* **Sale-channel** : 3 
* **Total Order**: 7.9M 

![](https://github.com/Trung3108/project-US-data-analysis/blob/f6e031c569563beae6ca117281bcf9ad27a42a01/images/EDA-sale.png)

_**Revenue increase with number of order and total cost**_

> **Brach 2: Customer Segment**
* **Total Customer**: 50

![](https://github.com/Trung3108/project-US-data-analysis/blob/861128a97b9ee2948ad758dd4ca6743587ee9bd0/images/EDA-customer.png)

**1. Top Revenue-Generating Customers**
* Certain customers consistently appear in the Top 10 across all three years, indicating stable revenue contribution.
* Some customers fluctuate in ranking or disappear from the list, suggesting changes in buying behavior or spending levels.

**2. Revenue Growth Trend**
* In 2020, the top customer revenue appears higher compared to previous years, indicating overall business growth.
* If revenue levels increase year over year, this suggests successful business expansion or stronger customer relationships.

**3. Key Influential Customers**
* Some customers (e.g., ID 12, 29, 18) significantly outperform others in revenue contribution.
* Retaining and maintaining relationships with these key customers is crucial for sustained business growth.

**4. Potential Customer Loss**
* Some high-revenue customers from 2018 and 2019 are missing from the 2020 list.
* This might indicate customer churn, a shift in their purchasing behavior, or a preference for competitors.

> **Brach 3: Sale-team**

![](https://github.com/Trung3108/project-US-data-analysis/blob/e213f27f1421a2c9adbd5ad8fb62c62987facae0/images/EDA-sale-team.png)

There was total **28 Sale-team in this dataset**, over 3 year the trend in diagram indicate that: 

1. **Shifting Top Performers** – The highest-performing sales teams changed each year

2. **More Even Revenue Distribution over-time** – Revenue was more evenly spread among teams in 2020. 

***

## 🚩 Step 5: Create Interactive Dashboard in PBI and introducing insight 
There was 3 main question in problem analysis regarding 3 main branches, therefore I create 3 page in PBI to visualize these field. 
-In this step i using both** DAX and SQL (Azure)** to analyze the trend and **create the model for customer segment.** 

Here is the link to my dashboard: 
* Dashboard 


## 🚩 Step 7: Publish & Documentation
- [ ] Đẩy mã nguồn, dữ liệu (hoặc link dữ liệu), báo cáo lên repository.
- [ ] Hoàn thiện file README với mô tả dự án rõ ràng, hướng dẫn sử dụng, và kết quả.
- [ ] Chia sẻ lên portfolio, CV hoặc LinkedIn.

