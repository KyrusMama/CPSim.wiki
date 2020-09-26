# Synapse Types and Parameters
As of now, the model supports four types of synapses. 

## basicS - Basic firing synapse

##### Parameters:
`E`, `tau1`, `tau2`, `relevant_spike_no`, `initial_weight`, `weight_change`, `sniff_cycle_period`

 - The 'g' function: This function allows the output of a synapse to be more gradual. When the presynaptic neuron fires, the synapse will change its effect based of the number of time steps between the firing and the current time. This graph of the synapses' strength vs time from a spike is included below, and depends on two parameters:
    - `tau1`, `tau2`: these two parameters are interchangeable. They should both be greater or equal to zero, but they should not have the same value (`tau1` should never equal `tau2`). Higher tau values increase the duration of the synapse's effect, and the higher the difference between the two tau values is, the closer the peak will be to 0. 
In this example `tau1`=3, `tau2`=4

![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/g_graph.png)

You can study the effect of the tau values on the g graph [here](https://www.desmos.com/calculator/31v44qz0ae)
 - `relevant_spike_no`: This parameter determines how many spikes are used to compute g (it calculates g values for each presynaptic spike independently, and adds the results)
 - `E`: This parameter represents the Nernst potential. This synapse will attempt to **pull** the postsynaptic neuron's voltage towards this potential. If this value is negative, the synapse will be inhibitory (if the weight is positive). This is the preferred method of making a synapse inhibitory. 
 - `initial_weight`: This is the weight of the synapse at the beginning of the model. If there is no learning, it will remain the weight permanently. The higher the weight of the synapse, the more of an effect it will have. If the weight is negative, the synapse will be inhibitory (if `E` is positive). 
    - Note that a negative weight will attempt to **push** the the postsynaptic neuron's voltage away from `E` (the synapse will get stronger the further apart they get). 

##### Learning rule:
These synapses have a simple learning rule. Their synaptic weight will change in proportion to `(number of 
recent presynaptic spikes)x(number of recent postsynaptic spikes)`
 - `sniff_cycle_period`: This parameter is equal to the number of time steps which are considered "recent" as mentioned above.
 - `weight_change`: This parameter represents the rate of learning. The higher it is, the faster the synapse's weight will change. If the weight_change is negative, the learning rule will decrease the weight instead of increasing it. 

###### Default values:
 - `E`: 70.0
 - `tau1`: 1.0
 - `tau2`: 2.0
 - `initial_weight`: 1.0
 - `weight_change`: 0.0
 - `relevant_spike_no`: 20
 - `sniff_cycle_period`: 100

## STDPS - Basic firing synapse with Spike timing dependent plasticity

##### Parameters:
`E`, `tau1`, `tau2`, `relevant_spike_no`, `initial_weight`, `weight_change`, `STDP_slope`, `STDP_amplitude`

The parameters `E`, `tau1`, `tau2`, `relevant_spike_no`, `initial_weight` are the same as for the [basic synapse](https://github.com/KyrusMama/CPSim/wiki/Synapse-Types-and-Parameters#basics---basic-firing-synapse)

##### Learning rule:
These synapses use spike timing dependent plasticity. In summary, If the presynaptic neuron fires before the postsynaptic neuron, the weight increases. But, If the presynaptic neuron fires after the postsynaptic neuron, the weight decreases. This increase or decrease is inversely proportional to the magnitude of the time between the presynaptic firing and the postsynaptic firing. \
More information can be found [here](https://en.wikipedia.org/wiki/Spike-timing-dependent_plasticity).
 - `STDP_slope`: This parameter determines how quickly the strength of the weight change drops off as the presynaptic firing and the postsynaptic firing get further away from one another. 
 - `STDP_amplitude`: The strength of the learning. Similar to weight_change. 
 - `weight_change`: This parameter represents the rate of learning. The higher it is, the faster the synapse's weight will change. If the weight_change is negative, the learning rule will decrease the weight instead of increasing it. 

###### Default values:
 - `E`: 70.0
 - `tau1`: 1.0
 - `tau2`: 2.0
 - `initial_weight`: 1.0
 - `relevant_spike_no`: 20
 - `weight_change`: 0.0
 - `STDP_slope`: 20
 - `STDP_amplitude`: 0.0001


## hat - Basic firing synapse with a "hat" shaped hebbian learning rule. 

##### Parameters:
`E`, `tau1`, `tau2`, `relevant_spike_no`, `initial_weight`, `weight_change`, `exite_width`, `inhib_width`, `exite_magnitude`, `inhib_magnitude`

The parameters `E`, `tau1`, `tau2`, `relevant_spike_no`, `initial_weight` are the same as for the [basic synapse](https://github.com/KyrusMama/CPSim/wiki/Synapse-Types-and-Parameters#basics---basic-firing-synapse)

##### Learning rule:
These synapses use Hebbian learning - "neurons that fire together wire together". If the presynaptic and postsynaptic neuron fire near each other, the weight is increased, and if they fire apart from one another, the weight is decreased. \
More information can be found [here](https://en.wikipedia.org/wiki/Spike-timing-dependent_plasticity).
 - `exite_width`, `inhib_width`: These parameters correspond to the width of excitation and inhibition respectively. 
 - `exite_magnitude`, `inhib_magnitude`: These parameters correspond to the strength of excitation and inhibition respectively. (note that both should be positive)
 - `weight_change`: This parameter represents the rate of learning. The higher it is, the faster the synapse's weight will change. If the weight_change is negative, the learning rule will decrease the weight instead of increasing it. 

A graph where you can try different parameter values can be found [here](https://www.desmos.com/calculator/z0cqxlrq4x)

###### Default values:
 - `E`: 70.0
 - `tau1`: 1.0
 - `tau2`: 2.0
 - `initial_weight`: 1.0
 - `relevant_spike_no`: 20
 - `weight_change`: 0.0
 - `STDP_slope`: 20
 - `STDP_amplitude`: 0.0001
