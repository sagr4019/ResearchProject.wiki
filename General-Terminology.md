# General Terminology

[Hyperparameters](https://github.com/sagr4019/ResearchProject/wiki/General-Terminology#hyperparameters): Configuration variables, not learned from data.

[Euclidean distance](https://github.com/sagr4019/ResearchProject/wiki/General-Terminology#euclidean-distance): Distance between two points. 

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