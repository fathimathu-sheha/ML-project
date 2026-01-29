# ML-project
# Cybersecurity Intrusion Detection using Machine Learning

## 📌 Project Description
Cybersecurity attacks are increasing rapidly, and detecting malicious network activity is a critical task.
This project focuses on building a**machine learning–based intrusion detection system** that can
automatically identify whether a network session is **normal** or an **attack**.

The objective is to analyze network traffic features and classify them using multiple machine learning models,
then compare their performance to select the most reliable model.

---

## 📂 Dataset Description
The dataset contains simulated network traffic records with the following types of features:

- Session-related information (duration, packet size, frequency)
- Network protocol details
- Encryption usage
- Browser type
- Target variable indicating whether an attack was detected (`attack_detected`)

### Data Preprocessing Steps
- Removed unnecessary identifier columns (session ID)
- Handled missing values (filled categorical nulls)
- Encoded categorical features using One-Hot Encoding
- Scaled numerical features where required
- Checked class distribution and imbalance

---

## 🧠 Machine Learning Models Implemented
The following classification models were trained and tested:

1. Logistic Regression  
2. Decision Tree Classifier  
3. K-Nearest Neighbors (KNN)  
4. Support Vector Machine (SVM)  
5. Random Forest Classifier  

Each model was trained using the same training dataset and evaluated on unseen test data.

---

## 📊 Model Evaluation Metrics
To ensure fair and complete evaluation, the following metrics were used:

- **Accuracy** – Overall correctness of the model
- **Precision** – How many predicted attacks were actual attacks
- **Recall** – How many real attacks were correctly detected
- **F1-score** – Balance between precision and recall
- **Confusion Matrix** – Visual representation of predictions
- **Training Accuracy vs Testing Accuracy** – To check overfitting

---

## 🏆 Results and Model Comparison
After comparing all models:

- **Random Forest** achieved the best overall performance
- High accuracy and F1-score
- Good balance between detecting attacks and avoiding false alarms
- Minimal difference between training and testing accuracy, indicating good generalization

This makes Random Forest the most suitable model for intrusion detection in this project.

---

## 🔍 Testing on Unseen Data
The trained model was also tested using manually created unseen input data
to verify real world prediction behavior. The model successfully classified
normal and attack scenarios.

---

## 🛠 Tools & Technologies Used
- Python
- Google Colab
- Pandas & NumPy
- Scikit learn
- Matplotlib & Seaborn
- GitHub (version control & project hosting)

---

## ▶ How to Run the Project
1. Open the notebook `cybersecurity_intrusion_ml.ipynb`
2. Run all cells sequentially
3. View preprocessing, model training, evaluation, and predictions

---

## 📌 Conclusion
This project demonstrates a complete end-to-end machine learning workflow
for cybersecurity intrusion detection, including data preprocessing,
model training, evaluation, and comparison. It provides a practical
example of applying machine learning techniques to solve real world
cybersecurity problems.
