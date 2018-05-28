### General

***


A Boltzmann machine is a stochastic artificial neural network developed by Geoffrey Hinton and Terrence J. Sejnowski in 1985. The name of these networks is named by the method of Bolzmann distribution, which is known from the statics. 
In the neural networks of this kind with different limitations, also called restrictions, the learning process can be simplified by certain settings. The Bolzmann machine is based on the [Hopfield Network](http://www.doc.ic.ac.uk/~ae/papers/Hopfield-networks-15.pdf) and is defined by an energy level.

The Hopfield networks only accept binary values ​​and can be analyzed stochastically.




### Operation
***
The calculation is like other neural networks, where the state of the neurons can only be 0 or 1 and the restrictions apply that no neuron may be connected to itself and all connections are symmetrical. This means that the weights can be represented in the form of a symmetrical matrix.




### Restricted Boltzmann Maschine
***
The properties of RBMs are that the visible and invisible (hidden) neurons are not connected within the layer, but are completely connected to the other layer.

Netflix uses an RBM for collaborative filtering. The user behavior is analyzed by this network and proposed certain films and series. In doing so, the interests of individuals are taken into an account. This type of filter can also be used in other analyzes for data mining.

### References:

***

[Bolzmann Wikipedia](https://en.wikipedia.org/wiki/Boltzmann_machine)
[Spektrum](https://www.spektrum.de/lexikon/neurowissenschaft/boltzmann-maschine/1631)
[FH Regensburg](http://fbim.fh-regensburg.de/~saj39122/vhb/NN-Script/script/gen/k020705.html)
[Netflix Filter](http://www.cs.toronto.edu/~fritz/absps/netflix.pdf)