# Road Accident Prediction Model 🚦

![Python](https://shields.io)
![Machine Learning](https://shields.io)
![Scikit-Learn](https://shields.io)

## 📌 Project Overview
This project leverages machine learning to predict whether a road accident is likely to occur in a specific location or under certain conditions. By analyzing historical accident data alongside traffic, weather, and road network features, this model acts as a predictive tool to improve public safety, assist urban planners, and aid traffic management.

**Goal:** Binary Classification (Accident Likely / No Accident) based on input parameters.

## ⚙️ Features
* **Exploratory Data Analysis (EDA):** Insights into accident frequency based on time of day, weather, and location type.
* **Feature Engineering:** Handling class imbalance (SMOTE) and selecting relevant features (road curvature, speed limit, lighting conditions).
* **Model Comparison:** Evaluated Logistic Regression, Decision Trees, and Random Forest for best performance.
* **High-Risk Visualization:** Identification of accident hotspots using geolocation data.

## 📂 Repository Structure
```text
├── data/               # Raw and processed datasets
├── notebooks/          # Jupyter notebooks for EDA and modeling
├── models/             # Saved trained models (.pkl or .h5)
├── src/                # Source code for training and prediction
├── requirements.txt    # Project dependencies
└── README.md           # Project documentation
```

## 🚀 Usage
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Install requirements:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the prediction notebook:**
   Open `notebooks/Model_Training.ipynb` to train the model.

## 🛠️ Technologies Used
* Python
* Pandas/NumPy (Data manipulation)
* Scikit-learn (Machine Learning Algorithms)
* Seaborn/Matplotlib (Visualization)
* XGBoost/Random Forest (Prediction)

## 📈 Results
The Random Forest model achieved the highest accuracy of **88%** (example) in predicting accident risks, helping identify high-risk areas.

## 🤝 Contributing
Feel free to open an issue or submit a pull request if you have improvements.
