# Synapse Types and Parameters
As of now, the model supports four types of synapses. 

## basicS - Basic firing synapse

##### Parameters:
`E`, `tau1`, `tau2`, `initial_weight`, `weight_change`, `gmax`, `relevant_spike_no`, `sniff_cycle_period`

 - The 'g' function: This function allows the output of a synapse to be more gradual. When the presynaptic neuron fires, the synapse will increase its effect based of the number of time steps between the firing and the current time. This graph is included below, and depends on two parameters:
    - `tau1`, `tau2`: these two parameters are interchangeable. They should both be greater or equal to zero, but they should not have the same value (`tau1` should never equal `tau2`). Higher tau values increase the duration of the synapse's effect, and the higher the difference between the two tau values is, the closer the peak will be to 0. \
In this example `tau1`=3, `tau2=4`

[Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/g_graph.png)\
You can study the effect of the tau values on the g graph [here](https://www.desmos.com/calculator/31v44qz0ae)
