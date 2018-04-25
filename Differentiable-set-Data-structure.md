# Differentiable set Data structure
## General
The models used for neuronal networks (e.g. Googles '[inception model](http://joelouismarino.github.io/images/blog_images/blog_googlenet_keras/googlenet_components.png)' and [VGG-derived nets](http://cvlab.postech.ac.kr/research/deconvnet/images/overall.png)) needs very complicated and non-sequential structures. So for these networks we need differentiable data structures (like we see in the example)

## Example
The following examples were defined in the "Differentiable Data Structures (and POMDPs)"[1] Presentation and shows how a differential data structure for a contonious stack works.

### Classic Stack example
The data structure for a stack is the following:
* **Push** element 'a1' to the top of the stack 
* **Push** a second element 'a2' to the new top of the stack (now 'a2' is on top)
* Any following elements will be pushed to the top
* To Remove Elements we **pop** them from the top of the stack
  
  
### Continious Stack example
Here we add weight to the elements
* **Push** element 'a1' with a weight of '0.8' to the top of the stack
* We can **pop** '0.1' from the stack (now 'a1' has '0.7' left)
* Let's push a second element ('a2') with a weight of '0.5' to the stack
* if we pop more than '0.5' (e.g. '0.9') the elements below this element gets involved.
* so if we pop '0.9' the weight of 'a2' is '0' and gets removed (0.5 - 0.5, 0.4 remains) and the weight of 'a1' ist just '0.3' (0.7 - 0.4)
* 

# References

[1] http://cbl.eng.cam.ac.uk/pub/Intranet/MLG/ReadingGroup/2016_MLG_diff_data_structures.pdf

[2] https://pseudoprofound.wordpress.com/2016/08/03/differentiable-programming/

[3] http://papers.nips.cc/paper/5648-learning-to-transduce-with-unbounded-memory.pdf

[4] https://en.wikipedia.org/wiki/Differentiable_neural_computer