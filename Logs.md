**Possible sources of error:**
 - Data loading
 - Architecture
 - Check if number of games/learning rate matters

**Todo:**
 - Complete tetr.io season 2 code
 - Investigate loss
 - Fix undo when human is 
 - Fix reduction fpu if node is root and dirichlet noise is on
 - Clean up code
 - To main, add switch boards and visualize AI moves
 - Add chance nodes/address randomness in MCTS
 - Finish pytorch merger, clean up merge code
 - Encoding garbage into the neural network/MCTS (Open loop MCTS)
 - Keep implementing katago strategies (read appendix)
     - Variable board sizes
     - Use monte carlo graph search
 - Update model architecture
 - Adjust how/how much data is used for training
 - Test parameters
 - Stop tensorflow prints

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






Testing commits normally without flip color and with data augmentation:
 - Broken: 
   - Mar 14: 1eca07c1de7f090f07b3b2ef81d2dd1491848554

 - Definitively works:
   - Dec 19: 25463d4400aaff8cc78714e3471c6c9ed670a95a
   - Oct 3: 46e36212800080086fd14aea4312d34ace181ce2
   - Aug 14: 213dba1ec8b1b07504ed4bbb12efc5d8aceb2d9c

 - Looking at:








Old testing results; old tests were performed inconsistently and less meticulously
----------------------------------

Commits:
Flip color didn't work, so in every commit I am commenting out flip_color = not flip_color, keeping it false

   - Dec 10: 25463d4400aaff8cc78714e3471c6c9ed670a95a
   - Oct 26: ef632932e1778822fabf4f9f704a4c83eef53a82
   - Oct 15: 55dfcd98ba948b77b48c693fc1647ed2c421ad6a (Completely broken)
   - Oct 15: 40411ec86aaa3bf309e9092a4f059b6b8299fcec
   - Oct 9: b55a903014e37d467ab857fbcc7d7ef88067cda1 (Completely broken <- thought was broken <- thought worked)
   - Oct 4: f81f03238b3d4a912ced6d6ff048a885544e3e78 (Completely Broken)

   - Oct 4: 9b449fcc2d8aef1d6eadac20d02be19bb6d873c1 (Definitely broken??? x2 <- Definitely works)
   - Oct 3: 46e36212800080086fd14aea4312d34ace181ce2 (Definitely works)
   - Oct 1: 4d450b57336a383bd2ee9bc484336fe5ac39a1c3 (Definitely works x2 <- thought was broken <- thought worked)
   - Sep 30: 3a20ce2c290dec97a3b71a6691c9084b916f0b4e (Works x2)
   - Sep 29: b55d15e99c52dd380d3fcf1d5df03a527ba6c5bb (Definitely works x2)
 - Looking at:


The source of error: 
46e36212800080086fd14aea4312d34ace181ce2 works
9b449fcc2d8aef1d6eadac20d02be19bb6d873c1 doesn't work

However, on 46e36212800080086fd14aea4312d34ace181ce2, augment data only works on True

Commits with augment data as false (and flip_color commented out):
 - 46e36212800080086fd14aea4312d34ace181ce2 (broken)
 - b55d15e99c52dd380d3fcf1d5df03a527ba6c5bb (broken)

 - f0d7064f699749a1758e1b3d639681acc9d6ab2a (works)
 - 213dba1ec8b1b07504ed4bbb12efc5d8aceb2d9c (works) 

Looking at: c2d3bf88aa106b14d0e98a48e7d2da373fff5041 (could be working slowly, could be broken)

 - 9b449fcc2d8aef1d6eadac20d02be19bb6d873c1 (fully broken)
 - 46e36212800080086fd14aea4312d34ace181ce2 (fully broken)
 - 4d450b57336a383bd2ee9bc484336fe5ac39a1c3 (fully broken)
 
 - b55d15e99c52dd380d3fcf1d5df03a527ba6c5bb (works i think)

TESTING COMMITS WITH SHORTER MAX_ITER AND GAMES:
 - Broken:
   - Oct 1: 4d450b57336a383bd2ee9bc484336fe5ac39a1c3
   - Sep 29: f0d7064f699749a1758e1b3d639681acc9d6ab2a (This makes no sense it should work)
 - Works:
   -
 - Looking at: f0d7064f699749a1758e1b3d639681acc9d6ab2a