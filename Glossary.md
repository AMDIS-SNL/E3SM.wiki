## Atmospheric modeling terms

Atmospheric models rely on _process splitting_, where the forcing terms for the PDEs are split into two types:

$$ \frac{dU}{dt} = H(U) + P(U)$$

where $H(U)$ represents the known dynamics and includes the usual Euler equation terms such as the pressure gradient and gravity, and $P(U)$ represents physical parameterizations of sub-grid scale processes such as turbulence, or external forcing not included in the PDE, such as solar radiation.

### Dynamics

Physical processes explicitly represented by the equations of fluid motion. Examples include the Coriolis force and the pressure gradient force. For this project, dynamics are defined in [Taylor et al., _JAMES_ (2020)](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2019MS001783).

### Physics

Short for "physical parameterizations" of processes that are either unrepresented by the dynamics equations (e.g., solar radiation) or unresolved by the dynamics' discretization (e.g., turbulence).

## Differential equations

We are concerned with systems of equations of the form 

$$ \frac{dU}{dt} = F(U),$$

and we are decomposing the right hand side dynamics, $F$, in to a "dynamics" and "physics."  In the terminology of dynamical systems, the right hand side $F$ is the _vector field_.   It is associated with a trajectory $U(t)$, when solved.   In a time-discretized setting, trajectories are approximated by the _flow_ or _flow map_, $U_{n+1} = \Phi(U_n)$.

### Tendency

A right-hand side term for a differential equation. For example, in the equation

$$\frac{dU}{dt} = H(U) + P(U) \tag{1}$$

both $H(U)$ and $P(U)$ represent or provide tendencies.  In our case, $H(U)$ provides the _dynamics_ tendencies, which we associate with Homme, and $P(U)$ provides the physics tendencies, which we are planning to replace with a neural network.  Tendencies correspond to dynamical systems' vector fields.

### Adjustment or update

An adjustment, or update, to the current discrete state. For example, if equation (1) is solved with a simple forward Euler time integration,

$$U_{n+1} = U_n + \Delta t\left(H(U_n) + P(U_n)\right)$$

then the adjustment/update is $U_{n+1} - U_n = \Delta t\left(H(U_n) + P(U_n)\right)$.  Adjustments/updates are applied directly to the trajectory or flow.