### sequence embedding

***

One approach to representing programming code and programs is "sequential embedding". In neural networks, data are realized in vectors or matrices. Program code is therefore stored as a matrix. These representations were sparse because the vocabularies were vast and a given word or document would be represented by a large vector comprised mostly of zero values. In order not to reserve the memory unnecessarily, it is attempted to select the vector / template size such that each field is filled with parts of program code.

In an embedding, words or program-code are represented by vectors where a vector represents the projection of the word/code into a vector space.

The position of a element of the vector within the vector space is learned from text\codelines and is based on the source that surround the word or code when it is used.

So the embedding is the position of that teached word or code in his vector space.
For word embedding two popular examples are Word2Vec and GloVe for learning methods. For programcode is python2Vec a popular embedding methode.

### steps for code embedding
1. First classify the programs. Maybe a good choise is valid or not valid. So the output of an analyzed program can be 1 or 0.
2. Next step is to integer encode each document. This means that as input the Embedding layer will have codelines of integers. 

***


### references:

***

[Hironsan Github](https://github.com/Hironsan/awesome-embedding-models)


[Sequences of Embedded Intervals](https://www.researchgate.net/publication/225245149_Computing_on_Sequences_of_Embedded_Intervals)

[Word Embedding](https://machinelearningmastery.com/use-word-embedding-layers-deep-learning-keras/)

[An Intuitive Understanding of Word ](https://www.analyticsvidhya.com/blog/2017/06/word-embeddings-count-word2veec/)

[Semantic Frame Identification with Distributed Word Representations](https://www.aclweb.org/anthology/P/P14/P14-1136.xhtml)

[word-embeddings-in-python](https://www.datascience.com/resources/notebooks/word-embeddings-in-python)