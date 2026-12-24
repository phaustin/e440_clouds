# Mixing

(sec:entrain-introduction)=
## Introduction

In the real atmosphere air is constantly mixing. How do we do thermodynamics on this "open system"? On page 57, equations 3.6 to 3.9 Thompkins shows that for unsaturated air, the vapor mixing ratio and the temperature both mix approximately linearly, which is why you can get supersaturated vapor on a cold day and see your breath. But what happens when we add the fact that mixtures can also condense and evaporate water vapor and liquid water?

- Use conservation of enthalpy to get a new version of the first law, assuming that mixing doesn't change the enthalpy of either of the mixtures, so that the mixing is "conservative" (i.e. like mixing blue and red marbles, or chemicals that don't react with each other).

- Suppose we have a cloud $c$ mixing in environmental air $e$

- Let a "c" subscript denote the cloud parcel and an "e" subscript denote environment. Between time $t_0$ and $t_0 + \Delta t$ its mass grows by $\Delta m_c = m_{c}(t + \Delta t) - m_{c0} = m_e$ i.e., it's taken a gulp of environmental air with mass $m_e$.

- That new mass brings in environmental enthalpy $h_e$, which doesn't change during the mixing process.

- So the new enthalpy is:

  $$
  \begin{gathered}
  H_{new} = (m_{c} h_c + m_e h_e) = (m - m_e)h_c + m_e h_e \\
  H_{new} = m h_c + m_e (h_e - h_c)
  \end{gathered}
  $$

  where $m=m_0 + m_e$

  rearranging:

  $$
  m (h_{new} - h_c) = m \Delta h_{mixing} = m_e (h_e - h_c)
  $$

  in the limit $m_e \rightarrow dm$ and $\Delta h_{mixing}$ = $dh_{mixing}$

  $$
  dh_{mixing} = \frac{ dm}{m} (h_e - h_c)
  $$ (eq:entrain-mixh)

How does mixing effect the second law? The second law still holds if the enthalpy is changing from mixing:

$$
T ds  =  dh_{mixing} - \alpha dp
$$ (eq:entrain-tds)

If we are at constant pressure then $dp=0$ and using {eq}`eq:entrain-mixh` and the definition of $\theta_e$ in terms of entropy (s) we can rewrite {eq}`eq:entrain-tds` as:

$$
ds = c_p \frac{d \theta_e }{\theta_e} = c_p \frac{ d\theta}{\theta}
+ d \left ( \frac{l_v r_s}{T} \right ) =  \frac{ dm}{m} \frac{ (h_e - h_c)}{T}
$$ (eq:entrain-simple)

expand the environment - saturated cloud $(h_e - h_c)$:

$$
h_e - h_c =  (c_p T_e + l_v\, r_{ve} + g z) - (c_p T_c + l_v\, r_s(T_c,p) + g z)
$$

rearrange to get an express for the change

$$
\frac{d\theta_c}{\theta_c} + d \left ( \frac{l_v\,r_s(T_c,p)}{T_c} \right ) =
- \left [ \frac{T_c - T_e}{T_c} + \frac{l_v}{c_p T_c} (r_s(T_c,p) - r_{ve}) \right ]
\frac{dm}{m}
$$ (eq:entrain-tds2)

So given the pressure and the environmental temperature and vapor mixing ratio you could iteratively solve {eq}`eq:entrain-tds2` for the cloud temperature $T_c$ (note that $T_c$ is also inside $\theta_c$ and $r_s$). This shows all the terms involving the vapor mixing ratio $r$ which are missing when you mix dry air but contribute strongly to the temperature change for a cloud mixture. Luckily there is an easier way to find the mixed parcel temperature: use {eq}`eq:entrain-simple` to integrate the time evolution of the entropy parcel entropy $ds/dt$, in terms of the mixing rate $\frac{1}{m}\frac{dm}{dt}$. So how do we find the fraction of entrained air, $dm/m$?

The simplest assumption is that the cloud is mixing like an *ascending thermal* with *entrainment rate* $\lambda$:

$$
\frac{1}{m} \frac{dm}{dt} = \lambda
$$ (eq:entrain-plume)

Equation {eq}`eq:entrain-plume` says that the bigger the parcel gets, the more it mixes, possibly because the larger surface area provides more of an interface to mix across. You should convince yourself that the solution to {eq}`eq:entrain-plume` for constant $\lambda$ is:

$$
m(t) = m_0 \exp ( \lambda  t)
$$ (eq:entrain-sol)

So how do we use this? We will need to use an ode integrator in python to solve this equation:

$$
\frac{ds}{dt} = \lambda \frac{ (h_e - h_c)}{T}
$$ (eq:entrain-odeent)

We also need to track the height as a function of time as well as the total water in the parcel. If we know the total water $r_{Tc}$, we can find temperature, $r_s$, $r_l$ as usual by iterating to find the mixture temperature $T_c$ that satisfies $c_p \log \theta_{e}(T_c, p) = c_p \log \theta_{ec}$. Given the temperature of the cloud and the environment, we can find the buoyant acceleration and get the updraft speed:

$$
\frac{ dz}{dt} = \text{buoyant acceleration}
$$

The equation for $r_{Tc}$ is exactly like $s_c$:

$$
\frac{dr_{Tc}}{dt} = \lambda (r_{Te} - r_{Tc})
$$

To summarize, we want to solve for $\theta_{ec}$, $r_{Tc}$ for an ascending cloud parcel given a cloud base $\theta_e$ and $r_T$, a constant entrainment rate $\lambda$, and an environmental sounding.
