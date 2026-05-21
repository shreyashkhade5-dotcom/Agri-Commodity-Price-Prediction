# Agri-Price Intelligence: Modeling of Agri-Commodity Prices Using AI-ML

An AI-powered predictive analytics platform designed to solve market price volatility for farmers and consumers. By utilizing an advanced Deep Learning architecture, the system analyzes over **860,000 historical records** across **300+ agricultural commodities** to forecast future market prices with an exceptional **99% accuracy**.

---

## 📌 Project Overview

Agricultural price fluctuations deeply impact both rural economies and end consumers. Traditional statistical forecasting models (like ARIMA) often struggle with complex, non-linear market trends driven by socio-economic and environmental shifts. 

**Agri-Price Intelligence** (coined *Future Crop*) bridges this gap by leveraging a customized **Convolutional Neural Network (CNN)** for time-series extraction and sequence modeling. Implemented as a full-stack data science solution, it features an interactive web dashboard built with **Flask**, allowing users to visually check real-time price trends, monthly forecasts, and algorithmic "Top Gainer / Top Loser" crop insights.

### 🌟 Key Features
* **Massive Scale:** Models 20+ years of historical data covering over 300 crops, grains, vegetables, and livestock products.
* **Deep Learning Powered:** Replaces traditional linear models with a CNN tailored for complex multi-feature sequence processing.
* **Smart Recommendations:** Includes a dedicated market analytics engine highlighting upcoming top-performing and high-risk crops.
* **Interactive Dashboard:** Accessible UI featuring dynamic charting, parameter filtering (by year/crop), and real-time inference workflows.
* **High Reliability:** Demonstrates a 99% accuracy rate with a low training loss profile (~0.5%).

---

## 🛠️ System Architecture & Workflow

The platform follows a rigorous end-to-end Machine Learning Lifecycle:
1. **Data Preprocessing Pipeline:** Robust scaling, handling of missing data points, and statistical smoothing to clean irregular localized market metrics.
2. **Feature Engineering:** Extraction of multi-dimensional temporal attributes impacting commodity demand and structural macro-trends[cite: 1].
3. **Model Core:** A 1D-Convolutional Neural Network structure specialized in learning local temporal feature relationships across multiple parallel variables.
4. **Web Delivery Framework:** A micro-web service that dynamically serves model predictions via asynchronous chart renderings.

---

## 🧰 Tech Stack

* **Language:** Python 3.7
* **Machine Learning & Deep Learning:** TensorFlow / Keras, Scikit-Learn
* **Data Processing:** Pandas, NumPy
* **Web Framework & UI:** Flask, HTML5, CSS3, JavaScript
* **Visualizations:** Chart.js / Matplotlib
---

## 🚀 Getting Started

Follow these steps to set up and run the project locally.

### 1. Prerequisites
Ensure you have Python installed alongside an environment manager like Anaconda or `venv`.

### 2. Clone the Repository
```bash
git clone [https://github.com/YOUR_USERNAME/agri-price-intelligence.git](https://github.com/YOUR_USERNAME/agri-price-intelligence.git)
cd agri-price-intelligence
