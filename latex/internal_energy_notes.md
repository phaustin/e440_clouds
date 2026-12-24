# First law of thermodynamics (Week 2)

**Here are some comments on the material in Thompkins Chapter 1**

## Conservation of energy

Adrian Thompkins (eq. 1.9) writes the first law as:

$$
du = \bar{d} q - \bar{d} w
$$ (eq:internal-energy-notes-firstwh)

(although the bar notation isn't used by AT, it's more informative, since the $\bar{d}$ symbol indicates that only the variable $u$ can actually have a differential. To understand why, it helps to think of the internal energy, which is a state variable (i.e. and instantaneous function of the system) as a *noun* and *heating* and *working* as *verbs*. You can't take derivative of heating and working because they are processes, not variables. You can, however, ask how much energy heating and working contribute to the system over a very short time interval, and write that contributions as $\bar{d} q = q_t dt$ and $\bar{d} w= w_t dt$, where $q_t$ and $w_t$ are the *heating* and *working* rates, with units of $\mathrm{J\,kg^{-1} s^{-1}}$.

When in doubt, you can do any thermodynamic derivation in terms of derivative instead of differentials, and write:

$$
\frac{du}{dt} = q_t - w_t
$$ (eq:internal-energy-notes-first)

or alternatively:

$$
du = q_t dt  - w_t dt
$$ (eq:internal-energy-notes-firstb)

Note that $q_t$ and $w_t$ have the units of a rate (J/kg/s), and are functions. Below, I'll use differentials to derive $c_v$ (see eq. {eq}`eq:internal-energy-notes-cv3` and derivatives to derive $c_p$ ( equation {eq}`eq:internal-energy-notes-hcp` following Bohren and Albecht), so you can see the difference in approach.

Some definitions

> *$q_t$ is the rate of change of internal energy of the system as a consequence of a temperature difference between it and its surroundings*

and $w_t\ (\mathrm{J\,kg\,s^{-1}})$ is the *working rate*:

> *rate of change of internal energy of the system as a consequence of of a force exerted through a distance (positive if work done by the system*

and in another text, ($Q\ (\mathrm{J})$) similarly is defined as :

> *... any spontaneous flow of energy from one object to another caused by a difference in temperature between objects*

Again note the use of flow – this is a process, not a quantity.

and work is also defined as a process or flow ($W\, (\mathrm{J})$):

> *... any other transfer of energy into or out of the system. You do work on a system whenever you push on a piston, stir a cup of coffee, or run current through a resistor.*

**Spoiler alert:** If the above seems a little fuzzy, you can look up the statistical mechanics definition of heat and work. Bottom line is that heat is energy transfer between systems with no change to their energy levels (just changes to the number distribution of particles among those energy levels), where work involves some external change to the systems that does affect the value of the energy levels available to the the system.

(sec:internal-energy-notes-heat-capacity)=
## Heat capacity

For the ideal gas discussed in the Day 2 temperature reading, we know that with 3 translational ($\frac{1}{2}mv_x^2 + \frac{1}{2}mv_y^2 + \frac{1}{2}mv_z^2$) [degrees of freedom](http://en.wikipedia.org/wiki/Degrees_of_freedom_%28physics_and_chemistry%29) a monotomic or diatomic ideal gas has kinetic energy:

$$
u_{monotomic}\ (\mathrm{J\,kg^{-1}})= \#\ of\ molecules/kg \times \left < KE \right >
= \frac{N_A}{M_d} 3 \frac{k T }{2 }
$$ (eq:internal-energy-notes-umono)

where $M_d$ is the mean molecular weight of air as before, and we have divided by $M_d$ to get the *specific internal energy, u $\mathrm{J\,kg^{-1}}$*.

A diatomic gas has additional vibrational and rotational energy. There are two rotational degrees of freedom ($\frac{1}{2} I_1 \omega_1^2 + \frac{1}{2} I_2 \omega_2^2$) (since rotation about the molecular axis has such a small moment of inertia ($I_3$) that it doesn't contribute significant energy) and two vibrational degrees of freedom (vibrational kinetic $\frac{1}{2} m \frac{1}{4} \left ( \frac{dl}{dt} \right)^2$ and potential energy $\frac{1}{2}k (l - l_0)^2$ (see [this Wikipedia discussion](http://en.wikipedia.org/wiki/Equipartition_theorem).

As the web page at <http://en.wikipedia.org/wiki/Heat_capacity> points out, for light molecules like $N_2$ the vibrational energy is suppressed (*frozen out*) at terrestrial temperatures because there is a big jump to the first vibrational energy level for light molecules. That leaves just the two rotational modes, contributing $2 \times \frac{N_A}{M_d} \frac{1 }{2 } k T$ so that the total energy for an $N_2$ $O_2$ gas mixture in thermodynamic equilibrium is

$$
u_{diatomic}\ (\mathrm{J\,kg^{-1}})= \frac{N_A}{M_d} 5 \frac{k T}{2} = c_v T
$$ (eq:internal-energy-notes-udiam)

Plugging in $N_A k$=$R^*$=8314 $\mathrm{J\,kg^{-1}\,K^{-1}}$, and $M_d$=28.97 $\mathrm{kg\,kmol^{-1}}$ I get $c_v$=717 $\mathrm{J\,kg^{-1}\,K^{-1}}$, which agrees with the usual tabulated value. Also, take a look a this this link (scroll down to [(Figure 4)](http://en.wikipedia.org/wiki/Equipartition_theorem).

For dry air at 300 K I get $U= 717 \times 300 = 2.15 \times 10^5\ \mathrm{J\,kg^{-1}}$. This is about the same energy possessed by a 1 kg weight moving at 656 $\mathrm{km\,hr^{-1}}$.

(sec:internal-energy-notes-first-pass-c-v)=
### First pass: deriving $c_v$ using differentials

The constant $c_v$ in {eq}`eq:internal-energy-notes-udiam` is is the heat capacity at constant volume. To see how this is related to the first law and the state variables $\rho$, T and p, write the work done in time $dt$ as $w dt = p dv$, where $v$ is the *specific volume* (i.e. 1/$\rho$), then {eq}`eq:internal-energy-notes-firstb` becomes

$$
q_t dt= du + p dv
$$ (eq:internal-energy-notes-cv1)

Switching to finite differences and assuming constant volume ($dv = 0$):

$$
\frac{q_t \Delta t}{\Delta T} = \frac{\Delta u}{\Delta T}
$$ (eq:internal-energy-notes-cv2)

and taking the limit as $\Delta t,\Delta T \rightarrow 0$

$$
c_v = \frac{\partial{u}}{\partial T}
$$ (eq:internal-energy-notes-cv3)

which is Thompkins 1.20

(*why the partial derivative?*). In words, $c_v$ is the amount of energy required to raise the temperature of the gas by unit temperature, given fixed volume.

Two subtle but important points:

1.  $c_v$ is not a function of volume for an ideal gas, i.e.:

    $$
    \frac{\partial^2 u}{\partial v \partial T} = 0
    $$ (eq:internal-energy-notes-cv4)

2.  From {eq}`eq:internal-energy-notes-udiam` it's clear that $u$ depends only on temperature, so we can change the partial to a total derivative in {eq}`eq:internal-energy-notes-cv3` and write

    $$
    c_v = \frac{du}{dT}
    $$ (eq:internal-energy-notes-cv5)

    or:

    $$
    u = c_v T
    $$ (eq:internal-energy-notes-cv6)

    which (to repeat) is true no matter whether the volume is changing or not.

## enthalpy

It's not often that we get to work with constant volume situations in the atmosphere so $u$ is not conserved even when $q=0$. Also the specific volume $v$ is comparatively hard to measure. More useful than the internal energy in atmospheric thermodynamics is the *specific enthalpy*, $h\ (\mathrm{J\,kg^{-1}})$, defined as:

$$
h  = u + pv
$$ (eq:internal-energy-notes-enthalpy)

Note that the $p v$ term in {eq}`eq:internal-energy-notes-enthalpy` looks like pressure-volume work, and can be interpreted as the work required at constant pressure $p$ to make room for the system with internal energy $u$ (Schroeder p. 149).

Using $h$ we can rewrite the first law ($du/dt = q_t - p dv/dt$) as

$$
\frac{dh}{dt} = q_t   + v \frac{dp}{dt}
$$ (eq:internal-energy-notes-entba)

This is Thompkins eq. 1.25

Taking $dp/dt=0$ in {eq}`eq:internal-energy-notes-entba`, we can say that the heating rate $q_t$ is equal to the time rate of change of enthalpy at constant pressure. Since evaporation and condensation occur at constant pressure we will find $h$ useful when we deal with phase change.

Now expand $h$ in $p,T$ using calculus:

$$
\frac{dh}{dt} = \frac{\partial h}{\partial T} \frac{dT}{dt} +
\frac{\partial h}{\partial p} \frac{dp}{dt}
$$ (eq:internal-energy-notes-hchain)

and substitute {eq}`eq:internal-energy-notes-hchain` into {eq}`eq:internal-energy-notes-entba` to get:

$$
q_t = \frac{\partial h}{\partial T} \frac{dT}{dt} + \left ( \frac{\partial h}{\partial p} - v
\right ) \frac{dp}{dt}
$$ (eq:internal-energy-notes-firsth)

(sec:internal-energy-notes-second-pass-c-p)=
### Second pass: deriving $c_p$ using derivatives

If the pressure is constant, then $dp/dt$=0, and {eq}`eq:internal-energy-notes-firsth` produces the definition of the *heat capacity at constant pressure*:

$$
q_t = c_p \frac{\partial T}{\partial t}\ \mathrm{at\ constant\ pressure}
$$ (eq:internal-energy-notes-hcp)

where:

$$
c_p = \frac{\partial{h}}{\partial T}
$$

Which is Thompkins eq. 1.27.

If you don't like the hand-waving limits I took to get $c_v$ in terms of $u$ in [](#sec:internal-energy-notes-heat-capacity), equation {eq}`eq:internal-energy-notes-cv2` above, you can redo it in the same way as in {eq}`eq:internal-energy-notes-firsth` to get:

$$
q_t = \frac{\partial u}{\partial T} \frac{dT}{dt} + \left ( \frac{\partial u}{\partial v} + p
\right ) \frac{dv}{dt}
$$ (eq:internal-energy-notes-firstu)

and taking constant volume ($dv/dt=0$):

$$
\begin{aligned}
c_v &= \frac{\partial{u}}{\partial T} \\
q_t &= c_v \frac{\partial T}{\partial t}\ \mathrm{at\ constant\ volume}
\end{aligned}
$$ (eq:internal-energy-notes-ucv)

This derivation is a little longer than the one in Thompkins, but it doesn't rely on any confusing combinations state variables and processes like this one in Thompkins eq. 1.17:

$$
c_p =  \left ( \frac{ \partial q}{ \partial T} \right )_P
$$ (eq:internal-energy-notes-bizarre)

which tend to make mathematicians queasy, given what we've already said about $\bar{d} q$ not being a perfect differential.

(sec:internal-energy-notes-gibbs-phase-rule)=
### Gibbs phase rule

In the same way note from the definition of $h$ in {eq}`eq:internal-energy-notes-enthalpy` that it also depends only on temperature for an ideal gas (*why?*). We can also show that $c_p$ is roughly independent of temperature (and pressure) so {eq}`eq:internal-energy-notes-hcp` can be integrated to obtain:

$$
h \approx c_p T
$$

How are $c_v$ and $c_p$ related? Recall the first law

$$
q_t\, dt = du + w dt
$$

and substituting in pressure work:

$$
q_t\, dt = du + p dv = c_v dT + p dv = c_v + d(p v ) - v dp
$$

But also note that the intensive form of the ideal gas law is:

$$
p v = R_d T
$$ (eq:internal-energy-notes-eqstate)

which implies

$$
d (p v) =  R_d dT
$$ (eq:internal-energy-notes-deqst)

Where $R_d=287 \mathrm{J\,K^{-1}\,kg^{-1}}$ as before.

This means:

$$
\begin{aligned}
q_t\, dt &= (c_v + R_d) \frac{dT}{dt} - v \frac{dp}{dt} \\
q_t\, dt &= c_p \frac{dT}{dt} - v \frac{dp}{dt} \\
q_t, dt &= \frac{dh}{dt} - v \frac{dp}{dt}
\end{aligned}
$$ (eq:internal-energy-notes-firstlawc)

which implies that

$$
c_p = (c_v + R_d)
$$ (eq:internal-energy-notes-intengas)

Can you explain physically why $c_p > c_v$? For dry air, $c_p = 1004\ \mathrm{J\,kg^{-1}\,K^{-1}}$, while $c_v = 717\ \mathrm{J\,kg^{-1}\,K^{-1}}$.

Note that I only need two independent coordinates (e.g. $T$ and $p$) to specify this single-phase system as long as mass is conserved.

That's because I've got five quantities ($p$, $V$, $m$, $T$ and $\rho$) and three constraints:

$$
\begin{aligned}
m &= constant \\
\rho &= m/V \\
p &= f(V,T)\ \mathit{equation\ of\ state}
\end{aligned}
$$ (eq:internal-energy-notes-constraints)

This relationship between independent parameters (*degrees of freedom*) and the number of phases/components in the system is known as the *Gibb's phase rule*, and we'll discuss it in more detail below.

(sec:internal-energy-notes-static-energy)=
## Static energy and potential temperature

Once again, recall the hydrostatic equation:

$$
dp = -\rho g dz
$$ (eq:internal-energy-notes-hydro)

Using {eq}`eq:internal-energy-notes-hydro` we can go back to the first law and show why enthalpy is a very useful quantity, especially to atmospheric modelers. Inserting {eq}`eq:internal-energy-notes-hydro` into {eq}`eq:internal-energy-notes-firstlawc` gives:

$$
q_t dt = dh + g dz
$$ (eq:internal-energy-notes-firstlawh)

If there is no heating (i.e. the process is *adiabatic* then $q = 0$ and we can integrate {eq}`eq:internal-energy-notes-firstlawh` to get a *conservation equation* for the *dry static energy $h_d$*:

$$
s_d = h_{dry\ air} + gz = constant
$$ (eq:internal-energy-notes-cons)

(compare Thompkins eq. 1.43, p. 13). This conservation makes $h_d$ a useful tracer, since changes to $h_d$ have come come from some diabatic process (radiation, evaporation), and can't come from simply lifting or sinking air.

Note also that $gz$ is just the *potential energy per kilogram*. So as the parcel decreases or increases its altitude, energy is moving between potential and internal, while $h_d$ is staying the same.

We can also take {eq}`eq:internal-energy-notes-cons` apart to get an equation for the *dry adiabatic lapse rate*:

$$
\begin{aligned}
c_p \frac{dT}{dz} &= -g \\
\frac{dT}{dz} &= \Gamma_d = -\frac{g}{c_p} \approx -9.8\ \mathrm{K\,{km^{-1}}}
\end{aligned}
$$ (eq:internal-energy-notes-drylapse)

What if we want to work with pressure instead of height? Then rewrite {eq}`eq:internal-energy-notes-firstlawc` using the equation of state to get:

$$
q_t dt = c_p dT - \frac{R_d T}{p} dp
$$ (eq:internal-energy-notes-poten1)

(note the lack of virtual temperature – this is for dry air).

Again, if $q=0$,

$$
\begin{aligned}
c_p \frac{dT}{T} &= R_d \frac{dp}{p} \\
c_p  d\log{T} &= R_d d \log {p}
\end{aligned}
$$ (eq:internal-energy-notes-adiathetb)

Integrating both sides of {eq}`eq:internal-energy-notes-adiathetb` from the surface, with (temperature, pressure) given by $(\theta, p_0)$ to a lower pressure $p$ and lower (why?) temperature $T$ gives *Poisson's equation* (Thompkins 1.37):

$$
\frac{c_p}{R_d} \log \left ( \frac{T}{\theta} \right ) = \log \left ( \frac{p}{p_0} \right )
$$ (eq:internal-energy-notes-poisson)

Equation {eq}`eq:internal-energy-notes-poisson` defines the *potential temperature*, $\theta$ which is conserved for adiabatic ascent/descent:

$$
\theta =  T \left ( \frac{p_0}{p} \right )^{R_d/c_p} =
T \left ( \frac{p_0}{p} \right )^{(c_p - c_v)/c_p} =
T \left ( \frac{p_0}{p} \right )^{\frac{\gamma - 1}{\gamma}}
$$ (eq:internal-energy-notes-pottemp)

where $\gamma = c_p/c_v$. Like $s_d$, $\theta$ is constant for a dry adiabatic process.

Problem: show in the same way as the above that another conservation relation exists for the specific volume, i.e.:

$$
p v^\gamma = constant
$$ (eq:internal-energy-notes-specvol)

for adiabatic processes.
