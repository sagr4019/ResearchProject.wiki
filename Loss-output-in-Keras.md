The loss value in keras is a scalar value that we attempt to minimize during our training of the model. The lower the loss, the closer our predictions are to the true labels. It can be taken as how well the model is doing for the two sets of training and validation. Usually it is calculated by mean squared error or whatever the loss has been set in the code. Once an epoch ends, Keras tries to reach an optimal loss value. Thus the lower the loss, the better a model. So after each epoch the loss value should decrease.

An simple example to compute the mean squared error is given below.

![step1](https://www.frustfrei-lernen.de/images/mathematik/varianz-berechnen-beispiel-1-1.jpg)
![step2](https://www.frustfrei-lernen.de/images/mathematik/varianz-berechnen-beispiel-1-2.jpg)

In the first step we compute the sum of the values whose mean square error we want to calculate: `8 + 7 + 9 + 10 + 6`. The result gets divided by the number of values, which is `5`.

In the second step we subtract the result of the first step from each value and take it to the power of 2. The sum is divived by the number of values. Finally we computed the mean square error, which is the standard loss in Keras.

In short, the "**loss**" output value is the summation of the errors made for each example in training or validation sets.  
The "**accuracy**" output value will be calculated after learning has been finished. After learning, the validation data will be fed into the model and the number of mistakes the model makes will be kept. Then the percentage of misclassification is calculated.

For the sake of completeness it is defined in https://github.com/keras-team/keras/blob/master/keras/metrics.py and https://github.com/keras-team/keras/blob/master/keras/losses.py.

