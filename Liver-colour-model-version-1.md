**Liver colour model version 1:**

The first liver assessment model has been created using a regression model called Random forest Regression RFR and colour features ['red2', 'green2', 'blue2', 'luminosity', 'redgreen', 'blueyellow']. 

The performance of the model has been extensively evaluated using both training and test datasets. 
The training set consists of a carefully selected subset of NORS1 images. This set contains 114 labelled images. It is used to train the regression model, enabling it to learn the underlying patterns and relationships between the predictors and the target variable. 
After the training stage, the model was evaluated using a separate test set of NORS2 (112) images that were not used during the training phase. 
The performance of the developed regression model was measured using various evaluation metrics, mean absolute error (MAE), and mean squared error (MSE). These metrics quantify the model's ability to accurately predict the target variable and provide insights into its overall performance as mentioned below.

Building a model  RFR
************ training************ 
Mean absolute error = 0.26
Mean squared error = 0.12
Median absolute error = 0.2
Explain variance score = 0.87
R2 score = 0.87
************ Test************ 
Mean absolute error = 0.59
Mean squared error = 0.55
Median absolute error = 0.5
Explain variance score = 0.11
R2 score = 0.11
In the final model, we combined two data sets and retrained the model, and the performance was evaluated as:

Building a model  RFR
************ training************ 
Mean absolute error = 0.24
Mean squared error = 0.09
Median absolute error = 0.2
Explain variance score = 0.89
R2 score = 0.89
