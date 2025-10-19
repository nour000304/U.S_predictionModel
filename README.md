# 🏎️ F1 US Grand Prix Prediction Model

A machine learning project that predicts the **top 3 finishers (P1–P3)** of the **US Grand Prix** using Formula 1 telemetry and performance data gathered from the **FastF1 API**.  
The model leverages historical race data from **2022 to 2024**, focusing on **sector times**, **qualifying results**, **clean air pace**, and **team performance** to deliver highly accurate race outcome predictions.

---

## 📑 Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Data Preprocessing](#data-preprocessing)
- [Model Training](#model-training)
- [Results](#results)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## 🧠 Overview
This project aims to explore performance patterns in Formula 1 and predict the **top race finishers** in the **United States Grand Prix**.  
Using **three seasons (2022–2024)** of telemetry and timing data from the **FastF1 API**.

---

## 🏁 Dataset
- **Source:** [FastF1 API](https://theoehrly.github.io/Fast-F1/)  
- **Seasons Used:** 2022, 2023, 2024  
- **Race Focus:** US Grand Prix  
- **Key Features:**
  - Sector times (S1, S2, S3)
  - Qualifying results
  - Clean air race pace
  - Team performance metrics  
- **Target Variable:** Final race position (focused on top 3 predictions)

---

## ⚙️ Data Preprocessing
- Collected and merged three years of race data from FastF1 API.  
- Cleaned and aligned features for consistency across seasons.  
- Encoded categorical features such as **Driver** and **Team**.  
- Normalized numerical data using **StandardScaler**.  
- Created additional metrics like **average clean air pace** and **qualifying rank difference**.  
- Split data into **training (80%)** and **testing (20%)** sets.

---

## 🤖 Model Training
- **Algorithm:** Random Forest Regressor  
- **Framework:** scikit-learn  
- **Metrics:**
  - **Mean Absolute Error (MAE):** `0.369`
  - **R² Score:** `0.946`  
- **Reasoning:** Random Forest was chosen for its ability to handle non-linear relationships and feature interactions effectively.  
- The model successfully ranked drivers based on performance potential, focusing on predicting **P1, P2, and P3** positions.

---

## 📊 Results
- The model achieved an **R² score of 0.95**, indicating high accuracy in predicting final positions.    
- **Qualifying position** and **clean air pace** significantly improved model reliability.  

| Metric | Value |
|---------|--------|
| MAE | 0.369 |
| R² | 0.946 |

---

## 🛠️ Installation
```bash
# Clone the repository
git clone https://github.com/yourusername/f1-usgp-prediction.git
cd f1-usgp-prediction

# Install dependencies
pip install -r requirements.txt
