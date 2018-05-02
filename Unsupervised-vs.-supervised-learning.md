# Unsupervised vs. supervised learning

## General
Both, supervised and unsupervised learning, are part of machine learning.

## Supervised learning
Supervised learning is a method for machine learning, which uses labeled data (i.e. For every entry in our dataset there is an input **and** an output value). The advantage of the supervised learning is, that the machine learns a model with our dataset and a training. Typically the supervised learning is used in "classification" and "regression".


## Unsupervised learning
Unsupervised learning uses "unlabeled" data. The machine tries to find pattern in the input values. 

### Cluster analysis
Cluster analysis means to group the data according to similarities.

As an example. There is a basket with different fruits (apples, oranges, strawberries) as our dataset. You take one fruit an analyse. For now every fruit that is similar to the first fruit, we add it to the first one. For every other fruit we get a new basket, store the information about it and add similar fruits to their basket.


### Compression
Another usecase is the compression of datas.

E.g. we have a dataset and each data in this has 50.000 attributes (way too many - and we don't even need every attribute for our training). So the machine tries to remove as much attributes as possible. As little inofrmation as possible should be lost to represent our dataset.

One example is the "Principal component analysis".


# References

https://en.wikipedia.org/wiki/Supervised_learning

https://en.wikipedia.org/wiki/Unsupervised_learning

http://oliviaklose.azurewebsites.net/machine-learning-2-supervised-versus-unsupervised-learning/