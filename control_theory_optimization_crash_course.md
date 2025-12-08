# Control Theory & Optimization Crash Course

A 6-week intensive program to achieve proficiency in advanced control theory and mathematical optimization.

---

## Course Structure

**Total Duration:** 6 weeks (20-25 hours/week)
**Prerequisites:** Linear algebra, calculus, differential equations, basic programming (Python/MATLAB)

---

## Week 1: Foundations of Control Theory

### Days 1-2: State-Space Representation & Linear Systems
**Theory (4h)**
- State-space models: ẋ = Ax + Bu, y = Cx + Du
- Stability analysis (eigenvalues, Lyapunov)
- Controllability and observability matrices
- Discretization methods (ZOH, Tustin)

**Practice (4h)**
- Model a DC motor in state-space form
- Check controllability/observability
- Implement discrete-time conversion
- Simulate step responses

**Resources:**
- Book: "Linear Systems Theory" by Hespanha (Ch 1-3)
- Video: Steve Brunton's Control Bootcamp (Lectures 1-5)

### Days 3-4: Optimal Control Basics
**Theory (4h)**
- Cost functions and performance indices
- Linear Quadratic Regulator (LQR)
- Riccati equation solution
- Infinite vs finite horizon

**Practice (4h)**
- Design LQR controller for inverted pendulum
- Tune Q and R matrices
- Compare performance metrics
- Implement in Python/MATLAB

**Hands-on Project:**
```python
# Implement LQR for cart-pole system
# Compare different cost function weightings
```

### Days 5-7: Kalman Filtering
**Theory (6h)**
- Bayesian estimation framework
- Kalman filter derivation
- Prediction and update steps
- Extended Kalman Filter (EKF)
- Unscented Kalman Filter (UKF)

**Practice (6h)**
- Implement Kalman filter for position tracking
- Add sensor noise and compare with true state
- Implement EKF for nonlinear systems
- Tune process and measurement noise covariances

**Mini-Project:** Track a moving target with noisy GPS measurements

---

## Week 2: Model Predictive Control (MPC)

### Days 1-2: MPC Fundamentals
**Theory (5h)**
- Receding horizon principle
- Optimization problem formulation
- Constraints handling (input, state, output)
- Stability and feasibility guarantees
- Terminal cost and terminal set

**Practice (4h)**
- Formulate MPC problem for temperature control
- Understand QP structure in MPC
- Implement basic MPC in Python using CVXPY

**Key Concepts:**
```
min  Σ(||x_k - x_ref||²_Q + ||u_k||²_R)
u    k=0 to N-1

s.t. x_{k+1} = Ax_k + Bu_k
     u_min ≤ u_k ≤ u_max
     x_min ≤ x_k ≤ x_max
```

### Days 3-4: Advanced MPC
**Theory (5h)**
- Nonlinear MPC (NMPC)
- Tube MPC for robust control
- Economic MPC
- Distributed MPC basics
- Computational considerations

**Practice (5h)**
- Implement NMPC for chemical reactor
- Compare linear vs nonlinear MPC
- Add soft constraints with slack variables
- Benchmark computation time

### Days 5-7: Moving Horizon Estimation (MHE)
**Theory (4h)**
- Dual of MPC (estimation vs control)
- Arrival cost approximation
- Full information vs moving horizon
- MHE formulation and constraints

**Practice (6h)**
- Implement MHE for state estimation
- Compare MHE vs Kalman filter
- Handle outlier measurements
- Joint MPC-MHE simulation

**Week Project:** Design MPC controller with MHE estimator for quadrotor altitude control

---

## Week 3: Linear Quadratic Gaussian (LQG) & Advanced Estimation

### Days 1-3: LQG Control
**Theory (5h)**
- Separation principle
- LQR + Kalman filter = LQG
- Loop Transfer Recovery (LTR)
- Robustness analysis
- H2 optimal control

**Practice (6h)**
- Design LQG controller for mass-spring-damper
- Analyze sensitivity to noise
- Compare LQG vs LQR performance
- Robustness margins analysis

### Days 4-5: Advanced Filtering
**Theory (4h)**
- Particle filters
- Smoothing (RTS smoother)
- Adaptive filtering
- Multi-sensor fusion

**Practice (4h)**
- Implement particle filter for nonlinear tracking
- Compare EKF, UKF, and PF
- Multi-sensor fusion example

### Days 6-7: Decentralized Control Analysis
**Theory (5h)**
- Multi-agent systems
- Consensus algorithms
- Graph theory for control
- Stability of decentralized systems
- Communication delays and topology

**Practice (5h)**
- Simulate distributed consensus (Laplacian dynamics)
- Analyze effect of network topology
- Implement decentralized MPC
- Formation control of multiple agents

**Week Project:** Multi-robot formation control with distributed estimation

---

## Week 4: Mathematical Optimization - Foundations

### Days 1-2: Nonlinear Programming (NLP)
**Theory (5h)**
- Unconstrained optimization (gradient descent, Newton's method)
- KKT conditions
- Lagrange multipliers
- Constrained optimization
- Line search and trust region methods
- Sequential Quadratic Programming (SQP)

**Practice (5h)**
- Implement gradient descent from scratch
- Solve constrained NLP using scipy.optimize
- Apply to parameter estimation problem
- Analyze convergence rates

**Code Exercise:**
```python
# Optimize trajectory for minimum time
# Subject to acceleration limits
from scipy.optimize import minimize
```

### Days 3-4: Quadratic Programming (QP)
**Theory (4h)**
- QP formulation: min ½x^T Qx + q^T x subject to Ax ≤ b
- Active set methods
- Interior point methods
- KKT system solution
- QP in MPC context

**Practice (5h)**
- Solve portfolio optimization QP
- Implement active set method (simplified)
- Use CVXPY for various QP problems
- Benchmark different solvers (OSQP, GUROBI, qpOASES)

### Days 5-7: Convex Optimization Deep Dive
**Theory (6h)**
- Convex sets and functions
- Duality theory
- Second-order cone programming (SOCP)
- Semidefinite programming (SDP)
- Disciplined convex programming

**Practice (6h)**
- Prove convexity of various functions
- Reformulate problems as convex
- Use CVX/CVXPY for engineering problems
- Robust optimization examples

**Week Project:** Design robust MPC using convex optimization

---

## Week 5: Mixed-Integer Programming & Advanced Optimization

### Days 1-3: Mixed-Integer Linear Programming (MILP)
**Theory (6h)**
- Branch and bound algorithm
- Cutting planes
- Logical constraints modeling
- Big-M formulation
- Hybrid systems and MLD models

**Practice (6h)**
- Scheduling problem with MILP
- Model logical constraints
- Use Gurobi/CPLEX for MILP
- Hybrid MPC formulation

**Example Applications:**
- Optimal scheduling
- Facility location
- Job shop scheduling
- Hybrid system control

### Days 4-5: Mixed-Integer Nonlinear Programming (MINLP)
**Theory (4h)**
- MINLP challenges
- Outer approximation
- Branch and bound for MINLP
- Reformulation techniques

**Practice (4h)**
- Solve MINLP using Pyomo or GEKKO
- Compare MINLP vs relaxed NLP
- Application: optimal reactor design

### Days 6-7: Stochastic & Robust Optimization
**Theory (4h)**
- Stochastic programming basics
- Scenario-based optimization
- Chance constraints
- Robust optimization (worst-case)

**Practice (5h)**
- Implement scenario-based MPC
- Solve two-stage stochastic program
- Robust counterpart formulation

**Week Project:** Stochastic MPC for energy management system

---

## Week 6: Integration & Real-World Applications

### Days 1-2: Advanced Control Integration
**Practice-Heavy (8h)**
- Implement full MPC-MHE pipeline
- Real-time considerations
- Code generation (CasADi, ACADO)
- Hardware-in-the-loop basics

**Project:** Real-time MPC for autonomous vehicle path following

### Days 3-4: Optimization in Control Applications
**Case Studies (8h)**
- Energy management (battery optimization)
- Process control (chemical plants)
- Robotics (trajectory optimization)
- Aerospace (spacecraft guidance)

**Exercise:** Choose one application and implement end-to-end

### Days 5-7: Capstone Project
**Choose One:**
1. **Autonomous Quadrotor Control**
   - NMPC for trajectory tracking
   - EKF for state estimation
   - Obstacle avoidance (MILP)
   
2. **Building Energy Management**
   - MPC for HVAC control
   - Economic optimization
   - Demand response with MILP

3. **Multi-Agent System**
   - Distributed MPC
   - Consensus-based estimation
   - Communication constraints

**Deliverables:**
- Working simulation
- Performance analysis
- Documentation
- Presentation of results

---

## Essential Tools & Software

### Programming
- **Python:** NumPy, SciPy, Control Systems Library
- **MATLAB:** Control Toolbox, Model Predictive Control Toolbox
- **CasADi:** For optimal control problems
- **CVXPY/CVX:** Convex optimization
- **Pyomo:** Algebraic modeling for optimization

### Solvers
- **OSQP:** Fast QP solver
- **IPOPT:** Large-scale nonlinear optimization
- **Gurobi/CPLEX:** Commercial MILP solvers (free academic licenses)
- **GEKKO:** Dynamic optimization

---

## Key Resources

### Books (Priority Order)
1. **"Model Predictive Control: Theory and Design"** - Rawlings, Mayne, Diehl
2. **"Convex Optimization"** - Boyd & Vandenberghe (free online)
3. **"Optimal Control Theory"** - Kirk
4. **"Nonlinear Programming"** - Bertsekas
5. **"Kalman Filtering: Theory and Practice"** - Grewal & Andrews

### Online Courses
1. **Underactuated Robotics** - Russ Tedrake (MIT OCW)
2. **Control Bootcamp** - Steve Brunton (YouTube)
3. **Convex Optimization** - Stephen Boyd (Stanford)
4. **Model Predictive Control** - Melanie Zeilinger (YouTube)

### Papers (Must-Read)
1. Mayne et al., "Constrained model predictive control: Stability and optimality"
2. Rao & Rawlings, "Constrained state estimation for nonlinear discrete-time systems"
3. Goodwin et al., "Receding horizon control applied to optimal mine planning"

---

## Weekly Time Breakdown

| Activity | Hours/Week |
|----------|------------|
| Theory Study | 8-10 |
| Coding Practice | 8-10 |
| Projects | 4-6 |
| Reading Papers | 2-3 |
| **Total** | **22-29** |

---

## Assessment Checkpoints

### Week 2 Checkpoint
- [ ] Can derive and implement LQR from scratch
- [ ] Understand Kalman filter update equations
- [ ] Successfully implement basic MPC

### Week 4 Checkpoint
- [ ] Formulate MPC as QP
- [ ] Implement MHE
- [ ] Solve NLP problems with constraints

### Week 6 Final Assessment
- [ ] Complete capstone project
- [ ] Explain trade-offs between control methods
- [ ] Optimize complex systems with multiple objectives

---

## Daily Study Template

**Morning (2-3 hours):**
- Read theory from textbook/papers
- Watch relevant lectures
- Take notes on key concepts

**Afternoon (2-3 hours):**
- Work through derivations
- Implement algorithms
- Debug code

**Evening (1-2 hours):**
- Apply to practice problems
- Review and consolidate learning
- Prepare questions for further study

**Weekend:**
- Deeper project work
- Catch up on challenging topics
- Read research papers

---

## Success Tips

1. **Don't skip the math:** Understanding theory enables better implementation
2. **Code from scratch first:** Use libraries after understanding fundamentals
3. **Visualize everything:** Plot states, controls, cost functions
4. **Start simple:** Master linear before nonlinear, centralized before distributed
5. **Benchmark:** Compare your implementations with standard solvers
6. **Join communities:** Stack Overflow, Reddit r/ControlTheory, Discord groups
7. **Read code:** Study open-source implementations (do-mpc, OSQP, CasADi examples)

---

## Common Pitfalls to Avoid

- Skipping stability analysis
- Ignoring computational complexity
- Not tuning cost function weights properly
- Overlooking constraint feasibility
- Forgetting to validate against simpler methods
- Not testing edge cases and failures

---

## Next Steps After Completion

1. Implement real-time control on hardware (Arduino, Raspberry Pi, dSpace)
2. Explore reinforcement learning connections to optimal control
3. Study advanced topics: differential games, viability theory, safe learning-based control
4. Contribute to open-source control libraries
5. Read cutting-edge research in IEEE TAC, Automatica, IJRNC

---

**Good luck on your intensive learning journey! Remember: understanding comes from doing.**
