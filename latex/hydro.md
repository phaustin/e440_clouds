# Hydrostatic balance and weighted averages

(sec:hydro-weighted-averages)=
## Weighted Averages

(sec:hydro-discrete-case)=
### Discrete case

Suppose you have 15 measurements of the vapor mixing ratio and want to calculate the average.

| Number of samples n | mixing ratio wv (g/kg) |
|--------------------:|-----------------------:|
|                   2 |                   0.17 |
|                   5 |                  0.008 |
|                   8 |                  0.022 |

The average vapor mixing ratio for these 15 samples is:

$$
\overline{w_v} = \frac{2*0.17 + 5*0.08 + 8*0.022}{2 + 5 + 8}
$$ (eq:hydro-discrete-1)

which is exactly what you would get if you added the 15 measurements individually and divided by 15.

We can rewrite {eq}`eq:hydro-discrete-1` in terms of fractions as:

$$
\overline{w_v} = \frac{2}{15}*0.17 + \frac{5}{15}*0.08 + \frac{8}{15}*0.022 = \sum_{i=1}^{3} p_i w_{vi}
$$ (eq:hydro-discrete-2)

and interpret $p_i$ as the probability that the sample will have vapor mixing ratio $w_{vi}$

(sec:hydro-continuous-case)=
### Continuous case

We can extend this definition to functions by defining the probability density $p(x)$ for variable x as follows:

> **The probability that the variable $x$ will take on a value $\hat{x}$ that lies between $x$ and $x + dx$ is $p(x)dx$.** We also require that $0 \le p(x) \le 1$ and $\int_0^\infty p(x) dx = 1$

With this definition, we can define the mean value of x in the same way as for the weighted average:

$$
\overline{x} = \int_0^\infty x p(x) dx
$$ (eq:hydro-mean)

A couple common pdfs:

- **Uniform distribution:**

  $$
  p(x) =
  \begin{cases}
  \frac{1}{b - a} & \text{for } x \in [a,b]  \\
  0               & \text{otherwise}
  \end{cases}
  $$

  $$
  \overline{x} = \frac{b-a}{2}
  $$ (eq:hydro-unif)

  (you should show that this follows from {eq}`eq:hydro-mean`)

- **Exponential distribution**

  $$
  p(x) = \lambda \exp ( -\lambda x)
  $$ (eq:hydro-expon)

  $$
  \overline{x} = 1/\lambda
  $$ (eq:hydro-exmean)

  (again, show this follow from {eq}`eq:hydro-mean` using

  [the Wikipedia list of integrals of exponential functions](https://en.wikipedia.org/wiki/List_of_integrals_of_exponential_functions))

- **Gaussian distribution**

  $$
  p(x;\mu,\sigma^2) = \frac{1}{\sigma\sqrt{2\pi}} e^{ -\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^2 }
  $$ (eq:hydro-gaussian)

  $$
  \overline{x} = \mu
  $$ (eq:hydro-gaussmean)

## Hydrostatic balance

For the the large scale average atmosphere, it is a very good approximation to assume *hydrostatic balance*, which is the statement that the vertical pressure differential across a layer provides exactly the amount of force necessary to balance gravity:

```{figure} figures/hydro.png
:label: fig:hydro-hydro

hydrostatic balance for a $1 \times dz\ \mathrm{m^3}$ layer
```

In symbols, the balance shown by [](#fig:hydro-hydro) implies that:

$$
\frac{dp}{dt} = - \rho g \frac{dz}{dt}
$$ (eq:hydro-hydro)

*Question: is this the same pressure p as the local pressure given by the equation of state: $p=\rho R_d T$?*

(sec:hydro-scale-heights)=
## Scale Heights

We can define a characteristic scale for the variation of pressure and density in a hydrostatic atmosphere. (Head's up – I'm out of letters, so am using capital P for pressure and p for probability)

1.  Do pressure first: Rewrite {eq}`eq:hydro-hydro` using the ideal gas law:

    $$
    \begin{aligned}
    dP =& - \rho g dz = - \frac{P}{R_d T}  g dz \\
    d\ln P =& - \frac{g }{R_d T} dz \\
    \int_{P_0}^{P}\!\,d \ln P =& - \int_{0 }^{z}\!\frac{g }{R_d T} \,dz^\prime = - \int_{0 }^{z}\!\frac{1}{H} dz^\prime
    \end{aligned}
    $$ (eq:hydro-hydro1)

    where $H=R_d T/g$ is the pressure scale height. Since temperature (and gravity) are changing with height, we need to work with a vertical mean. To do that, define

    $$
    f(z) = g/(R_d T(z)) = 1/H
    $$

    We want to average $f(z)$ over height between the surface where $z=0$ and a top level $z_T$, with the pdf $p(z)$ for the uniform distribution {eq}`eq:hydro-unif`:

    $$
    p(z) = \frac{1}{z_T - 0} = \frac{1}{z_T}
    $$ (eq:hydro-uniz)

    In other words:

    $$
    \overline{f(z)} = \int_0^{z_T} f(z) p(z) dz = \frac{\int_{0 }^{z_T}\!\frac{1}{H} dz^\prime  }{z_T} = \overline{ \left ( \frac{1 }{H} \right )}
    $$ (eq:hydro-oneoverh)

    Again, to save letters, we'll write:

    $$
    \overline{ \left ( \frac{1 }{H} \right )} = \frac{1}{\overline{H}}
    $$ (eq:hydro-simple)

    So that {eq}`eq:hydro-oneoverh` becomes

    $$
    \overline{f(z)} =  \frac{\int_{0 }^{z_T}\!\frac{1}{H} dz^\prime  }{z_T} = \left ( \frac{1 }{\overline{H}} \right )
    $$ (eq:hydro-oneoverh2)

    and rearranging this gives:

    $$
    \int_{0 }^{z_T}\!\frac{1}{H} dz^\prime = \frac{z_T}{\overline{H}}
    $$

    Inserting this into {eq}`eq:hydro-hydro1` gives:

    $$
    \int_{P_0}^{P}\!\,d \ln P = -\frac{z}{\overline{H}}
    $$

    which integrates to:

    $$
    P(z) = P_0 \exp \left ( -z/\overline{H} \right )
    $$

    We can turn $P(z)$ into a probability density function $p(z)$ by normalizing it so $\int_0^\infty p(z) dz = 1$. To do this note that:

    $$
    \int_0^\infty P_0 \exp (-z/\overline{H} ) dz = \overline{H} P_0
    $$ (eq:hydro-normp)

    Dividing $P(z)$ by $\overline{H} P_0$ gives an exponential distribution with $\lambda = 1/\overline{H}$:

    $$
    p(z) = \frac{1}{\overline{H}} \exp(-z/\overline{H})
    $$ (eq:hydro-pweight)

    and using {eq}`eq:hydro-exmean`:

    $$
    \overline{H} = \int_0^\infty\, z\,\left [ \frac{1}{\overline{H}} \exp(-z/\overline{H}) \right ] dz
    $$ (eq:hydro-finalscale)

    ***In other words, the pressure scale height is an average height weighted by the vertical pressure profile of the atmosphere.***

2.  Now repeat this for density:

    $$
    \begin{aligned}
    \frac{dp }{dz}  =& \frac{d }{dz}  (\rho R_d T) = R_d \left ( \frac{d\rho }{dz} T
    + \rho \frac{ dT}{dz} \right )  = - \rho g \\
    \frac{d\rho }{dz}  =& -\frac{\rho }{T}  \left ( \frac{g }{R_d} + \frac{ dT}{dz} \right ) \\
    \frac{d\rho }{\rho} =& - \left ( \frac{1 }{H} +
    \frac{1 }{T} \frac{dT }{dz} \right ) dz \equiv - \frac{dz }{H_\rho}
    \end{aligned}
    $$

    The vertical average is taken in exactly the same way as before to get the density profile:

    $$
    \begin{aligned}
    \ln \rho/\rho_0 =& - \frac{z }{\overline{H_\rho }} \\
    \rho =& \rho_0 \exp \left ( - \frac{z }{\overline H_\rho} \right )
    \end{aligned}
    $$

    Using python to calculate pressure and density scale heights for a typical midlatitude summer sounding gives me $H\approx 8$ km and $H_\rho \approx 10$ km.
