Decision Tree Classifier – Bank Marketing Dataset

 Dataset:
Bank Marketing Dataset (Kaggle)

 Objective:
The goal of this project is to develop a Decision Tree Classification model that predicts whether a customer will subscribe to a term deposit (yes or no) based on their demographic characteristics and past marketing interactions.

 Project Overview:
This project focuses on applying machine learning techniques to a real-world banking dataset. The workflow includes data loading, exploratory analysis, preprocessing of numerical and categorical features, and building a Decision Tree Classifier using a structured machine learning pipeline. Model performance is assessed using standard evaluation metrics, and the trained decision tree is visualized to interpret the decision rules influencing customer subscription behavior.

 Methodology:
The following steps were carried out in this project:
Loaded the Bank Marketing dataset using the appropriate delimiter.
Conducted initial data exploration to understand the dataset structure and verified the absence of missing values.
Separated the input features and the target variable (deposit).
Applied feature preprocessing techniques, including scaling of numerical variables and one-hot encoding of categorical variables.
Split the dataset into training and testing subsets.
Built and trained a Decision Tree Classifier using a machine learning pipeline.
Evaluated the model using accuracy score, confusion matrix, and classification report.
Visualized the trained decision tree to analyze important decision paths and feature influence.

 Technologies Used:
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Google Colab

Results and Insights:

The Decision Tree Classifier effectively predicts whether a customer is likely to subscribe to a term deposit. The results indicate that features such as call duration, number of campaign contacts, and previous marketing outcomes play a crucial role in influencing customer subscription decisions. The visualization of the decision tree provides clear insights into how these factors contribute to the model’s predictions.
