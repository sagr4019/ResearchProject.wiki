# Pooling

Pooling is used to reduce or summarize a matrix. A stride is used to determine how much of the original matrix will be reduced. For example with a stride of 2 and matrix of 4 x 4, the matrix will reduced to a matrix of 2 x 2. The original matrix will be split in chunks of the length and height of the stride, these chunks will be summarized into one element of the new matrix. The type of pooling determines how the elements of one chunk are reduced to one. Max pooling takes the largest element of a chunk as the new element, while min pooling takes the smallest element of the chunk.

## Types

* Max pooling
* Min pooling
* K-max pooling
* Dynamic k-max pooling

## Neural Networks

Neural networks can contain pooling layers, these deploy pooling to reduce an input of a certain size to the output of lower size.

## K-max pooling

K-max pooling is a variant of max pooling. Instead of all max values, only the k values are selected. This is used to reduce an variable lenght input to a fixed size.

## Dynamic k-max pooling

Dynamic k-max pooling is a variant of k-max pooling. The paramter k here is not fixed, but rather implemented as function over the input size and the depth of the network.

## Sources

* [Analysis and Optimization of Convolutional Neural Network Architectures](https://arxiv.org/pdf/1707.09725.pdf#page=21)
* [A Convolutional Neural Network for Modelling Sentences](https://arxiv.org/pdf/1404.2188.pdf?utm_medium=App.net&utm_source=PourOver)