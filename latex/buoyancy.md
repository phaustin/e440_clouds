# Buoyancy and Taylor's series

(sec:buoyancy-bouyancy)=
## Bouyancy

- this is a slightly more detailed derivation of Thompkins 1.11.1

- Here's a short review of Taylor's series if you need a refresher: <https://blogs.ubc.ca/infiniteseriesmodule/units/unit-3-power-series/taylor-series/the-taylor-series>

One problem with the derivation of buoyancy on in most intro texts is that it relies on the idea of a *coherent air parcel*, which is a little artificial in a turbulent atmosphere. How do I know how big my "container" is, so I can calculate the "ambient air density" $\rho$ and the "parcel density" $\rho^\prime$ in the equation

$$
F = \left (\rho - \rho^\prime \right ) g
$$ (eq:buoyancy-container)

if the air isn't in a balloon? Here's another way to get to the same place without invoking the idea of some kind of package of air. This definition of buoyancy is used in the 3-dimensional cloud model we will work with in class.

Start with Newton's second law:

$$
F= ma
$$ (eq:buoyancy-newton)

Rewrite this in terms of the vertical velocity derivative for the acceleration, and the pressure gradient force and gravity for the force per kg:

$$
- \frac{\partial p}{\partial z} - \rho g = \rho \frac{dw}{dt}
$$ (eq:buoyancy-newton2)

Now define a horizontally uniform base state with pressure $\overline{p}$ and density $\overline{\rho}$ that satisfy hydrostatic balance:

$$
d \overline{p} = \overline{\rho} g dz
$$ (eq:buoyancy-hydro)

or equivalently, since there is no $x$ or $y$ dependence (uniform in horizontal), we can substitute a partial for the total derivitive.

$$
- \frac{1}{\overline{\rho}} \frac{\partial \overline{p}}{\partial z} -  g  = 0
$$ (eq:buoyancy-hydro2)

Without approximation we can write the pressure and density as the sum of a perturbation and these base state values: $p=\overline{p} + p^\prime$, $\rho=\overline{\rho} + \rho^\prime$. Stick these $p,\rho$ values into {eq}`eq:buoyancy-newton2`:

$$
\frac{dw}{dt} = -\frac{1}{(\overline{\rho} + \rho^\prime)}
\frac{\partial }{\partial z}
(\overline{p} + p^\prime) -  g
$$ (eq:buoyancy-newton3)

Now expand the density term in a Taylor series (Thompkins eq. 1.57):

$$
\frac{1}{(\overline{\rho} + \rho^\prime)} =
\frac{1}{(\overline{\rho})}
\left ( \frac{1}{1 + \rho^\prime/\overline{\rho}} \right ) =
\frac{1}{(\overline{\rho})} \left [ 1 -
\frac{\rho^\prime}{\overline{\rho}} +
\left ( \frac{\rho^\prime}{\overline{\rho}} \right )^2 + \ldots \right  ]
$$ (eq:buoyancy-taylor)

If we drop all but first order terms in {eq}`eq:buoyancy-taylor` and plug it into {eq}`eq:buoyancy-newton3`, again dropping squared term $p^\prime p^\prime$ we get:

$$
\frac{dw}{dt} = -\frac{1}{\overline{\rho}} \frac{\partial
\overline{p}}{\partial z}
-g - \frac{1}{\overline{\rho}} \frac{\partial p^\prime}{\partial z}
+ \frac{1}{\overline{\rho}} \frac{\partial \overline{p}}{\partial z}
\left ( \frac{\rho^\prime}{\overline{\rho}} \right )
$$ (eq:buoyancy-big)

Now I can use {eq}`eq:buoyancy-hydro2` twice on {eq}`eq:buoyancy-big`: once to cancel the first two terms on the rhs, and once to replace the final density term with $g$. This gives:

$$
\frac{dw}{dt} = -\frac{1}{\overline{\rho}} \frac{\partial p^\prime}{\partial z}
- g \left ( \frac{\rho^\prime}{\overline{\rho}} \right )
$$ (eq:buoyancy-newton4)

The first term on the rhs is the non-hydrostatic pressure gradient acceleration, which can be neglected under some conditions. The last term on the rhs of {eq}`eq:buoyancy-newton4` is the buoyancy $B$:

$$
B = - g \left ( \frac{\rho^\prime}{\overline{\rho}} \right )
$$ (eq:buoyancy-buoyancy)

As I show in class, if we differentiate the equation of state:

$$
p=\rho R_d T
$$ (eq:buoyancy-state)

about the hydrostatic reference state, we get:

$$
\frac{\rho^\prime}{\overline{\rho}}  = \frac{p^\prime}{\overline{p}}
- \frac{T^\prime}{\overline{T}}
$$ (eq:buoyancy-state2)

If we neglect the pressure perturbation in {eq}`eq:buoyancy-newton4` then we should drop it from {eq}`eq:buoyancy-state2` also and we get:

$$
\frac{\rho^\prime}{\overline{\rho}}  \approx
- \frac{T^\prime}{\overline{T}}
$$ (eq:buoyancy-state3)

and

$$
B \approx  g \left ( \frac{T^\prime}{\overline{T}} \right )
$$ (eq:buoyancy-buoyancy2)

which is the same as Thompkins eq. 1.61. Note that they use $T$ for the temperature of the environment, which I have called $\overline{T}$ here.

So what does say about the spatial extent of the buoyancy perturbation? Suppose we have a model that splits the atmosphere up in 25 meter x 25 meter x 25 meter cubes over a domain that is 1 km x 1 km x 1 km. The to calculate $\overline{\rho}$ at any height just average over the 40 x 40 grid at that level. To calculate $\overline{\rho^\prime}$ for each cell at a every height just do:

$$
\rho^\prime(x,y,z) = \rho(x,y,z) - \overline{\rho}(z)
$$ (eq:buoyancy-rhop)

So the "containers" are the 25 m x 25 m x 25 m cubes. Question: would I get a different answer if I enlarged the cubes to 50 m x 50 m x 50 m ?
