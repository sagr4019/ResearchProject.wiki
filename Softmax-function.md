# Softmax function

## General
The softmax function is a generalization of the logistic function.  
It takes a K-dimensional vector z of arbitrary real values as input, "squash" them and give a K-dimensional vector σ ( z ) of real values as output, where each entry is in the range (0, 1). All entries add up to 1.

![Softmax function](https://wikimedia.org/api/rest_v1/media/math/render/svg/86a7124b534b600673f3bbc67467b00294302b75)  
![Softmax function](https://wikimedia.org/api/rest_v1/media/math/render/svg/e348290cf48ddbb6e9a6ef4e39363568b67c09d3) for j = 1, ... , K

## Example
Let's take an Input of `[1, 2, 3, 4, 1, 2, 3]`. The fourth value (`4`) ist the largest and has the highest weight. The softmax-function "squash" them into an output where all entries add up to 1 and highlight the largest values. The **rounded **result is: `[0.024, 0.064, 0.175, 0.475, 0.024, 0.064, 0.175]`.


## In neuronal networks
The softmax function is often used in the final layer of a neural network. 


# References

https://en.wikipedia.org/wiki/Softmax_function

https://www.quora.com/Artificial-Neural-Networks-Why-do-we-use-softmax-function-for-output-layer

http://dataaspirant.com/2017/03/07/difference-between-softmax-function-and-sigmoid-function/

