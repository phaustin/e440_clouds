# Liquid water static energy

(sec:thermo-thermodynamics)=
## Thermodynamics

It's a good idea to work with thermodynamic variables that are conserved under a known set of conditions, since they can act as passive tracers and provide information about the physical processes acting on the domain. In particular, we have available:

1.  *Conservation of mass*

2.  *Conservation of momentum (newton's 2nd law)*

3.  *Conservation of energy (first law)*

4.  *Conservation of entropy (second law)*

The conditions we're interested in are horizontal and vertical displacement on time scales that are too short to be affected by radiation.

(sec:thermo-conservation-mass)=
### Conservation of mass

Starting with conservation of mass, we assume that in the absence of precip/evaporation the *total water mixing ratio*, defined as $q_T$ = kg ($H_2O$)/kg (moist air), is conserved as a parcel moves, because while the volume, pressure and temperature all change, the mass remains constant (in the absence of mixing in regions with varying $r_v$), so:

$$
\frac{d q_T}{dt} = 0
$$ (eq:thermo-masscons)

if mass is conserved and there is no condensation evaporation.

(sec:thermo-conservation-energy)=
### Conservation of energy

What about a conserved energy variable? A good choice is the *dry static energy*, $h_d$, which is conserved for adiabatic motion in a hydrostatic atmosphere. To see why this is true, recall the definition of the first law:

$$
\frac{du}{dt} = q - w
$$ (eq:thermo-firstwh)

where $u$ is the specific internal energy ($\mathrm{J\,kg^{-1}}$) and $q$ and $w$ ($\mathrm{J\,kg^{-1}\,s^{-1}}$) are respectively the rates at which the parcel is heated and work is done *by* the parcel. In all the problems in this course, we will only be concerned with the pressure-volume working rate, which is defined by:

$$
w = p \frac{d \alpha}{dt}
$$ (eq:thermo-pvwork)

where $\alpha$ ($\mathrm{m^{3}\,kg^{-1}}$), the specific volume, is $1/density$ = $1/\rho$ .

It's not often that we get to work with constant volume situations in the atmosphere. More useful than the internal energy in atmospheric thermodynamics is the *specific enthalpy*, $h\ (\mathrm{J\,kg^{-1}})$, defined as:

$$
h  = u + p\alpha
$$ (eq:thermo-enthalpy)

Note that the $p \alpha$ term in {eq}`eq:thermo-enthalpy` looks like pressure-volume work, and can be interpreted as the work required at constant pressure $p$ to make room for the system with internal energy $u$[^1].

Using $h$ we can rewrite the first law ($du/dt = q - p d\alpha/dt$) as

$$
\frac{dh}{dt} = q   + \alpha \frac{dp}{dt}
$$ (eq:thermo-entba)

Taking $dp/dt=0$ in {eq}`eq:thermo-entba`, we can say that the heating rate $q$ is equal to the time rate of change of enthalpy at constant pressure. Since evaporation and condensation occur at constant pressure we will find $h$ useful when we deal with phase change.

Now expand $h$ in $p,T$ using the chain rule:

$$
\frac{dh}{dt} = \frac{\partial h}{\partial T} \frac{dT}{dt} +
\frac{\partial h}{\partial p} \frac{dp}{dt}
$$ (eq:thermo-hchain-1)

and substitute {eq}`eq:thermo-hchain-1` into {eq}`eq:thermo-entba` to get:

$$
q = \frac{\partial h}{\partial T} \frac{dT}{dt} + \left ( \frac{\partial h}{\partial p} - \alpha
\right ) \frac{dp}{dt}
$$ (eq:thermo-firsth)

If the pressure is constant, then $dp/dt$=0, and {eq}`eq:thermo-firsth` produces the definition of the *heat capacity at constant pressure*:

$$
\begin{aligned}
c_p &= \frac{\partial{h}}{\partial T} \\
q &= c_p \frac{\partial T}{\partial t}\ \mathrm{at\ constant\ pressure}
\end{aligned}
$$ (eq:thermo-hcp)

For dry air $c_{pd} = 1004\ \mathrm{J\,kg^{-1}\,K^{-1}}$.

Also, thermodynamics tells us that over the range of atmospheric temperatures and pressure $\partial h/\partial p \approx 0$, so using {eq}`eq:thermo-firsth` and and {eq}`eq:thermo-entba` we can get:

$$
\frac{dh}{dt} = c_p \frac{dT}{dt}
$$ (eq:thermo-enthal)

since $c_p$ depends only very weakly on pressure.

Now what about $dp/dt$ in {eq}`eq:thermo-entba` for the case of vertical motion? For the boundary layer, it is a very good approximation to assume *hydrostatic balance*, which is the statement that an the vertical pressure differential across a layer provides exactly the amount of force necessary to balance gravity:

```{figure} figures/hydro.png
:label: fig:thermo-hydro

hydrostatic balance for a $1 \times dz\ \mathrm{m^3}$ layer
```

In symbols, the balance shown by [](#fig:thermo-hydro) implies that:

$$
\frac{dp}{dt} = - \rho g \frac{dz}{dt}
$$ (eq:thermo-hydro)

*Question: is this the same pressure p as the local pressure given by the equation of state: $p=\rho R_d T$?*

Substituting {eq}`eq:thermo-hydro` into {eq}`eq:thermo-entba` and recognizing that $\alpha \rho$=1, the first law in the case of hydrostatic balance becomes:

$$
\frac{dh}{dt} = q - g \frac{dz}{dt}
$$ (eq:thermo-first2)

In particular, if the heating rate $q$=0, then:

$$
\frac{dh}{dt} +  g \frac{dz}{dt} = \frac{d h_d}{dt} =  0
$$ (eq:thermo-first3)

defines a conservation equation for the *dry static energy* $h_d$, where:

$$
h_d = h + gz
$$ (eq:thermo-hd)

This conservation makes $h_d$ a useful tracer, since changes to $h_d$ have to come from some diabatic process (radiation, evaporation), and can't come from simply lifting or sinking air.

Note also that $gz$ is just the *potential energy per kilogram*. So as the parcel decreases or increases its altitude, energy is moving between potential and internal, while $h_d$ is staying the same.

We can also take {eq}`eq:thermo-first3` apart to get an equation for the *dry adiabatic lapse rate*:

$$
\begin{aligned}
\frac{dh_d}{dt} &=   c_p \frac{dT}{dt} -g \frac{dz}{dt} = 0 \\
\mathrm{so}\ \frac{dT}{dz} &= \Gamma_d = -\frac{g}{c_p} \approx -9.8\ \mathrm{K\,{km^{-1}}}
\end{aligned}
$$ (eq:thermo-drylapse)

which is the rate at which internal energy is converted to potential energy during adiabatic ascent.

(sec:thermo-conservation-entropy)=
### Conservation of entropy

First remember that the 2nd law of thermodynamics relates the entropy $\phi$ to the heating rate $q$ and temperature $T$:

$$
\frac{d\phi}{dt} \geq \frac{q}{T}
$$ (eq:thermo-second)

where the $>$ sign holds when the process is *irreversible*.

Also note that the equation of state for dry air is given by:

$$
p = \rho R_d T
$$ (eq:thermo-eos)

where $R_d$ (287 $\mathrm{J\,kg^{-1}\,K^{-1}}$) is the gas constant for dry air.

So divide {eq}`eq:thermo-entba` by $T$ and rewrite the first law as:

$$
\frac{q}{T}  = \frac{1}{T} \left ( \frac{dh}{dt} - \alpha \frac{dp}{dt} \right ) =
\frac{c_p}{T} \frac{dT}{dt} - \frac{R_d T}{T\, p} \frac{dp}{dt} =
\frac{c_p}{T} \frac{dT}{dt} - \frac{R_d }{ p} \frac{dp}{dt} \leq \frac{ds}{dt}
$$ (eq:thermo-poten1)

where I've also included invoked the second law to relate this to $s$.

Again, if the process is adiabatic then $q=0$,

$$
\begin{aligned}
c_p \frac{1}{T} \frac{dT}{dt} &= \frac{R_d}{p} \frac{dp}{dt} \\
c_p  d\log{T} &= R_d d \log {p}
\end{aligned}
$$ (eq:thermo-adiathetb)

Integrating both sides of {eq}`eq:thermo-adiathetb` from the surface, with (temperature, pressure) given by $(\theta, p_0)$ to a lower pressure $p$ and lower (why?) temperature $T$ gives *Poisson's equation*:

$$
\frac{c_p}{R_d} \log \left ( \frac{T}{\theta} \right ) = \log \left ( \frac{p}{p_0} \right )
$$ (eq:thermo-poisson)

Equation {eq}`eq:thermo-poisson` defines the *potential temperature*, $\theta$ which is conserved for adiabatic ascent/descent (BLM 1.5.1c):

$$
\theta =  T \left ( \frac{p_0}{p} \right )^{R_d/c_p} =
T \left ( \frac{p_0}{p} \right )^{(c_p - c_v)/c_p} =
T \left ( \frac{p_0}{p} \right )^{\frac{\gamma - 1}{\gamma}}
$$ (eq:thermo-pottemp)

where $R_d/c_p = 287/1004 =0.286$ and $\gamma = c_p/c_v$.

Like $h_d$, $\theta$ is constant for a dry adiabatic process. To see this first differentiate {eq}`eq:thermo-pottemp` to get:

$$
\frac{c_p}{\theta} \frac{d \theta} {dt} =  \frac{c_p}{T} \frac{dT}{dt} - \frac{R_d }{ p} \frac{dp}{dt}
$$ (eq:thermo-differ)

Then use {eq}`eq:thermo-poten1` to show that:

$$
\frac{c_p}{\theta} \frac{d \theta} {dt} = \frac{d\phi} {dt} \geq \frac{q}{T}
$$ (eq:thermo-thetaiss)

and if $q$=0 and the process is reversible, both $\theta$ and $\phi$ are constant.

This means that there's a one to one relationship between $\theta$ and the entropy $\phi$:

$$
d\phi = c_p \frac{d \theta}{\theta}
$$ (eq:thermo-entrop1)

or

$$
\phi \propto  c_p \log \theta
$$ (eq:thermo-entrop2)

(sec:thermo-liquid-water-static)=
## Liquid water static energy

Once we introduce water vapor and liquid water, we're dealing with a new mixture that can't be described by the ideal gas equation. It does have an enthalpy $H$ (J):

$$
H=m_d h_d + m_v h_v + m_l h_l
$$ (eq:thermo-hmix)

where $m$ stands for mass, $H$ is the total enthalpy (J) and $h_x$ ($\mathrm{J\,kg^{-1}}$) is the specific enthalpy where subscripts $x=(d,v,l)$ respectively denote dry air, water vapor and liquid water.

We will assume that the mass of dry air stays fixed, and write the specific enthalpy of the mixture as:

$$
h = H/m_d\ \mathrm{J\,kg^{-1}}
$$ (eq:thermo-mix)

Note that the total entropy still obeys the first law:

$$
q\,dt= dh - \alpha dp
$$ (eq:thermo-first)

But what is $dh$? Calculus says:

$$
dH = \frac{\partial H}{\partial T} dT +
\frac{\partial H}{\partial p} dp +
\frac{\partial H}{\partial m_v} d m_v +
\frac{\partial H}{\partial m_l} d m_l
$$ (eq:thermo-hchain-2)

And by the definition of the heat capacity:

$$
\frac{\partial H}{\partial T} = m_d c_{pd} + m_v c_{pv} + m_l c_l
$$ (eq:thermo-partialt)

Which, after dividing through by $m_d$, produces the heat capacity of the mixture, $c_p\ (\mathrm{J\,kg^{-1}\,K^{-1}})$:

$$
\frac{\partial h}{\partial T} =  c_{pd} + r_v c_{pv} + r_l c_l =
c_p
$$ (eq:thermo-partialtspec)

The second term in {eq}`eq:thermo-hchain-2`, $\frac{\partial H}{\partial p}=0$ to an excellent approximation (remember that $H=U + PV$), and looking at {eq}`eq:thermo-hmix` it's apparent that $\frac{\partial H}{\partial m_v}=h_v$ and $\frac{\partial H}{\partial m_l}=h_l$, yielding a new version of {eq}`eq:thermo-hchain-2`:

$$
dh = c_p dT +
h_v d r_v +
h_l d r_l
$$ (eq:thermo-newh)

We'll start with the simplest scenario: the total water mass is conserved and the mixture is at its saturation mixing ratio $r_{sat} = \epsilon e_s(T)/(p - e_s(T))$. Then the total water mass $m_t=m_v + m_l$ satisfies $d m_t = 0 = d m_v + d m_l = d m_s + dm_l = d r_{sat} + d r_l$, so that $dr_v = d r_{sat} = - d r_l$ and {eq}`eq:thermo-newh` becomes:

$$
dh = c_p dT +
(h_v - h_l) d r_{sat} = c_p dT + l_v d r_{sat}
$$ (eq:thermo-newhsat)

where $l_v\ (\mathrm{J\,kg^{-1}}) = h_v - h_l$ is called the *enthalpy of evaporation* or the *latent heat*. It represents the energy needed to break a liquid water molecule away from its neighbors and send it into the vapor phase. It takes about 2.5 $\times 10^{6}\ \mathrm{J}$ to evaporate a kg of water at 0 $\mathrm{^\circ C}$.

Note that because the mass of water is conserved, I could just as well write {eq}`eq:thermo-newhsat` as:

$$
dh = c_p dT  - l_v dr_l
$$ (eq:thermo-newhsatb)

I could also go through the steps above for a more general mixture of droplets, rain and ice and get the expression for enthalpy used in Khairoutdinov and Randall:

$$
dh = c_p dT +
c_p dT - l_v (dr_l + dr_r) - l_s (dr_i + dr_s + dr_g)
$$ (eq:thermo-newhsatkr)

Since $dh$ is still the enthalpy, it has to obey the first law:

$$
\frac{dh}{dt} = q - \alpha \frac{dp}{dt}
$$ (eq:thermo-newhsatkr2)

or if we have hydrostatic balance:

$$
\frac{dh}{dt} + g\frac{dz}{dt}  = q
$$ (eq:thermo-newhsatkr3)

Note that {eq}`eq:thermo-newhsatkr3` can be rearranged to give the saturated moist adiabatic lapse rate with q=0:

$$
ds_v =  dh + g dz   = c_p dT + l_v d r_{sat} + g dz = 0
$$ (eq:thermo-newhsatkr3b)

Equation {eq}`eq:thermo-newhsatkr3b` defines the *moist static energy*, $s_v$, which is conserved for adiabatic ascent.

Integrating {eq}`eq:thermo-newhsatkr3b` gives

$$
s_v = c_p T + l_v r_v + g z
$$ (eq:thermo-newhsatkr3e)

Again, since total water is conserved, we are also free to define the *liquid water static energy, $s_l$*:

$$
ds_l =  dh + g dz   = c_p dT - l_v d r_l + g dz = 0
$$ (eq:thermo-newhsatkr3c)

Integrating {eq}`eq:thermo-newhsatkr3c` gives

$$
s_l = c_p T - l_v r_l + g z
$$ (eq:thermo-newhsatkr3d)

How much does condensation heating change the dry adiabatic lapse rate? We can calculate this:

$$
dh + g dz  = c_p dT + l_v d r_{sat} + g dz = 0
$$ (eq:thermo-newhsatkr4)

$$
\frac{dh}{dz}= c_p \frac{dT}{dz} + l_v \frac{d r_{sat}}{dz} =  -g
$$ (eq:thermo-newhsatkr5)

$$
\frac{dh}{dz}= c_p \frac{dT}{dz} + l_v \frac{d r_{sat}}{dT} \frac{dT}{dz} =  -g
$$ (eq:thermo-newhsatkr6)

$$
\frac{dT}{dz} = - \left ( \frac{g}{c_p}  \right ) \left ( \frac{1}{1 + l_v \frac{d r_{sat}}{dT}}
\right )
$$ (eq:thermo-newhsatkr6b)

For typical midlatitude conditions, the evaporation and condensation of water reduces the magnitude of $dT/dz$ from about -10 $\mathrm{K/km}$ to -6 $\mathrm{K/km}$.

(sec:thermo-moist-entropy)=
## Moist entropy

We can divide {eq}`eq:thermo-first` by $T$ and substitute {eq}`eq:thermo-newh` for $dh$ to get the entropy of the mixture:

$$
ds = \frac{q dt}{T} = \frac{c_p}{T} dT + \frac{l_v}{T} d r_{sat} -
\frac{R_d}{p} dp
$$ (eq:thermo-s)

Note that we have made the approximation that $\alpha$, the specific density, is about the same for moist and dry air. You'll integrate {eq}`eq:thermo-s` numerically using python, but for now we can make some progress by using the approximation that

$$
\frac{l_v}{T} d r_{sat} \approx d \left ( \frac{l_v r_{sat}}{ T} \right )
$$ (eq:thermo-lvapprx)

(note that this is not a good approximation (errors of about 30% at high temperature, but fortuitously there's cancellation in the neglected terms that makes it nearly exact, we'll derive the full version later in the course)

We'll also need the result from the entropy notes that:

$$
c_p \frac{d\theta}{\theta} = c_p \frac{dT}{T} - R_d\frac{dp}{p}
$$ (eq:thermo-theta)

Substituting {eq}`eq:thermo-theta` and {eq}`eq:thermo-lvapprx` into {eq}`eq:thermo-s`, and taking the adiabatic case ($q=0$) gives a a differential equation for the potential temperature under an adiabatic transformation:

$$
c_p \frac{ d \theta}{\theta} = - \frac{l_v}{T} d r_{sat} \approx - d \left ( \frac{l_v r_{sat}}{ T} \right )
$$ (eq:thermo-thetaode)

As usual, I can fatten and thin {eq}`eq:thermo-thetaode` to get an equation for the change in $\theta$ wrt, say, height, for an adiabatic parcel:

$$
\frac{ d \log \theta}{dz} = - \frac{l_v}{c_ p T}\frac{ d r_{sat}}{dz}
$$ (eq:thermo-dheight)

*Convince yourself that {eq}`eq:thermo-dheight` implies that $\theta$ increases with height along a moist adiabat*. We can integrate {eq}`eq:thermo-dheight` to give $\theta$ as a function of height (or equivalently, pressure or time). Since $dr_l$ = $-dr_{sat}$, {eq}`eq:thermo-dheight` is equivalent to:

$$
\frac{ d \log \theta}{dz} = \frac{l_v}{c_ p T}\frac{d r_l}{dz}
$$ (eq:thermo-dheightl)

There are quite a few different ways to label {eq}`eq:thermo-dheight` or {eq}`eq:thermo-dheightl` but they all provide different names for the same adiabat. In this course we'll use either the *equivalent potential temperature* $\theta_e$, the *liquid water potential temperature* $\theta_l$ or the *wet bulb potential temperature* $\theta_w$. To find the $\theta_e$ label use {eq}`eq:thermo-lvapprx` and integrate the approximate equation from a height where the temperature is so cold that effectively $r_{sat}^\prime$ = 0, down to the height of interest, where $r_{sat}^\prime = r_w$:

$$
\int_{{\theta_e}}^\theta d \log \theta^\prime =
\int_0^{r_{sat}} d \left ( - \frac{l_v r_{sat}^\prime}{c_p T} \right )
$$ (eq:thermo-thetae0)

Since both sides are perfect differentials we can immediately write down {eq}`eq:thermo-thetae0` as:

$$
\log \left ( \frac{\theta}{{\theta_e}} \right ) = -\frac{l_v r_{sat}}{c_p T}
$$ (eq:thermo-thetae1)

or:

$$
\theta_e = \theta \exp \left ( \frac{l_v r_{sat}}{c_p T} \right )
$$ (eq:thermo-thetae2)

I'll leave it to you to show by the same approach that {eq}`eq:thermo-dheightl` can be integrated to give:

$$
\theta_l = \theta \exp \left ( - \frac{l_v r_l}{c_p T} \right )
$$ (eq:thermo-thetal)

One especially useful feature of $\theta_e$ is that it is approximately constant for precipitating parcels, because $r_l$ doesn't appear in {eq}`eq:thermo-s`, except as a small term in the mixture heat capacity $c_p$. In contrast $\theta_l$ assumes implicitly that there is no precipitation along the vertical integration, since we assume $dr_l = dr_{sat}$ everywhere. The advantage of $\theta_l$ is that it reduces to $\theta$ when liquid water is zero (say below or outside of cloud).

[^1]: Schroeder, D. V., An Introduction to Thermal Physics, Addison-Wesley, p. 149
