# Convolutional kernel
## Convolution
Convolution is a filtering technique that can be applied to signals, images, videos or any data in form of matrices. Convolution can be used in image processing for image sharpening or edge detection.
## Convolution kernel
A kernel is quadratic matrix with uneven height and width. It has to be smaller then the original data matrix. The kernel matrix is applied to each element of the data matrix (e.g. pixel of an image). The element of the data matrix is multiplied with the center element of the kernel matrix, all surrounding elements of the data matrix element are multiplied with their corresponding elements of the kernel matrix. The results of these multiplications are summed up and used as the new value of the data matrix element. On the edges of the data matrix missing elements can be padded with 0 or respective operations be skipped. In the image below is an example for a sharpening kernel (Source: http://machinelearninguru.com/_images/topics/computer_vision/basics/convolution/3.JPG)
![Image convolution](http://machinelearninguru.com/_images/topics/computer_vision/basics/convolution/3.JPG):
## Sources
[Image Convolution](http://machinelearninguru.com/computer_vision/basics/convolution/image_convolution_1.html)
