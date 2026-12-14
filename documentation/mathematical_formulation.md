
# PMOSim v1 — Mathematical Formulation

## 1. Overview

PMOSim (Polyendocrine Metabolic Ovarian Syndrome Simulation) is an exploratory computational framework designed to represent qualitative interactions between endocrine and metabolic disturbances and vaginal microbiome dynamics in the context of polycystic ovary syndrome (PCOS).

Version 1.0 implements a deterministic, rule-based dynamical system. It describes changes in glycogen availability, Lactobacillus abundance, Gardnerella abundance, and vaginal pH under specified endocrine and metabolic input conditions.

The model is intended for hypothesis generation and computational exploration. Its parameters are not calibrated against patient-level datasets, and its outputs should not be interpreted as clinical predictions.

## 2. Model Variables

The model uses the following state and input variables.

| Symbol | Variable | Role |
|---|---|---|
| E | Estrogen | External input |
| A | Androgen | External input |
| IR | Insulin resistance | External input |
| G | Glycogen | Dynamic state variable |
| L | Lactobacillus | Dynamic state variable |
| GV | Gardnerella | Dynamic state variable |
| PH | Vaginal pH | Dynamic state variable |
| INF | Inflammation | Reserved variable |
| B | Barrier function | Reserved variable |

The endocrine and metabolic variables E, A, and IR are supplied as fixed inputs during a standard simulation run.

The dynamic variables G, L, GV, and PH are updated at each simulation timestep.

INF and B are initialized in the model state but are not dynamically updated in v1.0.

## 3. Initial Conditions

The standard simulation initializes the state variables as follows:

| Variable | Initial value |
|---|---:|
| G | 5 |
| L | 75 |
| PH | 4.5 |
| GV | 20 |
| INF | 3 |
| B | 8 |

The input variables E, A, and IR are specified when calling the simulation function.

The model uses normalized or abstract numerical scales. These values do not represent direct measurements of hormone concentrations, bacterial cell counts, or clinical biomarkers.

## 4. Mathematical Equations

The model implements four update equations.

### 4.1 Glycogen Dynamics

Glycogen dynamics represent the influence of estrogen, insulin resistance, and a negative feedback term.

The daily change in glycogen is:

\[
\Delta G =
0.08E - 0.08IR - 0.20(G-5)
\]

Where:

- E represents estrogen input.
- IR represents insulin resistance input.
- G represents the current glycogen state.
- 0.08 represents the coefficients associated with estrogen and insulin resistance.
- 0.20 represents the feedback coefficient.

The equation encodes a positive contribution from estrogen, a negative contribution from insulin resistance, and feedback toward a reference glycogen level of 5.

### 4.2 Lactobacillus Dynamics

Lactobacillus dynamics incorporate glycogen availability, androgen input, insulin resistance, saturation, and a protection term.

The daily change in Lactobacillus is:

\[
\begin{aligned}
\Delta L ={}&
0.35(G-5)\\
&-0.12(A-5)\\
&-0.06(IR-5)\\
&-0.05\left(\frac{L-75}{25}\right)\\
&+0.02(75-L)
\end{aligned}
\]

Where:

- G represents glycogen availability.
- A represents androgen input.
- IR represents insulin resistance.
- L represents the current Lactobacillus state.
- 0.35 is the glycogen-associated coefficient.
- 0.12 is the androgen-associated coefficient.
- 0.06 is the insulin resistance-associated coefficient.
- 0.05 is the saturation coefficient.
- 0.02 is the protection coefficient.

The glycogen term contributes positively to Lactobacillus dynamics, whereas androgen and insulin resistance terms contribute negatively relative to their reference values.

The saturation and protection terms regulate the simulated Lactobacillus trajectory.

### 4.3 Gardnerella Dynamics

Gardnerella dynamics incorporate vaginal pH, androgen input, Lactobacillus-associated control, and a recovery term.

The daily change in Gardnerella is:

\[
\begin{aligned}
\Delta GV ={}&
0.10(PH-4.2)\\
&+0.08(A-5)\\
&-0.04\left(\frac{L-75}{25}\right)\\
&+0.01(20-GV)
\end{aligned}
\]

Where:

- PH represents vaginal pH.
- A represents androgen input.
- L represents Lactobacillus abundance.
- GV represents the current Gardnerella state.
- 0.10 is the pH-associated coefficient.
- 0.08 is the androgen-associated coefficient.
- 0.04 is the Lactobacillus-associated control coefficient.
- 0.01 is the recovery coefficient.

The equation encodes positive contributions from elevated pH and androgen input, negative Lactobacillus-associated control, and a recovery term toward a reference Gardnerella value of 20.

### 4.4 Vaginal pH Dynamics

The target pH is calculated using Lactobacillus and Gardnerella states:

\[
PH_{\mathrm{target}} =
5 - 0.015L + 0.02GV
\]

The daily change in pH is then calculated as:

\[
\Delta PH =
0.15(PH_{\mathrm{target}}-PH)
\]

Where:

- L represents Lactobacillus abundance.
- GV represents Gardnerella abundance.
- PH represents the current pH state.
- 0.015 is the Lactobacillus-associated coefficient.
- 0.02 is the Gardnerella-associated coefficient.
- 0.15 is the pH adjustment coefficient.

The equation describes gradual movement of the simulated pH state toward the calculated target pH.

## 5. Numerical Update Procedure

PMOSim v1.0 uses a discrete-time iterative simulation.

At each timestep:

1. Read the current model state.
2. Calculate the changes in G, L, GV, and PH using the four update equations.
3. Apply all calculated changes simultaneously.
4. Apply variable-specific numerical bounds.
5. Store the updated state.
6. Repeat until the specified number of simulation days is completed.

The numerical update can be represented as:

\[
X_{t+1}=X_t+\Delta X_t
\]

Where X represents a dynamic state variable and t represents the simulation timestep.

The simulation uses a unit timestep, corresponding to one abstract simulation day.

All four changes in the standard simulation engine are calculated from the same current state before the next state is assigned. This avoids sequential update-order effects within the standard simulation procedure.

The simulation records the initial state and each subsequent state, producing a trajectory containing days + 1 observations.

## 6. Biological and Numerical Constraints

A clamp function is used to restrict the dynamic variables to specified numerical intervals.

| Variable | Minimum | Maximum |
|---|---:|---:|
| G | 0 | 10 |
| L | 0 | 100 |
| GV | 0 | 100 |
| PH | 3.5 | 7.0 |

The clamp operation is:

\[
X_{\mathrm{bounded}} =
\max(X_{\min},\min(X,X_{\max}))
\]

These bounds prevent numerical values from exceeding the intervals defined in the implementation.

They are computational constraints and should not be interpreted as experimentally established physiological limits.

The external inputs E, A, and IR are not dynamically updated or clamped by the standard simulation engine.

## 7. Parameterization and Assumptions

The coefficients in PMOSim v1.0 represent simplified functional relationships between model variables.

The current implementation uses fixed coefficients and reference values.

The model assumes:

- Estrogen positively influences glycogen dynamics.
- Insulin resistance negatively influences glycogen and Lactobacillus dynamics.
- Androgen input contributes to changes in Lactobacillus and Gardnerella.
- Glycogen availability positively influences Lactobacillus dynamics.
- Lactobacillus-associated control contributes to suppression of Gardnerella dynamics.
- Lactobacillus and Gardnerella influence the target vaginal pH.
- Feedback terms regulate the simulated trajectories.

The model does not currently incorporate experimentally calibrated kinetic parameters, stochastic variation, patient-specific parameter fitting, or dynamic feedback from the microbiome to endocrine inputs.

The coefficients are exploratory model assumptions and require further empirical evaluation.

## 8. Model Scope and Limitations

PMOSim v1.0 is a simplified deterministic simulation framework.

Its limitations include:

- No patient-specific parameterization.
- No calibration against clinical datasets.
- No stochastic or population-level variation.
- No explicit hormone secretion or clearance kinetics.
- No dynamically updated inflammatory state.
- No dynamically updated epithelial barrier function.
- No explicit representation of microbial species beyond Lactobacillus and Gardnerella.
- Abstract numerical scales and simulation time units.
- Simplified functional relationships that do not capture the full biological complexity of PCOS and the vaginal microbiome.

The intervention and recovery experiments should be interpreted within the assumptions of their respective simulation procedures.

## 9. Future Development

Potential extensions for future versions include:

- Dynamic inflammatory signaling.
- Epithelial barrier function.
- Expanded microbial community representation.
- Stochastic simulation approaches.
- Empirical parameter calibration.
- Integration of experimental microbiome datasets.
- Patient-specific model evaluation.

These extensions are outside the implemented scope of PMOSim v1.0.

## 10. Reproducibility

The mathematical formulation corresponds to the PMOSim v1.0 implementation in the released Jupyter notebook.

The simulation uses Python, NumPy, pandas, and Matplotlib.

The model equations, initial conditions, update procedure, and numerical constraints should be interpreted alongside the corresponding notebook implementation.

---

**Project:** PMOSim v1.0  
**Author:** Shivashree Srinivasan  
**Repository:** https://github.com/shivashreesrinivasan-blip/PMOSim
