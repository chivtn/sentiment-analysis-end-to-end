### 📊 Sentiment Analysis on Vietnamese Product Reviews
### 🔍 Overview

This project applies Sentiment Analysis on Vietnamese product review data.
The goal is to classify customer reviews into three categories:

0 → Negative

1 → Neutral

2 → Positive

### 📥 Data Collection

Data was crawled from Tiki.vn product reviews using Python (requests, collected **400k+ reviews**).

After crawling, the dataset contained:

~200k Positive

~21k Negative

~11k Neutral

Data imbalance was handled by under-sampling and over-sampling.

### 🛠️ Methods

Preprocessing: text cleaning, tokenization (Underthesea), TF-IDF vectorization

Handling Imbalance: under-sampling + over-sampling for balanced dataset

Augmentation: synonym replacement for minority classes

Models Tested:

Logistic Regression

Naive Bayes

Linear SVM

Random Forest (best performance)

Gradient Boosting

### 📈 Results

Random Forest achieved the best performance:

Accuracy ≈ 92.6% (5-fold CV)

Balanced performance across 3 sentiment classes

Confusion matrix shows good separation between Positive, Neutral, and Negative reviews.
