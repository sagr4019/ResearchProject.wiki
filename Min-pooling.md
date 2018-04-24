# Min pooling
Min pooling is a type of pooling.

## Pooling
Pooling is used to reduce or summarize a matrix. A stride is used to determine how much of the original map will be reduced. For example with a stride of 2 and matrix of 4 x 4, the matrix will reduced to a matrix of 2 x 2. The original matrix will be split in chunks of the length and height of the stride, these chunks will be summarized into one element of the new matrix. The type of pooling determines how the elements of one chunk are reduced to one. Max pooling takes the largest element of a chunk as the new element, while min pooling takes the smallest element of the chunk.
Below is example using max pooling on 4 x 6 matrix with a stride of 2:


## Neural networks
Neural networks can contain pooling layers, these deploy pooling to reduce an input of a certain size to the output of lower size.


## Sources
[Analysis and Optimization of Convolutional Neural Network Architectures](https://arxiv.org/pdf/1707.09725.pdf#page=21)