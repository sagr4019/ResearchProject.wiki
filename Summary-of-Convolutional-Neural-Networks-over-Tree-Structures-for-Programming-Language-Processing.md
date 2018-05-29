### What is it about?
***

This paper is about a novel Tree-Based Convolutional
Neural Network (TBCNN) based on programs’ abstract
syntax trees (ASTs). There are two task that should be solved:
classifying programs by functionalities and detecting code snippets of certain patterns.
The TBCNN outperforms a recursive neural network (RNN) which is proposed for natural language processing (NLP).
In their model, program vector representations are learned by the coding criterion; structural features are detected by the convolutional layer. The continuous binary tree and dynamic pooling enable their model to cope with trees of varying sizes and shapes. Experimental results show the superiority of their model to baseline methods.

### Programming language 
***
They use C Code for their experiments.

### How it works?
***

In their model, an AST node is first represented as a distributed,
real-valued vector so that the unknown features of the symbols are captured.
The vector representations are learned by a coding criterion in our previous work (Peng et al. 2015).
Then they designed a set of subtree feature detectors, called the tree-based convolution kernel, sliding over the entire
AST to extract structural information of a program. For the next step they implement a dynamic pooling to gather details over different parts of the tree.
After that they added a hidden layer and an output layer. For the output layer they used [softmax](https://en.wikipedia.org/wiki/Softmax_function) [another reference](http://cs231n.github.io/neural-networks-case-study/).


Vector representations, sometimes known as embeddings, can capture underlying meanings of discrete symbols, like
AST nodes. They propose in our previous work [Related Work](https://arxiv.org/pdf/1409.3358.pdf) an unsupervised approach to learn program vector representations by a coding criterion, which serves as a way of pretraining. A generic criterion for representation learning is “smoothness”—similar symbols have similar feature vectors.
For example, the symbols While and For are similar because both of them are related to control flow, particularly loops. But they are different from ID, since ID probably represents some data.

### Dataset:
***
The dataset of our experiments comes from a pedagogical
programming open judge (OJ) system. There are a large number of programming problems on the OJ system. Students
submit their source code as the solution to a certain problem; the OJ system automatically judges the validity of
submitted source code by running the program. We downloaded the source code and the corresponding programming
problems (represented as IDs) as our dataset.

[Dataset](http://programming.grids.cn/)

### Unsolved questions:
***

How they represent the symbols in AST`s and created feature vectors form the AST`s?
The Dataset isnt available right now!

### References:
***
[Paper](http://sei.pku.edu.cn/~zhanglu/Download/AAAI16.pdf)
[Related Work](https://arxiv.org/pdf/1409.3358.pdf)