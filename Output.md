#### Output
[Examples](#examples)

Without choosing outputs, the model will run, but once the simulation is complete, there will be no feedback to the user. Therefore the user should always choose some form of output.

There are two ways the user can choose outputs:
 - By stating the desired outputs in the Output section of the  model txt file. 
 - By typing the desired outputs in the console after the simulator has finished.
The syntax for these two methods is the same. 

**Note:** `end`: the user can also use the `end` command. If used in the model file, it will end the model without allowing the user to input any desired plots or saves. If used in the console, it will end the code. 

**Note:** Plotting pauses the code: Due to a quirk of matplotlib, the package we use to plot graphs, the code will stall every time it plots something. To continue the code, the user will have to close all open plots. (If using pycharm, scientific mode might bypass this problem)

**Note:** Saving: Data is saved in xlsx (Excel) files. The file name will automatically describe the data being saved. Sometimes the file will not appear until the code has finished running.

#### Commands:
The user can use the following commands:
 - `<plot/save> neuron <data_name> <function>  {<Neurons>} {<times>}`: \
 Used to plot or save things like the voltage or firing of neurons. \
`<data_name>` should be either "voltage" or "output". \
**Special cases:**
    - `plot neuron raster raster {<Neurons>} {<times>}`: This will plot a raster plot of the firing of the specified neurons at the specified times. Note that raster plots cannot be saved (consider using `<data_name>` = output, `<function>` = raw instead)
    - `plot neuron <data_name> spec {<Neurons>} {<times>}`: 
This will plot a spectrogram/sonogram of the specified data_name, for the specified neurons over the specified times (it used the mean over all specified neurons). Note that the spectrogram cannot be saved. 

 - `<plot/save> synapse <data_name> <function> {<Neurons from>} {<Neurons to>} {<times>}`: \
This refers to all the synapses from `<Neurons from>` to `<Neurons to>`. \
`<data_name>` should be "weight". \
**Special cases:**
    - `plot synapse <data_name> spec {<Neurons from>} {<Neurons to>} {<times>}`: 
This will plot a spectrogram/sonogram of the specified data_name, for the specified synapses over the specified times (it used the mean over all specified synapses). Note that the spectrogram cannot be saved. 

 - `<plot/save> connection <data_name> <function> <connection_name> {<times>}`: \
This refers to all the synapses in the connection `<connection_name>`. \
`<data_name>` should be "weight". \
**Special cases:**
    - `plot synapse <data_name> spec <connection_name> {<times>}`: 
This will plot a spectrogram/sonogram of the specified data_name, for the specified synapses over the specified times (it used the mean over all specified synapses). Note that the spectrogram cannot be saved. 

#### Functions:
When plotting or saving data, the user must choose to apply one of several functions to the chosen data:
`<function>` =:
 - `raw`: This is the most basic function. It has no effect on the data, and can be thought of as default. Note that if you use raw for multiple neurons or synapses, you will get multiple plots, one for each neuron or synapse. 
 - `mean`: This computes the mean of all the data over all the neurons or synapses. eg: You can use this to get the "local feild potential" of a group of neurons. 
 - `psd`: This will compute the power spectral density for the data. Note that if you use psd for multiple neurons or synapses, you will get multiple plots, one for each neuron or synapse. 
 - `mean_psd`: This will compute the average power spectral density for the data (averaged over all neurons/synapses). 
 - `mean_over_time`: This will compute the average of the data for a set of neurons (independently for each neuron) over time. 
 - `sum_over_time`: This will compute the sum of the data for a set of neurons (independently for each neuron) over time. 
 - `total_sum`: This will compute the sum of the data over a set of neurons and over time, returning a single number. 
 - `total_mean`: This will compute the mean of the data over a set of neurons and over time, returning a single number. 


Note: You can find a brief introduction to power spectral density and spectrograms: [power spectral density](https://en.wikipedia.org/wiki/Spectral_density), [spectrograms](https://en.wikipedia.org/wiki/Spectrogram)


# Examples:
[Raster plots](#raster-plots)\
[Voltage and output, raw and mean](#voltage-and-output-raw-and-mean)\
[Synaptic weight, mean](#synaptic-weight-mean)\
[Voltage power spectrum](#voltage-power-spectrum)\
[Power spectrums and spectrograms](#power-spectrums-and-spectrograms)


Consider
```
Simulator_setup:
timestep 1
final_timestep 500

Model_structure:
group basic OSN 100
group basic extra 100
connect OSN_to_extra basicS {OSN} {extra} 0.9

Parameters:
edit_neurons {OSN}    time_constant 1,   sigmoid_center 0.7, sigmoid_slope 0.15
edit_neurons {extra}    time_constant 1,   sigmoid_center 0.7, sigmoid_slope 0.15
edit_connection OSN_to_extra initial_weight 0.0001,  E 70, tau1 1, tau2 4,  exite_width 9, inhib_width 20.0, exite_magnitude 1.0, inhib_magnitude 1.0, weight_change 0.0005

sniff {OSN} {50:450} 1. 8 50 10
```
## Raster plots:
We could plot a raster plot of all the neurons over all timesteps:
```
plot neuron raster raster {:} {:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_raster1.png)
However, what if we wanted only the plots for group OSN, over all time?
```
plot neuron raster raster {OSN} {:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_raster2.png)
Furthermore, what if we wanted only the plots for group OSN, but only from timestep 200 onward?
```
plot neuron raster raster {OSN} {200:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_raster3.png)


## Voltage and output, raw and mean:
Say you are trying to analyze the above example. You've seen some raster plots, but it might be valuable to look at the individual voltages involved.\
You plot voltages for all neurons over all times
```
plot neuron voltage raw {:} {:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_vol1.png)

These voltages look good, but there are far too many of them. You decide that it would be worth focusing in on only 20 neurons in OSN, and only on times after the 200th timestep. 
You plot voltages for neuron 50 to 70, after the 200th timestep. 
```
plot neuron voltage raw {50:70} {200:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_vol2.png)

Having focused in on a few neurons in OSN, you decide that it would be a good idea to get a general overview of the average voltage of neurons in OSN.
You plot mean voltage for neurons in OSN, over all time. 
```
plot neuron voltage mean {OSN} {:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_vol3.png)

Now you have an understanding of the overall voltage of OSN. You wonder if the neurons in OSN are following the voltage, as they should. You decide to compute the average output (firing) of all the neurons in OSN. 
You plot the mean output for neurons in OSN, over all time. 
```
plot neuron output mean {OSN} {:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_vol4.png)

## Synaptic weight, mean
You decide to alter your model to include some learning. \
Consider:
```
Simulator_setup:
timestep 1
final_timestep 500

Model_structure:
group basic OSN 100
group basic extra 100
connect OSN_to_extra hat {OSN} {extra} 0.9
connect OSN_to_extra_inhib hat {OSN} {extra} 0.9

Parameters:
edit_neurons {OSN}    time_constant 1,   sigmoid_center 0.7, sigmoid_slope 0.15
edit_neurons {extra}    time_constant 1,   sigmoid_center 0.7, sigmoid_slope 0.15
edit_connection OSN_to_extra initial_weight 0.0001,  E 70, tau1 1, tau2 4,  exite_width 9, inhib_width 20.0, exite_magnitude 1.0, inhib_magnitude 1.0, weight_change 0.0005
edit_connection OSN_to_extra_inhib initial_weight -0.0001,  E 70, tau1 1, tau2 4,  exite_width 9, inhib_width 20.0, exite_magnitude 1.0, inhib_magnitude 1.0, weight_change -0.0005

sniff {OSN} {50:450} 1. 8 50 10
```
You wish to see the overall effect of learning in the model. Since all synapses are from OSN to extra, you decide to plot the mean weight of all of them, over all time. 
```
plot synapse weight mean {OSN} {extra} {:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_wei1.png)

You are pleased with the output, but you realize that your model contains two different types of synapses, some excitatory, some inhibitory. You decide to plot the mean weight of these two connections separately. 
```
plot connection weight mean OSN_to_extra {:}
plot connection weight mean OSN_to_extra_inhib {:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_wei2.png)
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_wei3.png)
Seeing the results, you realize that the weights of OSN_to_extra were increasing and the weights of OSN_to_extra_inhib  were decreasing. You also notice that the sum of the weights of these two groups is equal to that in your first weight graph. 

## Voltage power spectrum
You decide to alter your model to study sniff inputs. \
Consider:
```
Simulator_setup:
timestep 1
final_timestep 500

Model_structure:
group basic OSN 100
group basic OSN2 100

Parameters:
edit_neurons {OSN}    time_constant 1,   sigmoid_center 0.7, sigmoid_slope 0.15
edit_neurons {OSN2}    time_constant 1,   sigmoid_center 0.7, sigmoid_slope 0.15

sniff {OSN} {50:450} 1. 20 50 20
sniff {OSN2} {50:450} 1. 20 150 30
sniff {OSN2} {50:450} -2. 100 125 10
```
Based on the inputs, you suspect that there are oscillations in the two groups. You decide to plot the power spectrum for all neurons in group OSN, over all time.
```
plot neuron voltage psd {OSN} {:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_psd1.png)
You notice the peaks at 20Hz (20 on the X-axis), which means the voltages of these neurons are oscillating at 20Hz. You decide to look at the average power spectrum for group OSN. 
```
plot neuron voltage mean_psd {OSN} {:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_psd2.png)

You are satisfied with your analysis of OSN and decide to move on to OSN2. You again decide to plot the power spectrum for each neuron in OSN2 over all time. 
```
plot neuron voltage psd {OSN2} {:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_psd3.png)
You notice that while most neurons have a short peak at 20Hz, some neurons also have a peak at 100Hz. To investigate further, you decide to plot the mean power spectrum of the first 50 and the second 50 neurons in OSN2 separately. 
```
plot neuron voltage mean_psd {100:150} {:}
plot neuron voltage mean_psd {150:200} {:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_psd4.png)
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_psd5.png)
You notice the peak at 100Hz is only present for the first 50 neurons, and conclude that the first 50 neuron's voltages are oscillating at 20Hz and 100Hz, but the second 50 neurons are only oscillating at 20Hz. 

## Power spectrums and spectrograms:
You decide to alter your model to study basic oscillations.\
Consider:
```
Simulator_setup:
timestep 1
final_timestep 1000

Model_structure:
group basic OSN 100

Parameters:
edit_neurons {OSN}    time_constant 1,   sigmoid_center 0.7, sigmoid_slope 0.1

sniff {OSN} {200:600} 0.6 40 40 10
sniff {OSN} {400:800} 0.6 100 60 10
```
To start you decide to take a look at the raster plot of all the neurons. 
```
plot neuron raster raster {:} {:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_spe1.png)

You notice the oscillations in the raster plot, and decide to study them further by plotting the mean power spectrum of all neurons.
```
plot neuron output mean_psd {:} {:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_spe2.png)

You notice the peaks at 40Hz and 100Hz, and now know that those frequencies compose the signal. You notice that in the raster plot, the two frequencies are present at different times. To get a better understanding of how the frequency changes with time, you decide to plot a spectrogram of all neurons (averaged). 
```
plot neuron output spec {:} {:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_spe3.png)

The spectrogram shows you that the 40Hz signal starts before the 100Hz signal starts, and that to 40Hz signal ends before the 100Hz signal ends. In the raster plot, you notice that the two frequencies are targeting different groups of neurons. To isolate one of these groups, you decide to plot a spectrogram of neurons 50 onward. 
```
plot neuron output spec {50:} {:}
```
![Image not found](https://github.com/KyrusMama/CPSim/wiki/Images/example_out_spe4.png)
You notice from the spectrogram that neurons 50 onward do not contain the 40Hz signal, only the 100Hz signal. 
