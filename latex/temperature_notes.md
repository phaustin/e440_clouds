# Temperature and the kinetic theory of gasses

## Kinetic theory of gasses

*This is a simpler version of the derivation that appears on p. 188 of the PHYS 203 text*

What is temperature? For an ideal dilute (i.e. no intermolecular attraction) monotomic gas, it turns out that temperature is proportional to the kinetic energy of the atoms. To see this start with the ideal gas law (taken as experimental fact):

$$
pV= nR^* T
$$ (eq:temperature-notes-state)

where $p$ is the pressure, $V$ the volume, $n$ the number of moles, $R^*$ the universal gas constant (8314 $\mathrm{J\,Kmole^{-1}\,K^{-1}}$).

But where does {eq}`eq:temperature-notes-state` come from?

Suppose we have a container of length $L$, area $A$ and therefore volume $V=AL$, filled with several moles of hydrogen atoms traveling with velocity $\vec{v}=v_x \vec{i} + v_y \vec{j} + v_z \vec{k}$.

If the volume is large enough so that the atoms occupy a negligible fraction (**why this restriction?**), then in the x dimension for a single molecule Newton's second law gives:

$$
\begin{aligned}
F_x &= \frac{d((mv)_x)}{dt} \approx \frac{\Delta((mv)_x)}{\Delta t} \\
\Delta (mv)_x &= mv_x - m(-v_x) = 2mv_x \\
\Delta t &= \frac{2 L}{v_x}
\end{aligned}
$$ (eq:temperature-notes-secondb)

where $m$ is the mass of a molecule. **Why is $2L$ the appropriate length here?**

Now use {eq}`eq:temperature-notes-secondb` to get the force in the x direction, averaged over all molecules. We want to do an *ensemble* (or probability) average. It can be shown that the molecular speeds $v$ follow *Maxwell's distribution*:

$$
f(v) = C  v^2 \exp(-m v^2 /(2 k T))
$$ (eq:temperature-notes-maxwell)

where $k$ is Boltzman's constant, $T$ is the temperature and $C=\sqrt{\frac{2}{\pi}\left(\frac{m}{kT}\right)^3}$ and $f(v)dv$ is the probability that a speed is in the range $v \rightarrow v + dv$.

So use this to define the ensemble average speed as:

$$
\left < v \right > = \int_0^\infty v f(v) dv
$$ (eq:temperature-notes-ensemble)

Note that {eq}`eq:temperature-notes-ensemble` is one-sided (it gives the distribution of molecular speeds, not velocities and speed is never negative). We assume the speed distribution speed distribution is both *isotropic* (independent of direction) and *homogeneous* (independent of position).

For one molecule of mass $m$ the average force during a collision with a wall is:

$$
\left < F_x \right > = \left < \frac{2 m v_x}{2\frac{L}{v_x}} \right >
= \left < \frac{m(v_x)^2}{L} \right >
$$ (eq:temperature-notes-avg)

And for n moles with $N_A$ molecules per mole we get the total force and the force/area (pressure) because we have averaged over a long enough time for every molecule to hit the right wall exactly once. **Question: but what about collisions with other molecules?**:

$$
\begin{aligned}
\sum \left < F_x \right > &= \frac{n N_A m \left < (v_x)^2 \right >}{L} \\
p &= \frac{\sum \left < F_x \right > }{A} = \frac{nN_A m \left < (v_x)^2 \right >}{V}
\end{aligned}
$$ (eq:temperature-notes-press1)

You should be able to use {eq}`eq:temperature-notes-ensemble` to show that:

$$
\left < v^2 \right > =   \left < v_x^2 + v_y^2 + v_z^2 \right > =
\left < v_x^2 \right >  +  \left < v_y^2 \right > + \left < v_z^2 \right > = 3 \left < v_x^2 \right >
$$ (eq:temperature-notes-3comp)

Inserting {eq}`eq:temperature-notes-3comp` into {eq}`eq:temperature-notes-press1` and rearranging gives:

$$
\begin{aligned}
pV &= \frac{1}{3} n N_A m \left < v^2  \right > = \frac{2}{3} n N_A
(\frac{1}{2} m \left < v^2 \right >) \\
&= \frac{2}{3} n N_A \left < KE \right >
\end{aligned}
$$ (eq:temperature-notes-pv2a)

where KE is the kinetic energy and we've just got the ideal gas law in disguise.

Substituting {eq}`eq:temperature-notes-state` into {eq}`eq:temperature-notes-pv2a` gives

$$
\begin{aligned}
\frac{2}{3} n N_A \left < KE \right > &= n R^* T \\
\left < KE \right > &= \frac{3}{2} \frac {R^*}{N_A} T = \frac{ 3}{2} kT
\end{aligned}
$$ (eq:temperature-notes-pv3)

$k$ is *Boltzman's constant (again)*. The smallest unit of thermal energy that our system can have is $\frac{ 1}{2} k T$

According to {eq}`eq:temperature-notes-pv3`, temperature is proportional to the translational kinetic energy for this monotomic gas. We've connected thermal energy with Newton's 2nd law. How does this compare with other definitions?

- Temperature: (A measure of the tendency of an object to spontaneously give up energy to its surroundings)

- Heat: (Spontaneous flow of energy from one object to another caused by a difference in temperature)

- Work: (Any transfer of energy into or out of a system not due to temperature differences)

These three definitions are correct, but make no mention of the fact that the gas is made of atoms. This is the difference between *statistical mechanics* and *classical thermodynamics*.

A final point: we've only counted translational kinetic energy, because our atoms can't store energy by rotating or vibrating. We'll account for those two forms of internal energy later on.
