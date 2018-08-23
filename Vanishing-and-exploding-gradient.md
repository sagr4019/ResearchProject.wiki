# Gradient
In mathematics the gradient of a point on a function describes the direction of the highest increase rate of the function. The gradient is a vector of the partial derivates of all parameters of a function. The partial derivation for a parameter of function can be archieved by treating all other parameters as constants and derivating the function. 
Example: `f(x,y) = x^2 + y^2` The partial derivation for the parameter `x` would be: `2x` as `y^2` would be treated as constant and therefore be omitted. The gradient for the whole function `f(x,y)` would therefore be `grad f(x,y) = (2x, 2y)`. The gradient for a function with a single parameter would be equivalent to its derivation.

# Gradient descent
The gradient descent method can be used to find the local minimum of a function. This is archieved by following the negative gradient of the function. A random point `P0` on the function is choosen together with the stepwidth `a`. Then the gradient of `P0` multiplied by `a` is subtracted from `P0` and a new point `P1` is found. This is repeated until a minimum is found. It can be nessecary to adjust the stepwidth `a`, because a too big stepwidth might lead to a jump over a minimum. There are multiple methods to adjust `a`. One would be after each step (new point calculated) the value of the function for the new point is compared to the value of the function for the old point. If the new value is higher or equal, the stepwidth is adjusted. For the adjustment a parameter `s` is choosen, which will be multiplied with `a` to receive the new stepwidth.
For an example: 
* the function `f(x,y) = x^2 + y^2` with the gradient `grad f(x,y) = (2x, 2y)` and the stepwidth `a = 1` and `s = 0.5` are choosen
* ```P0 = (20, 8) | grad f(P0) = (40, 16) | P1 = P0 - a * grad f(P0) = (20, 8) - 1 * (40, 16) = (-20, -8)```
* ```f(P0) = f(P1) = 464 | a = s * a = 0.5 * 1 = 0.5 | grad f(P1) = (-40, -16) | P2 = (-20, -8) - 0.5 * (-40, -16) = (0, 0)```
* `P2 = (0,0)` is the minimum of the function `f`

# Gradient descent in neural networks
For the training of a neural network, a cost function is defined. It is based on the error produced during training and used to determine progress of training. The goal of training is to reduce the cost function as much as possible and therefore receive a higher accuracy. To reduce the cost function the gradient descent method is used. The gradient is used to determine how to adjust the wheights and biases of a neural network, this includes the direction, whether they are decreased or increased and the amount which is determined by combining the gradient with the learning rate.

# Vanishing / exploding gradient
If the gradient during training explodes, the consequence is that the gradient becomes very high for example 100. A vanishing gradient in contrast becomes very small, close to 0 for example 0.001132. Both problems lead to a network not learning properly, because either the changes of wheights and biases are too big (gradient explosion) or too small (vanishing gradient) to find the correct parameters. Bigger changes may just jump over the correct values, while too small jumps might never reach their correct values.
 
# Sources
- [Gradient](https://en.wikipedia.org/wiki/Gradient)
- [Gradient descent](https://en.wikipedia.org/wiki/Gradient_descent)
- [Lecture 15: Exploding and Vanishing Gradients](http://www.cs.toronto.edu/~rgrosse/courses/csc321_2017/readings/L15%20Exploding%20and%20Vanishing%20Gradients.pdf)
- [Gradient Descent: All You Need to Know](https://hackernoon.com/gradient-descent-aynk-7cbe95a778da)