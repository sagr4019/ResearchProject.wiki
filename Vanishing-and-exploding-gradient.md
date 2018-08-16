# Gradient
In mathematics the gradient of a point on a function describes the direction and the magnitude of the highest increase rate of the function.

# Gradient descent
The gradient descent method can be used to find the local minimum of a function. This is archieved by following the negative gradient of the function.

# Gradient descent in neural networks
For the training of a neural network, a cost function is defined. It is based on the error produced during training and used to determine progress of training. The goal of training is to reduce the cost function as much as possible and therefore receive a higher accuracy. To reduce the cost function the gradient descent method is used. The gradient is used to determine how to adjust the wheights and biases of a neural network, this includes the direction, whether they are decreased or increased and the amount which is determined by combining the gradient with the learning rate.

# Vanishing / exploding gradient
If the gradient during training explodes, the consequence is that the gradient becomes very high for example 100. A vanishing gradient in contrast becomes very small, close to 0 for example 0.001132. Both problems lead to a network not learning properly, because either the changes of wheights and biases are too big (gradient explosion) or too small (vanishing gradient) to find the correct parameters. Bigger changes may just jump over the correct values, while too small jumps might never reach their correct values.
 
# Sources
- [Gradient](https://en.wikipedia.org/wiki/Gradient)
- [Gradient descent](https://en.wikipedia.org/wiki/Gradient_descent)
- [Lecture 15: Exploding and Vanishing Gradients](http://www.cs.toronto.edu/~rgrosse/courses/csc321_2017/readings/L15%20Exploding%20and%20Vanishing%20Gradients.pdf)
- [Gradient Descent: All You Need to Know](https://hackernoon.com/gradient-descent-aynk-7cbe95a778da)