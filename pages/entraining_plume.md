---
jupytext:
  formats: md:myst,ipynb
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.19.7
kernelspec:
  display_name: Python 3 (ipykernel)
  language: python
  name: python3
---

(entrain_cloud)=
# Modeling an entraining cloud updraft try

This notebook calculates the time evolution of four variables:

\[velocity, height, $\theta_{ecld}$, $r_{Tcloud}$ \]

in a rising, entraining cloud with constant entrainment rate.  The environment is specified from a Wyoming sounding,
and interpolated each timestep using [scipy.interpolate.interp1d](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.interp1d.html)

The variables are intergrated with respect to time using [scipy.integrate.RK45](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.RK45.html)

Download [entraining_plume.ipynb](https://drive.google.com/file/d/1rLSqA6c6DqP_DVNW2ie2HfERtL4_t002/view?usp=sharing)

```{code-cell} ipython3
import os
from functools import partial

import matplotlib.pyplot as plt
import metpy.calc as mpcalc
import numpy as np
import pandas as pd
import xarray as xr
from cloudlib.skewT.nudge import nudge
from cloudlib.soundings.wyominglib import read_soundings, write_soundings
from cloudlib.thermo.constants import constants as c
from cloudlib.thermo.thermfn import find_rsat, find_thetaep, find_Tmoist
from metpy.plots import SkewT
from metpy.units import units
from scipy.integrate import RK45
from scipy.interpolate import interp1d
```

## Find the derivatives wrt time of each of the 4 variables

See [entrain.pdf](https://drive.google.com/file/d/1VgY5LWMSmavpoHFQYFE-wkPxGnD5x44O/view?usp=sharing)  notes.  We want to integrate to find $[\theta_e, r_T, w_{vel}, z]$ for the ascending cloud parcel.

The equations:

$$
\begin{aligned}
\frac{d\,\theta_e}{dt} &= \lambda \left (\theta_{e\,e} - \theta_{e,c} \right )\\
\frac{d\,r_T}{dt} &= \lambda \left (r_{T\,e} - r_{T\,c} \right ) \\
\frac{ d\,w_{vel}}{dt} & = \text{buoyant acceleration} \\
\frac{dz}{dt} & = w_{vel}
\end{aligned}
$$
Note that we really should be mixing $\log \theta_e$, not $\theta_e$ (why?).  We'll see whether that makes a difference later.

For the entrainment calculation, we need environmental temperature, dewpoint and pressure at arbitrary heights.  Use [scipy.interpolate.interp1d](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.interp1d.html) for this

+++

## Specify the derivative function

```{code-cell} ipython3
def derivs(t, y, entrain_rate=None, tinterp=None, tdinterp=None, pinterp=None):
    """Function that computes the derivative vector for the ode integrator

    Parameters
    ----------

    t: float
       time (s)
    y: vector
       4-vector containing wvel (m/s), height (m), thetae (K), rt (kg/kg)
    entrain_rate: float
                  1/m dm/dt (s-1)
    tinterp: func
                interp1d function for environmental temperature T(z)
    tdinterp: func
                interp1d function for environmental dewpoint temperature Td(z)
    pinterp: func
                interp1d function for presusure  p(z)

    Returns
    -------

    yp: vector
       4-vector containing time derivatives of wvel (m/s^2), height (m/s), thetae (K/s), rt (kg/kg/s)
    """
    # print(f"inside derivs")
    # print(f"{y=}")
    yp = np.zeros((4,), dtype=float)
    velocity = y[0]
    height = y[1]
    thetae_cloud = y[2]
    rt_cloud = y[3]
    #
    # fill the yp (yprime) vector with the derivatives
    #
    # yp[0] is the acceleration, in this case the buoyancy
    #
    yp[0] = calcBuoy(height, thetae_cloud, tinterp, tdinterp, pinterp)
    press = pinterp(height) * 100.0  # Pa
    Tdenv = tdinterp(height) + c.Tc  # K
    Tenv = tinterp(height) + c.Tc  # K
    rtenv = find_rsat(Tdenv, press)  # kg/kg
    thetaeEnv = find_thetaep(Tdenv, Tenv, press)
    #
    # yp[1] is the rate of change of height
    #
    yp[1] = velocity
    #
    # yp[2] is the rate of change of thetae_cloud
    #
    yp[2] = entrain_rate * (thetaeEnv - thetae_cloud)
    #
    # yp[3] is the rate of change of rt_cloud
    #
    yp[3] = entrain_rate * (rtenv - rt_cloud)
    # print(f" derivs returning")
    # print(f"{yp=}")
    return yp
```

## Find the buoyancy from the cloud and environment $\theta_e$ and $r_T$

```{code-cell} ipython3
def calcBuoy(height, thetae0, tinterp, tdinterp, pinterp):
    """function to calculate buoyant acceleration for an ascending saturated parcel
       this version neglects liquid water loading

    Parameters
    ----------

    height: float
            parcel height (m)
    thetae0: float
            parcel thetae (K)

    tinterp: func
                interp1d function for environmental temperature T(z)
    tdinterp: func
                interp1d function for environmental dewpoint temperature Td(z)
    pinterp: func
                interp1d function for presusure  p(z)

    Returns
    -------

    buoy: float
          buoyancy (m/s/s)
    """
    # input: height (m), thetae0 (K), plus function handles for
    # T,Td, press soundings
    # output: Bout = buoyant acceleration in m/s^2
    # neglect liquid water loading in the virtual temperature

    press = pinterp(height) * 100.0  # %Pa
    Tcloud = find_Tmoist(thetae0, press)  # K
    rvcloud = find_rsat(Tcloud, press)  # kg/kg
    Tvcloud = Tcloud * (1.0 + c.eps * rvcloud)
    Tenv = tinterp(height) + c.Tc
    Tdenv = tdinterp(height) + c.Tc
    # print(f"inside buoy {(height,Tenv,Tdenv,press)=}")
    rvenv = find_rsat(Tdenv, press)  # kg/kg
    Tvenv = Tenv * (1.0 + c.eps * rvenv)
    TvDiff = Tvcloud - Tvenv
    buoy = c.g0 * (TvDiff / Tvenv)
    return buoy
```

(sec:rkintegrator)=
## Define the integrator  function


Use [scipy.integrate.RK45](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.RK45.html) to integrate our system of 4 odes

```{code-cell} ipython3
def integ_entrain(
    df_sounding, entrain_rate, wvel_init, press_init, integ_time=2500, time_interval=10
):
    """integrate an ascending parcel given a constant entrainment rate
        this version hardwired to start parcel at 800 hPa with cloud base
        values of environment at 900 hPa

     Parameters
     ----------

     df_sounding: pandas dataframe
                : cloumns are temperature, dewpoint, height, press

     entrain_rate: float
                   1/m dm/dt (s-1)

     wvel_init: float
              initial vertical velocity (m/s)

     press_init: float
              initial parcel pressure level (hPa)

     integ_time: float (optional, default=2500 s)
              total integration time (s)

     time_interval: float (optional, default = 10 s)
           recording interval for output

     Returns
     -------

     df_out: dataframe
           dataframe containing wvel (m/s) ,cloud_height (m) , thetae (K), rt (kg/kg) for assending parcel

    interpPress: func
               interp1d function for presusure  p(z) (used for plotting)
    """
    press = df_sounding["pres"].values
    height = df_sounding["hght"].values
    temp = df_sounding["temp"].values
    dewpoint = df_sounding["dwpt"].values
    envHeight = nudge(height)

    interpTenv = interp1d(envHeight, temp)
    interpTdEnv = interp1d(envHeight, dewpoint)
    interpPress = interp1d(envHeight, press)
    print("here i am and the temp is ", interpTenv(3000), interpPress(3000))

    args = {
        "entrain_rate": entrain_rate,
        "tinterp": interpTenv,
        "tdinterp": interpTdEnv,
        "pinterp": interpPress,
    }
    #
    # use functools.partial to supply the extra arguments to the derivs function
    # this changes the derivs function signature from
    #
    # derivs(t, y, entrain_rate=None, tinterp=None, tdinterp = None, pinterp=None)
    #
    # to
    #
    # the_derivs(t,y)
    #
    # as required by the RK45 integrator
    #
    #
    the_derivs = partial(derivs, **args)
    #
    #  find the initial toral water mixing ratio and thetae at press_init
    #
    pinit_level = len(press) - np.searchsorted(press[::-1], press_init)
    rtcloud = find_rsat(dewpoint[pinit_level] + c.Tc, press[pinit_level] * 100.0)
    thetaeVal = find_thetaep(
        dewpoint[pinit_level] + c.Tc,
        temp[pinit_level] + c.Tc,
        press[pinit_level] * 100.0,
    )
    #
    # start the parcel with initial vertical velocity wvel_init
    #
    #
    height_init = height[pinit_level]
    yinit = [wvel_init, height_init, thetaeVal, rtcloud]
    tinit = 0  # seconds
    dt = time_interval  # seconds
    np.arange(tinit, integ_time, dt)
    #
    # want to integrate derivs using dopr15 runge kutta described at
    # http://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.ode.html
    #
    rk45 = RK45(the_derivs, tinit, yinit, t_bound=integ_time, max_step=dt)
    yout = []
    while rk45.status == "running":
        #
        # stop if wvel < 0
        #
        if rk45.y[0] < 0:
            break
        press = interpPress(rk45.y[1]) * 100.0
        yvals = [rk45.t, press]
        yvals.extend(rk45.y)
        yout.append(yvals)
        rk45.step()
    #
    # convert the output into a pandas dataframe
    #
    colnames = ["time", "press", "wvel", "cloud_height", "thetae_cloud", "rt_cloud"]
    df_out = pd.DataFrame.from_records(yout, columns=colnames)
    df_out = df_out.set_index("time", drop=False)
    return df_out
```

## Read in a sounding to set the environment

```{code-cell} ipython3
from pathlib import Path

curr_dir = Path()
stem = "little_rock_july"
sounding_dir = (curr_dir / stem).absolute()
station = "72340"
year = "2012"
month = "7"
values = {
    "region": "naconf",
    "year": year,
    "month": month,
    "start": "0100",
    "stop": "3000",
    "station": station,
}
write = False
if write:
    write_soundings(values, sounding_dir)
    soundings = read_soundings(sounding_dir)
else:
    soundings = read_soundings(sounding_dir)
```

```{code-cell} ipython3
day = 9
hour = 0
the_time = (2012, 7, day, hour)
output_filename = curr_dir / f"little_rock_july_{day:d}.nc"
sounding = soundings["sounding_dict"][the_time]
```

## Do the integration

+++

### Initial conditions

```{code-cell} ipython3
entrain_rate = 15.0e-4  # s^{-1}
wvel_init = 2
press_init = 820
df = integ_entrain(
    sounding, entrain_rate, wvel_init, press_init, integ_time=5000, time_interval=10
)
```

```{code-cell} ipython3
df
```

## Convert the dataframe to xarray

```{code-cell} ipython3
the_ds = df.to_xarray()
the_ds
```

## Add units to the variables plus dataset attributes

```{code-cell} ipython3
cloud_temp = []
cloud_dewpoint = []
for the_thetae, the_press in zip(the_ds.thetae_cloud.data, the_ds.press.data):
    cloud_temp.append(find_Tmoist(the_thetae, the_press))
cloud_temp = np.array(cloud_temp)
cloud_temp = xr.DataArray(data=cloud_temp, dims={"time": len(cloud_temp)})
cloud_temp = cloud_temp.assign_attrs(units="K")
the_ds["cloud_temp"] = cloud_temp


the_ds = the_ds.set_coords(["cloud_height", "press"])
the_ds["press"] = the_ds["press"].assign_attrs(units="Pa")
the_ds["cloud_height"] = the_ds["cloud_height"].assign_attrs(units="m")
the_ds["wvel"] = the_ds["wvel"].assign_attrs(units="m/s")
the_ds["thetae_cloud"] = the_ds["thetae_cloud"].assign_attrs(units="K")
the_ds["rt_cloud"] = the_ds["rt_cloud"].assign_attrs(units="kg/kg")
the_ds.attrs = {
    "history": " written by entraining_plume.ipynb",
    "entrainment_rate": entrain_rate,
    "entrainment_units": "s^{-1}",
    "sounding_dir": str(sounding_dir),
    "sounding_time": the_time,
    "station": station,
}
```

```{code-cell} ipython3
the_ds
```

## Add the environment variables

```{code-cell} ipython3
env_height = xr.DataArray(data=sounding["hght"], dims={"envlevs": len(sounding)})
env_height = env_height.assign_attrs(units="m")
the_ds["env_height"] = env_height

env_thetae = xr.DataArray(data=sounding["thte"], dims={"envlevs": len(sounding)})
env_thetae = env_thetae.assign_attrs(units="K")
the_ds["env_thetae"] = env_thetae

env_temp = xr.DataArray(data=sounding["temp"], dims={"envlevs": len(sounding)})
env_temp = env_temp.assign_attrs(units="degC")
the_ds["env_temp"] = env_temp

env_dewpoint = xr.DataArray(data=sounding["dwpt"], dims={"envlevs": len(sounding)})
env_dewpoint = env_dewpoint.assign_attrs(units="degC")
the_ds["env_dewpoint"] = env_dewpoint

env_press = xr.DataArray(data=sounding["pres"], dims={"envlevs": len(sounding)})
env_press = env_press.assign_attrs(units="hPa")
the_ds["env_press"] = env_press
```

```{code-cell} ipython3
the_ds
```

## write the dataset to netcdf

```{code-cell} ipython3
if os.path.exists(output_filename):
    os.remove(output_filename)

the_ds.to_netcdf(output_filename)

print(f"write netcdf file {output_filename.absolute()!s}")
```

## Plot the result on a skew-T diagram

Use [metpy.plots.SkewT](https://unidata.github.io/MetPy/latest/api/generated/metpy.plots.SkewT.html), which takes temperatures in degC and pressures in hPa and does the skewing itself.  The background lines are dry adiabats (blue, labelled with $\theta$ in K), moist adiabats (red, labelled with $\theta_e$ in K) and saturation mixing ratio (green).

```{code-cell} ipython3
def label_line(ax, temp, press, value, color):
    """label a background line with its value at temp (degC), press (hPa)"""
    ax.text(
        temp,
        press,
        f"{value:.0f}",
        color=color,
        fontsize=9,
        ha="center",
        va="center",
        clip_on=True,
        bbox={"facecolor": "white", "edgecolor": "none", "pad": 0.5},
    )
```

```{code-cell} ipython3
pa2hPa = 0.01

fig = plt.figure(figsize=(10, 10))
skew = SkewT(fig, rotation=45)
skew.ax.set(xlim=[0, 35], ylim=[1000, 200])
#
# dry adiabats: metpy specifies these by their temperature at 1000 hPa, i.e. theta
# the labels run diagonally up the plot
#
pvals = np.linspace(1000, 200, 100) * units.hPa
theta_vals = np.arange(280, 400, 10)
skew.plot_dry_adiabats(
    t0=theta_vals * units.K, pressure=pvals, colors="b", linewidths=0.8
)
for theta, press in zip(theta_vals, np.geomspace(920, 225, len(theta_vals))):
    temp = mpcalc.temperature_from_potential_temperature(
        press * units.hPa, theta * units.K
    )
    label_line(skew.ax, temp.m_as("degC"), press, theta, "b")
#
# moist adiabats: use find_Tmoist instead of skew.plot_moist_adiabats, so that
# the lines have constant thetae, using the same thetae as the cloud parcel
#
for thetae in np.arange(290, 400, 10):
    temps = np.array([find_Tmoist(thetae, press * 100.0) for press in pvals.m])
    skew.plot(pvals, temps - c.Tc, "r--", linewidth=0.8, alpha=0.5)
    label_line(skew.ax, find_Tmoist(thetae, 870.0e2) - c.Tc, 870.0, thetae, "r")
#
# saturation mixing ratio
#
rsat_vals = np.array([0.1, 0.25, 0.5, 1, 2, 3, *range(4, 28, 2)]) * units("g/kg")
skew.plot_mixing_lines(
    mixing_ratio=rsat_vals, pressure=pvals, colors="g", linewidths=0.5
)
#
# environment and cloud soundings, drawn on top of the labels
#
line_opts = {"linewidth": 3, "zorder": 4}
skew.plot(sounding["pres"], sounding["temp"], "g-", label="env temp", **line_opts)
skew.plot(sounding["pres"], sounding["dwpt"], "b-", label="env dewpoint", **line_opts)
skew.plot(
    the_ds["press"] * pa2hPa, cloud_temp - c.Tc, "k-", label="cloud temp", **line_opts
)
skew.ax.set(
    title="entrainment example", xlabel="temperature (degC)", ylabel="pressure (hPa)"
)
skew.ax.legend(loc="center right", bbox_to_anchor=(1, 0.38));
```

```{code-cell} ipython3

```
