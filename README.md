# Email Spam Classification Using Naive Bayes

## 1. Project Overview

This project focuses on classifying emails into two categories: Spam and Ham (normal emails) using Natural Language Processing (NLP) and Naive Bayes machine learning algorithms.

The goal is to compare different Naive Bayes models and identify which approach performs best for email spam detection.

## 2. Dataset

- **Dataset:** Emails for Spam or Ham Classification – SpamAssassin
- **Source:** Kaggle
- **Total Emails:** 5,640
- **Ham Emails:** 4,072
- **Spam Emails:** 1,568
- **Features:** Label and Email Text
- **Target Variable:** Label (0 = Ham, 1 = Spam)

## 3. Data Preprocessing

The following preprocessing steps were performed:

- Converted text into lowercase.
- Removed punctuation and unnecessary characters.
- Removed English stopwords while preserving important negation words.
- Applied CountVectorizer and TF-IDF for text representation.
- Split the dataset into 80% training and 20% testing data using stratified sampling.

## 4. Exploratory Data Analysis (EDA)

The project includes:
- Spam and Ham distribution analysis.
- Email character length distribution.
- Email word count distribution.
- Most frequent words in Ham emails.
- Most frequent words in Spam emails.

## 5. Machine Learning Models

Four Naive Bayes models were implemented:

1. Multinomial Naive Bayes with CountVectorizer.
2. Multinomial Naive Bayes with TF-IDF.
3. Bernoulli Naive Bayes with Binary CountVectorizer.
4. Gaussian Naive Bayes with numerical features.

## 6. Model Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| MultinomialNB + CountVectorizer | 97.43% | 97.98% | 92.68% | 95.25% |
| MultinomialNB + TF-IDF | 91.31% | 100.00% | 68.79% | 81.51% |
| BernoulliNB + Binary CountVectorizer | 92.29% | 95.22% | 76.11% | 84.60% |
| GaussianNB + Numerical Features | 72.16% | 50.00% | 5.73% | 10.29% |

### ROC-AUC and PR-AUC

| Model | ROC-AUC | PR-AUC |
|---|---:|---:|
| MultinomialNB + CountVectorizer | 0.9868 | 0.9822 |
| MultinomialNB + TF-IDF | 0.9956 | 0.9901 |
| BernoulliNB + Binary CountVectorizer | 0.9897 | 0.9570 |
| GaussianNB + Numerical Features | 0.5629 | 0.3348 |

## 7. Best Model

Multinomial Naive Bayes with CountVectorizer achieved the best overall results at the default prediction threshold, with 97.43% accuracy and 95.25% F1-score.

TF-IDF achieved the highest ROC-AUC and PR-AUC scores.

## 8. Prediction Demo

The trained model was tested using two sample email messages:

- A normal meeting-related email was classified as HAM.
- A promotional prize-related email was classified as SPAM.

The model successfully demonstrated spam and ham prediction using email text.

## 9. Limitations

- The dataset contains older emails from 2002–2005.
- The dataset contains processed email bodies and does not include subject information.
- The model may not perform equally well on modern spam emails.
- Predictions are not guaranteed to be correct for every email.

## 10. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Kaggle Notebook

## 11. Project Files

- `email_spam_classification.ipynb` – Complete project notebook.
- `README.md` – Project documentation.
- `requirements.txt` – Required Python libraries.
- `One_Page_Summary.pdf` – Project summary.

## 12. Author

Email Spam Classification Project

