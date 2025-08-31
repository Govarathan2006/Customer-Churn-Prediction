Project Overview:-
This project predicts whether a bank customer is likely to churn (leave the bank) or not.
We used data analytics, visualization (Plotly), and machine learning (Random Forest Classifier) to identify key factors that influence churn.
Dataset:-
1)Features:
      credit_score, country, gender, age, tenure, balance,products_number, credit_card, active_member, estimated_salary
2)Target:
      churn (0 = stayed, 1 = churned)
Exploratory Data Analysis (EDA):-

Univariate Analysis → Distribution of age, credit score, balance
Bivariate Analysis → Relation between churn and features (age, balance, products, etc.)
Visualizations → Interactive histograms and bar plots using Plotly

Model:-

Algorithm: Random Forest Classifier

Why Random Forest?
           Handles categorical + numerical features well and reduces overfitting

Accuracy Achieved: 86%

Feature Importance:-
            Age
            Balance
            Credit Score
            Active Member status
ools & Libraries

Python
Pandas, NumPy
Plotly (for visualization)
Scikit-learn (Random Forest Classifier)
Matplotlib
seaborn

Results:-

Customers with higher age and low account activity tend to churn more.
Customers with more products are less likely to churn.
Final model achieved 85% accuracy.
