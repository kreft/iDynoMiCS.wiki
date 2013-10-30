To model the growth of an `ActiveAgent` in iDynoMiCS we loop through each reaction, finding the cellular mass of the particle catalysing the reaction and the specific reaction rate for that cell. We then loop through all particles in the cell, calculating the new particle mass in one of two different ways depending on whether the reaction is _autocatalytic_ or not.

### Non-autocatalytic reaction dynamics
If a reaction is not autocatalytic then we assume the mass of the catalytic particle is constant throughout the timestep; this is a simplification as it may be changed by other reactions, but it makes calculation a _lot_ easier.

The rate of change of the mass of some particle _P_ due to a reaction with specific rate μ, catalytic particle mass _C_ and yield _Y<sub>P</sub>_, is

_dP/dt = Y<sub>P</sub> C μ_.

This is easily solved to

_P(t) = Y<sub>P</sub> C μ t_

and so from time _t_ to time _(t + Δt)_ we add _Y<sub>P</sub> C μ Δt_ to the particle mass.

### Autocatalytic reaction dynamics
By autocatalytic, we mean that the particle catalysing the reaction is itself changed by the reaction.

The rate of change of the mass of this **catalytic particle** is then

_dC/dt = Y<sub>C</sub> C(t) μ_.

This has solution 

_C(t + Δt) = C(t) e<sup>Y<sub>C</sub> μ Δt</sup>_

and so from time _t_ to time _(t + Δt)_ we add _C(t) (e<sup>Y<sub>C</sub> μ Δt</sup> - 1)_ to the catalytic particle mass.

Now, the rate of change of the mass of **any other particle** due to this reaction is 

_dP/dt = Y<sub>P</sub> C(t) μ_

as before, except that _C_ is no longer constant. Using the formula for _C(t)_ found above,

_dP/dt = Y<sub>P</sub> μ C(t) e<sup>Y<sub>C</sub> μ t</sup>_.

Integrating, we find that

_P(t + Δt) = [Y<sub>P</sub> μ C(t)]/[Y<sub>C</sub> μ] e<sup>Y<sub>C</sub> μ Δt</sup>_ + k,

where _k_ is the constant of integration. By rearranging and setting _Δt = 0_ we find that

_k = P(t) - C(t) Y<sub>P</sub>/Y<sub>C</sub>_,

and so,

_P(t + Δt) = P(t) + C(t) Y<sub>P</sub>/Y<sub>C</sub> (e<sup>Y<sub>C</sub> μ Δt</sup> - 1)_.

From time _t_ to time _(t + Δt)_ we add _C(t) Y<sub>P</sub>/Y<sub>C</sub> (e<sup>Y<sub>C</sub> μ Δt</sup> - 1)_ to the particle mass.

Now, as for the catalytic particle _Y<sub>P</sub> = Y<sub>C</sub>_, and so _Y<sub>P</sub>/Y<sub>C</sub> = 1_, we don't need to worry about calculating these differently. 