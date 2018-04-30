# Backpropagation
Backpropagation is considered to be a supervised learning method. In general, the aim is to learn a training set and distinguish unseen data after the learning process has been completed. The algorithm is used in multi-layered networks and classifies data into two groups. 

At the beginning training data gets into the network as input. After it, the output is compared with the expected results and the difference is computed as error value.
Afterwards this error value is propagated from the output layer back to the input layer through the network.
After this propagation has been done, the weights change to (approximatively) minimize the error.

This process runs in a loop, as long as there is an error value or no stopping criterion has been satisfied.

![](https://i.imgur.com/TgJkb2j.png)

###### (Source of picture: https://www.cs.hs-rm.de/~linn/fachsem0910/ergh/ausarbeitung.pdf)
## References
https://en.wikipedia.org/wiki/Backpropagation

http://www.uni-protokolle.de/Lexikon/Backpropagation.html

https://www.cs.hs-rm.de/~linn/fachsem0910/ergh/ausarbeitung.pdf
