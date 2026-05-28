# 💎 Diamond Dynamics: Price Prediction and Market Segmentation

## 📌 Project Overview
Diamond Dynamics is an end-to-end data science and machine learning platform designed to solve pricing complexities and optimization challenges in the luxury retail market. By combining advanced predictive regression models (including Artificial Neural Networks) with unsupervised K-Means clustering, the project automates diamond appraisal and extracts actionable market segments. The final workflows are integrated into an interactive, production-ready **Streamlit** dashboard.

---

## 🛠️ Skills Acquired & Demonstrated
* **Advanced Data Cleaning & Imputation:** Identifying and engineering invalid geometric dimensions (`x, y, z = 0`).
* **Exploratory Data Analysis (EDA):** Mapping complex ordinal visual relationships (Cut, Color, Clarity) against pricing trends.
* **Feature Engineering & Transformation:** Building spatial math interactions (Volume, Dimensional ratios) and applying log transforms to resolve skewed targets.
* **Hybrid Model Architecture:** Building and evaluating classical Machine Learning regressors alongside an Artificial Neural Network (ANN).
* **Unsupervised Market Segmentation:** Utilizing K-Means clustering, the Elbow Method, and Silhouette scoring alongside PCA dimensions.
* **Interactive UI Engineering:** Deploying user-facing input systems for concurrent inference via Streamlit.

---

## 🌍 Domain
* E-Commerce Analytics
* Luxury Goods Business Intelligence
* Retail Pricing Optimization

---

## 📝 Problem Statement
The valuation of a diamond depends heavily on the intersection of multiple quality features known globally as the "4Cs" (Carat, Cut, Color, Clarity) alongside delicate structural facet ratios. Manually pricing inventory is prone to error and fails to dynamically capture shifting marketplace premiums. This project automates luxury item appraisal and applies mathematical segmentation to categorize wholesale collections into clear consumer segments, boosting target-marketing precision.

---

## 📊 Dataset Profile
* **Dataset Scale:** 53,940 operational rows × 10 relational features.
* **Target Mapping:** Predicts `Price` (Converted cleanly from USD to INR) and assigns a structural `Market_Segment`.

### 📋 Column Glossary
* **carat:** Physical weight of the diamond.
* **cut:** Quality of the stone's cut. Ordinal metrics: *Fair, Good, Very Good, Premium, Ideal*.
* **color:** Diamond color grading spectrum from best (*D*) to worst (*J*).
* **clarity:** Grade of inclusions/blemishes: *IF (Internally Flawless), VVS1, VVS2, VS1, VS2, SI1, SI2, I1*.
* **depth:** Total depth percentage formulated as: \[\text{Depth} = \frac{z}{\text{mean}(x, y)} \times 100\]
* **table:** Width of the diamond's top facet relative to its widest point.
* **price:** Price in USD (dynamically mapped to INR within the pipeline).
* **x / y / z:** Spatial dimensions representing Length, Width, and Depth in millimeters.

---

## 💼 Real-World Business Use Cases

### 📈 Dynamic Pricing Strategy
* Enables digital e-commerce storefronts to adapt price markers dynamically based on geometry metrics and physical inventory characteristics.

### 📦 Inventory Categorization & Management
* Equips purchasing teams to flag mispriced inbound wholesale items and map new listings into organized warehouse segments automatically.

### 🎯 Personalized Marketing & Recommender Engines
* Clusters target inventory profiles against consumer profiles, enabling hyper-targeted marketing and automated down-funnel catalog recommendations.

---

## 🔧 Core Project Workflow

### 1. Preprocessing, Imputation, & Skew Management
* Scrubbed dataset for logical boundary issues, replacing zero values across dimensional axes (`x`, `y`, `z`) using statistical median data.
* Calculated skew vectors with `.skew()` and systematically compressed extreme variations using mathematical Log/Box-Cox transformations.

### 2. Feature Engineering & Multi-Collinearity Selection
Derived four high-variance features to maximize model signal:
* **Volume:** \[x \times y \times z\]
* **Price per Carat:** \[\frac{\text{price}}{\text{carat}}\]
* **Dimension Ratio:** \[\frac{x + y}{2z}\]
* **Carat Category:** Binned categorization (*Light, Medium, Heavy*).
* *Feature Selection:* Checked for multicollinearity using Variance Inflation Factors (VIF) and Correlation Matrix tracking before applying Ordinal/One-Hot encoding profiles.

### 3. Model Building & Benchmarking

#### 📊 Part A: Regression Engine (Price Prediction)
* Split the dataset using an 80/20 train-test validation schema.
* Evaluated 5 algorithmic pipelines: *Linear Regression, Random Forest, XGBoost, Decision Trees, and K-Nearest Neighbors*.
* Constructed an **Artificial Neural Network (ANN)** using Dense layers, Batch Normalization, and Dropout regulars to intercept non-linear residual steps.
* Scored models using: **MAE, MSE, RMSE, and \(R^2\) scores**.

#### 🎯 Part B: Unsupervised Clustering (Market Segmentation)
* Encoded structural properties and optimized cluster configurations using the Elbow Method and Silhouette evaluations.
* Embedded Dimensionality Reduction via **Principal Component Analysis (PCA)** to distill the dimensions into 2D/3D charts.
* Labeled cluster identities cleanly using operational statistics:
  * 🟢 **Premium Heavy Diamonds:** High carat, high price, exceptional grade.
  * 🟡 **Mid-range Balanced Diamonds:** Medium carat, medium price, balanced profiles.
  * 🔴 **Affordable Small Diamonds:** Low carat, low price, budget-friendly choices.

---

## 📱 Streamlit Application Blueprints

The production dashboard exposes two distinct operational segments driven by your saved `.pkl` asset payloads:
* **🔮 Price Prediction Module:** Exposes numeric fields for carat weights and dimension sliders alongside categorical drop-downs for Cut, Color, and Clarity. Generates instantaneous target price predictions rendered cleanly in INR.
* **🧬 Market Segment Identifier:** Evaluates the identical operational shape profile instantly against the optimal clustering pipeline, identifying the cluster ID and serving a styled, human-readable market segment badge.

---

## 📂 Repository Layout Tree
```text
├── data/                  # Original raw and processed data repositories
├── models/                # Pickled pipeline weights (.pkl for Regressors, Encoders, & Clustering nodes)
├── notebooks/             # Step-by-step notebooks tracking EDA, VIF evaluation, and ANN loss paths
├── src/                   # Python background files (transformations, ANN design parameters)
├── app/                   # Production Streamlit app file configuration
│   └── app.py             # Multipage dashboard UI landing point
├── requirements.txt       # Environment dependency blueprint
└── README.md              # Project documentation file
