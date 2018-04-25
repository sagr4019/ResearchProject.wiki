# Hyperparameters
Hyperparameters are parameters that are not learned from data. Instead they are set manually and cannot be directly estimated from the data. There is no connection between hyperparameters and training data. Hyperparameters are some kind of configuration variables. They do not change during the process and they need to be set before the training starts. 

They occur in many places like regularization (e. g. lasso regression), preprocessing of data, learning algorithm or at the loss function. 

## Hyperparameter optimization
A huge topic related to hyperparameters is hyperparameter optimization. The goal is to find the optimal set of hyperparameters to improve the performance of learning.


A methods used at hyperparameter optimization is called **grid search**. It uses a set of configuration variables for each hyperparameter (subsets) and tries to find the model with the slightest error at the validation data set.
A disadvantage is that the number of evaluations grows exponentially with the number of hyperparameters, which could result in high computation time.

## References