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

## Sources
* [DeepNLP — LSTM (Long Short Term Memory) Networks with Math](https://medium.com/deep-math-machine-learning-ai/chapter-10-1-deepnlp-lstm-long-short-term-memory-networks-with-math-21477f8e4235)
* [Understanding LSTM Networks](http://colah.github.io/posts/2015-08-Understanding-LSTMs/)
* [Long short-term memory](https://en.wikipedia.org/wiki/Long_short-term_memory)