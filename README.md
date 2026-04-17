# Exploratrary-Data-Analysis-Titanic-Dataset-
This project is about fundemantal ML concepts like data analysis, exploratrary data analysis, feature engineering and different models has been used like Random Foreest and Logistic Regression

Here's a summary of the Titanic model performance, which you can include in your README:

Model Performance Summary

Initially, several machine learning models were evaluated for their ability to predict survival on the Titanic. The preliminary results were:

Logistic Regression: Accuracy: 0.866, Cross-validation (CV) Accuracy: 0.812, AUC: 0.877
Random Forest: Accuracy: 0.799, CV Accuracy: 0.785, AUC: 0.829
Gradient Boosting: Accuracy: 0.793, CV Accuracy: 0.818, AUC: 0.842
SVM: Accuracy: 0.832, CV Accuracy: 0.819, AUC: 0.849
Tuned Model Performance

The Random Forest Classifier was selected for further hyperparameter tuning due to its general strong performance in classification tasks. After performing a GridSearchCV, the optimal parameters found were {'max_depth': None, 'min_samples_leaf': 2, 'min_samples_split': 10, 'n_estimators': 300}, achieving a best cross-validation score of 0.825.

The final evaluation of the best-tuned Random Forest model on the test set yielded the following results:

Overall Accuracy: 0.82
ROC-AUC: 0.8452
Classification Report (Tuned Random Forest)

Class	Precision	Recall	F1-Score
Died	0.84	0.87	0.86
Survived	0.78	0.74	0.76
The confusion matrix also indicated a solid performance, with 96 true negatives (correctly predicted as died) and 51 true positives (correctly predicted as survived).
