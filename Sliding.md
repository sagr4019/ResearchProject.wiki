### Sliding
***

[Convolutional neural networks](https://github.com/sagr4019/ResearchProject/wiki/Convolutional-neural-network)  uses a [special kernel](https://github.com/sagr4019/ResearchProject/wiki/Convolutional-kernel) for image recognition. The kernel moves over the structure. The structure consists of the pixel values ​​of the image which will be recognized. That kind of movment is called "sliding". 

Often there are three subpictures (red, green and blue channel) of the original picture. For every channel a different kernel is used.

![Sliding Movment](http://fs1.directupload.net/images/180528/m5djvfwd.png)


### Sliding-Windows
***
Sliding windows play an integral role in object classification, as they allow to localize exactly “where” in an image an object resides. A sliding window is rectangular region of fixed width and height that “slides” across the images. 
The specified kernel overlays the "sliding window" and helps with object recognition.

### References:
***
[Convolution implementation of sliding window](https://www.safaribooksonline.com/library/view/deep-learning-for/9781788295628/e1f0c48f-e9bd-4972-b31c-a3d87a462e73.xhtml)

[What is a sliding window?](https://www.pyimagesearch.com/2015/03/23/sliding-windows-for-object-detection-with-python-and-opencv/)