# Spam-Message-Prediction

Objective: Build and compare three machine learning models (Logistic Regression, Naive Bayes, and CNN) to 
accurately classify SMS messages as spam or ham (legitimate).

Key Findings: All three models achieved ~98% accuracy, with CNN performing slightly best (97.9%). Spam 
detection recall ranged from 89-92%, indicating modern spam patterns (e.g., "FREE iPhone" offers) are 
sometimes missed due to outdated training data.

Tech Stack: Python, pandas, scikit-learn, TensorFlow/Keras, TF-IDF vectorization

Improvement Suggestions: Augment dataset with modern spam examples, add hand-crafted features (exclamation 
counts, currency symbols), and enhance preprocessing to replace numbers/currency with generic tokens.

Dataset: SMS Spam Collection (UCI) - 5,574 labeled messages

