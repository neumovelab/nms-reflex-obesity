# Predictive Neuromechanical Simulations Identify Knee Load Regulation as a Candidate Mechanism for Gait Adaptations in obesity

This repository contains the MATLAB/Simulink simulation framework, controller implementation, and optimized parameter sets used in Choi, Ton, Gill, and Song, “Predictive Neuromechanical Simulations Identify Knee Load Regulation as a Candidate Mechanism for Gait Adaptations in obesity.”

[Video demonstration of simulated locomotion results](https://www.youtube.com/watch?v=igrNXhbCZ6Q)

---

## Neuromechanical model

* Reflex controller: Song S & Geyer H (2015). A neural circuitry that emphasizes spinal feedback generates diverse behaviours of human locomotion. *J Physiol* 593, 3493–3511.
* Two body models are simulated:
    * **Baseline**: 1.8 m, 80 kg.
    * **Obese**: 1.8 m, 140 kg, with muscle strength (maximum isometric force) increased by 24%.

---

## Abstract

Understanding the mechanisms underlying gait adaptations in individuals with obesity may clarify
how these adaptations affect mobility and musculoskeletal loading. We used predictive neuromechan ical simulations to examine how obesity-related musculoskeletal changes and movement objectives interact to produce these adaptations. A baseline non-obese model (1.8 m, 80 kg) was modified to represent obesity (1.8 m, 140 kg) by incorporating changes in segment mass distribution and muscle strength. Control parameters were optimized to generate stable walking using an objective function with weighted terms for muscle effort and knee loading. The weights were selected to match published early-stance knee kinematics, and other outcomes were then predicted across walking speeds. The baseline model best matched reference knee kinematics using muscle effort alone, whereas the modified
model best matched reference knee kinematics with a combined objective penalizing both muscle effort and knee loading. This formulation reproduced reduced early-stance knee flexion (peak flexion reduced from 26.6◦ to 19.9◦; reference, 20.6◦) and predicted reduced vastii activation, increased plantarflexor activation, slower optimal walking speeds (1.18 vs. 1.30 m/s), and shorter step lengths. Variations in body mass distribution produced modest effects on gait mechanics. These findings support knee
load regulation as a candidate mechanism underlying obesity-associated gait and demonstrate the potential of predictive neuromechanical simulation to identify mechanisms that are difficult to isolate experimentally.

<img width="680" alt="Neuromechanical simulation and gait optimization framework" src="https://github.com/user-attachments/assets/cfb381a5-7a0f-4a90-9817-885b5400b911" />

---

## Optimization framework

Controller parameters are optimized using the covariance matrix adaptation evolution strategy (CMA-ES):
* Hansen, N. (2006). The CMA evolution strategy: a comparing review. Towards a new evolutionary computation: Advances in the estimation of distribution algorithms, 75-102.

This repository includes third-party MATLAB code for CMA-ES in `ext/`. The included CMA-ES files are distributed under their original license. See the source files in `ext/` for details.

Source:
https://cma-es.github.io/cmaes_sourcecode_page.html

---

## Requirements

* MATLAB (R2023a or higher) / Simulink / Simscape Multibody
* Parallel Computing Toolbox, for parallel optimization running `main_optim_reflex2015_2D_cluster.m`

Optional but recommended:
* A MATLAB-supported C/C++ compiler, to run Simulink in accelerator mode for faster computation
    * We recommend to run in accelerator mode. When using this mode, new MEX files will be built when changes to the .slx file are made.
    * Set desired Simulink model mode with `flag_modelMode` in main scripts:
        * `flag_modelMode = 'accelerator'` for hand-tuning parameters and optimization
        * `flag_modelMode = 'normal'` for general troubleshooting
    * Without a supported compiler MATLAB falls back to LCC, which can fail to build the accelerator MEX file in long folder paths. Installing a supported compiler (e.g., MinGW-w64 or Microsoft Visual Studio) and running `mex -setup C` avoids this.
        * Source: https://www.mathworks.com/help/matlab/matlab_external/install-mingw-support-package.html

---

## Description and Main Scripts

| Path | Description |
|------|-------------|
| `\data_opt` | Parameter sets achieved in optimization. Files saved as `.mat` using the convention `param_[body]_[cost]_v[v_tgt]`, where:<br>• `[body]` — `baseline` (80 kg) or `obese` (140 kg)<br>• `[cost]` — `ACT` (muscle activation cost only, `cost_weight_act = 1`) or `ACT+KF` (muscle activation and knee contact force cost, `cost_weight_act = 0.6`, `cost_weight_KF = 0.4`)<br>• `[v_tgt]` — target speed scaled by 10 (e.g. `15` = 1.5 m/s)<br>• Example: `param_obese_ACT+KF_v15.mat` == parameter set for the obese model optimized for muscle activation and knee contact force at target speed 1.5 m/s<br>Additional sets for the obese model at 1.5 m/s:<br>• `param_obese_initial_ACT+KF_v15` and `param_obese_chain[1-5]_[cost]_v15` — cross-seed analysis. Starting from the initial solution, each chain is re-optimized from the previous one while the cost alternates between `ACT+KF` and `ACT` (chains 1, 3, 5: `ACT`; chains 2, 4: `ACT+KF`). The initial solution is the same as `param_obese_ACT+KF_v15`.<br>• `param_obese_[cost]_v15_VAS+RFunscaled` — knee extensor (VAS and RF) maximum isometric force not scaled with obesity (`sim_params.unscale_VAS_RF = 1`).<br>• `param_obese_[cost]_v13_sensitivity` and `param_obese_[cost]_v15_sensitivity` — speed sensitivity analysis. |
| `\data_save` | Simulation data saved by `main_saveData_reflex2015_2D.m` as `simData_[name].mat` for `param_[name].mat`.<br>• `\data_save\study_results` — simulation data of every parameter set in `\data_opt`, as used in the study. |
| `\ext` | External `.m` files for CMA-ES (Hansen N (2006)). |
| `\model` | Scripts for setting controller, initial condition, and musculoskeletal parameters, and the Simulink models (`.slx`). `*_cost.slx` models are used for simulation and optimization; `*_save.slx` models log data for `main_saveData_reflex2015_2D.m`. |
| `\src` | `parfor_sim.m` for parallel computation optimization; `sim_nms_reflex2015_2D_integKF_A2.m` for running a single simulation. |
| `main_reflex2015_2D.m` | Main script — runs a single simulation. |
| `main_optim_reflex2015_2D_cluster.m` | Main script — runs optimization using CMA-ES |
| `main_saveData_reflex2015_2D.m` | Main script — simulates parameter sets and saves the simulation data to `\data_save`. |

The model (baseline or obese) is selected from the name of the parameter file (`param_baseline...` or `param_obese...`). When running optimization, set `sim_params.obesity_scale` in `main_optim_reflex2015_2D_cluster.m` to match (`0` for baseline, `1` for obese).

---

## Disclaimer

Simulation results may vary slightly across machines, MATLAB versions, solvers, and numerical settings. Further optimization may be necessary to reproduce or extend optimal gait behaviors under different computational environments or modified task conditions.

---

## Citation

If you use this repository in your research, please cite:

> Choi, Ton, Gill, Song. Predictive Neuromechanical Simulations Identify Knee Load Regulation as a Candidate Mechanism for Gait Adaptations in obesity.

> Song S, Geyer H. A neural circuitry that emphasizes spinal feedback generates diverse behaviours of human locomotion. *J Physiol*. 2015;593(16):3493–3511.
