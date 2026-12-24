# ATSC 405 final: sample questions

1.  Tephigrams/thermo

    - Take the derivitive of the moist static energy and, using a tephigram to get $dr_s/dT$ estimate the moist adiabatic lapse rate: $dT/dz$ at a point.

2.  Size distributions

    Describe in as much detail as you can how a thermal diffusion chamber is used to measure an atmospheric aerosol number and mass distribution $n(D)\ (\mathrm{m^{-3}\,\mathrm{\mu m}^{-1}}),\ m(D)\ (\mathrm{kg\,m^{-3}\,\mathrm{\mu m}^{-1}})$ for a mixture of amonium bisulphate and sodium chloride aerosols. What are the physical principals behind the instrument? What assumptions need to be made? Which would you trust more $n(D)$ or $m(D)$, and why?

3.  Free energy

    1.  Use equation {eq}`eq:a405-final-questions-dg` to show that, for a closed system consisting of a flat puddle of water in equilibrium with vapor at temperature T, $g_l = g_v$.

    2.  Consider another system at the same temperature in which the same amount of liquid is redistributed as droplets of radius 0.1 $\mathrm{\mu m}$. Would this system have a lower or higher $g_v$ in equilibrium? Why?

    3.  How would the introduction of sulphate aerosols into each of these drops change the equilibrium value of $g_v$ and $g_l$?

4.  Kelvin equation

    Show using {eq}`eq:a405-final-questions-g` is that for pure supersaturated water the equilibrium droplet radius found by setting $\frac{\partial G }{\partial r} = 0$ is unstable.

5.  Show that the energy difference between a sheet of polluted water with activity $a_w$ and vapor with partial pressure $e$ is given by:

    $$
    g_l - g_v = -R_v T \mathrm{ln} \left ( \frac{e}{e_s(T) a_w} \right )
    $$ (eq:a405-final-questions-diff)

6.  Explain the physical reasons (i.e. talk in terms of molecules) why:

    - Increasing the activity makes the difference less negative

    - Decreasing the vapor pressure makes the difference less negative

    Why does a low value of the activity help droplets to form?

7.  The figure below shows typical aerosol number, surface area and volume distributions.

    1.  Derive an equation relating $d V/d\log D$ to $d N/d\log D$.

    2.  Explain how you would find the average radius of the aerosol distribution using data from this figure.

    ```{figure} figures/aero.png
    :label: fig:a405-final-questions-aer
    ```

8.  Suppose a cloud chamber is filled with aerosols with masses between $10^{-19} - 10^{-17}\ kg$. The saturation S=$e/e_s$ in the chamber is gradually increased from 0.9 (below $S_{crit}$ for all the aerosols) to 1.1 (above $S_{crit}$ for all aerosols). Pick two aerosols with different masses and describe qualitatively (and using graphs of their Köhler curves) what happens to them (growth?, evaporation?, equilibrium?, non-equilbrium?) as the supersaturation is increased, and why.

9.  A laser is used to measure the total number of water droplets (with, say, radii bigger than 3 $\mu m$) in the chamber at each saturation as we ramp up S. Explain how this can be used to get the mass size distribution (i.e. $m(D)$ where $m(D)dD$ is the dry mass of the aerosols with diameters between D and D+dD) of the dry aerosols?

10. For the cloud chamber shown in this picture:

    ```{image} figures/chamber.png
    ```

    Why is the vapor pressure $e$ a linear function of distance between the plates? (Hint: what is the profile of $r_v$ between the top and bottom?)

11. Show using a Taylor's series expansion that the activity $a_w$ can be approximated as:

    $$
    a_w = \frac{n_w}{n_s + n_w} \approx 1 - \frac{b}{r^3}
    $$ (eq:a405-final-questions-aw)

    where b is given by the formula in the [table of constants](#tab:a405-final-questions-constants)

12. Consider the following figure:

    ```{image} figures/finalfig.png
    ```

    1.  Which of the three aerosol masses $m_1$, $m_2$, $m_3$ is largest? How do you know?

    2.  Give a physical explanation (i.e. argue in terms of the energies of vapor and liquid) why the equilibrium vapor pressure increases rapidly with radius near point a, and decreases with radius near point b.

13. Starting with the expression for the Gibbs free energy:

    $$
    dg \leq - s dT + \alpha de
    $$ (eq:a405-final-questions-gibbs)

    Show that the energy difference between a flat sheet of pure water and vapor with partial pressure $e$ is given by:

    $$
    g_l - g_v = -R_v T \mathrm{ln} \left ( \frac{e}{e_s(T)} \right )
    $$ (eq:a405-final-questions-diff1)

14. For a mixture of liquid and vapor $G=m_v g_v + m_l g_l$. Use that fact to show that $e=e_s(T)$ in equilibrium. What assumptions have you made?

15. Suppose we have water vapor at a supersaturation of 5% and a temperature of 280 K, and that $e_s(280)$ = 10 hPa. How much energy, in Joules, could the system release by condensing out a mass of water equivalent to a single 0.01 $\mathrm{\mu m}$ drop? How does that compare to the surface energy required to build that drop? Explain the significance of these numbers for the process of cloud formation in the atmosphere.

16. How is {eq}`eq:a405-final-questions-cc` related to the Clausius-Clapeyron equation?

17. What is droplet "activation?"

**CAPE**

- **CA1** How would you calculate the CAPE of a sounding given the python thermodynamics library developed in this course?

**Droplet growth**

- **D1** Approximately how many seconds does it take to double the radius of a 10 $\mu m$ drop exposed to a supersaturation of 1%, at a temperature of 280 K? (Neglect Kelvin and Raoult effects).

- **D2** What is steady about "steady state" droplet growth? Explain, using appropriate equations for the droplet mass and the vapor density.

- **D3** This figure shows that if you quadruple the updraft velocity of a parcel containing aerosols from a weak (0.5 $\mathrm{m\,s^{-1}}$) to strong (2 $\mathrm{m\,s^{-1}}$), you: 1) increase the maximum supersaturation of the parcel, 2) increase the droplet concentration, 3) decrease the average drop size. Use your knowledge of the droplet growth equation, aerosol size distributions and the Köhler curve to explain 1-3.

  ```{figure} figures/supersat.png
  :label: fig:a405-final-questions-supersat
  ```

- **D4** Show using the droplet growth equation (and neglecting the Raoult and Kelvin terms) that if the environmental supersaturation remains fixed, the radial growth rate $dr/dt$ decreases with increasing $r$. Why is this important?

- **D5** Suppose you have $N=10^8\,m^{-3}$ aerosols, all the same size and composition with a critical saturation of S=1.005. These aerosols are placed in an adiabatic updraft (vertical velocity=0.5 $m\,s^{-1}$) with an initial saturation of S= 0.8 and a temperature of 280 K. Explain in as much detail as possible how you could calculate the growth of these aerosols into cloud droplets as a function of time (assuming that you can calculate the change in a quantiy like mass $\Delta m$ during a time step $\Delta t$ via $\Delta m = \frac{dm}{dt} \Delta t$). Use the equations listed below and whatever other relations you think necessary. Assume that you also know the shape of their Köhler curve, and don't forget to discuss how you would start the calculation.

- **D6** Explain how, and why, the supersaturation over the drop surface and the drop growth rate would change for each of the following:

  - A decrease in the surface tension, $\sigma$

  - Radiative cooling of the drop.

  - An increase in the latent heat of vaporization

  - A increase in the number of sulphate ions on the drop surface

- **D7** Show with the help of a figure why:

  $$
  \frac{\partial \rho_v}{\partial t} =  D  \nabla^2 \rho_v
  $$ (eq:a405-final-questions-flux)

**Coalescense:**

- **C1**

  1.  Make a sketch of the the collision efficiency E as a function of ratio of small droplet radius to collector radius for a given collector drop. Why does E exceed 1 for large values of the ratio?

  2.  What is the difference between stochastic and continuous collection? Explain how stochastic collection can account for the observation rapid development of precipitation in warm clouds.

  3.  Why are the details of the coalescence process less important in clouds with ice?

- **C2** Suppose you know that cloud drops have a size distribution given by

  $$
  N(r)=N_0 \exp (- \chi r)
  $$ (eq:a405-final-questions-marshall)

  where $N(r)$ ($\mathrm{m^{-3}}$) is the number of drops with radius $> r$ (for radii $50\ \mathrm{\mu m} < r < 200\ \mathrm{\mu m}$ ) and $N_0$ and $\chi$ are constants. Suppose also that the drop fall speed $v(r)\ (\mathrm{m\,s^{-1}})$ depends on linearly on radius:

  $$
  v(r)=Jr
  $$ (eq:a405-final-questions-fallspeed)

  Derive equations (with unit conversions if necessary) for:

  1.  The liquid water content ($\mathrm{kg\,m^{-3}}$)

  2.  The precipitation rate ($\mathrm{mm\,hr^{-1}}$)

- **C3** Show that a simple model of the growth of rain drops {eq}`eq:a405-final-questions-collec` predicts exponential growth of drop radius with time. How large is the time constant for this growth? (assume a droplet population with $r_l = 0.3\ g\,m^{-3}$ and state any other assumptions you make). What processes need to be added to {eq}`eq:a405-final-questions-collec` to make the description of rain formation more accurate? Explain.

- **C4** Do Wallace and Hobbs 6.24

**Python**

- **M1** Suppose you put 1 kg of liquid water in a sealed 5 liter container at 280 K. Describe qualitatively how you would write a python script to accurately determine the mass of vapor and liquid at equilibrium. (Hint: think about using the fzero rootfinder, and conservation of mass and volume).

- **M2** Write python function that would evaluate derivatives needed to find $r_l$ with height assuming saturation, constant $\theta_e$ and conservation of water in a hydrostatic atmosphere.

**Thermo**

- **T1** We've seen equations for $\theta$, $h$, $\theta_e$, $\theta_{es}$, $s_{v}$, $G$, and $S$. For each of these pick a situation in which it is the variable of choice to describe a system or process, and explain what it is about the variable that makes it particularly well suited to the problem.

- **T2** We know that a plume of dry air is continually mixing in air from its environment, yet a balloon sounding will show that the atmospheric temperature/pressure profile is very close to adiabatic. How is this possible?

- **T3** Two pots of water sit side by side. One is completely insulated, the other is free to exchange energy with an infinite reservoir. You put a liter of liquid water in each and seal them. Describe qualitatively how you would find the equilibrium temperature and vapor pressure in each pot using (you could use python), and why they will be different, even if the liquid water is starts at the same temperature in each.

- **T4** Find the entropy of a kg of vapor referenced to liquid water at temperature $T_p$ and pressure $e_s(T_p)$ in contact with thermal reservoir. Show that reversibly moving 1 kg of water from liquid to vapor while keeping the temperature and presure constant requires that the reservoir supply the vapor + liquid system with entropy $S=\frac{ l_v}{T}$

**Equation sheet**

$$
du = q\,dt - w\,dt = q\,dt - p\,d\alpha
$$ (eq:a405-final-questions-first)

$$
e = \rho_v\, R_v\, T
$$

$$
p = \rho\, R_d\, T_v
$$

$$
w \,dt = p\,d\alpha
$$

$$
h = u + p \,\alpha
$$

$$
T_v = T(1 + 0.608 r_v - r_l)
$$ (eq:a405-final-questions-tv)

$$
r_v = \rho_s/\rho_d = \epsilon \frac{e_s}{p - e_s}
$$ (eq:a405-final-questions-wv)

$$
dh = c_{px}\, dT\ \mathrm{(dry\ air\ or\ liquid)}
$$

$$
dh = c_p\, dT\ + l_v\,dr_v\ \mathrm{(air/water\ mixture)}
$$

$$
dh = T\,ds + \alpha\,dp\ \mathrm{(reversible)}
$$

$$
ds = c_p \frac{d\theta}{\theta} = c_p \frac{dT}{T} - R_d \frac{dp}{p}
$$

$$
ds \geq \frac{q\,dt}{T}
$$ (eq:a405-final-questions-ds)

$$
l_v = h_v - h_l
$$

$$
dp = - \rho\,g\,dz
$$

$$
dh_m = c_p\,dT + l_v\,dr_v + g\,dz
$$ (eq:a405-final-questions-moist)

$$
ds = c_p \frac{d\theta_e}{\theta_e} = c_p \frac{d\theta}{\theta} + \frac{l_v\,dr_s}{T}
$$ (eq:a405-final-questions-theta)

$$
ds = c_p \frac{d\theta_l}{\theta_l} = c_p \frac{d\theta}{\theta} - \frac{l_v\,dr_l}{T}
$$

$$
\begin{gathered}
buoyancy = g \frac{\rho_e - \rho_p}{\rho_e} \approx g \frac{T_{vp} - T_{ve}}{T_{ve}} \\
= g \frac{T_v^\prime}{\overline{T_v}} \approx g \frac{\theta^\prime}{\overline{\theta}}
\end{gathered}
$$

$$
z^\prime(t) = z^\prime (0) \cos N t
$$ (eq:a405-final-questions-bv1)

$$
N^2 = \frac{g}{T} ( \Gamma_d - \Gamma )
$$ (eq:a405-final-questions-bv2)

$$
d r_v = \frac{r_v}{p-e} \left ( \frac{p}{e} de - dp \right )
$$ (eq:a405-final-questions-wdiff)

$$
\begin{aligned}
f(x)  &= f(x_0) + f^\prime(x_0)(x - x_0) \\
&+  \frac{f^{\prime\prime}(x_0)}{2}(x-x_0)^2 +  \ldots
\end{aligned}
$$ (eq:a405-final-questions-taylor)

$$
l_v = T (s_v^* - s_l)
$$ (eq:a405-final-questions-cc)

$$
\frac{de_s }{dT} = \frac{l_v e_s}{R_v T^2}
$$

$$
\begin{gathered}
h_l = c_l (T - T_p) \\
h_v = l_{v0} + c_{pv} ( T - T_p) \\
s_d = c_{pd} \log T - R_d \log p_d \\
s_l = c_l \ln \frac{T }{T_p} \\
s_v = c_{pv} \ln \frac{T }{T_p} - R_v \frac{e }{e_{s0}} + \frac{l_{v0} }{T_p}
\end{gathered}
$$ (eq:a405-final-questions-sref)

$$
g = u + p\alpha - Ts = h - Ts
$$

$$
dg \leq -s dT + \alpha dp
$$ (eq:a405-final-questions-dg)

$$
G = m_v g_v + m_l g_l + 4 \pi \sigma r^2
$$ (eq:a405-final-questions-g)

$$
\int_{a_w e_s}^e  d(g_l - g_v) \approx  - R_v T\ln \left (
\frac{S}{a_w} \right )
$$ (eq:a405-final-questions-newint)

$$
\begin{gathered}
e_{\chi} = e_s(T)(n_w/(n_w + n_s))\exp(a/r) \\
= e_s(T)(1 + \frac{a}{r} - \frac{b}{r^3})
\end{gathered}
$$ (eq:a405-final-questions-equil)

$$
s_{crit}= 1 + \left ( \frac{4 a^3}{27 b} \right )^{1/2}
$$ (eq:a405-final-questions-sscrit)

$$
r_{crit} = \left ( \frac{3b}{a} \right )^{1/2}
$$ (eq:a405-final-questions-rcrit)

$$
c_p \frac{d\theta_e^\prime}{\theta_e^\prime} =
\frac{dm}{m} \frac{\Delta h_m}{T^\prime}
$$ (eq:a405-final-questions-2ndb)

$$
\frac{1}{m} \frac{dm}{dt} = \lambda
$$ (eq:a405-final-questions-plume)

$$
\frac{dw_T^\prime}{dz} = (w - w_T^\prime) \hat{\lambda}
$$ (eq:a405-final-questions-water)

$$
\frac{dM}{dt} = \pi R^2 E (V(R) - V(r)) r_l
$$ (eq:a405-final-questions-collec)

where V(r) $\approx$ 0 and V(R) $\approx$ JR (with J=6000 $s^{-1}$, R in $\mathrm{m}$)

$$
\frac{dm}{dt} = 4 \pi r D (\rho_{v \infty} - \rho_{v r})
$$ (eq:a405-final-questions-dropgrow)

(tab:a405-final-questions-constants)=
|          |                                                                  |
|:---------|:-----------------------------------------------------------------|
| $a$      | $\frac{2 \sigma}{\rho_w R_v T}$                                  |
| $b$      | $\frac{i m M_w}{(4/3)M_s \pi\rho}$                               |
| $\sigma$ | 0.075 $\mathrm{J\,m^{-2}}$                                       |
| $\rho_w$ | 1000 $\mathrm{kg\,m^{-3}}$                                       |
| $c_{pd}$ | 1006 $\mathrm{J\,kg^{-1}\,K^{-1}}$                               |
| $c_{pv}$ | 1870 $\mathrm{J\,kg^{-1}\,K^{-1}}$                               |
| $c_l$    | 4190 $\mathrm{J\,kg^{-1}\,K^{-1}}$                               |
| $D$      | 2.36 $\times 10^{-5}$ $\mathrm{m^2\,s^{-1}}$                     |
| $R_d$    | 287 $\mathrm{J\,kg^{-1}\,K^{-1}}$                                |
| $R_v$    | 461 $\mathrm{J\,kg^{-1}\,K^{-1}}$                                |
| $k$      | 1.381 $\times 10^{-23}$ $\mathrm{J\,K^{-1}\,molecule^{-1}}$      |
| $l_{v0}$ | 2.5 $\times 10^6$ $\mathrm{J\,kg}$ at 0 deg C                    |
| $K$      | $\approx 2.5 \times 10^{-2}$ $\mathrm{J\,m^{-1}\,s^{-1} K^{-1}}$ |
| $D$      | $\approx 2.4 \times 10^{-5}$ $\mathrm{m^{2}\,s^{-1}}$            |
