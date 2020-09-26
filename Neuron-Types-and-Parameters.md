# Neuron Types and Parameters:

As of now the model supports three types of neurons:

### basic - Standard Leaky integrate and fire neurons. 
These neurons are the ones should probably be using the most often.

Parameters: `time_constant`, `sigmoid_center`, `sigmoid_slope`\
 - `time_constant`: The time constant affects how rapidly the neuron's voltage will change. This change can either be the leak, or the change resulting from another neuron synapsed onto this neuron. Note that this does not effect external stimuli.  
    - Leak: they have a fixed resting voltage set to 0. The voltage of an isolated neuron will gradually return to 0 over time. 
 - Probabilistic firing: These neurons have a probability of firing, which is determined by their voltage as well as by the two parameters:
    - `sigmoid_center`: If the voltage of the neuron is equal to the sigmoid_center, the neuron has a 50% chance of firing. It can be thought of as the firing threshold. 
    - `sigmoid_slope`: Determines how random neuron firing is. The higher the sigmoid_slope, the more random the firing. When the sigmoid_slope is 0, the neuron will always fire if and only if its voltage is above the sigmoid_center. 