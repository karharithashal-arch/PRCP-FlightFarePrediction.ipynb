Flight Fare Prediction – Project Explanation
1. Project Approach
- Collected and loaded the dataset using Pandas.
- Performed EDA using YData Profiling, Matplotlib and Seaborn.
- Cleaned missing values and duplicate records.
- Extracted day, month, departure time, arrival time and flight duration features.
- Applied One-Hot Encoding and Label Encoding to categorical variables.
- Used MinMaxScaler for numerical feature scaling.
- Split the dataset into 80% training and 20% testing data.
- Trained multiple regression models and compared their performance.

- 2. Dataset
- Dataset: Flight Fare Prediction dataset (Excel).
- Initial records: 10,683 rows.
- Initial features: 11 columns.
- After cleaning: 10,462 rows.
- Target variable: Price.

- 3. Models Used
Seven regression algorithms were implemented:
1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. XGBoost Regressor
6. K-Nearest Neighbors (KNN)
7. Artificial Neural Network (ANN)
8. Hyperparameter tuning was performed using GridSearchCV and RandomizedSearchCV.
Best model: XGBoost
XGBoost achieved an R² score of 92.30%.

4. Conclusion
5. 
The project successfully predicts flight ticket prices using machine learning regression algorithms. After comparing seven models, XGBoost achieved the highest R² score of 92.30%. The analysis identified airline, number of stops, journey duration, source and destination as important factors influencing ticket prices.
