---
jupytext:
  formats: ipynb,md:myst
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.19.6
kernelspec:
  display_name: Python 3 (ipykernel)
  language: python
  name: python3
---

+++ {"slideshow": {"slide_type": "slide"}}

(nb:radeq)=
# Dry adiabat

This notebook is part of [The Climate Laboratory](https://brian-rose.github.io/ClimateLaboratoryBook) by [Brian E. J. Rose](http://www.atmos.albany.edu/facstaff/brose/index.html), University at Albany.

```{code-cell} ipython3
:tags: [hide_input]

#  This code is used just to create the skew-T plot of global, annual mean air temperature
%matplotlib inline

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from cloudlib.thermo.constants import constants as c
from cloudlib.thermo.thermfn import find_lv
from metpy.plots import SkewT
from scipy.integrate import solve_ivp
```

## Calculate dry adiabat

+++

## equations

+++

$$
\begin{aligned}
& h=c_p T-\frac{1}{p} \\
& d h=c_p d T-\frac{1}{p} d p \\
& d p=-p g d z
\end{aligned}
$$

$$
\begin{aligned}
& \frac{dh}{dt}=c_p \frac{dT}{dt}-\frac{1}{p}\frac{dp}{dt} = 0\\
& \frac{d p}{dt}=-\rho g \frac{d z}{dt}
\end{aligned}
$$

+++

## code

```{code-cell} ipython3
def reach_height(t, the_vars, wvel, stop_height):
    """Event: when height (the_vars[0]) is zero."""
    return the_vars[2] - stop_height


def find_derivs_dry_adiabat(the_time, the_vars, wvel, stop_height):
    """
    the_vars[0] = T
    the_vars[1] = p
    the_vars[2] = z
    """
    T, p, _z = the_vars[0], the_vars[1], the_vars[2]
    rho = p / (c.Rd * T)
    alpha = 1 / rho
    dz_dt = wvel
    dp_dt = -rho * c.g0 * wvel
    dT_dt = (alpha * dp_dt) / c.cpd
    return [dT_dt, dp_dt, dz_dt]
```

```{code-cell} ipython3
# Set reach_height to be a terminal event (stops integration)
# and only trigger when the (height - stop_height) is going from negative to positive (direction=1)
# to avoid triggering at the start (t=0).
T_start = 283.15
p_start = 1.0e5
z_start = 0
wvel = 5

init_0 = [T_start, p_start, z_start]
reach_height.terminal = True
reach_height.direction = 1
tspan = [0, 10000]
stop_height = 10000

sol = solve_ivp(
    find_derivs_dry_adiabat,
    tspan,
    init_0,
    events=[
        reach_height,
    ],
    args=(wvel, stop_height),
    dense_output=True,  # Enable interpolation for plotting smooth curve
)
```

```{code-cell} ipython3
the_times = np.arange(0, sol.t[-1], 10)
results = sol.sol(the_times)
df_output = pd.DataFrame.from_records(results.T, columns=["temp", "press", "height"])
df_output["time"] = the_times
df_output["press"] *= 1.0e-2
df_output["temp"] -= 273.15
df_output.head()
```

## skewT plot

```{code-cell} ipython3
def fill_skewT(skew):
    # note: SkewT.plot takes pressure first, then temperature
    skew.ax.set_ylim(1050, 200)
    skew.ax.set_xlim(-60, 30)
    # Add the relevant special lines
    skew.plot_dry_adiabats(linewidth=0.5)
    skew.plot_moist_adiabats(linewidth=0.5)
    # skew.plot_mixing_lines()
    return skew
```

### dry adiabat

```{code-cell} ipython3
fig = plt.figure(figsize=(9, 15))
skew = SkewT(fig)
skew = fill_skewT(skew)
skew.plot(
    df_output["press"].values,
    df_output["temp"].values,
    color="black",
    linestyle="-",
    linewidth=3,
    label="10 deg dry adiabat",
)
skew.ax.set_xlabel("Temperature (degC)", fontsize=14)
skew.ax.set_ylabel("Pressure (hPa)", fontsize=14)
```

Bolton

$$
e_s(T)=6.112 \exp \left(\frac{17.67 T}{T+243.5}\right)
$$

+++

Murphy-Koop 2005

$$
P_i=\exp \left(9.550426-\frac{5723.265}{T}+3.53068 \ln (T)-0.00728332 T\right)
$$

+++

## Add liquid water

+++

### esat functions

+++

$$
\frac{d e_s}{d T}=\frac{L_v e_s}{R_v T^2}
$$

+++

## esat

+++

$$
\ln \frac{e_s}{6.107}=\frac{l_{v 0}-\left(c_{p v}-c_l\right) T_0}{R_v}\left(\frac{1}{T_0}-\frac{1}{T}\right)+\frac{c_{p v}-c_l}{R_v} \ln \frac{T}{T_0}
$$

+++

$$
w_s &= \epsilon \frac{e_s}{p} \\
\frac{d w_s}{d t} &=\epsilon \left [ \frac{1}{p} \frac{d e_s}{d T} \frac{d T}{d t}\ - \frac{e_s}{p^2} \frac{d p}{d t} \right ]
$$

```{code-cell} ipython3
from cloudlib.thermo import clausius

# compare dws/dT at fixed pressure, 0-30 deg C
p = 1.0e5  # Pa
T = np.linspace(0.0, 30.0, 61) + c.Tc  # K

# 1) centered finite difference of clausius.ws(T)
dT = 0.01  # K
dws_dT_fd = (clausius.ws(T + dT, p) - clausius.ws(T - dT, p)) / (2 * dT)

# 2) clausius.dws_dt with dT/dt = 1 K/s and dp/dt = 0 gives dws/dT at constant p
dws_dT_an = clausius.dws_dt(T, p, dTdt=1.0, dpdt=0.0)

rel_diff = 100 * (dws_dT_an - dws_dT_fd) / dws_dT_fd

fig2, (ax1, ax2) = plt.subplots(1, 2, figsize=(11, 4))
Tc = T - c.Tc
ax1.plot(Tc, dws_dT_fd * 1.0e3, label="finite difference of ws(T)")
ax1.plot(Tc, dws_dT_an * 1.0e3, "--", label="dws_dt(dTdt=1, dpdt=0)")
ax1.set(
    xlabel="T (deg C)", ylabel="dws/dT (g/kg/K)", title=f"p = {p * c.pa2hPa:.0f} hPa"
)
ax1.legend()
ax2.plot(Tc, rel_diff)
ax2.set(
    xlabel="T (deg C)",
    ylabel="percent difference",
    title="(dws_dt - finite diff) / finite diff",
)
ax2.grid(True)

print(
    f"max percent difference: {rel_diff.max():.2f}% at {Tc[rel_diff.argmax()]:.1f} deg C"
)
```

## derivative of $w_s$

+++

$$
r_s=\frac{\varepsilon e_s}{p-e_s}
$$

+++

$$
\frac{d r_s}{d T}=\left[\frac{\varepsilon}{p-e_s}+\frac{\varepsilon e_s}{\left(p-e_s\right)^2}\right] \frac{d e_s}{d T}
$$

+++

$$
\frac{d h}{d t}=c_p \frac{d T}{d t}+l_v \frac{d w_s}{d t}-\alpha \frac{d p}{d t} = 0
$$

+++

$$
\frac{d h}{d t}= c_p \frac{d T}{d t}+ \left [ \frac{\epsilon l_v  }{p} \frac{d e_s}{d T} \frac{d T}{d t} \right ]\ - \left [ \frac{ \epsilon l_v e_s}{p^2} \frac{d p}{d t} \right ]-\alpha \frac{d p}{d t} = 0
$$

+++

$$
\frac{d T}{d t}  = \frac {\left [ \frac{ \epsilon l_v e_s}{p^2} +  \alpha \right ] \frac{d p}{d t}}{\left [ c_p + \frac{\epsilon l_v  }{p} \frac{d e_s}{d T} \right ] }
$$

+++

## draw moist adiabat

```{code-cell} ipython3
def calc_dT_dt(T, p, alpha, e_s, des_dT, dp_dt):
    """
    Temperature tendency (K/s) for saturated (moist adiabatic) ascent or descent.

    T       temperature (K)
    p       pressure (Pa)
    alpha   specific volume (m^3/kg)
    e_s     saturation vapor pressure (Pa)
    des_dT  slope of e_s with temperature (Pa/K)
    dp_dt   pressure tendency (Pa/s), negative for ascent

    Latent heat is temperature dependent, from cloudlib.thermo.thermfn.find_lv:
        lv(T) = lv0 - (cl - cpv) (T - Tc)

    Constants from cloudlib.thermo.constants:
    c.cpd   specific heat of dry air at constant pressure (J/kg/K)
    c.eps   R_d/R_v
    """
    lv = find_lv(T)
    numerator = (c.eps * lv * e_s / p**2 + alpha) * dp_dt
    denominator = c.cpd + (c.eps * lv / p) * des_dT
    return numerator / denominator
```

```{code-cell} ipython3
def find_derivs_moist_adiabat(the_time, the_vars, wvel, stop_height):
    """
    the_vars[0] = T
    the_vars[1] = p
    the_vars[2] = z
    """
    T, p, _z = the_vars[0], the_vars[1], the_vars[2]
    e_s = clausius.esat(T)
    des_dT = clausius.dedT(T)
    rho = p / (c.Rd * T)
    alpha = 1 / rho
    dz_dt = wvel
    dp_dt = -rho * c.g0 * wvel
    dT_dt = calc_dT_dt(T, p, alpha, e_s, des_dT, dp_dt)
    return [dT_dt, dp_dt, dz_dt]
```

```{code-cell} ipython3
# Set reach_height to be a terminal event (stops integration)
# and only trigger when the (height - stop_height) is going from negative to positive (direction=1)
# to avoid triggering at the start (t=0).
T_start = 283.15
p_start = 1.0e5
z_start = 0
wvel = 5

init_0 = [T_start, p_start, z_start]
reach_height.terminal = True
reach_height.direction = 1
tspan = [0, 10000]
stop_height = 10000

sol = solve_ivp(
    find_derivs_moist_adiabat,
    tspan,
    init_0,
    events=[
        reach_height,
    ],
    args=(wvel, stop_height),
    dense_output=True,  # Enable interpolation for plotting smooth curve
)
```

```{code-cell} ipython3
the_times = np.arange(0, sol.t[-1], 10)
results = sol.sol(the_times)
df_output = pd.DataFrame.from_records(results.T, columns=["temp", "press", "height"])
df_output["time"] = the_times
df_output["press"] *= 1.0e-2
df_output["temp"] -= 273.15
df_output.head()
```

```{code-cell} ipython3
skew.plot(
    df_output["press"].values,
    df_output["temp"].values,
    color="blue",
    linestyle="-",
    linewidth=3,
    label="moist adiabat",
)
skew.ax.legend()
display(fig)
```

```{code-cell} ipython3
import matplotlib.pyplot as plt
import metpy.calc as mpcalc
import numpy as np
from metpy.plots import SkewT
from metpy.units import units

# 1. Set up the Skew-T figure
fig = plt.figure(figsize=(9, 9))
skew = SkewT(fig, rotation=45)
skew.ax.set_ylim(1000, 100)
skew.ax.set_xlim(-40, 50)

# 2. Define mixing ratios and pressure range for the lines
mixing_ratios = np.array([0.4, 1, 2, 4, 7, 10, 16, 24]) * units("g/kg")
p_lines = np.linspace(1000, 600, 50) * units.hPa

# Plot the isohumes
skew.plot_mixing_lines(
    mixing_ratio=mixing_ratios, pressure=p_lines, colors="green", linestyles="--"
)

# 3. Choose a pressure level to place the labels (e.g., top of the mixing lines)
label_pressure = 600 * units.hPa

# 4. Calculate the x-position (dewpoint) for each mixing ratio and add text
for w in mixing_ratios:
    # Convert mixing ratio and pressure to vapor pressure, then to dewpoint
    e = mpcalc.vapor_pressure(label_pressure, w)
    td = mpcalc.dewpoint(e)

    # Only label lines that fall within the visible x-axis limits
    if -40 <= td.m <= 50:
        skew.ax.text(
            td,
            label_pressure,
            f"{w.m:g}",  # Formats 0.4 as '0.4' and 10.0 as '10'
            color="green",
            fontsize=9,
            ha="center",
            va="bottom",
            bbox={"facecolor": "white", "edgecolor": "none", "alpha": 0.7, "pad": 1},
        )

plt.show()
```

```{code-cell} ipython3

```
