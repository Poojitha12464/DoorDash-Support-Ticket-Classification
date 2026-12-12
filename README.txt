# DoorDash Support Ticket Classification Using Machine Learning

## Project Overview
This project uses Natural Language Processing (NLP) and Machine Learning to automatically classify customer support tickets into six categories. The goal is to help route customer complaints to the appropriate support team.

## Problem Statement
Customer support teams receive thousands of messages about delivery delays, missing items, payment problems, account access, and other issues. Manually sorting these messages takes time.

This project builds a text classification model that predicts the correct category from a customer's message.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TF-IDF Vectorization
- Logistic Regression
- Google Colab

## Dataset
- Training records: 3,000
- Unlabelled test records: 1,000
- Number of categories: 6

### Categories
1. Late Delivery
2. Missing Item
3. Payment Issue
4. Dasher Feedback
5. Account Access
6. Wrong Order

## Project Workflow
1. Loaded the training and test datasets.
2. Performed Exploratory Data Analysis (EDA).
3. Analysed category distribution and message lengths.
4. Created a keyword-based baseline classifier.
5. Built a TF-IDF + Logistic Regression model.
6. Evaluated both models on a validation dataset.
7. Retrained the final model using all labelled training data.
8. Generated predictions for 1,000 unseen test tickets.
9. Exported predictions into a CSV file.

## Model Performance

| Model | Validation Accuracy |
|---|---:|
| Keyword Baseline | 57.50% |
| TF-IDF + Logistic Regression | 93.83% |

The machine learning model improved validation accuracy by 36.33 percentage points compared with the keyword baseline.

**Validation Macro F1-score:** 0.935

Note: These metrics are from a validation split. Test-set accuracy is not available because the test dataset does not contain category labels.

## Project Files
- `DoorDash_Support_Ticket_Classification.ipynb` – Complete project notebook.
- `submission.csv` – Predicted categories for 1,000 unseen tickets.
- `README.md` – Project documentation.

## Key Learning Outcomes
- Data cleaning and exploration using Pandas.
- Text preprocessing and TF-IDF feature extraction.
- Building a text classification model.
- Comparing rule-based and machine learning approaches.
- Evaluating classification models using accuracy, precision, recall, and F1-score.
- Generating predictions for unseen data.

## Conclusion
Built an end-to-end customer support ticket classification prototype using NLP and Logistic Regression. The model achieved 93.83% validation accuracy and generated predictions for 1,000 unseen support tickets.
