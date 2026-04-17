Cellphone Price Prediction using Machine Learning
🧠 Project Overview

This project predicts the price range of mobile phones based on their specifications such as RAM, battery power, camera features, and more.

Instead of predicting exact price, the model classifies mobiles into categories:

0 → Low cost
1 → Medium cost
2 → High cost
3 → Very high cost
🎯 Objective
Analyze mobile phone specifications
Build machine learning models for classification
Compare multiple models
Deploy model using a web application
📊 Dataset

The dataset contains:

20 input features (RAM, battery power, pixel resolution, etc.)
1 target variable → price_range
🧹 Data Preprocessing
Checked for missing values and duplicates
Feature and target separation (X, y)
Train-test split (80/20)
Applied feature scaling using StandardScaler
🤖 Models Used
Logistic Regression
K-Nearest Neighbors (KNN)
Random Forest Classifier
LightGBM
⚙️ Hyperparameter Tuning

Hyperparameter tuning was performed using GridSearchCV and RandomizedSearchCV to improve model performance.

📈 Model Evaluation

Models were evaluated using:

Accuracy
Precision
Recall
F1-score

👉 Best Model: LightGBM / Random Forest (based on performance)

📊 Feature Importance
RAM is the most important feature
Battery power and pixel resolution also significantly influence price
🌐 Deployment

The model is deployed using Dash, allowing users to:

Input mobile specifications
Get predicted price range
🚀 How to Run the Project
🔹 1. Clone Repository
git clone https://github.com/your-username/cellphone-price-prediction.git
cd cellphone-price-prediction
🔹 2. Install Requirements
pip install -r requirements.txt
🔹 3. Run Notebook (Optional)
jupyter notebook
🔹 4. Run Dash App
python app.py

👉 Open in browser:

http://127.0.0.1:8050/
⚠️ Challenges Faced
Handling multiple features
Input formatting for prediction
Hyperparameter tuning time
Model saving/loading issues
Deployment errors in Dash
🚀 Future Improvements
Implement advanced models like LightGBM
Predict exact price using regression
Improve UI design
Add more real-world features
🛠️ Technologies Used
Python
Pandas, NumPy
Scikit-learn
LightGBM
Matplotlib, Seaborn
Dash
📌 Conclusion

This project successfully predicts mobile price ranges using machine learning models. LightGBM/Random Forest provided the best performance, and the model was deployed using a web application for real-time predictions.

👩‍💻 Author

Induja Pushpanathan

⭐ If you like this project, give it a star!
