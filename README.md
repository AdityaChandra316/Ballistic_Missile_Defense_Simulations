# ABM Launch Position Angle and Velocity-to-Be-Gained Analysis

A computational physics research project investigating how the launch position angle of an anti-ballistic missile (ABM) affects the magnitude of its estimated velocity to be gained in a simulated intercontinental ballistic missile (ICBM) interception scenario.

**Author:** Aditya Chandra  
**Research paper:** May 2025

## Research Question

> How does the launch position angle of an anti-ballistic missile (ABM) affect the magnitude of its velocity to be gained so that it can intercept an intercontinental ballistic missile (ICBM)?

The study examines the relationship between initial geometry and the velocity-to-be-gained (V_TBG) metric using a three-dimensional physics simulation of a rotating Earth.

## Methodology

The research combines computational physics, numerical optimization, and statistical analysis. The paper describes:

- A three-dimensional model of a spherical, rotating Earth and gravitational motion.
- Numerical integration and optimization techniques for trajectory analysis.
- A controlled simulation experiment with 11 launch angle conditions and 10 trials per condition.
- Statistical analysis of the simulated results using means, standard deviations, uncertainty estimates, and correlation.

## Key Findings

The study reports a strong negative correlation between the cosine of the launch position angle and the estimated magnitude of the velocity to be gained, with a correlation coefficient of **r = -0.9671**.

The findings support the hypothesized relationship within the conditions of the simulation. However, deviations from the fitted trend and limitations in the numerical model mean that the results should not be interpreted as proof of real-world interception performance.

## Research Paper

The complete paper contains the theoretical background, methodology, raw and processed data, graphs, discussion, evaluation, and references.

[Read the full research paper (PDF)](./Paper.pdf)

## Limitations

- The simulation uses an idealized physical model and point-particle representations.
- The investigation is based on a single simulated target trajectory.
- Random sampling introduces variability into the computed results.
- The numerical optimization does not produce equally reliable estimates across all tested conditions.

This project is a simulation-based academic investigation, not a validated operational guidance system.

## Citation

If you reference this research, please cite:

> Chandra, A. (2025). *How does the launch position angle of an anti-ballistic missile (ABM) affect the magnitude of its velocity to be gained so that it can intercept an intercontinental ballistic missile (ICBM)?*

```bibtex
@misc{chandra2025abm,
  author = {Chandra, Aditya},
  title  = {How Does the Launch Position Angle of an Anti-Ballistic Missile (ABM) Affect the Magnitude of Its Velocity to Be Gained So That It Can Intercept an Intercontinental Ballistic Missile (ICBM)?},
  year   = {2025},
  month  = {May}
}
```
