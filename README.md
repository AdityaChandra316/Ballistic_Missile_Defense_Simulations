# Ballistic Missile Interception Simulation

A high-performance 3D physics simulation and guidance system for modeling ballistic missile trajectories and interception scenarios over a rotating Earth.

The project implements a custom **Velocity-to-Be-Gained (VTBG)** guidance algorithm that continuously determines the velocity an interceptor must gain to collide with a moving ballistic target. The system combines numerical simulation, optimization, and real-time guidance to model interceptions across arbitrary launch geometries.

In a simulated scenario, the guidance system successfully intercepted a ballistic missile with **less than 10 meters of error from an initial horizontal separation of 4,000 km**.

## Features

- **3D rotating-Earth simulation** accounting for Earth's gravity and rotational velocity
- Simulation of ballistic missile launches from arbitrary geographic coordinates
- Custom **Velocity-to-Be-Gained guidance algorithm** for real-time interception
- **Trust-region optimization** using local linear approximations to iteratively refine interception solutions
- Millisecond-scale mid-flight guidance updates
- **Gravity-compensated thrust guidance** to keep the interceptor aligned with its desired trajectory
- **Binary search refinement** for accurately determining the closest approach between missiles
- **Leapfrog integration** for efficient and accurate orbital/freefall trajectory simulation
- Performance-critical computation accelerated using **NumPy and C++ bindings via Pybind11**
- Visualization and analysis of trajectories and interceptor velocity requirements with **Matplotlib**

## How It Works

### 1. Physics Simulation

The simulation models Earth as a rotating sphere and represents every position as a 3D vector originating from Earth's center.

A missile's starting position is calculated from its latitude and longitude, while its initial velocity includes the tangential velocity caused by Earth's rotation.

Once airborne, missile trajectories are primarily governed by gravitational acceleration:

\[
\mathbf{A}_g(\mathbf{P}) =
-\frac{GM}{\|\mathbf{P}\|^3}\mathbf{P}
\]

where:

- \(G\) is the gravitational constant
- \(M\) is Earth's mass
- \(\mathbf{P}\) is the missile's position relative to Earth's center

The simulation advances missile position and velocity using **leapfrog integration**, allowing relatively large timesteps while maintaining accurate trajectories.

---

### 2. Velocity-to-Be-Gained

At any instant, the interceptor has a **Velocity-to-Be-Gained vector**:

\[
\mathbf{V}_{TBG}
\]

This represents the velocity that would need to be added to the interceptor's current velocity such that, under freefall, its future trajectory would intersect the target's trajectory.

Finding this vector is formulated as an optimization problem.

The objective considers both:

- the minimum future distance between the interceptor and target
- whether the two missiles are initially closing or moving apart

This allows the optimizer to search for a velocity vector that produces an interception rather than simply a locally closer trajectory.

---

### 3. Trust-Region Optimization

Instead of directly optimizing the nonlinear interception function, the algorithm repeatedly constructs a **local linear approximation** around the current VTBG estimate.

Random candidate velocity vectors are sampled inside a trust region and evaluated by the physics simulation.

A linear model is fit to these samples and used to determine a new candidate velocity.

The trust-region radius then adapts based on how closely the predicted improvement matches the actual improvement:

- successful approximations expand the search region
- inaccurate approximations shrink it

This process converts a difficult nonlinear trajectory optimization problem into a sequence of inexpensive local optimizations.

The initial VTBG calculation performs a more extensive search, while subsequent in-flight updates reuse the previous solution and require only a small refinement, enabling updates on the order of **milliseconds**.

---

### 4. Finding the Closest Approach

Evaluating a candidate VTBG requires determining how close the interceptor and target will come to each other.

The simulation first advances both trajectories using relatively large timesteps.

The closest approach occurs around the instant when the missiles transition from moving toward one another to moving apart.

Once this interval is identified, **binary search** repeatedly advances or reverses the simulation with smaller time intervals to accurately locate the point of minimum separation.

This provides an accurate interception error without requiring extremely small timesteps throughout the entire trajectory.

---

### 5. Gravity-Compensated Guidance

Simply accelerating in the direction of \(\mathbf{V}_{TBG}\) is insufficient because gravity continuously changes the interceptor's velocity.

Instead, the guidance algorithm calculates a thrust direction that compensates for gravitational acceleration so that the **net acceleration remains aligned with the desired velocity change**.

The interceptor continuously:

1. observes its current state and the target state
2. recalculates \(\mathbf{V}_{TBG}\)
3. determines a gravity-compensated thrust vector
4. applies thrust
5. advances the physics simulation
6. repeats

This feedback loop allows the interceptor to correct trajectory errors throughout the flight.

## Results

The simulation was tested using an ICBM trajectory from **North Korea toward Chicago, USA**, with interceptors launched from different positions relative to the incoming missile.

One simulated interceptor launched from **Anchorage, Alaska** successfully intercepted the incoming missile:

- **Initial horizontal separation:** ~4,000 km
- **Final interception error:** < 10 m
- **Mid-flight VTBG refinement:** on the order of milliseconds

The investigation also examined how interceptor placement affects the velocity required for a successful interception.

A strong correlation of approximately **-0.967** was observed between the cosine of the interceptor's launch-position angle and the magnitude of its required Velocity-to-Be-Gained.

In practical terms, interceptors positioned ahead of the target's trajectory required substantially less velocity than interceptors attempting to catch the target from behind.

## Tech Stack

**Languages**
- Python
- C++

**Libraries / Tools**
- NumPy
- Pybind11
- Matplotlib

**Core Techniques**
- Numerical physics simulation
- Leapfrog integration
- Nonlinear optimization
- Trust-region methods
- Linear regression / approximation
- Binary search
- Vector mathematics
- Real-time guidance

## Architecture

At a high level, the project consists of three interacting systems:

```text
                   ┌─────────────────────┐
                   │   Physics Engine    │
                   │                     │
                   │ Position / Velocity │
                   │ Gravity / Rotation  │
                   └──────────┬──────────┘
                              │
                              ▼
                   ┌─────────────────────┐
                   │ VTBG Optimizer      │
                   │                     │
                   │ Predict trajectories│
                   │ Evaluate intercept  │
                   │ Refine velocity     │
                   └──────────┬──────────┘
                              │
                              ▼
                   ┌─────────────────────┐
                   │ Guidance System     │
                   │                     │
                   │ Gravity compensation│
                   │ Thrust direction    │
                   │ Mid-flight updates  │
                   └──────────┬──────────┘
                              │
                              └──────► Physics Engine
```

## Research

This project was developed alongside the research paper:

**“How Does the Launch Position Angle of an Anti-Ballistic Missile (ABM) Affect the Magnitude of Its Velocity to Be Gained So That It Can Intercept an Intercontinental Ballistic Missile (ICBM)?”**

The investigation studies how interception geometry affects the velocity requirements of an interceptor and evaluates the effectiveness of the VTBG-based guidance algorithm.

## Limitations & Future Work

The current simulation treats the interceptor primarily as a point particle whose acceleration can immediately be directed along the calculated thrust vector.

A more realistic simulation could extend the model to a **rigid-body interceptor** with:

- rotational dynamics
- moment of inertia
- limited turn rates
- thrust-vector constraints
- aerodynamic forces
- atmospheric drag
- variable mass as fuel is consumed

This would require the guidance system to control not only translational acceleration but also the torque required to rotate the interceptor toward its desired thrust direction.

The optimization objective can also be improved for extremely demanding interception geometries, where minimizing required velocity can sometimes compete with minimizing interception distance.

## Disclaimer

This repository is an educational physics, numerical methods, and guidance simulation. It models simplified interception scenarios and does not represent a complete real-world missile system.