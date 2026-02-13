# Mental Health Stress Detection Using Natural Language Processing

## Overview

This project develops and evaluates machine learning models to automatically detect signs of psychological stress from social media text. Using natural language processing (NLP) techniques, the system classifies posts as "stressed" or "not stressed" based on linguistic patterns and contextual signals.

Early detection of stress through automated text analysis can support proactive mental health monitoring, improve intervention timing, and enhance population-level mental health analytics.

This project demonstrates the application of NLP and machine learning in healthcare analytics and digital health.

---

## Business and Healthcare Context

Mental health challenges often manifest in subtle language patterns expressed in online communication. Traditional detection methods rely on self-reporting or clinical observation, which can delay identification and intervention.

Automated stress detection using NLP enables:

• Scalable analysis of large volumes of unstructured text  
• Early identification of individuals at risk  
• Data-driven mental health monitoring  
• Support for digital health and clinical decision systems  

This type of system has applications in healthcare analytics, behavioral health monitoring, and AI-enabled healthcare platforms.

---

## Dataset

The dataset consists of labeled social media posts categorized as:

• Stressed  
• Not Stressed  

Each post represents unstructured text that must be processed and converted into numerical features suitable for machine learning models.

---

## Approach

The project followed a structured NLP and machine learning pipeline:

### Text Preprocessing

Raw text was cleaned and standardized using multiple preprocessing steps:

• Lowercasing text  
• Removing URLs, mentions, and special characters  
• Tokenization (splitting text into individual words)  
• Stopword removal  
• Lemmatization and normalization  

These steps improved model accuracy by reducing noise and standardizing linguistic patterns.

---

### Feature Engineering

Text was converted into numerical features using:

• TF-IDF (Term Frequency–Inverse Document Frequency)

TF-IDF captures the importance of words based on their frequency and ability to distinguish between stressed and non-stressed posts.

---

### Machine Learning Models

Two classification models were implemented and evaluated:

**Logistic Regression**
• Interpretable linear classification model  
• Efficient and scalable  

**Neural Network (Multi-Layer Perceptron)**
• Captures non-linear relationships in text  
• Improved ability to model complex language patterns  

---

### Model Evaluation

Models were evaluated using standard classification metrics:

• Accuracy  
• Precision  
• Recall  
• F1 Score  
• Confusion Matrix  

These metrics assess the model’s ability to correctly identify stressed individuals while minimizing false positives and false negatives.

---

## Results and Impact

The models successfully demonstrated the ability to classify stress-related text using NLP techniques.

Key outcomes:

• Successful transformation of unstructured text into predictive features  
• Demonstrated effectiveness of machine learning in stress classification  
• Neural network models captured complex linguistic patterns beyond linear methods  
• Validated the feasibility of AI-enabled mental health monitoring systems  

This project highlights how AI can support healthcare analytics and digital health platforms.

---

## My Role

I contributed to the development and evaluation of the machine learning pipeline, including:

• Text preprocessing and data preparation  
• Feature engineering using TF-IDF  
• Model training and evaluation  
• Performance analysis and interpretation  
• Presentation of findings and healthcare implications  

---

## Skills Demonstrated

This project demonstrates technical and domain-relevant capabilities:

• Natural Language Processing (NLP)  
• Machine Learning and Classification  
• Healthcare Analytics and Digital Health  
• Python-based analytics workflows  
• Feature engineering and model evaluation  
• Applying AI to healthcare and behavioral data  

---

## Tools and Technologies

• Python  
• NLP preprocessing techniques  
• TF-IDF vectorization  
• Logistic Regression  
• Neural Networks (MLP)  
• Machine Learning evaluation metrics  

---

## Files Included

• Mental Health Related Stress in Social Media - Text Analytics.pdf  
• Jupyter Notebook (if applicable)

---

## Author

Kjetil “KJ” Cline  
MBA + MS Business Analytics Candidate, The George Washington University  

Healthcare Analytics | AI Product and Program Strategy | Digital Health  

GitHub: https://github.com/kj-cline  
LinkedIn: https://linkedin.com/in/kjetilcline
