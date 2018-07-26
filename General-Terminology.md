[Loss](https://github.com/sagr4019/ResearchProject/wiki/General-Terminology#loss): Summation of the errors made for each example in training or validation sets.

[Accuracy](https://github.com/sagr4019/ResearchProject/wiki/General-Terminology#accuracy): Percentage of correctly classified data.

[Hyperparameters](https://github.com/sagr4019/ResearchProject/wiki/General-Terminology#hyperparameters): Configuration variables, not learned from data.

[Euclidean distance](https://github.com/sagr4019/ResearchProject/wiki/General-Terminology#euclidean-distance): Distance between two points. 

[Mean Squared Error](https://github.com/sagr4019/ResearchProject/wiki/General-Terminology#mean-squared-error): Mean of the sum of squares of the respective difference between the target value and the current value.

*** 

## Loss

The loss value in keras is a scalar value that we attempt to minimize during our training of the model. The lower the loss, the closer our predictions are to the true labels. It can be taken as how well the model is doing for the two sets of training and validation. Usually it is calculated by mean squared error or whatever the loss has been set in the code. Once an epoch ends, Keras tries to reach an optimal loss value. Thus the lower the loss, the better a model. So after each epoch the loss value should decrease.

For the sake of completeness it is defined in https://github.com/keras-team/keras/blob/master/keras/metrics.py and https://github.com/keras-team/keras/blob/master/keras/losses.py.

*** 

## Accuracy

The "**accuracy**" output value will be calculated after learning has been finished. After learning, the validation data will be fed into the model and the number of mistakes the model makes will be kept. Then the percentage of misclassification is calculated.

### Difference between accuracy and categorical_accuracy
The term "accuracy" is an expression, to let the [training file](https://github.com/keras-team/keras/blob/d8b226f26b35348d934edb1213061993e7e5a1fa/keras/engine/training.py#L651) decide which metric should be used (**binary accuracy**, **categorial accuracy** or **sparse categorial accuracy**). This decision is based on certain parameters like the output shape (the shape of the tensor that is produced by the layer and that will be the input of the next layer) and the loss functions.


The metric **categorical_accuracy** is a method to compare the index of the maximal true value with the index of the maximal predicted value. In other words "how often predictions have maximum in the same spot as true values"
(See https://github.com/sagr4019/ResearchProject/wiki/Keras-accuracy-(metrics)#categorical-accuracy). 

***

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

## Euclidean distance

The Euclidean distance is the distance between two points x and y with the coordinates x = (x1, x2) and y = (y1, y2), where the distance is calculated by the root of (x1 - y1)² + (x2 - y2)².

![](http://www.matheprisma.uni-wuppertal.de/Module/PI/Pics/Abstand.gif) (horizontal distance: x1-y1 , vertical distance: x2-y2)

###### (Source of picture: http://www.matheprisma.uni-wuppertal.de/Module/PI/Pics/Abstand.gif)

### References
http://www.matheprisma.uni-wuppertal.de/Module/PI/Euklid.htm

***

## Mean Squared Error

An simple example to compute the mean squared error is given below.

![step1](https://www.frustfrei-lernen.de/images/mathematik/varianz-berechnen-beispiel-1-1.jpg)
![step2](https://www.frustfrei-lernen.de/images/mathematik/varianz-berechnen-beispiel-1-2.jpg)

In the first step we compute the sum of the values whose mean square error we want to calculate: `8 + 7 + 9 + 10 + 6`. The result gets divided by the number of values, which is `5`.

In the second step we subtract the result of the first step from each value and take it to the power of 2. The sum is divived by the number of values. Finally we computed the mean square error, which is the standard loss in Keras.
