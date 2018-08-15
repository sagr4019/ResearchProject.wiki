# Long short-term memory networks (LSTM)

## General
Long short-term memory (LSTM) networks, are neural networks that contain layers of LSTM cells. LSTM networks are improved recurrent neural networks (RNN). They are used on sequential data, which contains dependencies between data elements. RNNs cannot connect information between larger gaps and therefore fail to learn long term dependencies. For this task LSTM networks can be employed. For example they can be used for speech recognition, text generation or image captioning.

## General implementation
LSTM networks contain LSTM layers, which consist of LSTM cells. LSTM cells receive the input for the current step, the output of the previous step and a cell state. Based on these they calculate their output. The cell state is used to save information. Based on their input and the previous output they decide, which information to remove from the cell state and then which new information to add to the cell state. Based on the new cell state the output for the current step is calculated.

## Variants
* LSTM with a forget gate (Information is only added if information is removed from cell state.)
* Peephole LSTM (Cell state is taken into consideration when deciding to remove or add information.) 
* Convolutional LSTM
* Gated Recurrent Unit (Simplified LSTM layers)

## Convolutional LSTM
In a CNN LSTM a filter kernel is used for the convolution of the function values ​​or vectors ([For more details ](https://github.com/sagr4019/ResearchProject/wiki/Convolutional-kernel)). Like the implementation of the standard convolutional network, the filter kernel is multiplied by the input values ​​to manipulate the input value. It can be determined via the filter kernel, whether the new input value is a maximum, average or a minimum input value. The Convolutional LSTM is mostly used to deal with picture data.[For more details see our CNN article](https://github.com/sagr4019/ResearchProject/wiki/Convolutional-neural-network)

## Other Variants of the LSTM

The input of every time step are X the current input, H is the previous hidden state and C are the previous memory state.
So the output from the LSTM cell are H and C but then it change to the current state.
In a LSTM cell are the following components:

* Forget Gate “f” ( a neural network with sigmoid)
* Candidate layer “C`"(a NN with Tanh)
* Input Gate “I” ( a NN with sigmoid )
* Output Gate “O”( a NN with sigmoid)
* Hidden state “H” ( a vector )
* Memory state “C” ( a vector)
* and time step "t"

So in this picture you can guess that the gates are single layered neural networks with the Sigmoid activation function. Only the candidate layer uses as activation function the tanh function.

![LSTM ](http://fs1.directupload.net/images/180815/d3mn7hb8.png)

 First the gates take the input vector U and the previous hidden state W
The gates first take the input vector U and previous hidden state W then link them. After this they apply the activation function. The outputs of the gate are vectors. Sigmoid generate values between 0 and 1 and tanh between -1 and 1. So there is generated four vectors for the goals every time step.

The novelty in the LSTM Network is that C is the "Memory" oft the network and can store states. Ct is then the c state at every time step.

![LSTM Step-by-Step](http://fs1.directupload.net/images/180815/temp/txlito3s.jpg)
_CNN Long Short-Term Memory Networks by Jason Brownlee on August 21, 2017 in Long Short-Term Memory Networks_

In the last step of the the LSTM cell it has to calculate the outputs. The outputs belong to the cell state Ct and is a filtered state. The current hidden state Ht is a calculation of Tanh and the Ct cell state. That will be element wise multiplicated with our output gate O.

## Sources
* [DeepNLP — LSTM (Long Short Term Memory) Networks with Math](https://medium.com/deep-math-machine-learning-ai/chapter-10-1-deepnlp-lstm-long-short-term-memory-networks-with-math-21477f8e4235)
* [Understanding LSTM Networks](http://colah.github.io/posts/2015-08-Understanding-LSTMs/)
* [Long short-term memory](https://en.wikipedia.org/wiki/Long_short-term_memory)