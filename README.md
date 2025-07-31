## 1. Project Title
**Car Price Prediction Using a Linear Regression Model**

## 2. Project Overview
This project focuses on building a machine learning model to predict the price of used cars based on key features. Through a comprehensive exploratory data analysis (EDA), the most influential factors affecting car prices were identified. A linear regression model was then trained and evaluated, demonstrating a strong ability to predict prices with high accuracy.

## 3. Problem Statement
The goal is to develop a predictive model that can accurately estimate the price of a used car. The analysis is based on a dataset containing various attributes, including the car's year, engine size, mileage, and categorical information such as make, model, fuel type, and transmission.

## 4. Project Objective
- Perform a detailed exploratory data analysis (EDA) to understand the dataset's structure, identify key relationships between features, and discover the most significant predictors of a car's price.
- Train a linear regression model using the identified key features.
- Evaluate the model's performance using standard metrics (MAE, MSE, R²) and visualizations.
- Draw conclusions and provide recommendations for potential model improvements based on the analysis.

---

## 5. Column Dictionary
| Column         | Description                                                      |
|----------------|------------------------------------------------------------------|
| **Price**      | The target variable, representing the price of the car in USD.   |
| **Year**       | The year the car was manufactured.                               |
| **Engine Size**| The size of the car's engine in liters.                          |
| **Mileage**    | The total distance the car has traveled in miles.                |
| **Make**       | The manufacturer of the car (e.g., Ford, Audi, BMW, Honda).      |
| **Model**      | The specific model of the car (e.g., Model A, B, C, D).          |
| **Fuel Type**  | The type of fuel the car uses (e.g., Petrol, Electric, Diesel).  |
| **Transmission**| The type of transmission (e.g., Automatic, Manual).             |

---

## 6. Insights from Exploratory Data Analysis (EDA)

### **Descriptive Statistics**
- The dataset is well-structured with no missing values.  
- The distribution of the `Price` variable is fairly symmetrical, with the mean ($20,381.16) and median ($20,296.67) being very close.  
- Numeric features (`Year`, `Engine Size`, `Mileage`) show good variance, beneficial for model training.

### **Correlation Analysis (Heatmap)**
- `Price` has a **strong positive correlation** with `Year` (0.85), indicating newer cars are significantly more expensive.
- `Price` has a **strong negative correlation** with `Mileage` (-0.65), showing that higher mileage lowers the price.
- `Engine Size` has a **moderate positive correlation** with `Price` (0.45).

### **Categorical Feature Distribution**
- The dataset is balanced across all categorical features (`Make`, `Transmission`, `Fuel Type`, `Model`), preventing model bias.

### **Grouped Visualizations**
- Scatter and box plots confirmed that relationships between `Price` and numeric features are consistent across all categories.

### **Price Distribution**
- The histogram of `Price` shows a unimodal distribution with a slight positive skew and no major outliers.

---

## 7. Model Training and Evaluation

- **Model:** Linear Regression  
- **Features Used:** `Year`, `Engine Size`, `Mileage`  
- **Evaluation Metrics:**
  - **Mean Absolute Error (MAE):** $1,703.98
  - **Mean Squared Error (MSE):** $4,520,798.58
  - **R-squared (R²):** 0.83

### **Visualizations**
- Scatter plot of predicted vs. actual prices showed predictions closely aligned with the diagonal (perfect prediction line).
- Line plot confirmed the model captured the overall trend in prices.

---

## 8. Overall Insight, Recommendations, and Conclusion

### **Overall Insight**
The linear regression model, using only `Year`, `Mileage`, and `Engine Size`, achieved an **R² of 0.83**, meaning it explains 83% of the variance in car prices—a strong performance for a simple model.

### **Recommendations**
- Incorporate categorical features (`Make`, `Model`, `Fuel Type`, `Transmission`) using **one-hot encoding** to improve model accuracy.
- Consider testing more advanced algorithms (e.g., Random Forest, Gradient Boosting) for potentially better performance.

### **Conclusion**
This project successfully developed a robust predictive model for used car prices. The analysis confirmed the importance of numeric features and provided a strong foundation for further improvements. With the inclusion of categorical features and more advanced models, even higher predictive accuracy can be achieved.
