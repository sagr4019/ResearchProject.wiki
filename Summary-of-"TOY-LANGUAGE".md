### About the paper:

***

The paper clarifies the question of whether a static analyzer can learn from data using deep learning.
They do not use complicated "feature engineering", so they want that the neural network teach itselfs to define the "features".For that process individual neural networks are tested for efficiency. The result is that the LSTM network has the best success rate. It also shows how such a neural network can find errors for the programmer.
Another insight is, it should be shown that not only feature engineering leads to success, but deep learning in neural networks.

### What does the programming languages ​​do and what is analyzed?
***

It should be checked if program variables are defined before they are in use.
For this a "toy language" is created. The language is as simple as possible. If the variable is defined then the program is also semantically valid.
It used "feature-based" and "sequence learning" methods, which did not lead to the goal.

Then they try different "modelbased" methods like hidden Markov models (HMM), recurrent neural networks (RNN),
and long short-term memory networks (LSTM). Their results show that HMM and RNN do it a little bit better than random, while an LSTM is almost perfectly accurate. This finding is somewhat
surprising as static analysis is essentially a document classification problem and LSTMs are known
to perform poorly on such tasks.


### Build the Toy-Language:
***
- semantically correct if the variables are defined
- missing semicolons are not considered as faulty.
- Every variable is defined before it is used, because the problem is indistinguishable for a Turing language.
- the space of variable names is very restricted
- dataset contains 200,000 examples, half of which are valid programs and half of which are
  invalid programs. The invalid programs are of two forms. Half of them contain variables that have
  not been defined at all, the other half contains programs where the order of statements has been
  swapped and a variable use appears before its definition. Note that this swapping of statements
  results in documents that have the exact same bag-of-words, but different labels. Of the 200,000
  examples, we use 150,000 as the training set and 50,000 as the test set while making sure to respect
  a perfect balance between valid and invalid programs. The example generator only produces syntactically valid programs. 

A program such as “v1 = 4; return v1 + v2;”, while syntactically valid, is not well-defined since
variable v2 has not been defined. A static analyzer is a function that takes such a program as an
input and returns a Boolean value.
analyze : token sequence 7 --> Boolean

It is easy to define such a function directly, but our goal is to see whether we can learn it from examples.
To learn the static analyzer, we compile a balanced set of examples in which programs are labeled
with a single Boolean value indicating whether the program should be accepted or not.

### Neuronal Network with good results:
***

They tried to train an LSTM with cross-entropy loss and SGD. More precisely, we use the variant of SGD known
as RMSProp. In both cases we used the Keras framework with the Theano backend.

Report the programm erros:
They train the LSTM to predict the next character in the sequence, and for every
character in the sequence, the model provides the probability of observing this specific character.
The idea is that we want to look at all the variable-use in the program and if the probability of this
variable use is below a certain threshold, then we report the use as a potential source of error.
See Page 6 ff.

### Not solved problems:
***

They might consider using an RNN encoder-decoder to produce the embedding but we leave this for future
work.

It should be noted that it might be possible to improve the accuracy of the LSTM by extending it with a
differentiable data structure  but we
leave this for future work.


### References:
***
[LEARNING A STATIC ANALYZER: A CASE STUDY ON A TOY LANGUAGE](https://openreview.net/references/pdf?id=ry54RWtxx)