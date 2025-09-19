**Possible sources of error:**
 - Data loading
 - Architecture
 - Check if number of games/learning rate matters

**Todo:**
 - Mark iter as debug
 - Rename architectures
 - Add startup.py for stopping prints

 - Figure out why policy seems piece invariant
 - Fix reduction fpu if node is root and dirichlet noise is on
 - Clean up code
 - Add AI move visualization
 - Add chance nodes/address randomness in MCTS
 - Adjust how/how much data is used for training
 - Encoding garbage into the neural network/MCTS (Open loop MCTS)
 - Keep implementing katago strategies (read appendix)
     - Variable board sizes
     - Use monte carlo graph search
 - Finish pytorch merger, clean up merge code

 - Add better prints/remove unnecessary prints
 - Speed up code
 - Automatically remove ds store files

 - Test parameters
 - Investigate loss

**Areas of optimization:**
 - Generating move matrix
 - Fully switching to pytorch (?)
 - Load data faster

**Testing results**
 - Model 5.2: Loss weights of [1, 19/Policy Size] is siginficantly better than [1, 1]

Miscellaneous
 - With 10 layers, 16 filters is max number of filters before inference time scales
 - Bottleneck residuals were worse, with or without dropout than normal residuals (test_4 and test_5)
 - test_data_paramemeters does work



**Data and Model Versions**

Data:
1.5 - Doubled training data, removed augment data
1.6 - Increased data window length
1.7 - Switched to S2 Ruleset:
 - Added was_just_rotated to matrix
   - Policy size: (19, 25, 11) -> (19, 2, 25, 11)
 - Changed algorithm used
   - faster-but-loss -> brute-force
 - Added pieces % 7 to data
1.8 - No changes

2.0

2.2 - Changed policy size from (19, 25, 11) -> (27, 25, 11)

2.5 - Added auxiliary height and holes targets

Models:
 - 4.9 - Increased data window length
 - 5.0 - Faulty: Switched to S2 Ruleset: 
   - Created base_nn, a copy of alpha_same but uses 1.7 policy size
   - Switched networks
     - alpha_same -> base_nn
 - 5.1 - Faulty: Fixed flip_color bug, Removed policy from loss weights, turned off dirichlet alpha, playout cap randomization, and forced policy target pruning
 - 5.2 - Faulty: Readded policy to loss_weights, turned on dirichlet alpha, playout cap randomization, and forced policy target pruning
 - 5.3 - Faulty: Changed loss weights from [1, 1] to [1, 19/Policy size], changed dirichlet alpha from 0.003 to 0.0003
 - 5.4 - Faulty: Changed CPUCT to 60 and dropout to 0.4
 - 5.5 - Faulty: Changed dropout to 0.5, policy weight to 0.02, sets to train with to 2, CPUCT to 1, changed CPUCT formula

 - 5.7 - Works: Reverted back to 4.9, fixed flip color bug
 - 5.8 - Works: Changed policy size from (19, 25, 11) -> (27, 25, 11)

Tried using auxiliary height and holes targets but seemed to hurt model

 - 6.0 - Added auxiliary height and holes targets, added temperature (default 0.3) after policy pruning, changed CForcedPlayout from 2 -> 1, removed random starting moves, SETS_TO_TRAIN_WITH 10 -> 5