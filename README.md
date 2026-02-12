Data Science with Gen AI - Sentiment Analysis for Emotion Classification Using Naive Bayes and SVM - Assignment

Objective: To develop machine learning models to classify emotions in text samples.

Key components to be fulfilled:
1. Loading and Preprocessing:
Loaded the dataset and the following text preprocessing techniques were applied:
(i) Lowercasing
(ii) Removal of URLs, Numbers, and Special Characters
(iii) Tokenization
(iv) Stopword Removal

2. Feature Extraction:
Implemented feature extraction using TfidfVectorizer.
TF-IDF vectorization converts text into numerical features by assigning higher weights to emotionally informative words while reducing the influence of commonly occurring terms.

3. Model Development:
Trained the following machine learning models - a) Naive Bayes and b) Support Vector Machine

4. Model Comparison:
Evaluated the models using metrics like accuracy and F1-score. The Support Vector Machine (SVM) model was selected as the final classifier because it achieved higher accuracy and F1-score compared to Naive Bayes. SVM is well suited for emotion classification as it effectively handles high-dimensional and sparse TF-IDF features and can separate overlapping emotion classes by learning an optimal decision boundary. This results in more accurate and reliable emotion predictions from text data.
