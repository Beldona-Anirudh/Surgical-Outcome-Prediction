
## Surgical Outcome Prediction

Predicting the outcomes of surgeries is a critical step in improving healthcare decision-making. This project uses patient health data and machine learning to predict surgical outcomes, helping identify risk factors and improve pre-surgical planning.

The notebook walks through data exploration, preprocessing, visualization, and machine learning modeling to forecast whether a surgery is likely to result in a positive or negative outcome.



## What I Did

  Explored the dataset – 

    Studied patient attributes and outcome distributions.

  Visualized insights – 

    Used histograms, countplots, and heatmaps to uncover trends and correlations.

  Preprocessed the data – 

    Encoded categorical variables, handled missing values, and scaled features.

  Trained machine learning models – 

    Tested classifiers like Logistic Regression, Decision Tree, and Random Forest to predict surgical outcomes.

  Evaluated performance – 

    Measured results using accuracy, confusion matrix, precision, recall, and F1-score.



## Machine Learning Approach

  Data Preprocessing

    Encoded categorical patient attributes (e.g., gender, comorbidities).

    Performed a train-test split for unbiased model evaluation.

    Standardized features where required.

  Modeling

    Random Forest Classifier (main model).

    Hyperparameters such as n_estimators, max_depth, and min_samples_split were tuned for better performance.

  Evaluation Metrics

    Accuracy Score → Overall correctness of predictions.

    Confusion Matrix → To evaluate true positives, false positives, and false negatives.

    Classification Report → Precision, Recall, and F1-score for deeper performance insights.

    Feature Importance → Identified which health factors contributed most to predicting surgical success.


## Key Insights

Random Forest provided the best results, offering strong accuracy and robustness against overfitting.

Important medical features such as age, comorbidities, and prior conditions were key predictors of outcomes.

The model’s ability to rank features by importance helps healthcare providers focus on the most critical patient factors.



## Tech Stack

-> Python

-> Pandas, NumPy 

    Data wrangling and analysis

->Matplotlib, Seaborn 

    Trend and correlation visualization

-> Scikit-learn 

    Random Forest Classifier, train/test split, evaluation metrics


## How to Run It

  Clone the repo

    git clone https://github.com/Beldona-Anirudh/Stock-Price-Movement-Prediction
    


  Install the Streamlit

    pip install Streamlit.

  Change the Directory

    Switch the cmd directory to the directory where your file is located.

  Run 

    Now run the app file with the extension .py .


## Results & Conclusion

The Random Forest Classifier achieved the highest accuracy among tested models.

Predictions helped distinguish between successful vs. unsuccessful surgeries with reliable performance.

Feature importance analysis provided medical insights into which patient attributes matter most.

Future improvements: Experiment with XGBoost, Gradient Boosting, or Neural Networks for even higher predictive power.
