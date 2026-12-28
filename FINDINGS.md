# Findings

- The dataset has 2,200 rows, 22 crops and no missing values. Every crop has 100 rows.
- Rice has the highest average rainfall. Papaya has the highest average temperature.
- Best CV accuracy per model: Random Forest 99.4%, Logistic Regression 98.0%, KNN 97.3%.
- The final model got 437 of 440 test rows right (99.32%).
- Its three mistakes: rice predicted as jute, blackgram as maize, lentil as mothbeans.
- CV accuracy (99.38%) and test accuracy (99.32%) are very close, so there is no sign of overfitting.
- Humidity is the most important feature, followed by K and N.
