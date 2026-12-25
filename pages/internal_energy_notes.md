---
jupytext:
  formats: ipynb,md:myst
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

# Prerequisites

Prerequisites:  

- ATSC 201
- MATH 215

- Flow


Physics 203 or Chemistry 205 or Chemistry 304

Stull Chapter 1: 

(sec-conservation)=
## Heat, work, energy and entropy

### Definitions

- internal energy $u$
  - rotational/vibrational/translational energy of molecules
  - units: (J/kg)
  - in terms of temperature $T$
  
    $$
    du = c_{vd} dT
    $$
    
    where $c_{v}$ is the heat capacity at constant volume
- atmospheric density $\rho$
  - units: ($kg\,m^{-3}$)
  - mass per unit volume of air
- atmospheric pressure $p$    
  - units: $N\,m^{-2}$ or Pa
  - force per unit area
- specific volume $\alpha$  
  - units: $m^{3}\,kg^{-1}$
  - definition:  $\alpha = 1/\rho$
- specific heating rate: $q_t$  
  - units: J/kg/s
  - rate of energy gain (if positive, loss if negative) into system due to heating
- specific working rate: $w_t$
  - units: J/kg/s
  - rate of energy input (if positive) into system due to work  
    In this module, we are limited to pressure-volume work:
    $$
    w_{t} = p \frac{d\alpha}{dt}
    $$
- specific enthalpy h
  - units (J/kg)  
  - definition: $h = u + p\alpha$  
    in words: $h$ is the energy required to increase the internal energy to $u$ and do the pressure-volume  work needed to expand the specific volume to $\alpha$ at constant pressure $p$
    Taking the differential:  
    
    $$
    dh = du + p d\alpha + \alpha dp
    $$ (eq:diffh)
    
- equation of state  

  $$
  \begin{aligned}
  p &= \rho R_d T \\
  p \alpha &= R_{d} T
  \end{aligned}
  $$ (eq:eqstate)

### The first law of thermodynamics

In words, the first law states that internal energy is increased due to heating  and decreased by doing work (expanding the system volume against pressure):

$$
\begin{aligned}
du &= q_t dt - w_{t} dt \\
\frac{du}{dt} &= q_t  - p \frac{d\alpha}{dt}
\end{aligned}
$$ (first_law)

#### Exercise 1

Use these equations to show that $h$ can be rewritten as:

$$
dh = c_{pd} dT
$$

where

$$
c_{pd} = c_{vd} + R_{d}
$$

and the first law of thermodynamics in pressure coordinates is:

$$
\frac{dh}{dt} =q_{t} - \alpha \frac{dp}{dt}
$$

### Hydrostatic balance

$$
\frac{dp}{dt} = -\rho g \frac{dz}{dt}
$$
