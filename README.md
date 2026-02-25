TELECOM CUSTOMER CHURN PREDICTION ( Machine Learning Model)

OVERVIEW: 
Built a Logistic Regression model to predict customer churn for a telecom company and identify key factors driving customer attrition.


OBJECTIVE:
- Predict whether a customer will churn
- Identify high-risk customer segments
- Extract business insights to reduce churn


DATA PROCESSING:
- Removed ID & location columns
- Removed data leakage features (Churn Score, CLTV, Churn Reason)
- Converted Total Charges to numeric
- Applied One-Hot Encoding
- Train-Test Split (80/20)


MACHINE LEARNING MODEL:
- Logistic Regression
- class_weight="balanced"
- Evaluated using Accuracy, Confusion Matrix, ROC-AUC


KEY INSIGHTS:
- Month-to-month contracts have highest churn risk
- Higher monthly charges increase churn probability
- Customers with low tenure are more likely to churn


BUSINESS RECOMMENDATIONS:
- Offer discounts to month-to-month customers
- Focus retention on high charge customers
- Target new customers early


TECH STACK (Python): 
- Pandas 
- NumPy
- Scikit-learn
- Matplotlib 
- Seaborn


What This Project Demonstrates
- Strong data preprocessing skills
- Understanding of classification modeling
- Handling imbalanced datasets

-Ability to translate ML results into business insights
