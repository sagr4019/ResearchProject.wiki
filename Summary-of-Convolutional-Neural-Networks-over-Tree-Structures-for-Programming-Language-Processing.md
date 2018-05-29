### What is it about?
***

This paper is about a novel Tree-Based Convolutional
Neural Network (TBCNN) based on programs’ abstract
syntax trees (ASTs). There are two task that should be solved:
classifying programs by functionalities and detecting code snippets of certain patterns.
The TBCNN outperforms a recursive neural network (RNN) which is proposed for natural language processing (NLP).
In their model, program vector representations are learned by the coding criterion; structural features are detected by the convolutional layer. The continuous binary tree and dynamic pooling enable their model to cope with trees of varying sizes and shapes. Experimental results show the superiority of their model to baseline methods.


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
Vector representations, sometimes known as embeddings, can capture underlying meanings of discrete symbols, like
AST nodes. They propose in our previous work [Related Work](https://arxiv.org/pdf/1409.3358.pdf) an unsupervised approach to learn program vector representations by a coding criterion, which serves as a way of pretraining. A generic criterion for representation learning is “smoothness”—similar symbols have similar feature vectors.
For example, the symbols While and For are similar because both of them are related to control flow, particularly loops. But they are different from ID, since ID probably represents some data.

### Problems:
***
(Weights Wcode i are weighted by leaf numbers.)
Different nodes may have different numbers of
children, the number of Wcode i’s is not fixed. To overcome
this problem, we introduce the “continuous binary tree,” where only two weight matrices Wl code and Wr
code serve as model parameters. Wi is a linear combination of the two parameter matrices according to the position of node i.


### References:
***
[Paper](http://sei.pku.edu.cn/~zhanglu/Download/AAAI16.pdf)
[Related Work](https://arxiv.org/pdf/1409.3358.pdf)