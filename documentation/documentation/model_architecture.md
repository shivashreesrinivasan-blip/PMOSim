# PMOSim v1 — Model Architecture

## 1. Introduction

PMOSim (Polyendocrine Metabolic Ovarian Syndrome Simulation) is an exploratory computational framework developed to represent qualitative interactions between endocrine and metabolic disturbances and vaginal microbiome dynamics in the context of polycystic ovary syndrome (PCOS).

The v1.0 architecture focuses on the relationship between hormonal inputs, insulin resistance, glycogen availability, microbial population dynamics, and vaginal pH.

The framework uses a simplified deterministic simulation approach to explore how changes in endocrine and metabolic conditions may influence the stability of the vaginal microbial ecosystem.

PMOSim is intended for computational exploration and hypothesis generation. It is not a predictive or clinically validated model.

## 2. Overall Architecture

The conceptual architecture of PMOSim is organised around the following interacting components:

1. Endocrine inputs
2. Metabolic regulation
3. Vaginal microbiome dynamics
4. Vaginal ecosystem state
5. Intervention and recovery experiments

The implemented v1.0 model represents selected interactions between these components using mathematical update functions.

### 2.1 Conceptual Workflow

```mermaid
flowchart TD
    A[Endocrine Inputs]
    B[Metabolic State]
    C[Glycogen Availability]
    D[Vaginal Microbiome Dynamics]
    E[Vaginal Ecosystem State]
    F[Intervention and Recovery Experiments]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> D

    style A fill:#dbeafe,stroke:#2563eb
    style B fill:#dcfce7,stroke:#16a34a
    style C fill:#fef3c7,stroke:#d97706
    style D fill:#f3e8ff,stroke:#9333ea
    style E fill:#fce7f3,stroke:#db2777
    style F fill:#e0f2fe,stroke:#0284c7
```

This diagram represents the conceptual organisation of the framework. It should not be interpreted as a complete representation of every implemented computational dependency.

## 3. Endocrine Inputs

The endocrine component represents hormonal influences supplied to the simulation.

It includes two variables:

| Variable | Description | Role in v1.0 |
|---|---|---|
| E | Estrogen | External simulation input |
| A | Androgen | External simulation input |

Estrogen contributes positively to glycogen dynamics in the model.

Androgen contributes to the simulated dynamics of Lactobacillus and Gardnerella.

These variables are supplied as fixed inputs during a standard simulation run. PMOSim v1.0 does not implement dynamic hormone secretion, metabolism, or feedback regulation.

## 4. Metabolic Component

The metabolic component represents insulin resistance and glycogen availability.

| Variable | Description | Role in v1.0 |
|---|---|---|
| IR | Insulin resistance | External simulation input |
| G | Glycogen | Dynamic state variable |

Insulin resistance contributes negatively to the glycogen update equation.

Estrogen contributes positively to glycogen dynamics.

Glycogen is therefore an important intermediate variable connecting endocrine and metabolic inputs to the simulated vaginal microbiome.

The model represents this relationship through a simplified mathematical function rather than a detailed biochemical pathway.

## 5. Vaginal Microbiome Component

The microbiome component contains two explicitly represented microbial variables.

| Variable | Description | Role in v1.0 |
|---|---|---|
| L | Lactobacillus | Dynamic state variable |
| GV | Gardnerella | Dynamic state variable |

### 5.1 Lactobacillus Dynamics

Lactobacillus dynamics are influenced by:

- Glycogen availability
- Androgen input
- Insulin resistance
- Saturation-related feedback
- A model-defined protection term

The model represents glycogen as a positive contributor to Lactobacillus dynamics, while androgen and insulin resistance contribute negatively relative to their reference values.

Lactobacillus is also regulated by the saturation and protection terms included in its update equation.

### 5.2 Gardnerella Dynamics

Gardnerella dynamics are influenced by:

- Vaginal pH
- Androgen input
- Lactobacillus-associated control
- A recovery term

The model represents elevated pH and androgen input as positive contributors to Gardnerella dynamics.

Lactobacillus-associated control contributes negatively to the Gardnerella update equation.

A recovery term regulates the simulated Gardnerella state toward its reference value.

### 5.3 Scope of Microbial Representation

PMOSim v1.0 explicitly represents Lactobacillus and Gardnerella.

It does not model the complete vaginal microbial community, individual Lactobacillus species, microbial diversity, or explicit microbial competition between multiple taxa.

The two microbial variables should therefore be interpreted as simplified ecosystem indicators rather than comprehensive representations of vaginal microbiome composition.

## 6. Vaginal Ecosystem State

Vaginal pH is represented as a dynamic ecosystem variable.

| Variable | Description | Role in v1.0 |
|---|---|---|
| PH | Vaginal pH | Dynamic state variable |

The model calculates a target pH using the simulated Lactobacillus and Gardnerella states.

The current pH then moves toward this target through an adjustment function.

This creates an interaction between microbial dynamics and the simulated vaginal environment.

Consequently, the microbiome and pH components are not independent. Changes in microbial states influence the target pH, while the current pH contributes to Gardnerella dynamics.

## 7. Interaction Network

The principal computational dependencies in PMOSim v1.0 are:

| Source variable | Target variable | Modelled relationship |
|---|---|---|
| E | G | Positive contribution |
| IR | G | Negative contribution |
| G | L | Positive contribution |
| A | L | Negative contribution |
| IR | L | Negative contribution |
| PH | GV | Positive contribution |
| A | GV | Positive contribution |
| L | GV | Negative contribution |
| L | PH target | Negative contribution |
| GV | PH target | Positive contribution |

These relationships describe the functional dependencies encoded in the mathematical equations.

They represent simplified model assumptions and should not be interpreted as proof of direct molecular causation.

## 8. Reserved Biological Components

The broader PMOSim conceptual framework identifies additional biological components that may contribute to PCOS-associated microbiome alterations.

Two such variables are included in the model state:

| Variable | Description | Implementation status |
|---|---|---|
| INF | Inflammation | Reserved; not dynamically updated |
| B | Barrier function | Reserved; not dynamically updated |

INF and B are retained as initialized or stored variables in the model state, but are not dynamically updated in PMOSim v1.0. They do not contribute feedback to the active simulation dynamics. These variables indicate possible directions for future development.

However, v1.0 does not implement dynamic inflammatory signalling, epithelial barrier regulation, or feedback from these components into microbial or endocrine states.
They must therefore be distinguished from the active simulation variables.

## 9. Intervention and Recovery Framework

PMOSim v1.0 includes computational experiments designed to explore changes in simulated microbial states under different input conditions.

These experiments include:

Insulin resistance sensitivity analysis

Estrogen rescue analysis

Combined estrogen and insulin resistance intervention landscape

Microbiome recovery following intervention

Treatment timing analysis

Long-term simulation analysis

The experiments explore how changes in selected inputs and intervention timing affect the simulated ecosystem state.

The intervention experiments are computational scenarios. They do not represent experimentally tested treatments or clinical therapeutic recommendations.

The standard simulation and certain intervention experiments use different update procedures. This distinction should be considered when comparing their numerical trajectories.

## 10. Architectural Scope of v1.0

The implemented architecture is intentionally simplified.

The following components are included in v1.0:

Fixed estrogen, androgen, and insulin resistance inputs

Dynamic glycogen state

Dynamic Lactobacillus state

Dynamic Gardnerella state

Dynamic vaginal pH state

Sensitivity and intervention experiments

The following components remain outside the implemented scope:

Dynamic endocrine feedback

Detailed ovarian physiology

Explicit inflammatory signalling

Dynamic epithelial barrier function

Expanded microbial community modelling

Patient-specific physiological parameterisation

Empirically calibrated biological kinetics

The conceptual framework may extend beyond these components, but the v1.0 implementation is restricted to the variables and interactions described above.

## 11. Future Architectural Development

Future versions of PMOSim may expand the architecture through:

Integration of inflammatory signalling pathways.

Explicit epithelial barrier dynamics.

Expanded vaginal microbial community representation.

Dynamic endocrine and metabolic feedback.

Integration of empirical microbiome datasets.

Parameter calibration and sensitivity evaluation.

Stochastic and patient-specific simulation approaches.

These developments are proposed extensions and are not features of PMOSim v1.0.

## 12. Conclusion

PMOSim v1.0 provides an exploratory computational architecture linking endocrine and metabolic inputs with glycogen availability, selected vaginal microbial variables, and vaginal pH dynamics.

By representing these interactions through a simplified deterministic system, the framework provides a basis for investigating qualitative ecosystem responses under different simulated conditions.

The current architecture establishes the computational foundation for subsequent model refinement, biological expansion, and empirical evaluation.

Project: PMOSim v1.0
Author: Shivashree Srinivasan
Repository: https://github.com/shivashreesrinivasan-blip/PMOSim
