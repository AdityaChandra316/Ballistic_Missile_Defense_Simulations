# Launch Geometry and Velocity to Be Gained in a 3D Interception Simulation

**Aditya Chandra** · May 2025 · [Read the paper (PDF)](./Paper.pdf)

How does an interceptor’s starting position affect the change in velocity it needs to reach a moving target? This paper explores that question by varying the launch position of an anti-ballistic missile (ABM) while keeping the trajectory of an intercontinental ballistic missile (ICBM) fixed.

## What the simulation measures

- **Launch position angle (θ)** describes where the interceptor starts relative to the target’s direction of travel. It measures the geometry of the two positions, rather than the tilt of the interceptor at launch.
- **Velocity to be gained** is the change in velocity that the model estimates would put the interceptor on a collision course under gravity alone. The study compares the magnitude of that change in metres per second.

The simulation models gravity and Earth’s rotation in three dimensions. It uses leapfrog integration to compute motion and numerical optimisation to estimate the velocity change. Because the optimisation uses random samples, the study repeats each calculation **10 times at each of 11 angles** and reports the mean and standard deviation for each angle.

## Main result

The estimated velocity change generally increased as the launch position angle grew. The paper reports a strong negative correlation (**r = −0.9671**) between the **cosine** of the angle and the mean velocity change. The sign is negative because the cosine decreases as the angle increases from 0° to 180°.

The trend has an important limitation. At some larger angles, the estimated velocity change brought the simulated objects closer together but still left a gap of several kilometres. Those estimates may understate the change needed for a collision. The study also uses a single target trajectory and treats the interceptor as a point mass, which limits how far the results generalise.

## Where to look in the paper

| Topic | Pages |
| --- | ---: |
| Physical model and numerical methods | 3–13 |
| Definition of the launch position angle (Figure 3) | 14 |
| Experimental design and hypothesis | 15–19 |
| Raw trials and summary statistics (Tables 2 and 3) | 19–20 |
| Example trajectories and correlation plot (Figures 5 and 6) | 21–22 |
| Interpretation, limitations and proposed extensions | 23–30 |

## Citation

```bibtex
@misc{chandra2025abm,
  author = {Chandra, Aditya},
  title  = {How Does the Launch Position Angle of an Anti-Ballistic Missile ({ABM}) Affect the Magnitude of Its Velocity to Be Gained So That It Can Intercept an Intercontinental Ballistic Missile ({ICBM})?},
  year   = {2025},
  month  = {May}
}
```
