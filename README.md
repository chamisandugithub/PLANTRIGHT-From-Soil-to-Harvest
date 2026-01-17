# 🌱 PLANTRIGHT – From Soil to Harvest  
### 📊 Crop Recommendation Using Data Mining Techniques

## 🧠 Overview
**PLANTRIGHT – From Soil to Harvest** is a data-driven agricultural analytics project developed using **R programming** and **data mining techniques**, focusing on **crop recommendation based on soil composition and climatic conditions**.

The project analyzes key agricultural indicators such as **nitrogen, phosphorus, potassium levels, temperature, humidity, soil pH, and rainfall** to accurately predict the most suitable crops for cultivation. This system supports **farmers, agricultural planners, and policymakers** in making **evidence-based and sustainable farming decisions**.

The dataset used was sourced from the **Indian Chamber of Food and Agriculture (ICFA)** in collaboration with **ICAR**, and is publicly available via Figshare.

---

## 🌍 Real-World Significance
- Enables **data-driven crop selection** instead of traditional trial-and-error methods  
- Improves **resource optimization** (water, fertilizer, labor)  
- Supports **climate-resilient and sustainable agriculture**  
- Reduces financial risk and crop failure  
- Demonstrates how **data mining benefits the public agricultural sector**

---

## 🎯 Objectives
- Analyze soil nutrients and environmental conditions affecting crop growth  
- Apply **classification techniques** to recommend suitable crops  
- Implement **K-Nearest Neighbors (KNN)** for predictive modeling  
- Evaluate model performance using accuracy and statistical metrics  
- Support sustainable and efficient agricultural decision-making  

---

## 📂 Dataset Overview
- **Dataset Name:** Crop Recommendation Dataset  
- **Source:** ICFA & ICAR (via Figshare)  
- **Records:** 2,200  
- **Features:** 7 numerical variables  
- **Target Variable:** Crop Type  

### 🔢 Features
- Nitrogen (N)  
- Phosphorus (P)  
- Potassium (K)  
- Temperature (°C)  
- Humidity (%)  
- Soil pH  
- Rainfall (mm)  

Target labels include crops such as **rice, wheat, maize, chickpea, coconut**, and others.

---

## 🛠️ Methodology
1. Dataset import and exploration in **R**
2. Data cleaning and validation (no missing values detected)
3. **Feature standardization** using Z-score normalization
4. Data split into **70% training / 30% testing**
5. Model development using **K-Nearest Neighbors (KNN)**
6. Selection of optimal **K value** using error-rate analysis
7. Model evaluation using confusion matrix and performance metrics

---

## 📈 Model Highlights
- **Algorithm Used:** K-Nearest Neighbors (KNN)  
- **Optimal K Value:** 5  
- **Accuracy:** 96%  
- **Precision:** 97.66%  
- **Recall:** 97.27%  
- **F1-Score:** 97.46%  

### 🔍 Key Insights
- Soil nutrients (N, P, K) strongly influence crop suitability  
- Rainfall, humidity, and temperature significantly affect crop growth  
- Lower K values risk overfitting; higher K values cause underfitting  
- K = 5 provides the best balance between bias and variance  

---

## 📊 Visualizations
- **Error Rate vs. K Plot:** Used to identify the optimal number of neighbors  
- **Confusion Matrix:** Evaluates classification accuracy  
- **Performance Metrics:** Precision, Recall, and F1-score analysis  

---

## ⚠️ Limitations
- KNN is sensitive to feature scaling  
- Model performance depends on selecting an optimal K value  
- Computational cost increases with larger datasets  

---

## 🚀 Impact
- **Farmers:** Higher yields and reduced crop failure risk  
- **Policymakers:** Evidence-based agricultural planning  
- **Environment:** Promotes sustainable and eco-friendly farming  
- **Education:** Demonstrates real-world use of data mining in agriculture  

---


## 🔑 Keywords
Crop Recommendation, Agriculture Analytics, Data Mining, KNN, Classification, R Programming, Precision Agriculture, Sustainable Farming, Public Sector Analytics  

---

