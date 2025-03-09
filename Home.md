# 📌 For those who might read this, I'm Trung, soon graduated student from Vietnam, here is my first personal project about **US Regional Sales** from Kaggle the link is down below.

* Main goal for this project is to showcase my ability and take the first step in to real-life task, down below is the roadmap of how i have done this project from the statement to generate insight. 

---

## 🚩 About this dataset: 
Dataset: [us-regional-sale](https://www.kaggle.com/datasets/talhabu/us-regional-sales-data)
- This dataset provides comprehensive insights into US regional sales data across different sales channels, including In-Store, Online, Distributor, and Wholesale. With a total of 17,992 rows and 15 columns, this dataset encompasses a wide range of information, from order and product details to sales performance metrics. It offers a comprehensive overview of sales transactions and customer interactions, enabling deep analysis of sales patterns, trends, and potential opportunities.
 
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

## 🚩 Step 2: Data Preprocessing
>  **_This step including:_**
* **Inspect raw data**
* **Handle missing values**
* **Remove duplicate records**
* **Convert data formats**
* **Perform feature engineering (if necessary)**

1. After checking data in Google colab using Python, **there was no missing value, duplicates, or outliers.** However, **the date-type and Price columns have been wrong type** (original is object), then, I'm correcting by **change it into datetime and float** respectively. 
2. After that, I using calculated syntax to generate necessary column, including Revenue, Season, and drop unnecessary one (CurrencyCode since the dataset is in US, and all value in column is USD)  

***

## 🚩 Step 3: Tiền xử lý dữ liệu (Data Preprocessing)
- [ ] Kiểm tra dữ liệu thô.
- [ ] Xử lý missing values (giá trị thiếu).
- [ ] Xử lý dữ liệu trùng lặp.
- [ ] Chuyển đổi dữ liệu sang dạng phù hợp.
- [ ] Thực hiện feature engineering nếu cần.

## 🚩 Step 4: Phân tích khám phá dữ liệu (EDA)
- [ ] Thống kê mô tả (descriptive statistics).
- [ ] Trực quan hóa dữ liệu để phát hiện xu hướng, bất thường, và các mối quan hệ.

## 🚩 Step 5: Phân tích sâu & xây dựng mô hình
- [ ] Áp dụng các phương pháp phân tích sâu (machine learning, statistical modeling).
- [ ] Đánh giá hiệu quả mô hình và tinh chỉnh mô hình.

## 🚩 Step 6: Trình bày kết quả và insights
- [ ] Trực quan hóa kết quả cuối cùng.
- [ ] Viết báo cáo tóm tắt insights quan trọng.
- [ ] Tạo slide thuyết trình (optional).

## 🚩 Step 7: Publish & Documentation
- [ ] Đẩy mã nguồn, dữ liệu (hoặc link dữ liệu), báo cáo lên repository.
- [ ] Hoàn thiện file README với mô tả dự án rõ ràng, hướng dẫn sử dụng, và kết quả.
- [ ] Chia sẻ lên portfolio, CV hoặc LinkedIn.

---

## 📖 Ghi chú:
- Bạn có thể cập nhật trạng thái của từng bước bằng cách đánh dấu `- [x]` để hiển thị trạng thái "đã hoàn thành" trên Wiki của GitHub.

