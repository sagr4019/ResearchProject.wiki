### What is it about?

***

This paper is about a novel Tree-Based Convolutional
Neural Network (TBCNN) based on programs’ abstract
syntax trees (ASTs). There are two task that should be solved:
classifying programs by functionalities and detecting code snippets of certain patterns.
The TBCNN outperforms a recursive neural network (RNN) which is proposed for natural language processing (NLP).


### How it works?

***

In their model, an AST node is first represented as a distributed,
real-valued vector so that the unknown features of the symbols are captured.
The vector representations are learned by a coding criterion in our previous work (Peng et al. 2015).
Then they designed a set of subtree feature detectors, called the tree-based convolution kernel, sliding over the entire
AST to extract structural information of a program. For the next step they implement a dynamic pooling to gather details over different parts of the tree.
After that they added a hidden layer and an output layer. For the output layer they used [softmax](https://en.wikipedia.org/wiki/Softmax_function) [another reference](http://cs231n.github.io/neural-networks-case-study/).

### Representation Learning for AST Nodes
***


### References:
***
[Paper](http://sei.pku.edu.cn/~zhanglu/Download/AAAI16.pdf)
[Related Work](https://arxiv.org/pdf/1409.3358.pdf)