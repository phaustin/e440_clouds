# Size distributions

Lohmann Figures 5.3 and Figure 5.4 show examples of *aerosol size distributions*:

```{image} figures/lohmann_fig_5_3.png
```

```{image} figures/lohmann_fig_5_4.png
```

Note the odd units, what does it mean to plot $dV/d\ln D$ ($\mu m^3 cm^{-3}$)?

Start with the basic measure of the aerosol number distribution,n written $n(D)$, with typical units of ($\mathrm{cm^{-3}}\, \mathrm{\mu m}^{-1}$) (pronounced "number per cubic centimeter per micron bin width". Note that the diameter bins could be measured in cm, in which case the units would look like $\mathrm{cm^{-4}}$, but would still be pronounced "number per cubic centimeter per centimeter bin width".

The key to making sense of any histogram is to focus on the product of the density times the bin width:

$$
n(D)dD
$$ (eq:size-distributions-prod)

This has units of $\mathrm{cm^{-3}}$, and is the number of aerosols per $\mathrm{cm^{3}}$ with diameters ranging from $D$ to $D+dD$.

Since aerosols span a diameter range of several orders of magnitude, it is usual to work with $\log D$ (I'll write $\log_{10} D=\log D$ and $\log_e D = \ln D$ below). We can multiply and divide {eq}`eq:size-distributions-prod` by $D$ to get

$$
n(D)dD = D\,n(D) \frac{dD}{D} = D\,n(D) d\ln D
$$ (eq:size-distributions-prod2)

Either way, this is still number of aerosols per $\mathrm{cm^{3}}$ with diameters ranging from $D$ to $D+dD$ (or alternatively $\ln D$ to $\ln D + d\ln D$).

You'll often see plots that represent this a little differently, using the cumulative number distribution $N(D)$ ($\mathrm{cm^{-3}}$) defined as:

$$
N(D) = \int_D^\infty n(D^\prime) dD^\prime
$$ (eq:size-distributions-cum)

which is read as "the number concentration of aerosols with diameters larger than $D$".

$N(D)$ and $n(D)$ are related by the one-dimensional version of Leibniz' rule:

$$
\frac{d}{dD} \int_D^\infty n(D^\prime) dD^\prime = -n(D)
$$ (eq:size-distributions-lieb1)

Equation {eq}`eq:size-distributions-lieb1` is just a consequence of the fundamental theorem of calculus:

$$
\frac{d}{dD}\left [ \int_a^b f(D^\prime) dD^\prime \right ] = \frac{d}{dD}\left [ F(b) - F(a) \right ]
$$ (eq:size-distributions-fund)

and

$$
\frac{dF(D)}{dD} =  f(D)
$$ (eq:size-distributions-fund2)

along with the fact that $n(\infty)=0$ if there is a finite number of aerosols.

Although we don't need it here, Leibniz' rule for the total differential of an integral of a two-dimensional function is also a good thing to know:

$$
\frac{d}{dx} \int_A^B f(x,t) dt = \int_A^B \frac{\partial f}{\partial x} dt + f(x,B) \frac{dB}{dx}
- f(x,A) \frac{dA}{dx}
$$ (eq:size-distributions-lieb)

Given the above we can see that the Lohmann plot of $-dN/d\log D$ vs $d\log D$ still gives the same result as {eq}`eq:size-distributions-prod`:

$$
\begin{aligned}
-\frac{dN}{d\log D} \times d\log D &= -\ln 10 \frac{dN}{d\ln D} \times
\frac{1}{\ln 10} d \ln D = - D \frac{dN}{d D} d \ln D \\
& =  D n(D) \frac{dD}{D} = n(D) dD
\end{aligned}
$$ (eq:size-distributions-same)

Given that $dD$, the width of the bin, is infinitesimally thin, we can consider the diameter to be constant in the bin, and find various moments for the size range $D \rightarrow D + dD$:

Aerosol surface area per $\mathrm{cm^{3}}$:

$$
dS=  4 \pi \left (\frac{D}{2} \right )^2 n(D) dD
$$ (eq:size-distributions-surface)

Aerosol volume per $\mathrm{cm^{3}}$:

$$
dV  = \frac{4}{3} \pi \left (\frac{D}{2} \right )^3 n(D) dD
$$ (eq:size-distributions-volume)

Aerosol mass per $\mathrm{cm^{3}}$:

$$
dM  = \rho_{aero} \frac{4}{3} \pi \left (\frac{D}{2} \right )^3 n(D) dD
$$ (eq:size-distributions-mass)

where $\rho_{aero}$ is the aerosol density.

If we divide {eq}`eq:size-distributions-surface`, {eq}`eq:size-distributions-volume` or {eq}`eq:size-distributions-mass` by the total number concentration $N(0)=N_0$ then we get the average surface area, volume or mass of an individual aerosol given the size distribution $n(D)$. One particularly useful moment is the *effective diameter* $D_{eff}$, defined as the average diameter weighted by the aerosol surface area:

$$
D_{eff}= \frac{\int_0^\infty D \left [ 4\pi \left ( \frac{D}{2} \right )^2 n(D) \right ] dD}{\int_0^\infty  \left [ 4\pi \left ( \frac{D}{2} \right )^2 n(D) \right ] dD}
= \frac{\left < D^3 \right >}{\left < D^2 \right >}
$$ (eq:size-distributions-deff)

where:

$$
\left < x \right > = \int_0^\infty  x n(D) dD
$$ (eq:size-distributions-bracket)

Because the total surface area per unit mass plays a large role in determining the reflectance of the aerosol size distribution, $D_{eff}$ is used frequently in studies of the radiative effect of aerosols on the planetary energy balance.
