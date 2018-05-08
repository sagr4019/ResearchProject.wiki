# Convolutional neural network

## General
A convolutional neural network consists convolutional, pooling and fully connected layers. They are used for example to classify images. Their advantage over regular neural networks is that they scale better with an increase in size of the input data. This is done by making certain assumptions over the input data. Neurons in convolutional networks are arranged in three dimensions, layers are defined in width, height and depth. If the networks takes an image of 32 x 32 pixels with three color channels the size of the input layer would be 32 x 32 x 3.

![](http://cs231n.github.io/assets/cnn/cnn.jpeg)

## Convolutional layer
Neurons of a convolutional layer only connect to a small number of neurons of the preceding layer. The amount is determined by a hyperparameter called receptive field. This done to reduce the computational load when dealing with high dimensional data such as images, while exploiting the fact information gain from closer located data elements is higher. A filter is applied on each receptive field, by using a convolutional kernel.

## Pooling layer
Pooling layers are used to reduce the size of the data, by scaling it down. This leads to a reduction in computational load.

## Fully connected layer
In a fully connected layer each neuron of the previous layer is connected with all neurons on the next layer. They can be used to for example calculate the final class score, when classifying data.

## Sources
* [Convolutional neural network](https://en.wikipedia.org/wiki/Convolutional_neural_network)
* [A Beginner's Guide To Understand Convolutional Nerual Networks](https://adeshpande3.github.io/A-Beginner%27s-Guide-To-Understanding-Convolutional-Neural-Networks/)
* [Convolutional Networks](http://cs231n.github.io/convolutional-networks/)