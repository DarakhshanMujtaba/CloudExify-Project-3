# CloudExify Data Science Internship — Project 3
## House Price Prediction (Regression)

### 📊 Overview
This project builds a machine learning model to predict house prices based on property features like area, bedrooms, bathrooms, and amenities. Two regression algorithms — Linear Regression and Random Forest — were trained and compared to identify the best-performing model.

**Dataset:** [Housing Price Prediction](https://www.kaggle.com/datasets/harishkumardatalab/housing-price-prediction) — 545 real housing records with 13 features.

### 📝 Note on Dataset Columns
This dataset's columns differ slightly from the project guide's example (`Area`, `Bedrooms`, `Age`, `Location`). Instead of `Age` and `Location`, this dataset includes more granular features: `bathrooms`, `stories`, `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, `parking`, `prefarea`, and `furnishingstatus`. These were used in place of the guide's example features, as they provide richer information for prediction.

### 🧹 Data Preparation
- Dataset was already clean — 0 missing values, 0 duplicate rows
- **Outlier check:** Boxplots revealed some large-area/high-price houses beyond the typical range. These were **retained rather than dropped**, since area and price scaled consistently together (indicating genuine luxury properties, not data entry errors)
- **Feature encoding:**
  - Binary Yes/No columns (`mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, `prefarea`) mapped to 1/0
  - `furnishingstatus` (3 unordered categories) one-hot encoded to avoid implying a false ranking

### 📈 Methodology
1. **Train/Test Split:** 80% training (436 houses) / 20% testing (109 houses)
2. **Linear Regression:** trained as baseline model
3. **Random Forest Regressor:** trained for comparison (100 estimators)
4. **Evaluation Metrics:** R² Score and RMSE on the test set
5. **Feature Importance:** extracted from the Random Forest model to interpret which features matter most, regardless of which model was ultimately selected

### 🏆 Results

| Model | R² (Test) | RMSE (Test) |
|---|---|---|
| **Linear Regression** ✅ | **0.653** | **Rs 1,324,507** |
| Random Forest | 0.611 | Rs 1,401,497 |

**Best Model: Linear Regression**

Unlike the typical expectation that Random Forest outperforms Linear Regression, Linear Regression performed better here — likely due to the relatively small dataset (545 rows) and a fairly linear relationship between area/price. This is a reminder that model complexity doesn't guarantee better performance, especially on smaller datasets.

### 🔑 Top 5 Most Important Features
| Feature | Importance |
|---|---|
| area | 46.8% |
| bathrooms | 15.2% |
| airconditioning | 6.3% |
| parking | 5.8% |
| stories | 5.7% |

### 💡 Key Observations
- **Area is by far the strongest predictor** of price, contributing nearly half of the model's decision-making
- The model tends to **underestimate prices for high-end/luxury properties**, likely because such properties are underrepresented in the training data
- Train R² (0.686) and Test R² (0.653) are close, indicating the model is not overfitting

### 🔮 Sample Prediction
A new house with 6,000 sq ft area, 3 bedrooms, 2 bathrooms, air conditioning, and prime location was predicted at **Rs 7,539,196**.

### 📊 Visualizations
See `HousePricePrediction_Charts.docx` for:
- Feature Importance bar chart
- Actual vs Predicted Price scatter plot

### 🛠️ Tools Used
Python (Pandas, NumPy, scikit-learn, Matplotlib), Google Colab

### 📁 Files in This Repository
- `Project3_HousePricePrediction.ipynb` — Full analysis and modeling notebook
- `report.txt` — Text summary of findings
- `HousePricePrediction_Charts.docx` — Visualization screenshots
- `Housing.csv` — Dataset used
