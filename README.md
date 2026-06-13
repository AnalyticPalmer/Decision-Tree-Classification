## Here's a professional and detailed `README.md` suitable for a GitHub portfolio project.

## 

## \# Decision Tree Classification – Airline Customer Satisfaction Prediction

## 

## \## Author

## 

## \*\*Palmer Ogiriki\*\*

## 

## \---

## 

## \# Project Overview

## 

## Customer satisfaction is one of the most important indicators of success in the airline industry. Understanding the factors that influence passenger satisfaction enables airlines to improve customer experience, increase customer loyalty, and gain a competitive advantage.

## 

## In this project, a \*\*Decision Tree Classification Model\*\* was developed using Scikit-learn to predict whether an airline passenger is \*\*Satisfied\*\* or \*\*Dissatisfied\*\* based on survey responses and travel experience ratings.

## 

## The project follows a complete machine learning workflow including:

## 

## \* Data preprocessing

## \* Exploratory data analysis

## \* Feature engineering

## \* Train-test splitting

## \* Hyperparameter tuning using GridSearchCV

## \* Model training

## \* Model evaluation

## \* Decision Tree visualization

## \* Feature importance analysis

## \* Business recommendations

## \* Comparison with Logistic Regression

## 

## The goal is not only to achieve strong predictive performance but also to provide a highly interpretable model that airline stakeholders can easily understand and use for decision-making.

## 

## \---

## 

## \# Business Problem

## 

## Airlines collect large amounts of passenger feedback through post-flight surveys. However, manually analyzing thousands of survey responses is inefficient and often fails to uncover the most important drivers of customer satisfaction.

## 

## This project addresses the following business question:

## 

## > Can we accurately predict customer satisfaction using passenger survey data, and identify the operational factors that most strongly influence satisfaction?

## 

## The findings can help airline management prioritize service improvements that have the greatest impact on customer experience.

## 

## \---

## 

## \# Dataset Information

## 

## Dataset: \*\*Invistico Airline Customer Satisfaction Dataset\*\*

## 

## The dataset contains passenger information, travel details, and service ratings collected from airline customers.

## 

## \### Target Variable

## 

## | Variable     | Description                                              |

## | ------------ | -------------------------------------------------------- |

## | Satisfaction | Customer Satisfaction Status (Satisfied or Dissatisfied) |

## 

## \### Example Features

## 

## \* Gender

## \* Customer Type

## \* Age

## \* Type of Travel

## \* Class

## \* Flight Distance

## \* Seat Comfort

## \* Online Boarding

## \* Inflight Wifi Service

## \* Inflight Entertainment

## \* Cleanliness

## \* On-board Service

## \* Leg Room Service

## \* Check-in Service

## \* Baggage Handling

## 

## \---

## 

## \# Project Objectives

## 

## The primary objectives of this project are:

## 

## \* Build a Decision Tree classifier for customer satisfaction prediction.

## \* Optimize model performance using GridSearchCV.

## \* Evaluate model performance using classification metrics.

## \* Visualize the decision-making process of the model.

## \* Identify the most important drivers of customer satisfaction.

## \* Compare Decision Tree performance with Logistic Regression.

## \* Generate actionable business recommendations.

## 

## \---

## 

## \# Technologies Used

## 

## \* Python

## \* Pandas

## \* NumPy

## \* Matplotlib

## \* Seaborn

## \* Scikit-learn

## \* Jupyter Notebook

## 

## \---

## 

## \# Machine Learning Workflow

## 

## \## 1. Data Loading

## 

## The airline customer satisfaction dataset was loaded into a Pandas DataFrame and inspected for structure, missing values, and data types.

## 

## \---

## 

## \## 2. Data Preprocessing

## 

## Data preprocessing included:

## 

## \### Missing Value Treatment

## 

## Missing values were identified and handled appropriately to ensure model stability.

## 

## \### Categorical Encoding

## 

## Categorical variables were converted into numerical representations using Label Encoding.

## 

## \### Feature Selection

## 

## The target variable was separated from predictor variables.

## 

## \---

## 

## \## 3. Train-Test Split

## 

## The dataset was divided into:

## 

## \* 80% Training Data

## \* 20% Testing Data

## 

## A stratified split was used to preserve the class distribution of customer satisfaction levels.

## 

## ```python

## train\_test\_split(

## &#x20;   X,

## &#x20;   y,

## &#x20;   test\_size=0.20,

## &#x20;   random\_state=42,

## &#x20;   stratify=y

## )

## ```

## 

## \---

## 

## \## 4. Hyperparameter Tuning

## 

## To improve generalization and reduce overfitting, GridSearchCV was used.

## 

## \### Parameters Tuned

## 

## ```python

## {

## &#x20;   'max\_depth': \[5, 10, 15, 20, None],

## &#x20;   'min\_samples\_split': \[2, 5, 10],

## &#x20;   'min\_samples\_leaf': \[1, 2, 4]

## }

## ```

## 

## \### Cross Validation

## 

## \* 5-Fold Cross Validation

## \* F1 Score used as optimization metric

## 

## ```python

## GridSearchCV(

## &#x20;   estimator=DecisionTreeClassifier(),

## &#x20;   param\_grid=param\_grid,

## &#x20;   cv=5,

## &#x20;   scoring='f1'

## )

## ```

## 

## \---

## 

## \## 5. Model Training

## 

## The final Decision Tree model was trained using the best hyperparameters discovered during GridSearchCV.

## 

## ```python

## best\_dt = grid\_search.best\_estimator\_

## 

## best\_dt.fit(X\_train, y\_train)

## ```

## 

## \---

## 

## \## 6. Model Evaluation

## 

## The trained model was evaluated on unseen test data.

## 

## \### Metrics Used

## 

## \* Accuracy

## \* Precision

## \* Recall

## \* F1 Score

## \* Confusion Matrix

## 

## \### Why F1 Score?

## 

## F1 Score provides a balance between precision and recall, making it especially useful when evaluating customer satisfaction predictions.

## 

## ```python

## f1\_score(y\_test, y\_pred)

## ```

## 

## \---

## 

## \## 7. Confusion Matrix

## 

## A confusion matrix was generated to visualize model performance.

## 

## The confusion matrix shows:

## 

## \* True Positives

## \* True Negatives

## \* False Positives

## \* False Negatives

## 

## This helps assess how effectively the model identifies satisfied passengers.

## 

## \---

## 

## \## 8. Decision Tree Visualization

## 

## One of the key strengths of Decision Trees is interpretability.

## 

## The final tree was visualized using:

## 

## ```python

## plot\_tree()

## ```

## 

## Benefits:

## 

## \* Easy to understand

## \* Transparent decision logic

## \* Stakeholder-friendly

## \* Supports model auditing

## 

## Example decision path:

## 

## ```text

## Online Boarding > 3.5

## 

## &#x20;       ↓

## 

## Seat Comfort > 3.0

## 

## &#x20;       ↓

## 

## Satisfied

## ```

## 

## \---

## 

## \## 9. Feature Importance Analysis

## 

## Feature importance scores were extracted to identify the strongest drivers of customer satisfaction.

## 

## ```python

## best\_dt.feature\_importances\_

## ```

## 

## Typical influential features include:

## 

## \* Online Boarding

## \* Seat Comfort

## \* Inflight Wifi Service

## \* Inflight Entertainment

## \* Online Support

## \* Cleanliness

## \* Leg Room Service

## 

## These rankings help management prioritize service improvements.

## 

## \---

## 

## \# Results

## 

## After hyperparameter optimization, the Decision Tree model achieved strong classification performance on unseen data.

## 

## \### Key Outcomes

## 

## \* Successfully classified customer satisfaction levels.

## \* Achieved high F1-score for the Satisfied class.

## \* Produced an interpretable model.

## \* Identified major service-related drivers of satisfaction.

## \* Generated actionable business insights.

## 

## \---

## 

## \# Business Insights

## 

## The analysis revealed that customer satisfaction is driven primarily by service quality rather than demographic factors.

## 

## \## Major Drivers of Satisfaction

## 

## \### Online Boarding

## 

## Passengers who experience smooth online boarding tend to report higher satisfaction.

## 

## \### Seat Comfort

## 

## Comfortable seating significantly impacts customer perception.

## 

## \### Inflight Wifi

## 

## Reliable internet connectivity remains a critical customer expectation.

## 

## \### Inflight Entertainment

## 

## Entertainment options strongly influence passenger experience, especially on long flights.

## 

## \### Cleanliness

## 

## Aircraft cleanliness directly affects satisfaction ratings.

## 

## \---

## 

## \# Recommendations

## 

## Based on the findings, airline management should focus on:

## 

## \### Improve Online Boarding Experience

## 

## \* Streamline mobile check-in

## \* Reduce boarding delays

## 

## \### Enhance Seat Comfort

## 

## \* Upgrade seating quality

## \* Increase legroom where possible

## 

## \### Invest in Inflight Wifi

## 

## \* Improve connection stability

## \* Increase coverage

## 

## \### Upgrade Entertainment Systems

## 

## \* Expand content libraries

## \* Improve screen quality

## 

## \### Maintain High Cleanliness Standards

## 

## \* Strengthen cleaning procedures

## \* Monitor passenger feedback regularly

## 

## \---

## 

## \# Decision Tree vs Logistic Regression

## 

## | Feature                  | Decision Tree | Logistic Regression |

## | ------------------------ | ------------- | ------------------- |

## | Interpretability         | Excellent     | Moderate            |

## | Non-Linear Relationships | Yes           | No                  |

## | Feature Interactions     | Yes           | Limited             |

## | Visualization            | Excellent     | Not Available       |

## | Overfitting Risk         | Higher        | Lower               |

## | Business Explainability  | Excellent     | Good                |

## 

## \## Recommendation

## 

## For this use case, the Decision Tree model provides greater business value because stakeholders can directly understand the factors influencing customer satisfaction.

## 

## While Logistic Regression may offer slightly more stability, Decision Trees provide clearer insights and stronger interpretability.

## 

## \---

## 

## \# Project Structure

## 

## ```text

## Decision-Tree-Airline-Satisfaction/

## │

## ├── data/

## │   └── Invistico\_Airline.csv

## │

## ├── notebooks/

## │   └── Decision\_Tree\_lassification.ipynb

## │

## │

## ├── README.md

## ├── requirements.txt

## 

## ```

## 

## \---

## 

## \# Future Improvements

## 

## Future enhancements may include:

## 

## \* Random Forest Classification

## \* Gradient Boosting Models

## \* XGBoost

## \* Feature Engineering

## \* SHAP Explainability

## \* Model Deployment using Streamlit

## \* Real-time Customer Satisfaction Prediction

## 

## \---

## 

## \# Conclusion

## 

## This project successfully developed an optimized Decision Tree Classification model capable of predicting airline customer satisfaction. Through hyperparameter tuning, evaluation, and feature importance analysis, the model provided both strong predictive performance and clear business insights.

## 

## The results demonstrate that service quality metrics such as online boarding, seat comfort, inflight wifi, entertainment, and cleanliness are the most important factors influencing passenger satisfaction.

## 

## The transparency of Decision Trees makes them particularly valuable in business environments where model interpretability and actionable insights are as important as predictive accuracy.

## 

## You can also create a `requirements.txt` and `dataset\_description.md` to complete the GitHub repository professionally.



