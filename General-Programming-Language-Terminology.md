# General Programming Language Terminology

***

## De Bruijn indices

De Bruijn indices describe a uniform method to abstract names of variables.
The variable names are replaced by numbers. The numbers are composed of the distance between the declaration and the occurrence of a variable.

Example:

``` λx. λy. λz. x z (y z) =>  λ λ λ 3 1 (2 1) ```

λ stands for a variable declaration i.e. λx is a declaration of the variable x.
The indices start with a number > 0


### references 
[en.wikipedia.org](https://en.wikipedia.org/wiki/De_Bruijn_index)

### related work
[An-ML-Implementation-of-the-Lambda-Calculus](https://github.com/computationclub/computationclub.github.io/wiki/Types-and-Programming-Languages-Chapters-6-&-7-An-ML-Implementation-of-the-Lambda-Calculus)

[ttic.uchicago.edu](http://ttic.uchicago.edu/~pl/classes/CMSC336-Winter08/lectures/lec4.pdf)