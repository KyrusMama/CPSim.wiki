All models are built, edited and saved in txt files. 
These txt files are broken up into four sections:
 1. [**Simulator_setup:**](https://github.com/KyrusMama/CPSim/wiki/Simulator-setup) \
 Used to define general model details, like how long the simulation should run for, etc. 
 2. [**Model_structure:**](https://github.com/KyrusMama/CPSim/wiki/Model-structure) \
 Used to build all neurons and synapses in the model.
 3. [**Parameters:**](https://github.com/KyrusMama/CPSim/wiki/Parameters) \
 Used to edit parameter values for all neurons and synapses. Also used to define any external stimuli. 
 4. [**Output:**](https://github.com/KyrusMama/CPSim/wiki/Output) \
 Used to declare what the output of the model should be. For example, what data should the model plot or save.

The general layout should therefore look as follows:
```
Simulator_setup:
timestep 1
<Include general model details here. 
eg: how long the model will run for, should the model be saved, etc.>

Model_structure:
<Build all neurons and synapses here>

Parameters:
<Edit model parameters here. 
This includes the parameters for neurons and synapses, as well as external inputs>

Output:
<choose any saves or plots here>
```

**Comment lines:** To denote any line in the model as a comment line (a line that is not used), the first character in that line must be a `#`.
```
# This is a comment line
```

