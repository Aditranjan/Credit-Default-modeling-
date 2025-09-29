# Credit-Default-modeling-
Credit risk prediction aims to assess the likelihood of borrowers defaulting on their credit obligations , enabling credit card companies to make informed decisions . The attachedjupyter notebook employs machine learning models to predict the probability of default based on the historical customer data , their behaviour and demographic conditions . The main focus of this project is to minimize the false negatives (FN) due to high cost (FN cost =7) while maintaining balanced performance metrics using Synthetic Minority Oversampling Technique (SMOTE) due to unbalanced dataset. This report analyzes credit risk for a dataset of a customer's financial behaviours .This project compares the performances of the 5 machine learning algorithms , namely LogisticRegression , Random forest , Decision Tree , Xgboost , LightGBM . Out of these Random Forest model performs better than every other model . The methodology includes datapreprocessing , feature selection , model training , and a threshold-based strategy for default predictions . Performance is evaluated using cost, F2 score, precision, accuracy,and confusion matrix metrics.

Flow of Project
1. Analyzing Data: Analysing the features of the given dataset and its relation with next month default column
2. Data Preprocessing : Imputemissingvalues, encode categorical variables, and engineer features like credit score and maximum payment delay.
3. Feature Selection: Remove highly correlated features (threshold = 0.5), preserving critical features like credit score.
4. Model Training : Training all the models with SMOTE to address class imbalance , using k fold method for all the models with optimizing for cost and F2 score.
5. Threshold Strategy: Generate default/no-default predictions using an optimized threshold.
6. Performance Metrics: Calculate cost, F2, precision, accuracy, false negatives, false positives, and win ratio.

Results :-
Average Cost = 2595  Precision = 0.301124
F2 Score = 0.589461  Accuracy = 0.608015
And the selected threshold for the model is 0.62 . This is obtained while balancing the false
negatives and false positives with minimizing the cost.
