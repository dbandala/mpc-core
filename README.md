# Control Theory Sandbox & Implementations

This repository serves as a sandbox and practice environment for exploring various control theory implementations, optimization techniques, and state estimation algorithms. It contains code examples and experiments applicable to automotive systems, drones, and other real-life control projects.

## Topics Covered

### Control Optimization
- **LQR (Linear Quadratic Regulator)**: Optimal control for linear systems.
- **LQG (Linear Quadratic Gaussian)**: Combination of LQR and Kalman Filter for systems with noise.

### State Estimation
- **Kalman Filters**: Recursive algorithm for estimating internal states of linear dynamic systems.
- **Extended-State Observers (ESO)**: Estimation of states and disturbances for active disturbance rejection control.

### Advanced Control
- **Model Predictive Control (MPC)**: Advanced method of process control that is used to control a process while satisfying a set of constraints.
  - See `mpc_basic_formulation.ipynb` for a basic double integrator example using CasADi.

## Applications
The concepts implemented here are aimed at practical applications in:
- **Automotive Control**: Vehicle dynamics, path following, stability control.
- **Drones / UAVs**: Flight control, trajectory planning.
- **Real-life Control Projects**: General industrial and robotics control scenarios.

## Getting Started
Prerequisites usually include:
- Python 3.x
- NumPy, SciPy, Matplotlib
- CasADi (for MPC implementations)
