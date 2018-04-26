# stochastic gradient descent

The stochastic gradient descent algorithm is popular for training a wide range of models in machine learning.
In combination with the backpropagation algorithm it is the standart way to train artificial neural networks.


---

The SGD is used if a dataset oversteps the main memory of a single machine.
Stochastic Gradient Descent (SGD) address these issue by following the negative gradient of the
objective after seeing only a single or a few training examples.

---

Stochastic gradient descent (SGD) in contrast performs a parameter update for each training example x(i) and label y(i):
In comparision to batch gradient descent, which performs redundant computations for large datasets,
the SGD doesnt recompute the gradient of simmiliar examples.

---

It can regarding in poor results if the data is given to the algorithm sorted. Because it can bias the gradient
to avoid this situation you have to shuffle you dataset.



### references

[Optimization: Stochastic Gradient Descent](http://ufldl.stanford.edu/tutorial/supervised/OptimizationStochasticGradientDescent/)

[An overview of gradient descent optimization algorithms](http://ruder.io/optimizing-gradient-descent/index.html#stochasticgradientdescent)

[Large-Scale Machine Learning with Stochastic Gradient Descent](https://link.springer.com/chapter/10.1007%2F978-3-7908-2604-3_16)
