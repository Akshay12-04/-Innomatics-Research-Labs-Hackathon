# 🍽️ Food Delivery Data Analysis (ETL Project)

## 📌 Project Overview
This project demonstrates a real-world **ETL (Extract, Transform, Load)** and **Data Analytics** workflow using Python.  
Multiple datasets in different formats (CSV, JSON, SQL) are combined into a single analytical dataset to generate meaningful business insights for a food delivery platform.

The final dataset is used to analyze user behavior, revenue trends, cuisine performance, and membership impact.

---

## 📂 Datasets Used
- **orders.csv** – Transactional order data  
- **users.json** – User master data (city, membership)  
- **restaurants.sql** – Restaurant master data (cuisine, rating)

---

## ⚙️ Tools & Technologies
- Python  
- Pandas  
- SQLite (for executing SQL file)  
- Google Colab / Jupyter Notebook  

---

## 🔄 ETL Process
1. Loaded CSV, JSON, and SQL datasets  
2. Executed SQL script using SQLite  
3. Performed LEFT JOINs using:
   - `user_id`
   - `restaurant_id`
4. Created a single **final merged dataset**  
5. Exported the dataset as a CSV file for further analysis

---

## 📊 Analysis Performed
- Revenue analysis by city and membership
- Gold vs Regular user behavior
- Cuisine-wise performance
- Rating-based revenue contribution
- Seasonal and quarterly revenue trends
- High-value users and restaurants

---

## 📁 Output
- **final_food_delivery_dataset.csv** – Single source of truth for all analysis

---

## 🏆 Key Highlights
- Real-world multi-format data handling
- Industry-standard LEFT JOIN logic
- Fully reproducible analytics workflow
- Suitable for hackathons, internships, and interviews

---

## 🚀 How to Run
1. Open the notebook in Google Colab or Jupyter
2. Upload the required files
3. Run the cells sequentially
4. Download the final merged dataset

---

## 👤 Author
**Akshaykumar Anilkumar Patil**  
Computer Engineering | Data Analytics & Python Enthusiast
