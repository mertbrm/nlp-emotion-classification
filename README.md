# NLP Emotion Classification

A Natural Language Processing (NLP) and Machine Learning project that classifies text into 20 different emotion categories using TF-IDF and Logistic Regression.

## Project Overview

The goal of this project is to build a machine learning model that can identify emotions expressed in text.

The model uses a dataset containing 79,595 sentences across 20 emotion categories.


## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TF-IDF
- Logistic Regression

## Project Workflow

1. Dataset loading and exploration
2. Data quality checks
3. Train-test splitting (80/20)
4. Text feature extraction using TF-IDF
5. Model training using Logistic Regression
6. Model evaluation
7. Testing with new sentences

## Model Performance

| Metric | Score |
|---|---:|
| Accuracy | 88% |
| Macro Average F1-score | 87% |
| Weighted Average F1-score | 88% |

## Emotion Categories

The model classifies text into 20 categories, including happiness, sadness, anger, anxiety, gratitude, fear, love, and surprise.

## Visualizations

### 1. Emotion Distribution
![Emotion Distribution](images/emotion_distribution.png)

### 2. Text Length Distribution
![Text Length Distribution](images/text_length_distribution.png)

### 3. Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

## Limitations

- Similar emotions can be difficult to distinguish.
- The model may struggle with sarcasm and context.
- Predictions depend on the quality and labels of the training dataset.

## How to Run

1. Clone this repository.
2. Install the required dependencies.
3. Open the Jupyter Notebook.
4. Run the notebook cells in order.

## Author

Mert Bayrami
