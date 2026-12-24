# Time constants for droplet growth

ATSC 405 Summary: Time constants for droplet growth

(sec:equil-super-drop)=
## Timescale for the droplet growth equation (Lohmann page 204)

Suppose we want to determine how the time-scale for the response of an individual droplet to a change in supersaturation compares with the time-scale for the change in supersaturation for the ascending parcel. In other words, are the droplets adjusting rapidly to changing conditions, or are they lagging?

To construct a time-scale start with the simplified droplet growth equation (Lohmann eq. 7.8):

$$
\frac{dm}{dt} = 4 \pi \rho_l r^2 \frac{dr}{dt} = 4 \pi r D (\rho_{v \infty} - \rho_{v r})
$$ (eq:equil-super-finala)

If we neglect the solution and curvature terms then $\rho_{v r}=\rho_{v s}$, dividing through by $\rho_{v s}$ gives:

$$
\frac{1}{r}\frac{dr}{dt} = \frac{D\, \rho_{v s}}{r^2 \rho_l} \left (\frac{\rho_{v \infty}}{\rho_{v s}} - 1 \right )
= \frac{D\,\rho_{v s}}{r^2 \rho_l } \left (\frac{e}{e_s} - 1 \right ) =\frac{D\,\rho_{v s}}{r^2 \rho_l }(S - 1)
$$ (eq:equil-super-finalb)

What have I gained from doing this? Notice that the rhs of {eq}`eq:equil-super-finalb` has units of 1/time. If I freeze the rhs by selecting a particular radius $r_0$ and saturation S, then I can consider the rhs constant and write it in terms of a time scale as $1/\tau$, where

$$
\frac{dr}{r} = \frac{1}{\tau} \,dt  = \frac{D\,\rho_{v s}\,SS}{r_0^2 \rho_l }\,dt
$$ (eq:equil-super-tau)

where I've written the supersaturation as $SS=(S-1)$.

I can then integrate {eq}`eq:equil-super-tau` to get a time constant:

$$
r = r_0 \exp(t/\tau)
$$ (eq:equil-super-integ)

where $\tau=(r_0^2 \rho_l)/(\rho_{vs}\, D\,SS)$. Note that I need to remember that {eq}`eq:equil-super-integ` is only valid for small perturbations of $r$ in the neighborhood of $r_0$.

How big is $\tau$? Choose $\rho_l=1000\ \mathrm{kg\,m^{-3}}$, $D=2.36 \times 10^{-5}\ \mathrm{m^2\,s^{-1}}$, $r_0=5 \mathrm{\mu m}$, $p=9 \times 10^5$ Pa, $T=280\ \mathrm{K}$, $\rho_{vs}=e_s/(R_v T) = e_s(T)/(R_v \cdot 280\ \mathrm{K}) = 990/(461 \cdot 280\ \mathrm{K})=7.7\ \mathrm{g\,kg^{-1}}$, $SS=0.002$, I get: $\tau = 1/1.89 \approx 0.5\ \mathrm{s}$. This tells me that 5 $\mathrm{\mu m}$ droplets respond within about a second to fluctuations in supersaturation or temperature. Note that 50 $\mathrm{\mu m}$ drops are much less responsive, because of the $r_0^2$ term in the expression for $\tau$. Substituting $r_0=50\ \mathrm{\mu m}$ into {eq}`eq:equil-super-tau` I get $\tau \approx 53\ s$.

(sec:equil-super-supersat)=
## Timescale for the supersaturation equation

The curve for the supersaturation shown in the Lohmann Figure 7.7: shows 1) that S decays exponentially after the aerosols activate and 2) that S approaches an equilibrium value different from 0 in a constant velocity updraft. It is possible to derive (fairly) simple expressions for both the timescale for the exponential decay, $\tau$ and the long-time equilibrium value of the supersaturation, $S_\infty$.

Start with an approximate expression for the mixing ratio:

$$
w_v = \frac{\rho_v}{\rho_d} = \frac{R_d}{R_v} \frac{e}{p - e} \approx \frac{R_d}{R_v} \frac{e}{p}=
\epsilon \frac{e}{p} = \frac{S \epsilon e_s}{p} = (1 + SS) \frac{\epsilon e_s}{p}
$$ (eq:equil-super-mix)

where $SS=(S-1)$ defines the supersaturation.

To get an equation for $\frac{d\,SS}{dt}$, we need to differentiate {eq}`eq:equil-super-mix`. Do this and show that using the chain rule gives Lohmann 7.24 and 7.25:

$$
\frac{d w_v}{dt} = \left (1 + SS \right )  \left [ \frac{-\epsilon e_s}{p^2}
\left ( \frac{-g p V}{R_d T} \right ) + \frac{\epsilon}{p} \left (
\frac{\epsilon e_s L}{R_d T^2} \right ) \frac{dT}{dt} \right ]
+ \frac{\epsilon e_s}{p} \frac{dSS}{dt}
$$ (eq:equil-super-chain)

where $V$ is the vertical velocity $dz/dt$ and I've used the Clausius-Clapeyron equation and assumed hydrostatic balance:

$$
\begin{aligned}
\frac{de_s}{dT} &= \frac{\epsilon L e_s}{R_d T^2} \\
\frac{dp}{dt} & =  - \rho g \frac{dz}{dt} = -\frac{g p}{R_d T} V
\end{aligned}
$$ (eq:equil-super-various)

From conservation of moist static energy also have an expression for $\frac{dT}{dt}$ in the ascending parcel:

$$
\frac{dT}{dt} = \frac{-L}{c_p} \frac{dw_v}{dt} - \frac{g V}{c_p}
$$ (eq:equil-super-adia)

and as usual from conservation of total water $w_t$ we can relate the change in $w_v$ to the change in $w_l$:

$$
\frac{d w_v}{dt} = - \frac{d w_l}{dt} = - \frac{d}{dt} \left [ \frac{4}{3} \pi \rho_l
\int_0^\infty n(r) r^3 dr \right ] = -4 \pi \rho_l \int_0^\infty n(r) r^2 \frac{dr}{dt} dr
$$ (eq:equil-super-conserv)

where I neglect the fact that $n(r)$ is really a function of time as well (since the entire drop size distribution is shifting to larger $r$ during the ascent.

I can rewrite {eq}`eq:equil-super-finalb` to get and expression for $r \frac{dr}{dt}$ using the supersaturation:

$$
r \frac{dr}{dt} = \frac{D\,\rho_{v s}}{ \rho_l }(SS) = G\,SS
$$ (eq:equil-super-rdr)

where $G=\frac{D \rho_{v s}}{ \rho_l}$ is assumed constant during the ascent (not a great assumption, because of the temperature dependence of $\rho_{v s}$)

So substituting {eq}`eq:equil-super-rdr` into {eq}`eq:equil-super-conserv` gives a new form for the rate of vapor change:

$$
\frac{d w_v}{dt} = - 4 \pi \rho_l G\, SS\, \int_0^\infty n(r) \, r dr
$$ (eq:equil-super-newvap)

This simplifies things because the mean droplet radius is defined by:

$$
\overline{r} = \frac{\int_0^\infty n(r) \, r dr}{\int_0^\infty n(r)  dr} =
\frac{\int_0^\infty n(r) \, r dr}{N}
$$ (eq:equil-super-mean)

where $N$ is the total droplet number per unit volume.

So finally, we've got a simple expression for the change in $w_v$ wrt the dropsize distribution:

$$
\frac{d w_v}{dt} = - 4\pi \rho_l G\,SS\,N\,\overline{r}
$$ (eq:equil-super-simple)

Plugging {eq}`eq:equil-super-adia` into {eq}`eq:equil-super-chain` and rearrange to get:

$$
\frac{d SS}{dt} = - \frac{g V}{R_d T} - \frac{L}{R_v T^2}  \left [- \frac{L}{c_p} \frac{dw_v}{dt}
- \frac{g V}{c_p} \right ] + \frac{p }{\epsilon e_s} \frac{dw_v}{dt}
$$ (eq:equil-super-dss)

where I've made the approximation that $(1 + SS) \approx 1$ in the first term of {eq}`eq:equil-super-adia`. The justification for this is the fact that we know that $SS \approx 0.002$ from our cloud model runs.

Inserting {eq}`eq:equil-super-simple` gives:

$$
\frac{d SS}{dt} =  \frac{g }{T}  \left [ \frac{L}{c_p R_v T}
- \frac{1}{R_d} \right ] V  - \left [ \frac{p}{e_s \epsilon} + \frac{L^2}{R_v c_p T^2} \right ]
4 \pi \rho_l G N \overline{r} SS
$$ (eq:equil-super-dssb)

The physical interpretation of {eq}`eq:equil-super-dssb` is that the rate of change of SS depends on two terms: a source ($SS$ increases due to adiabatic cooling) and a sink ($SS$ decreases due to droplet growth).

Equation {eq}`eq:equil-super-dssb` has the general form of an exponential decay with timescale $\tau$ to a limiting value $SS_\infty$:

$$
\frac{d SS}{dt} = - \frac{SS}{\tau} + C
$$ (eq:equil-super-general)

where:

$$
\begin{aligned}
1/\tau &= \left [ \frac{p}{e_s \epsilon} + \frac{L^2}{R_v c_p T^2} \right ]
4 \pi \rho_l G N \overline{r} \\
C &= \frac{g }{T}  \left [ \frac{L}{c_p R_v T}
- \frac{1}{R_d} \right ] V
\end{aligned}
$$ (eq:equil-super-coeffs)

To solve {eq}`eq:equil-super-general` multiply it by the integrating factor $\exp(t/\tau)$:

$$
\exp(t/\tau)  \frac{d SS}{dt} + \exp(t/\tau) \frac{SS}{\tau} =   C \exp(t/\tau)
$$ (eq:equil-super-general2)

and use the chain rule:

$$
\frac{d}{dt} \left ( \exp(t/\tau) \, SS \right ) =   C \exp(t/\tau)
$$ (eq:equil-super-generalb)

Starting at $t=0$ and $SS=SS_0$ integrate {eq}`eq:equil-super-generalb` to get

$$
SS(t) = (SS_0 - C \tau) \exp \left (- \frac{t}{\tau} \right )  + C \tau
$$ (eq:equil-super-generalc)

Since $C\,\tau$ is the value of $SS(t)$ at $t=\infty$, it's clearer to give it the symbol $S_\infty$ for the equilibrium supersaturation in the updraft:

$$
SS(t) = (SS_0 - S_{\infty}) \exp \left (- \frac{t}{\tau} \right )  + S_{\infty}
$$ (eq:equil-super-generald)

What does {eq}`eq:equil-super-generalc` tell us about the supersaturation history? Looking at {eq}`eq:equil-super-coeffs`, we can see: 1) that the timeconstant $\tau$ decreases as $N \overline{r}$ increases. We can think of $N \overline{r}$ (also called the "integral radius") as a measure of the ability of droplets to decrease the vapor mixing ratio. 2) the assymptotic value $SS_\infty$ increases with the updraft velocity $V$ (which sets the cooling rate).

Choosing $V=0.2\ \mathrm{m\,s^{-1}}$, $N=80\ \mathrm{cm^{-3}}$ and $\overline{r}=5\ \mathrm{\mu m}$, with $T$, $p$ as before I get a time constant for the supersaturation decay of $\tau \approx 3.5\ \mathrm{s}$, and an assymptotic supersaturation of $SS_\infty=0.04\%$ (my neglect of thermal diffusion makes these wrong by about a factor of 2, see Rogers and Yau Chapter 7 for the full treatment). The fact that the supersaturation and moderately-sized cloud droplets have about the same response times means that you do have to solve the temperature, vapor, and droplet growth equations simultaneously.

What would the next step be? In order to decide what to include next in the droplet growth model, we would need to calculate time/space scales for other processes we're currently neglecting: 1) fluctuations in the vertical velocity 2) mixing between parcel and environment 3) radiative cooling at the edges of the cloud 4) droplet sedimentation and turbulent trajectories 5) the effect of organic solutes on the equilibrium supersaturation 6) the effect of black carbon on the absorption of solar radiation by the droplet 7) etc.
