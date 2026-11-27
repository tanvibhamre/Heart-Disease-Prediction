# Heart Disease Prediction

## About the Project

This is my machine learning project on **Heart Disease Prediction**. I
built it to learn how machine learning can be used to predict whether a
person may have heart disease based on health-related information.

## Dataset

-   Total records: 303
-   Total columns: 14
-   Target column: `target`
-   `0` = Healthy Heart
-   `1` = Defective Heart
-   Missing values: 0

## Tools and Libraries

-   Python
-   Google Colab
-   NumPy
-   Pandas
-   Matplotlib
-   Scikit-learn

## Models Used

I used Logistic Regression as my original model. I also tried a tuned
Logistic Regression model using StandardScaler and GridSearchCV to
compare the results.

  Model                            Test Accuracy
  ------------------------------ ---------------
  Original Logistic Regression            81.97%
  Tuned Logistic Regression               80.33%

The original model gave slightly better accuracy. The tuned model
identified more heart-disease cases in the test set, but also produced
more false positives.

## Project Files

-   `data/heart_disease_data.csv` -- dataset
-   `notebooks/Heart_Disease_Original.ipynb` -- original notebook
-   `notebooks/Heart_Disease_Tuned_and_Comparison.ipynb` -- tuned model
    and comparison

## How to Run

1.  Open the notebook in Google Colab.
2.  Upload `heart_disease_data.csv` to Colab.
3.  Make sure the file path in the notebook is
    `/content/heart_disease_data.csv`.
4.  Run the notebook cells from top to bottom.

## What I Learned

Through this project, I learned how to load and explore a dataset,
prepare features and target values, train a Logistic Regression model,
and evaluate model performance using accuracy and a confusion matrix.

## Note

This project is created for learning purposes only. It is not a medical
tool and should not be used to diagnose heart disease.
