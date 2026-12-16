---
title: Glossary
description: Glossary of terms used in the E440 cloud modeling notes.
---

These terms are from the [thermodynamics review](#sec-conservation).

:::{glossary}

atmospheric density
: Mass per unit volume of air, $\rho$.
: Units: $kg\,m^{-3}$

atmospheric pressure
: Force per unit area, $p$.
: Units: $N\,m^{-2}$ or Pa

equation of state
: The relationship between {term}`atmospheric pressure`, {term}`atmospheric density` and temperature $T$ for dry air: $p = \rho R_d T$ or, in terms of {term}`specific volume`, $p \alpha = R_d T$, where $R_d$ is the gas constant for dry air.

internal energy
: Rotational, vibrational and translational energy of molecules, $u$. In terms of temperature $T$, $du = c_{vd}\, dT$, where $c_{vd}$ is the heat capacity of dry air at constant volume.
: Units: $J\,kg^{-1}$

specific enthalpy
: $h = u + p\alpha$: the energy required to increase the {term}`internal energy` to $u$ and do the pressure-volume work needed to expand the {term}`specific volume` to $\alpha$ at constant pressure $p$. In differential form, $dh = du + p\, d\alpha + \alpha\, dp$.
: Units: $J\,kg^{-1}$

specific heating rate
: Rate of energy gain (if positive) or loss (if negative) by the system due to heating, $q_t$.
: Units: $J\,kg^{-1}\,s^{-1}$

specific volume
: Volume per unit mass of air, $\alpha = 1/\rho$, where $\rho$ is the {term}`atmospheric density`.
: Units: $m^{3}\,kg^{-1}$

specific working rate
: Rate at which the system does work on its surroundings, $w_t$. Positive values (expansion) decrease the {term}`internal energy`. These notes are limited to pressure-volume work: $w_t = p\, \frac{d\alpha}{dt}$.
: Units: $J\,kg^{-1}\,s^{-1}$

:::
