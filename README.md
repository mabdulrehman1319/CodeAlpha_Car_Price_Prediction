# Car Price Prediction with Machine Learning
## CodeAlpha Data Science Internship - Task 3

## 📌 Overview
A Machine Learning regression project that predicts used car selling prices based on features like present price, kilometers driven, fuel type, transmission and car age. Achieved 95.93% accuracy using Random Forest Regressor.

## 🛠️ Tools & Libraries
- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 📓 Notebook Structure
1. **Data Overview** - Loading dataset, understanding shape, columns and basic statistics
2. **Data Cleaning** - Checking missing values, adding Car Age feature
3. **Data Visualization** - Price distribution, fuel type vs price, transmission vs price, correlation heatmap, scatter plots
4. **Feature Engineering** - Label encoding categorical columns, feature selection
5. **Model Building** - Train/test split, Random Forest Regressor training
6. **Model Evaluation** - MAE, RMSE, R² score, Actual vs Predicted chart, Feature Importance
7. **Key Insights & Conclusions** - Summary of findings

## 🔍 Key Insights
- Random Forest Regressor achieved **95.93% accuracy (R² = 0.9593)**
- Mean Absolute Error of **0.64 Lakhs** - predictions are on average only 0.64 Lakhs off
- **Present Price** is the most important feature for predicting selling price
- **Car Age** significantly impacts selling price - older cars sell for less
- **Diesel cars** generally have higher selling prices than Petrol cars
- **Automatic transmission** cars tend to sell at higher prices

## 📁 Dataset
- `car data.csv` - 301 records of used cars with features like price, mileage, fuel type and transmission

## ▶️ How to Run
1. Clone the repository:
```bash
git clone https://github.com/mabdulrehman1319/CodeAlpha_Car_Price_Prediction.git
```
2. Install required libraries:
```bash
pip install -r requirements.txt
```
3. Open `Car_Price_Prediction.ipynb` in Jupyter Notebook or VS Code
4. Run all cells

## 👤 Author
**Muhammad Abdul Rehman**   
CodeAlpha Data Science Internship
