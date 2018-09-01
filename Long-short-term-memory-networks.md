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
In a CNN LSTM a filter kernel is used for the convolution of the function values ​​or vectors ([For more details ](https://github.com/sagr4019/ResearchProject/wiki/Convolutional-kernel)). Like the implementation of the standard convolutional network, the filter kernel is multiplied by the input values ​​to manipulate the input value. It can be determined via the filter kernel, whether the new input value is a maximum, an average or a minimum input value. The Convolutional LSTM is mostly used to deal with picture data. [For more details see our CNN article](https://github.com/sagr4019/ResearchProject/wiki/Convolutional-neural-network)

## Other Variants of the LSTM

The input of every time step are X the current input, H is the previous hidden state and C are the previous memory state.
So the output from the LSTM cell H and C becomes the new current state.
In a LSTM cell are the following components:

* Forget Gate “f” ( a neural network with sigmoid)
* Candidate layer “C`"(a NN with Tanh)
* Input Gate “I” ( a NN with sigmoid )
* Output Gate “O”( a NN with sigmoid)
* Hidden state “H” ( a vector )
* Memory state “C” ( a vector)
* and time step "t"

So in this picture you can guess that the gates are single layered neural networks with the Sigmoid activation function. Only the candidate layer is using activation function the "tanh" function.

![LSTM ](http://fs1.directupload.net/images/180815/d3mn7hb8.png)

The gates first take the input vector U and previous hidden state W and link them. After this they apply the activation function. The outputs of the gate are vectors. The Sigmoid function generate values between 0 and 1 and tanh between -1 and 1. So there is generated four vectors for the gates every time step.

The innovation in LSTM Networks is that gate C declares the "Memory" of network and is able to store states. C(t) is the c state at every time step.

![LSTM Step-by-Step](http://fs1.directupload.net/images/180815/txlito3s.jpg)
_CNN Long Short-Term Memory Networks by Jason Brownlee on August 21, 2017 in Long Short-Term Memory Networks_

At last the LSTM cell calculates the outputs. The outputs belong to cell state C(t) and is a filtered state. The current hidden state H(t) is a calculation of Tanh and C(t) cell state. Then its going to be multiplicated with our output of gate O element-wisely.

## Calculation Parts

For the calculation of the single values ​​elementary tools of mathematics are used. Therefore, the individual values ​​of a vector are added or multiplied element by element.

### Gating with Sigmoid-Function
![sigmoid](http://fs1.directupload.net/images/180828/xavmz8hn.png)

The Sigmoid-Function is a activation function often used by neural networks. For more details see [here](https://github.com/sagr4019/ResearchProject/wiki/Activation-functions).

### Element-wise multiplication
![multi](http://fs5.directupload.net/images/180828/dsmhrbui.png)

Same like Element-wise addition

## Sources
* [Understanding LSTM Networks](http://colah.github.io/posts/2015-08-Understanding-LSTMs/)
* [DeepNLP — LSTM (Long Short Term Memory) Networks with Math](https://medium.com/deep-math-machine-learning-ai/chapter-10-1-deepnlp-lstm-long-short-term-memory-networks-with-math-21477f8e4235)
* [Understanding LSTM Networks](http://colah.github.io/posts/2015-08-Understanding-LSTMs/)
* [Long short-term memory](https://en.wikipedia.org/wiki/Long_short-term_memory)