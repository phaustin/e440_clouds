# Stability of the Köhler equation

## Stability of the Kohler equation

Recall that we had the following result for the derivative of the thermodynamic potential $G$ (which is called $G$ by Lohmann):

$$
\frac{\delta G}{\delta r} = \left [ -R_v T \rho_l 4 \pi r^2 \ln \left ( \frac{S}{a_w}
\right ) + 8 \pi r \sigma \right ]
$$ (eq:kohler-stability-dedr)

The Köhler curve consists of those values of droplet radius $r$ and saturation $S$ such that $G$ is at an extremum. Setting $\delta G/\delta r$=0 in {eq}`eq:kohler-stability-dedr` and rearranging gives (you should show this):

$$
S_{equil} = \frac{e_{\chi c}}{e_s(T)} =  a_w \exp \left [ \frac{2\sigma}{\rho_l R_v T r} \right ]
$$ (eq:kohler-stability-kohler)

and repeating this figure:

```{image} figures/kohler_fig.png
```

In the problem set you find values for the maximum of $S_{equil}$, which occurs at radius $r_{crit}$ and equilibrium relative humidit $S_{crit}$.

We can show explicitly that that haze particles with $r < r_{crit}$ arte stable at a particular $S=e/e_s$, while cloud droplets with $r > r_{crit}$ grow rapidily. To see this, we need to check the sign of $\delta G^2/\delta r^2$. To check this, first take apart the logarithm in {eq}`eq:kohler-stability-dedr` and rewrite:

$$
\frac{\delta G}{\delta r} = \left [ -R_v T \rho_l 4 \pi r^2 \left ( \ln S - \ln a_w
\right ) + 8 \pi r \sigma \right ]
$$ (eq:kohler-stability-nouse)

Now use the chain rule:

$$
\frac{\delta ^2G}{\delta r^2} = - 4 \pi R_v T \rho_l \left [   2 r \ln S - 2 r\ln a_w
-\frac{r^2}{a_w} \frac{a_w}{dr} \right ]  + 8 \pi \sigma
$$ (eq:kohler-stability-expand)

Note that $a_w$ varies with radius, but S does not, since it is given by the environment.

To get the rest of the way, you need to recognize that we want to evaluate {eq}`eq:kohler-stability-expand` *on the Köhler curve*, which means we want S given by {eq}`eq:kohler-stability-kohler`, so that:

$$
\ln S = \ln a_w + \frac{a}{r}
$$ (eq:kohler-stability-newkoh)

Plugging {eq}`eq:kohler-stability-newkoh` into {eq}`eq:kohler-stability-expand` gives:

$$
\frac{\delta ^2 G}{\delta r^2} = -4 \pi R_v T \rho_l \left ( 2 r \left ( \ln(a_w)
+ \frac{a}{r} \right ) -2 r \ln (a_w ) - \frac{r^2}{a_w}
\frac{da_w}{dr} \right ) + 8 \pi \sigma
$$ (eq:kohler-stability-dg2dr2)

Where $a=\frac{2 \sigma}{\rho_l R_v T}$.

If we define $b= \frac{i m M_w}{ 4/3\pi \rho_s M_s}$ and assume that the following approximations hold:

$$
a_w \approx 1 - \frac{b}{r^3},\  \frac{1}{a_w} \approx 1 +
\frac{b}{r^3},\  \frac{da_w}{dr}=\frac{3b}{r^4}
$$ (eq:kohler-stability-approx)

then using this approximation yields:

$$
\frac{\delta ^2G}{\delta r^2} = - 4 \pi R_v T \rho_l \left [ 2 a - r^2 \left ( 1 +
\frac{b}{r^3} \right ) \frac{3b}{r^4}  \right ] + 8 \pi \sigma
$$ (eq:kohler-stability-dg2dr2c)

Neglecting the $\frac{3 b^2}{r^5}$ term because it's tiny gives:

$$
\frac{\delta ^2 G}{\delta r^2} \approx -4 \pi R_v T \rho_l \left ( 2a -
\frac{3b}{r^2} \right ) + 8 \pi \sigma
$$ (eq:kohler-stability-dg2dr2b)

Finally, setting {eq}`eq:kohler-stability-dg2dr2b`=0 shows you that $\frac{\delta G^2}{\delta r^2}$ will change sign at $r_{crit}$ given by:

$$
r_{crit}  = \left ( \frac{3b}{a} \right )^\frac{1}{2}
$$ (eq:kohler-stability-rcrit)

Testing $\frac{\delta ^2 G}{\delta r^2}$ with other $r$ values should show you that {eq}`eq:kohler-stability-dg2dr2` changes sign (switches from a stable to unstable equilibrium when $r > r_{crit}$.

The critical radius $r_{crit}$ distinguishes *haze particles* from *cloud droplets*. Haze particles have $r < r_{crit}$ and are in stable equilibrium at saturation $S$. Cloud droplets are *activated* from haze particles when they grow enough so that $r > r_{crit}$. This is how a thermal diffusion cloud chamber works (see figure below which is similar to the last figure in Lohmann Chapter 6):

```{image} figures/chamber.png
```

This means that the equilibrium vapor curve given by {eq}`eq:kohler-stability-kohler` cannot be used by itself to predict the vapor pressure for a population of activated droplets with $r > r_{crit}$, because the unstable system will continue to grow larger and larger droplets, lowering its total G. To track the growth of these droplets requires a more sophisticated model which we will develop next.

The fact that aerosols start scattering much more light when they activate and grow means that a laser, shining through the cloud chamber, can measure the scattering as the supersaturation in the cloud chamber is increased. The scattering will go up as smaller and smaller aerosols are activated at higher and higher saturations. The relationship between the critical supersaturation and the aerosol mass means that we can get a count of $N(D)$, the number of aerosols with diameters larger than D, and then use that to figure out $n(D)dD$, the number of aerosols in the size range $D \leftarrow D + dD$.
