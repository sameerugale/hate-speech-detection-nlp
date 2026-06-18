# Hate Speech Detection Using NLP

## Overview

The Hate Speech Detection System is a Natural Language Processing (NLP) solution designed to automatically identify and classify hate speech, offensive language, and non-hateful content across social media platforms.

The project leverages machine learning, deep learning, and transformer-based language models to support safer online communities and improve automated content moderation.

---

## Problem Statement

Social media platforms generate massive volumes of user-generated content every day.

Manual moderation is:

- Time-consuming
- Expensive
- Difficult to scale
- Inconsistent across platforms

The objective of this project was to build an automated NLP pipeline capable of detecting harmful content while minimizing false positives and improving moderation efficiency.

---

## Team Members

- Sameer Ugale
- Siddhi Kale

---

## Dataset

### Twitter Hate Speech Dataset

Publicly available social media datasets containing labeled tweets categorized as:

- Hate Speech
- Offensive Language
- Neither

### Dataset Characteristics

- Thousands of labeled social media posts
- Multi-class text classification problem
- Real-world user-generated content

---

## Technologies Used

### Programming

- Python

### Data Processing

- Pandas
- NumPy
- NLTK

### Machine Learning

- Scikit-Learn
- Logistic Regression
- Support Vector Machine (SVM)

### Deep Learning

- TensorFlow
- Keras
- LSTM

### Transformer Models

- Hugging Face Transformers
- BERT

### Visualization

- Matplotlib
- Seaborn

---

## Project Workflow

1. Data Collection
2. Text Cleaning
3. Tokenization
4. Stopword Removal
5. Feature Engineering
6. TF-IDF Vectorization
7. Model Training
8. Model Evaluation
9. Performance Comparison
10. Results Visualization

---

## Data Preprocessing

Performed:

- Text Cleaning
- URL Removal
- Special Character Removal
- Tokenization
- Stopword Removal
- Lemmatization
- Feature Extraction

These preprocessing steps improved model quality and reduced noise within the dataset.

---

## Models Implemented

### Logistic Regression

Baseline machine learning model using TF-IDF features.

### Support Vector Machine (SVM)

Used for high-dimensional text classification and performance comparison.

### Long Short-Term Memory (LSTM)

Deep learning model capable of capturing contextual information within text sequences.

### BERT

Transformer-based language model fine-tuned for hate speech classification.

---

## Model Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

Performance comparisons were conducted across all implemented approaches.

---

## Results

### Key Outcomes

- Achieved approximately 92–95% classification accuracy using fine-tuned BERT models.
- Improved hate speech detection performance compared to traditional machine learning baselines.
- Achieved strong Precision, Recall, and F1-Scores across classification categories.
- Reduced false positives through advanced preprocessing and hyperparameter tuning.

### Best Performing Model

- BERT Transformer Model

---

## Business Impact

### Content Moderation

Supports automated identification of harmful content.

### Community Safety

Improves online platform safety by detecting abusive language.

### Scalability

Reduces reliance on manual moderation processes.

### Decision Support

Provides moderation teams with faster content review capabilities.

---

## Visualizations

The project includes:

- Word Frequency Analysis
- Class Distribution Analysis
- Confusion Matrices
- Model Performance Comparisons
- NLP Feature Insights

---

## Future Enhancements

- Multi-Language Hate Speech Detection
- Real-Time Moderation APIs
- Explainable AI Integration
- Large Language Model (LLM) Support
- Social Media Monitoring Dashboard

---

## Authors

Sameer Ugale  
MS Data Science, University of the Pacific

Siddhi Kale  
MS Data Science, University of the Pacific
