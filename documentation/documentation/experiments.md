# PMOSim v1 — Computational Experiments and Results

## 1. Overview

PMOSim v1.0 includes a series of computational experiments designed to examine the qualitative behaviour of the simulated endocrine–metabolic–microbiome system.

The experiments investigate:

1. Basic simulation execution.
2. Differences between healthy, mild, and severe input scenarios.
3. Sensitivity to insulin resistance.
4. Sensitivity to estrogen.
5. Combined estrogen–insulin resistance intervention landscapes.
6. Microbiome recovery following intervention.
7. Treatment timing.
8. Long-term control simulation and delayed recovery.
9. Qualitative comparison against biological expectations and literature-informed relationships.

All experiments use the deterministic model implemented in the PMOSim v1.0 notebook. The model uses abstract numerical scales and simulation time units.

The results represent simulated model behaviour, not measured clinical or microbiological observations.

## 2. Experiment 1 — Smoke Test

### Objective

To verify that the simulation engine executes successfully and produces numerical trajectories without runtime errors.

### Experimental setup

The smoke test uses:

| Input | Value |
|---|---:|
| Estrogen (E) | 6 |
| Androgen (A) | 5 |
| Insulin resistance (IR) | 5 |
| Simulation duration | 10 days |

The simulation is executed using the standard `run_model()` function.

### Evaluation criteria

The notebook checks whether:

- The simulation completes successfully.
- The state variables remain within their defined numerical bounds.
- The generated trajectories contain valid numerical values.
- The simulation history is recorded.

### Results

The simulation produced 11 observations, representing the initial state and the subsequent 10 updates.

The final state was:

| Variable | Final value |
|---|---:|
| G | 5.3571 |
| L | 75.7240 |
| PH | 4.3173 |
| GV | 20.1816 |
| INF | 3 |
| B | 8 |

The smoke test demonstrated successful execution of the standard simulation engine under the selected input conditions.

## 3. Experiment 2 — Healthy, Mild, and Severe Scenarios

### Objective

To compare the simulated ecosystem state under three different endocrine and metabolic input conditions.

### Experimental setup

Three scenarios were simulated for 100 days.

| Scenario | Estrogen (E) | Androgen (A) | Insulin resistance (IR) |
|---|---:|---:|---:|
| Healthy | 8 | 2 | 2 |
| Mild | 6 | 5 | 5 |
| Severe | 3 | 8 | 8 |

Each scenario was executed independently using the standard simulation engine and the same initial dynamic state.

### Results

The final simulated ecosystem states were:

| Variable | Healthy | Mild | Severe |
|---|---:|---:|---:|
| Glycogen (G) | 7.40 | 5.40 | 3.00 |
| Lactobacillus (L) | 100.00 | 80.59 | 25.16 |
| Vaginal pH (PH) | 3.51 | 4.19 | 5.46 |
| Gardnerella (GV) | 0.00 | 19.80 | 44.18 |

### Interpretation

The model produced progressively different ecosystem states across the three input scenarios.

The healthy scenario reached the upper numerical bound for Lactobacillus and a lower numerical bound for Gardnerella.

The mild scenario produced intermediate values.

The severe scenario produced lower simulated glycogen and Lactobacillus values, together with higher Gardnerella and vaginal pH values.

These results demonstrate the qualitative response encoded by the model under the selected input conditions.

They do not establish that the same numerical changes occur in individuals with PCOS.

## 4. Experiment 3 — Insulin Resistance Sensitivity Analysis

### Objective

To investigate how changes in insulin resistance influence the final simulated Lactobacillus state.

### Experimental setup

Insulin resistance was varied from 0 to 10 while the other endocrine inputs were held constant.

For each insulin resistance value, the model was run for 100 simulation days.

The final Lactobacillus value was extracted from each simulation.

### Results

The sensitivity curve showed a decreasing relationship between insulin resistance and final Lactobacillus abundance.

The plotted output remained at 100 for insulin resistance values 0, 1, and 2, followed by a progressive decline as insulin resistance increased.

At IR = 10, the final simulated Lactobacillus value was approximately 40.5.

### Interpretation

Within the model, increasing insulin resistance contributes to reduced simulated Lactobacillus abundance through its direct negative contribution to Lactobacillus dynamics and its influence on glycogen availability.

The experiment demonstrates the sensitivity of the model output to the insulin resistance input.

It does not establish a quantitative clinical relationship between insulin resistance and vaginal Lactobacillus abundance.

## 5. Experiment 4 — Estrogen Rescue Analysis

### Objective

To examine the effect of increasing estrogen input on the final simulated Lactobacillus state under a fixed insulin resistance condition.

### Experimental setup

Estrogen was varied from 0 to 10 while insulin resistance was maintained at 8.

For each estrogen value, the model was simulated for 100 days.

The final Lactobacillus value was recorded.

### Results

The simulated Lactobacillus output increased progressively with estrogen input.

The plotted values ranged from approximately 22.98 at estrogen = 0 to 78.88 at estrogen = 10.

### Interpretation

The model represents estrogen as a positive contributor to glycogen dynamics. Increased glycogen availability subsequently contributes positively to Lactobacillus dynamics.

The resulting increase in simulated Lactobacillus abundance is consistent with the direction of the relationships encoded in the model.

This experiment represents a computational estrogen-rescue scenario, not an evaluation of an actual hormonal treatment.

## 6. Experiment 5 — Combined Intervention Landscape

### Objective

To investigate the combined influence of estrogen and insulin resistance on final simulated Lactobacillus abundance.

### Experimental setup

An interaction matrix was generated by varying:

- Estrogen from 0 to 10.
- Insulin resistance from 0 to 10.

Both inputs were evaluated across 11 values, producing 121 simulation combinations.

Each combination was simulated for 100 days using the standard simulation engine.

The final Lactobacillus value from each simulation was stored in a matrix and visualised as a heatmap.

### Results

The heatmap displayed higher simulated Lactobacillus values under conditions of higher estrogen and lower insulin resistance.

Lower simulated Lactobacillus values appeared under conditions of lower estrogen and higher insulin resistance.

The minimum value in the interaction matrix was approximately 6.93, while the maximum was 100.

### Interpretation

The intervention landscape illustrates how two endocrine–metabolic inputs jointly influence the simulated microbiome state.

The experiment highlights the combined effects represented by the model equations rather than the independent effect of either input alone.

The heatmap is a computational response landscape and should not be interpreted as a clinical treatment-response map.

## 7. Experiment 6 — Microbiome Recovery Following Intervention

### Objective

To examine the simulated Lactobacillus trajectory before and after an intervention.

### Experimental setup

The notebook simulates a recovery trajectory over 100 abstract simulation days.

An intervention is introduced at day 50, indicated by a vertical dashed line in the plotted output.

Lactobacillus is monitored throughout the simulation.

### Results

The simulated Lactobacillus trajectory initially decreases from approximately 75.

The curve reaches a minimum of approximately 35 before increasing following the intervention period.

By the end of the 100-day simulation, Lactobacillus rises to approximately 56.

### Interpretation

The trajectory demonstrates a delayed response in the simulated microbial state.

The model produces a decline followed by partial recovery after the intervention point.

This is an exploratory recovery trajectory under the assumptions of the intervention experiment. It does not establish the time required for clinical microbiome recovery.

## 8. Experiment 7 — Treatment Timing Analysis

### Objective

To examine whether the timing of intervention influences the final simulated Lactobacillus state.

### Experimental setup

Intervention start time was varied across different simulation days.

The experiment evaluates the final Lactobacillus value after a 100-day simulation period.

The notebook applies the intervention condition when the simulation day reaches or exceeds the selected intervention start day.

### Results

The treatment-timing curve showed higher final Lactobacillus values when intervention was initiated earlier.

The plotted output ranged from approximately 37 when intervention began on day 70 to approximately 89 when intervention began on day 10.

### Interpretation

Within the implemented simulation setup, earlier intervention produced a higher final Lactobacillus state.

This result demonstrates the influence of intervention timing on the model trajectory.

It should not be interpreted as evidence that earlier clinical treatment necessarily produces a particular microbiome outcome in patients.

## 9. Experiment 8 — Long-Term Simulation Under Fixed Input Conditions

### Objective

To evaluate how the final simulated Lactobacillus state behaves when the standard model is run for increasing durations under a selected control input condition.

### Experimental setup

The standard simulation engine was executed using:

| Input | Value |
|---|---:|
| Estrogen (E) | 8 |
| Androgen (A) | 5 |
| Insulin resistance (IR) | 2 |

Simulation duration was varied across 100, 150, 200, 250, and 300 days.

### Results

The final Lactobacillus value was 100 across all five tested durations.

### Interpretation

The simulation reached the upper numerical bound for Lactobacillus under the selected input condition.

Extending the simulation duration did not increase the final value beyond this bound.

This experiment demonstrates saturation under the selected control condition. It does not independently demonstrate recovery from a preceding severe dysbiotic state.

## 10. Experiment 9 — Delayed Recovery Analysis

### Objective

To examine how increasing the total recovery simulation duration influences final Lactobacillus abundance following a delayed intervention setup.

### Experimental setup

The notebook implements a separate delayed-recovery procedure.

Total simulation duration was varied across 100, 150, 200, 250, and 300 days.

The final Lactobacillus value was recorded for each duration.

### Results

| Total duration | Final Lactobacillus |
|---:|---:|
| 100 | 56.32 |
| 150 | 88.81 |
| 200 | 99.68 |
| 250 | 100.00 |
| 300 | 100.00 |

### Interpretation

The simulated Lactobacillus state increased with longer total recovery duration.

The output approached the upper numerical bound between 200 and 250 simulation days.

This indicates that the delayed-recovery experiment produces a time-dependent increase in simulated Lactobacillus abundance under its defined intervention assumptions.

It does not establish irreversible or reversible clinical dysbiosis.

## 11. Qualitative Assessment of Biological Plausibility

PMOSim v1.0 includes an internal comparison between selected model outputs and qualitative biological expectations.

The notebook evaluates the following relationships:

| Model finding | Notebook assessment | Interpretation |
|---|---|---|
| Increased insulin resistance → reduced Lactobacillus | Supported | Direction matches reported dysbiosis trends |
| Increased estrogen → increased Lactobacillus | Supported | Matches the model's estrogen–glycogen relationship |
| Increased Lactobacillus → reduced vaginal pH | Supported | Matches the acidic ecosystem relationship represented in the model |
| Delayed recovery | Partially supported | Requires future longitudinal validation |

The notebook includes an internal assessment table in which selected simulated trends are classified according to their qualitative agreement with biological expectations. These classifications are interpretive checks and do not constitute empirical validation.
### Important qualification

These assessments represent qualitative consistency checks.

The notebook does not implement statistical validation against an independent patient cohort, experimental dataset, or longitudinal clinical study.

The validation tables do not provide a claim-by-claim quantitative comparison with published datasets.

Accordingly, the results should be described as qualitative biological plausibility assessments rather than empirical model validation.

## 12. Summary of Findings

The computational experiments demonstrate the following behaviours within PMOSim v1.0:

1. The simulation engine executes successfully under the smoke-test conditions.
2. Healthy, mild, and severe input scenarios produce distinct final ecosystem states.
3. Increasing insulin resistance reduces simulated Lactobacillus abundance.
4. Increasing estrogen improves simulated Lactobacillus abundance under the tested conditions.
5. Combined estrogen and insulin resistance inputs generate a structured intervention landscape.
6. The recovery experiment produces a decline followed by a partial increase in Lactobacillus.
7. Earlier intervention produces a higher final simulated Lactobacillus value in the treatment-timing experiment.
8. Longer simulation duration produces higher Lactobacillus values in the delayed-recovery experiment.
9. The model outputs show qualitative consistency with selected biological expectations, but empirical validation remains necessary.

## 13. Limitations of the Experiments

The experiments share several limitations:

- All model coefficients are fixed exploratory parameters.
- Input variables are represented on abstract numerical scales.
- Simulation time is not calibrated to clinical time.
- No patient-specific fitting is performed.
- No stochastic variation is incorporated.
- Intervention scenarios are mathematical manipulations rather than tested therapies.
- The standard simulation and some intervention experiments use different update procedures.
- Numerical bounds can influence the final values and produce saturation.
- The qualitative validation assessment is not a substitute for independent empirical validation.

The results should therefore be interpreted as exploratory computational behaviour rather than clinical evidence.

## 14. Future Experimental Development

Future versions may incorporate:

- Parameter sensitivity and uncertainty analysis.
- Calibration against empirical PCOS and vaginal microbiome datasets.
- Longitudinal microbiome measurements.
- Expanded microbial community dynamics.
- Explicit inflammatory and epithelial barrier mechanisms.
- More systematic intervention comparisons.
- Reproducible parameter sweeps and statistical analysis.

These developments are outside the implemented scope of PMOSim v1.0.

---

**Project:** PMOSim v1.0  
**Author:** Shivashree Srinivasan  
**Repository:** https://github.com/shivashreesrinivasan-blip/PMOSim
