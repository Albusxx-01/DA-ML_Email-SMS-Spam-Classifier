# Email/SMS Spam Classification Project (EDA + Model Training)

## Introduction
This project focuses on building a text classification model using Natural Language Processing (NLP) techniques. The workflow includes data cleaning, exploratory data analysis (EDA), text preprocessing, model building, and evaluation to identify the best-performing classification algorithm for the dataset.

The goal of the project is to convert raw text data into meaningful numerical representations and train machine learning models to accurately classify the text.

---

## Dataset
The dataset contains textual data used for training and evaluating classification models. It was cleaned and preprocessed before being used for model training.

---

## Project Workflow

1. Data Cleaning  
- Removed unnecessary columns  
- Handled missing values  
- Removed duplicate entries  

2. Exploratory Data Analysis (EDA)  
- Analyzed text length distribution  
- Visualized frequent words  
- Studied class distribution in the dataset  

3. Text Preprocessing  

The following NLP preprocessing steps were applied to prepare the text data:

a. Lower case conversion  
All text data was converted to lowercase to maintain consistency.

b. Tokenization  
Text was split into individual words (tokens).

c. Removal of special characters  
Unnecessary symbols and special characters were removed.

d. Removing stop words and punctuations  
Common words such as "the", "is", "and" were removed as they do not contribute significantly to classification.

e. Stemming  
Words were reduced to their root form to normalize the text.

---

## Text Vectorization

Text data was converted into numerical format using:

- CountVectorizer
- TfidfVectorizer

These techniques transform textual information into feature vectors that machine learning models can understand.

---

## Model Building

Multiple machine learning classification algorithms were trained and compared to find the best-performing model:

- Logistic Regression
- Support Vector Machine (SVC)
- Multinomial Naive Bayes
- Decision Tree Classifier
- K-Nearest Neighbors
- Random Forest Classifier
- AdaBoost Classifier
- Bagging Classifier
- Extra Trees Classifier
- Gradient Boosting Classifier
- XGBoost Classifier

Ensemble methods were also tested:

- Voting Classifier
- Stacking Classifier

---

## Model Evaluation

Each model was evaluated based on performance metrics such as:

- Accuracy
- Precision
- Confusion Matrix

The objective was to select the model with the highest precision and overall performance.

---

## Model Improvement

Several improvements were explored to enhance performance:

- Comparing CountVectorizer and TF-IDF
- Testing multiple classification algorithms
- Using ensemble methods such as voting and stacking

---

## Final Model

The best results were achieved using:

Vectorization Method  
TF-IDF Vectorizer

Classification Model  
Multinomial Naive Bayes

This combination provided the highest precision and reliable performance for the dataset.

---

## Technologies Used

Python  
Pandas  
NumPy  
Scikit-learn  
NLTK  
Matplotlib  
Seaborn  

---

## Project Structure

Text-Classification-Project/

dataset.csv  
text_classification.ipynb  
model.pkl  
vectorizer.pkl  
README.md  

---

## Conclusion

This project demonstrates the complete workflow of a text classification problem, including preprocessing, feature extraction, model comparison, and performance optimization. It highlights the importance of proper text preprocessing and feature engineering in achieving accurate machine learning models.