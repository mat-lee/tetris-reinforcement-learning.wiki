# AlphaZero Tetris — Notes
 
---

## ⚠️ Possible Sources of Error
- Data loading
- Architecture
- Number of games / learning rate effects

---

## ✅ Todo
- Consider hashing small board chunks to find possible moves
- Batch Games
- Test pytorch vs keras
- Determine how to scale models effectively on my macbook
- Examine policy (lab)
  - Figure out why policy seems piece-invariant<br><br>
- Mark `iter` as debug
- Rename architectures
- Compare tensorflow/pytorch
- Add startup.py for prints 
- Elo system <br><br>
- Investigate FPU
- Clean up code
- Add AI move visualization
- Add chance nodes for garbage and queues / address randomness in MCTS
- Adjust how and how much data is used for training
- Avoid encoding garbage into the neural network / MCTS (open-loop MCTS)
- Keep implementing KataGo strategies (read appendix)
  - Variable board sizes  
  - Use Monte Carlo graph search<br><br>
- Add better prints / remove unnecessary prints
- Speed up code
- Automatically remove `.DS_Store` files
- Test parameters
- Investigate loss<br><br>
- Make website to play against bot
  - Add difficulty level

---

## ⚡ Areas of Optimization
- Generating move matrix
- Fully switching to PyTorch (?)
- Load data faster

---

## 🧪 Testing Results
- **Model 5.2** — Loss weights of `[1, 19 / Policy Size]` are significantly better than `[1, 1]`

---

## 📌 Miscellaneous Notes
- With 10 layers, 16 filters is the max number of filters before inference time scales badly
- Bottleneck residuals were worse (with or without dropout) than normal residuals  
  (see `test_4` and `test_5`)
- `test_data_parameters` works

---

## 📂 Data and Model Versions

### 📁 Data
- **1.5** — Doubled training data, removed augment data  
- **1.6** — Increased data window length  
- **1.7** — Switched to S2 Ruleset  
  - Added `was_just_rotated` to matrix  
    - Policy size: `(19, 25, 11)` → `(19, 2, 25, 11)`  
  - Changed algorithm used  
    - `faster-but-loss` → `brute-force`  
  - Added `pieces % 7` to data  
- **1.8** — No changes  
- **2.0**
- **2.2** — Changed policy size from `(19, 25, 11)` → `(27, 25, 11)`  
- **2.5** — Tested the model to make sure it works
- **2.6** - Temperature 0.0 -> 0.1, CForcedPlayout 2 -> 1, DIRICHLET_ALPHA 0.02 -> 0.05, SETS_TO_TRAIN_WITH 10 -> 5
- **2.7** Fixed Fpu logic and set FpuValue to 0.1

---

### 🤖 Models
- **4.9** — Increased data window length  
- **5.0 (Faulty)** — Switched to S2 Ruleset  
  - Created `base_nn`, a copy of `alpha_same` but uses 1.7 policy size  
  - Switched networks: `alpha_same` → `base_nn`
- **5.1 (Faulty)** — Fixed `flip_color` bug, removed policy from loss weights, turned off Dirichlet alpha, playout cap randomization, and forced policy target pruning
- **5.2 (Faulty)** — Re-added policy to loss weights, turned on Dirichlet alpha, playout cap randomization, and forced policy target pruning
- **5.3 (Faulty)** — Changed loss weights `[1, 1]` → `[1, 19/Policy size]`, changed Dirichlet alpha `0.003` → `0.0003`
- **5.4 (Faulty)** — Changed `CPUCT` to `60` and dropout to `0.4`
- **5.5 (Faulty)** — Changed dropout to `0.5`, policy weight to `0.02`, sets to train with to `2`, `CPUCT` to `1`, changed `CPUCT` formula
- **5.7 (Works)** — Reverted back to `4.9`, fixed `flip_color` bug
- **5.8 (Works)** — Changed policy size `(19, 25, 11)` → `(27, 25, 11)`

**Note:** Tried using auxiliary height and holes targets, but they seemed to hurt model performance.
- (Faulty) Added auxiliary height and holes targets, added temperature (default `0.3`) after policy pruning, changed `CForcedPlayout` from `2` → `1`, removed random starting moves, `SETS_TO_TRAIN_WITH` `10` → `5`

- **6.0** Fixed Fpu logic and set FpuValue to 0.1

----

- **Data V2.7 -> V3.0** | **Model V7.0**
  - `max_iter`: `160` → `400`
  - `DIRICHLET_ALPHA`: `0.05` → `0.1`
  - `use_forced_playouts_and_policy_target_pruning`: `True` → `False`
  - Updated model from `alphasame` to `auxresnet`
  - Fixed garbage logic
  - Updated board size from `26 x 10` to `40 x 10`
  - Updated policy shape from `(27, 25, 11)` to `(27, 40, 10)`
  - Added auxiliary targets: `board height` and `holes`