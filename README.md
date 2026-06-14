# 🌧️ Rainfall Prediction using Machine Learning

A Machine Learning-based web application that predicts the likelihood of rainfall using weather-related parameters. The project leverages a Random Forest Classifier with hyperparameter tuning and provides both single-instance and batch predictions through an interactive Streamlit interface.

---

# 🚀 Features

- 🌧️ Rainfall / No Rainfall Prediction
- 🤖 Random Forest Machine Learning Model
- ⚙️ Hyperparameter Tuning using GridSearchCV
- 📊 Feature Importance Analysis
- 🎯 Prediction Confidence Score
- 📂 Batch Prediction through CSV Upload
- ⬇️ Download Prediction Results
- 🎨 Interactive Streamlit Interface
- 💾 Model Persistence using Joblib

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Streamlit
- Joblib
- Imbalanced-Learn

---

# 📁 Project Structure

```text
Rainfall-Prediction-ML/
│
├── app.py
├── rainfall_model.pkl
├── Rainfall.csv
├── test_data.csv
├── README.md
├── requirements.txt
├── .gitignore
└── Rainfall_Prediction_using_Machine_Learning.ipynb
```

---

# 📊 Dataset Features

The model predicts rainfall using the following weather parameters:

- Pressure
- Dew Point
- Humidity
- Cloud Cover
- Sunshine Hours
- Wind Direction
- Wind Speed

### Target Variable

- 0 → No Rainfall
- 1 → Rainfall

---

# 🧠 Machine Learning Workflow

1. Data Collection and Preprocessing
2. Handling Class Imbalance
3. Train-Test Split
4. Random Forest Model Training
5. Hyperparameter Optimization using GridSearchCV
6. Model Evaluation
7. Feature Importance Analysis
8. Model Serialization using Joblib
9. Streamlit Application Development

---

# 📈 Model Performance

## Random Forest Classifier

- Cross Validation Accuracy: 81.9%
- Test Accuracy: 74.5%

## Evaluation Metrics

- Accuracy Score
- Precision
- Recall
- F1 Score
- Confusion Matrix

---

# 📌 Feature Importance

| Feature | Importance |
|----------|-----------|
| Cloud | 25.7% |
| Sunshine | 24.5% |
| Humidity | 15.5% |
| Wind Speed | 11.8% |
| Dew Point | 11.2% |
| Pressure | 7.8% |
| Wind Direction | 3.6% |

---

# 📂 Batch Prediction

Upload a CSV file containing:

```csv
pressure,dewpoint,humidity,cloud,sunshine,winddirection,windspeed
990,25,95,90,1,180,25
1020,10,30,10,10,180,5
1008,18,60,40,6,120,12
```

The application predicts rainfall for all rows and allows users to download the prediction results.

---

# ▶️ Run Locally

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Run the Application

```bash
streamlit run app.py
```

---

# 🎯 Key Learning Outcomes

Through this project, I gained hands-on experience in:

- Data Preprocessing
- Classification Algorithms
- Random Forest Modeling
- Hyperparameter Tuning
- Model Evaluation Techniques
- Feature Importance Analysis
- Model Deployment using Streamlit
- Machine Learning Workflow and Best Practices

---

# 👩‍💻 Author

**Sahithi Achyutha Ishwarya Kalla**

B.Tech Information Technology Student

GitHub: https://github.com/Sahithi-0506