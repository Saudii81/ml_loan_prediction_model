# ml_loan_prediction_model
## 🧠 Loan Eligibility Prediction Using Machine Learning

This project applies machine learning algorithms to predict loan eligibility based on applicant financial and demographic data. The goal is to assist financial institutions in automating the loan approval process using data-driven models that ensure fairness, efficiency, and transparency.

## 📘 Table of Contents

# Project Overview

-- Dataset

-- Technologies Used

Project Workflow

Model Training and Evaluation

Results and Comparison

Visualizations

How to Run the Project

Future Improvements

License

🚀 Project Overview

Traditional loan approval processes rely on manual assessments that can be slow and prone to bias.
This project demonstrates how supervised machine learning models can predict whether a loan applicant is eligible or not eligible, based on historical data patterns.

The models were evaluated using key performance metrics such as Accuracy, Precision, Recall, F1-Score, and ROC-AUC, and visualized for interpretability using confusion matrices and ROC curves.

📊 Dataset

The dataset contains applicant information such as:

Applicant Income

Coapplicant Income

Loan Amount

Loan Term

Credit History

Gender, Education, Marital Status, and Property Area

Target Variable: Loan_Status (1 = Eligible, 0 = Not Eligible)

📁 Note: You can download a similar open dataset from Kaggle – Loan Prediction Dataset
.

⚙️ Technologies Used
Category	Tools & Libraries
Programming Language	Python 3.x
Data Handling	pandas, numpy
Visualization	matplotlib, seaborn
Machine Learning	scikit-learn, XGBoost
Environment	Jupyter Notebook / Google Colab
🔄 Project Workflow

Data Preprocessing

Handling missing values

Encoding categorical features

Scaling numerical features

Model Development

Logistic Regression

Decision Tree

Random Forest

XGBoost

Model Evaluation

Accuracy, Precision, Recall, F1-Score, ROC-AUC

Confusion Matrix and ROC Curve visualization

Model Comparison

Tabular and graphical performance analysis

🧮 Model Training and Evaluation

Each model was trained using the same preprocessed dataset and evaluated using test data.
Performance metrics were computed using sklearn.metrics functions.

Example metrics include:

from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score, roc_auc_score

📈 Results and Comparison
Model	Accuracy	Precision	Recall	F1-Score	ROC-AUC
Logistic Regression	0.880	0.860	0.840	0.850	0.900
Decision Tree	0.830	0.800	0.790	0.790	0.820
Random Forest	0.910	0.900	0.880	0.890	0.930
XGBoost	0.920	0.910	0.890	0.900	0.940

✅ XGBoost achieved the highest overall performance, followed closely by Random Forest.

🎨 Visualizations
🔹 Confusion Matrix Comparison

Displays model classification performance across true and predicted labels.

sns.heatmap(cm, annot=True, cmap='Blues')

🔹 ROC Curve Comparison

Shows the trade-off between True Positive Rate and False Positive Rate for each model.

🔹 Performance Comparison Bar Chart

Illustrates key metric scores across all models.

💻 How to Run the Project

Clone this repository:

git clone https://github.com/Saudii81/ml_loan_prediction_model/.git
cd ml_loan_prediction_model


Install dependencies:

pip install -r requirements.txt


Run the notebook:

jupyter notebook loan_eligibility_model.ipynb

🔮 Future Improvements

Include hyperparameter tuning with GridSearchCV or RandomizedSearchCV.

Deploy the model as a web app (Flask / Streamlit) for user interaction.

Integrate SHAP or LIME for explainable AI insights.

Test on larger, more diverse datasets to improve generalization.

🧾 License

This project is licensed under the MIT License.
You are free to use, modify, and distribute it with proper attribution.

👩‍💻 Author

Saudatu Ibrahim
Department of Computer Science / Data Science Researcher
📧 [Add your email here]
