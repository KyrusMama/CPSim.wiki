# NOTE THAT THIS IS A WORK IN PROGRESS AND MAY CONTAIN BUGS:
# Save States:

Have you ever played a video game, and then saved the game so that you can come back to it later? This simulator allows you to do something similar with the models you build. 

After a simulation is complete, it is possible to save the final state of that simulation, so the user can run further tests on the same model without having to rerun the model from scratch. \
For example, if the user runs a complicated learning model for 10,000 which takes several minutes to run, and then the user wants to test the model to check if the learning was performed correctly, the user can save the model's state at the 10,000th time step. This will allow the user to load the model after it has undergone learning (at the 10,000th timestep), so the user will not have repeat the learning and waste time.  

## How to save:
The save commands must be entered in the [Simulator Setup](https://github.com/KyrusMama/CPSim/wiki/Simulator-Setup) section of the model. 

To perform the save, the user needs to choose a name which the save will be built under. They then must use the `save_directory <str>` command with that name. 
### Example:
Lets save this example as `learning_complete`
```
Simulator_setup:
timestep 1
final_timestep 10000

save_directory learning_complete
```
If the `save_directory <str>` command is not included, the model will not save. 

Now that the model has been saved, let's go over how to load it. 

## How to load:
To load a model, the user must have previously saved a model. Say the user saved the model under the name `learning_complete`. To run the saved model, the user will have to run the file `learning_complete/state.txt` (on mac) (or `learning_complete\state.txt` on Windows)

The user can access the file `learning_complete/state.txt` and make changes. For example, the user can add external stimuli, choose new things to plot, etc. 

### Extra info:
Note that near the top of the new `learning_complete/state.txt` file the user will see
```
load_directory learning_complete
keep_loaded_data 0
```
These commands access the `data.npz` file within `learning_complete`, and use it to restore the save to its previous state. These commands must remain in the txt file for the load to work correctly. Furthermore, `data.npz` must remain within `learning_complete`. 

The `state.txt` file can be moved out of the directory, renamed, etc. 