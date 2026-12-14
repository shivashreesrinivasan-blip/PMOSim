# PMOSim
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25205852.svg)](https://doi.org/10.5281/zenodo.25205852)

### An Exploratory Computational Framework for Endocrine–Microbiome Dynamics in PCOS

PMOSim (Polyendocrine Metabolic Ovarian Syndrome Simulation) is an exploratory computational biology framework designed to investigate the relationships between endocrine factors, metabolic disturbances, and vaginal microbiome dynamics in the context of polycystic ovary syndrome (PCOS).

The framework uses a simplified dynamic simulation approach to explore how hormonal and metabolic changes may influence microbial ecosystem stability and recovery.

**PMOSim is intended for research exploration and hypothesis generation. It is not designed for clinical diagnosis, prediction, or decision-making.**

---

## Biological Motivation

PCOS is a multifactorial endocrine and metabolic condition associated with several physiological alterations, including:

- Hyperandrogenism
- Insulin resistance
- Altered glycogen availability
- Changes in vaginal microbial composition
- Reduced *Lactobacillus* dominance
- Elevated vaginal pH
- Reproductive dysfunction

Emerging research suggests potential relationships between systemic endocrine-metabolic disturbances and vaginal microbial ecosystem composition.

PMOSim explores these relationships through a simplified computational model, focusing on interactions between hormonal inputs, metabolic conditions, and microbial ecosystem behaviour.

## Model Architecture

PMOSim follows a hierarchical simulation workflow:

1. **Endocrine signals** – Estrogen, androgen, and insulin resistance.
2. **Metabolic environment** – Glycogen availability.
3. **Microbiome dynamics** – *Lactobacillus* and *Gardnerella* behaviour.
4. **Ecosystem state** – Vaginal pH and microbial balance.
5. **Recovery and intervention** – Simulation of changes in ecosystem state under different conditions.

The framework uses simplified mathematical relationships to represent interactions between these components.

## Model Variables

| Variable | Description |
|---|---|
| E | Estrogen |
| A | Androgen |
| IR | Insulin resistance |
| G | Glycogen availability |
| L | *Lactobacillus* abundance |
| PH | Vaginal pH |
| GV | *Gardnerella* abundance |
| INF | Inflammation |
| B | Barrier function |

Variable implementation and update behaviour are described in the model architecture documentation.

## Computational Experiments

The v1 implementation includes the following exploratory experiments:

1. **Smoke Test** – Basic verification of simulation execution and output generation.
2. **Healthy vs. Mild vs. Severe Scenarios** – Comparison of simulated ecosystem states under different endocrine-metabolic conditions.
3. **Insulin Resistance Sensitivity Analysis** – Examination of changes in simulated *Lactobacillus* abundance across insulin resistance levels.
4. **Estrogen Rescue Experiment** – Exploration of the effect of estrogen restoration on simulated ecosystem recovery.
5. **Intervention Landscape Analysis** – Examination of combined estrogen and insulin resistance conditions.
6. **Recovery Following Intervention** – Observation of ecosystem trajectories following a simulated intervention.
7. **Treatment Timing Experiment** – Comparison of recovery outcomes under different intervention timings.
8. **Long-Term Recovery Analysis** – Examination of simulated ecosystem behaviour over extended time periods.
9. **Literature-Based Plausibility Assessment** – Qualitative comparison of selected model behaviours with published biological observations.

Detailed experimental configurations, outputs, and interpretations are provided in `documentation/experiments.md`.

## Major Observations

The v1 simulations demonstrated the following qualitative patterns:

- Increasing insulin resistance was associated with reduced simulated *Lactobacillus* abundance.
- Estrogen restoration improved simulated ecosystem recovery under the tested conditions.
- Earlier simulated intervention produced more favourable recovery outcomes than delayed intervention.
- Recovery trajectories demonstrated delayed and time-dependent behaviour.

These observations describe the behaviour of the computational model under its selected assumptions and parameter settings. They should not be interpreted as experimentally established biological outcomes.

## Outputs

The project generates computational outputs including:

- Scenario-based simulation results
- Sensitivity analysis curves
- Intervention landscape visualisations
- Recovery trajectories
- Long-term simulation outputs
- Literature-based plausibility assessments

Representative outputs are organised in the `figures/` and `results/` directories.

## Literature-Based Assessment

Selected model behaviours were qualitatively compared with published literature concerning:

- PCOS and vaginal dysbiosis
- Estrogen and glycogen availability
- *Lactobacillus* abundance and vaginal pH
- Microbial ecosystem recovery

This assessment provides biological context for interpreting the simulation results. It does not constitute empirical validation, patient-specific calibration, or predictive validation.

## Limitations

PMOSim v1 is an exploratory computational framework and has several limitations:

- Model relationships are simplified representations of complex biological processes.
- Parameters are exploratory and have not been calibrated against patient-specific datasets.
- Simulation time units are abstract and do not directly represent validated physiological timescales.
- The framework does not establish causal biological relationships.
- Model outputs are not clinically validated.
- The simulation does not account for the full complexity of host–microbiome interactions.

## Future Development

Potential directions for PMOSim v2 include:

- Expanded inflammatory and immune-response dynamics.
- More detailed epithelial barrier-function modelling.
- Stochastic simulation approaches.
- Parameter calibration using empirical datasets.
- Integration of patient-derived microbiome and clinical data.
- Further sensitivity analysis and model evaluation.

These are proposed development directions and are not claims about the current v1 implementation.

## Repository Structure

```text
PMOSim/
│
├── notebook/
│   └── PMOSim_v1.ipynb
│
├── documentation/
│   ├── model_architecture.md
│   └── experiments.md
│
├── figures/
├── results/
├── references/
│
└── README.md
```

*Repository contents may evolve as the project develops.*

## Author

**Shivashree Srinivasan**  
Integrated M.Sc. Biotechnology

---

*PMOSim is an independent exploratory computational biology project developed for academic research and hypothesis generation.*
