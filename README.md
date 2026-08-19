# RNN Sentiment Analysis

### Sentiment classification using Deep Learning and Natural Language Processing

## Overview

This project is a **Natural Language Processing (NLP) sentiment analysis system** built to classify movie reviews as **positive or negative** using a Recurrent Neural Network (RNN).

The dataset contains **49,582 unique movie reviews** after removing duplicate records. I developed a complete pipeline covering text preprocessing, feature extraction, model development, training, and evaluation.

---

## What I Did

- Loaded and explored the **IMDB movie review dataset**
- Checked for missing values and removed duplicate records
- Cleaned the text by:
  - Converting text to lowercase
  - Removing URLs
  - Removing punctuation and symbols
  - Removing HTML tags
  - Removing stopwords
  - Tokenizing and stemming words
- Encoded sentiment labels using **LabelEncoder**
- Converted text into numerical features using **TF-IDF**
- Used **10,000 TF-IDF features** for model input
- Split the dataset into training and testing sets
- Converted the processed data into **PyTorch tensors**
- Built a custom **Recurrent Neural Network using PyTorch**
- Used a hidden layer size of **128**
- Trained the model for **10 epochs**
- Used **Adam optimizer** and Binary Cross Entropy loss
- Evaluated the model on unseen test data

---

## Results

The RNN model achieved a test accuracy of:

**84.26%**

The training loss decreased significantly throughout the training process, showing that the model was able to learn useful patterns from the review data.

### Key Insight

The project demonstrates how **text preprocessing, TF-IDF feature engineering, and deep learning** can be combined to build an effective sentiment classification system.

The model can distinguish between positive and negative movie reviews based on patterns learned from the training data.

---

## Tech Stack

**Python · Pandas · NumPy · NLTK · Scikit-learn · PyTorch · Matplotlib · Seaborn · Jupyter Notebook**

### Machine Learning Techniques

**Text Preprocessing · Tokenization · Stopword Removal · Stemming · TF-IDF · Label Encoding · Recurrent Neural Networks · Binary Classification · Model Training · Model Evaluation**

---

## Key Skills Demonstrated

**Data Cleaning | Natural Language Processing | Text Preprocessing | Feature Engineering | TF-IDF | Deep Learning | PyTorch | RNN | Binary Classification | Model Evaluation**

---

## Future Improvements

Possible improvements include experimenting with **LSTM and GRU architectures, word embeddings, sequence-based text representations, and additional evaluation metrics such as Precision, Recall, and F1-Score.**

---

## Author

**Harsh Kanase** - B.Tech Information Technology

Interested in **Machine Learning, AI, Data Science and Full-Stack Development**.

Feel free to check out the project and explore the notebook!
