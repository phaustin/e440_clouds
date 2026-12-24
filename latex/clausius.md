# Clausius-Clapeyron equation

(sec:clausius-clausius)=
## Clausius-Clapeyron equation

*\[This note looks at two different ways to solve the Clausius-Claperyon equation: explicitly and using differentials, and shows that they give the same answer.*

In my [Maxwell relation notes](https://drive.google.com/file/d/1rJO32NGhTW3TA6noQmSdNl2GNXyrZUgA/view?usp=sharing) I had demonstrated that for a vapor-liquid mixture thermal, mechanical and diffusive contact we will increase the entropy by moving between liquid and vapor at constant pressure and temperature until we satisfy:

$$
g_v = g_l
$$ (eq:clausius-gibbs1)

which is one form of the Clausius-Clapyron equation. To make contact with Thompkins, remember that

$$
g = h - T \phi = u + ev - T\phi
$$ (eq:clausius-gdef)

where we're calling the entropy by the British $\phi$ instead of the American and Canadian $s$ and using $e$ for the vapor pressure.

Our objective is to get a function that will tell us $e$ as a function of the temperature $T$. To extract this from {eq}`eq:clausius-gdef`, start by going back to the first law at constant pressure:

$$
q dt = dh
$$ (eq:clausius-first)

and recall the second law (reversible) is:

$$
q dt = T d \phi
$$ (eq:clausius-second)

In phase equilibrium the heating $q dt$ is being used to move water molecules from the liquid phase, with entropy/mass $\phi_l$ and enthalpy/mass $h_l$, to the saturated vapor phase with entropy/mass $\phi_v^*$ and enthalpy/mass $h_v$, where the $^*$ reminds us that we are saturated with respect to liquid water. Also remember that phase change occurs at constant temperature.

If we write the total energy needed to move a unit mass of liquid to vapor as $Q=q \Delta t$, then the first law at constant pressure and temperature is $q \Delta t$ = $Q$ = $\Delta h$ for the phase change of 1 unit mass is just the enthalpy difference between liquid (before) and vapor (after):

$$
Q = h_v - h_l = l_v
$$ (eq:clausius-firstb)

where $l_v \approx 2.5 \times 10^6\ J/kg$ is called the *enthalpy of evaporation* or *the latent heat*.

The second law (reversible) at contant temperature and pressurue is:

$$
\frac{ q \Delta t}{T} = \Delta s = \phi_{vapor} - \phi_{liquid}
$$ (eq:clausius-seconda)

Since the vapor is in saturated equilibrium, we will use an asterisk (\*) superscript to remind us that we are undergoing a phase transition, and then {eq}`eq:clausius-seconda` can be rewritten as:

$$
Q  = (\phi_v^* - \phi_l ) T
$$ (eq:clausius-secondb)

and equating $Q$ in {eq}`eq:clausius-firstb` and {eq}`eq:clausius-secondb` and using using $l_v = h_v - h_l$:

$$
l_v  =  (\phi_v^* - \phi_l) T
$$ (eq:clausius-secondd)

which is Thompkins (2.5).

(sec:clausius-find-vapor-press)=
## Finding the saturation vapor pressure

(sec:clausius-entropy-vapor)=
### Entropy of the vapor

How does this give us the saturation vapor pressure $p$ (commonly denoted $e_{sat}$) as a function of T? We need to be able to write $\phi_v^*$ in terms of the vapor pressure $e_{sat}$ and temperature $T$. Water vapor is an ideal gas, so the approach is exactly the same as that we took for dry air in the [entropy and potential temperature notes](https://drive.google.com/file/d/1CjXm0AHYMJYmxf-Mm6CuWD7tIM_KBRI0/view?usp=sharing)

Repeating that approach with the specific heat and gas constant for water vapor:

$$
d\phi_v  = c_{pv}    \frac{dT^\prime}{T^\prime} -   R_v\frac{ de^\prime}{e^\prime}
$$ (eq:clausius-sderiv)

Integrate this from the triple point, where $T_p=273.16\ K$, $e_p = 6.11$ hPa = $e_{s0}$, $l_v=2.501 \times 10^6$ J/kg= $l_{v0}$ to a new saturated vapor pressure $e_{sat}$ at temperature $T$, to get the saturated entropy $\phi_v^*$:

$$
\phi_v^* = c_{pv} \log \frac{T }{T_p} - R_v \log \frac{ e_{sat} }{e_{s0}} + \phi_0
$$ (eq:clausius-int)

where the integration constant $\phi_0 = \frac{Q }{T_p} = \frac{l_{v0} }{T_p}$ is the entropy required to move a kg of water to vapor at the triple point.

(sec:clausius-entropy-liquid)=
### Entropy of liquid

For the liquid, water is incompressible so volume doesn't change and integrating {eq}`eq:clausius-sderiv` gives:

$$
\phi_l = c_l \log \frac{T }{T_p}
$$ (eq:clausius-sl)

(note that there's no extra constant of integration for $\phi_l$ since our reference state is liquid water at the triple point).

(sec:clausius-temp-depend-l-v)=
### Temperature dependence of $l_v$

The last thing we need in order to be able to use {eq}`eq:clausius-secondd` is the dependence of $l_v$ on temperature. Thompkins derives this in equation 2.18. Since $l_v = h_v - l_l$:

$$
l_v = h_v - h_l = c_{pv}T  - c_l T
$$ (eq:clausius-lvtemp)

We know that at the triple point $T_p$ = 273.16 K), $l_v = l_0 = 2.501 \times 10^{6}$ J/kg, so rewrite {eq}`eq:clausius-lvtemp` as:

$$
l_v = h_v - h_l = (c_{pv} - c_l) (T - T_p) + l_0
$$ (eq:clausius-lvtemp2)

where as Thompkins notes, $c_{pv} = 1870\ J\,kg^{-1}\,K^{-1}$ and $c_l=4187\ J\,kg^{-1}\,K^{-1}$. So for a particular temperature T, we can insert {eq}`eq:clausius-lvtemp2`, {eq}`eq:clausius-sl` and {eq}`eq:clausius-int` into {eq}`eq:clausius-secondd` and use a rootfinder to solve for the vapor pressure $e_{sat}$ that makes {eq}`eq:clausius-secondd` true. Alternatively, as we show below, we can use algebra to get $e_{sat}$ out of {eq}`eq:clausius-secondd` directly.

(sec:clausius-thompkins-version)=
### Thompkins derivation

In equations (2.7) - (2.11) Thompkins takes the differential of $g$ to get (2.9):

$$
dg = v de_{sat} - \phi dT
$$ (eq:clausius-diffg)

and uses the fact that if $g_l = g_v$ then $dg_l = dg_v$ to get (2.10):

$$
v_l de_{sat} - \phi_l dT = v_v de_{sat} = \phi_v dT
$$ (eq:clausius-dgvequal)

and rearranging:

$$
\frac{de_{sat}}{dT} = \frac{\phi_v - \phi_l}{v_v - v_l} = \frac{l_v}{T} \frac{1}{v_v -v_l}
$$ (eq:clausius-derives)

where we've used {eq}`eq:clausius-second`.

In (2.12) and (2.13) he integrates that to get the usual form of the Clausius-Clapyron equation (c.f. [Stull](https://www.eoas.ubc.ca/books/Practical_Meteorology) (3.65d)):

$$
e_{sat} = e_{s0} \exp \left [ \frac{l_v}{R_v} \left ( \frac{1}{T_0} - \frac{1}{T} \right ) \right ]
$$ (eq:clausius-ccfinal)

(sec:clausius-entropy-mixture)=
## $e_{sat}$ without derivatives

As mentioned above, instead of integrating the derivative we can get {eq}`eq:clausius-derives` straight from {eq}`eq:clausius-secondd` as follows:

$$
\frac{l_v }{T}  = c_{pv} \log \frac{T }{T_p} - R_v \log \frac{ e_{sat} }{e_{s0}} + \phi_0 - c_l \log \frac{T }{T_p}
$$ (eq:clausius-2ndlaw)

Now rearrange to show $e_{sat}$:

$$
\log \frac{ e_{sat} }{e_{s0}} = \left (  c_{pv} \log \frac{T }{T_p}  + \phi_0 - c_l \log \frac{T }{T_p} - \frac{l_v }{T}  \right )/R_v
$$ (eq:clausius-esatlog)

$$
e_{sat}  = e_{s0} \exp \left [ \left (  c_{pv} \log \frac{T }{T_p}  + \phi_0 - c_l \log \frac{T }{T_p} - \frac{l_v }{T}  \right )/R_v \right ]
$$ (eq:clausius-esatfull)

## Checking the two approaches

To show that we've arrived in the same place, take the log of {eq}`eq:clausius-derives` and then differentiate wrt T (and remember that $l_v$ is a function of T so you need the chain rule on the last term):

$$
\begin{gathered}
\frac{1 }{e_{sat}} \frac{d e_{sat} }{dT} =  \frac{1 }{R_V} \left (   c_{pv}  \frac{1 }{T}  - c_l  \frac{1 }{T} - \frac{ d}{dT}
\left (\frac{l_v }{T} \right )  \right ) \\
= \frac{1 }{R_V} \left (   c_{pv}  \frac{1 }{T}  - c_l  \frac{1 }{T} -
\left (\frac{c_{pv} - c_l }{T} - \frac{l_v }{T^2}  \right )  \right ) \\
= \frac{ l_v}{R_v T^2}
\end{gathered}
$$

which is the same as Thompkins 2.12 or Lohmann 2.59
