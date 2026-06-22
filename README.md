# PMOSim
Exploratory computational framework for endocrine–microbiome dynamics in PCOS.

# PMOSim
PMOSim: An Exploratory Computational Framework for Endocrine-Microbiome Dynamics in PCOS

## Overview
PMOSim is an exploratory computational biology project developed to simulate interactions between endocrine factors, metabolic disturbances, and vaginal microbiome dynamics in polycystic ovarian syndrome (PCOS).
The model investigates how hormonal and metabolic changes may influence microbial ecosystem stability and recovery.
This project is intended for research exploration and hypothesis generation only and is not designed for diagnosis, prediction, or clinical decision-making.

## Biological Motivation
PCOS is associated with:
- Hyperandrogenism
- Insulin resistance
- Altered glycogen availability
- Vaginal dysbiosis
- Reduced Lactobacillus dominance
- Elevated vaginal pH
- Reproductive dysfunction
PMOSim explores whether these relationships can be represented using a simplified dynamic simulation framework.




## Model Variables
Variable	Meaning
E	Estrogen
A	Androgen
IR	Insulin Resistance
G	Glycogen
L	Lactobacillus
PH	Vaginal pH
GV	Gardnerella
INF	Inflammation (reserved for future work)
B	Barrier Function (reserved for future work)

## Simulation Workflow
                                                   Endocrine Signals
                                                           |
                                               Metabolic Environment
                                                           |
                                                Microbiome Dynamics
                                                           |
                                                     Ecosystem State
                                                           |
                                              Recovery / Intervention



## Experiments Performed
1. Smoke Test
2. Healthy vs Mild vs Severe Simulation
3. IR Sensitivity Analysis
4. Estrogen Rescue Experiment
5. Intervention Landscape Heatmap
6. Recovery Following Intervention
7. Treatment Timing Experiment
8. Long-Term Recovery Analysis
9. Literature Validation

## Major Findings
- Increasing insulin resistance reduced Lactobacillus abundance.
- Estrogen rescue improved microbiome recovery.
- Earlier intervention improved recovery outcomes.
- Recovery displayed delayed dynamics.

## Key Outputs
Generated outputs include:
- Scenario simulations
- Sensitivity curves
- Intervention landscapes
- Recovery trajectories
- Validation summaries
(Representative figures are available in the figures/ directory).

## Validation
Model behavior was compared qualitatively against published literature included in the references folder.
Validation focus:
- PCOS ↔ dysbiosis
- Estrogen ↔ glycogen
- Lactobacillus ↔ vaginal pH
- Recovery dynamics

## Limitations
- Exploratory model
- No patient-specific fitting
- No stochastic behavior
- Abstract time units
- Not intended for clinical use

## Future Work
PMOSim v2 may include:
- Inflammation dynamics
- Barrier function updates
- Stochastic simulations
- Patient-specific parameter fitting

## Repository Structure
PMOSim/
├── notebook/
├── figures/
├── results/
├── references/
└── README.md


Developed by Shivashree Srinivasan
Integrated M.Sc Biotechnology
