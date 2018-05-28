### sequence embedding

***

One approach to representing programming code and programs is "sequential embedding". In neural networks, data are realized in vectors or matrices. Program code is therefore stored as a "string" in a matrix. In order not to reserve the memory unnecessarily, it is attempted to select the vector / template size such that each field is filled with parts of program code.

For the analysis of texts the "sliding Windows" technique can be used. The window is applied to a text area and the words are counted. The same is used for program code.
![Word Counting](http://fs5.directupload.net/images/180528/lfpa2tbi.png)

sentences in that area:
i like dogs; i like pizza; i like cars

![Programdetails](http://fs5.directupload.net/images/180528/v4xtx3ut.png)


The selected data can be seen as a projection of a vector space. From this vector space results the context and possible program sequences. The field that has been selected will be surrounded by matching operations or code characters and can be used to compile possible functioning programs.


### references:

***
[Sequences of Embedded Intervals](https://www.researchgate.net/publication/225245149_Computing_on_Sequences_of_Embedded_Intervals)

[Word Embedding](https://machinelearningmastery.com/use-word-embedding-layers-deep-learning-keras/)

[An Intuitive Understanding of Word ](https://www.analyticsvidhya.com/blog/2017/06/word-embeddings-count-word2veec/)

[Semantic Frame Identification with Distributed Word Representations](https://www.aclweb.org/anthology/P/P14/P14-1136.xhtml)

[word-embeddings-in-python](https://www.datascience.com/resources/notebooks/word-embeddings-in-python)