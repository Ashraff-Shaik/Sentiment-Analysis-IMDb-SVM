Sentiment Analysis of IMDb Movie Reviews using SVM
📌 Project Overview

This project focuses on building a sentiment analysis system that classifies IMDb movie reviews as positive or negative using Support Vector Machine (SVM).
The solution applies text preprocessing, TF-IDF vectorization, and kernel-based SVM models to achieve accurate sentiment classification.

The project is optimized to balance performance and computational efficiency, making it suitable for real-world applications and academic evaluation.

🧠 Problem Statement

Online movie reviews contain valuable opinions, but manually analyzing large volumes of text is impractical.
The objective of this project is to automatically identify sentiment from movie reviews and classify them into positive or negative categories.

📂 Dataset

Source: [IMDb Movie Reviews Dataset]
(https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)

Total Reviews: 50,000

Classes: Positive, Negative (Balanced)

📌 To reduce execution time, a random sample of 10,000 reviews was used while preserving class distribution.

🔄 Project Approach

The project follows a structured machine learning pipeline:

Text Preprocessing

Lowercasing

HTML tag removal

Punctuation and number removal

Feature Extraction

TF-IDF vectorization

Reduced feature space for efficiency

Model Training

Linear SVM

RBF Kernel SVM

Optimized RBF SVM using GridSearchCV

🧪 Methodology

Dataset sampling for faster execution

TF-IDF feature extraction

Model training and testing (80–20 split)

Hyperparameter tuning

Performance evaluation using multiple metrics

📊 Results Summary
Model	Accuracy	F1-Score
Linear SVM	~88%	~0.88
RBF SVM	~89%	~0.89
Optimized RBF SVM	~90%	~0.90

The optimized RBF SVM achieved the best overall performance.

💡 Key Insights

SVM performs well on high-dimensional text data

TF-IDF effectively captures word importance

Preprocessing significantly impacts model accuracy

There is a clear trade-off between speed and accuracy

⚙️ Optimization Strategy

Dataset sampling

Reduced TF-IDF dimensionality

Use of LinearSVC for faster execution

Limited hyperparameter search space

These optimizations reduced execution time without sacrificing accuracy.

▶️ How to Run the Project
pip install pandas numpy scikit-learn matplotlib seaborn


Run the notebook or Python file:

python sentiment_analysis_svm.py

🚀 Future Enhancements

Use n-grams for better contextual understanding

Compare with Logistic Regression and Naive Bayes

Add ROC-AUC analysis

Deploy the model as a web application

👤 Author

Ashraff Basha Shaik Mohammed

⭐ Acknowledgement

IMDb Movie Reviews Dataset
Scikit-learn Documentation
