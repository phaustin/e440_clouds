# Entropy: notes on Thompkins Section 1.9

Atsc405: Discussion of Thompkins Section 1.9

(sec:entropy-2nd-law-continued)=
## 2nd law

First law in pressure coords:

$$
q_t dt = c_p dT - \frac{R_d T}{p} dp
$$ (eq:entropy-poten1)

Instead of setting $q_t=0$ we could also have divided {eq}`eq:entropy-poten1` by the temperature $T$ and gotten:

$$
\frac{q_t dt}{T} = c_p \frac{dT}{T} - R_d \frac{dp }{p}
$$ (eq:entropy-poten2)

Note the connection between {eq}`eq:entropy-poten2` and the second law:

$$
d\phi \geq \frac{q_t dt}{T}
$$ (eq:entropy-2nd)

where the $=$ sign holds if the process is reversible.

You should be able to show to show using the definition of $\theta$ that:

$$
c_p \frac{d\theta}{\theta} = c_p \frac{dT}{T} - R_d \frac{ dp }{p}
$$ (eq:entropy-difftheta)

Putting {eq}`eq:entropy-difftheta` together with {eq}`eq:entropy-poten2` and {eq}`eq:entropy-2nd` we have the atmospheric version of the 2nd law of thermodynamics for dry air:

$$
d\phi=  c_p d \log\theta = c_p \frac{dT}{T} - \frac{R_d }{p} dp \geq \frac{q_t dt}{T}
$$ (eq:entropy-atsc2nd)

or integrating between two states 0 and 1:

$$
\phi_1 - \phi_0=  c_p  \log \frac{\theta_1}{\theta_0}
$$ (eq:entropy-atsc3rd)

In other words, {eq}`eq:entropy-atsc2nd` is saying that *the potential temperature $\theta$ is just another name for the entropy of dry air*. It's important to note that I can do this integration even if the physical process linking state 0 to state 1 was irreversible (why?). Another way of saying this is to note that the rhs of {eq}`eq:entropy-poten2` is always equal to $d\phi$, while the lhs=$d\phi$ only for reversible processes. We'll come back to this point later in the course.
