# Smart Crop Advisor

Recommends the best of 22 crops from soil nutrients (N, P, K, pH) and weather (temperature, humidity, rainfall).

## Method
- Kaggle Crop Recommendation Dataset: 2,200 balanced rows, stratified 20% test set
- One scikit-learn Pipeline: custom features, StandardScaler, model
- 5-fold GridSearchCV over Logistic Regression, Random Forest and KNN

## Results
- Baseline accuracy: 4.55%
- Best model: Random Forest (CV 99.38%, test 99.32%)
- Most important feature: humidity

## Run
1. `pip install -r requirements.txt`
2. `python train.py`
3. `python predict.py`
4. `streamlit run app.py`