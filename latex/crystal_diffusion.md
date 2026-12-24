# Crystal growth via diffusion

Atsc405: Crystal growth via diffusion

(sec:crystal-diffusion-introduction)=
## Introduction

The crystal growth equation (Lohmann equation 8.11 and problem 4) uses the crystal capacitance C. Below we look at where that comes from.

Recall from the droplet growth notes that we used spherical symmetry to derive this equation

$$
\frac{ dm}{dt} = 4 \pi x^2 D \frac{ d\rho_v}{dx}
$$ (eq:crystal-diffusion-diff)

where $m$ is the droplet mass, $x$ is the radial coordinate in a spherical coordinate system and $D \frac{ d\rho_v}{dx}$ is the diffusive flux of water vapor through radius x in the direction of the drop center. When we integrate this twice we get:

$$
\frac{dr}{dt} = \frac{ D}{r\rho_l}  (\rho_{v \infty} - \rho_{v}(r) )
$$ (eq:crystal-diffusion-final)

This is the equivalent equation for crystals:

$$
\frac{dm}{dt} = \frac{ D C}{\epsilon_0}  \left ( \rho_{v \infty} - \rho_{vc}  \right )
$$ (eq:crystal-diffusion-finalc)

where $m$ is the mass of the crystal, $C$ is the capcitance (in Farads) and $\epsilon_0$ is the permittivity of free space (in Farads/meter). What are these electrostatic constants doing in an equation about vapor growth?

(sec:crystal-diffusion-mass-continuity)=
## Derivation

Remember Fick's law:

$$
\frac{ dm}{dt} = F_{vapor} = - \oint D \nabla   \rho_v ds
$$ (eq:crystal-diffusion-vaporflux)

where the integral is taken over the surface of the crystal, and by definition the flux through the surface is contributing to the crystal growth rate $dm/dt$.

Compare {eq}`eq:crystal-diffusion-vaporflux` to Gauss' law for the relationship between the charge on a capacitor Q (Coulombs) and the voltage $\phi$.

$$
\frac{ Q}{\epsilon_0}  = - \oint  \nabla   \phi ds
$$ (eq:crystal-diffusion-coloumb)

If we make a ice crystal out of copper and place it inside a conducting enclosure we have a capacitor. We can relate the charge stored in the capacitor to the voltage on the conductor ($\phi_\infty$) and the copper crystal $\phi_c$ through the capcitance, $C$:

$$
Q = C ( \phi_\infty - \phi_c )
$$ (eq:crystal-diffusion-cap)

To use this, let's relate $\phi$ and $\rho$ through an arbitrary constant $\beta$ (which will divide out):

$$
\rho_v = \beta \phi
$$ (eq:crystal-diffusion-beta)

then

$$
Q = C ( \frac{\rho_\infty}{\beta}  - \frac{\rho_c}{\beta} )
$$ (eq:crystal-diffusion-cap2)

and

$$
\frac{ Q}{\epsilon_0}  = - \oint \frac{1}{\beta} \nabla \rho   ds
$$ (eq:crystal-diffusion-coloumb2)

Substitute for $Q$ between {eq}`eq:crystal-diffusion-cap2` and {eq}`eq:crystal-diffusion-coloumb2`:

$$
- \epsilon_0 \oint \frac{1}{\beta} \nabla \rho   ds = C ( \frac{\rho_\infty}{\beta}  - \frac{\rho_c}{\beta} )
$$ (eq:crystal-diffusion-coloumb3)

and clear the $\beta$ and $\epsilon$ and plug {eq}`eq:crystal-diffusion-coloumb3` into {eq}`eq:crystal-diffusion-vaporflux`:

$$
\frac{ dm}{dt} =  - \oint D \nabla   \rho_v ds =
\frac{D C }{\epsilon_0} \left ( \rho_\infty - \rho_c \right )
$$ (eq:crystal-diffusion-vaporflux2)

Note that the units work:

$$
D\ (\mathrm{m^2\,s^{-1}}) \times C\ (\mathrm{Farads}) \times \frac{ 1}{\epsilon_0}
\ ( \mathrm{m\,Farad^{-1}} ) \times \rho \ (\mathrm{kg\,m^{-3}} ) = \mathrm{kg\,s^{-1}}
$$ (eq:crystal-diffusion-units)

and here are some capacitances:

```{image} figures/capacitance.png
```
