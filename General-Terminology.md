# General Terminology
## Hyperparameters
Hyperparameters are parameters that are not learned from data. Instead they are set manually and cannot be directly estimated from the data. There is no connection between hyperparameters and training data. Hyperparameters are some kind of configuration variables. They do not change during the process and they need to be set before the training starts. 

They occur in many places like regularization (e. g. lasso regression), preprocessing of data, learning algorithm or at the loss function. 

### Hyperparameter optimization
A huge topic related to hyperparameters is hyperparameter optimization. The goal is to find the optimal set of hyperparameters to improve the performance of learning.


A methods used at hyperparameter optimization is called **grid search**. It uses a set of parameters, trains the model for all parameter combinations and tries to find the model with the slightest error at the validation data set.
A disadvantage is that the number of evaluations grows exponentially with the number of hyperparameters, which could result in high computation time.

### References
https://cloud.google.com/ml-engine/docs/hyperparameter-tuning-overview?hl=de

https://en.wikipedia.org/wiki/Hyperparameter_(machine_learning)

https://en.wikipedia.org/wiki/Hyperparameter_optimization

https://machinelearningmastery.com/difference-between-a-parameter-and-a-hyperparameter/

https://www.uni-hildesheim.de/media/fb4/betriebswirtschaft/Kooperationen/IHK/Treffen_37/20170620_Schilling.pdf

***
