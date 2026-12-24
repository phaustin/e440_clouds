# Köhler equation

Atsc405: Köhler equation

*My own take on the Köhler equation – covering Thompkins section 4.2 and Lohmann Chapter 6 sections 6.1 - 6.4*

For a reversible process in a system with only liquid water and water vapor, the Gibbs free energy/kg is given by:

$$
dg= -\phi dT + v de
$$ (eq:kohler-notes-dg)

where $v = 1/\rho$ is the volume per unit mass (specific volume)

It follows from {eq}`eq:kohler-notes-dg` and the equation of state (*show this*) that for a pure sheet of flat water at constant temperature we can integrate {eq}`eq:kohler-notes-dg` from an equilibrium state, where $e=e_s$, and $g_v = g_l$, to a point off the equilibrium curve, with $e=e_s + \delta e$, and $g_v > g_l$ the energy difference between vapor and water is:

$$
\delta g_l - \delta g_v = \delta (g_l - g_v) =
( v_l - v_v ) \delta e \approx - \frac{R_v T}{e^\prime} \delta e^\prime
$$ (eq:kohler-notes-gdiff)

We can integrate {eq}`eq:kohler-notes-gdiff` to get the tota energy difference between vapor and liquid:

$$
g_l - g_v \approx - \int_{e_s}^e \frac{R_v T}{e} de
= -R_v \ln \left ( \frac{ e}{e_s}  \right ) = -R_v T \ln (S)
$$ (eq:kohler-notes-totdiff)

where S is the saturation ratio $e/e_s$. Note that if this is a negative number (S $<$ 1) the system will lower its total G by moving molecules from liquid to vapor, while if (S $>$ 1) the system will move vapor to liquid. If $S=1$ the system is in equilibrium and $g_l= g_v$. If there are $m_v$ kg of vapor and $m_l$ kg of liquid, then the total Gibbs free energy G (J) is given by:

$$
G= m_v g_v + m_l g_l
$$ (eq:kohler-notes-total)

See if you can show that this system will maximize its entropy by minimizing G.

Here's a subtle question: How can we use equilibrium thermodynamics when we're moving around off of the equilibrium curve? I've acknowledged this problem by writing the perturbation from equilibrium with a $\delta$ instead of a $d$. This $\delta$ is called a *virtual perturbation* and it is meant to represent the fact that we're imposing a new constraint (in the case of a cloud droplet, we're putting it in an effectively infinite environment with a vapor pressure that is fixed to $e=e_s + \delta e$. The environment does whatever it takes to hold the vapor pressure away from the drop at $e$, and this gives the system time to settle down so that equilibrium statistics like $\left < v^2 \right >$, pressure, temperature, etc. can be assumed to exist.

But what happens if the flat water is actually composed of $n_w$ molecules of pure water and $n_s$ ions of some solute (probably $NH_4$ and $SO_4$)? This lowers the equilibrium supersaturation through Raoult's law (what I call the "lilly pad effect"):

$$
e_\chi = e_s \left ( \frac{n_w}{n_w + n_s} \right ) = a_w e_s
$$ (eq:kohler-notes-raoult)

Where the subscript $\chi$ (Chi) stands for "chemistry". The more solute ions ($n_s$) you have, the harder it is for the vapor to escape, and the lower the equilibrium vapor pressure: the "activity" ($a_w$) will be less than or equal to 1.

Here are some numbers to make {eq}`eq:kohler-notes-raoult` more concrete. Consider amonium sulphate $(NH_4)_2 SO_4$, with a molecular weight of 132 kg/Kmole. This aerosol has a "van't Hoff" factor of $i=3$ (Lohmann, chapter 6, page 176) which means that it breaks up into 3 ions. For an aersol with a mass of $10^{-19}$ kg I get:

$$
n_s = \frac{10^{-19}\ \mathrm{kg} \cdot 3\ \mbox{ions/molecule}}{0.132\ \mathrm{kg/mole}} = 2.3 \times 10^{-18}\ \mbox{moles}
$$ (eq:kohler-notes-aero)

Compare this with $n_w$ for a 1 $\mathrm{\mu m}$ drop:

$$
n_w = \frac{\rho_l \cdot (4/3) \pi (10^{-6})^3}{0.018\ \mbox{kg/mole}}
= 2.3 \times 10^{-13}\ \mbox{moles}
$$ (eq:kohler-notes-water)

So $n_s/n_w \approx 10^{-5}$. Note however that as $r$ decreases $n_s/n_w$ will increase as $1/r^3$.

Now suppose the liquid is composed of droplets of radius r, with surface energy $4 \pi r^2 \sigma$ and therefore $G$ becomes:

$$
G= m_v g_v + m_l g_l + 4\pi r^2 \sigma
$$ (eq:kohler-notes-curved)

(Thompkings 4.5). This new $G$ including the surface energy is called the "thermodynamic potential". As before, it is possible to show that the second law requires that our droplet/vapor system minimize $G$.

Also suppose that $T$ and $e$ are determined by the local environment (i.e. the temperature and water vapor of the surrounding air) so that the system changes its total thermodynamic potential only by changing the size of the droplets. Then the differential of {eq}`eq:kohler-notes-curved` can be written as:

$$
\delta G = g_v \delta m_v + g_l \delta m_l + 8 \pi r \sigma \delta r
$$ (eq:kohler-notes-dgdr)

Note that $g_v$ and $g_l$ don't change because $e$ and $T$ are being held constant.

Considering a solution instead of pure water gives a new lower limit for the integration of  {eq}`eq:kohler-notes-totdiff`: $a_w e_s$, so that:

$$
g_l - g_v \approx -R_v T \ln \left (\frac{S}{a_w} \right )
$$ (eq:kohler-notes-totdiffsol)

We also know that water is conserved so that

$$
dm_v = - dm_l =    - 4 \pi \rho_l r^2 dr
$$ (eq:kohler-notes-conserv)

Substituting {eq}`eq:kohler-notes-conserv` into {eq}`eq:kohler-notes-dgdr` and using {eq}`eq:kohler-notes-totdiffsol` yields:

$$
\frac{\delta G}{\delta r} = \left [ -R_v T \rho_l 4 \pi r^2 \ln \left ( \frac{S}{a_w}
\right ) + 8 \pi r \sigma \right ]
$$ (eq:kohler-notes-dedr)

The Köhler curve consists of those values of droplet radius $r$ and saturation $S$ such that $G$ is at an extremum. Setting $\delta G/\delta r$=0 in {eq}`eq:kohler-notes-dedr` and rearranging gives (you should show this):

$$
S= a_w \exp \left [ \frac{2\sigma}{\rho_l R_v T r} \right ]
$$ (eq:kohler-notes-kohler)

and from assignment 5 or Thompkins eq. 4.15:

$$
S= a_w \exp \left [ \frac{2\sigma}{\rho_l R_v T r} \right ] \approx \left ( 1 + \frac{a}{r} - \frac{b}{r^3} \right )
$$ (eq:kohler-notes-taylor)

where $a=\frac{2 \sigma}{\rho_l R_v T}$. and $b= \frac{i m M_w}{ 4/3\pi \rho_s M_s}$

The equilibrium supersaturation will be a minimum for droplet radius $r_{crit}$ that satisfies:

$$
\frac{\partial S}{\partial r} = 0
$$ (eq:kohler-notes-mins)

Take the derivative of {eq}`eq:kohler-notes-taylor` and show that this critical radius is given by

$$
r_{crit}  = \left ( \frac{3b}{a} \right )^\frac{1}{2}
$$ (eq:kohler-notes-rcrit)

Next week we'll work out $\frac{\delta ^2 G}{\delta r^2}$ and show that it changes sign (switches from a stable to unstable equilibrium when $r > r_{crit}$. [](#fig:kohler-notes-kohler) shows both the equilibrium Köhler curve (where $G$ is miniumum and contours of $G$

```{figure} figures/kohler_fig.png
:label: fig:kohler-notes-kohler

K\"ohler equilibrium curves
```

The critical radius $r_{crit}$ distinguishes *haze particles* from *cloud droplets*. Haze particles have $r < r_{crit}$ and are in stable equilibrium at saturation $S$. Cloud droplets are *activated* from haze particles when they grow enough so that $r > r_{crit}$. This is how a thermal diffusion cloud chamber works (notes coming later this week)

This means that the equilibrium vapor curve given by {eq}`eq:kohler-notes-kohler` cannot be used by itself to predict the vapor pressure for a population of activated droplets with $r > r_{crit}$, because the unstable system will continue to grow larger and larger droplets, lowering its total E. To track the growth of these droplets requires a more sophisticated model which we will develop next.
