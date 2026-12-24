# Maximum vertical velocity and CAPE

(sec:cape-notes-cape)=
## CAPE and w(z)

Some notes on convective available potential energy, building Thompkins and [Stull: Practical Meteorology](https://www.eoas.ubc.ca/books/Practical_Meteorology/) Chapter 14 pp. 503-508

Recall the equation for vertical velocity from the [buoyancy notes](https://www.dropbox.com/scl/fi/ygb2bi2riqo23ostxo8lw/buoyancy.pdf?rlkey=b80rbwtzartk4qp5dt9gjvsf6&dl=0)

$$
\frac{dw}{dt} = -\frac{1}{\overline{\rho}} \frac{\partial p^\prime}{\partial z}
- g \left ( \frac{\rho^\prime}{\overline{\rho}} \right )
$$ (eq:cape-notes-newton4)

where we'll neglect the pressure acceleration term and define the second term as the the buoyancy $B$:

$$
B = - g \left ( \frac{\rho^\prime}{\overline{\rho}} \right )
$$ (eq:cape-notes-buoyancy)

Suppose I can follow a parcel as it ascends from the surface, and measure the vertical velocity $w$ as a function of height and time. I can then use the chain rule on {eq}`eq:cape-notes-newton4` and get:

$$
\frac{dw(z)}{dt} = \frac{dw}{dz} \frac{dz}{dt} = B
$$ (eq:cape-notes-newton5)

But $\frac{dz}{dt} = w$ so rearranging:

$$
\frac{dw(z)}{dt} = w \frac{dw}{dz} = B
$$ (eq:cape-notes-newton6)

which can be rewritten as:

$$
w\,dw  = B dz
$$ (eq:cape-notes-newton7-1)

Integrating {eq}`eq:cape-notes-newton7-1` from the surface where $w = 0$ to a height $z^\prime$ gives:

$$
\frac{1}{2} w^2 =  \int_0^{z^\prime} B dz = \text{CAPE}
$$ (eq:cape-notes-newton7-2)

So

$$
w(z^\prime) =  \sqrt{2\,\text{CAPE}}
$$ (eq:cape-notes-cape)

It's also true that $B\,dz$ is force $\times$ distance = work, and $(1/2) w^2$ is the kinetic energy per kg, so that {eq}`eq:cape-notes-cape` is assuming that every bit of work done by buoyancy on the parcel is used to accelerate it to velocity $w(z^\prime)$.
