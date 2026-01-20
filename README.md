**Exam Score Predictor**
This Project predicts a Student's exam score based on the following features:

1. Hours Studied
2. Sleep Hours
3. Sample Question Papers Practiced
4. Performance index

To peform Linear Regression and predict the Previous Marks.
It uses pandas for data loading and cleaning, matplotlib for visualization, and scikitlearn for modelling.

HOWEVER
I cheated (target leak). While I was typing this out I realized... that I used performance index which is calculated based on previous scores 💀. Other features had 0 (even negative) correlation and were probably randomly generated because they made no sense.... dissapointing.

| Model Version   | Features Used                  | R² Score | Realism        |
| --------------- | ------------------------------ | -------- | -------------- |
| With Leakage    | Includes Performance Index     | High     | Unrealistic    |
| Without Leakage | Study & lifestyle factors only | Low      | More realistic |

Clearly it is important to check your features and understand them before choosing your dataset and modelling. Even super popular datasets with thousands of downloads can be unreliable. Also, it is really important to make sure to undersatand the model's results and question unreliastic predictions and super high accuracy.
