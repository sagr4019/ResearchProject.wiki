### sequence embedding

***

One approach to representing programs and program-codes is "sequential embedding". In neural networks, data are realized in vectors or matrices. Program-codes are therefore stored as a matrix. These representations were spread because the vocabularies were enormous. So one word or a document would be represented by a large vector comprised mostly of zero values. In order not to reserve the memory unnecessarily, it is attempted to select the vector / template size such that each field is filled with parts of program code.

In an embedding, words or program-codes are represented by vectors where a vector represents the projection of the word/code into a vector space.

The position of an element of the vector within the vector space is learned from text\codelines and is based on the source that surround the word or code when it's used.

So the embedding is the position of the word/code that has been teached in his vector space.
For word embedding two popular examples are Word2Vec and GloVe for learning methods. For python programcode is [python2Vec](https://machinelearningmastery.com/how-to-one-hot-encode-sequence-data-in-python/) a popular embedding methode.

### steps for code embedding
***
First step for code embedding is to classify the input data with the result you wish to have. Maybe, the code is "valid" or "not valid". If the labels created define the output in boolean. So the result of a "valid" program is 1. 
The most development environments provide a function that called "One-Hot"-function that creates a hash of each word as an efficient integer encoding. The problem for this function is, that collisions are possible, especially for working with a very large dataset. Depends on the development environments it is important to pad all input sequences to have the same length.


### One-Hot Encoding

***
A big problem is that machines learn algorithms can't analyze categorical data directly. A convertion is needed to numbers and vectors. For `One Hot´ is not really a embedding function. It only classifiys the data and represent it to vectors. Lets have an example:
```
╔════════════╦═════════════════╦═════════╗ 
║ Variable   ║ Categoricalvalue║ Class   ║
╠════════════╬═════════════════╣════════ ║ 
║ v1         ╬      1          ║ var     ║
║ +          ╬      2          ║ operator║
║ v2         ╬      3          ║ var     ║
║ =          ╬      4          ║ operator║
║ v3         ╬      5          ║ var     ║
╚════════════╩═════════════════╩═════════╝
```
After that classification, it represents the variables as kind of an vector.

1. "v1" = [1 0 0 0 0]  
1. "+"  = [0 1 0 0 0]  
1. "v2" = [0 0 1 0 0]  
1. "="  = [0 0 0 1 0]  
1. "v3" = [0 0 0 0 1]  

Or an other example:

In the RGB color, there are 3 categories and therefore 3 binary variables are needed. A “1” value is placed in the binary variable for the color and “0” values for the other colors.

red   = [1 0 0]
green = [0 1 0]
blue  = [0 0 1]

Each variable has its own vector to represent.

### Word2Vec:

***

For word and code embedding it is used a famous related model called "Word2Vec". "Word2vec" is a particularly computationally-efficient predictive model for learning word embeddings from raw text.
Often its a two-layer neural network that processes text or code. Its input is a text or code structure and it outputs a set of vectors: feature vectors for words/codes. It was produce in 2013 by Googles team.
Every word out of one text source is represents one unique vector. 
Each unique vector, in that case a word that has been givin a spesific vector only responds to that setting. Every other vector does not correspond. For e.g. 

"There is a boy and a girl in the garden."

[      **1**       0        0       0        0       0 ]  

    **girl**      boy      garden  there     is     a  

[      0      ** 1 **       0       0        0       0 ]  

    girl     ** boy**      garden  there     is     a  

In one article there are several vectors/words. If you analyse each vector there is a frequency of repetitiv vecors. The result is a weithing.
For the next step labeling is necessary to weithening the vectors for more detials.
Labeling represents an abstract `meaning` of a word, for e.g. masculinity or femininaty.
With this examination the realtionship are put together within the neural networks.


### references:

***
[One Hot Encoding](https://machinelearningmastery.com/why-one-hot-encode-data-in-machine-learning/)
[Hironsan Github](https://github.com/Hironsan/awesome-embedding-models)

[machinelearningmastery](https://machinelearningmastery.com/how-to-one-hot-encode-sequence-data-in-python/)


[Sequences of Embedded Intervals](https://www.researchgate.net/publication/225245149_Computing_on_Sequences_of_Embedded_Intervals)

[Word Embedding](https://machinelearningmastery.com/use-word-embedding-layers-deep-learning-keras/)

[An Intuitive Understanding of Word ](https://www.analyticsvidhya.com/blog/2017/06/word-embeddings-count-word2veec/)

[Semantic Frame Identification with Distributed Word Representations](https://www.aclweb.org/anthology/P/P14/P14-1136.xhtml)

[word-embeddings-in-python](https://www.datascience.com/resources/notebooks/word-embeddings-in-python)